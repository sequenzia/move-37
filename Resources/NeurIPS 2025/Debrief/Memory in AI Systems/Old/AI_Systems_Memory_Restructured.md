## Part 1: The Problem Space

### 1.1 Opening Hook: A Familiar Failure Mode

**Objective:** Ground the presentation in a problem the audience recognizes

- **Scenario:** You've built a chatbot over your company's documentation. Users ask questions. The model confidently answers with plausible-sounding nonsense that contradicts your docs.
- **The Question:** Why does this happen, and what are your options?
- **Preview:** Every solution we'll discuss today is a different answer to one fundamental question: *How do we give AI systems access to the right knowledge at the right time?*

### 1.2 Where Knowledge Lives: The Core Dichotomy

**Objective:** Establish the parametric vs. non-parametric framework using familiar analogies

| Concept | Software Analogy | Characteristics |
|---------|------------------|-----------------|
| **Parametric Memory** | Compiled binary / ROM | Knowledge baked into model weights during training. Fast (O(1) access), but static. Updating requires "recompilation" (retraining). |
| **Non-Parametric Memory** | Database / Filesystem | Knowledge stored externally, retrieved at runtime. Dynamic (CRUD operations), but slower (retrieval overhead). |

- **Key Insight:** Neural networks store knowledge "holographically" across millions of parameters, not in discrete addressable locations. This makes them robust but hard to edit precisely.
- **The Engineering Challenge:** Bridging the gap between static, compressed representations (frozen weights) and dynamic, precise runtime context (what the user is asking about right now).

### 1.3 The Stability-Plasticity Dilemma

**Objective:** Introduce the unifying framework that explains every memory approach

- **Stability:** The system's ability to retain what it already knows
- **Plasticity:** The system's ability to learn new things

**The Fundamental Trade-off:**

```
Too much stability → "Knowledge Cutoff Problem"
    The model is read-only. It knows everything up to training date, nothing after.

Too much plasticity → "Catastrophic Forgetting"  
    Learning new things overwrites old knowledge. The model "forgets" to be helpful.
```

**Why This Matters:** Every memory technique we'll discuss is a different strategy for navigating this trade-off. Keep this lens in mind as we go deeper.

### 1.4 Roadmap

- **Part 2:** The Memory Taxonomy (types of memory, how they work, when they fail)
- **Part 3:** Building Memory Systems (decision frameworks, production patterns)
- **Part 4:** What's Next (emerging architectures, open problems)

---

## Part 2: The Memory Taxonomy

### 2.1 Parametric Memory (Long-Term Static Knowledge)

**Stability-Plasticity Position:** Maximum stability; knowledge frozen into weights

**Software Analogy:** Compiled code. Fast to execute, slow to change.

#### How It's Created

- **Pre-training:** Compress massive text corpora into neural network weights by predicting the next token billions of times. Think of it as "lossy compression" of the internet.
- **Fine-tuning:** Adjust weights to shift behavior toward specific domains or formats
  - *Full Fine-Tuning:* Update all parameters (expensive, requires significant compute)
  - *Parameter-Efficient Fine-Tuning (PEFT/LoRA):* Freeze most weights, train small adapter modules (10-100x cheaper)

#### When to Use It

- Encoding persistent behavioral patterns (output format, tone, reasoning style)
- Domain adaptation where the knowledge is stable (legal terminology, medical syntax)
- "Compiling" verbose system prompts into weights to reduce inference costs

#### Limitations

- **Static:** Knowledge cutoff at training date. No awareness of events after training.
- **Hallucination:** When specific facts are weakly encoded, the model fills gaps with statistically plausible but factually wrong outputs.
- **Catastrophic Forgetting:** Aggressive fine-tuning can degrade general capabilities.

#### Key Takeaway

Fine-tuning is best for *form* (how the model responds) rather than *fact* (what it knows). For rapidly changing factual knowledge, external memory is almost always better.

---

### 2.2 Context Window Memory (Short-Term Working Memory)

**Stability-Plasticity Position:** Maximum plasticity; state exists only during the request

**Software Analogy:** RAM / Function call stack. Fast access, limited capacity, volatile.

#### How It Works

