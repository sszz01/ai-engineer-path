# Backend Projects

> build these before touching AI. they force the fundamentals.

**XP: 200 total** | Pick at least 2.

---

## Project 1: URL Shortener API (75 XP)

**What:** Production-grade bit.ly clone.
**Why:** Forces high-read caching, unique ID generation, analytics, clean API design.
**Stack:** FastAPI + Postgres + Redis
**Time:** 6-8 hrs

**MVP:** POST `/shorten` (returns short code) + GET `/{code}` (redirects) + GET `/{code}/stats` (clicks, referrers) + Redis cache for hot URLs + rate limiting per API key.

**Stretch:** Custom codes, expiry dates, QR gen, bulk shortening.

**Done when:** Deployed. Handles 100 req/s. Has docs a stranger could use.

---

## Project 2: Job Queue Dashboard (75 XP)

**What:** Submit long-running jobs, process in background, show status in real-time.
**Why:** This is THE pattern every AI product uses. Learn it on simple tasks, apply it to AI later.
**Stack:** FastAPI + Celery + Redis + Postgres + SSE
**Time:** 8-10 hrs

**MVP:** POST `/jobs` (submit) + GET `/jobs/{id}` (status) + GET `/jobs/{id}/stream` (SSE real-time updates) + worker retries + job history with filtering.

**Stretch:** Priority queues, job cancellation, webhook callbacks, Prometheus metrics.

**Done when:** Deployed with API + worker + Redis. Handles 50 concurrent jobs. Has monitoring.

---

## Project 3: Multi-Tenant Notes API (50 XP)

**What:** Notes API where each user only sees their own data. The SaaS backend pattern.
**Why:** Forces auth, multi-tenancy, data isolation. The exact pattern for any B2B product.
**Stack:** FastAPI + Supabase (Postgres + Auth + RLS)
**Time:** 6-8 hrs

**MVP:** Supabase Auth + CRUD for notes with full-text search + RLS (users ONLY see their data) + tagging (many-to-many) + pagination.

**Stretch:** Sharing notes with permissions, webhooks, JSON/Markdown export, API key access.

**Done when:** Deployed on Supabase. RLS tested (user A can't see user B's data).
