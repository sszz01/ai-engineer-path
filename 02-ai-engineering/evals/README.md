# Evals

> "it seems to work" is not an eval. if you can't measure it, you can't improve it, and you definitely can't ship it.

**XP: 300** | **Time: 1 week** | **Vibe: 🔴 locked in**

## tl;dr

AI systems are non-deterministic. You can't unit test an LLM like you test a function. Evals are how you prove your system works, catch regressions when you change prompts, and convince yourself (and your users) that the AI is actually reliable. This is the skill that separates "I built a demo" from "I shipped a product."

## the move

### 1. golden set construction (1.5 hrs)
A set of test cases with known-good answers. How to build one that actually represents production usage. Common mistakes: too small (< 20), too easy (only happy path), not diverse enough (same question types).

### 2. LLM-as-judge (2.5 hrs)
Use a strong model to grade outputs. Rubric design (what does "good" look like, scored 1-5 on specific dimensions). Calibration (does the judge agree with humans?). Handling disagreements. The most practical eval method for 2026.

### 3. RAG-specific evals (2 hrs)
Retrieval precision (did we find the right chunks?), retrieval recall (did we miss any?), faithfulness (is the answer grounded in context, not hallucinated?), citation accuracy. RAGAS metrics.

### 4. regression testing for prompts (1.5 hrs)
Every prompt change = run evals. CI pipeline for prompts. Track quality over time. Catch regressions before they hit production. This is the habit that makes you a professional.

### 5. cost + latency as eval dimensions (1 hr)
Quality isn't the only thing that matters. Track: tokens per query, cost per user, latency p50/p95/p99. A system that's 95% accurate at $0.01/query beats one that's 97% at $0.50/query for most use cases.

## resources

1. **Anthropic's "Evaluating AI Systems" docs** — How Anthropic thinks about evals. Rubric design, LLM-as-judge. (1 hr)
2. **Hamel Husain's blog on evals** — Most practical thinking on AI evals from someone who's done it at scale. Search his blog. (1 hr)
3. **RAGAS docs** — Open-source RAG eval framework. Understand: faithfulness, answer relevance, context precision/recall. (45 min)

## build it (4 hrs) — [skip to here]

**Eval framework for your RAG system:**
- Golden set: 30+ Q&A pairs (manually verified, diverse question types)
- 3 scoring methods:
  - Exact/fuzzy match for factual questions
  - LLM-as-judge with a detailed rubric (1-5 on faithfulness, relevance, completeness)
  - Retrieval metrics (was the right chunk retrieved? top-1, top-3, top-5 accuracy)
- Dashboard (even a markdown report is fine):
  - Overall accuracy by category
  - Cost and latency per query
  - Comparison vs previous run (regressions highlighted)
- CI integration: eval runs on every prompt/config change
- Results tracked over time in a JSON file or database

**Bonus XP (+50):** Implement an automated eval that runs nightly and Slacks you if quality drops below threshold.

## you're cooked if you can't...

- [ ] Build a golden set that represents real usage patterns
- [ ] Implement LLM-as-judge with a rubric and calibrate it
- [ ] Measure RAG quality with retrieval + generation metrics
- [ ] Set up prompt regression testing in CI
- [ ] Diagnose WHY a system is failing (retrieval? generation? context?)
- [ ] Track cost and latency alongside quality
