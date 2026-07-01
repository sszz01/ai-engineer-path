# LLM Fundamentals

> you don't need to understand transformers at the math level. you need to understand them enough to not waste money and debug weird behavior.

**XP: 150** | **Time: 3 days** | **Vibe: 🟢 chill**

## tl;dr

LLMs predict the next token. Everything else — chat, code, reasoning — emerges from this. Understanding tokenization, context windows, and embeddings helps you make smart engineering decisions and not blow your API budget.

## the move

### 1. how LLMs work (conceptually) (1.5 hrs)
Tokenization, attention mechanism (intuition not math), training vs inference. Just enough to understand WHY models hallucinate, WHY they can't count letters, WHY context window matters.

### 2. the API layer (1.5 hrs)
Using Claude and OpenAI APIs directly. Messages format, system prompts, streaming, structured outputs, function calling. This is your daily interface — get comfortable.

### 3. tokens & cost (45 min)
How tokenizers work, counting tokens, estimating costs before running. Claude prompt caching saves up to 90% on repeated system prompts. Know this.

### 4. embeddings (1.5 hrs)
Dense vector representations of text. Similar meaning = similar vectors. Cosine similarity. This is the foundation for RAG and semantic search. Generate embeddings, store them, compare them.

## resources

1. **Anthropic's prompt engineering docs** — Best practical LLM guide. Read the whole thing. (1.5 hrs)
2. **"What Is ChatGPT Doing..." by Stephen Wolfram** — Free online. Best intuitive explanation. (1 hr)
3. **3Blue1Brown "Attention in Transformers"** (YouTube) — Visual explanation. Watch once for intuition. (25 min)

## build it (2.5 hrs) — [skip to here]

**Smart CLI tool:**
- Takes a question + a folder of documents as input
- Uses Claude API to answer questions about the docs
- Streams response token-by-token to terminal
- Shows token count and estimated cost per query
- Temperature flag (`--temp 0` for deterministic, `--temp 0.7` for creative)
- Handles context window limits gracefully (what fits, what gets cut)

**Bonus XP (+30):** Add cost tracking that accumulates across queries in a session.

## you're cooked if you can't...

- [ ] Explain tokenization and why "LLMs can't count letters" makes sense
- [ ] Use the Claude API directly (no framework)
- [ ] Estimate API cost before making a call
- [ ] Generate embeddings and compute similarity between two texts
- [ ] Explain what temperature, top_p, and max_tokens actually control
