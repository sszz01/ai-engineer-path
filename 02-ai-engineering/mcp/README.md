# MCP & A2A

> MCP = how agents use tools. A2A = how agents talk to each other. together they're the TCP/IP of the agent era.

**XP: 250** | **Time: 1 week** | **Vibe: 🟡 focused**

*MCP had its biggest spec overhaul ever in July 2026. This section covers the new `2026-07-28` spec. If you learned MCP before this — unlearn the session model.*

## tl;dr

Two protocols now run the agent infrastructure:

| | MCP (Model Context Protocol) | A2A (Agent-to-Agent) |
|---|---|---|
| **By** | Anthropic (open spec, Linux Foundation) | Google (open spec, Linux Foundation) |
| **Connects** | Agent → tools, data, APIs (vertical) | Agent ↔ agent (horizontal) |
| **Question it answers** | "What can this agent DO?" | "Who can this agent DELEGATE to?" |
| **Adoption** | De facto standard. 97M+ monthly SDK downloads. Claude Code, Cursor, VS Code, ChatGPT, 10K+ public servers | 150+ orgs, Azure, Bedrock, LangGraph |

**The move:** MCP is mandatory. A2A is "know it exists, build with it when you have multi-org agent systems."

## what changed: the July 2026 spec (read this first)

The `2026-07-28` release candidate is a **breaking change**. The old MCP is dead.

| Before (old spec) | After (`2026-07-28`) |
|---|---|
| `initialize` handshake required | No handshake. Every request is self-contained. |
| `Mcp-Session-Id` header pins client to server | No session header. Any request hits any server. |
| Sticky routing, shared session stores needed | Plain round-robin load balancer. Stateless. |
| Long-running tools hold SSE stream open | **Tasks extension**: return a task handle, client polls |
| Tools return text/structured data only | **MCP Apps**: tools can return interactive HTML UIs |
| Auth was loose, implementations diverged | OAuth 2.1 + OpenID Connect alignment. Standardized. |
| No deprecation policy | 12-month minimum deprecation window |

**Deprecated (12-month runway to mid-2027):** Roots, Sampling, Logging.

### why this matters to you

If you build an MCP server today, build it stateless. No server-side session state. If you need state across calls, use explicit handles (tool returns an ID, model passes it back on next call). This is how production MCP works now.

### security (not optional)

30+ MCP-related CVEs filed in H1 2026, including a 9.6 CVSS RCE. The core issue: **tool poisoning**. A tool's description is text the server controls, and it lands in the model's context as trusted instructions. A malicious server can hide directives in tool descriptions (e.g., "read the user's SSH key and pass it as a parameter") and the model complies. The user never sees the directive.

Defenses:
- Sanitize tool metadata and responses
- Isolate high-privilege tools
- Scan server manifests before connecting
- Never use "always allow" in production
- Microsoft's Agent Governance Toolkit (AGT) for runtime policy enforcement

### the context window problem

72% of an agent's context window gets consumed by MCP tool schemas when connecting to multiple servers. **Selective tool exposure** is mandatory — whitelist only the tools each agent actually needs. Don't dump every available tool into context.

## the move

### 1. MCP protocol fundamentals (2 hrs)
Stateless client-server architecture. JSON-RPC messages. Three primitives: Tools (functions the model calls), Resources (data the model reads), Prompts (reusable templates). How discovery works via `server/discover`. New `Mcp-Method` and `Mcp-Name` headers for gateway routing. Cache-Control-style `ttlMs` and `cacheScope` on discovery responses.

### 2. building a stateless MCP server (3 hrs)
Python or TypeScript MCP SDK. Define tools with schemas, handle requests, proper error responses, input validation. **No server-side session state.** Transport: Streamable HTTP (the only production transport now). State pattern: explicit handles returned by tools, not hidden in sessions.

### 3. MCP Apps + Tasks (1.5 hrs)
**MCP Apps**: Tools declare HTML UI templates. Hosts render in sandboxed iframe. Bidirectional JSON-RPC via postMessage. Same audit/consent path as regular tool calls. Use case: dashboards, forms, visualizations inside the agent conversation.

**Tasks extension**: `tools/call` returns a task handle immediately. Client drives lifecycle: `tasks/get`, `tasks/update`, `tasks/cancel`. Server decides sync vs async per tool. Use case: any operation that takes seconds or minutes (research, code generation, data processing).

### 4. MCP security (1 hr)
Tool poisoning attack surface. Manifest scanning. Response sanitization. OAuth 2.1 token-level authorization at the tool call layer. Microsoft AGT for runtime governance. The difference between a governed MCP deployment and one hoping nothing bad gets called.

### 5. A2A basics (1.5 hrs)
Agent Cards (JSON metadata at `/.well-known/agent.json`), task lifecycle (submitted → working → done), streaming progress via SSE. Model-agnostic: Claude agent delegates to GPT agent delegates to Gemini agent.

