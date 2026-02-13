# AI Concepts - A First-Principles Breakdown

## 1. Taxonomy and Hierarchy

The six concepts you've named do not all sit on the same axis of classification. Understanding the relationships requires recognizing that some represent nested subsets, some represent orthogonal dimensions, and some represent different lenses applied to overlapping techniques.

The clearest way to visualize the structure is as follows:

**Nested Containment Hierarchy:** Artificial Intelligence contains Machine Learning as a proper subset. Machine Learning contains Deep Learning as a proper subset. This forms a strict nesting: every deep learning system is a machine learning system, and every machine learning system is an AI system, but the converses do not hold.

**Orthogonal Learning Paradigm:** Reinforcement Learning is a learning paradigm that cuts across the depth dimension. It describes _how_ a system learns (through interaction and reward signals) rather than _what architecture_ it uses. You can have reinforcement learning with shallow models (tabular Q-learning) or with deep models (Deep Q-Networks, policy gradient methods with neural networks). Thus, reinforcement learning is not a subset of deep learning or vice versa; they are orthogonal axes that combine to form approaches like "deep reinforcement learning."

**Capability and Architectural Lenses:** Generative AI and Agentic AI are neither subsets nor orthogonal paradigms in the same sense. They represent different lenses through which to categorize systems:

Generative AI is defined by _output type_: systems that produce novel content (text, images, audio, code) rather than merely classifying, predicting, or optimizing. This is a capability distinction.

Agentic AI is defined by _system architecture and behavior_: systems that perceive environments, make decisions, take actions, and pursue goals with some degree of autonomy. This is an architectural and behavioral distinction.

A textual diagram of the relationships:

```
ARTIFICIAL INTELLIGENCE (broadest umbrella)
│
├── Machine Learning (data-driven learning subset)
│   │
│   ├── Supervised Learning ─────┐
│   ├── Unsupervised Learning ───┼── Learning paradigms
│   └── Reinforcement Learning ──┘   (orthogonal to architecture)
│       │
│       └── Can combine with any architecture depth
│
│   ├── Shallow/Classical ML (SVMs, decision trees, etc.)
│   └── Deep Learning (multi-layer neural networks)
│       │
│       └── Foundation for most modern Generative AI
│
├── Non-ML AI (symbolic AI, expert systems, search algorithms)
│
└── [Cross-cutting lenses:]
    ├── Generative AI (capability: produces novel content)
    └── Agentic AI (architecture: autonomous goal-directed action)
```

The key insight is that "Generative AI" and "Agentic AI" are not mutually exclusive with each other or with the hierarchy above. A system can be simultaneously a deep learning system, use reinforcement learning, be generative, and be agentic. These are composable properties, not competing categories.

---

## 2. Defining Characteristics

For each concept, I will identify the essential property that something must possess to qualify, stated as precisely as possible without circularity.

**Artificial Intelligence** is the broadest category. Its defining characteristic is: _a system that performs tasks which, if performed by a human, would be said to require intelligence_. This is an intentionally functional definition. It includes systems that reason, perceive, learn, plan, understand language, or make decisions. The boundaries are fuzzy precisely because "intelligence" itself is not crisply defined. AI is more of an umbrella term for a research agenda than a precise technical category.

**Machine Learning** has a sharper definition: _a system that improves its performance on some task through exposure to data, without being explicitly programmed with task-specific rules_. The essential characteristic is learning from data. A spam filter that updates its weights based on labeled examples is ML. A spam filter that uses hand-coded rules (even clever ones) is not ML, though it may still be AI. The minimal requirement is that the system's behavior is shaped by data rather than solely by explicit programming.

**Deep Learning** adds a specific architectural constraint: _machine learning using neural networks with multiple layers of learned representations_. The "depth" refers to the number of successive transformations the data undergoes. A single-layer perceptron is a neural network but not deep learning. What makes deep learning distinctive is that intermediate layers learn hierarchical representations, each layer capturing more abstract features than the one below. The minimal requirement is multiple layers of parameterized, differentiable transformations trained end-to-end.

