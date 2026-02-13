### Inference-Time Compute Memory (Short-Term Deliberative Memory)

**Stability-Plasticity Position:** Temporary plasticity that exists only during generation

**How It Works**
- Internal or external "scratchpads" for extended reasoning
	- A temporary workspace where deliberation happens
	- Creates transient state that persists only during answer generation
- Consumes context window tokens (direct relationship to context limits)
- Trade-off: spending compute at inference time for capabilities that would otherwise require training

**Problems & Limitations**
- Increases latency and cost per request
- Bounded by context window size
- Reasoning chains can go off track without external grounding
- Opacity - internal reasoning not always visible or verifiable

**Advancements**
- Reasoning models (o1, Claude's extended thinking) demonstrate scaling benefits
- Techniques for more efficient inference-time compute allocation