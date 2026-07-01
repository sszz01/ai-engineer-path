# AI Agent Product

> build an agent that actually does something useful. not a chatbot with extra steps.

**XP: 800** | **Time: 2 weeks** | **Vibe: 🔴 locked in**

## the brief

Build an AI agent that solves a real workflow problem. Must use tools, manage context across turns, handle edge cases without blowing up.

## requirements

- [ ] Agent with 3+ tools (at least 1 external API)
- [ ] Context engineering: system prompt, memory, retrieved context working together
- [ ] Streaming responses (SSE or WebSocket)
- [ ] Graceful degradation when tools fail
- [ ] Cost tracking per conversation
- [ ] Deployed and accessible (not localhost)

## ideas (pick one or create your own)

1. **Research agent** — Takes topic, searches multiple sources (Exa, ArXiv, HN), synthesizes report with citations, saves to Notion/Google Docs
2. **Code review agent** — Connects to GitHub, reviews PRs against custom rules, posts inline comments, tracks patterns over time
3. **Job application agent** — Scrapes postings, matches to resume, drafts cover letters, tracks applications (you literally need this)

## tech stack

```
Framework:    Claude Agent SDK or PydanticAI
Backend:      FastAPI + Supabase
Tools:        MCP servers for external integrations
Frontend:     Next.js (chat UI with streaming)
Deployment:   Vercel (frontend) + Railway (backend)
Observability: Langfuse or Phoenix
```

## architecture decisions to document

- Why you chose your agent framework
- How you manage context window (what goes in, what gets summarized, what gets dropped)
- Tool error handling strategy
- Cost optimization approach (model routing, caching)

## you're cooked if you can't...

- [ ] Explain your agent's architecture in 2 minutes
- [ ] Show it handling a tool failure gracefully
- [ ] Show cost per conversation
- [ ] Demo it to someone who doesn't know what an "agent" is