**Reinforcement Learning** is defined by _a learning paradigm where an agent learns to make decisions by taking actions in an environment and receiving reward signals_. The essential components are: an agent, an environment, actions, states, and rewards. The agent's goal is to learn a policy that maximizes cumulative reward. What distinguishes RL from supervised learning is that there are no labeled "correct actions" provided; the agent must discover good behavior through trial and exploration. The minimal requirement is learning from reward feedback through interaction.

**Generative AI** is defined by _systems that produce novel content in some domain (text, images, audio, video, code, etc.) rather than merely analyzing, classifying, or predicting_. The key word is "generative" in the probabilistic sense: these systems model a distribution over outputs and can sample from it to create new instances. The minimal requirement is the ability to synthesize novel outputs that are coherent within the target domain.

**Agentic AI** is defined by _systems that autonomously perceive their environment, make decisions, and take actions to achieve goals, typically involving planning, tool use, and adaptive behavior_. The essential characteristic is agency: goal-directed action in a world. An agent is not merely reactive; it maintains state, forms plans, and acts to change its environment. The minimal requirement is a perception-decision-action loop with some degree of goal-directedness and autonomy.

---

## 3. Historical and Conceptual Origins

Understanding why these terms exist requires tracing the problems each was invented to solve.

**Artificial Intelligence** emerged as a field in the 1950s, crystallizing at the 1956 Dartmouth Conference. The original vision was ambitious: to create machines that could perform any intellectual task a human can. Early AI was dominated by symbolic approaches, including logic-based reasoning, search algorithms, expert systems, and knowledge representation. The term "AI" was meant to capture this entire research program. The motivation was straightforward: if we could understand and mechanize intelligence, we could build thinking machines.

**Machine Learning** developed as a response to the limitations of hand-coded AI. By the 1980s, it became clear that writing explicit rules for complex tasks (like vision or language understanding) was impractical. Arthur Samuel's 1959 checkers program demonstrated that machines could improve through experience. The key insight was that instead of programming solutions directly, we could program systems to _find_ solutions from data. ML emerged from the recognition that pattern recognition and statistical inference could solve problems that symbolic AI could not.

**Deep Learning** has roots in the 1940s-60s (perceptrons, early neural networks) but languished for decades due to computational limitations and the "vanishing gradient" problem. The modern deep learning era began around 2006-2012, driven by several factors: Geoffrey Hinton's work on deep belief networks, the availability of GPUs for parallel computation, and large datasets for training. The 2012 AlexNet victory in ImageNet demonstrated that deep networks could dramatically outperform traditional methods on vision tasks. Deep learning emerged because shallow models, despite their theoretical elegance, could not learn the rich hierarchical representations needed for perception and language.

**Reinforcement Learning** has distinct roots in behavioral psychology (reward and punishment) and optimal control theory. Richard Bellman's work on dynamic programming in the 1950s provided mathematical foundations. The modern RL framework crystallized in the 1980s-90s with work by Sutton, Barto, and others. RL emerged to address problems where the right answer is not known in advance, where actions have delayed consequences, and where learning must happen through interaction. It filled a gap that supervised and unsupervised learning could not: learning from sparse, delayed feedback in sequential decision problems.

**Generative AI** as a distinct focus emerged more recently, though generative models have existed for decades (hidden Markov models, Gaussian mixture models). The current wave began with Generative Adversarial Networks (2014), Variational Autoencoders, and then transformer-based language models (GPT, 2018 onward) and diffusion models for images (2020 onward). The motivation was to move beyond discrimination (telling things apart) to synthesis (creating new things). As models became powerful enough to generate coherent text, realistic images, and functional code, "Generative AI" became a category worth naming.

