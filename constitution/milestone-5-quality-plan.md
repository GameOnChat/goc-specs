# Milestone 5: Quality and Evaluation

**Status:** Planning (deferred until Milestones 1–4 are live)

**Purpose:** All three agents (Lore Keeper, Recommender, Hardware Expert) are grounded, self-correcting, and evaluated against labeled test sets. Retrieval quality is measurably good, and we have production-ready answers with confidence metrics.

---

## Plan Overview

Milestone 5 is the quality phase. It assumes Milestones 1–4 are complete: the Lore Keeper, Recommender, and Hardware Expert agents are live and handling real user queries. This milestone introduces three critical improvements:

1. **Advanced Retrieval** — retrieve better answers by combining semantic search (pgvector), keyword search (BM25/tsvector), query rewriting (LLM pre-step), and reranking (Cohere).
2. **Self-Correction** — agents review their own responses against retrieved context before committing, and use multi-step ReAct loops (Think → Act → Observe → Answer) to reason through complex queries.
3. **Evaluation** — we measure what matters: retrieval accuracy (recall, MRR, nDCG), answer quality (grounding, hallucination-free), and agent-specific metrics (verdict accuracy for Hardware, recommendation relevance for Recommender).

By the end of this milestone, GOC's answers are not just grounded — they are provably grounded, self-aware, and evaluated against labeled test data. We can confidently deploy to production.

---

## Goal

**End state:** All three agents have self-correction enabled, retrieval is hybrid (semantic + keyword), and each agent has a labeled evaluation set of 15–20 queries with baseline metrics (retrieval recall, answer accuracy, MRR, nDCG). Agents output confidence scores alongside answers. Reranking quality is benchmarked.

**Measurable outcomes:**
- Lore Keeper retrieval recall >= 0.85 (top-5 on 20+ labeled queries)
- Recommender answer relevance > 0.8 (human rated on 20+ nuanced taste queries)
- Hardware Expert verdict accuracy >= 0.95 (15+ spec-vs-game scenarios)
- Reranker MRR improvement >= 15% over un-reranked results
- Agent response time < 5 seconds (p95) with self-correction enabled

---

## Acceptance Criteria

### Retrieval Improvements

**Query Expansion (all agents):**
- `POST /retrieve` accepts optional `expand_query: boolean` flag
- When enabled, router or agent calls LLM to generate 2–3 alternative phrasings of the query before embedding
- Embeddings for original + expanded variants are retrieved and union-ed, keeping top-k from combined result
- Latency overhead < 500 ms (LLM call + embedding)
- Tested on 10+ representative queries per agent

**Hybrid Search (Hardware Expert first, expand to others):**
- `t_fandom_document_chunks` gains `tsvector` column (full-text indexed)
- `POST /retrieve` accepts `search_mode: "semantic" | "keyword" | "hybrid"`
- Semantic mode: pgvector + inner product (existing)
- Keyword mode: tsvector, rank by BM25
- Hybrid mode: retrieve top-k/2 from each, union, re-rank by (0.6 * semantic_score + 0.4 * keyword_score)
- Hardware Agent defaults to hybrid; others can opt-in
- Example: querying "RTX 4090" should find exact matches on `t_fandom_documents.chunk.text` containing "RTX 4090"

**Reranker Benchmarking:**
- Run 20+ queries per agent through both un-reranked and reranked pipelines
- Log MRR (mean reciprocal rank of first relevant document) and nDCG@5 for both
- Document which chunks are labeled as "relevant" for each query (human-labeled or expert-annotated)
- Reranker improvement baseline: >= 15% MRR gain over semantic-only on Hardware queries
- Report: MRR/nDCG before/after reranking, per agent

### Self-Correction

**Self-Reflection Step (all agents):**
- After the agent generates a candidate answer, it runs a second LLM call: "Review this answer against the retrieved context. Is every fact grounded? Are there unsupported claims?"
- If the review flags unsupported claims, the agent either:
  - Revises the answer to remove unsupported claims, or
  - Re-queries the retriever with a refined query, or
  - Outputs the answer with a confidence score < 0.8
