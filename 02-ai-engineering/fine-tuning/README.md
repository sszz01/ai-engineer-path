# Fine-Tuning

> learn WHEN to use it, not how to do it from scratch. this is a "pull the lever when needed" skill, not a daily driver.

**XP: 100** | **Time: 2-3 days** | **Vibe: 🟢 chill**

## tl;dr

90% of the time prompting or RAG is the right answer. Fine-tuning is for when you need a specific style the model can't learn from prompts, or when you need to distill a big model's behavior into a cheap small model. Know the decision framework cold.

## the decision tree

```
Can you solve it with better prompting / context engineering?
├── Yes -> do that (cheapest, fastest to iterate)
└── No
    ├── Does the model need specific knowledge?
    │   └── Yes -> RAG (don't bake knowledge into weights)
    └── Do you need a specific style/format/behavior?
        ├── Yes -> fine-tune
        └── Need to run cheap/fast/on-device?
            └── Yes -> fine-tune a small model (distillation)
```

## the move

### 1. the decision framework (1 hr)
When to prompt vs RAG vs fine-tune. Be able to answer this for any use case in 30 seconds. The table:

| Need | Solution |
|------|---------|
| Add knowledge | RAG |
| Change behavior/style | Try prompting first, then fine-tune |
| Reduce cost at scale | Distill big model -> small model via fine-tuning |
| Run on-device | Fine-tune a small model (Gemma, Phi, Llama) |
| Most tasks | Prompting. Seriously. Try harder before fine-tuning. |

### 2. methods overview (1.5 hrs)
SFT (supervised fine-tuning on input/output pairs), DPO (train on preferred vs rejected outputs), LoRA/QLoRA (efficient fine-tuning, only update a tiny subset of weights). Know what each is, not how to implement from scratch.

### 3. data prep (1 hr)
Quality > quantity. 100 high-quality examples > 10,000 noisy ones. How to format training data, common pitfalls, data augmentation basics.

### 4. practical fine-tuning (1.5 hrs)
OpenAI fine-tuning API (simplest path) or Hugging Face + LoRA (open source). Just enough to do it when needed.

## resources

1. **OpenAI Fine-Tuning docs** — Simplest way to fine-tune. Read the guide, understand the format. (45 min)
2. **Shrikar Archak's "Prompting, context engineering, RAG, fine-tuning — when to use which"** — Best decision guide for the 5 adaptation layers. (30 min)
3. **Hugging Face PEFT (LoRA) docs** — For open-source fine-tuning. LoRA quickstart only. (45 min)

## build it (3 hrs) — [skip to here]

**Fine-tuning comparison experiment:**
- Pick a task where prompting is "almost but not quite" good enough
- Prepare 100+ training examples (high quality, manually verified)
- Fine-tune via OpenAI API
- Compare: base model + best prompt vs fine-tuned model
- Measure: accuracy, cost per request, latency
- Write up: was fine-tuning worth it for this task? When would it be? When wouldn't it?

**Bonus XP (+25):** Fine-tune an open-source model (Llama/Gemma) with LoRA and compare to the API fine-tune.

## you're cooked if you can't...

- [ ] Explain the prompting vs RAG vs fine-tuning decision tree instantly
- [ ] Know what LoRA is and why it matters (you don't need to implement it from scratch)
- [ ] Prepare a fine-tuning dataset from raw data
- [ ] Fine-tune at least one model and compare to prompting
- [ ] Estimate whether fine-tuning is worth the effort for a given use case
