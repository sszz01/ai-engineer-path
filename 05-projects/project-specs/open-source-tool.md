# Open Source Tool

> build something other developers actually use. MCP server, CLI tool, or library.

**XP: 500** | **Time: 1-2 weeks** | **Vibe: 🟡 focused**

## the brief

Build and publish an open source developer tool. Proves you can write clean, documented code other people can use and contribute to.

## requirements

- [ ] Published on GitHub with proper README
- [ ] Published to npm or PyPI
- [ ] MCP server or CLI tool or library
- [ ] Type-safe (TypeScript or Python with type hints)
- [ ] Tests (unit + at least 1 integration test)
- [ ] CI (GitHub Actions: lint, test, publish)
- [ ] At least 3 GitHub stars from people you don't know

## ideas

1. **MCP server for [service]** — Pick a service that doesn't have a good MCP server yet. Check the MCP server registry, find gaps, build one. Notion, Linear, Figma, Stripe, or niche API.
2. **A2A-compatible agent wrapper** — Library that makes it easy to expose any agent as an A2A-compatible service with proper Agent Cards at `/.well-known/agent.json`.
3. **AI dev tool** — Prompt testing CLI, context window calculator, token cost estimator, eval runner, or embedding visualization tool.
4. **Claude Code plugin** — Slash command or hook that adds missing functionality.

## tech stack

```
Language:     TypeScript (npm) or Python (PyPI)
MCP SDK:      @modelcontextprotocol/sdk (TS) or mcp (Python)
Testing:      vitest/jest (TS) or pytest (Python)
CI:           GitHub Actions
Docs:         README.md + inline JSDoc/docstrings
```

## what makes OSS get adopted

- Solves real problem (not a demo)
- README has "Quick Start" that works in under 2 minutes
- Published to package registry (not "clone this repo")
- Has at least basic tests
- Responds to issues within 48 hours (first month)

## you're cooked if you can't...

- [ ] Explain what your tool does in one sentence
- [ ] Show someone installing and using it in under 2 minutes
- [ ] Point to a test suite that passes
- [ ] Handle a GitHub issue professionally
