### Parametric Memory (Long-Term Static Knowledge)

**Stability-Plasticity Position:** Maximizes stability at the cost of plasticity

**How It's Created**
- Pre-training
	- Builds the foundational parametric memory from large corpora
- Fine-tuning
	- Adjusts parametric memory for specific tasks, styles, or domains
	- Two key dimensions to consider:
		- How much of the model to update
			- Full Fine-Tuning (FFT) - update all parameters
			- Parameter-Efficient Fine-Tuning (PEFT) - update a subset
				- LoRA, QLoRA, Bottleneck Adapters
		- What signal guides the updates
			- Continued Pre-Training (CPT) - more unsupervised learning on domain data
			- Supervised Fine-Tuning (SFT) - learning from labeled examples
			- Reinforcement Learning - learning from feedback signals
				- RLHF (Human Feedback)
				- RLAIF (AI Feedback)
				- RLVR (Verifiable Rewards)

**Problems & Limitations**
- Static once training completes
- No real-time adaptability
- Expensive to update
- Risk of catastrophic forgetting when fine-tuning

**Advancements**
- Pure RL: DeepSeek-R1 demonstrated that LLMs can develop sophisticated reasoning capabilities through pure RL processes.
- Direct Preference Optimization (DPO): Reparameterizes the reward model to enable extracting the optimal policy in closed form, solving the RLHF problem with a simple classification loss, making it stable and computationally lightweight compared to PPO-based methods.
- Three-Stage Training Pipeline: Modern LLM training follows pre-training, mid-training (where domain knowledge like code or medical literature is injected), and post-training (where instruction fine-tuning and RL align with human preferences)
