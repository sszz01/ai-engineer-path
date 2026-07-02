# Context Engineering

> prompt engineering is how you phrase the question. context engineering is what the model KNOWS when it answers. the second one matters way more.

**XP: 300** | **Time: 1 week** | **Vibe: 🔴 locked in**

## tl;dr

The meta-skill shift of 2025-2026: teams stopped asking "how do I phrase this better?" and started asking "what does this model need to know at every step?" Context engineering is about curating the entire information environment — system prompt, retrieved docs, conversation history, tool outputs, user state — not just writing clever instructions.

Prompt engineering is one input. Context engineering is the whole system.

| | Prompt Engineering | Context Engineering |
|---|---|---|
| **Core question** | "How should I phrase this?" | "What does the model need to know?" |
| **Scope** | Single interaction | System-wide information flow |
| **State** | Stateless | Stateful across turns |
| **When it fails** | Output is off-tone | Model hallucinates because it lacks the right info |
| **Fix** | Rewrite the prompt | Fix retrieval, memory, tool design, data freshness |

## the move

### 1. system prompt design (1.5 hrs)
Role, constraints, output format, edge case handling. The system prompt is your most important engineering artifact. Use XML tags for structure (Claude loves them).

### 2. few-shot + chain-of-thought (1.5 hrs)
Show the model what good output looks like (few-shot). Make it reason step-by-step before answering (CoT). Extended thinking in Claude. Know when CoT helps vs wastes tokens.

### 3. structured outputs (1.5 hrs)
Force JSON output via Pydantic schemas. Tool use format. This is how you make LLM outputs machine-readable and reliable.

### 4. context window management (2 hrs)
The NEW meta-skill. What goes in the context window, in what order, at what priority. Context budget per request. What to keep, what to summarize, what to drop. "Context rot" — models stop paying attention to token 150,000 as carefully as token 500.

### 5. tool & memory design as context (1.5 hrs)
The tools you give a model and the memories you persist are CONTEXT decisions. Which tools are available shapes what the model can do. What memories persist shapes what it knows. This is context engineering, not just "adding features."

## resources

1. **Anthropic's prompt engineering guide** — Still the best. Read every page. Focus on: system prompts, XML tags, CoT, tool use. (2 hrs)
2. **Anthropic's "Effective Context Engineering for AI Agents"** (anthropic.com/engineering) — Official Anthropic guide on context as a finite resource for agents. The source of truth. (45 min)
3. **"Context Engineering: The Most Important AI Skill of 2026"** (ilirivezaj.com) — Most thorough single-author treatment. Four layers of context, ACE pattern for self-updating context pipelines, agent memory architecture. From production multi-agent experience. (30 min)
4. **"Agentic Search for Context Engineering"** (Leonie Monigatti, Weaviate) — Workshop from AI Engineer Europe 2026. Key insight: "context engineering is about 80% agentic search." Has companion code repo + slides. (30 min)
5. **Anthropic's "Building Effective Agents" guide** — How context engineering applies to agent systems. (45 min)

## build it (4 hrs) — [skip to here]

**Structured data extraction system:**
- Takes unstructured text (emails, reviews, articles) as input
- Carefully crafted system prompt for each extraction type
- Outputs validated Pydantic models (not raw JSON)
- Handles edge cases (missing fields, ambiguous data, multiple entities)
- Dynamic few-shot examples selected based on input type
- Compare outputs with/without chain-of-thought (measure quality difference)
- Context budget tracking — how many tokens are you using and why
- Benchmark accuracy across 20+ test cases

**Bonus XP (+50):** Implement a context assembly pipeline — given a user query, automatically decide what context to include (conversation history, retrieved docs, user preferences) within a token budget.

## you're cooked if you can't...

- [ ] Write a system prompt that produces consistent structured output
- [ ] Explain the difference between prompt engineering and context engineering
- [ ] Force JSON output and validate with Pydantic
- [ ] Manage a context window budget (what stays, what gets cut, why)
- [ ] Design tool descriptions that a model can reliably use
- [ ] Iterate on prompts systematically with measured results (not vibes)