- Example: Lore Keeper answers "Malenia is immune to poison" but retrieved chunks don't mention poison immunity → self-reflection flags this, agent revises to "Malenia is resistant to poison based on IN-GAME mechanics" or outputs with confidence 0.6.

**ReAct Loop (all agents):**
- All agent tool calls (search_lore_database, fetch_game_price, check_sys_reqs) are wrapped in a Think → Act → Observe → Answer loop
- Think: agent states what it needs to find before making tool calls
- Act: agent calls one or more tools
- Observe: agent reviews the results and decides if it has enough context or needs another query
- Answer: agent generates the final response
- Loop is visible in logs; response includes a `reasoning_steps` array for transparency
- Max 3 iterations to prevent infinite loops; return best-effort answer if limit hit

### Evaluation Framework

**Lore Keeper Evaluation (20+ queries):**
- 20 labeled lore questions across 5+ game universes (Fallout, Elder Scrolls, Halo, etc.)
- Each query has 2–3 "relevant" chunk IDs manually annotated
- Metrics:
  - **Retrieval recall@5:** What % of relevant chunks are in top-5 results? Target >= 0.85
  - **Answer accuracy:** Human rater scores 1–5 (1 = hallucinated, 5 = perfectly grounded). Target >= 4.0 avg
  - **Hallucination-free rate:** % of answers with zero unsupported claims. Target >= 95%
- Baseline before improvements; re-measure after query expansion, hybrid search, and reranking
- Example queries:
  - "What is the name of the Daedric Prince of madness?"
  - "Describe the timeline of the Fallout universe from 2077 onwards"
  - "Who is Malenia in Elden Ring and what are her abilities?"

**Recommender Agent Evaluation (20+ queries):**
- 20 nuanced taste queries (not just "games like X")
- Each query has 3–5 "good recommendations" and 5–10 "poor recommendations" labeled by an expert gamer
- Metrics:
  - **Retrieval recall@5:** % of good recommendations in top-5. Target >= 0.8
  - **Recommendation relevance:** Human rater (gamer) scores 1–5 per recommendation (1 = not relevant, 5 = perfect fit). Target >= 4.0 avg
  - **Justification quality:** Is the "Why you'll like it" grounded in actual metadata/reviews? 1–5 scale. Target >= 4.0 avg
  - **Avoid repeats:** Does the agent recommend games the user mentioned they already like? (binary). Target = 0% repeat rate
- Example queries:
  - "I love character-driven narrative games like Disco Elysium and Outer Wilds. What should I play next?"
  - "I want a co-op roguelike with punishing difficulty, like Hades but multiplayer"
  - "I'm looking for a 10–15 hour indie game I can finish in a weekend"

**Hardware Expert Evaluation (15+ queries):**
- 15 spec-vs-game scenarios: user rig (CPU, GPU, RAM, storage) vs. game system requirements
- Each query has a ground-truth verdict: Can Run / Cannot Run / Borderline
- Metrics:
  - **Verdict accuracy:** % of correct verdicts. Target >= 0.95
  - **Retrieval accuracy:** Are system requirement chunks for the target game retrieved correctly? Target >= 0.9
  - **Recommendation quality:** If verdict is Borderline, does the agent suggest specific settings (e.g., "Medium preset, 1440p")? 1–5 scale. Target >= 4.0 avg
  - **Latency:** response time with hybrid search enabled. Target < 2 seconds (p95)
- Example queries:
  - "I have RTX 3080, i9-12900K, 32GB RAM. Can I run Cyberpunk 2077 at 1440p high?"
  - "RTX 2070, Ryzen 5 3600, 16GB RAM — will Starfield run at recommended settings?"
  - "Intel Arc A770, i7-13700KF, 16GB — can I play A Plague Tale: Requiem at 1440p 60 fps?"

---

## Context

Milestones 1–4 deliver a working multi-agent system, but without comprehensive evaluation and self-correction. Agents may hallucinate, retrieve irrelevant chunks, or output answers with low confidence. Milestone 5 addresses three gaps:

