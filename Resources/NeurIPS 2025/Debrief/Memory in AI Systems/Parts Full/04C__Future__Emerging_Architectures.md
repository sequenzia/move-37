### Emerging Architectures

- **Nested Learning**
	- **Unified Optimization:** Nested Learning reframes the model not as a static graph, but as a hierarchy of nested optimization loops. The "inner loop" handles fast adaptation (inference), while the "outer loop" handles slow consolidation (training), unifying the architecture and the optimizer.
	- **Continuum Memory Systems (CMS):** Solves forgetting by using variable-frequency updates. High-frequency modules ("fast weights") adapt to the immediate session, while low-frequency modules ("slow weights") capture invariant truths.
	- **The HOPE Architecture:** Instantiates this by treating **optimizers as associative memories**. Standard optimizers (like Adam) track momentum states; HOPE exposes these states to the forward pass, allowing the model to "retrieve" optimization trajectories and effectively "learn how to learn" in real-time.

- **State Space Models (SSMs)**
	- **The Quadratic Bottleneck:** Transformers scale quadratically ($O(N^2)$) because every token attends to every previous token.
	- **Mamba / Selective State Spaces:** SSMs use a recurrent state $h_t = Ah_{t-1} + Bx_t$ for inference, achieving **$O(N)$ linear scaling**.
	- **Hardware Efficiency:** They can be trained in parallel using **Parallel Scan** algorithms (like prefix sums) on GPUs but run as constant-memory RNNs during inference.
	- **Selectivity:** Mamba makes the state transition matrices ($B$, $C$) input-dependent. This allows the model to selectively "gate" information—choosing to remember or forget specific tokens—solving the "copying problem" that limited traditional LSTMs.

- **World Models**
	- **Simulation vs. Retrieval:** Instead of autoregressively predicting the next token (surface statistics), World Models (like JEPA) predict the **latent state** of the next time step.
	- **Internal Physics Engine:** By predicting $State_{t+1}$ from $State_t$ and $Action_t$, the model learns a compressed simulation of the environment's dynamics. This enables "System 2" planning (rolling out futures in latent space) rather than just reflexive text generation.