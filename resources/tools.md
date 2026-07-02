# Tools

> opinionated on purpose. these are the tools you'll actually use.

## dev environment

| Tool | Cost | The Move |
|------|------|----------|
| **Claude Code** | $20/mo (Pro) | Terminal AI agent. Primary dev tool. Complex architecture, refactoring, deep codebase work. |
| **Cursor** | $20/mo | AI-native IDE. Inline completion + file edits. Complements Claude Code. |
| **VS Code** | Free | If not paying for Cursor. Extension ecosystem unmatched. |

### Claude Code plugins worth installing

| Plugin | Installs | What It Does |
|--------|----------|-------------|
| **everything-claude-code (ecc)** | 169K+ | 48 agents, 183 skills, 79 commands across 20+ stacks |
| **feature-dev** | 89K+ | 7-phase structured feature dev with multi-agent codebase exploration |
| **mempalace** | 57K+ | MCP memory plugin. 19 tools, RAG-enhanced recall across sessions |
| **/simplify** | built-in | 3 parallel review agents for post-implementation QA |
| **/code-review** | built-in | 4 independent review agents with confidence scoring |

## AI / LLM

| Tool | Cost | The Move |
|------|------|----------|
| **Claude API** | Pay per use | Primary LLM. Haiku = cheap tasks, Sonnet = most things, Opus = complex reasoning. |
| **OpenAI API** | Pay per use | Secondary. GPT-4o for multimodal, text-embedding-3 for embeddings. |
| **Langfuse** | Free tier | Open-source LLM observability. Trace every call. Essential for production. |
| **Logfire** (Pydantic) | Free (10M spans/mo) | If using PydanticAI. 2 lines to integrate. OpenTelemetry-native. |

## agent frameworks

| Tool | Stars | When |
|------|-------|------|
| **Claude Agent SDK** | 8.4K | Claude-native agents. Simplest mental model. Start here. |
| **PydanticAI** | 16K+ | Type-safe agents. FastAPI-like DX. TestModel for free CI testing. Model-agnostic (20+ providers). Best structured outputs. |
| **LangGraph** | 32.6K | Production multi-agent. Stateful, checkpointing, human-in-the-loop. Steeper curve. |
| **CrewAI** | 51.9K | Fast prototyping. Role-based multi-agent in ~20 lines. Demos and MVPs. |
| **MCP SDK** | — | Building MCP servers. Universal tool standard. Learn regardless of framework. |

## MCP servers (pre-built integrations)

Don't build what already exists. These are production-ready:

| Server | What It Does | Install |
|--------|-------------|---------|
| **GitHub (official)** | PRs, issues, code search, Actions logs | `claude mcp add --transport http github` |
| **Playwright** (30K stars) | Browser automation, screenshots, a11y tree | `npx @playwright/mcp@latest` |
| **Sentry (official)** | Production errors, stack traces, breadcrumbs | `claude mcp add --transport http sentry` |
| **Context7** | Live version-pinned library docs in context | `npx @upstash/context7-mcp` |
| **Supabase (official)** | Postgres, auth, storage, edge functions | HTTP transport |
| **Firecrawl** (6.5K stars) | Scrape any URL → clean markdown/JSON | API key required |
| **Notion (official)** | Read/write pages, databases, properties | HTTP transport |
| **Composio** | Single endpoint for 250+ app integrations | Managed OAuth |

**Registries:** modelcontextprotocol.io/examples (official), glama.ai/mcp/servers (searchable), awesome-mcp-servers (GitHub)

**Rule of thumb:** 3-6 active servers max. Past ~50 tools, model accuracy degrades. Each server = 5K-15K tokens burned.

## backend / database

| Tool | Cost | The Move |
|------|------|----------|
| **FastAPI** | Free | THE Python API framework for AI. Async, typed, Pydantic, auto-docs. |
| **Supabase** | Free → $25/mo | Postgres + Auth + Storage + Edge Functions + Realtime. Entire backend in one. |
| **pgvector** | Free | Vector search inside Postgres. No separate vector DB until serious scale. |
| **Redis** | Free / $0+ (Upstash) | Caching, rate limiting, queues. Upstash for serverless. |
| **Celery** | Free | Python background jobs. Pair with Redis. Standard for async AI tasks. |

## modern Python toolchain (2026)

| Tool | Replaces | Why |
|------|----------|-----|
| **uv** | pip, poetry, venv | 10-100x faster package management. The new default. |
| **ruff** | flake8, black, isort | Linter + formatter in one. Written in Rust. Instant. |
| **DuckDB** | pandas for analytics | SQL on local files. Parquet support. Fast. |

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
| **PyTorch / TensorFlow** | You're an AI engineer, not training models from scratch. API SDKs only. |
