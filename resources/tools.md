# Tools

> opinionated on purpose. these are the tools you'll actually use.

## dev environment

| Tool | Cost | The Move |
|------|------|----------|
| **Claude Code** | $20/mo (Pro) | Terminal AI agent. Primary dev tool. Complex architecture, refactoring, deep codebase work. |
| **Cursor** | $20/mo | AI-native IDE. Inline completion + file edits. Complements Claude Code. |
| **VS Code** | Free | If not paying for Cursor. Extension ecosystem unmatched. |

## AI / LLM

| Tool | Cost | The Move |
|------|------|----------|
| **Claude API** | Pay per use | Primary LLM. Haiku = cheap tasks, Sonnet = most things, Opus = complex reasoning. |
| **OpenAI API** | Pay per use | Secondary. GPT-4o for multimodal, text-embedding-3 for embeddings. |
| **Langfuse** | Free tier | Open-source LLM observability. Trace every call. Essential for production. |

## agent frameworks

| Tool | When |
|------|------|
| **Claude Agent SDK** | Claude-native agents. Simplest mental model. Start here. |
| **PydanticAI** | Type-safe agents. FastAPI-like DX. Model-agnostic. |
| **LangGraph** | Production multi-agent. Stateful, checkpointing, human-in-the-loop. Steeper curve. |
| **CrewAI** | Fast prototyping. Role-based multi-agent in ~20 lines. Demos and MVPs. |
| **MCP SDK** | Building MCP servers. Universal tool standard. Learn regardless of framework. |

## backend / database

| Tool | Cost | The Move |
|------|------|----------|
| **FastAPI** | Free | THE Python API framework for AI. Async, typed, Pydantic, auto-docs. |
| **Supabase** | Free → $25/mo | Postgres + Auth + Storage + Edge Functions + Realtime. Entire backend in one. |
| **pgvector** | Free | Vector search inside Postgres. No separate vector DB until serious scale. |
| **Redis** | Free / $0+ (Upstash) | Caching, rate limiting, queues. Upstash for serverless. |
| **Celery** | Free | Python background jobs. Pair with Redis. Standard for async AI tasks. |

## frontend (just enough to ship)

| Tool | The Move |
|------|----------|
| **Next.js** | Full-stack React. SSR, API routes. Default for solo founders. |
| **Tailwind CSS** | Utility-first CSS. Stop writing custom CSS. |
| **shadcn/ui** | Copy-paste React components. You own the code. |

## deployment

| Tool | Cost | The Move |
|------|------|----------|
| **Vercel** | Free → $20/mo | Deploy Next.js in 30 seconds. Preview URLs on every PR. |
| **Railway** | $5/mo usage | Python backends, workers, databases. Modern Heroku. |
| **Docker** | Free | Containerize everything. Every platform runs containers. |
| **GitHub Actions** | Free (public) | CI/CD. Tests, lint, deploy on every push. |

## monitoring / payments / email

| Tool | Cost | The Move |
|------|------|----------|
| **Sentry** | Free tier | Error tracking. Know when things break. |
| **PostHog** | Free (1M events) | Product analytics. Track what users do. |
| **Stripe** | Per transaction | Payments. No monthly fee. Best docs. |
| **Resend** | Free (100/day) | Transactional email. Simplest API. |

## you don't need (yet)

| Tool | Why Not |
|------|---------|
| **Kubernetes** | You're not Google. Managed platforms handle scaling. |
| **Pinecone / Weaviate** | pgvector until serious scale. |
| **Kafka** | Redis Pub/Sub or Celery handles your async needs. |
| **GraphQL** | REST + SSE covers AI app needs. |
| **Terraform** | Managed platforms eliminate most infra management. |
| **Custom auth** | Use Supabase Auth. Building auth from scratch in 2026 is ego, not engineering. |
