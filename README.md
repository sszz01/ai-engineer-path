# AI Engineer Path

> you're not learning AI. you're building an arsenal.

A project-driven path to becoming a founding-level AI engineer. No lectures. No 40-hour courses. Build things, ship things, learn by doing.

**The ratio: 70% building, 30% learning.** If you're just reading, you're speedrunning nothing.

---

## How This Works (ADHD Edition)

This repo is designed for brains that hate walls of text and need dopamine to function. Here's how to actually use it:

- **15-30 min chunks.** Every section fits one focus block. Hit a wall at 20 min? Stop. Come back later. That's not quitting — that's how your brain works.
- **Permission to stop.** Every topic has time estimates. Do 15 minutes and bounce? That counts. Progress is additive — missing a day means you didn't gain XP today, not that you lost what you built.
- **Skip to the build.** Every topic has a `[skip to here]` link. Theory boring you? Jump straight to building. You'll learn the theory by doing.
- **Container scheduling.** Block 1-2 hours for "AI engineer stuff" — not "read section 2.3 from 9:00-9:15." Let your brain flow between related tasks within the block.
- **Dopamine pairing.** Put on a playlist or podcast while grinding exercises. Pair the work with something your brain actually wants. That's not cheating — it's accommodation.
- **Quest framing.** Each phase is a quest line. Each topic is a mission. Each "build it" is a boss fight. XP is the reward. It sounds cringe but your dopamine system doesn't care — it just wants the number to go up.

---

## SPEEDRUN (the 4-week minimum viable path)

If you have 4 weeks before you need to be dangerous, do ONLY this:

| Week | Quest | XP |
|------|-------|-----|
| 1 | Python async + Pydantic crash course → build a FastAPI service | 200 |
| 2 | Claude API + structured outputs → build a CLI tool that does something useful | 300 |
| 3 | RAG pipeline (pgvector + hybrid search) → chat with your own docs | 400 |
| 4 | Agent with 3+ tools via MCP → ship it publicly | 500 |

That's it. **1,400 XP.** You now know more than 90% of "AI engineers" on LinkedIn. Go build something real or continue to the full path below.

---

## The Full Path

| Phase | Quest Line | XP | Time |
|-------|-----------|-----|------|
| **00** | [Foundations](./00-foundations/) | 500 | 2 weeks |
| **01** | [Backend Engineering](./01-backend-engineering/) | 1,200 | 4-5 weeks |
| **02** | [AI Engineering](./02-ai-engineering/) | 2,000 | 6-8 weeks |
| **03** | [System Design](./03-system-design/) | 800 | 3 weeks |
| **04** | [Startup Engineering](./04-startup-engineering/) | 600 | 2 weeks |
| **05** | [Capstone Projects](./05-projects/) | 1,500+ | Ongoing |

**Total: ~6,600 XP** to founding-engineer level.

## XP System

Every topic and exercise has an XP value. Track your progress. XP only counts when you BUILD the thing, not when you read about it.

| XP | Level | You Can... |
|----|-------|-----------|
| 0-500 | **Dangerous Beginner** | Build basic things without copying tutorials |
| 500-1,500 | **Shipping Junior** | Build and deploy a real AI product |
| 1,500-3,000 | **Legit AI Engineer** | Architect, build, and evaluate AI systems |
| 3,000-5,000 | **Senior Builder** | Lead technical decisions at a startup |
| 5,000+ | **Founding Engineer** | Build the whole thing yourself |

No fake badges. No streaks (streaks punish missed days — we don't do that here). Just additive progress.

## Current Meta (July 2026)

| What | The Move |
|------|---------|
| Agent frameworks | Claude Agent SDK (start) → LangGraph (production) → PydanticAI (typed, 16K+ stars) |
| Integration standard | MCP `2026-07-28` spec (stateless, MCP Apps, Tasks) + A2A (agent-to-agent) |
| The meta-skill | **Context engineering** > prompt engineering. It's about what the model knows, not how you ask. |
| MCP breaking change | July 2026 spec kills sessions. Stateless. Learn the new way, not the old. |
| Top RAG skill | Hybrid search (BM25 + vector) with reranking. Vectorless RAG emerging. |
| Solo founder stack | Next.js + Supabase + Vercel + Claude API + Stripe. Under $50/mo. |
| Python toolchain | **uv** (package mgmt) + **ruff** (lint/format) + typed Python + DuckDB |
| What's getting you hired | Shipped projects with evals > post-mortems > everything else |
| What does NOT matter | PhD, certifications, Kaggle medals, PyTorch, fine-tuning experience (18% of job posts) |
| MCP security | 30+ CVEs in H1 2026. Tool poisoning is real. Learn defenses. |

## What Actually Gets You Hired (from 4,894 real job descriptions)

Based on [alexeygrigorev/ai-engineering-field-guide](https://github.com/alexeygrigorev/ai-engineering-field-guide) analysis:

**Table stakes:** Python (typed, async, FastAPI), RAG architecture, LLM API integration, Docker

**What separates you:** Eval infrastructure (Langfuse, promptfoo), agent-loop debugging, cost ops (model routing, token budgets), production reliability (retries, fallbacks, structured outputs), observability

**The ratio:** "The 2026 AI engineer job is 40% software engineering, 30% system design, 20% LLM integration, 10% ML theory. Most candidates prepare in the exact opposite ratio."

**Strongest portfolio signal:** Post-mortems. "The honest write-up of something that broke and how you fixed it" is the artifact founders remember most.

## Progress Tracker

Copy this to a file or Notion. Fill in the bars as you go.

```
Phase 0 — Foundations:          ░░░░░░░░░░░░░░░░░░░░  0/500 XP
Phase 1 — Backend Engineering:  ░░░░░░░░░░░░░░░░░░░░  0/1,200 XP
Phase 2 — AI Engineering:       ░░░░░░░░░░░░░░░░░░░░  0/2,000 XP
Phase 3 — System Design:        ░░░░░░░░░░░░░░░░░░░░  0/800 XP
Phase 4 — Startup Engineering:  ░░░░░░░░░░░░░░░░░░░░  0/600 XP
Phase 5 — Capstone Projects:    ░░░░░░░░░░░░░░░░░░░░  0/1,500 XP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL                           ░░░░░░░░░░░░░░░░░░░░  0/6,600 XP
Level: Dangerous Beginner

Replace ░ with █ as you earn XP. Each █ = 5% of phase total.
Example: 250/500 XP = ██████████░░░░░░░░░░
```

## Resources

- [Books](./resources/books.md) — only books worth reading, ranked by ROI
- [Courses](./resources/courses.md) — only courses worth watching, most are free
- [People to Follow](./resources/people-to-follow.md) — builders, not influencers
- [Tools](./resources/tools.md) — opinionated stack, no decision paralysis