1. **Retrieval quality bottleneck:** Semantic search alone (pgvector) misses named entities (GPU model numbers, character names). BM25 + hybrid search fixes this. Query expansion catches paraphrases. Reranking ranks by actual relevance, not just vector proximity.

2. **Agent grounding problem:** An agent may generate fluent text that is not grounded in the retrieved context. Self-reflection forces the agent to review its own output against context before committing.

3. **No baseline metrics:** Without labeled test data and metrics, we cannot distinguish good improvements from bad ones. Evaluation sets provide the baseline.

These improvements are deferred until Milestones 1–4 are live because:
- We need all three agents deployed to know which queries are hardest
- We need real user interactions to build accurate evaluation sets
- Query expansion, hybrid search, and reranking are not needed until we have volume and can measure their impact

---

## Execution Steps

### Phase 1: Prepare Evaluation Infrastructure

**[Step 1.1] Create evaluation schema and labeled test set for Lore Keeper**

Create `/goc-specs/evaluation/lore-keeper-queries.jsonl` with 20+ queries:

```json
{
  "id": "lore-001",
  "query": "What is the name of the Daedric Prince of madness?",
  "context": "Elder Scrolls universe",
  "relevant_chunk_ids": ["chunk-42", "chunk-89"],
  "ground_truth_answer": "Sheogorath",
  "answer_accuracy_notes": "Simple factual query, high confidence expected"
}
```

Verify:
- All 20 queries are answerable from ingested wiki data
- Relevant chunk IDs are correct (manual inspection)
- Ground truth answers are accurate per wiki
- Queries span 5+ game universes with 4+ queries each

**[Step 1.2] Create labeled evaluation set for Recommender Agent**

Create `/goc-specs/evaluation/recommender-queries.jsonl` with 20+ queries:

```json
{
  "id": "rec-001",
  "query": "I love character-driven narrative games like Disco Elysium and Outer Wilds. What should I play next?",
  "good_recommendations": ["Hades", "Return of the Obra Dinn", "13 Sentinels"],
  "poor_recommendations": ["Call of Duty", "Fortnite"],
  "justification_criteria": "Must mention story, characters, or exploration as reasons"
}
```

Verify:
- All games in good/poor lists are in the game metadata database
- Justifications for 3+ queries are actually grounded in game metadata
- Queries represent diverse taste profiles (indie vs. AAA, narrative vs. mechanical, etc.)

**[Step 1.3] Create labeled evaluation set for Hardware Expert Agent**

Create `/goc-specs/evaluation/hardware-queries.jsonl` with 15+ queries:

```json
{
  "id": "hw-001",
  "query": "I have RTX 3080, i9-12900K, 32GB RAM. Can I run Cyberpunk 2077 at 1440p high?",
  "game": "Cyberpunk 2077",
  "user_specs": {
    "gpu": "RTX 3080",
    "cpu": "i9-12900K",
    "ram_gb": 32
  },
  "ground_truth_verdict": "Can Run",
  "ground_truth_settings": "1440p High (60+ fps)"
}
```

Verify:
- All games have system requirements in the hardware database
- GPU/CPU benchmark hierarchy is accurate and complete
- Verdicts are validated against PCGamingWiki + user benchmarks

---

### Phase 2: Implement Advanced Retrieval

**[Step 2.1] Add query expansion to retriever service**

- Add `expand_query?: boolean` flag to `POST /retrieve` request schema
- When true: call LLM (GPT-4o-mini, cached prompt) to generate 2–3 alternative phrasings
- Embed all variants (original + expansions) via OpenAI API
- Retrieve top-k from pgvector for each, union results, return top-k from union
- Log latency breakdown (LLM call, embedding, retrieval)

Verify:
- Expand query disabled: latency < 100 ms (baseline)
- Expand query enabled: latency < 500 ms (target)
- Example: query "RTX 3080" expands to ["RTX 3080", "NVIDIA RTX 3080 Ti", "high-end GPU 2020"]
- Union retrieval returns semantically diverse results (not duplicates)

**[Step 2.2] Implement hybrid search (BM25 + semantic)**

