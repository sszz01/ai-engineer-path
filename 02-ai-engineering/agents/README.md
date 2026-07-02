# Agents

> an agent is just a loop: receive task -> decide what tool to call -> observe result -> decide next step. the model is the brain. the tools are the hands.

**XP: 400** | **Time: 2 weeks** | **Vibe: 🔴 locked in**

## tl;dr

Agents are LLMs that take ACTIONS, not just generate text. They plan, use tools, observe results, iterate. The model decides WHEN and HOW to use tools. This is the most important pattern in AI engineering right now.

## the framework landscape (July 2026)

| Framework | Vibe | Best For | Stars | Learning Curve |
|-----------|------|---------|-------|---------------|
| **Claude Agent SDK** | "just works" | Claude-native, coding agents, MCP | 8.4K | Medium |
| **LangGraph** | "explicit control" | Production multi-agent, checkpointing, human-in-the-loop | 32.6K | High |
| **PydanticAI** | "typed & clean" | Type-safe agents, FastAPI-like DX, structured outputs, testable | 16K+ | Medium |
| **CrewAI** | "fast prototype" | Role-based teams, demos, MVPs | 51.9K | Low |

**The move:** Start with Claude Agent SDK (simplest mental model, best reasoning). Learn LangGraph when you need production multi-agent. PydanticAI if you want type safety and FastAPI-like ergonomics. CrewAI for quick prototypes you need to demo on Friday.

### PydanticAI deep dive (why it's rising fast)

PydanticAI is the FastAPI of agent frameworks. Same team, same philosophy: type safety, dependency injection, testable by default. Key things that set it apart:

- **Structured outputs** — Define a `BaseModel` as `output_type`, framework validates + auto-retries on failure
- **Dependency injection** — `deps_type` + `RunContext`, same mental model as FastAPI's `Depends()`
- **Testing without API calls** — `TestModel` (returns minimal valid responses, free CI) + `FunctionModel` (exact mock responses)
- **MCP native** — Pass MCP servers as `toolsets=[server1, server2]`. Any MCP server works out of the box.
- **Model-agnostic** — Swap providers by changing one string: `'anthropic:claude-sonnet-4-6'` → `'ollama:llama3.3'`
- **Observability** — 2 lines to add Logfire tracing (free tier: 10M spans/mo)
- **2.7x fewer tokens** than LangChain for equivalent tasks (benchmark)
- **v1.88.0** (Apr 2026) — `result_type` renamed to `output_type`. Pin your version.

| Dimension | PydanticAI | LangGraph | CrewAI |
|-----------|-----------|-----------|--------|
| Type safety | Full (input + output + tools) | Weak | Weak |
| Testing | TestModel + FunctionModel (free, deterministic) | Requires mocking at multiple layers | Limited |
| DI | First-class `deps_type` | Via context (less typed) | None |
| Best for | Type-safe single agents, small graphs | Complex branching, checkpointing | Multi-agent role play |

## the move

### 1. tool use / function calling (2 hrs)
How models call functions. Tool definitions as JSON schemas, argument parsing, result handling. This is the foundation of everything agentic.

### 2. ReAct pattern (1.5 hrs)
Reason + Act. The agent reasons about what to do, takes an action, observes the result, decides next step. The core loop. Build it from scratch before using a framework.

### 3. context engineering for agents (2 hrs)
Agent context management is harder than single-turn. Each tool call adds tokens. Conversation grows. What to keep, what to summarize, what to drop. Tool result truncation. **MCP tool schema bloat**: 72% of context can be consumed by tool schemas alone when connecting to multiple servers — whitelist only tools each agent needs. This is where context engineering really matters.

### 4. multi-agent orchestration (3 hrs)
When one agent isn't enough. Specialist agents with defined roles. Handoffs, shared state, coordinator patterns. LangGraph's graph model vs CrewAI's crew model vs PydanticAI's typed agents.

### 5. guardrails & production hardening (2 hrs)
Timeouts (prevent infinite loops), retry logic (API failures), cost budgets (stop at $X), tool call validation (don't let the model run `rm -rf`), input sanitization (prompt injection defense). The boring stuff that keeps your agent from going rogue.

## resources

1. **Anthropic's "Building Effective Agents" guide** — THE guide on agent architecture. Read it twice. Covers: when to use agents (sometimes you shouldn't), tool design, error handling. (1.5 hrs)
2. **Claude Agent SDK docs** — Quickstart, then build a custom agent. Understand hooks, subagents, MCP integration. (1.5 hrs)
3. **LangGraph Quick Start** (LangChain Academy, free) — Build a graph agent. Nodes, edges, state, conditional routing. ~8 hrs. The go-to for learning the dominant production framework. (2 hrs for quickstart)
4. **HuggingFace Agents Course** (free) — Lessons 1-3. Agent fundamentals with hands-on notebooks. (10 hrs)
5. **PydanticAI tutorial** (Real Python, free) — "Build Type-Safe LLM Agents in Python." 18 min read + 51 min video. Structured outputs, tools, DI, validation retries. (1.5 hrs)
6. **PydanticAI official guide** (pydantic.dev/articles/building-agentic-application) — Full Pydantic stack: AI, Logfire, Evals, AI Gateway. (45 min)

## build it (6 hrs) — [skip to here]

**Research agent that actually does useful work:**
- Takes a research question as input
- Has 4+ tools: web search, document reader, note-taking, calculator
- Plans its approach BEFORE starting
- Multi-step execution: search -> read -> analyze -> synthesize
- Produces a structured report with citations
- Error recovery: handles bad URLs, API failures, irrelevant results
- Cost budget: stops if spend exceeds limit
- Full trace logging: every tool call, every decision, every token count

**Bonus XP (+75):** Add a second specialist agent (e.g., fact-checker) that reviews the research agent's output before finalizing.

## you're cooked if you can't...

- [ ] Build an agent from scratch using Claude API (no framework)
- [ ] Define tools that an LLM calls reliably
- [ ] Implement the ReAct loop
- [ ] Set up multi-agent handoffs
- [ ] Implement guardrails: cost limits, timeouts, retries
- [ ] Know when NOT to use an agent (simple pipeline > agent for many tasks)
