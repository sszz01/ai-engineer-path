# RAG (Retrieval-Augmented Generation)

> the #1 most in-demand AI engineering skill. this is how you make LLMs answer from YOUR data instead of hallucinating.

**XP: 350** | **Time: 1.5 weeks** | **Vibe: 🔴 locked in**

## tl;dr

The flow: chunk docs -> embed chunks into vectors -> store in vector DB -> at query time, embed the question, find relevant chunks, feed them to the LLM -> LLM generates answer grounded in YOUR data. Simple concept, tricky in practice. The gap between demo and production is chunking strategy, retrieval quality, and evaluation.

## the move

### 1. chunking strategies (1.5 hrs)
Fixed-size, recursive, semantic chunking. Chunk overlap. Why chunk size matters (too big = noise, too small = no context). Different strategies for different doc types (code vs prose vs tables).

### 2. embeddings + vector search (1.5 hrs)
Embedding models (text-embedding-3, Voyage AI), cosine similarity, HNSW indexes, approximate vs exact search. pgvector for storage.

### 3. hybrid search (2 hrs)
Vector search alone isn't enough. BM25/full-text catches exact keywords that vector search misses. Reciprocal rank fusion to combine scores. This is what production systems use.

### 4. reranking (1.5 hrs)
First pass gets candidates. Reranking reorders by actual relevance. Cohere Rerank, cross-encoder models. Massive quality boost for small latency cost. The difference between "kind of works" and "actually useful."

### 5. advanced patterns (2 hrs)
- **Contextual retrieval**: Add context to chunks before embedding (Anthropic's technique)
- **Agentic RAG**: RAG as a tool the agent calls, not a fixed pipeline
- **HyDE**: Generate a hypothetical answer, embed THAT, search with it
- **Vectorless RAG**: LLM tree hierarchies instead of vector stores (emerging, no vector DB needed)

## resources

1. **LangChain "Build a RAG" tutorial** — Follow it to understand the pipeline. Then rebuild WITHOUT LangChain. (2 hrs)
2. **Anthropic's "Contextual Retrieval" blog** — How to add context to chunks before embedding. Implement this. (30 min)
3. **RAGAS docs** — RAG evaluation framework. Learn: faithfulness, relevance, precision. You'll use these metrics. (45 min)

## build it (6 hrs) — [skip to here]

**"Chat with your docs" that actually works:**
- Ingest 50+ real documents (PDFs, markdown, code)
- Recursive chunking with Anthropic's contextual retrieval pattern
- pgvector (Supabase) for storage
- Hybrid search: BM25 + vector similarity + reciprocal rank fusion
- Reranking step (Cohere Rerank API)
- FastAPI endpoint: question in -> streaming answer with source citations out
- Eval set: 20+ Q&A pairs, measure retrieval precision and answer faithfulness
- Cost tracking per query

**Bonus XP (+75):** Implement HyDE (hypothetical document embeddings) and compare quality vs standard retrieval.

## you're cooked if you can't...

- [ ] Build a complete RAG pipeline from scratch (no LangChain)
- [ ] Explain why hybrid search beats pure vector search
- [ ] Implement reranking and measure the quality improvement
- [ ] Evaluate RAG quality with actual metrics (not "looks good to me")
- [ ] Debug a bad RAG answer (retrieval problem? generation problem? chunking problem?)
- [ ] Pick the right chunk size for a given document type and explain why
