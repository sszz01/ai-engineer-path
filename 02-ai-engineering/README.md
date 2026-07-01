# Phase 2: AI Engineering

> this is the main event. everything before was setup. everything after is polish.

**Total XP: 2,000** | **Time: 6-8 weeks** | **Vibe: 🔴 locked in**

| Topic | XP | Time | The Point |
|-------|-----|------|-----------|
| [LLM Fundamentals](./llm-fundamentals/) | 150 | 3 days | How LLMs work (just enough to make smart decisions) |
| [Context Engineering](./prompt-engineering/) | 300 | 1 week | The meta-skill. What the model knows > how you ask. |
| [RAG](./rag/) | 350 | 1.5 weeks | #1 most requested AI engineering skill in 2026 |
| [Agents](./agents/) | 400 | 2 weeks | Tool use, ReAct, multi-agent orchestration |
| [MCP & A2A](./mcp/) | 250 | 1 week | Universal standards for tool integration + agent communication |
| [Evals](./evals/) | 300 | 1 week | How to PROVE your AI system works (not just feel like it does) |
| [Fine-Tuning](./fine-tuning/) | 100 | 2-3 days | Learn WHEN to use it, not how to do it from scratch |
| [Projects](./projects/) | 150 | ongoing | Build real AI systems |

## The Stack (July 2026)

| Purpose | Tool | Why |
|---------|------|-----|
| Primary LLM | Claude API | Best reasoning, best tool use, best for agents |
| Cheap/fast LLM | Claude Haiku / GPT-4o-mini | Classification, routing, simple tasks |
| Embeddings | OpenAI text-embedding-3 or Voyage AI | Industry standard |
| Vector store | pgvector (Supabase) | No extra service until you outgrow it |
| Agent framework | Claude Agent SDK -> LangGraph -> PydanticAI | Simple -> Production -> Type-safe |
| Observability | Langfuse | Trace every LLM call |
| Evals | Custom + LLM-as-judge | Build your own |

## The Order

```
LLM Fundamentals -> Context Engineering -> RAG -> Agents -> MCP/A2A -> Evals
```

Each step depends on the one before. Don't skip to agents before RAG — agents use RAG for knowledge retrieval.
