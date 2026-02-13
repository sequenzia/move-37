# In-Context Learning in Large Language Models

In-context learning is the trick that makes large language models (LLMs) feel like they are "learning on the fly" from the conversation, even though their weights are frozen.

This document walks through the concept from the intuitive idea to mechanistic theories and practical usage.

---

## 1. Intuitive Picture

Classic setup:

> **Prompt**  
> "Classify the sentiment.  
> Review: \"I loved this movie!\" → Positive  
> Review: \"This was terrible.\" → Negative  
> Review: \"The acting was great but the plot was slow.\" →"

The model has never been explicitly fine tuned on your exact examples, yet it often continues with:

> "Mixed" or "Neutral"

What happened?

- The example pairs inside the prompt are **training data in miniature**.  
- The final line is a **test query**.  
- The model uses the examples to infer the mapping "Review → Sentiment" inside the forward pass, without changing its parameters.

This ability to adapt to a task from examples or instructions in the prompt, without gradient updates, is what people call **in-context learning (ICL)**.

In short:

> The prompt itself acts like a tiny dataset that the model learns from inside a single forward pass.

---

## 2. More Precise Definition

Let:

- **θ** be the fixed parameters of the LLM after pretraining.
- **C** be the context (instruction plus few examples).
- **x** be a new input, and **y** the desired output.

The model implements a distribution:

> pθ(y | x, C)

- In **fine tuning**, you change θ.  
- In **in-context learning**, θ stays fixed. Only C changes, but the effective behavior on x can shift a lot when you swap in new demonstrations.

So:

> **In-context learning**: The model behaves as if it has learned a new task, purely as a function of the tokens you put in the context window.

There is no hidden gradient step being run on your prompt. The pretraining has already shaped the network so that its raw forward pass implements something like a learning algorithm over the tokens.

---

## 3. Prompting Flavors That Are All ICL

These all sit under the umbrella of in-context learning:

### 3.1 Zero-shot

You give only an instruction, no examples.

- Example: "Translate this English sentence to French: ..."

The model uses its pretraining plus the task description in-context.

### 3.2 One-shot

You provide one demonstration.

```text
Translate English to French.
English: "Good morning"  
French: "Bonjour"

English: "How are you?"  
French:
```

The single example acts as a template.

### 3.3 Few-shot

You provide several demonstrations.

```text
Review: "I loved this movie!" → Positive  
Review: "This was terrible." → Negative  
Review: "The music was good but the story was weak." → Mixed  
Review: "Amazing performances." →
```

The model infers the pattern from the examples and applies it to the last line.

### 3.4 Chain-of-thought prompting

You include worked-out reasoning traces:

```text
Q: 17 + 25 = ?  
A: 17 + 20 = 37, and 37 + 5 = 42, so the answer is 42.

Q: 38 + 47 = ?  
A:
```

The model learns the "style of reasoning" from the examples and imitates it.

### 3.5 Instruction prompting

You give meta language about how to behave:

> "You are a careful math tutor. For each problem, show your reasoning step by step, then give a final answer on a separate line."

All of these are ICL: the model conditions on a task description and examples, and adapts behavior without changing its weights.

---

## 4. How Does It Work Inside a Transformer?

Mechanistically, there are a few big ideas.

### 4.1 Sequence as a Mini Dataset

Think of the prompt as:

> (x₁, y₁), (x₂, y₂), …, (xₖ, yₖ), x\*

where x\* is the query you care about.

During pretraining, the model sees many such sequences that implicitly look like:

- Input examples followed by outputs  
- Question plus answer  
- Table row examples plus another incomplete row  

Because it is trained to predict the next token, it must implicitly learn patterns like:

> "Given a collection of pairs (x, y), figure out the rule and apply it to the new x\*."

That is **meta learning**: learning to learn.

### 4.2 Transformers Implementing Learning Algorithms

On toy tasks like linear regression, small attention-only Transformers show something striking:

- Train a small Transformer on sequences of (x, y) pairs.
- After training, its forward pass on a sequence of examples plus a query behaves like performing linear regression in context.

Roughly:

- Attention heads can encode which example is similar to which query (via keys and queries).  
- Value vectors can encode labels or parameters.  
- The attention pattern plus linear layers effectively compute something like "fit a simple model to these points, then evaluate it."

So the **forward pass** of the Transformer can act like a tiny learned optimizer operating on the example tokens.

For real LLMs and complex tasks, it is not literally linear regression, but the same idea applies: layers implement learned algorithms that infer patterns over the context.

### 4.3 Meta Learning View

Another lens: pretraining on massive corpora with many different implicit tasks trains the model to be a **general in-context learner**.

- Each training sequence might contain a self-contained "micro task."
- The model is rewarded when it infers the right mapping from earlier tokens to later tokens for each micro task.
- Over time, it internalizes a kind of generic learning algorithm:

> "Given instructions plus examples in the prompt, infer the procedure that maps inputs to outputs."

In this view, an LLM is a neural network whose forward pass implements a learned learning procedure that operates over the prompt.

---

## 5. ICL vs Other Forms of Learning

