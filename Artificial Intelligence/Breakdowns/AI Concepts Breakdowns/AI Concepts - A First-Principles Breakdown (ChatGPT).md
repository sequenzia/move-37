# AI Concepts - A First-Principles Breakdown
## A mental map that actually holds up under pressure

These terms get muddled because they slice the same elephant along different axes.

One axis is **scope** (what kind of “intelligence work” is being done). Another is **how it is achieved** (rules, learning, search, optimization). Another is **system behavior** (does it just produce outputs, or does it pursue goals over time). If you keep those axes separate, the landscape stops being spooky.

To anchor the discussion, it helps to use a definition that is broad enough to include both classic and modern systems. NIST defines an AI system as a machine-based system that, given human-defined objectives, can produce outputs like predictions, recommendations, or decisions that influence environments. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/artificial_intelligence?utm_source=chatgpt.com "artificial intelligence - Glossary | CSRC")) The OECD has a similar “outputs toward objectives” framing in its updated definition of an AI system. ([OECD Legal Instruments](https://legalinstruments.oecd.org/en/instruments/oecd-legal-0449?utm_source=chatgpt.com "Recommendation of the Council on Artificial Intelligence"))

With that anchor, here’s the map.

---

## 1) Taxonomy and hierarchy: what nests, what is orthogonal

Think of this as a “family tree plus overlays”:

```
Artificial Intelligence (AI)  = the umbrella goal: build systems that do intelligent work
|
+-- Non-learning AI (classic / symbolic, often model-based)
|     search, planning, logic, constraint solving, expert systems
|
+-- Machine Learning (ML) = AI systems that improve by adapting from data/experience
      |
      +-- Deep Learning (DL) = ML using multi-layer neural networks for representation learning
      |
      +-- Reinforcement Learning (RL) = ML for sequential decisions via reward feedback
             |
             +-- Deep RL = RL where function approximators are deep nets
```

Now the overlays:

- **Generative AI** is mostly an _output-and-modeling_ lens: systems built around models that can generate synthetic content by learning the structure of data. A legal/operational definition used in the US Executive Order 14110 is “models that emulate the structure and characteristics of input data to generate derived synthetic content” (text, images, audio, video, etc.). ([The White House](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/?utm_source=chatgpt.com "Executive Order on the Safe, Secure, and Trustworthy ..."))  
    Generative AI is often deep learning today (transformers, diffusion models), but it is not logically identical to deep learning.
    
- **Agentic AI** is a _system behavior_ lens: an AI system organized as an agent that can pursue goals via planning, acting, tool use, and feedback loops over time. The “agent” concept itself is older and cleanly defined in classic AI: an agent perceives and acts in an environment. ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS"))  
    Modern “agentic AI” usually means LLM-centered agents that decide actions and call tools, as surveyed in work on LLM-based autonomous agents. ([arXiv](https://arxiv.org/abs/2308.11432?utm_source=chatgpt.com "A Survey on Large Language Model based Autonomous ..."))
    

So: **AI/ML/DL/RL** are mostly about _methods and learning setups_. **Generative** is about _what kind of model/output you’re building_. **Agentic** is about _how the system is arranged to behave over time_.

---

## 2) Defining characteristics: the minimum properties that qualify

### Artificial Intelligence

Minimum: a machine-based system that produces goal-relevant outputs (predictions/recommendations/decisions) that influence an environment, with some degree of autonomy in mapping inputs to outputs. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/artificial_intelligence?utm_source=chatgpt.com "artificial intelligence - Glossary | CSRC"))  
Key distinction: AI is the umbrella. It does not imply learning. A hard-coded planner can be AI.

### Machine Learning

Minimum: the system’s performance at some task improves through adaptation from data/experience rather than being fully specified by explicit rules. NIST’s glossary definition centers on systems that adapt and learn from data to improve accuracy. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/machine_learning?utm_source=chatgpt.com "Machine Learning - Glossary | CSRC"))  
Key distinction: ML is a strategy for building AI behavior by fitting parameters from data.

### Deep Learning