**Agentic AI** is the most recent terminological development, gaining prominence around 2023-2024. The concept of agents is old (dating to symbolic AI and robotics), but "agentic AI" as a contemporary term emerged from the capabilities of large language models to use tools, browse the web, write and execute code, and chain together multi-step reasoning. The motivation was to distinguish systems that merely respond to queries from systems that pursue goals across multiple steps and interactions. As LLMs became capable of acting in the world (not just generating text), a new term was needed.

---

## 4. Mechanism and Implementation

Let me ground each concept in concrete technical details.

**Machine Learning mechanisms** generally involve: defining a model with adjustable parameters, specifying a loss function that measures prediction error, and using an optimization algorithm to adjust parameters to minimize loss on training data. In supervised learning, this means learning a function from inputs to outputs. In unsupervised learning, this means learning structure in data (clustering, dimensionality reduction). The mechanism is fundamentally about function approximation via optimization over parameters.

**Deep Learning mechanisms** extend this by using neural networks with multiple layers. Each layer applies a linear transformation (matrix multiplication) followed by a nonlinear activation function. The "depth" means data passes through many such layers in sequence. Crucially, intermediate layers learn representations that are not explicitly designed but emerge from training. A convolutional neural network learns edge detectors, then texture detectors, then part detectors, then object detectors across successive layers. Training uses backpropagation: computing gradients of the loss with respect to all parameters and updating them via gradient descent. What makes deep learning work is that deep networks can represent highly complex functions, and backpropagation makes them trainable.

**Reinforcement Learning mechanisms** center on the agent-environment interaction loop. At each timestep, the agent observes a state, selects an action according to its policy, receives a reward, and transitions to a new state. The goal is to learn a policy that maximizes expected cumulative reward. Key algorithms include:

Value-based methods (Q-learning) learn to estimate the expected return of taking actions in states, then act greedily with respect to these estimates.

Policy gradient methods directly optimize the policy by estimating gradients of expected reward with respect to policy parameters.

Actor-critic methods combine both: a "critic" estimates value, an "actor" improves the policy.

The distinctive mechanism is the credit assignment problem: determining which past actions contributed to current rewards. Temporal difference learning and eligibility traces are techniques for solving this.

**Deep Reinforcement Learning** combines the above: using deep neural networks to represent policies or value functions. Deep Q-Networks (DQN) use a neural network to approximate Q-values. Proximal Policy Optimization (PPO) uses neural networks for both policy and value estimation. The power comes from deep learning's representational capacity applied to RL's decision-making framework.

**Generative AI mechanisms** vary by domain but share a core idea: modeling a probability distribution over outputs and sampling from it. Key architectures include:

Autoregressive models (GPT-style) generate outputs one token at a time, each conditioned on all previous tokens. They model P(x₁, x₂, ..., xₙ) as the product of conditional distributions P(x₁)P(x₂|x₁)P(x₃|x₁,x₂)...

Diffusion models learn to reverse a gradual noising process. They take pure noise and iteratively denoise it into coherent outputs. The model learns to predict the noise added at each step.

VAEs (Variational Autoencoders) learn a latent space and decoder simultaneously, enabling generation by sampling from the latent space and decoding.

GANs (Generative Adversarial Networks) train a generator and discriminator in opposition; the generator learns to produce outputs that fool the discriminator.

What makes something "generative" is the capacity to produce novel, coherent outputs from the learned distribution, not just analyze inputs.

**Agentic AI mechanisms** involve orchestrating capabilities into goal-directed systems. The typical architecture includes:

A core reasoning engine, often an LLM, that processes observations and decides on actions.

A perception system that takes in environmental state (text, images, API responses, tool outputs).

An action space of available tools, APIs, or commands the agent can invoke.

A planning component that breaks goals into subgoals and sequences actions.

Memory systems for maintaining context across interactions (short-term working memory, long-term retrieval).

What makes a system "agentic" is the closed loop: the agent acts, observes consequences, updates its understanding, and acts again. This distinguishes agents from single-turn question-answering systems. The degree of agency varies: a simple ReAct agent that alternates between reasoning and acting is weakly agentic; a system that maintains long-term goals, adapts strategies based on failures, and orchestrates multiple sub-agents is strongly agentic.