- Add `tsvector` column to `t_fandom_document_chunks` via migration script
- Create GIN index on tsvector for O(log n) BM25 lookups
- Add `search_mode: "semantic" | "keyword" | "hybrid"` parameter to `POST /retrieve`
- Keyword mode uses tsvector, ranks by BM25 score
- Hybrid mode: retrieve top-k/2 from semantic, top-k/2 from keyword, union, re-weight by (0.6 * semantic + 0.4 * keyword)
- Hardware Agent defaults to hybrid; Lore Keeper and Recommender default to semantic (opt-in to hybrid)

Verify:
- Hardware Agent on query "RTX 4090": top-5 includes exact matches from keyword search
- No false positives (keyword search for "GPU" returns 1000+ results; hybrid filters to 5)
- Latency on hybrid: < 200 ms (p95)
- Lore Keeper semantic-only unchanged: latency, recall

**[Step 2.3] Benchmark reranker (Cohere Rerank API)**

- Run existing 20+ queries per agent through retriever (no reranker)
- Log top-5 results + position of first relevant chunk
- Enable Cohere Rerank API (`rerank-english-v3.0`) in retriever
- Re-run same 20+ queries, log top-5 after reranking + position of first relevant chunk
- Calculate MRR (mean reciprocal rank) and nDCG@5 for both
- Report: MRR before/after, nDCG@5 before/after, improvement %, per agent

Verify:
- Lore Keeper reranker MRR improvement: >= 10%
- Recommender reranker MRR improvement: >= 15%
- Hardware Expert reranker MRR improvement: >= 20% (named entities benefit most)
- No query takes > 1 second for reranking (latency of Cohere API calls)

---

### Phase 3: Implement Self-Correction

**[Step 3.1] Add self-reflection step to agent chain**

All agents (Lore Keeper, Recommender, Hardware Expert):

- After initial response generation, insert a second LLM call (same model)
- Prompt: "You provided this answer: [answer]. Review it against the retrieved context: [context]. Are all facts grounded? Any unsupported claims?"
- Model outputs:
  - `grounded: boolean`
  - `unsupported_claims: string[]` (if any)
  - `confidence_score: 0–1` (1 = fully grounded, 0.5 = partially grounded, 0 = hallucinated)
- If `grounded == false`, agent either:
  - Revises the answer to remove unsupported claims, or
  - Re-queries the retriever with a refined query
- Final response includes `confidence_score` in metadata

Verify:
- Lore Keeper answers query "What is Sheogorath's realm?" retrieved no direct context for "realm" but infers it from "Prince of Madness" → self-reflection flags as unsupported → agent revises or re-queries
- Recommender "Why you'll like this" is grounded in retrieved game metadata (genre, tags, review quotes) or flagged
- Hardware Expert verdict is always grounded in retrieved sys reqs + benchmark hierarchy
- Confidence score correlates with human-rated accuracy (r² > 0.7 on eval set)

**[Step 3.2] Implement ReAct loop for all agents**

- Wrap all agent tool calls in Think → Act → Observe → Answer pattern
- Think step: agent states the goal (e.g., "Find system requirements for Cyberpunk 2077")
- Act step: agent calls tool(s) and logs results
- Observe step: agent reviews results; if insufficient, decides on next action
- Answer step: agent generates final response
- Max 3 iterations per query
- Response includes `reasoning_steps` array: `[{ step: "Think", content: "..." }, { step: "Act", content: "..." }, ...]`
- Log all steps to enable post-hoc analysis

Verify:
- Lore Keeper 2+ step queries (e.g., "timeline across multiple games") use 2–3 Act steps correctly
- Recommender refines initial search if no good matches found on first Act step
- Hardware Expert compares user specs to sys reqs (Act step 1), then uses benchmark hierarchy (Act step 2)
- Reasoning is transparent and logged

---

### Phase 4: Measure Baselines and Improvements

**[Step 4.1] Establish baseline metrics (pre-improvements)**

Run eval queries against Milestones 1–4 code (semantic search, no self-correction):

