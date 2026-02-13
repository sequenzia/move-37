## Part 1: Foundations of AI Memory

### Where Does Knowledge Live?

#### **Parametric vs Non-Parametric Memory**
- Parametric Memory
	- Knowledge encoded directly in model weights (floating-point matrices)
	- Stable but static
- Non-Parametric Memory
	- Knowledge stored externally or ephemerally in working memory
	- Flexible but requires retrieval and integration

### The Landscape

#### **The Objective**
How do we give AI systems access to the right knowledge at the right time?

#### **The Challenges**
- Models don't have current information
- Models don't have proprietary company information

#### **The Options**
- Update the internal memory of the models?
- Create new models?
- Maintain knowledge in external systems?

#### **The Dilemma**

The Stability vs Plasticity Dilemma

- Stability (Memory Retention)
	- The ability to preserve existing knowledge without corruption from new learning

- Plasticity (Adaptability)
	- The ability to integrate new knowledge and adapt to changing environments

- The fundamental trade-off
	- Too much stability → Anterograde Amnesia (knowledge cut-off, can't learn new things)
	- Too much plasticity → Retrograde Amnesia (catastrophic forgetting, loses old knowledge)

#### **The Approaches**

Every memory approach represents a different answer to the Stability vs Plasticity Dilemma

## Part 2: Types of Memory - A Deeper Dive

### Parametric Memory (Long-Term Static Knowledge)

**Stability vs Plasticity Position:**
- Pre-training: Creates the foundation of stability
- Fine-tuning: Adds the most permanent form of plasticity but introduces the most severe stability risks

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

**Problems & Limitations**
- Static once training completes
- No real-time adaptability
- Expensive to update
- Risk of catastrophic forgetting when fine-tuning

**Advancements**
- Three-Stage Training Pipeline: Modern LLM training follows pre-training, mid-training (inject domain knowledge) and post-training (instruction tuning & human preferences alignment)
- Pure RL: DeepSeek-R1 demonstrated that LLMs can develop sophisticated reasoning capabilities through pure RL processes.
- RL fine-tuning has evolved from complex reward-model pipelines toward simpler direct preference methods and, where possible, automated verification signals.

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

### Inference-Time Compute Memory (Short-Term Deliberative Memory)

**Stability vs Plasticity Position:** Temporary plasticity that exists only during generation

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

### External Memory (Dynamic Augmented Memory)

**Stability vs Plasticity Position:** Achieves both through architectural separation (stable storage, plastic retrieval)

**How It Works**
- Retrieval-Augmented Generation (RAG)
	- Bridges external storage and context window
	- Components: Embeddings, Chunking, Vector DBs
	- Retrieval methods: Semantic, Keyword, Hybrid search
	- Re-ranking for relevance optimization
- Other external stores
	- Relational and document databases
	- Knowledge graphs (structured relationships)
	- File systems

**Problems & Limitations**
- Retrieval quality bottleneck - wrong information retrieved means wrong answers
- Chunking and embedding choices significantly impact performance
- Latency from retrieval operations
- Maintaining consistency between external store and model understanding

**Advancements**
- Improved embedding models
- Hybrid retrieval strategies
- RAFT (Retrieval Augmented Fine-Tuning) - fine-tune models to better utilize retrieved content
- Graph RAG and structured retrieval approaches

### Persistent Conversational Memory (Cross-Session Memory)

**Stability vs Plasticity Position:** Attempts ongoing plasticity with selective stability

**How It Works**
- Extracts and stores salient information from conversations
- Retrieved and injected into context at session start
- Combines external storage with context window integration

**Problems & Limitations**
- What to remember vs. what to forget
- Compression and summarization trade-offs
- Handling contradictions and outdated information
- Privacy and user control considerations

**Advancements**
- Hierarchical memory systems (recent vs. long-term)
- Semantic compression techniques
- User-controllable memory management

## Part 3: Real-World Implementation

### Architectural Decisions

- Fine-tuning vs In-Context Learning
	- Fine-tuning frees context window for current task information
	- ICL provides flexibility without training costs
	- Hybrid approaches common in production

### Context Engineering
- Prompt engineering
	- Structuring instructions and examples for optimal performance
- Retrieval integration
	- Tool calling and MCP (Model Context Protocol)
	- RAG pipelines
- Context management
	- Compression techniques
	- Token pruning
	- Priority-based content selection

### Agentic Systems
- Multi-step reasoning with memory persistence across steps
- Knowledge graphs for structured agent memory
- Agentic RAG - retrieval as agent-controlled tool
- Memory systems that span agent planning and execution

## Part 4: The Future of AI

### Continual Learning

- Learning like humans - ongoing integration of new knowledge
- Solving stability-plasticity at the architectural level
- Open question: is continual learning necessary for AGI/ASI?

### Emerging Architectures

- **Nested Learning**
	- A New Paradigm: Nested Learning treats models as nested optimizations with distinct context flows and update frequencies.
	- Continual Memory: CMS addresses catastrophic forgetting through variable-speed updates that bridge short-term and long-term storage.
	- The HOPE Architecture: HOPE treats optimizers as associative memories, outperforming Transformers in long-context reasoning and continual learning.
- **State Space Models (SSMs)**
	- Different trade-offs for maintaining state over long sequences
	- Linear scaling with sequence length vs. quadratic for attention
	- Architectures like Mamba offer alternative memory mechanisms
- **World Models**
	- Persistent internal representations of environment state
	- Memory as simulation rather than retrieval

### A Stateful Future?
- Moving beyond stateless inference
- Models that maintain and update their own knowledge
- Potential convergence of parametric and non-parametric approaches

### The Bitter Lesson as Context
- Historical pattern: scale and compute tend to win over clever engineering
- Implication: today's careful memory engineering may be superseded by more capable models
- Counter-argument: memory architecture may be fundamental regardless of scale