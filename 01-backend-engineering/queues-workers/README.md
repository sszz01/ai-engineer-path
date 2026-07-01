# Queues & Workers

> LLM calls take 5-30 seconds. you cannot make users stare at a spinner. this is how you fix that.

**XP: 200** | **Time: 3-4 days** | **Vibe: 🟡 focused**

## tl;dr

The most important architecture pattern for AI apps: request comes in -> acknowledge immediately -> expensive AI work happens in background -> notify user when done. If you skip this, your app feels broken at 10 concurrent users.

## the move

### 1. why async processing (30 min)
LLM inference = 500ms to 30s. Document processing = minutes. Batch embedding = hours. None of this belongs in a request/response cycle. Accept the job, return a job ID, process in background, notify on completion.

### 2. Celery + Redis (2.5 hrs)
The Python standard for background jobs. Task definition, retries with exponential backoff, task chaining, rate limiting, monitoring with Flower. Redis as the message broker.

### 3. the patterns (1 hr)

| Pattern | When |
|---------|------|
| Fire and forget | "Process this document, I'll check back later" |
| Polling | Client checks `/jobs/{id}/status` periodically |
| SSE / webhooks | Server pushes status updates to client |
| Dead letter queue | Permanently failed jobs go here for debugging |

### 4. error handling for AI jobs (1 hr)
Retries with backoff (API rate limits), timeout enforcement (prevent infinite agent loops), cost budgets (stop if spend > $X), dead letter queues for forensics.

## resources

1. **Celery docs — "First Steps"** — Follow exactly. Then read Tasks and Canvas for chaining. (1.5 hrs)
2. **"Architecture Patterns with Python"** — Chapters 9-11 on events and message buses. Mental model that makes queues click. (2 hrs)
3. **Real Python — Celery + FastAPI integration** — Practical how-to. (45 min)

## build it (3 hrs) — [skip to here]

**Async document processing pipeline:**
- FastAPI endpoint: POST document URL -> returns job ID immediately
- Celery worker: downloads document, chunks it, generates embeddings
- Store results in Postgres
- Status endpoint: GET `/jobs/{id}` returns progress percentage
- Retry logic with exponential backoff for embedding API failures
- Dead letter queue for permanently failed jobs
- Flower dashboard for monitoring

**Bonus XP (+50):** Add SSE endpoint that streams job progress in real-time.

## you're cooked if you can't...

- [ ] Explain why you can't call the LLM inside the request handler
- [ ] Set up Celery with Redis and define async tasks
- [ ] Implement retries with exponential backoff
- [ ] Explain what a dead letter queue is and when you need one
- [ ] Monitor Celery tasks and debug a failed job
