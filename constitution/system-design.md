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
6. [Shared Retriever Design](#6-shared-retriever-design)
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
| OpenAI `text-embedding-3-small` embedder | Done |
| HNSW index (`vector_ip_ops`) | Done |
| Retriever service (`POST /retrieve`) | Done (basic — no namespace yet) |
| Router Agent | Not started |
| Lore Keeper Agent | Not started |
| Gameplay Recommender Agent | Not started |
| Hardware & Tech Support Agent | Not started |
| Reranker Service | Not started |
| API Service (HTTP gateway) | Not started |
| CLI Chat Client | Not started |

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLI Chat Client                            │
│              (Node.js, readline/inquirer, session_id)               │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  WS /ws?session_id=<id>
                            │  send: { type:"message", content }
                            │  recv: { type:"response"|"chunk"|"clarification"|"error", ... }
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         API Service                                 │
│    (NestJS + Fastify + @nestjs/websockets socket.io gateway)        │
│  • WebSocket gateway: persistent chat channel per session_id        │
│  • Session/memory management (window buffer per session_id)         │
│  • Auth (API key), rate limiting, structured logging                │
│  • GET /health — probes all downstream services                     │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  Internal call
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Router Agent                                 │
│          (LangChain.js — zero-shot JSON classification)             │
│  Output: { route: LORE | RECOMMENDATION | HARDWARE | GENERAL_CHAT } │
└──────┬──────────────┬─────────────────────┬────────────────────────-┘
       │              │                     │
       ▼              ▼                     ▼
┌──────────┐  ┌──────────────┐  ┌──────────────────────────┐
│  Lore    │  │  Gameplay    │  │  Hardware & Tech Support  │
│  Keeper  │  │  Recommender │  │  Expert                   │
│  Agent   │  │  Agent       │  │  Agent                    │
│(LangChain│  │ (LangChain   │  │ (LangChain.js)            │
│  .js)    │  │   .js)       │  │                           │
└────┬─────┘  └──────┬───────┘  └─────────────┬─────────────┘
     │               │                        │
     └───────────────┴────────────────────────┘
                            │  POST /retrieve { query, namespace, filters, top_k }
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Shared Retriever Service                         │
│                  (NestJS — goc-rag-retriever)                       │
│  • Embeds query via OpenAI text-embedding-3-small (1536 dims)       │
│  • pgvector HNSW similarity search (inner product <#>)              │
│  • Filters by agent_namespace + metadata                            │
│  • Returns: [{ text, metadata, score }]                             │
└──────────────────────────┬──────────────────────────────────────────┘
                           │  POST /rerank { query, candidates, top_k }
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Reranker Service                               │
│                   (Express — thin wrapper)                          │
│  • Cohere Rerank API (cross-encoder) — initial implementation       │
│  • Toggleable via RERANKER_ENABLED env var                          │
│  • Returns re-ordered candidates                                    │
└──────────────────────────┬──────────────────────────────────────────┘
                           │  Reranked context
                           ▼
                    [back to Agent LLM]
                           │  OpenAI API
                           ▼
                  ┌─────────────────┐
                  │   OpenAI API    │
                  │ GPT-4o / 4o-mini│
                  └─────────────────┘

─────────────────────────── DATA STORES ─────────────────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                  Postgres + pgvector (Docker)                       │
│  t_games | t_fandom_documents | t_fandom_document_chunks            │
│  + future: t_game_metadata | t_sys_requirements                     │
└─────────────────────────────────────────────────────────────────────┘

──────────────────── OFFLINE INGESTION PIPELINE ─────────────────────

  CSV/API/Wiki sources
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
  embedder.js             (OpenAI text-embedding-3-small → chunk.embedding)
```

---

## 3. Services and Boundaries

### 3.1 CLI Chat Client

| | |
|---|---|
| **Responsibility** | Terminal-based UI. Opens a persistent WebSocket connection to the API Service. Sends user messages as `message` events. Displays `response`, `chunk`, `clarification`, and `error` events from the server. |
| **Does NOT own** | Routing, retrieval, generation, session state (session_id is sent at connect time; state lives in the API Service). |
| **Tech stack** | Node.js, `readline` or `inquirer`, `socket.io-client` |
| **Interface** | `WS /ws?session_id=<id>` on the API Service |

### 3.2 API Service

| | |
|---|---|
| **Responsibility** | Single entry point for all clients. Exposes a WebSocket gateway (socket.io) for chat and an HTTP endpoint for health checks. Owns session/conversation memory (window buffer keyed by `session_id`). Enforces auth (API key) and rate limiting. Logs all message/response pairs with `session_id`, `route`, `latency_ms`, and `tokens_used`. |
| **Does NOT own** | Intent classification, retrieval, generation, reranking. |
| **Tech stack** | Node.js, NestJS, Fastify adapter, `@nestjs/websockets`, socket.io |
| **Exposed endpoints** | `WS /ws` (chat gateway), `GET /health` |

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

### 3.3 Router Agent

| | |
|---|---|
| **Responsibility** | Zero-shot intent classification. Reads the user message and conversation history, outputs a routing decision as structured JSON. |
| **Does NOT own** | Retrieval, generation of the final answer, session state. |
| **Tech stack** | Node.js, LangChain.js |
| **LLM** | GPT-4o-mini (fast, cheap, strong at structured JSON output) |
| **Interface** | Internal module call from API Service (not a separate HTTP service in phase 1; may be extracted later) |

**Routing output schema:**

```json
{ "route": "LORE" | "RECOMMENDATION" | "HARDWARE" | "GENERAL_CHAT", "confidence": 0.0–1.0 }
```

### 3.4 Worker Agents (Lore Keeper, Gameplay Recommender, Hardware Expert)

Each worker agent is a self-contained LangChain.js chain. See [Section 5](#5-agent-definitions) for per-agent detail.

| | |
|---|---|
| **Shared responsibility** | Receive a user query + conversation context, call the Retriever for relevant chunks, optionally call the Reranker, construct a prompt with context, call the generation LLM, return a structured answer. |
| **Does NOT own** | Routing decisions, session state, embedding, vector indexing. |
| **Tech stack** | Node.js, LangChain.js |
| **Interface** | Internal call from API Service; calls Retriever and Reranker via HTTP |

### 3.5 Shared Retriever Service

| | |
|---|---|
| **Responsibility** | One deployed service handling all retrieval. Embeds queries, executes pgvector similarity search, scopes results by `agent_namespace` and metadata filters. |
| **Does NOT own** | Reranking, generation, routing, ingestion. |
| **Tech stack** | Node.js, NestJS, `pg` (node-postgres), OpenAI SDK, pgvector |
| **Exposed endpoint** | `POST /retrieve` — see [Section 6](#6-shared-retriever-design) for full schema |

### 3.6 Reranker Service

| | |
|---|---|
| **Responsibility** | Cross-encoder reranking of retriever candidates before they are passed to the agent LLM. |
| **Does NOT own** | Embedding, vector search, generation. |
| **Tech stack** | Node.js, Express, Cohere SDK (initial); self-hosted `cross-encoder/ms-marco-MiniLM-L-6-v2` (future cost optimization) |
| **Exposed endpoint** | `POST /rerank` |

**POST /rerank**

```
Request:  { query: string, candidates: [{ text: string, metadata: object }], top_k: number }
Response: { results: [{ text: string, metadata: object, score: number }] }
```

### 3.7 Postgres + pgvector

| | |
|---|---|
| **Responsibility** | Persistent storage for all knowledge base data and vector embeddings. |
| **Does NOT own** | Application logic, routing, generation. |
| **Tech stack** | PostgreSQL 16, pgvector extension, Docker (`pgvector/pgvector:pg16`) |
| **Interface** | Direct TCP connections from Retriever Service and ingestion scripts only. No other service connects to the DB directly. |

---

## 4. Data Flow

A complete trace from user typing a question to receiving an answer:

```
Step 1: User types a message in the CLI Chat Client.
        CLI sends WebSocket event "message" on existing connection (session_id: "abc123"):
        { content: "Why did Malenia fight Radahn?" }

Step 2: API Service receives the request.
        - Loads conversation history for session_id "abc123" (window buffer, last N turns).
        - Appends the new message to history.
        - Forwards message + history to the Router Agent.

Step 3: Router Agent classifies intent.
        - Builds prompt: "Route the following gaming query..." + user message.
        - Calls GPT-4o-mini.
        - Receives: { "route": "LORE", "confidence": 0.97 }
        - Returns route to API Service.

Step 4: API Service dispatches to the Lore Keeper Agent.
        - Passes: { query, conversation_history, route: "LORE" }

Step 5: Lore Keeper Agent — Query Expansion (optional, Phase 3).
        - Rewrites query for better semantic matching:
          "Malenia Radahn battle Scarlet Rot Elden Ring lore" 

Step 6: Lore Keeper Agent calls the Shared Retriever.
        POST /retrieve {
          query: "Why did Malenia fight Radahn in Elden Ring?",
          namespace: "lore",
          filters: { universe: "Elden Ring" },
          top_k: 20
        }

Step 7: Retriever embeds the query via OpenAI text-embedding-3-small (1536 dims).
        Executes pgvector HNSW search scoped to namespace="lore" and game_id for Elden Ring.
        Returns top 20 chunks ranked by inner product similarity score.

Step 8: Retriever returns chunks to the Lore Keeper Agent.
        [{ text: "Malenia, Blade of Miquella...", metadata: {...}, score: 0.91 }, ...]

Step 9: Lore Keeper Agent calls the Reranker Service (when RERANKER_ENABLED=true).
        POST /rerank { query: "...", candidates: [...20 chunks...], top_k: 5 }
        Cohere cross-encoder re-scores and re-orders. Returns top 5 most relevant chunks.

Step 10: Lore Keeper Agent builds the final prompt.
         System: "You are a storytelling historian of game universes. Use ONLY the following
                  retrieved lore context to answer. Do not invent facts not present in the context."
         Context: [5 reranked chunks injected here]
         User: "Why did Malenia fight Radahn?"

Step 11: Lore Keeper Agent calls GPT-4o (large context, strong narrative reasoning).
         Receives the generated answer.

Step 12: Agent returns { response, sources } to the API Service.

Step 13: API Service appends the assistant turn to session history.
         Emits WebSocket event "response" to the client:
         { content: "...", agent_used: "LORE", sources: [...] }

Step 14: CLI receives the "response" event and displays it with "[Lore Keeper]" attribution.
         User can type /sources to see retrieved chunks.
```

**Latency budget (rough targets, not enforced):**

| Step | Expected latency |
|---|---|
| Router Agent (GPT-4o-mini) | ~300–500 ms |
| Retriever (embed + pgvector) | ~200–400 ms |
| Reranker (Cohere API) | ~300–600 ms |
| Generation LLM (GPT-4o) | ~1–3 s |
| **Total end-to-end** | **~2–5 s** |

---

## 5. Agent Definitions

### 5.1 Lore Keeper

**Purpose:** Deep-dive historian for specific game universes. Answers lore questions like "Why did
Malenia fight Radahn?" or "What is the relationship between Sauron and the Nazgul?" Sourced
exclusively from Fandom wiki data and in-game text.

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
| `search_lore_database(universe, query)` | Calls `POST /retrieve` with `namespace="lore"` and `filters.universe`. Returns reranked chunks. |
| `summarize_timeline_events(character_name)` | Retrieves all chunks mentioning the character, calls LLM to synthesize a chronological history. |

**Data sources:**
- `t_fandom_document_chunks` scoped to `agent_namespace = 'lore'`
- Metadata: `universe` (game title), `doc_type` (character, faction, item, dialogue, timeline), `source` (wiki page URL)

**Routing trigger:** `LORE` (from Router Agent)

---

### 5.2 Gameplay Recommender

**Purpose:** Highly knowledgeable game curator. Answers nuanced taste queries like "I want a game
like Dark Souls but with a sci-fi setting and base building." Provides a "Why you'll like it"
justification grounded in retrieved review data and metadata.

**LLM model:** GPT-4o or `claude-sonnet-4-6`

**Rationale:** Recommendation requires nuanced multi-dimensional reasoning: matching genre tags,
interpreting community sentiment, and constructing a compelling narrative justification. High
reasoning capability is required. Either GPT-4o or Claude Sonnet 4.6 (claude-sonnet-4-6[1m]) are
valid choices; the final selection should be made after comparative evaluation on 20+ recommendation
queries. Both have strong instruction-following and large context windows.

**System prompt core:** "You are a highly knowledgeable game curator. Use the following retrieved
game data — metadata, reviews, and community sentiment — to give a personalized recommendation.
Always include a 'Why you'll like it' section grounded in the retrieved context."

**Tools exposed to the LangChain agent:**

| Tool | Description |
|---|---|
| `vector_search_games(query, filters)` | Calls `POST /retrieve` with `namespace="recommender"` and optional filters (genre, tags, release_year). |
| `fetch_current_price(game_id)` | Hits CheapShark API or Steam API for live pricing data. |
| `fetch_user_library(user_id)` | (Future) Looks up games the user owns to avoid re-recommending them. |

**Data sources:**
- `t_fandom_document_chunks` scoped to `agent_namespace = 'recommender'`
- Future: `t_game_metadata` table with title, genre, tags, developer, release year, platform
- Metadata: `genre`, `tags`, `release_year`, `sentiment_score`, `platform`

**Routing trigger:** `RECOMMENDATION` (from Router Agent)

---

### 5.3 Hardware and Tech Support Expert

**Purpose:** Analyzes a user's PC specifications against game requirements. Provides a clear verdict
(Can Run / Cannot Run / Borderline) plus graphical settings recommendations. Sources data from
PCGamingWiki and benchmark hierarchy tables.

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
| `check_sys_reqs(game_name)` | Calls `POST /retrieve` with `namespace="hardware"` and `filters.doc_type="sys_reqs"`. |
| `compare_hardware(user_component, required_component)` | Logic tool: compares a user's component against a minimum/recommended spec using the benchmark hierarchy. |

**Data sources:**
- `t_fandom_document_chunks` scoped to `agent_namespace = 'hardware'`
- Future: `t_sys_requirements` structured table (game_id, min_cpu, min_gpu, min_ram_gb, rec_cpu, rec_gpu, rec_ram_gb)
- PCGamingWiki known bugs and optimal settings pages
- GPU/CPU benchmark hierarchy data

**Routing trigger:** `HARDWARE` (from Router Agent)

---

### 5.4 Router Agent (Orchestrator)

**Purpose:** Traffic director. Reads the user message and outputs a routing decision. This is the
only agent the user's message touches before being forwarded to a specialist.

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

If `confidence < 0.7`, the API Service should prompt the user for clarification before routing.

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

## 6. Shared Retriever Design

**Architecture decision: one retriever codebase, one deployed service, with `agent_namespace` column
and metadata filtering for per-agent scoping.**

### Rationale

1. Retrieval logic is identical across all agents — only which rows are searched differs.
2. Namespace isolation is a DB-level concern: an `agent_namespace` column + metadata filter is sufficient.
3. Separate retriever deployments per agent multiply Docker containers, env files, and health checks
   for zero architectural benefit.
4. The Reranker Service slots cleanly between the shared retriever output and each agent's LLM.
5. All agents use `text-embedding-3-small` at 1536 dims — no model divergence to justify separate services.

### POST /retrieve — Request/Response Schema

**Request:**

```json
{
  "query": "Why did Malenia fight Radahn?",
  "namespace": "lore",
  "filters": {
    "universe": "Elden Ring",
    "doc_type": "character"
  },
  "top_k": 20
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | The natural-language query to embed and search. |
| `namespace` | string | No | Agent namespace to scope results: `"lore"`, `"recommender"`, `"hardware"`. Omit to search all. |
| `filters` | object | No | Arbitrary metadata key/value pairs to AND-filter chunks (e.g., `universe`, `doc_type`, `game_id`). |
| `top_k` | integer (1–50) | No | Number of results to return. Default: 5. |

**Response:**

```json
{
  "results": [
    {
      "text": "Malenia, Blade of Miquella, sought to prevent the spread...",
      "metadata": {
        "universe": "Elden Ring",
        "doc_type": "character",
        "source": "https://eldenring.fandom.com/wiki/Malenia",
        "agent_namespace": "lore"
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
| `results[].metadata` | object | All metadata stored alongside the chunk (universe, doc_type, source URL, etc.). |
| `results[].score` | float | Similarity score: inner product `(embedding <#> query_embedding) * -1`. Higher is more similar. |

### Current retriever limitations (to be resolved)

The current `POST /retrieve` implementation uses `game_id` (integer) as the only filter and has no
`namespace` support. The `agent_namespace` column does not yet exist in `t_fandom_document_chunks`.
These must be added before connecting live agents (see [Section 10](#10-known-issues)).

---

## 7. Data Model

### Existing tables

**`t_games`** — Registry of all games in the knowledge base.

| Column | Type | Notes |
|---|---|---|
| `id` | BIGSERIAL PK | Referenced by all other tables. |
| `title` | VARCHAR(255) | Human-readable game title. |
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
| `embedding` | VECTOR(1536) | `text-embedding-3-small` at 1536 dims. (See known issue below: currently `VECTOR(384)` in `init-db.sql`.) |
| `created_at` | TIMESTAMP | |

**HNSW index:**
```sql
CREATE INDEX ON t_fandom_document_chunks
  USING hnsw (embedding vector_ip_ops)
  WITH (m = 16, ef_construction = 128);
```
The `vector_ip_ops` operator class means all similarity queries must use the `<#>` (inner product)
operator, not `<->` (L2) or `<=>` (cosine).

### Tables to add (not yet created)

**`agent_namespace` column on `t_fandom_document_chunks`**

The retriever needs namespace-scoped search. Add before connecting live agents:

```sql
ALTER TABLE t_fandom_document_chunks
  ADD COLUMN agent_namespace VARCHAR(50);

CREATE INDEX ON t_fandom_document_chunks (agent_namespace);
```

All existing lore chunks should be backfilled with `agent_namespace = 'lore'`. The ingestion
pipeline scripts must be updated to write `agent_namespace` at chunk creation time.

**`t_game_metadata`** — Structured game metadata for the Gameplay Recommender.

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

**`t_sys_requirements`** — Structured PC requirements for the Hardware Agent.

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
| **LLM provider** | OpenAI (GPT-4o, GPT-4o-mini) | Strong JSON output, large context (128K on 4o), well-documented tool-calling API, established reliability. Claude models (claude-sonnet-4-6) are an evaluated alternative for the Recommender. |
| **Embedding model** | `text-embedding-3-small` (1536 dims) | Best cost/quality tradeoff in the OpenAI embedding family for semantic retrieval. Already in use in the ingestion pipeline. |
| **Vector database** | PostgreSQL 16 + pgvector | Avoids a separate vector DB service (Pinecone, Weaviate). The knowledge base is gaming data, not real-time — no streaming ingestion is needed. pgvector HNSW delivers sub-second ANN search at the scale of millions of chunks. Simplifies the Docker Compose topology significantly. |
| **HNSW index operator** | `vector_ip_ops` (inner product `<#>`) | Already in use. All retrieval queries must use `<#>`. Do NOT mix operators — using `<->` or `<=>` against a `vector_ip_ops` index will do a full scan. |
| **Agent framework** | LangChain.js | Provides chains, tool definitions, memory, and ReAct loop primitives. Chosen over LlamaIndex.ts for the agent layer (LlamaIndex.ts is used for the ingestion chunker only) because LangChain has stronger agent tooling (tool-calling, ReAct, self-reflection patterns). |
| **Retriever framework** | NestJS + node-postgres (`pg`) | NestJS gives the retriever a structured, testable, dependency-injected service layer. `pg` Pool handles connection management. Opossum circuit breaker + p-retry for resilience. |
| **API gateway framework** | Express or Fastify | Lightweight, well-understood in Node.js ecosystem. No heavy framework overhead needed for a gateway layer. Decision between the two is deferred. |
| **Reranking** | Cohere Rerank API (cross-encoder) | Fastest to integrate. Cohere's `rerank-english-v3.0` model is a strong general-purpose cross-encoder. Self-hosted `cross-encoder/ms-marco-MiniLM-L-6-v2` is the cost-optimized fallback once volume justifies it. |
| **Ingestion chunker** | LlamaIndex `SentenceSplitter` | Sentence-aware splitting preserves semantic coherence in lore text. Already implemented. |
| **Session/memory** | Window buffer (last N turns, stored in API Service memory) | Sufficient for POC. Summarizing memory (LangChain `ConversationSummaryMemory`) is the upgrade path for long sessions. Persistent memory (Redis, Postgres) deferred until multi-user production. |

---

## 9. Inter-Service Communication

### Protocol

The CLI ↔ API Service channel uses **WebSockets** (socket.io). All internal service-to-service
communication (agent → retriever, agent → reranker) uses HTTP/1.1 REST with JSON payloads.
No message queues or gRPC in phase 1 (adds operational complexity without measurable latency
benefit at this scale).

### Call graph

```
CLI Chat Client
  ⇄ WS /ws?session_id=<id> ⇄ API Service (WebSocket gateway)
      → [internal] Router Agent
      → [internal] Worker Agent
          → POST /retrieve → Retriever Service
              → POST /rerank → Reranker Service (when RERANKER_ENABLED=true)
          ← reranked chunks
      ← structured answer
  ← emit "response" { content, agent_used, sources }
```

### Error handling

| Failure | Handling |
|---|---|
| Retriever returns empty results | Agent continues with empty context; LLM instructed to respond "I don't have enough information in my knowledge base to answer this." Do not hallucinate. |
| Retriever HTTP error (4xx/5xx) | pRetry: 3 retries, exponential backoff starting at 200 ms. Opossum circuit breaker: opens after 50% error rate over 5 calls; resets after 30 s. |
| Reranker unavailable | Fall through to un-reranked retriever results (degraded mode). Log warning. Do not fail the request. |
| Router Agent LLM error | Default route to `GENERAL_CHAT` (safest fallback). Log error. |
| Generation LLM error | Return a user-friendly error message via API Service. Log with `session_id` and `route`. |
| Postgres connection failure | Circuit breaker opens. Retriever returns 503. All dependent agents fail gracefully per above. |

### Retry strategy

| Service | Retries | Backoff |
|---|---|---|
| Retriever → Postgres | 3 retries, factor 2, min 200 ms | p-retry + Opossum |
| Agent → Retriever | 2 retries, factor 2, min 300 ms | p-retry in agent layer |
| Agent → Reranker | 1 retry, then skip reranking | Graceful degradation |
| API Service → LLM | 2 retries on 429/503, then error | OpenAI SDK default + override |

### Health checks

The API Service `GET /health` probes all downstream services:
- `GET /health` on the Retriever Service
- `GET /health` on the Reranker Service (when deployed)
- Postgres connectivity check (SELECT 1)

---

## 10. Known Issues

These are confirmed bugs or mismatches in the current codebase that must be resolved before
connecting live agents.

### 10.1 Embedding dimension mismatch

`init-db.sql` defines `embedding VECTOR(384)` with a comment claiming text-embedding-3-small
outputs 384 dimensions. This is incorrect. `text-embedding-3-small` outputs **1536 dimensions**
by default (or a custom dimension if `dimensions` is set in the API call). The `docker-compose.yml`
for the retriever correctly sets `EMBEDDING_DIMENSIONS=384` which truncates to 384, creating an
inconsistency with any chunks already embedded at 1536.

**Resolution required before running the pipeline end-to-end:**
1. Decide on a canonical dimension: **1536** (full model output, best quality).
2. Update `init-db.sql` to `VECTOR(1536)`.
3. Update `docker-compose.yml` for the retriever to `EMBEDDING_DIMENSIONS=1536`.
4. Drop and recreate the HNSW index after changing the column type.
5. Re-embed all existing chunks (or truncate and restart ingestion).

### 10.2 `FILTER_BY_GAMES` type coercion bug

In the scraper script, `FILTER_BY_GAMES` is split from the env string into an array of strings.
But `game.id` from Postgres is a JavaScript number. `FILTER_BY_GAMES.includes(game.id)` compares
`string[]` against `number` and always returns false — the filter silently does nothing.

**Resolution:** Coerce the split values to numbers:
```js
const FILTER_BY_GAMES = process.env.FILTER_BY_GAMES?.split(',').map(Number) ?? [];
```

### 10.3 `init-db.sql` syntax error

The `t_fandom_documents` CREATE TABLE statement ends with a stray `t` character instead of `);`
(around line 28 of the current file). This will cause DB initialization to fail on a fresh Docker
volume.

**Resolution:** Fix the closing token to `);`.

### 10.4 `agent_namespace` column missing

`t_fandom_document_chunks` has no `agent_namespace` column. The current retriever filters only by
`game_id`. Namespace-scoped retrieval (`namespace: "lore"`) required by all agent designs cannot
be implemented until this column is added and backfilled.

**Resolution:** Add column, create index, update ingestion scripts, backfill existing chunks.

---

## 11. Open Questions and Future Considerations

### Unresolved decisions

| Question | Context | Impact |
|---|---|---|
| GPT-4o vs. claude-sonnet-4-6 for the Recommender | Both are strong at nuanced multi-criteria reasoning. Cost and latency differ. | Evaluate on 20+ recommendation queries before committing. |
| Express vs. Fastify for the API Service | Both are valid. Fastify has slightly better throughput and schema validation. | Low impact — either works. Pick one and don't revisit. |
| Self-hosted reranker vs. Cohere | Cohere Rerank API is fast to ship; `ms-marco-MiniLM` is cheaper at scale. | Cost-sensitive decision. Start with Cohere; benchmark volume before switching. |
| Session memory persistence | Currently in-process memory (lost on restart). Redis or Postgres-backed sessions needed for production. | Not a blocker for POC. Required before multi-user deployment. |
| Hybrid search (BM25 + semantic) | Named entities (character names, GPU model numbers) are retrieved poorly by semantic search alone. Postgres `tsvector` full-text search can complement pgvector. | Phase 3 feature. Prioritize for Hardware Agent (exact component model matching). |
| Graph-based retrieval for lore | Character/faction relationships are graph-structured. Multi-hop lore queries ("Who are all the factions that serve Malenia?") would benefit from graph traversal. | Exploratory — not in current roadmap. |

### Future work (not in current roadmap)

- **Streaming responses:** Stream generation tokens via `chunk` WebSocket events from the API
  Service to the CLI for lower perceived latency on long GPT-4o answers.
- **Multi-user production deployment:** Replace in-process session memory with Redis. Add Postgres
  connection pooling via PgBouncer.
- **Evaluation harness:** Automated retrieval quality scoring (MRR, nDCG) and generation quality
  scoring (RAGAS) on a labeled test set per agent. Target: 20+ queries per agent, retrieval
  recall >= 0.8 at top-5.
- **`fetch_user_library` tool:** Integrate with a user game library (Steam API) to avoid
  recommending games the user already owns.
- **Cost monitoring:** Track `tokens_used` per request in the API Service logs. Aggregate by
  `agent_used` to measure per-agent LLM cost.
- **Observability:** Structured JSON logging (already planned), distributed tracing (e.g.,
  OpenTelemetry) for end-to-end latency breakdown across services.
- **RBAC / user accounts:** The current design assumes a single user. Multi-user requires
  `user_id` on session state and the `fetch_user_library` tool.
