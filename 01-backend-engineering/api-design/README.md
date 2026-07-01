# API Design

> your API is the contract between your system and everything that talks to it. mess this up and every consumer pays.

**XP: 200** | **Time: 5-6 days** | **Vibe: 🟡 focused**

## tl;dr

FastAPI is THE Python API framework for AI backends. Learn it properly. Also learn SSE (Server-Sent Events) because every AI product streams LLM responses token-by-token. REST for most things, SSE for streaming, gRPC only when you actually need it.

## the move

### 1. FastAPI deep dive (3 hrs)
Path params, query params, Pydantic request/response models, dependency injection, middleware, async endpoints. FastAPI auto-generates OpenAPI docs — that's your API documentation for free.

### 2. REST done right (1.5 hrs)
Resource naming, HTTP methods (GET/POST/PUT/DELETE actually mean things), status codes, cursor pagination (not offset — offset breaks at scale), versioning (`/v1/`).

### 3. streaming with SSE (1.5 hrs)
Every AI product streams responses. SSE is simpler than WebSockets and handles 90% of LLM streaming use cases. Learn `StreamingResponse` in FastAPI + EventSource on the client side.

### 4. error handling + idempotency (1 hr)
Structured error responses (not just `{"error": "something broke"}`). Idempotency keys for retries — because LLM calls are expensive and you don't want duplicates.

## resources

1. **FastAPI docs — Tutorial** then **Advanced** — Best framework docs in Python. Period. Read: path ops, models, dependencies, middleware, streaming. (2 hrs)
2. **Stripe API docs** — Not a tutorial. A reference. Study how Stripe structures endpoints, errors, pagination. This is what good looks like. (30 min)
3. **"Design APIs You Won't Hate" by Phil Sturgeon** — Chapters 1-6 only. Mental model for resource design. (1 hr)

## build it (4 hrs) — [skip to here]

**Bookmarks API with streaming:**
- CRUD endpoints for bookmarks (proper REST naming)
- Pydantic models for all request/response schemas
- Cursor-based pagination
- SSE endpoint that simulates streaming AI output (token by token)
- API key auth middleware
- Structured error handling (custom exception handler)
- Auto-generated OpenAPI docs that a stranger could read and use

**Bonus XP (+50):** Add rate limiting per API key using Redis.

## you're cooked if you can't...

- [ ] Build a FastAPI service from scratch without copying a tutorial
- [ ] Implement SSE streaming responses
- [ ] Explain why cursor pagination beats offset pagination
- [ ] Design a REST API that makes sense from the docs alone
- [ ] Study the Stripe API and articulate what makes it good
