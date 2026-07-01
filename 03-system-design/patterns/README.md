# Architecture Patterns

> don't memorize patterns. understand the PROBLEM each one solves. then recognize when you're facing that problem.

**XP: 200** | **Time: 4-5 days** | **Vibe: 🟡 focused**

## tl;dr

Five patterns that show up in every production system. Know the problem -> know the solution -> know when to apply.

## the patterns

### 1. event-driven (1.5 hrs)
**Problem:** Services need to react to things happening elsewhere without tight coupling.
**Solution:** Events flow through a queue. Services publish, others subscribe.
**When:** User signs up -> send email + create Stripe customer + notify Slack. Don't make signup wait for all three.

### 2. circuit breaker (45 min)
**Problem:** Downstream service failing. You keep calling it. Everything gets worse.
**Solution:** After N failures, stop calling it for a cooldown period. Try again after.
**When:** Claude API is down? Don't hammer it. Fall back gracefully.

### 3. saga (1.5 hrs)
**Problem:** Operation spans multiple services. Step 3 fails. Need to undo steps 1 and 2.
**Solution:** Each step has a compensating action. Failures trigger reverse compensation.
**When:** Create order -> charge payment -> reserve inventory. Inventory fails? Refund and cancel.

### 4. CQRS (45 min)
**Problem:** Reads and writes have different shapes and different performance needs.
**Solution:** Separate read model from write model.
**When:** Rarely at startup scale. Know it exists.

### 5. strangler fig (45 min)
**Problem:** Need to rewrite a legacy system. Can't do it all at once.
**Solution:** Build new alongside old. Route traffic gradually. Remove old piece by piece.
**When:** Any migration ever.

## resources

1. **"Architecture Patterns with Python"** — Chapters 8-12. Best practical intro to event-driven + CQRS in Python. (2 hrs)
2. **Martin Fowler's website** — Read: Circuit Breaker, Event Sourcing, Strangler Fig. Short, definitive. (1 hr)
3. **System Design Bible** — Distributed systems patterns chapter. (1 hr)

## build it (3 hrs) — [skip to here]

**Event-driven order system:**
- Order service: creates orders, publishes `order.created`
- Payment service: processes payment, publishes `payment.completed`
- Notification service: sends email on payment completion
- Saga: if payment fails, compensate by canceling the order
- Circuit breaker around the payment API call

Use Redis Pub/Sub or a simple event bus. Keep it simple.

## you're cooked if you can't...

- [ ] Identify which pattern solves a given problem
- [ ] Build an event-driven workflow with error handling
- [ ] Explain circuit breaker and when to use it
- [ ] Describe the saga pattern for distributed transactions
