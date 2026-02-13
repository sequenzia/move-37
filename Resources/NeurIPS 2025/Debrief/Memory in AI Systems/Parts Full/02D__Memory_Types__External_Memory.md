### External Memory (Dynamic Augmented Memory)

**Stability-Plasticity Position:** Hybrid; separates stable storage (Database) from plastic retrieval (Querying), decoupling knowledge from model weights.
#### **How It Works**

- **Vector Space Retrieval (RAG):**
    - *Embedding:* Converts text chunks into fixed-size dense vectors (e.g., 1536 dimensions).
    - *Indexing:* Stores vectors in a specialized index (e.g., HNSW - Hierarchical Navigable Small World graphs) for approximate nearest neighbor search ($O(\log N)$).
    - *Retrieval:* Calculates cosine similarity between the query vector and stored vectors to find semantic matches.
- **Generation:**
    - The top-$k$ retrieved text chunks are injected into the LLM's context window as a prompt, grounding the generation in retrieved facts.
#### **Problems & Limitations**

- **The "Retrieval <-> Generation" Gap:**
    - *Semantic Mismatch:* A user query might not semantically overlap with the answer text (e.g., Question: "How do I fix error X?" Answer in Doc: "Patch 2.1 changes parameter Y").
    - *Bi-Encoder Bottleneck:* Standard dense retrieval compresses queries into a single vector, losing nuance.
- **Recall vs. Precision Trade-off:**
    - Retrieving too many chunks introduces noise (distracting the attention mechanism). Retrieving too few risks missing the answer.
- **Stale Embeddings:** Updating the model used for embeddings requires re-indexing the entire database, as the vector space topology changes.
#### **Advancements**

- **Hybrid Search (Dense + Sparse):** Combines Semantic Search (Vectors) with Keyword Search (BM25) to catch both conceptual matches and exact keyword matches (like part numbers or acronyms).
- **Re-Ranking (Cross-Encoders):**
    - A two-stage process:
        1. Fast retrieval of ~50 candidates using Bi-Encoders (Vectors).
        2. Precise scoring of those 50 using a Cross-Encoder (a BERT-like model that inputs both query and document simultaneously to output a relevance score), filtering down to the top 5 for the LLM.
- **GraphRAG:**
    - Uses Knowledge Graphs to map entities and relationships. Retrieval traverses the graph to find connected concepts, enabling "multi-hop" reasoning that vector similarity misses (e.g., finding connections between disconnected documents).
- **RAFT (Retrieval Augmented Fine-Tuning):** Fine-tuning the LLM specifically to ignore irrelevant "distractor" documents injected into the context, improving robustness.