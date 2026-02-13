### Parametric vs. Non-Parametric Memory

- **Parametric Memory (Implicit / Compiled)**
	- **Mechanism:** Knowledge encoded directly into the model's weight matrices ($\theta$) during pre-training.
	- **Characteristics:**
		- **$\mathcal{O}(1)$ Access:** Retrieval is immediate and constant-time relative to the total knowledge size; it is embedded in the forward pass calculation.
		- **Immutable Runtime:** The memory is "frozen" after training. Updating it requires computationally expensive fine-tuning (re-compilation).

- **Non-Parametric Memory (Explicit / Runtime)**
	- **Mechanism:** Knowledge stored in external systems (e.g., Vector Databases, Knowledge Graphs) or injected via the active context window.
	- **Characteristics:**
		- **Dynamic & Hot-Swappable:** Data can be inserted, updated, or deleted instantly (CRUD operations) without model downtime.
		- **Latency Bound:** Access incurs retrieval overhead (e.g., $\mathcal{O}(\log N)$ search) and is limited by the context window capacity ($N$ tokens).