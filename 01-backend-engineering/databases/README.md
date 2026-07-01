# Databases

> postgres is your database. redis is your cache. pgvector is your vector store. stop researching alternatives.

**XP: 250** | **Time: 6-7 days** | **Vibe: 🔴 locked in**

## tl;dr

Every AI system stores data. Postgres handles your app data AND your vector embeddings (via pgvector). Redis handles caching and rate limiting. That's the whole stack until you have a real reason to add something else. Learn these two deeply instead of five databases shallowly.

## the move

### 1. PostgreSQL deep dive (4 hrs)
Not just SELECT/INSERT. Indexes (B-tree, GIN, GiST, HNSW), `EXPLAIN ANALYZE`, transactions, connection pooling, migrations. The skill that separates "I use a database" from "I understand my database."

### 2. pgvector (2 hrs)
Vector similarity search inside your existing Postgres. HNSW indexes, cosine similarity, embedding storage. Supabase includes pgvector out of the box. No separate Pinecone/Weaviate needed until serious scale.

### 3. Redis (2 hrs)
Caching, rate limiting, session storage, pub/sub, sorted sets, job queues. Redis is the Swiss Army knife. Learn it through use cases, not data structures.

### 4. query optimization (1.5 hrs)
`EXPLAIN ANALYZE`, index strategy, N+1 query detection, when to denormalize. This is the skill that makes seniors worth 2x juniors.

## resources

1. **"The Art of PostgreSQL" by Dimitri Fontaine** — Part I and II. Best practical Postgres book. Skip window functions until you need them. (3 hrs)
2. **Supabase pgvector guide** — Vector search in the context of the stack you'll actually use. (45 min)
3. **Redis University RU101** (free) — "Intro to Redis Data Structures." 2 hours, hands-on. Skip the cert. (2 hrs)

## build it (4 hrs) — [skip to here]

**Semantic search engine:**
- Postgres + pgvector (use Supabase)
- Store 1,000+ text documents with embeddings (OpenAI or Voyage AI API)
- Full-text search (`tsvector`) + vector similarity search
- Hybrid search: combine BM25 scores with cosine similarity
- `EXPLAIN ANALYZE` every query, optimize with proper indexes
- Redis caching layer for frequent queries
- Measure: query latency before and after optimization

**Bonus XP (+50):** Implement semantic caching — cache responses for similar (not just identical) queries.

## you're cooked if you can't...

- [ ] Design a normalized schema and know when to denormalize
- [ ] Read an `EXPLAIN ANALYZE` output and identify the problem
- [ ] Set up pgvector and run similarity searches
- [ ] Explain B-tree vs GIN vs HNSW indexes (different jobs, different tools)
- [ ] Set up Redis caching and articulate when to use it vs Postgres
