# Case Studies

> learn from systems that work at scale. not theory — real architecture decisions and their tradeoffs.

**XP: 100** | **Ongoing**

## how to study these

For each: what problem does it solve? What are the key architecture decisions? What are the tradeoffs? What would you do differently?

| System | Key Lesson | Read |
|--------|-----------|------|
| **Discord** | Millions of concurrent WebSocket connections. Message fanout. Moved from Go to Rust for perf. | "How Discord Stores Trillions of Messages" |
| **Notion** | CRDTs for real-time collaboration. Offline-first sync. Block-based data model. Postgres sharding. | "Herding elephants: sharding Postgres at Notion" |
| **Linear** | Small team, high-quality product. Sync engine architecture. Opinionated stack. | Linear engineering blog |
| **Cursor / Claude Code** | AI-native IDE. Context management. Streaming. MCP. Agent loops with human-in-the-loop. | Anthropic engineering blog |
| **Perplexity** | RAG at massive scale. Real-time web search + LLM. Citation system. Model routing. | Their architecture blog posts |

## build it

Pick one case study. Write a 1-page architecture doc: system diagram, 3 key decisions and why, 1 thing you'd change, how the principles apply to something you want to build.
