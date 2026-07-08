# Tech Stack

Every technology choice in GOC is made in service of one goal: grounding gamer questions in real, retrievable data and delivering accurate answers fast. The stack is intentionally narrow — no exotic infrastructure, nothing that adds operational overhead without measurable benefit.

## Table of Contents

1. [Data Ingestion](#1-data-ingestion)
2. [Storage and Indexing](#2-storage-and-indexing)
3. [Retrieval](#3-retrieval)
4. [Reranking](#4-reranking)
5. [Agent Layer](#5-agent-layer)
6. [API Gateway](#6-api-gateway)
7. [LLM Models](#7-llm-models)
8. [Session Memory](#8-session-memory)
9. [Infrastructure and Dev Environment](#9-infrastructure-and-dev-environment)
10. [Decision Log](#10-decision-log)

---

## 1. Data Ingestion

**Stack:** Node.js scripts + Fandom MediaWiki API + LlamaIndex `SentenceSplitter` + OpenAI `text-embedding-3-small`

The offline pipeline is a four-stage sequence of idempotent Node.js scripts. Each stage reads only the rows the previous stage produced but the current stage has not yet processed — the pipeline is safe to interrupt and resume.

| Stage | Script | What it does |
|---|---|---|
| Seed | `load-initial-games.js` | Upserts game titles + Fandom API URLs into `t_games` |
| Scrape | `wiki-scraper-script.js` | Fetches Fandom wiki pages via MediaWiki API, cleans wikitext, stores plain text in `t_fandom_documents` |
| Chunk | `document-chunker.js` | Splits documents into semantic chunks with LlamaIndex `SentenceSplitter`, writes to `t_fandom_document_chunks` |
| Embed | `embedder.js` | Calls OpenAI `text-embedding-3-small` (384 dims) in batches, stores pgvector embeddings |

**Why `SentenceSplitter`:** Sentence-aware splitting preserves semantic coherence in lore-dense text. A chunk split mid-sentence loses narrative context that matters for lore retrieval.

**Why batch + delay:** Fandom and OpenAI both rate-limit. The pipeline uses `MAX_CONCURRENT_GAMES` concurrent game batches with polite inter-batch delays. Set `VERBOSE=true` for line logs; default is `cli-progress` multibars.

---

## 2. Storage and Indexing

**Stack:** PostgreSQL 16 + pgvector extension (Docker: `pgvector/pgvector:pg16`) — one instance per agent

A dedicated vector database (Pinecone, Weaviate, Qdrant) is not used. GOC's knowledge base is gaming data — scraped offline and updated periodically, not streamed in real time. Each agent gets its own Postgres+pgvector instance: `goc-db-lore`, `goc-db-recommender`, `goc-db-hardware`. This gives hard data isolation, independent schema evolution, and independent HNSW tuning per agent without the operational complexity of a managed vector service.

**HNSW index:**
```sql
CREATE INDEX ON t_fandom_document_chunks
  USING hnsw (embedding vector_ip_ops)
  WITH (m = 16, ef_construction = 128);
```

**Critical constraint:** The index uses `vector_ip_ops` (inner product). All similarity queries must use the `<#>` operator. Using `<->` (L2) or `<=>` (cosine) against this index will cause a full table scan.

**Namespace isolation:** An `agent_namespace` column on `t_fandom_document_chunks` scopes retrieval per agent (`'lore'`, `'recommender'`, `'hardware'`). This is a DB-level concern — no separate index or table per agent needed.

---

## 3. Retrieval

**Stack:** NestJS + node-postgres (`pg`) + OpenAI SDK + Opossum (circuit breaker) + p-retry — one retriever service per agent

Each agent has its own dedicated NestJS retriever service backed by its own Postgres+pgvector database:

| Service | Database | Agent |
|---|---|---|
| `goc-retriever-lore` | `goc-db-lore` | Lore Keeper |
| `goc-retriever-recommender` | `goc-db-recommender` | Gameplay Recommender |
| `goc-retriever-hardware` | `goc-db-hardware` | Hardware Expert |

All three services share 100% of the same NestJS codebase — only the DB connection string differs via env config. Each agent calls its own retriever's `POST /retrieve` with `{ query, filters, top_k }`. No `namespace` field is needed: the DB itself is the scope.

**Why one retriever per agent:** Hard isolation at the infrastructure level — no filter bug can cause one agent's data to bleed into another's results. Schemas, HNSW parameters, and ingestion cadences can evolve independently per agent. The operational cost (three Docker services sharing one codebase) is low.

**Why NestJS:** Structured, testable, dependency-injected service layer without hand-rolled DI boilerplate. Consistent with the API Service.

**Resilience:** Opossum circuit breaker opens after 50% error rate over 5 calls; resets after 30 s. p-retry provides 3 retries with exponential backoff starting at 200 ms.

---

## 4. Reranking

**Stack:** NestJS + Fastify adapter (thin service) + Cohere Rerank API (`rerank-english-v3.0`)

After the retriever returns `top_k` candidates, the Reranker cross-encodes query + candidate pairs to produce a more accurate relevance ordering before context is passed to the generation LLM. Semantic search ranks by vector proximity; cross-encoders rank by actual query-document relevance — they catch cases where a high-similarity chunk is topically adjacent but not the direct answer.

The Reranker is bypassed during development via `RERANKER_ENABLED=false`.

**Fallback path:** If the Reranker is unavailable, agents fall through to un-reranked retriever results with a logged warning. The request is never failed for a reranker outage.

**Future cost optimization:** Self-hosted `cross-encoder/ms-marco-MiniLM-L-6-v2` when call volume justifies it.

---

## 5. Agent Layer

**Stack:** NestJS + LangChain.js (chains, tool definitions, ReAct loop, memory primitives)

Each worker agent (Lore Keeper, Gameplay Recommender, Hardware Expert) is a self-contained LangChain.js chain. Agents receive a user query and conversation history, call the Retriever and Reranker via HTTP, construct a grounded prompt, call the generation LLM, and return a structured answer.

**Why LangChain.js over LlamaIndex.ts for agents:** LangChain has stronger agent tooling — tool-calling, ReAct loops, self-reflection patterns. LlamaIndex.ts is used only in the ingestion pipeline for the `SentenceSplitter` chunker.

**ReAct loop (Phase 4):** Think → Act (tool call: retrieve, fetch price, compare hardware) → Observe → Answer. Enables multi-step reasoning before committing to a response.

---

## 6. Router Service (Gateway + Orchestration)

**Stack:** NestJS + Fastify adapter + `@nestjs/websockets` (socket.io gateway) + LangChain.js

The Router Service is the single entry point for all clients. It owns three critical responsibilities:
1. **WebSocket gateway:** Persistent chat connections per `session_id`
2. **Session memory:** Window buffer of conversation history per session
3. **Orchestration:** Intent classification + worker agent dispatch + response aggregation

NestJS provides the structured, DI-based service layer consistent with the Retriever and Reranker services. The Fastify adapter handles HTTP health checks; a `@nestjs/websockets` gateway (socket.io) handles the real-time chat channel.

**Why WebSockets for chat:** Chat is inherently bidirectional and session-scoped. A persistent WebSocket connection eliminates per-message HTTP overhead, enables streaming token delivery from the generation LLM without SSE plumbing, and allows the server to push clarification prompts (when router confidence < 0.7) without the client polling. Internal service calls (agent → retriever, agent → reranker) remain HTTP — they are point-to-point request/response, not streaming.

**Why one service instead of API Service + separate Router:** For a POC, combining the gateway and orchestration into one NestJS service eliminates unnecessary abstraction layers. Router does classification anyway; let it own the full request lifecycle. This simplification reduces operational complexity (one fewer Docker service, one fewer env file, one fewer health check) without sacrificing testability or future extensibility. If independent scaling or multiple clients are needed later, the service boundary is clean and extraction is straightforward.

**Endpoints:**
- `WS /ws?session_id=<id>` — persistent WebSocket connection; session_id passed as a query param at connect time
- `GET /health` — probes all downstream services (Retriever, Reranker, Postgres)

**WebSocket message protocol (JSON):**

| Direction | Event | Payload |
|---|---|---|
| Client → Server | `message` | `{ content: string }` |
| Server → Client | `response` | `{ content: string, agent_used: "LORE"\|"RECOMMENDATION"\|"HARDWARE"\|"GENERAL_CHAT", sources?: ChunkResult[] }` |
| Server → Client | `chunk` | `{ content: string }` — one event per streamed token (future streaming support) |
| Server → Client | `clarification` | `{ message: string }` — when router confidence < 0.7 |
| Server → Client | `error` | `{ message: string }` |

**Future architectural evolution:** If multiple clients (web UI, mobile, Discord) or independent scaling needs arise, the Router Service can be split into two services: (1) API Gateway (session + WebSocket multiplexing), and (2) Router service (pure classification + orchestration via HTTP). The boundary is clean because classification and dispatch are already decoupled internally via LangChain.js tool definitions.

---

## 7. LLM Models

| Component | Model | Rationale |
|---|---|---|
| Router Service (intent classification) | GPT-4o-mini (or `claude-haiku-4-5`) | Classification only — speed and cost dominate. Every user message hits this. Used by the Router Service for zero-shot routing decisions. |
| Lore Keeper Agent | GPT-4o | Dense, inter-related narrative context requires 128K context + strong long-form reasoning. Cost justified — lore queries are not the highest-volume path. |
| Gameplay Recommender Agent | GPT-4o or `claude-sonnet-4-6` | Nuanced multi-criteria reasoning: genre tags, community sentiment, justification construction. Evaluate on 20+ queries before committing. |
| Hardware Expert Agent | GPT-4o-mini | Highly factual, structured task: compare two spec sets, output a verdict. Mini handles this well at significantly lower cost and latency. |

**Embedding:** `text-embedding-3-small` at 384 dims for all agents and all query embedding. One model, no divergence.

---

## 8. Session Memory

**Stack:** In-process window buffer (last N turns, keyed by `session_id`)

Conversation history is stored in the API Service process memory. This is sufficient for a single-user POC and adds zero operational dependencies.

**Upgrade path:** Redis-backed sessions (required before multi-user production deployment). LangChain `ConversationSummaryMemory` for very long sessions where a window buffer loses too much context.

---

## 9. Infrastructure and Dev Environment

**Stack:** Docker Compose (`pgvector/pgvector:pg16`), Node.js, npm, `.env` configuration

All services run locally via Docker Compose. The database is the only containerized service in the current setup; all application services run as Node.js processes.

**Configuration:** All secrets and pipeline parameters live in `.env` (gitignored). Ingestion scripts load it via `require('dotenv').config({ path: '../.env' })` — run them from the `scripts/` directory.

**No build step for ingestion:** The ingestion pipeline has no transpilation, linting, or test suite. Scripts run directly with `node`. NestJS services use the standard `nest build` compilation step.

---

## 10. Decision Log

Remaining open choices, documented so they are not relitigated without new information.

| Decision | Options | Current status | When to decide |
|---|---|---|---|
| **GPT-4o vs. `claude-sonnet-4-6` for Recommender** | GPT-4o has strong instruction following; `claude-sonnet-4-6` has comparable reasoning with a different cost/latency profile. | Deferred. Both listed as candidates. | Run comparative eval on 20+ recommendation queries before committing. |
| **Cohere Rerank API vs. self-hosted `ms-marco-MiniLM`** | Cohere is faster to integrate; self-hosted is cheaper at scale. | Start with Cohere. | Revisit when call volume data is available. |
| **Session memory persistence** | In-process (current) → Redis-backed → Postgres-backed. | In-process for POC. | Required before multi-user production deployment. |
| **Hybrid search (BM25 + semantic)** | Postgres `tsvector` full-text search complements pgvector for named entities (character names, GPU model numbers). | Phase 3 feature. | Prioritize for the Hardware Agent first — exact component model matching is a named-entity retrieval problem. |

**Resolved decisions:**
- **Per-agent DB vs. shared DB with namespaces:** Resolved — one Postgres+pgvector instance and one retriever service per agent. Hard isolation, independent schema and HNSW tuning, shared retriever codebase.
- **Express vs. Fastify for API gateway:** Resolved — NestJS + Fastify adapter across all services.
- **REST vs. WebSockets for client-facing chat:** Resolved — WebSockets (`@nestjs/websockets` + socket.io) for the CLI ↔ Router Service channel. Internal service-to-service calls (agent → retriever, agent → reranker) remain HTTP REST. Rationale: persistent connection eliminates per-message overhead, enables streaming token delivery, and allows server-initiated clarification prompts.
- **Separate API Service vs. Router-as-Gateway for POC:** Resolved — Router Service owns both WebSocket gateway and orchestration (classification + worker dispatch) in a single NestJS service. Rationale: for POC simplicity, eliminates unnecessary abstraction layer (fewer Docker services, simpler deployment, one gateway). If future needs require independent scaling or multiple clients, the service boundary is clean and extraction is straightforward.