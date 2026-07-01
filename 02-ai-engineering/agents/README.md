# Agents

> an agent is just a loop: receive task -> decide what tool to call -> observe result -> decide next step. the model is the brain. the tools are the hands.

**XP: 400** | **Time: 2 weeks** | **Vibe: 🔴 locked in**

## tl;dr

Agents are LLMs that take ACTIONS, not just generate text. They plan, use tools, observe results, iterate. The model decides WHEN and HOW to use tools. This is the most important pattern in AI engineering right now.

## the framework landscape (July 2026)

| Framework | Vibe | Best For | Stars | Learning Curve |
|-----------|------|---------|-------|---------------|
| **Claude Agent SDK** | "just works" | Claude-native, coding agents, MCP | 8.4K | Medium |
| **LangGraph** | "explicit control" | Production multi-agent, checkpointing | 32.6K | High |
| **PydanticAI** | "typed & clean" | Type-safe agents, FastAPI-like DX | Growing | Medium |
| **CrewAI** | "fast prototype" | Role-based teams, demos, MVPs | 51.9K | Low |

**The move:** Start with Claude Agent SDK (simplest mental model, best reasoning). Learn LangGraph when you need production multi-agent. PydanticAI if you want type safety and FastAPI-like ergonomics. CrewAI for quick prototypes you need to demo on Friday.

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
3. **LangGraph Quick Start** — Build a graph agent. Nodes, edges, state, conditional routing. This is your production framework. (2 hrs)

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