- **In-Context Learning:** The model attends to tokens in its input to adapt behavior without weight updates. You're essentially creating a "temporary task-specific machine" within the fixed weights.
- **KV Cache:** To avoid recomputing attention over the full history for each new token, the model caches Key and Value matrices from previous tokens. This is why long contexts consume so much GPU memory.

#### Key Limitations

- **Quadratic Scaling:** Standard attention is O(N²) with sequence length. Doubling context quadruples compute cost.
- **Memory Bandwidth:** For a 70B model with 32K context, the KV cache alone can consume 40+ GB of VRAM. Loading this from memory becomes the bottleneck.
- **"Lost in the Middle":** As context grows, the model struggles to attend to information buried in the middle of long sequences. It preferentially attends to the beginning (primacy) and end (recency). *This is critical for RAG system design.*
- **Context Rot:** Over very long sequences, accumulated noise in attention can cause drift from system instructions.

#### Practical Implications

- Put your most important context at the beginning or end of the prompt
- System instructions at the start, user query at the end, retrieved documents in between
- Consider chunking strategies that front-load the most relevant information

#### Advancements Worth Knowing

- **Prompt Caching:** Store computed KV cache for static prompt prefixes. Subsequent requests skip the "pre-fill" phase, dramatically reducing latency.
- **FlashAttention:** IO-aware attention algorithm that reduces memory bandwidth requirements, enabling longer practical contexts.

---

### 2.3 Inference-Time Compute Memory (Deliberative Memory)

**Stability-Plasticity Position:** Ephemeral plasticity; generated and consumed during inference

**Software Analogy:** Stack frames during recursive computation. The model "shows its work."

#### How It Works

- **Chain-of-Thought (CoT):** The model generates intermediate reasoning tokens that feed back into its context. These tokens serve as explicit working memory, allowing it to attend to its own prior reasoning steps.
- **Trade-off:** You're exchanging inference time (more tokens, more latency, more cost) for accuracy on complex tasks.

#### The Verification Gap

- The model produces a reasoning chain, but without external verification (code execution, symbolic checker), the logic remains probabilistic.
- **Error Propagation:** If early reasoning contains errors, the model treats those errors as ground truth for subsequent steps, leading to confident but wrong conclusions.

#### Advancements

- **Process Reward Models (PRMs):** Instead of only rewarding correct final answers, score each reasoning step. This enables search algorithms to prune bad reasoning paths early.
- **Test-Time Compute Scaling:** Recent research (o1, DeepSeek-R1) shows that increasing compute at inference time can yield gains comparable to increasing model size during training.
- **Hidden Reasoning:** Models that separate "thinking tokens" (hidden from output) from "response tokens," allowing verbose internal deliberation without cluttering the response.

---

### 2.4 External Memory (RAG and Beyond)

**Stability-Plasticity Position:** Hybrid; stable storage with plastic retrieval

**Software Analogy:** Database with a query layer. Infinite capacity, structured access.

#### How RAG Works

```
┌─────────────────────────────────────────────────────────────────┐
│  INDEXING PIPELINE (Offline)                                    │
│  Documents → Chunking → Embedding Model → Vector Database       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  RETRIEVAL PIPELINE (Runtime)                                   │
│  User Query → Embedding → Similarity Search → Top-K Chunks      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  GENERATION                                                     │
│  [System Prompt] + [Retrieved Chunks] + [User Query] → LLM      │
└─────────────────────────────────────────────────────────────────┘
```

1. **Embedding:** Convert text chunks into dense vectors (e.g., 1536 dimensions)
2. **Indexing:** Store vectors in a specialized index (HNSW graphs) for approximate nearest neighbor search
3. **Retrieval:** Find semantically similar chunks via cosine similarity
4. **Generation:** Inject retrieved chunks into the LLM's context window

#### The Retrieval-Generation Gap (Critical Failure Modes)

- **Semantic Mismatch:** User queries often don't semantically resemble the text containing the answer
  - Query: "How do I fix error X?"
  - Answer in docs: "Patch 2.1 modifies parameter Y" (no mention of "error X")
- **Recall vs. Precision Trade-off:**
  - Too many chunks → noise distracts the model, exceeds context limits
  - Too few chunks → might miss the answer entirely

#### Production Patterns

