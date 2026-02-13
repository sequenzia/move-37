### Agentic Systems

- **Multi-step Reasoning (The ReAct Loop)**
	- **Control Flow:** Implementing a `Thought` $\to$ `Action` (Tool Call) $\to$ `Observation` (Tool Output) loop.
	- **State Machines:** Unlike stateless REST APIs, agents require a persistent state store (e.g., Redis, Postgres) to track the conversation history, current plan, and variable state across multiple execution steps.
- **Knowledge Graphs for Structured Memory**
	- **GraphRAG:** Storing data as explicit entities and edges (Triples) rather than just flat text chunks.
	- **Multi-hop Reasoning:** Enables agents to traverse specific relationships (e.g., "Find the Project Manager of the company that acquired Vendor X") which pure vector similarity search often fails to connect.
- **Agentic RAG**
	- **Active Retrieval:** Shifts retrieval from a pre-processing step to a **Tool**. The agent autonomously decides *when* to search, generates its own queries, and evaluates the results (Self-Correction), triggering follow-up searches if data is missing.
- **Memory Systems Architecture**
	- **Short-term (Working) Memory:** The immediate context window.
	- **Long-term (Episodic) Memory:** Vector-based storage of past interaction logs.
	- **Procedural Memory:** Storing successful "plans" or "recipes" for specific tasks. Agents query this to recall *how* to solve a specific type of problem based on past successes.