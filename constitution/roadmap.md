# Roadmap

## Milestone 0: Infrastructure — COMPLETE

The data pipeline, vector store, and basic retriever are live. The system can ingest, chunk, embed, and semantically search game wiki content.

- [x] Postgres + pgvector running in Docker
- [x] Fandom MediaWiki crawler (`wiki-scraper-script.js`)
- [x] LlamaIndex `SentenceSplitter` chunker (`document-chunker.js`)
- [x] OpenAI `text-embedding-3-small` embedder at 384 dims (`embedder.js`)
- [x] HNSW index (`vector_ip_ops`)
- [x] Basic `POST /retrieve` endpoint (no per-agent DB yet)
- [x] Initial games ingested: Fallout, Elden Ring, ESO, and more

---

## Milestone 1: Lore Keeper MVP — COMPLETE

The first end-to-end working chatbot path. A user can ask a lore question about a game and receive an accurate, grounded answer sourced from Fandom wiki data.

**Lore Keeper Retriever + DB (`goc-retriever-lore` / `goc-db-lore`):**
- [x] Deploy `goc-rag-retriever` as `goc-retriever-lore` (port `3001`) with lore-scoped env vars (`POSTGRES_*` / `DATABASE_URL` → `goc-db-lore` on port `5432`, `EMBEDDING_DIMENSIONS=384`)
- [x] Add `filters.universe` support to `POST /retrieve` in `goc-rag-retriever` (matches `t_games.title` case-insensitively via `ILIKE`; contract: `{ query, top_k?, game_id?, filters?: { universe?: string, ... } }`)
- [x] Parameterize ingestion scripts via `ENV_FILE` / `POSTGRES_*` / `DATABASE_URL` and fix the `FILTER_BY_GAMES` string-vs-number type coercion bug (ready to populate `goc-db-lore`)

**Lore Keeper agent (`goc-lore-agent`):**
- [x] Implement `goc-lore-agent` as a standalone NestJS + Fastify HTTP microservice (port `3011`, LangChain.js + GPT-4o) exposing `POST /chat` (`{ message, session_id?, conversation_summary?, conversation_history? }` → `{ content, sources? }`, with bounded DTO validation) and `GET /health`
- [x] System prompt: storytelling historian, grounded in retrieved context only
- [x] Tool: `search_lore_database(universe, query)` — calls `goc-retriever-lore` (`POST /retrieve`) with `filters.universe`
- [x] Tool: `summarize_timeline_events(character_name, universe?)` — uses semantic retrieval via `POST /retrieve` with a higher `top_k` (e.g. `20`, max `50`) and optional `filters.universe` to synthesize a chronological history (full keyword/hybrid recall deferred to Milestone 5)

---

## Milestone 2: Full Service Stack — PLANNED

The product has a real Router Service, a dedicated Session Service backed by PostgreSQL, a CLI client, intent classification, and a Reranker. Any query can be typed into the CLI and routed to the Lore Keeper end-to-end. The Router Service owns the WebSocket gateway and orchestration while staying stateless; `goc-session-service` owns persistent session state, token-budgeted context assembly, and rolling conversation summaries.

**Session Service (`goc-session-service`, port `3021` + `goc-db-sessions`, port `5435` — NestJS + Fastify + PostgreSQL 16):**
- [ ] PostgreSQL 16 service (`goc-db-sessions`, port `5435`) with `t_sessions` (including `summary` and `summarized_up_to_message_id` for rolling summaries) and `t_session_messages` schema + `(session_id, id DESC)` index
- [ ] Session lifecycle endpoints: `POST /sessions` (create/upsert), `GET /sessions` (recent-first list), `GET /sessions/:sessionId`, `DELETE /sessions/:sessionId`
- [ ] Conversation turn endpoints: `GET /sessions/:sessionId/messages?limit=<N>` (full stored turns including `agent_used`/`sources` for UI display) and `POST /sessions/:sessionId/messages` (append `user`/`assistant` turn)
- [ ] Context-assembly endpoint: `GET /sessions/:sessionId/context?max_turns=<N>&max_tokens=<T>` — strips `sources`/metadata, enforces both turn count and token/character budgets, and returns `{ conversation_summary?, conversation_history }` strictly bounded (~5–20 KB) for worker agent calls
- [ ] Asynchronous rolling summarization: when unsummarized turns exceed a configurable threshold (e.g., *K* turns), summarize older turns with `GPT-4o-mini` and update `t_sessions.summary` + `summarized_up_to_message_id` without blocking the live chat response
- [ ] `GET /health`: reports service status and Postgres connectivity (`SELECT 1`)
- [ ] Docker Compose service definitions (`goc-session-service` + `goc-db-sessions`) and unit/integration tests