- **Lore Keeper:** Measure retrieval recall@5, answer accuracy (1–5 scale), hallucination rate on 20 queries
- **Recommender:** Measure retrieval recall@5 (% of good recs in top-5), recommendation relevance, justification grounding on 20 queries
- **Hardware Expert:** Measure verdict accuracy, retrieval accuracy, recommendation quality on 15 queries

Record baselines in `/goc-specs/evaluation/baseline-metrics.json`:

```json
{
  "lore_keeper": {
    "retrieval_recall_at_5": 0.72,
    "answer_accuracy_mean": 3.8,
    "hallucination_free_rate": 0.85
  },
  "recommender": {
    "retrieval_recall_at_5": 0.75,
    "recommendation_relevance_mean": 3.6,
    "justification_grounding_rate": 0.80
  },
  "hardware_expert": {
    "verdict_accuracy": 0.88,
    "retrieval_accuracy": 0.82,
    "recommendation_quality_mean": 3.9
  }
}
```

Verify:
- Baselines are realistic (no agent at 100%)
- All metrics are reproducible (same eval set, same queries, same LLM temperature)

**[Step 4.2] Re-measure with improvements enabled**

Run same eval queries with all improvements active (query expansion, hybrid search, self-correction, reranking):

- Measure same metrics as Step 4.1
- Record in `/goc-specs/evaluation/improved-metrics.json`
- Calculate improvement % per agent per metric

Verify:
- Lore Keeper retrieval recall@5: >= 0.85 (improvement >= 10 percentage points)
- Lore Keeper hallucination-free rate: >= 0.95 (improvement >= 10 percentage points)
- Recommender recommendation relevance: >= 4.0 (improvement >= 0.4 on 1–5 scale)
- Hardware Expert verdict accuracy: >= 0.95 (improvement >= 7 percentage points)
- All improvements are reproducible and gated by feature flags

**[Step 4.3] Performance and cost analysis**

- Measure end-to-end latency per agent with all improvements enabled
- Breakdown: retrieval (with/without expansion), reranking, self-reflection, LLM generation
- Measure token count per agent per query (LLM cost)
- Benchmark storage (tsvector index size)

Verify:
- Lore Keeper query latency: < 5 seconds (p95) with all improvements
- Recommender query latency: < 5 seconds (p95)
- Hardware Expert query latency: < 2 seconds (p95) (simpler task)
- Self-reflection adds < 1 second latency (single LLM call)
- Query expansion adds < 500 ms latency
- Reranking adds < 1 second latency
- Total token cost increase <= 30% vs. baseline

---

### Phase 5: Documentation and Production Readiness

**[Step 5.1] Document evaluation results**

Create `/goc-specs/evaluation/RESULTS.md`:

- Baseline metrics vs. improved metrics (table)
- MRR/nDCG improvement from reranking (per agent)
- Query expansion effectiveness (top-k recall before/after)
- Hybrid search effectiveness (Hardware Agent only)
- Self-correction effectiveness (hallucination rate before/after)
- Confidence score calibration (human-rated accuracy vs. model confidence)
- Latency breakdown (Figure 1: percentile latencies per agent)
- Cost analysis (tokens per query, reranker cost per 1000 queries)

Verify:
- All metrics meet targets (recall >= 0.85, accuracy >= 4.0, verdict accuracy >= 0.95)
- Improvements are statistically significant (sample size >= 15 per agent per scenario)
- Cost increase is acceptable (< 30% token increase)

**[Step 5.2] Update agent system prompts and tool definitions**

- Update Lore Keeper, Recommender, and Hardware Expert system prompts to instruct on self-reflection
- Add `confidence_score` field to all agent response schemas
- Add `reasoning_steps` array to response schema for ReAct transparency
- Document tool retry logic and backoff (if query expansion or reranking fails)
- Add feature flags for query expansion (`ENABLE_QUERY_EXPANSION`), reranking (`ENABLE_RERANKER`), self-correction (`ENABLE_SELF_CORRECTION`)

Verify:
- All agents prompt-match their new system prompts (no hallucinated instructions)
- Response schemas are consistent across agents
- Feature flags are testable (each can be toggled independently)