---

## 5. Overlaps and Intersections

These concepts combine in practice in important ways.

**Deep Learning and Reinforcement Learning** intersect as Deep RL. Nearly all modern RL systems of consequence use deep learning for function approximation. AlphaGo combined deep convolutional networks (for board evaluation) with Monte Carlo tree search and reinforcement learning (for self-play improvement). The deep learning provides representational power; the RL provides the learning signal. They are distinct concepts that compose naturally.

**Deep Learning and Generative AI** overlap heavily. Most modern generative AI systems are deep learning systems. Large language models are transformer neural networks (deep learning) that generate text (generative AI). Diffusion models for images are deep neural networks that generate images. However, generative models existed before deep learning (HMMs, n-gram language models), so the concepts are not identical. Generative AI describes _what_ the system does; deep learning describes _how_ it does it. Today, the "how" is almost always deep learning, but this is a contingent fact about current technology, not a definitional requirement.

**Reinforcement Learning and Agentic AI** intersect conceptually but not always technically. Agentic AI involves goal-directed action, which is exactly what RL trains systems to do. However, current agentic AI systems based on LLMs often do not use RL at runtime. The LLM was trained (perhaps with RLHF, reinforcement learning from human feedback), but at deployment, it reasons and acts through prompting and in-context learning. The agent follows a prompt-designed loop, not a learned policy. So agentic AI is conceptually aligned with RL's vision of decision-making agents, but the implementation may or may not involve RL directly. Future agentic systems might use RL for online learning and adaptation.

**Generative AI and Agentic AI** overlap significantly in current systems. LLM-based agents use generative models as their reasoning core: the LLM generates plans, generates tool calls, generates responses. The generative capacity enables the agent to produce flexible, context-sensitive actions rather than selecting from a fixed action space. An agent that browses the web, writes code, and responds to users is both generative (it creates novel text) and agentic (it pursues goals through action). These are complementary properties, not competing ones.

**Machine Learning and non-ML AI** do not always overlap. Classical AI systems like expert systems, logic-based planners, and A* search are AI but not ML. They use hand-designed rules and knowledge rather than learning from data. These remain useful for well-understood domains with clear rules (game tree search, constraint satisfaction). ML has not obsoleted symbolic AI; it has expanded the range of tractable problems.

---

## 6. Common Conflations and Misconceptions

Several confusions pervade discussions of these concepts.

**Conflating AI and ML.** Many people use "AI" and "ML" interchangeably, but they are not synonyms. AI is the broader field; ML is one approach within it. A chess engine using minimax search is AI but not ML. A spam classifier using logistic regression is ML (and therefore AI). The confusion arises because ML has been so successful that it dominates modern AI, but the distinction still matters. When someone says "our product uses AI," they may mean anything from a simple rule-based system to a deep neural network. The term "AI" alone tells you little about the technical implementation.

**Assuming all modern AI is deep learning.** While deep learning dominates headlines, much production ML uses simpler methods. Gradient-boosted trees (XGBoost, LightGBM) remain competitive for tabular data. Linear models with careful feature engineering work well in many settings. Deep learning excels at perception tasks (vision, language, audio) where learning representations is essential, but it is not universally superior. The assumption that "AI = deep learning" leads to overengineering and missed opportunities to use simpler, more interpretable methods.

**Conflating generative AI with AGI.** Large language models are impressive generative AI systems, but they are not artificial general intelligence. AGI refers to systems with human-level cognitive abilities across domains. Current generative AI systems are powerful pattern matchers and content generators, but they lack robust reasoning, grounded world models, and many other properties we associate with general intelligence. The fluency of LLM outputs can create an illusion of deeper understanding than exists. Generative AI is a capability category; AGI is a hypothetical milestone in capability breadth and depth.