- **Hybrid Search:** Combine dense vectors (semantic similarity) with sparse keyword search (BM25) to catch both conceptual matches and exact terms like part numbers or error codes.
- **Re-Ranking:** Two-stage retrieval:
  1. Fast retrieval of ~50 candidates using bi-encoders
  2. Precise scoring using a cross-encoder (processes query + document jointly)
  3. Send top 5-10 to the LLM
- **GraphRAG:** Store entities and relationships as a knowledge graph. Enables multi-hop reasoning that pure vector similarity misses.

#### Stale Embeddings Problem

If you change your embedding model, you must re-embed your entire corpus. The vector space topology changes, so old embeddings become incompatible with new query embeddings.

---

### 2.5 Persistent Conversational Memory (Cross-Session State)

**Stability-Plasticity Position:** Synthetic plasticity; software patterns simulate evolving memory

**Software Analogy:** Session state / Event sourcing. Middleware layer between user and stateless model.

#### Architecture Pattern

```
┌──────────────┐     ┌─────────────────┐     ┌─────────────┐
│   User       │────→│  Memory Layer   │────→│    LLM      │
│   Request    │     │  (Middleware)   │     │  (Stateless)│
└──────────────┘     └─────────────────┘     └─────────────┘
                            │
                     ┌──────┴──────┐
                     │   Storage   │
                     │  (Vector DB,│
                     │   SQL, etc) │
                     └─────────────┘

Write Path: After response, extract entities/facts/summaries → Store
Read Path:  Before request, retrieve relevant memories → Inject into prompt
```

#### Storage Strategies

| Strategy | Mechanism | Trade-off |
|----------|-----------|-----------|
| **Sliding Window** | Keep last N tokens verbatim | Simple but loses old context |
| **Summary Buffer** | Recursively summarize history | Preserves gist, loses specifics |
| **Entity Graph** | Extract and update structured facts | Precise but complex to maintain |

#### Key Challenges

- **State Conflict:** User moved from NY to SF. Simple retrieval returns both locations. Which is current?
- **Lossy Compression:** Recursive summarization eventually dilutes specific details into vague generalities.
- **Cost:** Every retrieved memory consumes context tokens. "Remember everything" is cost-prohibitive.

#### Emerging Patterns

- **MemGPT Approach:** Give the LLM explicit tools (`save_memory()`, `search_memory()`) and let it decide what to retain. The model manages its own memory like an OS manages RAM and disk.
- **Episodic vs. Semantic Separation:** Separate storage for "what happened" (transcripts) vs. "what is known" (synthesized facts), mimicking human cognitive architecture.

---

## Part 3: Building Memory Systems

### 3.1 Decision Framework

**Objective:** Give engineers a practical rubric for choosing memory approaches

```
┌─────────────────────────────────────────────────────────────────────────┐
│  MEMORY SELECTION DECISION TREE                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Need to add new knowledge to the system?                               │
│  │                                                                      │
│  ├─► Is it factual data that changes frequently?                        │
│  │   └─► YES → External Memory (RAG)                                    │
│  │   └─► NO  → Does it need to affect model behavior/style?             │
│  │       └─► YES → Fine-tuning (PEFT for cost efficiency)               │
│  │       └─► NO  → In-context examples                                  │
│  │                                                                      │
│  Need to maintain state across interactions?                            │
│  │                                                                      │
│  ├─► Session-scoped only?                                               │
│  │   └─► YES → Context window management                                │
│  │   └─► NO  → Persistent memory layer                                  │
│  │                                                                      │
│  Need complex multi-step reasoning?                                     │
│  │                                                                      │
│  └─► YES → Inference-time compute (CoT, search, tool use)               │
│  └─► NO  → Direct generation                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Fine-Tuning vs. In-Context Learning

| Dimension | Fine-Tuning | In-Context Learning |
|-----------|-------------|---------------------|
| **Update Velocity** | Slow (requires training pipeline) | Fast (change prompt template) |
| **Per-Request Cost** | Lower (behavior is compiled) | Higher (processing prompt tokens) |
| **Best For** | Stable patterns: format, tone, tool schemas | Volatile logic: business rules, examples |
| **Risk** | Catastrophic forgetting, training cost | Context limits, prompt injection |

**Production Pattern:** Use both. Fine-tune for reliable formatting and tool use. Use RAG for factual grounding. Use in-context examples for task-specific guidance.

### 3.3 Context Engineering Essentials

#### Prompt Structure for Optimal Attention

```
[STATIC PREFIX - Cacheable]
├── System instructions
├── Few-shot examples
└── Tool definitions

