# AI System Design

> AI workloads break every assumption traditional backends make. different latency, different errors, different costs.

**XP: 200** | **Time: 4-5 days** | **Vibe: 🔴 locked in**

## tl;dr

Traditional backends: 10-50ms responses, deterministic, exact-match caching. AI backends: 500ms-30s responses, non-deterministic, semantic caching, confidence scores instead of error codes. Different game, different playbook.

## the patterns that matter

### 1. model router (1.5 hrs)
Use Haiku ($0.25/MTok) for simple tasks, Sonnet ($3/MTok) for most things, Opus ($15/MTok) for complex reasoning. A keyword/complexity classifier routes requests. Saves 60-70% cost without quality loss. Build this early.

### 2. streaming-first (1 hr)
Users stare at blank screens for 5-30s without streaming. SSE streams tokens as generated. First token in <500ms. Perceived latency drops dramatically. Every AI product does this.

### 3. graceful degradation (1 hr)
LLM API goes down. Your whole app breaks. Fix: fallback chain. Claude -> OpenAI -> cached response -> "I can't answer right now." Never show a 500 to users.

### 4. context management architecture (1.5 hrs)
Context windows are large (200K tokens for Claude) but not free. Tiered context: system prompt (always) + recent conversation (always) + retrieved chunks (dynamic) + user state (selective). Explicit budget per request. "Context rot" is real — attention degrades at token 150K.

### 5. async AI processing (1 hr)
Long-running AI tasks (document processing, batch analysis, multi-agent runs) need the job queue pattern from Phase 1. Accept work -> background process -> notify on completion.

## resources

1. **"AI System Design Patterns for 2026" by Zen Van Riel** — Best practical overview. Model routing, streaming, degradation. (1 hr)
2. **System Design Bible — AI Era chapters 7-11** — LLM infrastructure, RAG systems, agent architecture, vector DBs, LLMOps. (3 hrs)
3. **"Designing Data-Intensive Applications" by Kleppmann** — The classic. Chapters 1-3, 5-6. Foundational thinking that applies perfectly to AI backends. (5 hrs)

## build it (4 hrs) — [skip to here]

**AI system with production patterns:**
- Model router: routes queries to Haiku vs Sonnet vs Opus based on estimated complexity
- Semantic cache: similar queries hit cache (cosine similarity threshold), skip the LLM
- Streaming responses via SSE
- Fallback chain: primary model -> fallback model -> cached response
- Cost tracking per request
- Measure: cost savings from routing + caching vs always using Opus

**Bonus XP (+40):** Add a "context budget" system that automatically summarizes old conversation turns to stay within token limits.

## you're cooked if you can't...

- [ ] Design an AI system that handles model failures gracefully
- [ ] Implement a model router and explain cost/quality tradeoffs
- [ ] Design semantic caching for LLM responses
- [ ] Know when to process AI tasks sync vs async
- [ ] Estimate infrastructure cost at 1K, 10K, 100K daily users