**Misunderstanding "agentic."** The term "agentic" is sometimes applied loosely to any system that takes actions. But calling a simple chatbot "agentic" dilutes the term. A system is meaningfully agentic when it has goals, plans actions to achieve them, adapts to feedback, and operates with some autonomy over extended interactions. A single-turn QA system that generates answers is not agentic; it is reactive. An agent that decomposes a complex task, tries multiple approaches, recovers from failures, and uses tools to accomplish a goal is genuinely agentic. The distinction matters because agentic systems raise different considerations around reliability, control, and safety.

**Confusing RL training with RL-based systems.** Many current LLMs use RLHF (reinforcement learning from human feedback) during training. This does not make them "RL systems" in the usual sense. At inference time, these models generate text autoregressively; they do not interact with an environment and learn from rewards. The RL is a training technique, not a property of the deployed system's architecture. An RL system, properly speaking, learns continuously from interaction. Most LLMs do not.

**Overgeneralizing from visible AI to all AI.** Consumer-facing generative AI (ChatGPT, Midjourney, etc.) has shaped public perception of what AI is. But AI includes autonomous vehicles, recommendation systems, fraud detection, medical diagnostics, robotics, game-playing systems, and much more. The assumption that "AI" means "chatbot" or "image generator" reflects recency bias. Engineers should maintain a broader mental model that includes the full diversity of AI applications.

---

## 7. Selection Criteria and Trade-offs

For a practitioner deciding which approach to use, several factors matter.

**When to use classical ML vs. deep learning:** Use classical ML (tree-based models, linear models, SVMs) when you have structured tabular data, limited training data, need interpretability, or have constrained compute. Gradient-boosted trees often outperform deep learning on tabular datasets. Use deep learning when you have unstructured data (images, text, audio), abundant training data, and the computational resources to train large models. Deep learning excels when the raw inputs require learning representations; classical ML excels when good features are already available or can be engineered.

**When to use supervised vs. reinforcement learning:** Use supervised learning when you have labeled data and the task is to learn a mapping from inputs to outputs. Use reinforcement learning when the task involves sequential decision-making, actions affect future states, feedback is delayed or sparse, and you cannot easily label correct actions but can define a reward signal. RL is more complex to implement and debug; prefer supervised learning when it suffices. RL is appropriate for games, robotics, resource allocation, and adaptive control where the optimal behavior must be discovered through interaction.

**When to use generative AI:** Generative AI is appropriate when the task requires producing novel content: writing, image creation, code generation, dialogue, or creative tasks. It is less appropriate when the task requires precise, verifiable answers (though retrieval-augmented generation can help) or when hallucination is unacceptable. Consider generative AI when flexibility and creativity are valued, and when the output can be verified or is inherently subjective.

**When to build agentic systems:** Agentic architectures are appropriate for complex tasks that require multiple steps, tool use, planning, and adaptation. They add significant complexity: you must manage state, handle failures, ensure safety, and design action spaces. For simple queries, a single-turn generative model suffices. Agentic approaches become necessary when tasks require decomposition (research, multi-step coding, workflow automation), when the system must interact with external systems (APIs, databases, files), or when goals cannot be achieved in a single inference pass. The tradeoff is capability vs. complexity and controllability.

**Interpretability considerations:** If interpretability is essential (regulated domains, debugging, human oversight), simpler models are preferable. Linear models and decision trees are inherently interpretable. Deep learning models require post-hoc interpretation methods (saliency maps, attention visualization, probing) that provide incomplete understanding. Agentic systems introduce additional opacity: understanding why an agent took a sequence of actions can be challenging. Select approaches based on how much interpretability you require.

**Data efficiency:** Deep learning typically requires large datasets. If data is scarce, consider simpler models, transfer learning (using pretrained models), or data augmentation. Few-shot and zero-shot capabilities of large language models offer a form of data efficiency for certain tasks: you can specify behavior through prompts rather than training data, but this depends on having access to capable foundation models.

---

## 8. Concrete Examples and Comparisons

