# Python Advanced

> the python that makes your AI code not embarrassing

**XP: 200** | **Time: 4-5 days** | **Vibe: 🟡 focused**

## tl;dr

You know loops and functions. Cool. Now learn async (because AI apps make a million API calls), Pydantic (because every framework uses it for structured LLM outputs), and type hints (because reading untyped Python in 2026 is like reading code without variable names).

## the move

### 1. async/await (2 hrs)
AI apps call APIs constantly. Synchronous = slow. `asyncio`, `async/await`, `aiohttp`, `asyncio.gather()`. The cheat code: if you're calling an API, it should be async.

### 2. Pydantic v2 (2 hrs)
This is the backbone of every AI framework. Structured outputs from LLMs? Pydantic. FastAPI request validation? Pydantic. Claude/OpenAI function calling? Pydantic schemas under the hood.

Focus on: `BaseModel`, validators, `model_validate_json()`, computed fields, nested models.

### 3. type hints (1 hr)
Not optional anymore. Every framework is typed. Your IDE autocomplete depends on it. Learn: generics, `Optional`, `Union`, `TypedDict`, `Literal`.

### 4. decorators + context managers (45 min)
You'll see `@app.get()`, `@agent.tool()`, `@retry()` everywhere. Know how they work so you can read framework code without confusion.

### 5. performance basics (45 min)
`cProfile`, generators vs lists, when `asyncio.gather()` beats sequential calls. Know where your code is slow.

## resources

1. **Python docs — asyncio** — Go to the source. Focus on Tasks and gather. Skip the event loop internals. (30 min)
2. **Pydantic v2 docs** — Read: model validation, serialization, computed fields. This IS the structured output layer for AI. (45 min)
3. **"Robust Python" by Patrick Viafore** — Chapters 4-8 ONLY. Best explanation of type hints as a thinking tool. (2-3 hrs)

## build it (3 hrs) — [skip to here if you're impatient]

**Async API aggregator:**
- Takes 20+ URLs as input
- Fetches them concurrently with `aiohttp` (rate-limited with semaphore)
- Parses each response into a Pydantic model
- Handles errors gracefully (timeouts, 404s, malformed data)
- Outputs clean structured JSON
- Fully typed, no `Any` types anywhere

**Bonus XP (+50):** Add retry logic with exponential backoff using a decorator you write yourself.

## you're cooked if you can't...

- [ ] Write an async function that fetches 50 URLs in under 5 seconds
- [ ] Define a Pydantic model with validators and parse messy JSON into it
- [ ] Explain what `await` actually does (not "makes it async")
- [ ] Read a decorator in someone else's code and know what it's doing
- [ ] Profile a slow function and point to the bottleneck
