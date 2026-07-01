# Solo Founder Stack

> one stack. no decisions to agonize over. just build.

**XP: 150** | **Time: 2-3 days** | **Vibe: 🟢 chill**

## tl;dr

This is opinionated on purpose. Optionality is the enemy of shipping.

## the stack (July 2026)

```
Frontend:       Next.js 16 + Tailwind CSS v4 + shadcn/ui
Backend:        Supabase (Postgres + Auth + Edge Functions + Storage)
AI:             Claude API (all AI features)
Embeddings:     OpenAI text-embedding-3
Vector Search:  pgvector (inside Supabase Postgres)
Payments:       Stripe Checkout + Billing
Email:          Resend
Hosting:        Vercel (frontend) + Supabase (backend)
Analytics:      PostHog (free tier)
Errors:         Sentry (free tier)
CI/CD:          GitHub Actions
Dev Tools:      Claude Code + Cursor
```

## why this, why not that

| Choice | Why | Not Using |
|--------|-----|-----------|
| Next.js | Largest ecosystem, instant Vercel deploys | SvelteKit, Remix, Astro |
| Supabase | Postgres + Auth + Storage + Edge in one place | Firebase, PlanetScale, custom |
| Claude API | Best reasoning, best tools, best agents | OpenAI as primary |
| pgvector | Vector search in existing Postgres. Zero extra services | Pinecone, Weaviate |
| Stripe | Industry standard, no monthly fee, best docs | Paddle, LemonSqueezy |
| Vercel | Push-to-deploy, preview URLs, edge network | Netlify, Cloudflare Pages |

## when to break the stack

- **Need background workers**: Add Railway (FastAPI + Celery)
- **Need real-time**: Supabase Realtime handles most cases
- **Need heavy ML**: Python service on Railway/Render
- **Need global low-latency**: Fly.io instead of Railway

**The rule:** Don't change the stack until the stack is the bottleneck. If you're not growing, it's your product, not your tech.

## you're cooked if you can't...

- [ ] Spin up Next.js + Supabase from scratch in 30 minutes
- [ ] Add Stripe payments in under 2 hours
- [ ] Integrate Claude API for an AI feature
- [ ] Deploy to Vercel with zero config
- [ ] Resist the urge to "evaluate alternatives" before building