**[Step 5.3] Production deployment checklist**

- [ ] All eval metrics meet targets
- [ ] All feature flags are environment-variable controlled (dev can bypass reranker, expansion, self-correction)
- [ ] Graceful degradation paths are tested (reranker unavailable → fall back to semantic search; expansion fails → use original query)
- [ ] Latency targets met (p95 < 5 seconds per agent)
- [ ] Cost per query acceptable (tokens, reranker API calls)
- [ ] Confidence scores are well-calibrated and useful to downstream (e.g., CLI shows "High Confidence" vs. "Medium Confidence")
- [ ] Logging includes all key metrics (session_id, agent, retrieval_recall, confidence_score, latency_ms, tokens_used)

---

## Blocking Dependencies

1. **Milestones 1–4 must be live.** This phase assumes the Lore Keeper, Recommender, and Hardware Expert agents are deployed and handling real queries. We cannot build meaningful evaluation sets until we know what queries users ask.

2. **Labeled evaluation data.** Requires domain expertise (gamers, PC hardware experts) to label ground truth verdicts and relevant chunks. This is not code — it is data work. Budget 2–3 days per agent.

3. **Reranker service availability.** Cohere Rerank API requires an active account and API key. Fallback to un-reranked results if unavailable.

4. **LLM rate limits.** Query expansion and self-reflection double LLM call volume per query. Ensure rate limits (OpenAI or Claude) are sufficient or implement request batching.

5. **Postgres schema migration.** Adding `tsvector` to existing tables requires a migration. Backup before running.

---

## Data Sets and Labeling Strategy

### Lore Keeper (20+ queries)

**Source:** Fandom wiki content already ingested for Fallout, Elder Scrolls, Halo, Elden Ring, etc.

**Labeling process:**
1. Write 4 queries per universe (lore facts, timelines, character details)
2. For each query, find 2–3 relevant chunks in the ingested database
3. Human expert (community wiki admin or enthusiast) validates that chunks correctly answer the query
4. Assign ground-truth answer per wiki source

**Timeline:** 3 days (1 day per universe, ~4 queries/day)

### Recommender (20+ queries)

**Source:** Game metadata (Steam, Metacritic, IGDB) + review data (Steam user reviews, Metacritic)

**Labeling process:**
1. Write 4 queries representing diverse taste profiles (narrative, mechanical, indie, AAA, multiplayer, story-driven, etc.)
2. For each query, identify 3–5 "good recommendations" based on community consensus + game features
3. Identify 5–10 "poor recommendations" (games that would *not* match the taste profile)
4. Human expert (gamer) validates that good recs are actually good fits and poor recs are bad

**Timeline:** 4 days (1 day per 5 queries, 3–4 hours validation per day)

### Hardware (15+ queries)

**Source:** PCGamingWiki system requirements + GPU/CPU benchmarks

**Labeling process:**
1. Write 3 queries per difficulty level:
   - Easy: High-end rig vs. modern AAA game (should "Can Run")
   - Medium: Mid-range rig vs. demanding game (should be "Borderline")
   - Hard: Low-end rig vs. modern game (should "Cannot Run")
2. For each query, validate ground-truth verdict against PCGamingWiki + YouTube benchmarks
3. Assign recommended settings (if Borderline)

**Timeline:** 2 days (1 day per 7–8 queries, 2–3 hours validation)

**Total labeling effort:** ~9 days (3 + 4 + 2), ideally done in parallel with agent implementation.

---

## Success Metrics

| Metric | Target | Owner |
|--------|--------|-------|
| Lore Keeper retrieval recall@5 | >= 0.85 | Retriever team |
| Lore Keeper answer accuracy | >= 4.0/5.0 | Lore Keeper agent |
| Lore Keeper hallucination-free rate | >= 0.95 | Self-reflection team |
| Recommender retrieval recall@5 | >= 0.80 | Retriever team |
| Recommender justification grounding | >= 0.90 | Recommender agent |
| Hardware Expert verdict accuracy | >= 0.95 | Hardware Expert agent |
| Reranker MRR improvement | >= 15% | Reranker team |
| Self-correction latency overhead | <= 1 second | All agents |
| Query expansion latency overhead | <= 500 ms | Retriever team |
| End-to-end latency (p95) | < 5 seconds | All agents |
| Token cost increase | <= 30% | Optimization team |

