### Context Engineering

- **Prompt Engineering & Constrained Decoding**
	- **Chain-of-Thought (CoT):** Explicitly instructing the model to generate intermediate reasoning steps before the final answer. In engineering terms, this trades higher compute cost (output tokens) for improved logic and debuggability.
	- **Grammar-Based Sampling:** Bypassing "prompting" for structure by constraining the token sampler to a formal grammar (e.g., **BNF** or **JSON Schema**). This ensures 100% syntactically valid outputs for downstream parsers.
- **Retrieval Integration**
	- **Tool Calling:** Defining function signatures (JSON schemas) that the LLM can "invoke." The application runtime intercepts these outputs, executes the actual code (API calls, DB lookups), and injects the results back into the chat history.
	- **Model Context Protocol (MCP):** A standard **Host-Client-Server** architecture (typically via JSON-RPC) that decouples the AI model from data sources. It allows models to connect to local resources (files, Postgres, Git) without building custom integrations for every tool.
	- **RAG Pipelines:**
		- *Hybrid Search:* Combining dense vector retrieval (semantic similarity) with sparse keyword search (BM25) to capture both conceptual matches and exact phrasing.
		- *Re-ranking:* A second-stage pass using a **Cross-Encoder** model to score the top-k results for precise relevance before context injection.
- **Context Management**
	- **KV Cache Optimization:** Organizing prompts to keep static prefixes (system instructions + few-shot examples) at the start. This allows the inference engine to cache the Key-Value states in GPU memory, drastically reducing latency for subsequent requests.
	- **Token Pruning:** Algorithms (e.g., attention-head pruning) that identify and evict low-perplexity tokens to maximize information density within the context window.
	- **Priority-based Selection:** Implementing a "knapsack-like" algorithm to fill the context window with the highest-utility chunks (User Query > System Prompt > Recent History > Retrieved Docs).