**Canonical example of Machine Learning (non-deep):** A fraud detection system using XGBoost to classify transactions as fraudulent or legitimate. The system learns from historical labeled transactions, with features like transaction amount, time, location, and user history. It is ML (learning from data), supervised (labeled examples), but not deep learning (uses decision tree ensembles).

**Canonical example of Deep Learning:** An image classification system using a convolutional neural network to identify objects in photos. ResNet or EfficientNet trained on ImageNet exemplifies this. It is deep (many layers of convolutions and nonlinearities), learns hierarchical representations (edges, textures, parts, objects), and requires substantial data and compute.

**Canonical example of Reinforcement Learning:** AlphaGo learning to play Go through self-play. The system receives reward signals (winning or losing), explores different moves, and learns a policy that selects good moves. It combines RL (learning from game outcomes) with deep learning (neural networks for evaluation and policy), making it also a deep RL example.

**Canonical example of Generative AI:** GPT-4 or Claude generating a technical document from a prompt. The system produces novel, coherent text that did not exist in its training data. It models the distribution of text and samples from it autoregressively. This is generative (creates content), uses deep learning (transformer architecture), and was trained with supervised learning (next-token prediction) plus RLHF.

**Canonical example of Agentic AI:** An LLM-based agent that, given a goal like "research the competitive landscape for X and produce a report," browses the web, reads documents, extracts information, synthesizes findings, and produces a final output over multiple steps. It perceives (reads web pages), decides (which pages to visit, what to extract), acts (issues search queries, navigates links), and pursues a goal across many interactions. Systems like Claude with computer use or AutoGPT-style architectures exemplify this.

**Intersection example (Generative + Agentic):** A code-writing agent that takes a feature request, plans an implementation approach, writes code, runs tests, debugs failures, and iterates until tests pass. It is generative (writes novel code) and agentic (pursues a goal through multi-step action and feedback). The LLM at its core generates text; the agent architecture turns that generation into goal-directed behavior.

**Intersection example (Deep RL + Generative):** Training a language model with RLHF involves deep learning (transformer architecture), reinforcement learning (optimizing for human preference rewards), and results in a generative system (produces text). The model learns to generate outputs that score well according to a learned reward model, combining all three concepts.

**Example at the boundaries (AI but not ML):** A theorem prover that uses logical inference to verify mathematical proofs. It reasons symbolically over formal statements without learning from data in the ML sense. It is AI (performs a cognitive task) but not ML (does not learn from data; uses hand-coded inference rules).

---

## 9. Current Landscape and Trajectories

**Established and stable concepts:** AI, ML, and deep learning are mature categories with stable definitions. The hierarchy (AI > ML > deep learning) is well understood and unlikely to change. Supervised, unsupervised, and reinforcement learning are established paradigms with clear boundaries.

**Evolving concepts:** Generative AI as a category is relatively new and still being defined. The boundaries (what counts as "generative"?) are not always clear. Is a system that retrieves and lightly modifies text generative? The term is stable enough to be useful but may see refinement.

Agentic AI is the most unstable term. It emerged recently, is subject to marketing hype, and lacks a precise consensus definition. The spectrum from "simple tool use" to "fully autonomous agent" is continuous, and where to draw the line is debated. Expect this term to evolve as the capabilities of LLM-based agents mature.

**Areas of active development:** Deep RL is well-established but continues to advance (more sample-efficient algorithms, better exploration strategies, scaling to more complex environments).

Foundation models and their emergent capabilities are an active research frontier. Understanding what these models can and cannot do, how to elicit their capabilities reliably, and how to extend them (with tools, retrieval, chain-of-thought) are open questions.

Agentic systems are a frontier of engineering practice. Architectures for reliable agents, evaluation methodologies, safety techniques, and best practices are rapidly evolving. The pattern of "LLM + tools + loop" is becoming standard, but the details vary widely.

**Hype and shifting definitions:** "AI" remains the most hype-laden term, used in marketing to describe everything from simple rule-based systems to frontier models. The term carries less technical information than it once did.

