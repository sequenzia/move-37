# Memory in AI Systems

### AI Memory: Overview
- Quick Overview of ML & Large Language Models 
	- Basics of ML
		- Parameters (models weights)
			- Floating-point matrices
		- Forward pass
			- Make a prediction
		- Back prop
			- Update the parameters
	- Current LLM Transformers
		- Pre-training
		- Post-training
		- Inference 
- Parametric vs. Non-Parametric Memory in AI Systems
	- Parametric Memory
		- Knowledge encoded in the model weights
	- Non-Parametric Memory
		- Short-term ephemeral working memory or memory stored in external systems
- The Core Problem: Stability-Plasticity Dilemma 
	- Plasticity (Adaptability)
		- The ability to integrate new knowledge and adapt to changing environments.
	- Stability (Memory)
		- The ability to preserve existing knowledge and prevent it from being overwritten or corrupted by new learning.
	- The Amnesia tradeoffs to the solving the stability-plasticity dilemma
		- Anterograde Amnesia $\approx$ The Knowledge Cut-off (Lack of Plasticity or Adaptability)
		- Retrograde Amnesia $\approx$ Catastrophic Forgetting (Instability retaining existing memory)
### AI Memory: A Deeper Dive
- Parametric Memory (Long-Term Static Knowledge)
	- Parametric Memory - How it's created
		- Pre-training - Builds the parametric memory
		- Fine-Tuning - Tunes the parametric memory
			- Benefits of Fine-Tuning
				- Updates the models parametric memory
					- Adapts the model it to a specific task, style, or domain
					- Can be used to embed company priority domain knowledge into the parametric memory
			- Fine-Tuning Methods
				- Full Fine-Tuning (FFT)
				- Parameter-Efficient Fine-Tuning (PEFT)
					- Adaptors
						- LoRA (Low-Rank Adaptation)
						- Bottleneck Adapters (Classic Adapters)
						- QLoRA (Quantized LoRA)
				- Alignment & Domain Adaption
					- Continued Pre-Training (CPT): further training a pre-trained model on additional data using the same self-supervised objective, typically to adapt it to a specific domain before fine-tuning for downstream tasks.
					- Supervised Fine-Tuning (SFT): the process of training a pre-trained model on labeled input-output pairs to teach it to perform specific tasks or follow desired behaviors. It's commonly used to transform base language models into instruction-following assistants by training on examples of prompts paired with ideal responses.
					- Reinforcement Learning Techniques
						- RLHF (Reinforcement Learning from Human Feedback): trains a reward model on human preference data, then uses reinforcement learning to optimize the language model to produce outputs that maximize that reward signal.
						- RLAIF (Reinforcement Learning from AI Feedback) replaces human annotators with an AI model to generate preference judgments, enabling cheaper and more scalable feedback collection while following the same RL optimization process.
						- RLVR (Reinforcement Learning with Verifiable Rewards) uses automatically verifiable outcomes (like correct math answers or passing code tests) as the reward signal, bypassing the need for a learned reward model entirely.
	- Parametric Memory - Problems & Limitations
		- Static set in stone (currently)
		- No plasticity or adaptability (currently)
- The Context Window (Short-Term Working Memory)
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
		- Computational Costs
			- Limited size (including output tokens)
			- The KV Cache Bottleneck
				- The model must store the Key-Value states of every token in the context window in GPU memory (VRAM). This grows linearly (or quadratically) and is the main reason we can't just have infinite context yet.
			- More FLOPS during inference
			- Redundant Computation
				- We pay to re-process the same system prompt every time
		- Attention Distribution Problems
			- Lost in the middle problem
				- U-shaped performance curve
		- Instruction Following Degradation
			- Context Rot
		- Adversarial Risks
			- Context Poisoning
	- Context Window Memory - Advancements
		- Larger Context Windows
			- Architectural advancements are increasing the size of context windows
			- Models continue to get better at dealing with larger context windows
		- Prompt Caching
			- Fundamentally changes the economics of memory by allowing you to "freeze" a large context window, bridging the gap between fine-tuning and prompting
- External Memory (Dynamic Augmented Memory)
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
	- RAFT (Retrieval Augmented Fine-Tuning)
- Inference-Time Compute Memory (Short-Term Deliberative Memory)
	- Popularized by modern reasoning models
	- Internal or External "Scratchpads"
		- A temporary workspace where thinking happens.
		- Creates a new state of memory that exists only during the generation of a specific answer.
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
		- Context Compression
		- Token Pruning
- Agents & Agentic AI
	- Knowledge Graphs
	- Agent memory systems
	- Agentic RAG
- Potential Pitfalls
	- We are engineering around the shortcomings of the models
	- The Bitter Lesson
		- Models evolve, don't get in the way
### AI Memory: The Future
- A stateful future?
	- Continual Learning
		- Learn like humans?
		- Do we need continual learning to get to AGI and/or ASI?
- Beyond The LLM
	- World Models
	- State Space Models (SSMs)