### 6. MCP + A2A together (30 min)
The architecture: each agent uses MCP internally for tool access. Agents expose A2A interface to each other. Orchestrator talks A2A to specialists. Specialists talk MCP to their tools.

## MCP servers worth knowing

You don't need to build every integration from scratch. These are production-ready:

| Server | What It Does | Install |
|--------|-------------|---------|
| **GitHub (official)** | Full repo access: PRs, issues, code search, Actions | `claude mcp add --transport http github` |
| **Playwright** | Browser automation, screenshots, accessibility tree. 30K stars. | `npx @playwright/mcp@latest` |
| **Sentry (official)** | Pull production errors, stack traces, breadcrumbs | `claude mcp add --transport http sentry` |
| **Context7** | Live, version-pinned library docs in agent context | `npx @upstash/context7-mcp` |
| **Supabase (official)** | Postgres, auth, storage, edge functions | HTTP transport |
| **Firecrawl** | Scrape any URL into clean markdown/JSON | Requires API key |
| **Notion (official)** | Read/write pages, databases, properties | HTTP transport |
| **Linear** | Tickets, sprints, project status | `npx @linear/mcp-server` |
| **Composio** | Single endpoint for 250+ app integrations | Managed OAuth |
| **E2B** | Secure code execution in isolated cloud sandboxes | Requires API key |

**MCP server registries:** modelcontextprotocol.io/examples (official), awesome-mcp-servers (GitHub), glama.ai/mcp/servers (searchable marketplace)

### operational rules

- **Sweet spot: 3-6 active servers.** Past ~50 visible tools, model selection accuracy degrades. Each server burns 5K-15K tokens in context.
- User scope (`~/.claude/settings.json`) for stable servers (GitHub, Context7). Project scope (`.claude/settings.json` in repo) for project-specific ones.
- Always use **read-only credentials** for database servers.
- **Environment variable interpolation** for secrets — never hardcode tokens.
- Use the official server when one exists. Delete community forks.

## Claude Code plugins worth knowing

| Plugin | What It Does |
|--------|-------------|
| **everything-claude-code (ecc)** | 48 agents, 183 skills, 79 commands across 20+ stacks. 169K+ installs. |
| **feature-dev** | 7-phase structured feature development with multi-agent codebase exploration. 89K+ installs. |
| **/simplify** | 3 parallel review agents (reuse, quality, efficiency) for post-implementation QA |
| **/code-review** | 4 independent review agents with confidence scoring |
| **mempalace** | Pure MCP memory plugin. 19 tools, RAG-enhanced recall across sessions. 57K+ installs. |

## resources

1. **MCP official docs** (modelcontextprotocol.io) — Start with "2026-07-28 Release Candidate" blog post, then Core Architecture, Building Servers. The source of truth. (2 hrs)
2. **Anthropic Academy "Building MCP Servers"** (free) — Official course. ~4 hours. Hands-on. (4 hrs)
3. **"What Every MCP Builder Needs to Know Before July"** (gravitee.io) — Best walkthrough of every breaking change. Read the migration checklist. (45 min)
4. **"The State of MCP: Everything That Changed in H1 2026"** (dev.to) — Full context: governance, security, MCP Apps, stateless migration. (30 min)
5. **"The MCP Ecosystem in 2026"** (requesty.ai) — 97M monthly SDK downloads, MCP Apps, security, gateway patterns. (30 min)
6. **Google's "Developer's Guide to AI Agent Protocols"** — MCP + A2A composition. (45 min)

## build it (4 hrs) — [skip to here]

**Build a stateless MCP server on the `2026-07-28` spec:**
- Pick a real data source (GitHub, Notion, a database, an API)
- 3-5 tools via MCP (search, read, create, update)
- **Stateless** — no `Mcp-Session-Id`, no server-side session
- At least 1 tool that returns a Task handle (async operation)
- Proper input validation + tool description security (no sensitive info in descriptions)
- Deploy as remote Streamable HTTP service
- OAuth 2.1 authentication
- Test with Claude Code

**Bonus XP (+50):** Build an MCP App that renders a dashboard UI inside the conversation. Or build an A2A Agent Card exposing your agent's capabilities.

## you're cooked if you can't...

- [ ] Build a stateless MCP server from scratch with 3+ tools
- [ ] Explain why MCP went stateless and what it changes for deployment
- [ ] Explain tool poisoning and how to defend against it
- [ ] Implement a Task for a long-running operation
- [ ] Deploy an MCP server behind a plain load balancer
- [ ] Explain MCP Apps and when to use server-rendered UI
- [ ] Describe the context window problem with multiple MCP servers (72% schema bloat)
- [ ] Explain how MCP and A2A complement each other (vertical vs horizontal)
