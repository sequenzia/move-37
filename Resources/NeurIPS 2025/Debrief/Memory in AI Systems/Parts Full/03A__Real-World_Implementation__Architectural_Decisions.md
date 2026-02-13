### Architectural Decisions

- **Fine-tuning (Weights) vs. In-Context Learning (Activations)**
	- **Fine-tuning (FT):** Updates model parameters (often via **PEFT/LoRA** adapters) to bake in domain-specific syntax, style, or output schemas.
		- *Latency Benefit:* Acts as a "compiler" for verbose system instructions. By moving instructions from the prompt into the weights, you reduce **Time-To-First-Token (TTFT)** and input costs.
		- *Form vs. Fact:* Best used for "Form" (tone, JSON/SQL adherence, reasoning style) rather than "Fact" (knowledge), as retraining for new data is slow and expensive.
	- **In-Context Learning (ICL):** Relies on the model's inference-time attention mechanism via "N-shot" prompting (providing examples in the window).
		- *Agility:* The preferred pattern for volatile business logic or rapidly changing data. Logic updates require only a code change (prompt template), not a training pipeline.
		- *Trade-off:* Increases inference latency and cost per call due to the processing of redundant context tokens.
	- **Hybrid Production Patterns:**
		- *RAG + FT:* Using fine-tuning to enforce reliable tool usage or formatting, while relying on RAG to inject up-to-date facts.
		- *Distillation:* Using a large "teacher" model (e.g., GPT-4 class) to generate synthetic reasoning traces, which are then used to fine-tune a smaller, cheaper "student" model (e.g., 8B parameters) for production.