### Inference-Time Compute Memory (Short-Term Deliberative Memory)

**Stability-Plasticity Position:** Ephemeral plasticity; memory is generated and consumed dynamically during the inference process.
#### **How It Works**

- **Chain-of-Thought (CoT) as State:**
    - The model generates intermediate tokens ("thoughts") that serve as explicit hidden states. These tokens are fed back into the context window, allowing the model to attend to its own prior reasoning steps to resolve complex dependencies.
    - Effectively trades **inference time (latency)** for **accuracy**.
- **Search and Backtracking (System 2 Thinking):**
    - Instead of a single greedy forward pass, the model (or a wrapping system) may explore multiple reasoning paths (Tree of Thoughts), evaluate them, and backtrack if a path is invalid.
#### **Problems & Limitations**

- **Test-Time Compute Costs:**
    - Linear relationship between reasoning depth and token cost. Hard problems require significantly more generation time.
- **Error Propagation:**
    - If the "scratchpad" reasoning contains a logic error early in the chain, the self-attention mechanism treats that error as ground truth for subsequent steps, leading to confident hallucinations.
- **Verification Gap:**
    - The model produces a reasoning chain, but without an external verifier (like a Python interpreter or a symbolic logic checker), the internal logic remains probabilistic, not deterministic.
#### **Advancements**

- **Test-Time Compute Scaling Laws:**
    - Recent findings (e.g., OpenAI o1, DeepSeek-R1) suggest that increasing compute at inference time (via extensive CoT or search) yields performance gains similar to increasing model size during pre-training.
- **Process Reward Models (PRMs):**
    - Instead of rewarding just the final answer (Outcome Reward Models), PRMs score each step of the reasoning chain. This allows search algorithms (like Best-of-N or Monte Carlo Tree Search) to prune bad reasoning paths early.
- **Output-Hidden Reasoning:**
    - Models that separate "thinking tokens" (hidden from the user/API) from "response tokens," allowing the model to perform unstructured, verbose reasoning without cluttering the final output.