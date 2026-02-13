Create an infographic based on:
### Context Window Memory (Short-Term Working Memory)

**Stability vs Plasticity Position:** Maximizes plasticity with zero persistence

**How It Works**
- In-Context Learning (ICL)
	- Emergent capability to learn from examples provided at inference time
	- Enables task specification without parameter updates
	- Prompting techniques exploit this capability
		- Zero-Shot and Instruction Prompting
		- Few-Shot Learning
		- Chain-of-Thought (CoT) reasoning

**Problems & Limitations**
- Computational constraints
	- Fixed size limits (including output tokens)
	- KV Cache bottleneck scales with sequence length
	- Redundant computation (re-processing system prompts each call)
- Attention distribution problems
	- "Lost in the middle" - U-shaped recall curve
- Degradation over long contexts
	- Context rot - instruction following degrades
	- Context poisoning - adversarial content injection

**Advancements**
- Larger context windows through architectural improvements
- Models improving at utilizing full context length
- Prompt caching to reduce redundant computation
