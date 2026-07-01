# Infra on a Budget

> run a real product for under $50/mo. no excuses.

**XP: 100** | **Time: 2 days** | **Vibe: 🟢 chill**

## tl;dr

The "I can't afford infrastructure" excuse died in 2024. Free tiers cover you until revenue.

## the cost breakdown (July 2026)

| Service | Free Tier | Paid | Upgrade When |
|---------|-----------|------|-------------|
| **Vercel** | 100GB bandwidth | $20/mo | Team features needed |
| **Supabase** | 500MB DB, 50K auth users | $25/mo | Storage/bandwidth limits |
| **Stripe** | No monthly fee | 2.9% + 30¢/tx | Never — scales with revenue |
| **Resend** | 100 emails/day | $20/mo | Exceed daily limit |
| **Sentry** | 5K errors/mo | $26/mo | More volume |
| **PostHog** | 1M events/mo | Usage-based | Exceed 1M events |
| **Claude API** | Pay per use | ~$3/MTok (Sonnet) | Scales with usage |
| **Railway** | $5 credit/mo | Usage-based | Need background workers |

**Total at launch: $0-$25/mo.** Only variable cost is LLM usage.

## AI cost optimization (learn these early)

| Technique | Savings | Effort |
|-----------|---------|--------|
| **Prompt caching** | Up to 90% on repeated system prompts | 5 min to enable |
| **Model routing** | 50-70% by using Haiku for simple tasks | 2 hrs to implement |
| **Response caching** | 30-50% for similar queries | 1 hr with Redis |
| **Rate limiting** | Prevents abuse/runaway costs | Built into most frameworks |
| **Batch processing** | ~50% cheaper per token | Use when not real-time |

## you're cooked if you can't...

- [ ] Estimate monthly infra cost for 1K users
- [ ] Name every free tier in the solo founder stack
- [ ] Implement prompt caching and model routing
- [ ] Explain when to start paying for infra (when revenue > cost)