"AGI" is used with varying definitions, from "human-level general intelligence" to "more capable than current systems." Timelines and definitions are contentious.

"Agentic" risks becoming a buzzword applied to any system with minimal automation. Engineers should insist on precise definitions: what goals, what actions, what autonomy, what feedback loops?

---

## 10. Practical Implications

**Architecture decisions:** The distinctions matter when choosing system architecture. Deciding to use deep learning vs. gradient boosting affects data requirements, compute costs, interpretability, and latency. Deciding to build an agentic system vs. a single-turn API affects reliability, cost (multi-step interactions are expensive), state management, and failure modes. These are not merely labeling exercises; they determine what you build.

**Communication precision:** In technical contexts, precision matters. Saying "we use AI" conveys little information. Saying "we use a gradient-boosted decision tree trained on labeled transaction data" is informative. Saying "we use an LLM-based agent with ReAct-style reasoning and tool access" is more precise than "we use agentic AI." Match terminology to the level of detail your audience needs and can process.

**Evaluation and testing:** Different categories demand different evaluation approaches. ML systems need held-out test sets and appropriate metrics. RL systems need evaluation in diverse environments and measures of robustness. Generative systems need evaluations for quality, coherence, factuality, and safety. Agentic systems need end-to-end task completion metrics, measures of reliability across steps, and safety evaluations that consider extended interaction. Choosing the right evaluation framework depends on understanding what category of system you have.

**Risk and safety considerations:** Agentic systems raise different safety considerations than single-turn systems. An agent that can take actions in the world can cause harm through unintended actions. Generative systems raise concerns about misinformation and harmful content. RL systems can find unexpected solutions that technically maximize reward but violate intent. The category of system informs the risk profile and the mitigations required.

**Cost and resource allocation:** Deep learning is compute-intensive for training and often for inference. Simpler ML methods are cheaper. Agentic systems multiply inference costs (many LLM calls per task). Understanding these distinctions helps with budgeting, scaling decisions, and choosing appropriate approaches for resource-constrained settings.

**Team skills:** Building classical ML systems requires statistical knowledge and feature engineering skills. Building deep learning systems requires neural network architecture expertise and familiarity with training dynamics. Building RL systems requires understanding of exploration, reward shaping, and policy optimization. Building agentic systems requires orchestration skills, understanding of failure modes, and experience with tool integration. Staff appropriately for what you're building.

---

## Synthesizing the Mental Model

The coherent picture is this:

**AI** is the umbrella field concerned with creating systems that perform intelligent tasks.

**ML** is the dominant approach within AI: systems that learn from data rather than being explicitly programmed.

**Deep learning** is the dominant implementation within ML: neural networks with multiple layers learning hierarchical representations.

**Reinforcement learning** is an orthogonal learning paradigm: learning from interaction and reward, applicable with or without deep learning.

**Generative AI** is a capability lens: systems that produce novel content. Currently implemented mostly with deep learning. Orthogonal to the learning paradigm (can be supervised, unsupervised, or RL-trained).

**Agentic AI** is an architectural/behavioral lens: systems that pursue goals through perception, decision, and action. Often built on generative models (LLMs), may incorporate RL, but the defining feature is goal-directed autonomy.

These concepts compose: a system can be deep RL (deep learning + RL), a generative agent (generative + agentic), or all of the above (an LLM-based agent trained with RLHF that generates text while pursuing goals through multi-step actions).

The hierarchy is real (AI > ML > deep learning) but the other distinctions are orthogonal lenses that can be combined. An engineer should be able to place any given system on multiple axes simultaneously: What approach does it use? (ML? Symbolic? Hybrid?) If ML, what architecture? (Deep? Shallow?) What learning paradigm? (Supervised? RL?) What capability? (Discriminative? Generative?) What behavioral pattern? (Reactive? Agentic?)

With this mental model, you can precisely characterize systems, make informed architectural choices, and communicate clearly about what you're building and why.