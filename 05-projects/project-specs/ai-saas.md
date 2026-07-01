# AI SaaS

> build a product people pay for. not a side project — a business.

**XP: 700** | **Time: 2 weeks** | **Vibe: 🔴 locked in**

## the brief

Build and ship an AI-powered SaaS product with real auth, payments, and at least one paying user (even if it's $1).

## requirements

- [ ] User auth (Supabase Auth)
- [ ] AI-powered core feature (not a gimmick — the AI IS the product)
- [ ] Stripe payments (free tier + paid plan)
- [ ] Usage tracking and rate limiting per plan
- [ ] Landing page that explains the value prop
- [ ] Deployed on Vercel + Supabase
- [ ] At least 5 signups and 1 paid user

## ideas

1. **AI writing tool for [niche]** — Not "general writing assistant." Pick a niche: cold emails, product descriptions, academic abstracts. Niche = defensible.
2. **Document Q&A for [profession]** — Upload docs, ask questions, get cited answers. Pick a profession: lawyers, researchers, real estate agents.
3. **AI-powered [workflow] automation** — Automate a specific multi-step workflow. Invoice processing, meeting notes → action items, support ticket categorization.

## tech stack

```
Frontend:     Next.js 16 + Tailwind + shadcn/ui
Backend:      Supabase (Postgres + Auth + Edge Functions)
AI:           Claude API (Sonnet for fast, Opus for complex)
Payments:     Stripe Checkout + Customer Portal
Email:        Resend (welcome, receipts, usage alerts)
Analytics:    PostHog
Deployment:   Vercel
```

## architecture decisions to document

- Why this niche / problem
- Pricing model and why (flat vs usage-based vs hybrid)
- Model routing strategy (which model for which task)
- How you handle AI cost vs revenue margin

## you're cooked if you can't...

- [ ] Explain unit economics (cost per user vs revenue per user)
- [ ] Show payment flow end-to-end
- [ ] Articulate why someone would pay for this instead of using ChatGPT directly
- [ ] Handle a user who hits their rate limit gracefully
