# AI Engineering Projects

> build these after the AI topics. each one forces multiple skills at once.

**XP: 150 total** | Pick at least 2.

---

## Project 1: RAG Knowledge Assistant (50 XP)

**What:** Chat-with-your-docs that actually works well. Not a demo — production quality.
**Stack:** FastAPI + pgvector (Supabase) + Claude API + Cohere Rerank
**Time:** 10-12 hrs

**MVP:** Ingest PDFs/markdown/code -> contextual chunking -> hybrid search + reranking -> streaming answers with citations -> eval set showing >80% accuracy.

**Stretch:** Multi-user auth, conversation memory, auto-refresh embeddings, cost dashboard.

---

## Project 2: Multi-Tool Agent (50 XP)

**What:** Agent with 5+ real tools that completes multi-step tasks.
**Stack:** Claude Agent SDK + MCP servers + FastAPI
**Time:** 12-15 hrs

**MVP:** 5+ tools (web search, file reader, calculator, DB query, note-taker) -> 2+ tools via MCP -> multi-step task completion -> cost budget enforcement -> full trace logging.

**Stretch:** Multiple specialist agents, human-in-the-loop, persistent memory, web UI for monitoring.

---

## Project 3: AI API with Evals Pipeline (50 XP)

**What:** Production API using AI (classifier, extractor, moderator) with proper eval pipeline.
**Stack:** FastAPI + Claude API + Supabase + Langfuse + GitHub Actions
**Time:** 10-12 hrs

**MVP:** API that does something useful -> auth via API keys -> rate limiting -> cost tracking -> Langfuse tracing -> golden set eval in CI -> structured outputs with Pydantic.

**Stretch:** Model routing (cheap model for easy requests, expensive for hard), A/B testing prompts, quality alerts.
