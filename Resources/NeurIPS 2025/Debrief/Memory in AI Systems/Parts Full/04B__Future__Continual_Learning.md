### Continual Learning

- **The Stability-Plasticity Dilemma**
    - Current LLMs are static artifacts: trained once, fine-tuned, and then frozen (read-only) in production. They do not learn from interaction.
    - **The Engineering Challenge:** To learn online, a system must be **plastic** (high learning rate to acquire new Task B) but **stable** (low learning rate to preserve Task A).
    - **Catastrophic Forgetting:** This is essentially a "race condition" in the weights. Updating parameters for a new task often moves them out of the optimal local minimum found for previous tasks, effectively overwriting the "memory."

- **Architectural Solutions**
    - **Elastic Weight Consolidation (EWC):** A regularization technique that computes the Fisher Information Matrix to identify which parameters are "load-bearing" for previous tasks. It applies a heavy penalty for changing these critical weights, effectively "locking" them while allowing unimportant weights to adapt.
    - **Replay Buffers:** Borrowing from Reinforcement Learning, the model maintains a FIFO buffer of past data (or uses a generative model to "dream" pseudo-data). These are interleaved with new inputs during updates to approximate an i.i.d. batch distribution.
    - **Parameter Isolation:** Techniques like **Mixture of Experts (MoE)** or **LoRA (Low-Rank Adaptation)** can dynamically route new tasks to fresh, unallocated parameters, preserving the frozen core of previous knowledge.

- **Open Question: Is Parametric Update Necessary?**
    - **Context vs. Weights:** Can we just use a massive context window (RAM) instead of updating weights (Disk)?
    - **The Bottleneck:** Context is transient and computationally expensive (re-processing history for every request). True AGI likely requires **consolidation**: compressing experiences into the model weights via continual learning for efficient, long-term storage and constant-time retrieval.