Minimum: a machine learning approach that uses **multiple layers** of learned representations (a hierarchy) and typically trains with gradient-based optimization and backpropagation. The standard characterization is learning a hierarchy of concepts via many-layer neural networks. ([MIT Press](https://mitpress.mit.edu/9780262035613/deep-learning/?utm_source=chatgpt.com "Deep Learning"))  
Key distinction: “Deep” is about **depth of representation**, not “fancier ML”.

### Reinforcement Learning

Minimum: learning a behavior (policy) for sequential decision-making through interaction, using a **reward signal** to define what is good, balancing exploration and exploitation. This is the Sutton and Barto framing. ([Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf?utm_source=chatgpt.com "Reinforcement Learning: An Introduction"))  
Key distinction: RL is not primarily about predicting labels or reconstructing inputs. It is about **choosing actions over time**.

### Generative AI

Minimum: uses a model that can generate novel synthetic outputs by learning the structure of the data distribution. EO 14110’s definition is an explicit “generate derived synthetic content” criterion. ([The White House](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/?utm_source=chatgpt.com "Executive Order on the Safe, Secure, and Trustworthy ..."))  
Under the hood, this often aligns with “generative learning” in the probabilistic sense: modeling data-generating structure (for example modeling (p(x|y)) and (p(y)) rather than only a direct mapping). ([CS229 Machine Learning](https://cs229.stanford.edu/notes-spring2019/cs229-notes2.pdf?utm_source=chatgpt.com "cs229-notes2.pdf"))  
Key distinction: generative is about being able to **sample / produce** plausible new content, not merely score or classify.

### Agentic AI

Minimum (clean, non-marketing version): an AI system organized as an **agent loop**: it maintains a goal, observes state, selects actions, and uses feedback from the environment to continue acting. The agent abstraction itself is: perceive and act in an environment. ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS"))  
Modern agentic AI typically adds: planning over multiple steps, tool use, memory/state tracking, and self-monitoring, which is why LLM-based autonomous agent surveys focus on these components. ([arXiv](https://arxiv.org/abs/2308.11432?utm_source=chatgpt.com "A Survey on Large Language Model based Autonomous ..."))  
Key distinction: agentic is a **systems property** (closed-loop goal pursuit), not a specific model family.

---

## 3) Historical and conceptual origins: why the distinctions exist

**AI** as a named field cohered around the Dartmouth proposal and the 1956 workshop, which explicitly framed “artificial intelligence” as a research program. ([JMC Stanford](https://jmc.stanford.edu/articles/dartmouth/dartmouth.pdf?utm_source=chatgpt.com "Proposal: Dartmouth Summer Research Project on AI")) Early AI leaned heavily on symbolic reasoning, search, and hand-authored knowledge.

**ML** rose as people hit the wall of hand-coding rules for messy reality, and as data and compute made statistical fitting practical. The key conceptual shift was: instead of writing the decision rule, write the learning procedure that fits the rule from data.

**Deep learning** is a revival and scaling of neural networks, catalyzed by effective training methods (backpropagation in the modern form popularized in the 1980s) ([Nature](https://www.nature.com/articles/323533a0?utm_source=chatgpt.com "Learning representations by back-propagating errors")) plus compute and data. The ImageNet breakthrough (AlexNet) is a canonical inflection point showing deep convolutional nets dominating large-scale perception tasks. ([NeurIPS Proceedings](https://proceedings.neurips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf?utm_source=chatgpt.com "ImageNet Classification with Deep Convolutional Neural ..."))

**Reinforcement learning** grew out of a desire to model learning by trial and error (psychology/control inspirations), formalized as reward-driven sequential decision-making. Its modern visibility exploded with “deep RL” successes like AlphaGo, which explicitly combined deep networks with reinforcement learning and self-play. ([Nature](https://www.nature.com/articles/nature16961?utm_source=chatgpt.com "Mastering the game of Go with deep neural networks and ..."))

**Generative AI** as a term is recent, but generative modeling is older. The modern boom is tied to scalable architectures and training setups: transformers for sequence modeling ([arXiv](https://arxiv.org/abs/1706.03762?utm_source=chatgpt.com "Attention Is All You Need")) and diffusion models for image synthesis ([arXiv](https://arxiv.org/abs/2006.11239?utm_source=chatgpt.com "Denoising Diffusion Probabilistic Models")), plus large-scale pretraining. The policy and standards world has started pinning down definitions because the label matters for risk and governance (EO 14110, NIST GenAI profile). ([The White House](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/?utm_source=chatgpt.com "Executive Order on the Safe, Secure, and Trustworthy ..."))

**Agentic AI** is an old idea (agents are foundational in classic AI) ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS")) but a newly hyped product category. What changed is that LLMs make it unusually easy to build systems that translate natural language goals into action plans and tool calls, as explored in approaches like ReAct and in surveys of LLM-based autonomous agents. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))

---

## 4) Mechanism and implementation: what is technically different

Here’s the non-poetic version.

### AI (broadly)

AI mechanisms include:

- **Search and planning**: explicitly explore possible action sequences under a model (A*, MCTS, planners).
    
- **Rules and logic**: infer consequences from symbolic representations.
    
- **Optimization**: solve constrained problems directly.
    

No learning is required. The “intelligence” comes from the algorithm plus the model of the world.

### ML

Mechanism: choose a hypothesis class (a parameterized function), define a loss or objective, then fit parameters from data to reduce that loss. NIST’s definition emphasizes adaptation from data to improve accuracy. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/machine_learning?utm_source=chatgpt.com "Machine Learning - Glossary | CSRC"))

### Deep Learning

Mechanism: the hypothesis class is a deep neural network (many layers). The system learns representations progressively, and training typically uses backprop to push error signals backward and adjust weights to minimize error. ([MIT Press](https://mitpress.mit.edu/9780262035613/deep-learning/?utm_source=chatgpt.com "Deep Learning"))  
What makes it “deep” is not the presence of neurons but the **stacked composition** of learned transformations.

### Generative AI

Mechanism: learn a model that captures enough of the data structure to **generate** new samples.

Concretely, common modern families:

- **Autoregressive models** (many LLMs): model (p(x)) as a product of conditional next-token distributions; transformers are the dominant architecture. ([arXiv](https://arxiv.org/abs/1706.03762?utm_source=chatgpt.com "Attention Is All You Need"))
    
- **Diffusion models**: learn to reverse a noise process to synthesize data, popular in image generation. ([arXiv](https://arxiv.org/abs/2006.11239?utm_source=chatgpt.com "Denoising Diffusion Probabilistic Models"))
    
- **GANs**: train a generator to match the data distribution via an adversarial game against a discriminator. ([arXiv](https://arxiv.org/abs/1406.2661?utm_source=chatgpt.com "Generative Adversarial Networks"))
    

The key technical marker is not “it outputs text” but “it is trained to model data generation and can sample from that model”.

### RL

Mechanism: learn a **policy** (how to act) to maximize cumulative reward over time, using experience from interaction. Exploration vs exploitation is fundamental. ([Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf?utm_source=chatgpt.com "Reinforcement Learning: An Introduction"))  
RL can be model-free (learn value/policy directly) or model-based (learn a dynamics model and plan through it). Deep RL uses deep nets as function approximators.

### Agentic AI

Mechanism: an **agent loop** at runtime:

1. interpret goal
    
2. plan (explicitly or implicitly)
    
3. take an action (often via tools/APIs)
    
4. observe results
    
5. update state/memory and continue
    

ReAct makes this explicit by interleaving reasoning traces and environment actions (like querying a knowledge base) to reduce hallucination and improve task completion in interactive settings. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))  
The important implementation distinction is the presence of a persistent control loop that can trigger external side effects, not just produce a one-shot output.

---

## 5) Overlaps and intersections: how they combine in practice

**Is all deep learning also machine learning?** Yes. Deep learning is explicitly characterized as a form of machine learning. ([MIT Press](https://mitpress.mit.edu/9780262035613/deep-learning/?utm_source=chatgpt.com "Deep Learning"))

**Is all machine learning AI?** Often in modern usage yes, because ML systems meet AI definitions like NIST’s “machine-based system producing decisions/predictions toward objectives,” but AI is strictly broader since symbolic systems can be AI without learning. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/artificial_intelligence?utm_source=chatgpt.com "artificial intelligence - Glossary | CSRC"))

**How does RL relate to agentic AI?** RL is a method for learning how to act. “Agentic” is the system being structured as an agent that acts over time. Many RL systems are literally agents in the classic definition (perceive and act). ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS")) Modern agentic AI products may not use RL at all; they might use an LLM policy plus heuristics. Conversely, RL agents can be highly agentic without being generative.

**Can generative AI be agentic?** Absolutely. A generative model can be the “brain” that writes plans and selects tool calls. ReAct is exactly this kind of overlap: a (generative) language model that reasons and acts via tools in a loop. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))

**Does generative AI use RL?** Sometimes. A central example is RLHF: fine-tuning language models using reinforcement learning from human feedback, as described in the InstructGPT paper. ([NeurIPS Proceedings](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf?utm_source=chatgpt.com "Training language models to follow instructions with ...")) That is a direct generative-plus-RL intersection.

**Are there generative models that are not “Generative AI” in the popular sense?** Yes. A Bayesian generative classifier that models (p(x|y)) is generative learning in the technical sense ([CS229 Machine Learning](https://cs229.stanford.edu/notes-spring2019/cs229-notes2.pdf?utm_source=chatgpt.com "cs229-notes2.pdf")) but nobody would market it as “GenAI” because it is not producing rich synthetic media.

---

## 6) Common conflations and misconceptions (and the clean fixes)

**“AI = ML.”** Fix: ML is one approach inside AI. Symbolic search/planning is still AI. ([NIST Computer Security Resource Center](https://csrc.nist.gov/glossary/term/artificial_intelligence?utm_source=chatgpt.com "artificial intelligence - Glossary | CSRC"))

**“All modern AI is deep learning.”** Fix: deep learning dominates perception and generation, but plenty of production “AI behavior” is still search, optimization, causal rules, or hybrids. Deep learning is a subset of ML. ([MIT Press](https://mitpress.mit.edu/9780262035613/deep-learning/?utm_source=chatgpt.com "Deep Learning"))

**“Generative AI = AGI.”** Fix: generating convincing content is not the same as general competence, groundedness, or robust long-horizon goal pursuit. EO/NIST style definitions for generative AI are explicitly about synthetic content generation, not general intelligence. ([The White House](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/?utm_source=chatgpt.com "Executive Order on the Safe, Secure, and Trustworthy ..."))

**“Agentic = automated.”** Fix: a cron job is automated. Agentic implies goal-directed closed-loop behavior: observe, decide, act, update, repeat. The agent concept is “perceive and act in an environment.” ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS")) Industry usage is currently noisy, which is why credible reporting warns about “agent washing” and the hype cycle. ([Reuters](https://www.reuters.com/business/over-40-agentic-ai-projects-will-be-scrapped-by-2027-gartner-says-2025-06-25/?utm_source=chatgpt.com "Over 40% of agentic AI projects will be scrapped by 2027, Gartner says"))

**“RL = supervised learning with rewards.”** Fix: RL reward is not a label for the correct answer. It is a scalar feedback signal tied to long-term outcomes, and credit assignment across time is the hard part. ([Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf?utm_source=chatgpt.com "Reinforcement Learning: An Introduction"))

---

## 7) Selection criteria and trade-offs: when each framing is actually the right tool

A useful way to decide is to ask what kind of uncertainty you face.

If the world is well-modeled and the uncertainty is mostly combinatorial (“many possible action sequences”), classic AI planning/search can beat ML because you can guarantee constraints and reason about edge cases.

If you have lots of examples but weak mechanistic understanding, ML is your hammer: fit a function to data.

If inputs are high-dimensional and messy (images, audio, raw text) and handcrafted features are failing, deep learning is usually the practical choice because it learns representations.

If you need **new content** (summaries, code drafts, synthetic images, simulations, data augmentation) and you can tolerate probabilistic outputs, generative AI is the right framing. If you need calibrated decisions and auditability, a discriminative model plus rules might be more appropriate.

If success depends on **sequential decisions** with delayed consequences (robot control, bidding, scheduling, game play), RL is the right framing, but it comes with tax: you need an environment (or simulator), careful reward design, and serious safety constraints.

If the task is “do this multi-step thing across tools with partial information” (triage tickets, reconcile invoices, investigate alerts), agentic AI is the right framing, but it comes with a different tax: permissions, sandboxing, tool reliability, state/memory management, and tight observability. Methods like ReAct are popular because they make tool-grounding a first-class mechanism. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))

---

## 8) Concrete examples that separate the categories cleanly

Canonical “pure” examples:

- **AI (non-ML)**: a route planner using A* search, or a constraint solver scheduling crews. This is AI because it makes goal-directed decisions, but it is not ML.
    
- **ML (non-deep)**: logistic regression for spam detection, gradient boosted trees for fraud risk.
    
- **Deep learning**: AlexNet-style deep convolutional nets for image classification, which demonstrated the deep learning leap on ImageNet-scale data. ([NeurIPS Proceedings](https://proceedings.neurips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf?utm_source=chatgpt.com "ImageNet Classification with Deep Convolutional Neural ..."))
    
- **Generative AI**: diffusion models for image synthesis ([arXiv](https://arxiv.org/abs/2006.11239?utm_source=chatgpt.com "Denoising Diffusion Probabilistic Models")) or transformer-based LLMs that generate text via attention mechanisms. ([arXiv](https://arxiv.org/abs/1706.03762?utm_source=chatgpt.com "Attention Is All You Need"))
    
- **RL**: AlphaGo’s combination of policy/value networks with reinforcement learning from self-play. ([Nature](https://www.nature.com/articles/nature16961?utm_source=chatgpt.com "Mastering the game of Go with deep neural networks and ..."))
    
- **Agentic AI**: an LLM-based agent that repeatedly plans and calls tools (search, databases, ticketing systems) to complete a goal, using an agent loop. The “agent” concept is textbook-old; the modern LLM-agent implementations are surveyed widely. ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS"))
    

Intersection examples (where the real world lives):

- **Generative + RL**: RLHF for instruction-following language models (reinforcement learning from human feedback). ([NeurIPS Proceedings](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf?utm_source=chatgpt.com "Training language models to follow instructions with ..."))
    
- **Generative + Agentic**: ReAct-style systems where the model interleaves reasoning text with tool actions to solve tasks in an environment. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))
    
- **Deep + RL + (agent loop)**: AlphaGo is deep RL, and it is agentic in the classic sense (it perceives state and acts), even though it is not “agentic AI” as today’s product buzzword. ([Nature](https://www.nature.com/articles/nature16961?utm_source=chatgpt.com "Mastering the game of Go with deep neural networks and ..."))
    

---

## 9) Current landscape and trajectories: what’s stable, what’s still melting

Stable-ish:

- The **AI ⊃ ML ⊃ DL** hierarchy is not controversial. ([MIT Press](https://mitpress.mit.edu/9780262035613/deep-learning/?utm_source=chatgpt.com "Deep Learning"))
    
- **RL** as reward-driven sequential decision-making is conceptually stable. ([Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf?utm_source=chatgpt.com "Reinforcement Learning: An Introduction"))
    

Evolving fast:

- **Generative AI** is stabilizing as a governance category (EO definitions, NIST GenAI profile) while the technical frontier keeps moving (transformers, diffusion, multimodal). ([The White House](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/?utm_source=chatgpt.com "Executive Order on the Safe, Secure, and Trustworthy ..."))
    
- **Agentic AI** is the messiest boundary right now. Researchers have clear agent abstractions ([AIMA](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf?utm_source=chatgpt.com "2 INTELLIGENT AGENTS")) and a growing technical literature on LLM-based autonomous agents ([arXiv](https://arxiv.org/abs/2308.11432?utm_source=chatgpt.com "A Survey on Large Language Model based Autonomous ...")), while industry reporting highlights both real promise and significant hype, including predictions that many “agentic” projects will be scrapped. ([Reuters](https://www.reuters.com/business/over-40-agentic-ai-projects-will-be-scrapped-by-2027-gartner-says-2025-06-25/?utm_source=chatgpt.com "Over 40% of agentic AI projects will be scrapped by 2027, Gartner says"))
    

---

## 10) Practical implications for engineers: when terminology changes architecture

Terminology matters when it changes what you must build and measure.

If you say **ML**, you are committing to: data pipelines, train/validate/test splits, distribution shift monitoring, and retraining strategy.

If you say **deep learning**, you are implicitly committing to: GPU-centric training/inference, representation learning (less feature engineering, more data and compute), and different failure modes (silent brittleness, adversarial sensitivity).

If you say **generative AI**, you are committing to: probabilistic outputs, prompt and decoding behavior, content safety constraints, provenance concerns, and evaluation that is rarely a single scalar metric. The governance world treats GenAI as risk-distinct enough to warrant a dedicated NIST profile. ([NIST Publications](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf?utm_source=chatgpt.com "Artificial Intelligence Risk Management Framework"))

If you say **RL**, you are committing to: an environment (real or simulated), reward design, exploration control, off-policy vs on-policy trade-offs, and significantly harder debugging because the system is learning from its own behavior. ([Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf?utm_source=chatgpt.com "Reinforcement Learning: An Introduction"))

If you say **agentic**, you are committing to: tool integration, permissions and sandboxing, state/memory design, robust observability, and guardrails around actions with side effects. Techniques like ReAct exist specifically because action-grounding changes failure modes. ([arXiv](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com "ReAct: Synergizing Reasoning and Acting in Language Models"))

When it is just labeling: calling a plain classifier “AI” is mostly marketing unless it affects stakeholder expectations, compliance scope, or system requirements.

A final nerdy rule of thumb:

- Use **AI** when you mean the umbrella behavior and system objective.
    
- Use **ML/DL/RL** when you mean the training paradigm and math.
    
- Use **Generative** when you mean sampling new content and its risks.
    
- Use **Agentic** when you mean a closed-loop system that can take actions over time.
