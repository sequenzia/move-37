---
title: Inside Reasoning Models OpenAI o3 And DeepSeek R1
source: https://labs.adaline.ai/p/inside-reasoning-models-openai-o3?r=lhelk&utm_medium=ios&triedRedirect=true
author:
  - "[[Nilesh Barla]]"
publish_date: 2025-02-17
created: 2025-11-05
description: Understanding the technical advances in both of these models
tags:
  - ML
  - Reasoning
---
### Understanding the technical advances in both of these models

![](https://substackcdn.com/image/fetch/$s_!Zh92!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F28c87302-f26f-49f9-a5d5-2c5b512f4ccd_400x224.png)

OpenAI’s **o3** and DeepSeek’s already-released **DeepSeek R1** are set to redefine AI reasoning. **o3** leverages innovative test-time search to achieve high-performance reasoning, while **DeepSeek R1** has captured attention for its cost‐efficient design, transparent “aha moment,” and ability to tackle math, coding, and logic challenges at a fraction of traditional costs.

In this article, we explore what’s happening inside these next-generation reasoning models by examining:

- **How they work under the hood**
- **Their performance on key reasoning benchmarks**
- **Practical applications and use cases for businesses**
- **Their implications for the future trajectory of AI**

*Note: While details on OpenAI’s o3 are still emerging, I’ll provide as much insight as possible into its design and capabilities*

## What are reasoning models?

Reasoning models in AI are designed to emulate human-like logical thinking through a step-by-step process rather than relying solely on pattern matching. This approach allows the model to generate intermediate reasoning steps, resulting in more transparent and interpretable solutions.

**The human parallel:**

- **Neurological insight:** In the human brain, the prefrontal cortex manages working memory and logical inference.
- **Psychological aspect:** Human reasoning blends intuitive leaps with systematic analysis, enabling us to draw conclusions from information.

**Contrast with traditional LLMs:**  
Older models, such as those following the GPT-3 style, primarily depend on pattern recognition. This can lead to issues like [hallucinations](https://arxiv.org/pdf/2311.05232), which produce plausible but incorrect outputs. In contrast, next-generation models like OpenAI's **o3** and DeepSeek's **DeepSeek R1** integrate advanced techniques to handle logic, math, and complex tasks with greater reliability.

**Why o3 and DeepSeek R1 stand out:**

- **Step-by-step reasoning:** They generate intermediate steps before reaching a final answer, mirroring human problem-solving.
- **Enhanced transparency:** Their approach offers clear, interpretable reasoning, addressing some limitations of older, pattern-based models.

This innovative reasoning process sets a new benchmark in AI development, paving the way for more robust and reliable intelligent systems.

## Key techniques in modern reasoning models

Both **DeepSeek R1** and OpenAI **o3** utilize specialized techniques to enhance their reasoning capabilities. Below are three core mechanisms:

## Chain-of-Thought (CoT)

CoT is a prompting technique where the model is encouraged to generate a sequence of intermediate reasoning steps before reaching the final answer. Instead of jumping straight to an output, the model “thinks out loud” by:

- **Breaking down tasks:** When faced with a complex query, such as a multi-step math problem, the model outputs a series of intermediate steps. Instead of simply providing the solution to an equation, it might outline the calculation process step by step.
- **Enhancing transparency**: Showing these intermediate steps makes the process more transparent and interpretable, making it easier to identify where a mistake might occur.
- **Training on intermediate oOutputs**: During training, models are exposed to examples where the correct answer is accompanied by detailed reasoning, allowing them to learn how to generate coherent and logical thought sequences.

![](https://substackcdn.com/image/fetch/$s_!wxsc!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F603e7c62-0201-42e3-a02e-56fcb0eecc72_1582x804.png)

A comparison between standard prompting and chain-of-thought prompting | Source: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

**Why it matters:** CoT is particularly effective for tasks requiring methodical, sequential logic—such as puzzle-solving and detailed analytical reasoning.

## Test-time Search

Test-time Search is an inference strategy that OpenAI o3 uses to boost reasoning accuracy by dynamically exploring multiple candidate CoTs. Instead of immediately outputting a single answer, o3 generates several distinct reasoning paths and then selects the best one.

![](https://substackcdn.com/image/fetch/$s_!VzNP!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc44b2492-58de-44f8-a0d3-c8dbed84f5bc_1014x1240.png)

Source: François Chollet on X

**Here’s how it works**:

- **Multiple candidate generation**:
	- When faced with a query, o3 generates a diverse set of candidate CoTs, each representing a distinct “program” or step-by-step reasoning pathway to solve the task.
	- This process mimics a human iterating over different drafts of a solution before settling on the best one.
- **Natural language program search**:
	- Instead of relying on a single, linear CoT, o3 searches over a vast space of natural language “programs”—each a candidate reasoning sequence.
	- This search is guided by the model’s deep learning prior, which helps it assess the plausibility of each reasoning path.
- **Dynamic evaluation and selection**:
	- Advanced search techniques, similar in spirit to beam search or even Monte Carlo Tree Search, are employed to evaluate candidate CoTs based on internal consistency, logical coherence, and task alignment.
	- A verifier or evaluator model assesses these candidates, selecting the one with the highest score as the final output. This selection process helps filter out errors or hallucinations and ensures robust decision-making.

**Why it matters:** By exploring multiple reasoning paths, the model reduces errors and hallucinations for enhanced accuracy while dynamically adapting to novel challenges, ensuring reliable performance on complex tasks.

## Mixture-of-Experts (MoE)

MoE is an architectural approach that differs fundamentally from the methods described above. Instead of a single monolithic network, MoE divides the model into multiple specialized sub-networks—each known as an expert. Here’s a detailed breakdown:

- **Specialization of experts**: Each expert is trained to handle specific tasks or reasoning patterns. For instance, one expert might specialize in mathematical reasoning while another excels at language understanding.

**Dynamic routing via a gating mechanism**: A small gating network determines which experts are most relevant for a given input. The gating function computes a relevance score for each expert, and only the most pertinent ones are activated. This process can be mathematically described as follows:

Where,

- x, is the input
- fi(x), is the output from the ith expert
- Softmax(Wgx)i, is the gating weight that determines the contribution of each expert.
- **Efficiency and scalability**: Because only a subset of experts is activated for any particular query, MoE models can be extremely efficient. They offer a high capacity while keeping computational costs in check.

![](https://substackcdn.com/image/fetch/$s_!VAqk!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F94d0a5e4-8e66-440a-9782-68624c054cef_881x425.png)

The Architecture of MoE | Source: Mixture of Experts Explained

**Why it matters:****DeepSeek R1** employs an MoE architecture, which allows it to select the optimal “ **expert** ” sub-model for each task. This results in high efficiency and versatility.

## Training Techniques

In this section, I will break down the training techniques of both models.

### DeepSeek R1: Multi-stage reinforcement learning with GRPO

At its core, DeepSeek R1 employs a systematic 4-phase approach combining supervised learning and reinforcement learning:

**Phase 1: Cold start**  
*Initialization & Formatting Compliance*

- **Base model initialization**:
	- Begins with DeepSeek-V3-Base, a 671B parameter Mixture-of-Experts (MoE) model.
- **Supervised fine-tuning (SFT)**:
	- Applies SFT on a curated dataset of ~1,000 high-quality samples generated from validated reasoning outputs.

**Phase 2: Reasoning-oriented reinforcement learning  
***Group Relative Policy Optimization (GRPO)*

- **RL approach**:
	- Utilizes a rule-based RL variant— [GRPO](https://arxiv.org/pdf/2402.03300) —which samples multiple responses per input.
- **Reward criteria**:
	- Accuracy: Assessed via objective metrics such as code test cases and math correctness.
	- Formatting: Enforces adherence to structured output templates.
	- Language Consistency: Imposes penalties for code-switching between languages.
- **Focus**:
	- Targets coding, math, and logical reasoning tasks with clear, quantifiable correctness standards.

**Phase 3: Rejection sampling + SFT**  
*Data Expansion & Filtering*

- **Sample generation**:
	- Generates 600K reasoning samples using the Phase 2 model.
- **Filtering process:**
	- Samples are screened for correctness (via DeepSeek-V3 validation) and readability (ensuring no mixed languages or overly long paragraphs).
- **Data augmentation**:
	- Combine these samples with 200K general-domain SFT examples (covering writing, translation, etc.).
- **Fine-tuning:**
	- Conducts 2 epochs of SFT to broaden the model’s capabilities beyond reasoning tasks.

**Phase 4: Diverse reinforcement learning**  
*Final RL Optimization*

- **Enhanced reward systems**:
	- Integrates rule-based rewards for structured tasks (e.g., math and code) along with LLM-based reward models tuned to human preferences (helpfulness/harmlessness).
- **Generalization**:
	- Aims to boost performance across 100+ task categories, ensuring versatility and robustness.

![](https://substackcdn.com/image/fetch/$s_!k7QF!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2e0aea39-b21e-4832-a3b7-0385caf09b1e_1227x311.png)

Diagram of how various input is rewarded | Source: DeepSeek-DeepSeek R1 Paper Explained – A New RL LLMs Era in AI?

### OpenAI O3’s training Pipeline: deliberative alignment & reinforcement learning

I should note that most of the information about OpenAI o3 and even OpenAI o1 comes from closing following the people who made it. I did thorough research on the makers of OpenAI o1 and OpenAI o3 through their tweets, interviews, and podcasts to write this section.

![](https://substackcdn.com/image/fetch/$s_!YmFB!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7d622da8-ee34-4851-be77-bea173c90753_1014x1276.png)

Source: Nat McAleese on X

OpenAI o3 builds on the earlier OpenAI o1 model by scaling up reinforcement learning and integrating a novel safety-focused process called [deliberative alignment](https://arxiv.org/pdf/2412.16339) while also incorporating a test-time search during inference to refine its outputs further.

![](https://substackcdn.com/image/fetch/$s_!CKcP!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd026ad8b-c8e5-4fda-bb87-ba33027483ef_1014x1656.png)

Source: Jason Wei on X

Here is the breakdown of the training process:

**Phase 1: base model & pre-training  
***Training using prompt dataset*

- OpenAI o3 begins with a dense transformer pre-trained on vast amounts of text and fine-tuned on datasets containing prompt, CoT, output tuples, laying a solid foundation in language understanding and reasoning.

**Phase 2: Scaling up reinforcement learning  
***Leveraging RL to develop reasoning*

- **Extended CoT generation:**
	- The model generates hundreds or thousands of candidate reasoning paths, breaking down complex tasks into detailed, step-by-step processes.
- **Candidate verification & reinforcement signal:**
	- An evaluator model reviews these candidates for calculation errors and logical mistakes, and only the correct paths are used as targets for further reinforcement learning.
- **Key innovation:**
	- By training on verified reasoning sequences, o3 shifts from merely predicting the next word to reliably forecasting a series of tokens, leading to the correct answer.

**Phase 3: Model safety and human feedback  
***Deliberative alignment for safety & coherence*

- **Self-review mechanism:**
	- The model “thinks over” its CoT before finalizing an answer, checking for errors or unsafe content.
- **Human feedback integration:**
	- Fine-tuning with examples of safe versus unsafe prompts aligns O3’s internal reasoning with human values, ensuring its outputs are both accurate and safe.

**Phase 4: Inference  
***Test-time search*

- **Multiple candidate generation:**
	- At inference, o3 doesn’t immediately commit to a single reasoning path; it generates multiple candidate CoTs.
- **Dynamic evaluation & selection:**
	- Advanced search algorithms (e.g., [beam search](https://www.width.ai/post/what-is-beam-search), [Monte Carlo Tree Search](http://informs-sim.org/wsc16papers/059.pdf)) evaluate these candidates for coherence and correctness, selecting the best one as the final output.
- **Why it matters:**
	- This method reduces errors and hallucinations while enhancing the model’s adaptability to novel challenges, ensuring robust performance on complex tasks.

**Additional info:  
***Cost and compute scaling*

- **High compute demand:**
	- Extensive test-time computation allows o3 to “think” longer and produce higher-quality answers, though at a higher operational cost.
- **OpenAI o3-mini variant:**
	- A smaller version, which relies less on intensive reasoning, is offered at lower prices and faster speeds, balancing cost and performance.

![](https://substackcdn.com/image/fetch/$s_!xCod!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3d742f94-d59f-4a39-a786-c9d991122eb2_1014x1240.png)

Source: François Chollet on X

In my opinion, OpenAI o3 is highly effective because it utilizes CoT with scaled-up RL, which demands more computing power. That’s why it is only available in their deep research at a higher price. The smaller version, like the o3-mini, which doesn’t utilize much CoT and scaled-up RL, is offered at low prices and is faster with less reasoning.

![](https://substackcdn.com/image/fetch/$s_!LU2j!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe29c53f7-3b99-4640-8d64-6afe88a82982_1014x1378.png)

Source: Jason Wei on X

## Comparing OpenAI o3 and DeepSeek R1

In this section, we will closely compare OpenAI o3 and DeepSeek R1 in various features.

## Architectural differences

When comparing OpenAI o3 and DeepSeek R1, there are key differences in how they handle reasoning and parameter usage:

**Reasoning approach:**

- **Test-time search in O3:**
	- o3 employs a dense transformer that uses test-time search to generate and evaluate multiple candidate CoTs internally without revealing them. This test-time search happens during inference.
	- The model “thinks” through a problem by exploring several reasoning paths and then selects the most coherent output, enhancing accuracy and adaptability at the cost of transparency
- **Transparent CoT reasoning in R1:**
	- DeepSeek DeepSeek R1 produces explicit CoT that is visible to users, making its reasoning process transparent and easier to audit for errors or unexpected behavior.

**Parameter usage:**

- **O3’s dense transformer:**
	- Every parameter in O3’s dense transformer is active during processing, ensuring the model captures full context at every step, though this demands substantial computational resources.
- **R1’s MoE framework:**
	- DeepSeek DeepSeek R1 uses an MoE architecture in which a gating mechanism activates only a subset of parameters (“experts”) per input. This increases efficiency by selectively utilizing the most relevant components.

## Models’ Feature Comparison

*Key insight: The architectural choices of these models directly impact their accessibility, cost structure, and potential business applications. DeepSeek DeepSeek R1 's open-source nature and efficient MoE architecture make it particularly attractive for businesses looking to balance performance with operational costs.*

![](https://substackcdn.com/image/fetch/$s_!ZFog!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcfd20988-797b-406c-a756-9efc32780ee0_1240x1855.png)

## How reasoning models differ from traditional LLMs

## Traditional LLMs: Strengths and limitations

Traditional large language models, such as GPT-4, have revolutionized natural language processing with their ability to generate coherent and fluent text. However, their reliance on pattern recognition instead of explicit logical inference comes with notable trade-offs:

- **Strengths:**
	- **Fluency and imitation:** They mimic human language by identifying and reproducing statistical patterns from vast datasets.
	- **Broad knowledge base:** These models, trained on enormous corpora, have exposure to diverse topics and styles, making them versatile for many applications.
	- **Fast and scalable:** Their architecture allows for rapid text generation across various prompts.
- **Limitations:**
	- **Lack of explicit logical inference:** Instead of reasoning step-by-step, traditional LLMs predict the next word based on probability. This means they don’t truly "understand" or logically infer the relationships between concepts.
	- **Difficulty with multi-step tasks:** When tasks require sequential logical reasoning—such as solving complex math problems or navigating ambiguous instructions—these models can produce plausible-sounding but ultimately flawed answers.
	- **Ambiguity handling:** They often struggle with ambiguity or problems that require a structured approach, leading to inconsistencies or errors in their responses.
	- **Risk of hallucination:** Without an internal mechanism for explicit reasoning, traditional LLMs may generate content that appears coherent but can include incorrect or fabricated details.

![](https://substackcdn.com/image/fetch/$s_!XC2n!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7399ed8e-a647-46c2-b3c4-ae8f5b83ebc5_1488x1600.png)

Table showing the leap that o1 (reasoning model) made over GPT-4o (traditional LLM) | Source: Learning to reason with LLMs

## Key advances in reasoning models

Reasoning models have introduced several innovations that overcome the limitations of traditional LLMs. Here are the key advances:

- **Chain-of-Thought (CoT) reasoning:**
	- **Step-by-step problem solving:** Instead of predicting the next word solely based on learned patterns, CoT forces the model to break down complex problems into a series of intermediate reasoning steps.
	- **Transparency and interpretability:** In models like DeepSeek R1, the chain of thought is visible, enabling users to understand how the answer is reached and easily spot errors.
- **Test-time search:**
	- **Internal deliberation:** Models like OpenAI o3 generate hidden chains of thought that are not exposed to the user. This internal process allows the model to “think” through a problem, refine its approach, and self-correct before producing a final answer.
	- **Enhanced accuracy:** The model improves accuracy on multi-step tasks such as complex math problems or code generation by reasoning internally and verifying its calculations or logical steps.
- **Self-verification mechanisms:**
	- **Candidate evaluation:** In O3, multiple candidate solutions are generated, and a verifier model reviews them for errors—identifying miscalculations or logical inconsistencies.
	- **Reinforcement of correct reasoning:** During training, only the best, verified reasoning paths are reinforced, ensuring the model learns to prefer robust and correct solutions.
	- **Deliberative alignment:** This [approach](https://arxiv.org/abs/2412.16339) teaches the model explicit safety specifications and encourages it to reason over these guidelines, resulting in safer and more reliable outputs.

**Real-World examples:**

- **Coding competitions:**
	- OpenAI o3 has demonstrated remarkable performance in competitive coding benchmarks such as Codeforces, achieving an ELO rating of approximately 2727. This significantly improves on traditional LLMs, which often fail to generate syntactically correct and logically coherent code, and on their previous reasoning model, o1.

> ![](https://substackcdn.com/image/fetch/$s_!tEHn!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb461992c-470e-4cb4-ab8d-d0db727b2541_1400x638.png)
> 
> Graph showing the leap of o3 over its predecessor o1 in Software engineering and Competition Code | Source: OpenAI

- **Mathematical problem solving:**
	- On benchmarks like MATH-500 and AIME 2024, reasoning models such as DeepSeek DeepSeek R1 achieve 97.3% and 79.8%, respectively. Traditional models rely on surface-level pattern matching and struggle with multi-step calculations and complex mathematical inference.

![](https://substackcdn.com/image/fetch/$s_!bGI4!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F977f2ecc-7055-49fe-a3a6-15b055df3c00_1600x985.png)

Comparison graph comparing DeepSeek R1, o1, DeepSeek R1 32B, o1-mini, and V3 | Source: DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

- **Scientific reasoning:**
	- On the GPQA Diamond benchmark, designed to test PhD-level science questions, OpenAI o3 scores around 87.7%. This level of performance indicates a robust internal reasoning process that traditional LLMs lack.

![](https://substackcdn.com/image/fetch/$s_!Q5KE!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0ff7fca5-b342-4471-b982-116f92dd2b1e_1334x640.png)

Graph showing the leap of o3 over its predecessor o1 in Competition Math and PhD-level Science | Source: OpenAI

These advances demonstrate that reasoning models can enhance their ability to tackle complex, multi-step problems by incorporating CoT, SR, and self-verification and providing more reliable, interpretable, and safer outputs. This marks a significant leap from traditional LLMs, which primarily rely on pattern recognition and often fall short when faced with ambiguity or extended logical tasks.

## The role of benchmarks in evaluating reasoning models

**AIME (American Invitational Mathematics Examination) 2024 Results:** Measures multi-step mathematical problem-solving and logical deduction. It tests models on complex arithmetic and algebraic problems that require sequential reasoning.

![](https://substackcdn.com/image/fetch/$s_!uBmp!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62bcb2f5-e81d-4605-a042-ca82b6c22d09_476x425.png)

Source: Author

**Codeforces (Competitive Programming)**: A competitive programming platform where AI models (and humans) solve complex algorithmic problems under time constraints, with performance measured by an Elo rating system that indicates a model's coding proficiency.

![](https://substackcdn.com/image/fetch/$s_!lPHb!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F60251898-c789-4ba7-97b9-1a9220f40c4b_479x408.png)

Source: Author

**GPQA Diamond (Graduate-level Q&A):** A benchmark consisting of PhD-level science questions across various disciplines that measures an AI model's ability to reason through and answer graduate-level academic problems.

![](https://substackcdn.com/image/fetch/$s_!Sk_v!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F74cb4063-d72e-453e-9fe5-78c6ba716c0f_474x422.png)

Source: Author

**MATH-500 performance:** Assesses advanced mathematical reasoning through diverse problems, including proofs, equations, and multi-step calculations. It emphasizes accuracy and the model’s ability to follow a logical progression through complex tasks.

![](https://substackcdn.com/image/fetch/$s_!KoTL!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F647e699c-e4b2-45c7-8ac9-3047ecf5b413_468x418.png)

Source: Author

**MMLU (Massive Multitask Language Understanding):** A comprehensive evaluation benchmark that tests AI models across 57 subjects, including mathematics, science, humanities, and professional fields, to assess their broad knowledge and reasoning capabilities.

![](https://substackcdn.com/image/fetch/$s_!Gm6e!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F48bc5257-75a2-46d3-a400-fe60153de1e5_480x419.png)

Source: Author

**SWE-bench verified**: It focuses on real-world software engineering tasks. It evaluates a model’s capability in code generation, debugging, and solving programming challenges, reflecting practical application skills in software development.

![](https://substackcdn.com/image/fetch/$s_!E-FT!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3c0876b5-010a-470f-9b6e-ec73125159dc_467x423.png)

Source: Author

**Key observations**:

1. o3 consistently outperforms all other models across benchmarks
2. o3-mini variants show strong scaling with increased reasoning effort (medium to high)
3. o3-mini-high often matches or exceeds o1-1217's performance
4. Software engineering tasks (SWE-bench) show the largest performance gap between o3 and other models
5. Mathematical reasoning tasks show the highest overall scores across models

## o3 and DeepSeek R1 on ARC-AGI evaluation

[ARC-AGI](https://arcprize.org/) (Abstraction and Reasoning Corpus for Artificial General Intelligence) is a critical benchmark designed to test AI systems' ability to adapt to novel, unseen problems rather than relying on memorization.

![](https://substackcdn.com/image/fetch/$s_!g019!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2ff2b630-9c1c-4f6e-a09d-554a9e1072a2_1500x800.png)

The ARC-AGI dataset consists of puzzle-like input-output pairs in a grid | Source: ARC Prize

Here are the key aspects:

- **Purpose**: To measure an AI system's ability to demonstrate generalization power and reasoning capabilities across unseen tasks
- **Structure**: Consists of visual grid-based tasks where AI must determine transformation rules from input/output examples
- **Datasets**:
	- Semi-Private Eval: 100 private tasks for assessing overfitting
	- Public Eval: 400 public tasks
- **Historical context**: From 2020 to 2024, progress was minimal:
	- GPT-3 scored 0%
	- GPT-4 scored near 0%
	- GPT-4o reached only 5%

![](https://substackcdn.com/image/fetch/$s_!HeNM!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac9f3d32-915e-4e01-92da-ac83b333a039_1444x756.png)

Source: An Analysis of DeepSeek's R1-Zero and R1

![Image](https://substackcdn.com/image/fetch/$s_!mXDr!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9a5d3e5e-ad5b-467e-99b3-a8cdec015f17_799x465.png)

The graph describes that the ‘o’ series performance score will increase as cost per task increases. | Source: ARC Price

**To reiterate some key highlights:**

- **Compute vs cost**: o3 achieves higher accuracy but at a significantly higher computational cost
- **Architectural differences**:
	- o3 focuses on test-time search and sampling
	- DeepSeek R1 emphasizes efficient architecture with MoE
- **Accessibility**:
	- DeepSeek R1 is open-source and more cost-effective
	- o3 is closed-source but shows superior performance
- **Generalization**: Both models demonstrate significant improvements over previous LLMs in handling novel tasks

## Why reasoning models are the future of AI scaling?

## Enhanced capabilities

Reasoning models represent a paradigm shift in AI, as they empower systems with the ability to engage in human-like, multi-step reasoning, leading to smarter decision-making agents. These advanced models are not merely pattern predictors—they are designed to internally deliberate, self-correct, and arrive at well-justified conclusions. Here’s why they stand out:

- Smarter decision-making:
	- **Multi-step reasoning**:
		- By generating detailed CoT, reasoning models can break down complex problems into manageable steps.
		- This enables them to handle ambiguous or multi-faceted tasks that traditional LLMs struggle with.
	- **Self-correction and verification**: Mechanisms like simulated reasoning and self-verification allow these models to check their work and adjust their outputs in real-time, leading to more accurate and reliable decisions.
- Real-world applications:
	- **Healthcare diagnostics**: Reasoning models can analyze patient data, interpret medical literature, and integrate complex clinical guidelines to suggest accurate diagnoses and treatment plans.
	- **Autonomous systems**: The ability to reason through dynamic environments and unforeseen scenarios is crucial for safety and efficiency in robotics and self-driving vehicles.
	- **Scientific research**: They assist researchers by generating hypotheses, interpreting experimental data, and even simulating complex scientific phenomena, thereby accelerating discovery.
	- **Other critical domains**: These models' robust decision-making capabilities also benefit applications in finance, legal reasoning, and personalized education.

These models set a new standard for AI by scaling reasoning capabilities. They improve performance on traditional benchmarks and open the door to applications that require deep understanding and adaptive decision-making, paving the way for AI systems that can truly function as intelligent, autonomous agents.

## Scaling intelligence

Reasoning models are paving the way for a new era of scaling intelligence by combining efficiency with a deeper understanding. Here’s how:

- **Combining efficiency with depth:**
	- **Efficient compute usage:** Techniques like the MoE in DeepSeek DeepSeek R1 enable selective parameter activation, meaning only the most relevant parts of the model are used for each task. This leads to more efficient use of computational resources.
	- **Deep, multi-step reasoning:** Models such as OpenAI o3 employ simulated reasoning and extended CoT to tackle complex problems step by step. This not only enhances accuracy but also allows the model to self-correct and refine its answers before finalizing them.
	- **Self-verification mechanisms:** Both o3 and DeepSeek R1 incorporate internal verification processes. For example, o3 uses a verifier model to check candidate solutions, ensuring that the final output is robust and reliable. This combination of efficiency and deep reasoning is key to scaling intelligence.
- **Pathways for future improvement:**
	- **Extended CoT scaling:** Research is exploring how longer and more detailed CoT can further boost performance, allowing models to solve even more complex problems with multiple layers of reasoning.
	- **Enhanced distillation techniques:** Distillation methods are being refined to transfer advanced reasoning abilities from large models to smaller, more accessible ones without significant loss in performance.
	- **Improved safety and alignment:** Ongoing work in deliberative alignment explicitly teaches models to reason over safety policies, ensuring that they remain safe and aligned with human values as their reasoning depth increases.
	- **Cross-model guidance and representation engineering:** Researchers are investigating how models can leverage insights from one model to improve another (such as via cross-model guidance) and how tweaking internal representations can further enhance reasoning capabilities.
	- **New benchmarks and evaluation metrics:** As reasoning models scale, novel benchmarks (like ARC AGI-Pub) are being developed to challenge and measure their capabilities in more diverse, real-world scenarios. This provides a continuous feedback loop for improvement.

These advances demonstrate that reasoning models are more capable and set a scalable framework for future AI developments. They represent a fundamental shift toward systems that can perform deep, human-like reasoning while operating efficiently—a crucial step toward truly intelligent and versatile AI.

## Challenges and limitations of reasoning models

## Computational costs

While reasoning models like o3 and DeepSeek R1 deliver superior accuracy, their token-intensive processes create critical trade-offs:

![](https://substackcdn.com/image/fetch/$s_!410e!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4128e59a-4894-48e3-8314-eca72f14a8aa_1442x328.png)

Table showing the computational cost of both the models | Source: OpenAI o3-mini vs. DeepSeek R1: Which one to choose?

**Key challenges**:

- **CoT overhead**: Generating reasoning steps can increase token usage by 3–5x compared to direct answers. For example, solving a math problem might require 1,200 tokens instead of 300.
- **Latency vs intelligence**: o3’s high-reasoning mode takes 7.7 seconds for 100K-token outputs, while R1’s open-source design struggles with real-time applications.
- **Energy demands**: Training o3 required 1.2M A100 GPU hours compared to R1’s 2.66M H800 GPU hours, highlighting the carbon footprint of advanced reasoning models.

This cost-reasoning gap forces businesses to choose to prioritize accuracy (o3) for mission-critical tasks or optimize budgets (R1) for high-volume workflows.

## Domain-specific limitations

Despite breakthroughs, reasoning models still face hurdles in niche applications:

![](https://substackcdn.com/image/fetch/$s_!o49h!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55f9bc8f-1359-4489-9029-e77c785906bd_1440x502.png)

![](https://substackcdn.com/image/fetch/$s_!d1su!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa53f5e94-976f-4b44-8798-9d9a2052a4fb_681x620.png)

Anton P. said on X that o3-mini-high reasoned in Chinese | Source: ChatGPT o3-mini-high

![](https://substackcdn.com/image/fetch/$s_!fjbD!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fda70b9f6-c98c-4941-bb38-90080c4ae7bc_588x495.png)

Tweet from Anton P on X about mixing language while reasoning | Source: X

**Critical weaknesses**:

- **The simple query paradox**: Both models treat basic prompts (e.g., “Convert 5km to miles”) as complex problems, wasting resources.
- **Safety vs performance**: R1’s safety RL training reduced Chinese SimpleQA accuracy by 12%, showing alignment challenges.
- **Context fragmentation**: While o3 supports 200K-token windows, multi-turn dialogues often break the logical flow.

## What to expect in the future

The future of the reasoning models will be heavily dependent on Reinforcement Learning.

![](https://substackcdn.com/image/fetch/$s_!eyoB!,w_424,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F48a0dd76-f958-40ac-8433-b1c45f2314ce_1014x2838.png)

Andrej Karpathy on X

AlphaGo from Google Deepmind (formerly known as Deepmind) showed us how RL can achieve human-level intelligence in the game of Go. In March 2016, it defeated Lee Sedol with a 4-1 score.

Now, we are in an intelligence age, and o3 and DeepSeek R1 are again using RL to approach human-like reasoning.

## Conclusion

In this article, we saw that reasoning models like OpenAI's o3 and DeepSeek's DeepSeek R1 are pivotal in AI development. These models don't just process information—they think through problems step-by-step, verify their work, and adapt to novel challenges. For businesses building AI products, this represents both an opportunity and a decision point.

While o3 demonstrates superior performance across benchmarks, particularly in code generation and mathematical reasoning, DeepSeek R1 's open-source nature and cost efficiency make it an attractive alternative for scale-conscious organizations. The choice between them ultimately depends on your specific needs:

- If your application demands the highest possible accuracy and can absorb higher compute costs, o3's architecture may be the better fit
- If you need to balance performance with scalability and want the flexibility of an open-source solution, DeepSeek R1 's MoE approach could be optimal

What's clear is that reasoning capabilities in AI are no longer just research concepts—they're becoming essential features for production systems. As these models continue to evolve, they'll enable increasingly sophisticated applications while becoming more efficient and accessible.

The real question isn't whether to adopt reasoning models but how to strategically integrate them into your AI roadmap. The future of AI isn't just about bigger models—it's about smarter ones.

## References

1. [Chain-of-Thought prompting elicits reasoning in large language models](https://arxiv.org/pdf/2201.11903)
2. [A survey on LLM test-time compute via search: Tasks, LLM profiling, search algorithms, and relevant frameworks](https://arxiv.org/pdf/2501.10069)
3. [https://x.com/fchollet](https://x.com/fchollet)
4. [Mixture of Experts explained](https://huggingface.co/blog/moe)
5. [DeepSeekMath: Pushing the limits of mathematical reasoning in open language models](https://arxiv.org/pdf/2402.03300)
6. [DeepSeek R1 paper explained – A new RL LLMs era in AI?](https://aipapersacademy.com/deepseek-DeepSeek%20R1%20/)
7. [Deliberative alignment: Reasoning enables safer language models](https://arxiv.org/pdf/2412.16339)
8. [https://x.com/\_\_nmca\_\_/status/1870170101091008860](https://x.com/__nmca__/status/1870170101091008860)
9. [https://x.com/\_jasonwei/status/1834278706522849788](https://x.com/_jasonwei/status/1834278706522849788)
10. [What is Beam Search? Explaining the beam search algorithm](https://www.width.ai/post/what-is-beam-search)
11. [Alphago and Monte Carlo tree search: The simulation](http://informs-sim.org/wsc16papers/059.pdf)
12. [https://x.com/fchollet/status/1880379413398974609](https://x.com/fchollet/status/1880379413398974609)
13. [https://x.com/\_jasonwei/status/1870184982007644614](https://x.com/_jasonwei/status/1870184982007644614)
14. [DeepSeek-R1: Incentivizing reasoning capability in LLMs via reinforcement learning](https://arxiv.org/abs/2501.12948)
15. [Explaining OpenAI's o1 reasoning models](https://youtu.be/jrA47yocyV0?si=R4ARxb4ut8K7q8_T)
16. [o3- wow](https://youtu.be/YAgIh4aFawU?si=A8bDiBLDfuLfMmBh)
17. [OpenAI o3 and o3-mini—12 days of OpenAI: day 12](https://www.prompthub.us/blog/deepseek-r-1-model-overview-and-how-it-ranks-against-openais-o1#:~:text=A%20fascinating%20takeaway%20from%20DeepSeek's,limit%20context%20in%20reasoning%20models.)
18. [DeepSeek R-1 model overview and how it ranks against OpenAI's o1](https://www.prompthub.us/blog/deepseek-r-1-model-overview-and-how-it-ranks-against-openais-o1#:~:text=A%20fascinating%20takeaway%20from%20DeepSeek's,limit%20context%20in%20reasoning%20models.)
19. [What is DeepSeek-R1?](https://builtin.com/artificial-intelligence/deepseek-DeepSeek%20R1)
20. [OpenAI o3-mini vs. DeepSeek R1: which one to choose?](https://www.digit.in/features/general/openai-o3-mini-vs-deepseek-DeepSeek%20R1%20-which-one-to-choose.html)
21. [A side by side look at DeepSeek R1 and o3 mini AI architectures](https://mpgone.com/deepseek-DeepSeek%20R1%20-vs-o3-mini-ai-models-comparison-analysis-2025/)
22. [How to prevent reasoning models from overthinking](https://bdtechtalks.substack.com/p/how-to-prevent-reasoning-models-from)
23. [Understanding the capabilities of DeepSeek R1 large language models](https://www.digitalocean.com/community/tutorials/deepseek-DeepSeek%20R1%20-large-language-model-capabilities)