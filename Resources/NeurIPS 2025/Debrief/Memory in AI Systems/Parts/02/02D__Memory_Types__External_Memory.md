### External Memory (Dynamic Augmented Memory)

**Stability-Plasticity Position:** Achieves both through architectural separation (stable storage, plastic retrieval)

**How It Works**
- Retrieval-Augmented Generation (RAG)
	- Bridges external storage and context window
	- Components: Embeddings, Chunking, Vector DBs
	- Retrieval methods: Semantic, Keyword, Hybrid search
	- Re-ranking for relevance optimization
- Other external stores
	- Relational and document databases
	- Knowledge graphs (structured relationships)
	- File systems

**Problems & Limitations**
- Retrieval quality bottleneck - wrong information retrieved means wrong answers
- Chunking and embedding choices significantly impact performance
- Latency from retrieval operations
- Maintaining consistency between external store and model understanding

**Advancements**
- Improved embedding models
- Hybrid retrieval strategies
- RAFT (Retrieval Augmented Fine-Tuning) - fine-tune models to better utilize retrieved content
- Graph RAG and structured retrieval approaches