[DYNAMIC MIDDLE]
├── Retrieved documents (most relevant first or last)
└── Conversation history (summarized if long)

[USER QUERY - End position for recency bias]
└── Current request
```

#### Practical Techniques

- **KV Cache Optimization:** Keep static content at the prompt start. This enables prompt caching, reducing time-to-first-token dramatically.
- **Priority-Based Context Packing:** When context is limited, prioritize: User Query > System Prompt > Recent History > Retrieved Docs
- **Constrained Decoding:** For structured outputs, use grammar-based sampling (JSON schema constraints) rather than hoping the model follows format instructions.

### 3.4 Agentic Memory Patterns

**When the model needs to take actions, not just generate text**

#### The ReAct Loop

```
while not done:
    Thought  → Model reasons about current state
    Action   → Model selects a tool and parameters  
    Observation → System executes tool, returns result
    (repeat)
```

#### Memory Requirements for Agents

| Memory Type | Purpose | Implementation |
|-------------|---------|----------------|
| **Working Memory** | Current context window | Standard LLM context |
| **Episodic Memory** | What happened in past interactions | Vector DB of interaction logs |
| **Procedural Memory** | How to solve specific problem types | Retrieved "recipes" or plans |
| **Semantic Memory** | Facts about the world/domain | RAG over knowledge base |

#### Agentic RAG

Traditional RAG retrieves before generation. Agentic RAG makes retrieval a tool the agent invokes when needed:

- Agent decides *when* to search (not every turn)
- Agent formulates its own queries (not just user query)
- Agent evaluates results and triggers follow-up searches if needed

This dramatically improves retrieval relevance but increases latency and complexity.

### 3.5 Tool Integration: Model Context Protocol (MCP)

**The Problem:** Every tool integration requires custom code. Database lookups, API calls, file access all have bespoke implementations.

**MCP Pattern:** Standardized Host-Client-Server architecture (typically JSON-RPC) that decouples models from data sources.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   LLM       │────→│  MCP Host   │────→│  MCP Server │
│  (Client)   │     │  (Router)   │     │  (Postgres, │
└─────────────┘     └─────────────┘     │   Git, etc) │
                                        └─────────────┘
```

Benefits: Write tool integrations once, use across any MCP-compatible model.

---

## Part 4: What's Next

### 4.1 The Continual Learning Challenge

**Current State:** LLMs are static artifacts. Train once, deploy frozen. They don't learn from interactions.

**The Goal:** Systems that learn continuously without forgetting previous capabilities.

#### Approaches Being Explored

- **Elastic Weight Consolidation (EWC):** Identify which parameters are critical for previous tasks (via Fisher Information) and penalize changes to them.
- **Replay Buffers:** Maintain a buffer of past data, interleave with new data during updates to prevent forgetting.
- **Parameter Isolation (MoE):** Route new tasks to fresh parameters, keeping previous knowledge frozen.

**Open Question:** Is parametric update even necessary? Can we just use massive context windows (RAM) instead of updating weights (disk)? The bottleneck: context is transient and computationally expensive. True lifelong learning likely requires consolidation into weights.

### 4.2 Architectural Evolution

#### State Space Models (Mamba, etc.)

- **The Problem:** Transformer attention is O(N²). Doubling context quadruples cost.
- **The Solution:** Recurrent state that's O(N) for inference
- **Trade-off:** Can train in parallel (like Transformers) but run as constant-memory RNNs during inference

#### Test-Time Training

Emerging research on models that perform gradient descent *during inference*. The model temporarily fine-tunes itself on the current context before generating a response.

#### Differentiable Retrieval

Future models may have "read/write heads" that treat external databases as differentiable memory banks. The network learns *how* to query as part of its forward pass, integrating database reliability with neural reasoning.

### 4.3 The Bitter Lesson (A Necessary Provocation)

Rich Sutton's observation: General-purpose methods leveraging massive computation consistently outperform systems relying on human-encoded domain knowledge.

**Implication for Memory Engineering:**

