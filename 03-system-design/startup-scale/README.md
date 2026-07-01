# Startup Scale

> the biggest mistake founders make: building for 1M users when they have 10

**XP: 100** | **Time: 2-3 days** | **Vibe: 🟢 chill**

## tl;dr

Architecture should match your stage. Building microservices at 100 users is self-harm. Running Kubernetes for a solo SaaS is a speed run to burnout. Match your complexity to your scale.

## the stages

### 10 users (week 1-2)
```
Next.js (Vercel) -> Supabase (Postgres + Auth) -> Claude API
```
Don't build: microservices, queues, caching, custom auth, monitoring dashboards.
Do build: the core feature. Nothing else.

### 1,000 users (month 2-3)
Same monolith. Add Sentry (errors) + PostHog (analytics) + Resend (email). That's it.

### 10,000 users
Split AI backend from web app. Add background workers (Celery + Redis). Model routing for cost optimization. Redis caching. Proper CI/CD.

### 100,000 users
DB read replicas, CDN, Langfuse for LLM observability, rate limiting per user tier, cost budgets.

### 1,000,000 users
You're hiring a team. Consider own infra for cost. Evaluate managed services vs self-hosted. K8s might make sense now. Not before.

**The rule:** Build for current stage + one ahead. Three stages ahead = most common startup killer.

## resources

1. **"The Solo Founder Stack" (masturbyte.com)** — Opinionated stack for solo builders. (30 min)
2. **"Best Tech Stack for Startups 2026" (agentfounder.ai)** — Next.js + Supabase + Claude API breakdown. (30 min)
3. **"From Zero to Two AI SaaS Products" (hassanr.com)** — Real solo dev building two products. Hard-won lessons. (45 min)

## you're cooked if you can't...

- [ ] Articulate what NOT to build at each stage
- [ ] Estimate monthly infra cost at each scale
- [ ] Know when to split a monolith (later than you think)
- [ ] Design a system that works at 10 users and doesn't need rewriting at 10K
