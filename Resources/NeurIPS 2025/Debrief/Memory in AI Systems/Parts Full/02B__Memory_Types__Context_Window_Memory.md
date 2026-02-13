### Context Window Memory (Short-Term Working Memory)

**Stability-Plasticity Position:** Maximizes plasticity; state exists only for the duration of the forward pass and is reset per request.
#### **How It Works**

- **In-Context Learning (ICL)**
    - The attention mechanism allows the model to attend to previous tokens to predict the next one. This mimics "learning" without weight updates.
    - Technically, the activation of the Transformer layers changes based on the input context, creating a temporary "task-specific machine" within the fixed weights.
- **KV Cache (Key-Value Cache)**
    - To avoid re-computing the Attention mechanism for the entire history at every new token generation step, the Key and Value matrices of past tokens are cached in VRAM.
    - The model only computes the Query for the *current* token and attends to the cached Keys/Values.
#### **Problems & Limitations**

- **The Quadratic Bottleneck:**
    - Standard Self-Attention complexity is $O(N^2)$ with respect to sequence length. Doubling the context quadruples the compute cost.
- **KV Cache Memory Bandwidth:**
    - While compute scales quadratically, the memory capacity for KV Cache scales linearly $O(N)$. For long contexts, loading this massive cache from HBM (High Bandwidth Memory) to the compute cores becomes the bottleneck (Memory Wall).
- **Attention Dilution ("Lost in the Middle"):**
    - As context grows, the softmax probability distribution flattens. The model struggles to assign high attention scores to relevant tokens buried in the middle of long sequences, prioritizing the beginning (primacy bias) and end (recency bias).
- **Context Rot:**
    - Accumulating stochastic noise in the attention output over extremely long sequences can cause the model to drift from system instructions or logical constraints.
#### **Advancements**

- **Architecture Optimization:**
    - *Ring Attention / Sequence Parallelism:* Splitting the context window across multiple GPUs to handle millions of tokens.
    - *RoPE (Rotary Positional Embeddings):* A mathematical trick allowing relative position encoding that generalizes better to longer sequences than absolute embeddings.
- **FlashAttention:** IO-aware exact attention algorithm that uses tiling to minimize memory reads/writes between GPU HBM and SRAM, significantly speeding up processing of long contexts.
- **Prompt Caching:** Storing the computed KV Cache of common system prompts or static document context. This allows subsequent requests to skip the "pre-fill" phase, treating the cached context as a zero-cost prefix.