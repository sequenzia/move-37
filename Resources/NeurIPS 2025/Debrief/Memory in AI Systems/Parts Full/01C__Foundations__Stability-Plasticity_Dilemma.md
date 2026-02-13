### The Unifying Framework: Stability-Plasticity Dilemma

- **Stability (Memory Retention)**
	- The capacity of the neural network to preserve learned representations (**manifolds**) and minimize error on previously mastered tasks.
	- *Engineering Goal:* Maintain "backward compatibility" with foundational logic (e.g., syntax, reasoning).

- **Plasticity (Adaptability)**
	- The capacity of the network to adjust its weights to minimize loss on new data distributions.
	- *Engineering Goal:* High "velocity" for learning new domains or features.

- **The Fundamental Trade-off**
	- **Too much stability $\rightarrow$ Anterograde Amnesia (The Knowledge Cut-off):** The model is effectively read-only. It retains pre-training data perfectly but is architecturally incapable of encoding new information after the training timestamp.
	- **Too much plasticity $\rightarrow$ Retrograde Amnesia (Catastrophic Forgetting):** Aggressive updates (e.g., naive fine-tuning) overwrite the weights optimized for previous tasks. The model "forgets" original capabilities to accommodate the new dataset.

- **Every memory approach represents a different answer to this dilemma**
	- **RAG:** Bypasses the dilemma by keeping the model stable (frozen) and offloading plasticity to the external database.
	- **Fine-Tuning:** Sacrifices stability to bake new knowledge directly into parameters, risking regression.