---

## Timeline Estimate

**Planning + Infrastructure:** 2 weeks (Steps 1.1–1.3)
**Advanced Retrieval:** 2 weeks (Steps 2.1–2.3)
**Self-Correction:** 1.5 weeks (Steps 3.1–3.2)
**Evaluation + Metrics:** 2 weeks (Steps 4.1–4.3) — parallelizable with evaluation data labeling
**Documentation + Deployment:** 1 week (Step 5.1–5.3)

**Total:** 8.5 weeks, starting after Milestones 1–4 are live.

Assumes dedicated team of 3 (1 retriever engineer, 1 agent engineer, 1 eval/labeling specialist).

---

## Future Considerations (Post-Milestone 5)

1. **Graph-based retrieval:** Model lore character/faction relationships as a graph for multi-hop queries.
2. **Embedding upgrade:** Increase from 384 to 1536 dims (full `text-embedding-3-small` output) for even better semantic search.
3. **Automated RAGAS scoring:** Integrate RAGAS (Retrieval-Augmented Generation Assessment) for real-time eval during development.
4. **Cost monitoring:** Track per-agent token usage and reranker call cost; set alerts if costs spike.
5. **A/B testing:** Deploy improved retrieval to a subset of users; measure real-world metrics (user satisfaction, follow-up questions) vs. eval metrics.
6. **Multi-language support:** Extend evaluation to non-English queries (Spanish, French, etc.) — requires re-embeddings and eval set translation.

---

## Appendix: Evaluation Query Examples

### Lore Keeper

```
Query 1: What is the name of the Daedric Prince of madness in The Elder Scrolls?
Expected: Sheogorath
Difficulty: Easy (direct fact)

Query 2: Describe the timeline of the Fallout series from 2077 onwards.
Expected: Founded on "Fallout lore is set in alternate US history; Fallout 4 is set ~210 years after nuclear war of 2077; Fallout 76 is earlier, ~25 years post-war"
Difficulty: Hard (multi-step, requires synthesis)

Query 3: Who is Malenia and what is her significance in Elden Ring?
Expected: Boss character, "Blade of Miquella", associated with scarlet rot
Difficulty: Medium (character knowledge, game mechanics)
```

### Recommender

```
Query 1: I love character-driven narrative games like Disco Elysium and Outer Wilds. What should I play next?
Good recs: Hades, Return of the Obra Dinn, 13 Sentinels, Kentucky Route Zero
Poor recs: Call of Duty, Fortnite, Elden Ring (gameplay-focused)
Difficulty: Medium (taste inference, multi-criteria matching)

Query 2: I want a co-op roguelike with punishing difficulty, like Hades but multiplayer.
Good recs: Risk of Rain 2, Cult of the Lamb (single-player but roguelike + hard), Deep Rock Galactic (co-op but not roguelike)
Poor recs: Animal Crossing, Stardew Valley, Casual platformers
Difficulty: Hard (rare combination, may not have perfect match)
```

### Hardware

```
Query 1: I have RTX 3080, i9-12900K, 32GB RAM. Can I run Cyberpunk 2077 at 1440p high?
Expected Verdict: Can Run
Expected Settings: 1440p High, 60+ fps
Difficulty: Easy (high-end rig vs. modern game, clear win)

Query 2: RTX 2070, Ryzen 5 3600, 16GB RAM — will Starfield run at recommended settings?
Expected Verdict: Borderline
Expected Settings: 1440p Medium or 1080p High, 60 fps with DLSS
Difficulty: Medium (mid-range rig, newer demanding game, needs settings guidance)

Query 3: Intel Arc A750, Pentium G5400, 8GB RAM — can I play Baldur's Gate 3?
Expected Verdict: Cannot Run
Expected Recommendation: Upgrade GPU or consider older/smaller games
Difficulty: Easy (underpowered rig, clear loss)
```
