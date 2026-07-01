# Multi-Agent Evals

> if you can't measure it, you can't improve it. build the system that proves your AI works.

**XP: 500** | **Time: 1 week** | **Vibe: 🟡 focused**

## the brief

Build an evaluation pipeline for a multi-agent or multi-step AI system. This separates "vibe coding" from engineering.

## requirements

- [ ] Golden test set (50+ examples with expected outputs)
- [ ] Automated eval pipeline (run with one command)
- [ ] 3+ eval metrics (accuracy, relevance, faithfulness, latency, cost)
- [ ] LLM-as-judge for subjective quality
- [ ] Regression detection (compare current vs baseline)
- [ ] Results dashboard or report (HTML or Streamlit)
- [ ] CI integration (evals run on PR)

## what to evaluate

Pick one of your other projects (agent product or AI SaaS) and build evals for it. Or build a standalone multi-agent system:

1. **RAG pipeline evals** — Retrieval quality, answer faithfulness, citation accuracy
2. **Agent task completion** — Success rate, tool call efficiency, cost per task, recovery from errors
3. **Multi-agent coordination** — Handoff accuracy, redundant work detection, end-to-end task quality

## tech stack

```
Eval Framework:  Custom Python + pytest OR RAGAS
LLM Judge:       Claude API (Sonnet for judging)
Observability:   Langfuse or Phoenix (trace every run)
Data:            JSON/JSONL golden sets
CI:              GitHub Actions
Report:          Streamlit or static HTML
```

## you're cooked if you can't...

- [ ] Explain what your evals actually measure and why those metrics matter
- [ ] Show a regression that your eval caught before it shipped
- [ ] Run the full eval suite in under 5 minutes
- [ ] Articulate when to use LLM-as-judge vs deterministic checks
