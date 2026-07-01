# System Design Fundamentals

> every system is made of the same ~10 building blocks. learn them once, see them everywhere.

**XP: 200** | **Time: 5-6 days** | **Vibe: 🟡 focused**

## tl;dr

Load balancers, caches, CDNs, databases at scale, rate limiters. These building blocks compose into every system you'll ever design. Your cloud platform handles most of these for you, but you need to know what's happening underneath.

## the move

### 1. load balancing (45 min)
Distributes requests across servers. Round robin, least connections, consistent hashing. L4 vs L7. Your platform handles this, but know what it's doing.

### 2. caching (1.5 hrs)
Cache-aside (check cache, fall back to DB), write-through (update both), write-behind (cache first, DB async). Redis for app caching. CDN for static assets. **Semantic caching** for AI: cache similar queries, not just exact matches.

### 3. CDNs (30 min)
Serve static content from servers near users. Cloudflare, CloudFront, Vercel Edge. In 2026, edge functions let you run code at the edge too.

### 4. CAP theorem (45 min)
During a network partition: pick Consistency or Availability. Most systems choose AP (available, eventually consistent). Know what this means for your data.

### 5. databases at scale (1.5 hrs)
Read replicas, sharding, connection pooling. When you need each. Spoiler: you probably don't need sharding until millions of rows.

### 6. rate limiting (45 min)
Token bucket, sliding window. Essential for any API, especially AI APIs where each call costs real money.

## resources

1. **System Design Bible** (GitHub: ElMoorish/system-design-bible) — 2026 update to the System Design Primer. Covers AI-era patterns alongside classics. Foundations chapters 1-6. (3 hrs)
2. **ByteByteGo "System Design Interview" Vol 1** — Chapters 1-6 for building blocks. (2 hrs)
3. **Semicolony.dev backend roadmap** — Interactive, 15 stages. Good for visual/ADHD brains. (reference)

## build it (3 hrs) — [skip to here]

**Design a system on paper, then build the core:**

Pick one: URL shortener at scale, notification system, or real-time chat.

Design: architecture diagram, DB schema, caching strategy, API endpoints, how it handles 10x traffic. What breaks first? Then implement the core of it — not everything, just enough to validate your design.

**Bonus XP (+40):** Add a semantic cache using embeddings + cosine similarity threshold.

## you're cooked if you can't...

- [ ] Draw a system architecture on a whiteboard and explain every box
- [ ] Explain CAP theorem with a real example
- [ ] Know when to add a cache, what to cache, and how to invalidate
- [ ] Explain horizontal vs vertical scaling
- [ ] Describe consistent hashing and why it matters