Currently, we build elaborate RAG pipelines, vector database orchestration, and manual context chunking. These are "clever engineering" solutions.

Following the Bitter Lesson, these explicit external memory systems may be transitional scaffolding. As context windows expand (1M+ tokens) and architectures improve, models may internalize retrieval mechanisms, learning to manage vast contexts natively via end-to-end optimization.

**The Counterargument:** External memory provides verifiability, updatability, and cost control that pure neural approaches don't. The future is likely hybrid, not pure neural.

**What to do now:** Build systems that work today while staying alert to architectural shifts. Don't over-engineer solutions that scaling may obsolete.

---

## Summary: Key Takeaways

### The Framework

Every memory approach navigates the **stability-plasticity trade-off**:
- Too stable → can't learn new things (knowledge cutoff)
- Too plastic → forgets old things (catastrophic forgetting)

### The Taxonomy

| Memory Type | Analogy | Best For |
|-------------|---------|----------|
| **Parametric** | Compiled code | Stable behaviors, format, style |
| **Context Window** | RAM | Session state, in-context learning |
| **Inference-Time** | Stack frames | Complex reasoning, verification |
| **External (RAG)** | Database | Dynamic facts, large corpora |
| **Persistent** | Session store | Cross-conversation continuity |

### The Decision Rule

- **Changing facts** → RAG
- **Stable behavior** → Fine-tuning  
- **Volatile logic** → In-context examples
- **Complex reasoning** → Inference-time compute
- **Cross-session state** → Persistent memory layer

### The Caution

Today's memory engineering may be transitional. Build what works now, but design for adaptability.

---

## Appendix: Terminology Cheat Sheet

(Consider as handout or early reference slide)

| Term | Plain English |
|------|---------------|
| **Parameters/Weights** | The numbers inside a neural network that determine its behavior. Adjusted during training. |
| **Inference** | Running the model to get an output. The "execution" phase. |
| **Forward Pass** | One complete run through the network from input to output. |
| **Embedding** | Converting text into a fixed-size list of numbers that captures semantic meaning. |
| **Vector Database** | Database optimized for finding similar embeddings quickly. |
| **KV Cache** | Stored intermediate computations that avoid redundant work during text generation. |
| **Fine-tuning** | Additional training on specific data to adjust model behavior. |
| **Context Window** | The maximum amount of text the model can "see" at once. |
| **Token** | Roughly a word or word-piece. The atomic unit models process. |
| **Attention** | The mechanism that lets models focus on relevant parts of the input. |
| **Hallucination** | When the model generates plausible-sounding but factually incorrect output. |
| **RAG** | Retrieval-Augmented Generation. Look up relevant documents, then generate. |
| **PEFT/LoRA** | Techniques to fine-tune efficiently by only updating a small subset of parameters. |
| **Chain-of-Thought** | Prompting the model to show reasoning steps before answering. |

---

## Appendix: Suggested Visuals

1. **Parametric vs. Non-Parametric diagram** (Part 1.2)
2. **Stability-Plasticity spectrum** with memory types positioned (Part 1.3)
3. **RAG pipeline architecture** (Part 2.4)
4. **Decision tree flowchart** (Part 3.1)
5. **Attention pattern heatmap** showing "Lost in the Middle" effect (Part 2.2)
6. **ReAct loop state diagram** (Part 3.4)
7. **MCP architecture diagram** (Part 3.5)

---

## Appendix: Fine-Tuning Deep Dive (Optional/Reference)

*Include if audience has ML background or time permits*

### Training Signal Taxonomy

| Method | Signal Source | Use Case |
|--------|---------------|----------|
| **CPT** (Continued Pre-Training) | Unsupervised next-token prediction | Domain vocabulary, writing style |
| **SFT** (Supervised Fine-Tuning) | Instruction-response pairs | Task formats, tool use |
| **RLHF** | Human preference rankings | Alignment, helpfulness |
| **DPO** | Preference pairs (no reward model) | Simpler alignment pipeline |
| **GRPO** | Group-normalized rewards | Memory-efficient RLHF |

### Parameter-Efficient Methods

- **LoRA:** Decompose weight updates into low-rank matrices. 10-100x fewer trainable parameters.
- **QLoRA:** LoRA + 4-bit quantization of base model. Enables fine-tuning large models on consumer hardware.