It helps to contrast in-context learning with nearby ideas.

### 5.1 ICL vs Fine Tuning

**Fine tuning**

- You update θ on a labeled dataset using gradient descent.
- Adaptation persists across future prompts.
- Good for broad, stable behavior changes.

**In-context learning**

- θ is fixed.
- Only the context changes.
- Adaptation lasts exactly as long as the examples are in the context window.

In practice, people often combine them:

- Fine tune a model so it is better at using in-context examples for a certain domain.
- Then rely on ICL at inference to specialize to specific sub tasks, label sets, or users.

### 5.2 ICL vs Retrieval Augmented Generation (RAG)

RAG fetches relevant documents or snippets and sticks them into the prompt.

- Retrieval selects what context the model sees.
- The LLM still uses in-context learning on that retrieved text to answer questions.

You can also use retrieval to choose few-shot demonstrations that will yield good in-context learning performance.

### 5.3 ICL vs External "Memory" Stores

People sometimes distinguish:

- **Parametric memory**: information stored in the model weights.
- **Non parametric memory**: external stores, databases, logs, vector search, and so on.

In-context learning sits in an interesting middle:

- It uses **parametric machinery** (the fixed weights)  
- But operates on **non parametric content** (the arbitrary tokens in the context window).

The context behaves like a temporary working memory that the model is very good at learning from, but which disappears when the context is cleared.

---

## 6. Practical Perspective: How To Use ICL Well

This is where prompt engineering comes in. You are effectively programming the in-context learner.

Things that matter a lot in practice:

1. **Clear task description**  
   State the task explicitly: classification, extraction, translation, summarization, reasoning, etc.

2. **Consistent formatting**  
   Use the same schema for examples and the query.  
   For example:

   ```text
   Input: ...  
   Label: ...

   Input: ...  
   Label: ...
   ```

3. **Good demonstrations**  
   - Use representative examples that match the real distribution of queries.
   - Include a couple of edge cases if they are important.
   - Avoid mixing multiple different tasks in a single prompt unless necessary.

4. **Unambiguous labels and outputs**  
   - Prefer clear labels like `POSITIVE` and `NEGATIVE` instead of vague wording.
   - If you want JSON, show an example JSON structure and stick to it.

5. **Ordering and diversity of examples**  
   - The order of few-shot examples can change performance.
   - A mix of diverse examples can help the model infer more robust patterns, but too much diversity can confuse it.

From a user's perspective, "prompt engineering skill" is really "skill at constructing good tiny training sets in text."

---

## 7. Limitations, Quirks, and Failure Modes

ICL is powerful but also quirky.

### 7.1 Context Length Limits

- The model only sees a finite number of tokens.
- Older parts of very long prompts may be partially "forgotten" or downweighted depending on architecture and attention tricks.

### 7.2 Order Sensitivity

- Changing the order of few-shot examples can significantly affect accuracy.
- The model does not necessarily treat the set of examples symmetrically. Position in the sequence matters.

### 7.3 Spurious Pattern Following

Because the learning algorithm is implicit, the model may latch on to irrelevant correlations in the prompt, such as:

- Formatting quirks
- Punctuation
- The sequence in which classes appear

So you can get weird behavior if your examples contain patterns you did not intend.

### 7.4 Calibration Issues

- If the few-shot examples are strongly imbalanced (for example, mostly "Positive"), the model can become biased toward that label.
- Wording of the labels themselves can also skew outputs.

### 7.5 Unreliable Explanations

- Chain-of-thought prompting can improve accuracy, but the generated reasoning is not guaranteed to reflect the true internal computation.
- The "explanation" is itself text generated by the same model, not a direct peek into its inner workings.

---

## 8. Current Research Directions

A few active research threads around in-context learning:

### 8.1 Mechanistic Interpretability of ICL

- Tracing which attention heads and neurons carry information about examples and queries.
- Building circuit-level explanations for how particular tasks are implemented in-context.

### 8.2 Toy Models and Analytic Results

- Studying tiny attention-only Transformers on synthetic tasks like linear regression.
- Showing when and how these models implement algorithms similar to gradient descent or Bayesian updating inside the forward pass.

These toy models are small enough that we can often prove things mathematically or fully inspect the learned weights.

### 8.3 Meta In-Context Learning

- Training models specifically to become better in-context learners over a distribution of tasks.
- Optimizing not just for next-token prediction, but for how well the model adapts via its context.

### 8.4 Beyond Text: Multimodal ICL

- Vision-language models that perform in-context learning over both text and images.
- Examples: showing image-question-answer triples and then asking the model to answer a new question about a new image in the same style.

---

## 9. Summary

In-context learning is:

- The ability of an LLM to infer a task from instructions and examples inside the prompt.  
- A form of "learning in the forward pass" that does not modify weights.  
- Likely implemented by meta-learned algorithms encoded in the Transformer architecture that operate over the sequence.

Practically, it is what makes prompt design so powerful. Every time you craft a careful instruction with a couple of examples, you are writing a tiny dataset and feeding it to a general-purpose learner that lives inside the model. The better that dataset, the smarter the apparent behavior you get back.