**Router Service (`goc-router-agent`, port `3000` — NestJS + Fastify + `@nestjs/websockets` + LangChain.js):**
- [ ] WebSocket gateway `WS /ws?session_id=<id>`: accepts `message` events, emits `response`, `chunk`, `clarification`, and `error` events
- [ ] Session Service integration: fetch bounded context (`GET /sessions/:id/context?max_turns=<N>&max_tokens=<T>`) before dispatch, forward `conversation_summary` + `conversation_history` in `POST /chat` to worker agents, and persist user + assistant turns (`POST /sessions/:id/messages`) with graceful degradation on transient failures
- [ ] Zero-shot JSON intent classification: `{ route: LORE | RECOMMENDATION | HARDWARE | GENERAL_CHAT, confidence: float }`
- [ ] LLM: GPT-4o-mini or `claude-haiku-4-5`
- [ ] Fallback to `GENERAL_CHAT` for unclassified queries
- [ ] Confidence threshold: if < 0.7, emit `clarification` event; client must reply with a `message` event
- [ ] Initially hardcoded to route only to Lore Keeper; expand as agents are added
- [ ] Worker agent orchestration and dispatch over HTTP/1.1 REST (`POST /chat`) to standalone worker agent microservices (`goc-lore-agent:3011`, `goc-recommender-agent:3012`, `goc-hardware-agent:3013`)
- [ ] Response aggregation and relay back to CLI via WebSocket
- [ ] `GET /health`: probes Session Service (`goc-session-service:3021`), all worker agents, agent retrievers, Reranker, and their DBs
- [ ] Structured JSON logging: `session_id`, `route`, `latency_ms`, `tokens_used`
- [ ] Rate limiting + API key auth (enforced at WebSocket handshake)
- [ ] Docker Compose service definition
- [ ] 30+ labeled routing unit tests, target >= 90% classification accuracy

**Reranker Service (`goc-reranker`, port `3020` — NestJS + Fastify + Cohere):**
- [ ] `POST /rerank`: `{ query, candidates, top_k }` → `{ results: [{ text, metadata, score }] }`
- [ ] Cohere Rerank API (`rerank-english-v3.0`) as initial implementation
- [ ] `RERANKER_ENABLED` env toggle for dev bypass
- [ ] Graceful degradation: fall through to un-reranked results if unavailable

**CLI Chat Client:**
- [ ] Node.js terminal client (`readline` or `inquirer`, `socket.io-client`)
- [ ] Opens persistent WebSocket connection to `WS /ws?session_id=<id>` (configurable `API_BASE_URL`)
- [ ] Sends user input as `message` events; renders `response`, `chunk`, `clarification`, and `error` events
- [ ] Displays agent attribution: `[Lore Keeper]`, `[Recommender]`, etc.
- [ ] `/sources` command to view retrieved chunks
- [ ] Session persistence across turns (session_id stable for the process lifetime; history persisted via `goc-session-service`)
- [ ] Progressive token display via `chunk` events when streaming is enabled

---

## Milestone 3: Gameplay Recommender — PLANNED

A user can describe their taste in games and receive a personalized recommendation with a "Why you'll like it" justification grounded in real review and metadata.

**Recommender Retriever + DB (`goc-retriever-recommender` / `goc-db-recommender`):**
- [ ] Deploy `goc-rag-retriever` as `goc-retriever-recommender` (port `3002`) with recommender-scoped env vars (`POSTGRES_*` / `DATABASE_URL` → `goc-db-recommender` on port `5433`, `EMBEDDING_DIMENSIONS=384`)
- [ ] Source and ingest game metadata: title, genre, tags, developer, release year (IGDB API or Kaggle)
- [ ] Source and ingest review/sentiment data: Steam summaries, Metacritic, user reviews

**Recommender agent (`goc-recommender-agent`):**
- [ ] Implement `goc-recommender-agent` as a standalone NestJS + Fastify HTTP microservice (port `3012`, `POST /chat`, `GET /health`) using LangChain.js + GPT-4o or `claude-sonnet-4-6`
- [ ] System prompt: personalized curator, always includes "Why you'll like it" grounded in context
- [ ] Tool: `vector_search_games(query, filters)` — calls `goc-retriever-recommender` (`POST /retrieve`)
- [ ] Tool: `fetch_current_price(game_id)` — CheapShark or Steam API
- [ ] Wire Router Service to dispatch `RECOMMENDATION` queries to `goc-recommender-agent` over HTTP (`POST /chat`)

---

## Milestone 4: Hardware and Tech Support Expert — PLANNED

A user can describe their PC specs and ask whether they can run a specific game. The agent delivers a clear Can Run / Cannot Run / Borderline verdict with recommended settings.

**Hardware Retriever + DB (`goc-retriever-hardware` / `goc-db-hardware`):**
- [ ] Deploy `goc-rag-retriever` as `goc-retriever-hardware` (port `3003`) with hardware-scoped env vars (`POSTGRES_*` / `DATABASE_URL` → `goc-db-hardware` on port `5434`, `EMBEDDING_DIMENSIONS=384`)
- [ ] Source and ingest system requirements for thousands of games (PCGamingWiki API or scrape)
- [ ] Source and ingest GPU/CPU benchmark hierarchy data
- [ ] Source and ingest PCGamingWiki known bugs, fixes, and optimal settings pages

