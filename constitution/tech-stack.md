# Tech Stack

Every technology choice in GOC is made in service of one goal: grounding gamer questions in real, retrievable data and delivering accurate answers fast. The stack is intentionally narrow — no exotic infrastructure, nothing that adds operational overhead without measurable benefit.

## Table of Contents

1. [Data Ingestion](#1-data-ingestion)
2. [Storage and Indexing](#2-storage-and-indexing)
3. [Retrieval](#3-retrieval)
4. [Reranking](#4-reranking)
5. [Agent Layer](#5-agent-layer)
6. [Router Service (Gateway + Orchestration)](#6-router-service-gateway--orchestration)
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

A dedicated vector database (Pinecone, Weaviate, Qdrant) is not used. GOC's knowledge base is gaming data — scraped offline and updated periodically, not streamed in real time. Each agent gets its own Postgres+pgvector instance: `goc-db-lore` (`5432`), `goc-db-recommender` (`5433`), `goc-db-hardware` (`5434`). This gives hard data isolation, independent schema evolution, and independent HNSW tuning per agent without the operational complexity of a managed vector service. No `agent_namespace` column is needed because the database itself is the isolation boundary.

**Canonical embedding dimensions (M0–M4):** `VECTOR(384)` (`text-embedding-3-small` with `EMBEDDING_DIMENSIONS=384`). Upgrading to `1536` dims is deferred to the Icebox.

**HNSW index:**
```sql
CREATE INDEX ON t_fandom_document_chunks
  USING hnsw (embedding vector_ip_ops)
  WITH (m = 16, ef_construction = 128);
```

**Critical constraint:** The index uses `vector_ip_ops` (inner product). All similarity queries must use the `<#>` operator. Using `<->` (L2) or `<=>` (cosine) against this index will cause a full table scan.

---

## 3. Retrieval

**Stack:** NestJS + node-postgres (`pg`) + OpenAI SDK + Opossum (circuit breaker) + p-retry — one retriever service per agent

Each agent has its own dedicated NestJS retriever service backed by its own Postgres+pgvector database:

| Service | Port | Database | DB Port | Agent |
|---|---|---|---|---|
| `goc-retriever-lore` | `3001` | `goc-db-lore` | `5432` | Lore Keeper (`goc-lore-agent`) |
| `goc-retriever-recommender` | `3002` | `goc-db-recommender` | `5433` | Gameplay Recommender (`goc-recommender-agent`) |
| `goc-retriever-hardware` | `3003` | `goc-db-hardware` | `5434` | Hardware Expert (`goc-hardware-agent`) |

All three services share 100% of the same `goc-rag-retriever` NestJS codebase — configured via env vars (`POSTGRES_*` or `DATABASE_URL`, plus `EMBEDDING_DIMENSIONS=384`). Each agent calls its own retriever's `POST /retrieve` with `{ query, top_k?, game_id?, filters?: { universe?: string, ... } }`. For Milestone 1, `filters.universe` matches `t_games.title` case-insensitively (`ILIKE`). No `agent_namespace` DB column or `namespace` request field is needed: the DB itself is the isolation boundary.

**Why one retriever per agent:** Hard isolation at the infrastructure level — no filter bug can cause one agent's data to bleed into another's results. Schemas, HNSW parameters, and ingestion cadences can evolve independently per agent. The operational cost (three Docker services sharing one codebase) is low.

**Why NestJS:** Structured, testable, dependency-injected service layer without hand-rolled DI boilerplate. Consistent with the Router Service, worker agent microservices, and Reranker Service.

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

**Stack:** NestJS + Fastify adapter + LangChain.js (chains, tool definitions, ReAct loop, memory primitives) — standalone HTTP microservice per agent

Each specialist worker agent (`goc-lore-agent`, `goc-recommender-agent`, `goc-hardware-agent`) lives in its own repository and runs as a **standalone NestJS + Fastify HTTP microservice** wrapping a self-contained LangChain.js agent:

- `POST /chat` — accepts `{ message, session_id?, conversation_history? }` and returns `{ content, sources? }`
- `GET /health` — reports agent health and downstream retriever connectivity

Agents receive queries over HTTP/1.1 REST from the Router Service (or directly during standalone Milestone 1 development/testing), invoke LangChain.js tools to call their dedicated Retriever (`POST /retrieve`) and the Reranker (`POST /rerank`) over HTTP, construct a grounded prompt, call the generation LLM, and return a structured JSON answer.

**Why LangChain.js over LlamaIndex.ts for agents:** LangChain has stronger agent tooling — tool-calling, ReAct loops, self-reflection patterns. LlamaIndex.ts is used only in the ingestion pipeline for the `SentenceSplitter` chunker.

**ReAct loop (Milestone 5):** Think → Act (tool call: retrieve, fetch price, compare hardware) → Observe → Answer. Enables multi-step reasoning before committing to a response.

---

## 6. Router Service (Gateway + Orchestration)

**Stack:** NestJS + Fastify adapter + `@nestjs/websockets` (socket.io gateway) + LangChain.js

The Router Service (`goc-router-agent`, port `3000`) is the single entry point for all clients. It owns three critical responsibilities:
1. **WebSocket gateway:** Persistent chat connections per `session_id`
2. **Session memory:** Window buffer of conversation history per session
3. **Orchestration:** Intent classification + HTTP/1.1 REST dispatch (`POST /chat`) to standalone worker agent microservices + response aggregation

NestJS provides the structured, DI-based service layer consistent with the worker agent microservices, Retriever, and Reranker services. The Fastify adapter handles HTTP health checks; a `@nestjs/websockets` gateway (socket.io) handles the real-time chat channel.

**Why WebSockets for chat:** Chat is inherently bidirectional and session-scoped. A persistent WebSocket connection eliminates per-message HTTP overhead, enables streaming token delivery from the generation LLM without SSE plumbing, and allows the server to push clarification prompts (when router confidence < 0.7) without the client polling. Internal service calls (router → worker agents, agent → retriever, agent → reranker) remain HTTP/1.1 REST — they are point-to-point request/response, not streaming.

**Why one service instead of API Service + separate Router:** For a POC, combining the gateway and orchestration into one NestJS service eliminates unnecessary abstraction layers. Router does classification anyway; let it own the full request lifecycle. This simplification reduces operational complexity (one fewer Docker service, one fewer env file, one fewer health check) without sacrificing testability or future extensibility. If independent scaling or multiple clients are needed later, the service boundary is clean and extraction is straightforward.

**Endpoints:**
- `WS /ws?session_id=<id>` — persistent WebSocket connection; `session_id` passed as a query param at connect time
- `GET /health` — probes all downstream services (worker agents, agent retrievers, Reranker, and their Postgres DBs)

**WebSocket message protocol (JSON):**

| Direction | Event | Payload |
|---|---|---|
| Client → Server | `message` | `{ content: string }` |
| Server → Client | `response` | `{ content: string, agent_used: "LORE"\|"RECOMMENDATION"\|"HARDWARE"\|"GENERAL_CHAT", sources?: ChunkResult[] }` |
| Server → Client | `chunk` | `{ content: string }` — one event per streamed token (future streaming support) |
| Server → Client | `clarification` | `{ message: string }` — when router confidence < 0.7 |
| Server → Client | `error` | `{ message: string }` |

**Future architectural evolution:** If multiple clients (web UI, mobile, Discord) or independent scaling needs arise, the Router Service can be split into two services: (1) API Gateway (session + WebSocket multiplexing), and (2) Router service (pure classification + orchestration via HTTP). The boundary is already clean because worker agents are standalone HTTP microservices (`POST /chat`).

---

## 7. LLM Models

| Component | Model | Rationale |
|---|---|---|
| Router Service (intent classification) | GPT-4o-mini (or `claude-haiku-4-5`) | Classification only — speed and cost dominate. Every user message hits this. Used by the Router Service for zero-shot routing decisions. |
| Lore Keeper Agent | GPT-4o | Dense, inter-related narrative context requires 128K context + strong long-form reasoning. Cost justified — lore queries are not the highest-volume path. |
| Gameplay Recommender Agent | GPT-4o or `claude-sonnet-4-6` | Nuanced multi-criteria reasoning: genre tags, community sentiment, justification construction. Evaluate on 20+ queries before committing. |
| Hardware Expert Agent | GPT-4o-mini | Highly factual, structured task: compare two spec sets, output a verdict. Mini handles this well at significantly lower cost and latency. |

**Embedding:** `text-embedding-3-small` at `384` dims (`VECTOR(384)`, `EMBEDDING_DIMENSIONS=384`) for all agents and all query embedding across M0–M4. One model, no divergence. Upgrading to `1536` dims is tracked in the Icebox.

---

## 8. Session Memory

**Stack:** In-process window buffer (last N turns, keyed by `session_id`)

Conversation history is stored in the Router Service process memory and passed to worker agents in `POST /chat` (`conversation_history`). This is sufficient for a single-user POC and adds zero operational dependencies.

**Upgrade path:** Redis-backed sessions (required before multi-user production deployment). LangChain `ConversationSummaryMemory` for very long sessions where a window buffer loses too much context.

---

## 9. Infrastructure and Dev Environment

**Stack:** Docker Compose (`pgvector/pgvector:pg16`), Node.js, npm, `.env` configuration

All services run locally via Docker Compose or local Node.js processes. Each agent's database runs as its own Postgres+pgvector container.

**Canonical Port Map:**

| Service | Port | Role |
|---|---|---|
| `goc-router-agent` | `3000` | WebSocket gateway, session memory, intent router, HTTP dispatcher |
| `goc-retriever-lore` | `3001` | Lore Keeper retriever (`goc-rag-retriever` codebase) |
| `goc-retriever-recommender` | `3002` | Gameplay Recommender retriever (`goc-rag-retriever` codebase) |
| `goc-retriever-hardware` | `3003` | Hardware Expert retriever (`goc-rag-retriever` codebase) |
| `goc-lore-agent` | `3011` | Lore Keeper standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-recommender-agent` | `3012` | Gameplay Recommender standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-hardware-agent` | `3013` | Hardware Expert standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-reranker` | `3020` | Cross-encoder reranker service (`POST /rerank`, `GET /health`) |
| `goc-db-lore` | `5432` | Postgres 16 + pgvector for Lore Keeper (`VECTOR(384)`) |
| `goc-db-recommender` | `5433` | Postgres 16 + pgvector for Gameplay Recommender (`VECTOR(384)`) |
| `goc-db-hardware` | `5434` | Postgres 16 + pgvector for Hardware Expert (`VECTOR(384)`) |

**Configuration:** All secrets and pipeline parameters live in `.env` (gitignored). Ingestion scripts load it via `require('dotenv').config({ path: '../.env' })` — run them from the `scripts/` directory and target a per-agent DB via `POSTGRES_*` or `DATABASE_URL`.

**No build step for ingestion:** The ingestion pipeline has no transpilation, linting, or test suite. Scripts run directly with `node`. NestJS services use the standard `nest build` compilation step.

---

## 10. Decision Log

Remaining open choices, documented so they are not relitigated without new information.

| Decision | Options | Current status | When to decide |
|---|---|---|---|
| **GPT-4o vs. `claude-sonnet-4-6` for Recommender** | GPT-4o has strong instruction following; `claude-sonnet-4-6` has comparable reasoning with a different cost/latency profile. | Deferred. Both listed as candidates. | Run comparative eval on 20+ recommendation queries before committing. |
| **Cohere Rerank API vs. self-hosted `ms-marco-MiniLM`** | Cohere is faster to integrate; self-hosted is cheaper at scale. | Start with Cohere. | Revisit when call volume data is available. |
| **Session memory persistence** | In-process (current) → Redis-backed → Postgres-backed. | In-process for POC. | Required before multi-user production deployment. |
| **Hybrid search (BM25 + semantic)** | Postgres `tsvector` full-text search complements pgvector for named entities (character names, GPU model numbers). | Milestone 5 feature. | Prioritize for the Hardware Agent first — exact component model matching is a named-entity retrieval problem. Also upgrades Lore Keeper's `summarize_timeline_events` from M1 semantic top-k retrieval. |

**Resolved decisions:**
- **Per-agent DB vs. shared DB with namespaces:** Resolved — one Postgres+pgvector instance and one retriever service per agent (`goc-db-*` + `goc-retriever-*`). Hard isolation, independent schema and HNSW tuning, shared `goc-rag-retriever` codebase configured via `POSTGRES_*` / `DATABASE_URL`. No `agent_namespace` column or request field needed.
- **Worker agents as standalone HTTP microservices vs. in-process libraries (Option A):** Resolved — each specialist agent (`goc-lore-agent`, `goc-recommender-agent`, `goc-hardware-agent`) lives in its own repository and runs as a standalone NestJS + Fastify HTTP microservice exposing `POST /chat` and `GET /health`. The Router Service dispatches to worker agents over HTTP/1.1 REST rather than in-process function calls. Rationale: clean repository and deployment boundaries, standalone Milestone 1 execution/testing before Router Service exists in Milestone 2, and a uniform NestJS + Fastify operational model across all services.
- **Canonical embedding dimensions for M0–M4:** Resolved — `384` dims (`text-embedding-3-small`, `VECTOR(384)`, `EMBEDDING_DIMENSIONS=384`) across ingestion, storage, and retrieval. Upgrading to `1536` dims remains in the Icebox.
- **Express vs. Fastify for API gateway:** Resolved — NestJS + Fastify adapter across all services.
- **REST vs. WebSockets for client-facing chat:** Resolved — WebSockets (`@nestjs/websockets` + socket.io) for the CLI ↔ Router Service channel. Internal service-to-service calls (router → worker agents, agent → retriever, agent → reranker) remain HTTP/1.1 REST. Rationale: persistent connection eliminates per-message overhead, enables streaming token delivery, and allows server-initiated clarification prompts.
- **Separate API Service vs. Router-as-Gateway for POC:** Resolved — Router Service owns both WebSocket gateway and orchestration (classification + HTTP worker dispatch) in a single NestJS service. Rationale: for POC simplicity, eliminates unnecessary abstraction layer (fewer Docker services, simpler deployment, one gateway). If future needs require independent scaling or multiple clients, the service boundary is clean and extraction is straightforward.