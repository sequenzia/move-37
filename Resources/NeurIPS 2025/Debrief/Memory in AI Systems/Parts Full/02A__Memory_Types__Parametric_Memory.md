### Parametric Memory (Long-Term Static Knowledge)

**Stability-Plasticity Position:** Maximizes stability; knowledge is "frozen" into model weights via gradient descent.
#### **How It's Created**

- **Pre-training (Knowledge Compression)**
    - Compresses petabytes of text data into a dense neural network representation (weights and biases).
    - Optimizes the Next Token Prediction objective (minimizing cross-entropy loss), effectively encoding world knowledge as probabilistic dependencies between tokens in the model's latent space.
- **Fine-tuning (Domain Adaptation)**
    - Adjusts the pre-trained weights to shift the distribution towards specific formats or domains.
    - **Scope of Updates:**
        - **Full Fine-Tuning (FFT):** Updates all model weights. High computational cost and requires storing full optimizer states (e.g., Adam states require 2x parameter count in float32), often demanding massive VRAM.
        - **Parameter-Efficient Fine-Tuning (PEFT):** Freezes the main model weights and injects small, trainable adapter modules.
            - *LoRA (Low-Rank Adaptation):* Decomposes the weight update matrix $\Delta W$ into two lower-rank matrices ($A \times B$). This reduces trainable parameters by up to 10,000x while maintaining performance.
            - *QLoRA:* Quantizes the base model to 4-bit precision to reduce memory footprint, backpropagating gradients through the frozen quantized weights into the LoRA adapters.
    - **Guidance Signals:**
        - **Continued Pre-Training (CPT):** Resumes the unsupervised next-token prediction objective on domain-specific corpora (e.g., medical journals) to shift the model's manifold.
        - **Supervised Fine-Tuning (SFT):** Uses instruction-response pairs to teach the model *how* to use its knowledge (formatting, tone, instruction adherence).
        - **Reinforcement Learning (Alignment):**
            - *RLHF (PPO):* Uses a separate Reward Model (trained on human preferences) to optimize the policy via Proximal Policy Optimization.
            - *RLAIF:* Substitutes human annotators with a stronger LLM to generate preference pairs.

#### **Problems & Limitations**

- **Static Nature:** Knowledge is cut off at the training timestamp. Updating requires re-training, which is non-trivial.
- **Catastrophic Forgetting:** When fine-tuning on new data, the gradients may overwrite weights encoding previous knowledge, degrading performance on general tasks.
- **Hallucination:** The model interpolates information probabilistically. If specific facts are weak in the parametric memory, the model fills gaps with statistically plausible but factually incorrect tokens.
#### **Advancements**

- **Pure RL (DeepSeek-R1 / AlphaZero approach):** Demonstrates that LLMs can self-evolve reasoning chains through pure reinforcement learning without massive SFT data, utilizing the "Aha! moment" effect where the model discovers intermediate reasoning steps to maximize reward.
- **Direct Preference Optimization (DPO):** Solves the RLHF objective analytically. Instead of training a Reward Model and using PPO, DPO derives the optimal policy update directly from the preference data using a simple binary cross-entropy loss. This removes the instability and complexity of the PPO actor-critic loop.
- **Group Relative Policy Optimization (GRPO):** An efficiency improvement over PPO that removes the need for a critic model (saving VRAM) by normalizing rewards within a group of outputs for the same input.
- **Three-Stage Training Pipeline:** Evolution from *Pre-training* (Raw compression) $\to$ *Mid-training/Annealing* (Domain-specific knowledge injection) $\to$ *Post-training* (Alignment).