**Hardware Expert agent (`goc-hardware-agent`):**
- [ ] Implement `goc-hardware-agent` as a standalone NestJS + Fastify HTTP microservice (port `3013`, `POST /chat`, `GET /health`) using LangChain.js + GPT-4o-mini
- [ ] System prompt: analytical hardware advisor, always outputs Can Run / Cannot Run / Borderline verdict
- [ ] Tool: `check_sys_reqs(game_name)` — calls `goc-retriever-hardware` (`POST /retrieve`) with `filters.doc_type='sys_reqs'`
- [ ] Tool: `compare_hardware(user_component, required_component)` — logic tool using benchmark hierarchy
- [ ] Structured output validation: response must include a verdict field
- [ ] Wire Router Service to dispatch `HARDWARE` queries to `goc-hardware-agent` over HTTP (`POST /chat`)

---

## Milestone 5: Quality and Evaluation — PLANNED

All three agents are grounded, self-correcting, and evaluated against labeled test sets. Retrieval quality is measurably good.

**Advanced retrieval (all agents):**
- [ ] Query expansion/rewriting: LLM pre-step to improve semantic matching before retrieval
- [ ] Hybrid search: BM25/keyword (`tsvector`) + semantic (pgvector) — prioritize for Hardware Agent first
- [ ] Reranker benchmark: compare MRR/nDCG with and without reranking on 20+ queries per agent

**Self-correction (all agents):**
- [ ] Self-reflection step: agent reviews its own generated answer against retrieved context before responding
- [ ] Multi-step ReAct loop: Think → Act (tool call) → Observe → Answer

**Evaluation:**
- [ ] Lore Keeper: 20+ lore questions across multiple universes, score retrieval recall and answer accuracy
- [ ] Recommender: 20+ nuanced taste queries, score relevance and justification quality
- [ ] Hardware Expert: 15+ spec-vs-game queries, verify verdict accuracy

---

## Milestone 6: Web Client (React SPA) & Typed API SDK — PLANNED

A browser-based single-page React application backed by a shared, type-safe API SDK library whose TypeScript types, TanStack Query hooks, and mutations are auto-generated with Orval from `goc-router-agent`'s OpenAPI schema.

**Router Service OpenAPI & CORS (`goc-router-agent`):**
- [ ] Expose session management HTTP endpoints proxied to `goc-session-service` (`GET /sessions`, `GET /sessions/:sessionId/messages`, `DELETE /sessions/:sessionId`) alongside health endpoints, documented via `@nestjs/swagger` (`GET /docs-json` and exportable `openapi.json`) for Orval code generation
- [ ] Configure CORS on both HTTP and WebSocket (`WS /ws`) endpoints for the SPA origin

**API SDK Library (`goc-api-sdk`):**
- [ ] Create standalone TypeScript SDK package configured with **Orval** (`orval.config.ts`) consuming `goc-router-agent`'s OpenAPI spec
- [ ] Auto-generate TypeScript request/response types, TanStack Query (`@tanstack/react-query`) hooks, and mutations via Orval with a configurable base URL and API key interceptor
- [ ] Export typed WebSocket chat helpers/hooks (`socket.io-client`) for `WS /ws?session_id=<id>` (`message`, `response`, `chunk`, `clarification`, `error` events) aligned with the generated DTO types
- [ ] Provide `npm run codegen` and `npm run build` scripts so client apps can consume a versioned, strictly typed SDK

**React SPA Client (`goc-web`):**
- [ ] Scaffold single-page React + TypeScript application (Vite) consuming `goc-api-sdk` and TanStack Query
- [ ] Build chat UI displaying agent attribution (`[Lore Keeper]`, `[Recommender]`, `[Hardware Expert]`), expandable retrieved sources/citations drawer, clarification prompts, and error/loading states
- [ ] Support session lifecycle (listing/resuming past sessions from `goc-session-service`, creating/deleting sessions, `session_id` management) and progressive token rendering for `chunk` events when streaming is enabled
- [ ] Display live backend health status using the Orval-generated health hook
- [ ] Add unit/component tests and dev-env integration

---

## Icebox

Ideas that are not on the active roadmap but worth tracking.

- **Streaming responses:** Stream generation tokens via `chunk` WebSocket events from the Router Service to the CLI for lower perceived latency on long GPT-4o answers
- **Graph-based lore retrieval:** Model character/faction relationships as a graph for multi-hop queries ("Who are all the factions that serve Malenia?")
- **`fetch_user_library` tool:** Integrate with Steam API to avoid recommending games the user already owns
- **Multi-user production deployment:** Redis read-through cache in front of `goc-db-sessions` for hot sessions, PgBouncer connection pooling per Postgres DB
- **Evaluation harness:** Automated RAGAS scoring on a labeled test set per agent; target retrieval recall >= 0.8 at top-5
- **Cost monitoring:** Aggregate `tokens_used` per agent to track per-agent LLM cost
- **Observability:** OpenTelemetry distributed tracing for end-to-end latency breakdown across services
- **RBAC / user accounts:** `user_id` on `t_sessions` in `goc-db-sessions`; prerequisite for `fetch_user_library`
- **Embedding dimension upgrade:** Increase from 384 to 1536 dims (full `text-embedding-3-small` output) for better retrieval quality before production launch
