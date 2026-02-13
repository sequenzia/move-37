### Persistent Conversational Memory (Cross-Session Memory)

**Stability-Plasticity Position:** Synthetic Plasticity; uses software engineering patterns to simulate an evolving memory state on top of a stateless model.
#### **How It Works**

- **Memory Systems Architecture:**
    - Functions as a middleware layer between the user and the LLM.
    - *Write Path:* Post-processing step where the LLM analyzes the conversation to extract entities, facts, or summaries, storing them in an external store (JSON, SQL, or Vector DB).
    - *Read Path:* Pre-processing step where relevant past memories are retrieved (based on current context) and injected into the System Prompt.
- **Storage Strategies:**
    - *Sliding Window:* Keeps the last $N$ tokens (raw buffer).
    - *Summary Buffer:* Recursively summarizes the conversation history to maintain the "gist" while discarding verbatim tokens.
    - *Entity Graph:* Updates a state object (e.g. `User: {name: "Alice", preference: "Python"}`).
#### **Problems & Limitations**

- **State Conflict Management:**
    - Detecting when a new fact contradicts an old one (e.g., User moved from NY to SF). Simple vector retrieval often returns both, confusing the model.
- **Prompt Injection Overhead:**
    - Every memory retrieved consumes context tokens and adds latency. "Remembering everything" is cost-prohibitive.
- **Lossy Compression:**
    - Recursive summarization eventually dilutes specific details, turning precise instructions into vague generalities over long timeframes.
#### **Advancements**

- **Memory / MemGPT Approaches:**
    - Treating context window as "RAM" and external storage as "Disk." The LLM is given tools/function calls to explicitly `save_memory()` or `search_memory()`, giving the model agency over what it retains.
- **Semantic Routing:**
    - Classifying the incoming user query to determine *which* memory store to access (e.g., "Personal Preferences" vs. "Project History") to reduce noise.
- **Episodic vs. Semantic Separation:**
    - Distinct storage for "what happened" (transcripts/logs) vs. "what is known" (synthesized facts), mimicking human cognitive architecture.