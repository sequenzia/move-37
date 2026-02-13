# Memory in AI Systems

### AI Memory: Overview
- Quick Overview of ML & Large Language Models 
	- Basics of ML
		- Parameters (models weights)
			- Float-point matrices
		- Forward pass
			- Make a prediction
		- Back prop
			- Update the parameters
	- Current LLM Transformers
		- Pre-training
		- Post-training
		- Inference 
- Parametric vs. Non-Parametric Memory in AI Systems
	- Parametric Memory: Knowledge encoded in the model weights
		- Learned during  pre-training or fine-tuning
		- Long-term Static Knowledge
	- Non-Parametric Memory:
		- The Context Window Memory
			- Key-Value (KV) Cache during inference
			- Short-Term Ephemeral Working Memory
		- External Memory Systems
			- Augmented Memory from external systems
			- Long-Term persistent depends on external system
		- Inference-Time Compute
			- The "Scratchpad" is the temporary workspace where this thinking happens. It creates a new state of memory that exists only during the generation of a specific answer.




- The Core Problem: Stability-Plasticity Dilemma 
	- Plasticity (Adaptability): The ability to integrate new knowledge and adapt to changing environments.
	- Stability (Memory): The ability to preserve existing knowledge and prevent it from being overwritten or corrupted by new learning.
	- The Amnesia tradeoffs to the solving the stability-plasticity dilemma
		- Anterograde Amnesia $\approx$ The Knowledge Cut-off (Lack of Plasticity or Adaptability)
		- Retrograde Amnesia $\approx$ Catastrophic Forgetting (Instability retaining existing memory)


### AI Memory: A Deeper Dive
- Parametric Memory (Long-Term, Static Knowledge)
	- Parametric Memory - How it's created
		- Pre-training
			- Builds the parametric memory
		- Fine-Tuning
			- Benefits of Fine-Tuning
				- Updates the models parametric memory
					- Adapts it to a specific task, style, or domain
			- Types of fine-tuning
				- Full Fine-Tuning (FFT)
				- Parameter-Efficient Fine-Tuning (PEFT)
					- Adaptors
						- LoRA (Low-Rank Adaptation)
						- Bottleneck Adapters (Classic Adapters)
						- QLoRA (Quantized LoRA)
				- Alignment
					- Supervised Fine-Tuning (SFT)
					- RLHF, RLAIF, RLVR
	- Parametric Memory - Problems & Limitations
		- Static set in stone (currently)
		- No plasticity or adaptability (currently)
	
- The Context Window (Short-Term, Working Memory)
	- Context Window Memory - The Power
		- In-Context Learning (ICL)
			- Emergent Behavior
			- Flexibility
			- Task Specification
			- Prompting Techniques
				- Zero-Shot Learning
				- Instruction Prompting
				- Few-Shot Learning
				- Chain-of-Thought (CoT)
	- Context Window Memory - Problems & Limitations
		- Limited size (including output tokens)
		- Attention Distribution Problems
			- Lost in the middle problem
				- U-shaped performance curve
		- Computational & Environmental Costs
			- More FLOPS during inference
			- Continuously learns the same stuff
				- Unless explicitly saved in external memory systems
		- Instruction Following Degradation
			- Context Rot
		- Adversarial Risks
			- Context Poisoning
	- Context Window Memory - Models Evolve
		- Models continue to make their context windows larger
		- Models continue to get better at dealing with larger context windows
- External Memory (Augmented Memory)
	- RAG
		- Embeddings
		- Chunking
		- Vector DB
		- Retrieval
			- Semantic Search
			- Keyword Search
			- Hybrid Search
		- Re-ranking
	- Databases
	- Knowledge Graphs
	- File Systems
### AI Memory: Real World Applications & Risks
- Fine-tuning vs ICL
	- Fine-tuning frees up the context window for realtime information
	- Hybrid needed for most enterprises
- Context Engineering
	- Prompt Engineering
	- Retrieving right information for the context window
		- Tool Calling with MCP (Model Context Protocol)
		- RAG & other databases
	- Managing the information in the context window
		- Compaction
- Agents & Agentic AI
	- Knowledge Graphs
	- Agent memory systems
	- Agentic RAGS
- Potential Pitfalls
	- We are engineering around the short comings of the models
	- The Bitter Lesson
		- Models evolve
### AI Memory: The Future
- A stateful future?
	- Continual Learning
		- Learn like humans?
		- Do we need continual learning to get to AGI and/or ASI?
- Beyond The LLM
	- World Models
	- State Space Models (SSMs)










