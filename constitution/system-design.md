# GameOnChat (GOC) — System Design Document

> **Status:** Living document. Last updated to reflect: ingestion pipeline complete (Fandom crawler,
> LlamaIndex chunker, OpenAI embedder); basic retriever live (`POST /retrieve`); agent services and
> router not yet built.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Services and Boundaries](#3-services-and-boundaries)
4. [Data Flow](#4-data-flow)
5. [Agent Definitions](#5-agent-definitions)
6. [Per-Agent Retriever Design](#6-per-agent-retriever-design)
7. [Data Model](#7-data-model)
8. [Technology Choices](#8-technology-choices)
9. [Inter-Service Communication](#9-inter-service-communication)
10. [Known Issues](#10-known-issues)
11. [Open Questions and Future Considerations](#11-open-questions-and-future-considerations)

---

## 1. Overview

**GameOnChat (GOC)** is a multi-agent Retrieval-Augmented Generation (RAG) chatbot for gamers.
Instead of one monolithic LLM trying to handle every gaming question, GOC routes each query to a
specialist agent that has the right knowledge base and reasoning style for the job.

### Problem it solves

Generic LLMs hallucinate game-specific details (lore timelines, system requirements, obscure
community recommendations). GOC grounds answers in real data scraped from authoritative sources
— Fandom wikis, PCGamingWiki, Steam, Metacritic — and routes queries to the agent best suited to
answer them.

### Who it is for

- Gamers who want accurate, in-depth lore answers without reading 50 wiki tabs.
- Players looking for personalized game recommendations that match their specific taste.
- PC gamers trying to determine whether their rig can run a specific title and at what settings.

### Current state

| Component | Status |
|---|---|
| Postgres + pgvector (Docker) | Done |
| Fandom MediaWiki crawler | Done |
| LlamaIndex SentenceSplitter chunker | Done |
| OpenAI `text-embedding-3-small` embedder (`384` dims) | Done |
| HNSW index (`vector_ip_ops`) | Done |
| Retriever service (`POST /retrieve`) | Done (basic — single DB, `game_id` filter only; `filters.universe` & per-agent deployment in M1) |
| Router Service (`goc-router-agent` — WebSocket gateway + orchestration) | Not started |
| Session Service (`goc-session-service` + `goc-db-sessions` — persistent chat history) | Not started |
| Lore Keeper Agent (`goc-lore-agent`) | Done |
| Gameplay Recommender Agent (`goc-recommender-agent`) | Not started |
| Hardware & Tech Support Agent (`goc-hardware-agent`) | Not started |
| Reranker Service (`goc-reranker`) | Not started |
| CLI Chat Client | Not started |

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            CLI Chat Client                              │
│                (Node.js, readline/inquirer, session_id)                 │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │  WS /ws?session_id=<id>
                               │  send: { type:"message", content }
                               │  recv: { type:"response"|"chunk"|"clarification"|"error", ... }
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   ROUTER SERVICE — goc-router-agent :3000               │
│            (NestJS + Fastify + @nestjs/websockets + LangChain.js)       │
│  • WebSocket gateway (socket.io): persistent chat per session_id        │
│  • Auth (API key), rate limiting, structured logging                    │
│  • Fetches/persists conversation history via goc-session-service :3021  │
│  • Intent classification (zero-shot, GPT-4o-mini)                       │
│  • HTTP/1.1 REST dispatch (POST /chat) to standalone worker agents      │
│  • GET /health — probes session svc, workers, retrievers, reranker, DBs │
└─────────┬──────────────────────────┬──────────────────────────┬─────────┘
          │ HTTP POST /chat          │ HTTP POST /chat          │ HTTP POST /chat
          ▼                          ▼                          ▼
┌─────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────────┐
│   goc-lore-agent    │  │  goc-recommender-agent  │  │   goc-hardware-agent    │
│       :3011         │  │          :3012          │  │          :3013          │
│ (NestJS + Fastify   │  │   (NestJS + Fastify     │  │   (NestJS + Fastify     │
│  + LangChain.js)    │  │    + LangChain.js)      │  │    + LangChain.js)      │
│ POST /chat, /health │  │  POST /chat, /health    │  │  POST /chat, /health    │
└─────────┬───────────┘  └────────────┬────────────┘  └────────────┬────────────┘
          │                           │                            │
          │ POST /retrieve            │ POST /retrieve             │ POST /retrieve
          ▼                           ▼                            ▼
┌─────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────────┐
│ goc-retriever-lore  │  │goc-retriever-recommender│  │ goc-retriever-hardware  │
│       :3001         │  │          :3002          │  │          :3003          │
│  (goc-rag-retriever │  │   (goc-rag-retriever    │  │   (goc-rag-retriever    │
│   384 dims, pgvector│  │    384 dims, pgvector   │  │    384 dims, pgvector   │
│   HNSW <#>)         │  │    HNSW <#>)            │  │    HNSW <#>)            │
└─────────┬───────────┘  └────────────┬────────────┘  └────────────┬────────────┘
          │ TCP                       │ TCP                        │ TCP
          ▼                           ▼                            ▼
┌─────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────────┐
│    goc-db-lore      │  │   goc-db-recommender    │  │    goc-db-hardware      │
│       :5432         │  │          :5433          │  │          :5434          │
│ Postgres 16+pgvector│  │  Postgres 16+pgvector   │  │  Postgres 16+pgvector   │
│  VECTOR(384)        │  │  VECTOR(384)            │  │  VECTOR(384)            │
└─────────────────────┘  └─────────────────────────┘  └─────────────────────────┘

  Router Service also calls (over HTTP/1.1 REST):
    • goc-session-service :3021 — /sessions, /sessions/:id/messages → TCP → goc-db-sessions :5435 (Postgres 16)

  Worker Agents also call (over HTTP/1.1 REST):
    • goc-reranker :3020 — POST /rerank { query, candidates, top_k } (Cohere, toggleable via RERANKER_ENABLED)
    • OpenAI / Anthropic LLM APIs — GPT-4o / GPT-4o-mini / claude-sonnet-4-6

──────────────────── OFFLINE INGESTION PIPELINE ─────────────────────────

  CSV/API/Wiki sources  (targeted to per-agent DB via POSTGRES_* / DATABASE_URL)
       │
       ▼
  load-initial-games.js   (upserts t_games)
       │
       ▼
  wiki-scraper-script.js  (Fandom MediaWiki API → t_fandom_documents)
       │
       ▼
  document-chunker.js     (LlamaIndex SentenceSplitter → t_fandom_document_chunks)
       │
       ▼
  embedder.js             (OpenAI text-embedding-3-small, 384 dims → chunk.embedding)
```

---

## 3. Services and Boundaries

### 3.1 CLI Chat Client

| | |
|---|---|
| **Responsibility** | Terminal-based UI. Opens a persistent WebSocket connection to the Router Service. Sends user messages as `message` events. Displays `response`, `chunk`, `clarification`, and `error` events from the server. |
| **Does NOT own** | Routing, retrieval, generation, session state (`session_id` is sent at connect time; state is persisted in `goc-session-service` via the Router Service). |
| **Tech stack** | Node.js, `readline` or `inquirer`, `socket.io-client` |
| **Interface** | `WS /ws?session_id=<id>` on the Router Service (`goc-router-agent:3000`) |

### 3.2 Router Service (`goc-router-agent`, port `3000`)

| | |
|---|---|
| **Responsibility** | Single entry point for all clients. Owns WebSocket gateway (socket.io) for persistent chat sessions. Enforces auth (API key) and rate limiting. Fetches recent conversation history and persists new turns via `goc-session-service` (`:3021`). Performs zero-shot intent classification. Dispatches queries (including fetched `conversation_history`) over HTTP/1.1 REST (`POST /chat`) to standalone worker agent microservices and aggregates responses. Logs all message/response pairs with `session_id`, `route`, `latency_ms`, and `tokens_used`. |
| **Does NOT own** | Persistent session storage, retrieval, generation of final answers, reranking. |
| **Tech stack** | Node.js, NestJS, Fastify adapter, `@nestjs/websockets`, socket.io, LangChain.js |
| **LLM** | GPT-4o-mini (or `claude-haiku-4-5`) — fast, cheap, strong at structured JSON output for classification |
| **Exposed endpoints** | `WS /ws?session_id=<id>` (persistent chat), `GET /health` (probes Session Service, worker agents, agent retrievers, Reranker, and their DBs) |

**WebSocket protocol (`WS /ws?session_id=<id>`)**

```
Client connects:  WS /ws?session_id=abc123

Client → Server  (event: "message"):
  { content: string }

Server → Client  (event: "response"):
  { content: string, agent_used: "LORE" | "RECOMMENDATION" | "HARDWARE" | "GENERAL_CHAT", sources?: ChunkResult[] }

Server → Client  (event: "chunk"):
  { content: string }  — one event per streamed token (future streaming support)

Server → Client  (event: "clarification"):
  { message: string }  — emitted when router confidence < 0.7; client must reply with a "message" event

Server → Client  (event: "error"):
  { message: string }
```

**Routing classification schema:**

```json
{ "route": "LORE" | "RECOMMENDATION" | "HARDWARE" | "GENERAL_CHAT", "confidence": 0.0–1.0 }
```

If `confidence < 0.7`, the Router Service emits a `clarification` event before routing.

### 3.3 Session Service (`goc-session-service`, port `3021`)

| | |
|---|---|
| **Responsibility** | Single source of truth for chat sessions and persistent conversation history. Creates, lists, retrieves, and deletes sessions, appends/queries ordered conversation turns (including optional `agent_used` and `sources` metadata) backed by `goc-db-sessions` (`:5435`), and assembles **token-budgeted, metadata-stripped context** (`GET /sessions/:sessionId/context`) combining an asynchronously maintained rolling `summary` of older turns with the most recent raw turns. Keeps `goc-router-agent` and all worker agents stateless across restarts and horizontal scaling, bounds internal payloads to ~5–20 KB, and serves session CRUD/history queries proxied for `goc-web` in Milestone 6. |
| **Does NOT own** | WebSocket connections, intent routing, retrieval, reranking, answer generation. |
| **Tech stack** | Node.js, NestJS, Fastify adapter, `pg` (node-postgres), PostgreSQL 16 (`goc-db-sessions`), OpenAI SDK (`GPT-4o-mini` for async rolling summaries) |
| **Exposed endpoints** | `POST /sessions`, `GET /sessions`, `GET /sessions/:sessionId`, `DELETE /sessions/:sessionId`, `GET /sessions/:sessionId/messages?limit=<N>`, `GET /sessions/:sessionId/context?max_turns=<N>&max_tokens=<T>`, `POST /sessions/:sessionId/messages`, `GET /health` |
| **Interface** | Called by Router Service over HTTP/1.1 REST; connects over TCP to `goc-db-sessions` (`:5435`). Worker agents do **not** call `goc-session-service` directly — the Router fetches bounded context and forwards `conversation_summary` + `conversation_history` in `POST /chat` so workers remain decoupled and independently testable. |

**Key Session Service contracts:**

```
POST /sessions
  Request:  { session_id?: string, title?: string }
  Response: { id: string, title: string | null, created_at: string, updated_at: string }

GET /sessions/:sessionId/messages?limit=50
  Response: { messages: Array<{ id: number, role: "user" | "assistant", content: string, agent_used?: string, sources?: ChunkResult[], created_at: string }> }

GET /sessions/:sessionId/context?max_turns=10&max_tokens=2000
  Response: {
    conversation_summary?: string,
    conversation_history: Array<{ role: "user" | "assistant", content: string }>
  }

POST /sessions/:sessionId/messages
  Request:  { role: "user" | "assistant", content: string, agent_used?: string, sources?: ChunkResult[] }
  Response: { id: number, session_id: string, role: string, content: string, agent_used?: string, sources?: ChunkResult[], created_at: string }
```

### 3.4 Worker Agents (`goc-lore-agent :3011`, `goc-recommender-agent :3012`, `goc-hardware-agent :3013`)

Each specialist worker agent lives in its own repository and runs as a **standalone NestJS + Fastify HTTP microservice** wrapping a self-contained LangChain.js agent. See [Section 5](#5-agent-definitions) for per-agent detail.

| | |
|---|---|
| **Shared responsibility** | Expose `POST /chat` and `GET /health`. Receive a user message + optional `session_id`, `conversation_summary`, and bounded `conversation_history` over HTTP/1.1 REST from the Router Service (or directly in standalone dev/testing), call its dedicated per-agent Retriever for relevant chunks, optionally call the Reranker, construct a grounded prompt with context, call the generation LLM, and return a structured JSON answer. |
| **Does NOT own** | Routing decisions, persistent session state, direct calls to `goc-session-service`, WebSocket connections, embedding, vector indexing. |
| **Tech stack** | Node.js, NestJS, Fastify adapter, LangChain.js |
| **Exposed endpoints** | `POST /chat`, `GET /health` |
| **Interface** | Called by Router Service over HTTP/1.1 REST (`POST /chat`); calls its dedicated Retriever (`POST /retrieve`) and Reranker (`POST /rerank`) via HTTP |

**POST /chat (standard worker agent contract):**

```
Request:  {
  message: string,                       // max 4,000 chars
  session_id?: string,
  conversation_summary?: string,         // optional rolling summary of older turns (max 2,000 chars)
  conversation_history?: Array<{         // bounded recent window (max 20 turns, max 4,000 chars/turn)
    role: "user" | "assistant",
    content: string
  }>
}
Response: { content: string, sources?: ChunkResult[] }
```

### 3.5 Per-Agent Retriever Services (`goc-retriever-lore :3001`, `goc-retriever-recommender :3002`, `goc-retriever-hardware :3003`)

| | |
|---|---|
| **Responsibility** | Dedicated per-agent retrieval instances deployed from the shared `goc-rag-retriever` codebase, each configured via env vars (`POSTGRES_*` or `DATABASE_URL`, `EMBEDDING_DIMENSIONS=384`) pointing to its own Postgres+pgvector database. Embeds queries at `384` dims, executes pgvector HNSW inner-product similarity search, and applies optional metadata/domain filters (`game_id`, `filters.universe`, etc.). No `agent_namespace` column or request field is needed — the database itself is the isolation boundary. |
| **Does NOT own** | Reranking, generation, routing, ingestion. |
| **Tech stack** | Node.js, NestJS, `pg` (node-postgres), OpenAI SDK, pgvector, Opossum, p-retry |
| **Exposed endpoints** | `POST /retrieve` — see [Section 6](#6-per-agent-retriever-design) for full schema; `GET /health` |

### 3.6 Reranker Service (`goc-reranker`, port `3020`)

| | |
|---|---|
| **Responsibility** | Cross-encoder reranking of retriever candidates before they are passed to the agent LLM. |
| **Does NOT own** | Embedding, vector search, generation. |
| **Tech stack** | Node.js, NestJS, Fastify adapter, Cohere SDK (initial); self-hosted `cross-encoder/ms-marco-MiniLM-L-6-v2` (future cost optimization) |
| **Exposed endpoints** | `POST /rerank`, `GET /health` |

**POST /rerank**

```
Request:  { query: string, candidates: [{ text: string, metadata: object }], top_k: number }
Response: { results: [{ text: string, metadata: object, score: number }] }
```

### 3.7 Databases (`goc-db-lore :5432`, `goc-db-recommender :5433`, `goc-db-hardware :5434`, `goc-db-sessions :5435`)

| | |
|---|---|
| **Responsibility** | Isolated persistent PostgreSQL 16 storage per bounded context: three Postgres+pgvector instances for each agent's knowledge base and `VECTOR(384)` embeddings, plus a dedicated relational Postgres instance (`goc-db-sessions`) for chat sessions and message history. |
| **Does NOT own** | Application logic, routing, generation. |
| **Tech stack** | PostgreSQL 16 + pgvector (`pgvector/pgvector:pg16`) for agent DBs; standard PostgreSQL 16 (`postgres:16`) for `goc-db-sessions` |
| **Interface** | Direct TCP connections only from each DB's owning service (paired Retriever Service + offline ingestion scripts for agent DBs; `goc-session-service` for `goc-db-sessions`). No other service connects to a DB directly. |

---

## 4. Data Flow

A complete trace from user typing a question to receiving an answer:

```
Step 1: User types a message in the CLI Chat Client.
        CLI sends WebSocket event "message" on existing connection (session_id: "abc123"):
        { content: "Why did Malenia fight Radahn?" }

Step 2: Router Service (goc-router-agent:3000) receives the request.
        - Calls Session Service (goc-session-service:3021) over HTTP/1.1 REST:
          GET  http://goc-session-service:3021/sessions/abc123/context?max_turns=10&max_tokens=2000
          (returns bounded { conversation_summary?, conversation_history } with sources stripped,
           auto-creating the session if needed)
        - Persists the incoming user turn:
          POST http://goc-session-service:3021/sessions/abc123/messages
          { role: "user", content: "Why did Malenia fight Radahn?" }

Step 3: Router Service classifies intent using LangChain.js + GPT-4o-mini.
        - Builds prompt: "Route the following gaming query..." + user message.
        - Calls GPT-4o-mini.
        - Receives: { "route": "LORE", "confidence": 0.97 }

Step 4: Router Service dispatches to the Lore Keeper Agent over HTTP/1.1 REST,
        forwarding the bounded context so worker agents remain stateless and decoupled.
        POST http://goc-lore-agent:3011/chat {
          message: "Why did Malenia fight Radahn?",
          session_id: "abc123",
          conversation_summary: "...",
          conversation_history: [...]
        }

Step 5: Lore Keeper Agent — Query Expansion (optional, Milestone 5).
        - Rewrites query for better semantic matching:
          "Malenia Radahn battle Scarlet Rot Elden Ring lore"

Step 6: Lore Keeper Agent calls its dedicated Retriever (goc-retriever-lore:3001).
        POST http://goc-retriever-lore:3001/retrieve {
          query: "Why did Malenia fight Radahn in Elden Ring?",
          filters: { universe: "Elden Ring" },
          top_k: 20
        }

Step 7: goc-retriever-lore embeds the query via OpenAI text-embedding-3-small (384 dims).
        Executes pgvector HNSW search against goc-db-lore, filtering t_games.title
        case-insensitively (ILIKE) on filters.universe ("Elden Ring").
        Returns top 20 chunks ranked by inner product similarity score.

Step 8: goc-retriever-lore returns chunks to the Lore Keeper Agent.
        [{ text: "Malenia, Blade of Miquella...", metadata: {...}, score: 0.91 }, ...]

Step 9: Lore Keeper Agent calls the Reranker Service (goc-reranker:3020, when RERANKER_ENABLED=true).
        POST http://goc-reranker:3020/rerank { query: "...", candidates: [...20 chunks...], top_k: 5 }
        Cohere cross-encoder re-scores and re-orders. Returns top 5 most relevant chunks.

Step 10: Lore Keeper Agent builds the final prompt.
         System: "You are a storytelling historian of game universes. Use ONLY the following
                  retrieved lore context to answer. Do not invent facts not present in the context."
         Context: [5 reranked chunks injected here]
         User: "Why did Malenia fight Radahn?"

Step 11: Lore Keeper Agent calls GPT-4o (large context, strong narrative reasoning).
         Receives the generated answer.

Step 12: Lore Keeper Agent returns HTTP 200 { content, sources } from POST /chat
         to the Router Service.

Step 13: Router Service persists the assistant turn via Session Service:
         POST http://goc-session-service:3021/sessions/abc123/messages
         { role: "assistant", content: "...", agent_used: "LORE", sources: [...] }
         Emits WebSocket event "response" to the client:
         { content: "...", agent_used: "LORE", sources: [...] }

Step 14: CLI receives the "response" event and displays it with "[Lore Keeper]" attribution.
         User can type /sources to see retrieved chunks.
```

**Latency budget (rough targets, not enforced):**

| Step | Expected latency |
|---|---|
| Session Service (Postgres read/write) | ~10–30 ms |
| Router Agent (GPT-4o-mini) | ~300–500 ms |
| Retriever (embed + pgvector) | ~200–400 ms |
| Reranker (Cohere API) | ~300–600 ms |
| Generation LLM (GPT-4o) | ~1–3 s |
| **Total end-to-end** | **~2–5 s** |

---

## 5. Agent Definitions

### 5.1 Lore Keeper (`goc-lore-agent`, port `3011`)

**Purpose:** Deep-dive historian for specific game universes. Answers lore questions like "Why did
Malenia fight Radahn?" or "What is the relationship between Sauron and the Nazgul?" Sourced
exclusively from Fandom wiki data and in-game text.

**Service:** Standalone NestJS + Fastify HTTP microservice exposing `POST /chat` and `GET /health`.

**LLM model:** GPT-4o

**Rationale:** Lore questions require synthesizing dense, inter-related narrative context across
multiple retrieved chunks. GPT-4o has a 128K context window and superior long-form narrative
reasoning compared to mini variants. The extra cost per call is justified because lore queries are
not the highest-volume path.

**System prompt core:** "You are a storytelling historian of game universes. Use ONLY the following
retrieved lore context to answer. Cite the source wiki page when relevant. Do not invent facts not
present in the context. If the answer is not in the context, say so explicitly."

**Tools exposed to the LangChain agent:**

| Tool | Description |
|---|---|
| `search_lore_database(universe, query)` | Calls `goc-retriever-lore` (`POST /retrieve`) with `filters: { universe }`. Returns retrieved (and optionally reranked) chunks. |
| `summarize_timeline_events(character_name, universe?)` | In Milestone 1, uses semantic retrieval via `goc-retriever-lore` (`POST /retrieve`) with a higher `top_k` (e.g., `20`, max `50`) and optional `filters.universe`, then calls the LLM to synthesize a chronological history. Full keyword/hybrid recall (`tsvector` + pgvector) is deferred to Milestone 5. |

**Data sources:**
- `goc-db-lore` (`t_games`, `t_fandom_documents`, `t_fandom_document_chunks`) — isolated at the database level via `goc-retriever-lore` (`:3001`)
- Metadata: `universe` (matched against `t_games.title`), `doc_type` (character, faction, item, dialogue, timeline), `source` (wiki page URL)

**Routing trigger:** `LORE` (dispatched by Router Service via `POST http://goc-lore-agent:3011/chat`)

---

### 5.2 Gameplay Recommender (`goc-recommender-agent`, port `3012`)

**Purpose:** Highly knowledgeable game curator. Answers nuanced taste queries like "I want a game
like Dark Souls but with a sci-fi setting and base building." Provides a "Why you'll like it"
justification grounded in retrieved review data and metadata.

**Service:** Standalone NestJS + Fastify HTTP microservice exposing `POST /chat` and `GET /health`.

**LLM model:** GPT-4o or `claude-sonnet-4-6`

**Rationale:** Recommendation requires nuanced multi-dimensional reasoning: matching genre tags,
interpreting community sentiment, and constructing a compelling narrative justification. High
reasoning capability is required. Either GPT-4o or Claude Sonnet 4.6 (`claude-sonnet-4-6`) are
valid choices; the final selection should be made after comparative evaluation on 20+ recommendation
queries. Both have strong instruction-following and large context windows.

**System prompt core:** "You are a highly knowledgeable game curator. Use the following retrieved
game data — metadata, reviews, and community sentiment — to give a personalized recommendation.
Always include a 'Why you'll like it' section grounded in the retrieved context."

**Tools exposed to the LangChain agent:**

| Tool | Description |
|---|---|
| `vector_search_games(query, filters)` | Calls `goc-retriever-recommender` (`POST /retrieve`) with optional metadata filters (genre, tags, release_year). |
| `fetch_current_price(game_id)` | Hits CheapShark API or Steam API for live pricing data. |
| `fetch_user_library(user_id)` | (Future) Looks up games the user owns to avoid re-recommending them. |

**Data sources:**
- `goc-db-recommender` (`t_fandom_document_chunks` + `t_game_metadata`) — isolated at the database level via `goc-retriever-recommender` (`:3002`)
- Metadata: `genre`, `tags`, `release_year`, `sentiment_score`, `platform`

**Routing trigger:** `RECOMMENDATION` (dispatched by Router Service via `POST http://goc-recommender-agent:3012/chat`)

---

### 5.3 Hardware and Tech Support Expert (`goc-hardware-agent`, port `3013`)

**Purpose:** Analyzes a user's PC specifications against game requirements. Provides a clear verdict
(Can Run / Cannot Run / Borderline) plus graphical settings recommendations. Sources data from
PCGamingWiki and benchmark hierarchy tables.

**Service:** Standalone NestJS + Fastify HTTP microservice exposing `POST /chat` and `GET /health`.

**LLM model:** GPT-4o-mini

**Rationale:** Hardware queries are highly factual and structured. The task is to compare two sets
of specifications and state a verdict — not to reason about narrative or nuance. GPT-4o-mini
handles this well at significantly lower cost and latency, and the structured output requirement
(verdict + settings) fits mini's strong instruction-following profile.

**System prompt core:** "You are an analytical PC hardware advisor. Use the retrieved specs and
benchmark data to assess whether the user's hardware meets the game's requirements. Always output
a clear verdict: Can Run / Cannot Run / Borderline. Include recommended graphical settings."

**Tools exposed to the LangChain agent:**

| Tool | Description |
|---|---|
| `check_sys_reqs(game_name)` | Calls `goc-retriever-hardware` (`POST /retrieve`) with `filters: { doc_type: "sys_reqs" }`. |
| `compare_hardware(user_component, required_component)` | Logic tool: compares a user's component against a minimum/recommended spec using the benchmark hierarchy. |

**Data sources:**
- `goc-db-hardware` (`t_fandom_document_chunks` + `t_sys_requirements`) — isolated at the database level via `goc-retriever-hardware` (`:3003`)
- PCGamingWiki known bugs and optimal settings pages
- GPU/CPU benchmark hierarchy data

**Routing trigger:** `HARDWARE` (dispatched by Router Service via `POST http://goc-hardware-agent:3013/chat`)

---

### 5.4 Router Agent (Orchestrator — inside `goc-router-agent`, port `3000`)

**Purpose:** Traffic director. Reads the user message and outputs a routing decision. This is the
only agent the user's message touches before being dispatched over HTTP (`POST /chat`) to a
specialist microservice.

**LLM model:** GPT-4o-mini (or `claude-haiku-4-5` as an alternative)

**Rationale:** Classification does not require deep reasoning. Speed and cost are the primary
constraints — this call happens on every single user message. GPT-4o-mini produces reliable
structured JSON output with zero-shot prompting.

**Routing schema:**

```json
{
  "route": "LORE" | "RECOMMENDATION" | "HARDWARE" | "GENERAL_CHAT",
  "confidence": 0.0
}
```

If `confidence < 0.7`, the Router Service emits a `clarification` event to prompt the user before routing.

**Routing logic (zero-shot prompt core):**

```
You are a routing agent for a gaming chatbot.
Read the user's message and output a JSON object:
{ "route": "LORE" | "RECOMMENDATION" | "HARDWARE" | "GENERAL_CHAT", "confidence": float 0-1 }

LORE: questions about game narrative, characters, factions, world history, lore.
RECOMMENDATION: requests for game suggestions, "games like X", taste matching.
HARDWARE: PC spec questions, system requirements, "can my PC run X", settings optimization.
GENERAL_CHAT: anything else (greetings, meta questions, out-of-scope queries).
```

---

## 6. Per-Agent Retriever Design

**Architecture decision: shared `goc-rag-retriever` NestJS codebase deployed as one retriever
service + one Postgres+pgvector database per agent, configured via env vars (`POSTGRES_*` or
`DATABASE_URL`).**

| Retriever Service | Port | Database | DB Port | Agent |
|---|---|---|---|---|
| `goc-retriever-lore` | `3001` | `goc-db-lore` | `5432` | `goc-lore-agent` (`:3011`) |
| `goc-retriever-recommender` | `3002` | `goc-db-recommender` | `5433` | `goc-recommender-agent` (`:3012`) |
| `goc-retriever-hardware` | `3003` | `goc-db-hardware` | `5434` | `goc-hardware-agent` (`:3013`) |

### Rationale

1. **Hard isolation at the database boundary:** No `agent_namespace` DB column or `namespace`
   request field is needed. No filter bug can leak one agent's documents into another agent's results.
2. **Single shared codebase:** All three retriever services run the exact same `goc-rag-retriever`
   NestJS codebase — only env vars (`POSTGRES_*` / `DATABASE_URL`, `PORT`, `EMBEDDING_DIMENSIONS=384`)
   differ per instance.
3. **Independent evolution:** Schemas, ingestion cadences, and HNSW tuning parameters can evolve
   independently per agent without impacting other agents.
4. **Clean Reranker composition:** `goc-reranker` (`:3020`) slots cleanly between each agent's
   retriever call and generation LLM.
5. **Uniform embeddings:** All agents standardize on `text-embedding-3-small` at `384` dims
   (`EMBEDDING_DIMENSIONS=384`) for M0–M4 (upgrading to `1536` dims is tracked in the Icebox).

### POST /retrieve — Request/Response Schema

**Request:**

```json
{
  "query": "Why did Malenia fight Radahn?",
  "top_k": 20,
  "game_id": 2,
  "filters": {
    "universe": "Elden Ring"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | The natural-language query to embed (at `384` dims) and search. |
| `top_k` | integer (1–50) | No | Number of results to return. Default: `5` (higher values such as `20`, up to `50`, are used by tools like `summarize_timeline_events`). |
| `game_id` | integer | No | Optional direct filter on `t_games.id`. |
| `filters` | object | No | Optional metadata/domain filters (`{ universe?: string, ... }`). For Milestone 1, `filters.universe` matches `t_games.title` case-insensitively (`ILIKE`). Additional filters (`doc_type`, `genre`, etc.) are added in Milestones 3–4 per agent DB. |

**Response:**

```json
{
  "results": [
    {
      "text": "Malenia, Blade of Miquella, sought to prevent the spread...",
      "metadata": {
        "universe": "Elden Ring",
        "doc_type": "character",
        "source": "https://eldenring.fandom.com/wiki/Malenia"
      },
      "score": 0.913
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `results` | array | Ranked list of matching chunks. |
| `results[].text` | string | The raw chunk text. |
| `results[].metadata` | object | Metadata stored alongside the chunk (universe, doc_type, source URL, etc.). |
| `results[].score` | float | Similarity score: inner product `(embedding <#> query_embedding) * -1`. Higher is more similar. |

### Current retriever limitations (to be resolved in Milestone 1)

The Milestone 0 `POST /retrieve` implementation currently supports `game_id` (integer) as the only
filter against a single DB. Milestone 1 adds `filters.universe` (case-insensitive `ILIKE` match
against `t_games.title`) and deploys `goc-rag-retriever` as `goc-retriever-lore` (`:3001`) backed
by `goc-db-lore` (`:5432`) (see [Section 10](#10-known-issues)).

---

## 7. Data Model

Each agent owns an isolated PostgreSQL 16 + pgvector database (`goc-db-lore :5432`,
`goc-db-recommender :5433`, `goc-db-hardware :5434`), and the Session Service owns a dedicated
PostgreSQL 16 relational database (`goc-db-sessions :5435`). Because each database is its own
isolation boundary, no `agent_namespace` column is needed on any table.

### Existing tables (`goc-db-lore` — Milestone 0 schema)

**`t_games`** — Registry of all games in the knowledge base.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | Referenced by all other tables. |
| `title` | VARCHAR(255) | Human-readable game title. Matched case-insensitively (`ILIKE`) by `filters.universe`. |
| `fandom_url` | VARCHAR(255) UNIQUE | MediaWiki `api.php` endpoint URL. Used as natural dedup key. |
| `last_time_scraped` | TIMESTAMP | Updated by the scraper. Drives oldest-first scraping order. |

**`t_fandom_documents`** — Raw scraped wiki pages, one row per wiki page.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | |
| `game_id` | BIGINT FK | References `t_games.id`. Cascades on delete. |
| `title` | VARCHAR(255) | Wiki page title. |
| `source` | VARCHAR(255) | URL of the wiki page. |
| `text` | TEXT | Cleaned plain text (wikitext stripped, rendered by wikiparser-node). |
| `date_added` | TIMESTAMP | |
| `author` | VARCHAR(255) | |
| `category` | VARCHAR(255) | |
| `created_at` | TIMESTAMP | |

**`t_fandom_document_chunks`** — Embedded chunks, one row per chunk.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | |
| `doc_id` | BIGSERIAL FK | References `t_fandom_documents.id`. Cascades on delete. |
| `game_id` | BIGINT FK | Denormalized for query performance. References `t_games.id`. |
| `chunk` | JSONB | `{ text: string, metadata: { ... } }` — LlamaIndex node format. |
| `embedding` | `VECTOR(384)` | `text-embedding-3-small` at `384` dims (`EMBEDDING_DIMENSIONS=384`) — canonical for M0–M4. Upgrading to `VECTOR(1536)` is tracked in the Icebox. |
| `created_at` | TIMESTAMP | |

**HNSW index:**
```sql
CREATE INDEX ON t_fandom_document_chunks
  USING hnsw (embedding vector_ip_ops)
  WITH (m = 16, ef_construction = 128);
```
The `vector_ip_ops` operator class means all similarity queries must use the `<#>` (inner product)
operator, not `<->` (L2) or `<=>` (cosine).

### Session tables (`goc-db-sessions` — Milestone 2 schema)

**`t_sessions`** — Chat session metadata owned by `goc-session-service`.

| Column | Type | Notes |
|---|---|---|
| `id` | VARCHAR(128) PK | Client-supplied or server-generated `session_id` (UUID/slug). |
| `title` | VARCHAR(255) | Optional human-readable title (used by `goc-web` in Milestone 6). |
| `summary` | TEXT | Nullable. Rolling summary of earlier turns maintained asynchronously via `GPT-4o-mini` (capped at 2,000 chars). |
| `summarized_up_to_message_id` | BIGINT | Nullable. Highest `t_session_messages.id` folded into `summary`. |
| `created_at` | TIMESTAMPTZ | Defaults to `NOW()`. |
| `updated_at` | TIMESTAMPTZ | Updated whenever a message is appended; drives recent-first session listing. |

**`t_session_messages`** — Ordered conversation turns per session.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | Monotonic ordering within a session. |
| `session_id` | VARCHAR(128) FK | References `t_sessions.id`. Cascades on delete. |
| `role` | VARCHAR(20) | `'user'` or `'assistant'`. |
| `content` | TEXT | Message text. |
| `agent_used` | VARCHAR(50) | Nullable. Set on assistant turns (`'LORE'`, `'RECOMMENDATION'`, `'HARDWARE'`, `'GENERAL_CHAT'`). |
| `sources` | JSONB | Nullable. Retrieved `ChunkResult[]` citations for assistant turns. |
| `created_at` | TIMESTAMPTZ | Defaults to `NOW()`. |

**Index:** `CREATE INDEX idx_session_messages_session_id_id ON t_session_messages (session_id, id DESC);` for fast last-*N* window queries.

### Per-agent tables to add in Milestones 3–4

**`t_game_metadata`** (in `goc-db-recommender`) — Structured game metadata for the Gameplay Recommender.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | |
| `game_id` | BIGINT FK | References `t_games.id`. |
| `genre` | VARCHAR(100) | |
| `tags` | TEXT[] | Array of community/genre tags. |
| `developer` | VARCHAR(255) | |
| `publisher` | VARCHAR(255) | |
| `release_year` | INT | |
| `platform` | TEXT[] | e.g., `['PC', 'PS5']` |
| `metacritic_score` | SMALLINT | |
| `steam_app_id` | BIGINT | For live price lookups. |

**`t_sys_requirements`** (in `goc-db-hardware`) — Structured PC requirements for the Hardware Agent.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | |
| `game_id` | BIGINT FK | References `t_games.id`. |
| `min_cpu` | VARCHAR(255) | |
| `min_gpu` | VARCHAR(255) | |
| `min_ram_gb` | INT | |
| `min_storage_gb` | INT | |
| `rec_cpu` | VARCHAR(255) | |
| `rec_gpu` | VARCHAR(255) | |
| `rec_ram_gb` | INT | |
| `rec_storage_gb` | INT | |
| `os` | VARCHAR(50) | e.g., `'Windows 11'` |
| `source_url` | VARCHAR(255) | PCGamingWiki page. |

---

## 8. Technology Choices

| Decision | Choice | Rationale |
|---|---|---|
| **LLM provider** | OpenAI (GPT-4o, GPT-4o-mini) | Strong JSON output, large context (128K on 4o), well-documented tool-calling API, established reliability. Claude models (`claude-sonnet-4-6`, `claude-haiku-4-5`) are evaluated alternatives for the Recommender and Router. |
| **Embedding model** | `text-embedding-3-small` (`384` dims, `EMBEDDING_DIMENSIONS=384`) | Canonical for M0–M4. Keeps HNSW indexes compact and fast while maintaining strong semantic retrieval quality. Already in use across ingestion and retriever. Upgrading to `1536` dims is tracked in the Icebox. |
| **Vector database** | PostgreSQL 16 + pgvector (one instance per agent) | Avoids a separate vector DB service (Pinecone, Weaviate). Per-agent DB instances (`goc-db-lore`, `goc-db-recommender`, `goc-db-hardware`) give hard data isolation, independent schemas, and independent HNSW tuning. |
| **HNSW index operator** | `vector_ip_ops` (inner product `<#>`) | Already in use. All retrieval queries must use `<#>`. Do NOT mix operators — using `<->` or `<=>` against a `vector_ip_ops` index will do a full scan. |
| **Agent framework** | LangChain.js | Provides chains, tool definitions, memory, and ReAct loop primitives. Chosen over LlamaIndex.ts for the agent layer (LlamaIndex.ts is used for the ingestion chunker only) because LangChain has stronger agent tooling (tool-calling, ReAct, self-reflection patterns). |
| **Service & gateway framework** | NestJS + Fastify adapter (resolved) | Used consistently across the Router Service (`goc-router-agent`), Session Service (`goc-session-service`), standalone worker agent microservices (`goc-lore-agent`, `goc-recommender-agent`, `goc-hardware-agent`), Retriever instances (`goc-rag-retriever`), and Reranker (`goc-reranker`). Provides structured DI, testability, and Fastify performance. |
| **Retriever DB client & resilience** | node-postgres (`pg`) + Opossum + p-retry | `pg` Pool handles connection management; Opossum circuit breaker + p-retry provide resilient DB queries. |
| **Reranking** | Cohere Rerank API (cross-encoder) | Fastest to integrate. Cohere's `rerank-english-v3.0` model is a strong general-purpose cross-encoder. Self-hosted `cross-encoder/ms-marco-MiniLM-L-6-v2` is the cost-optimized fallback once volume justifies it. |
| **Ingestion chunker** | LlamaIndex `SentenceSplitter` | Sentence-aware splitting preserves semantic coherence in lore text. Already implemented. |
| **Session/memory** | `goc-session-service` (`:3021`) backed by PostgreSQL 16 (`goc-db-sessions :5435`) | Persists full history outside `goc-router-agent` and assembles token-budgeted, metadata-stripped context (`GET /sessions/:id/context`) combining an async rolling `summary` (`GPT-4o-mini`) with recent turns. Router forwards `conversation_summary` + bounded `conversation_history` in `POST /chat` (~5–20 KB cap) so worker agents stay decoupled. Optional Redis read-through caching is deferred to multi-user production. |

---

## 9. Inter-Service Communication

### Protocol

The CLI ↔ Router Service channel uses **WebSockets** (socket.io). All internal service-to-service
communication (**Router Service → Session Service**, **Router Service → Worker Agents**, **Worker
Agent → Retriever**, **Worker Agent → Reranker**) uses **HTTP/1.1 REST** with JSON payloads. No
message queues or gRPC in M1–M4 (adds operational complexity without measurable latency benefit at
this scale).

### Canonical Port Map

| Service | Port | Role |
|---|---|---|
| `goc-router-agent` | `3000` | WebSocket gateway, intent classifier, HTTP dispatcher (stateless) |
| `goc-retriever-lore` | `3001` | Lore Keeper retriever (`goc-rag-retriever`) |
| `goc-retriever-recommender` | `3002` | Gameplay Recommender retriever (`goc-rag-retriever`) |
| `goc-retriever-hardware` | `3003` | Hardware Expert retriever (`goc-rag-retriever`) |
| `goc-lore-agent` | `3011` | Lore Keeper standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-recommender-agent` | `3012` | Gameplay Recommender standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-hardware-agent` | `3013` | Hardware Expert standalone NestJS + Fastify agent (`POST /chat`, `GET /health`) |
| `goc-reranker` | `3020` | Cross-encoder reranker (`POST /rerank`, `GET /health`) |
| `goc-session-service` | `3021` | Persistent session, token-budgeted context assembly, and rolling summary service (`/sessions`, `/sessions/:id/context`, `/sessions/:id/messages`, `GET /health`) |
| `goc-db-lore` | `5432` | Postgres 16 + pgvector for Lore Keeper (`VECTOR(384)`) |
| `goc-db-recommender` | `5433` | Postgres 16 + pgvector for Gameplay Recommender (`VECTOR(384)`) |
| `goc-db-hardware` | `5434` | Postgres 16 + pgvector for Hardware Expert (`VECTOR(384)`) |
| `goc-db-sessions` | `5435` | Postgres 16 for Session Service (`t_sessions`, `t_session_messages`) |

### Call graph

```
CLI Chat Client
  ⇄ WS /ws?session_id=<id> ⇄ goc-router-agent (:3000 — WebSocket gateway)
      → HTTP GET /sessions/:id/context?max_turns=10&max_tokens=2000 → goc-session-service (:3021) → goc-db-sessions (:5435)
      ← bounded { conversation_summary?, conversation_history }
      → [internal] Router intent classification (LangChain.js + GPT-4o-mini)
      → HTTP POST /chat (with conversation_summary + conversation_history) → Standalone Worker Agent (:3011 / :3012 / :3013)
          → HTTP POST /retrieve → Dedicated Retriever (:3001 / :3002 / :3003) → Per-Agent DB (:5432 / :5433 / :5434)
          ← candidate chunks
          → HTTP POST /rerank → goc-reranker (:3020, when RERANKER_ENABLED=true)
          ← reranked chunks
          → LLM generation (OpenAI / Anthropic)
      ← HTTP 200 { content, sources? }
      → HTTP POST /sessions/:id/messages (assistant turn + sources) → goc-session-service (:3021)
  ← emit "response" { content, agent_used, sources }
```

### Error handling

| Failure | Handling |
|---|---|
| Session Service HTTP error / timeout | Router retries twice on transient 5xx/network error. If still unavailable on read, degrade gracefully with empty `conversation_history: []` and log a warning; on write failure, log the error and still emit the generated `response` to the client. |
| Worker agent HTTP error / timeout | Router retries once on transient 5xx/network error; if still unavailable, emits a user-friendly `error` event to the CLI and logs `session_id` + `route`. |
| Retriever returns empty results | Agent continues with empty context; LLM instructed to respond "I don't have enough information in my knowledge base to answer this." Do not hallucinate. |
| Retriever HTTP error (4xx/5xx) | p-retry: 2 retries in agent layer (3 retries in retriever → Postgres with exponential backoff starting at 200 ms). Opossum circuit breaker in retriever opens after 50% error rate over 5 calls; resets after 30 s. |
| Reranker unavailable | Fall through to un-reranked retriever results (degraded mode). Log warning. Do not fail the request. |
| Router Agent LLM error | Default route to `GENERAL_CHAT` (safest fallback). Log error. |
| Generation LLM error | Worker agent returns 502/503; Router Service emits a user-friendly `error` event and logs `session_id` and `route`. |
| Postgres connection failure | Circuit breaker opens in the affected retriever (returns 503) or Session Service returns 503 (Router degrades history). Other databases remain completely unaffected. |

### Retry strategy

| Service hop | Retries | Backoff |
|---|---|---|
| Router Service → Session Service (`/sessions/*`) | 2 retries on transient 5xx / timeout | Exponential backoff, min 200 ms |
| Router Service → Worker Agent (`POST /chat`) | 1 retry on transient 5xx / timeout | Exponential backoff, min 300 ms |
| Worker Agent → Retriever (`POST /retrieve`) | 2 retries, factor 2, min 300 ms | p-retry in agent layer |
| Retriever → Postgres | 3 retries, factor 2, min 200 ms | p-retry + Opossum |
| Worker Agent → Reranker (`POST /rerank`) | 1 retry, then skip reranking | Graceful degradation |
| Router / Worker Agent → LLM | 2 retries on 429/503, then error | OpenAI SDK default + override |

### Health checks

The Router Service `GET /health` probes all downstream services:
- `GET /health` on the Session Service (`goc-session-service:3021`, verifying `goc-db-sessions:5435` via `SELECT 1`)
- `GET /health` on each deployed Worker Agent (`goc-lore-agent:3011`, `goc-recommender-agent:3012`, `goc-hardware-agent:3013`)
- `GET /health` on each deployed Retriever Service (`goc-retriever-lore:3001`, `goc-retriever-recommender:3002`, `goc-retriever-hardware:3003`)
- `GET /health` on the Reranker Service (`goc-reranker:3020`, when deployed)
- Postgres connectivity checks (`SELECT 1`) via each retriever's health probe across the per-agent databases (`goc-db-lore:5432`, `goc-db-recommender:5433`, `goc-db-hardware:5434`)

---

## 10. Known Issues

All Milestone 0 / Milestone 1 prerequisite bugs and gaps have been resolved:

- **Resolved — `FILTER_BY_GAMES` type coercion bug:** Fixed in `goc-dev-env/scripts/wiki-scraper-script.js` by trimming split IDs, treating empty strings as unset, and comparing with `String(game.id).trim()`.
- **Resolved — Hardcoded DB target in ingestion scripts:** All four ingestion scripts in `goc-dev-env/scripts/` now support `ENV_FILE`, `DATABASE_URL`, `POSTGRES_HOST`, and `POSTGRES_PORT`.
- **Resolved — Retriever `filters.universe` & `DATABASE_URL` support:** `goc-rag-retriever` now accepts `filters.universe` (case-insensitive `ILIKE` match against `t_games.title`) and optional `DATABASE_URL` pool config.

No blocking known issues remain before implementing `goc-lore-agent` (Milestone 1).

---

## 11. Open Questions and Future Considerations

### Unresolved decisions

| Question | Context | Impact |
|---|---|---|
| GPT-4o vs. `claude-sonnet-4-6` for the Recommender | Both are strong at nuanced multi-criteria reasoning. Cost and latency differ. | Evaluate on 20+ recommendation queries before committing. |
| Self-hosted reranker vs. Cohere | Cohere Rerank API is fast to ship; `ms-marco-MiniLM` is cheaper at scale. | Cost-sensitive decision. Start with Cohere; benchmark volume before switching. |
| Hot-session Redis caching | `goc-session-service` bounds payloads via token-budgeted context + async rolling summaries in `goc-db-sessions`. High multi-user concurrency may later benefit from a Redis read-through cache in front of Postgres. | Not a blocker for Milestone 2. Revisit before multi-user production launch. |
| Hybrid search (BM25 + semantic) | Named entities (character names, GPU model numbers) are retrieved poorly by semantic search alone. Postgres `tsvector` full-text search can complement pgvector. | Milestone 5 feature. Prioritize for Hardware Agent (exact component model matching) and upgrade Lore Keeper's `summarize_timeline_events` beyond M1 semantic top-k retrieval. |
| Graph-based retrieval for lore | Character/faction relationships are graph-structured. Multi-hop lore queries ("Who are all the factions that serve Malenia?") would benefit from graph traversal. | Exploratory — not in current roadmap. |

### Future work (Icebox — not in active M1–M6 roadmap)

- **Embedding dimension upgrade (`384` → `1536` dims):** Increase from `VECTOR(384)` to full `1536`-dim `text-embedding-3-small` embeddings (`EMBEDDING_DIMENSIONS=1536`) for higher retrieval quality before production launch.
- **Streaming responses:** Stream generation tokens via `chunk` WebSocket events from the Router
  Service to the CLI for lower perceived latency on long GPT-4o answers.
- **Multi-user production deployment:** Add Redis read-through caching in front of `goc-db-sessions`
  if session read throughput demands it, and Postgres connection pooling via PgBouncer per database.
- **Evaluation harness:** Automated retrieval quality scoring (MRR, nDCG) and generation quality
  scoring (RAGAS) on a labeled test set per agent. Target: 20+ queries per agent, retrieval
  recall >= 0.8 at top-5.
- **`fetch_user_library` tool:** Integrate with a user game library (Steam API) to avoid
  recommending games the user already owns.
- **Cost monitoring:** Track `tokens_used` per request in the Router Service logs. Aggregate by
  `agent_used` to measure per-agent LLM cost.
- **Observability:** Structured JSON logging (already planned), distributed tracing (e.g.,
  OpenTelemetry) for end-to-end latency breakdown across services.
- **RBAC / user accounts:** The current design assumes a single user. Multi-user requires
  `user_id` on `t_sessions` in `goc-db-sessions` and the `fetch_user_library` tool.
