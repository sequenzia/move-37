# **CRAG (Corrective Retrieval-Augmented Generation) in LLM: What It Is and How It Works**

## **Introduction**

Ever wondered why AI sometimes gets its facts wrong? Despite their impressive capabilities, large language models (LLMs) often produce inaccurate content due to their reliance on limited or outdated data. Retrieval-Augmented Generation (RAG) was introduced to mitigate this by integrating external knowledge, but it still struggles when the retrieved information is flawed.

Enter Self-Corrective Retrieval-Augmented Generation (CRAG). CRAG enhances RAG by incorporating a self-correction mechanism that evaluates and refines retrieved knowledge, significantly reducing errors and improving accuracy. In this blog, we will explore the limitations of RAG, introduce the CRAG approach, and discuss its transformative impact on AI content generation across various industries. Whether you’re an AI enthusiast or a business leader, understanding CRAG could be a game-changer for creating reliable AI-generated content.

## **Challenges with traditional RAG**

RAG works by combining two key components: a retriever and a generator. The retriever searches a large corpus of documents to find relevant information based on the input query. These retrieved documents are then fed into the generator, which uses this external knowledge to produce more informed and accurate responses. By leveraging up-to-date and specific information from external sources, RAG aims to overcome the limitations of relying solely on the model’s internal knowledge.

Despite its advantages, RAG is not without its challenges. One of the main issues is retrieval errors, where the retriever selects documents that are irrelevant or incorrect. These errors can lead to the propagation of misinformation in the generated content. Another significant challenge is hallucination, where the AI model generates content that is factually incorrect or misleading, even when based on retrieved documents.

![](https://miro.medium.com/v2/resize:fit:778/1*TQfBimENOy5ZwfpqJSIf4Q.png)

For instance, consider an AI model tasked with answering the question, “Who wrote the screenplay for ‘Death of a Batman’?” If the retriever pulls in a document that inaccurately attributes the screenplay to a different writer, the generator might produce a confidently incorrect response. Similarly, in another scenario, an AI model might be asked, “What is the capital of Kazakhstan?” If the retriever selects an outdated document stating the capital as Almaty (the former capital), the generated answer will be incorrect, as the current capital is Nur-Sultan.

These examples highlight the critical need for accurate and relevant retrieval to ensure the reliability of AI-generated content. The limitations of traditional RAG approaches underscore the importance of advanced methods like CRAG, which aim to enhance the accuracy and robustness of the generation process by incorporating self-correction mechanisms.

### **What is CRAG?**

Self-Corrective Retrieval-Augmented Generation (CRAG) is an advanced framework designed to improve the accuracy and robustness of AI-generated content. Building on the foundation of traditional retrieval-augmented generation (RAG), CRAG introduces a self-correction mechanism to address the limitations of RAG, particularly the issues of retrieval errors and hallucinations.

The purpose of CRAG is to enhance the quality of AI-generated responses by evaluating and refining the retrieved knowledge before using it in the generation process. This is achieved through a series of corrective actions that assess the relevance and reliability of the retrieved documents, filter out irrelevant or inaccurate information, and incorporate additional external knowledge when necessary. By doing so, CRAG significantly reduces the likelihood of errors and ensures that the AI model produces more accurate and trustworthy content.

## Step-by-Step Process of CRAG

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*5WHFLp6wykAoByFhsOxqlg.png)

### Input and Initial Retrieval

The process begins with an input query (X). The retriever component of CRAG searches a predefined knowledge corpus C to find the top K relevant documents D = \{d_1, d_2, …, d_k\} . These documents are selected based on their relevance to the input query, providing a broad range of potential information sources.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*5Z17PkwnmJVRAC1JUisn_w.png)

### Retrieval Evaluator

Once the initial documents are retrieved, the retrieval evaluator assesses the relevance and quality of each document concerning the input query. This evaluator, often a fine-tuned language model, assigns a relevance score to each document. These scores are used to determine the overall quality of the retrieved information.

### Action Trigger

Based on the relevance scores from the retrieval evaluator, the system triggers one of three actions:

• **Correct:** If at least one document has a high relevance score, indicating it is relevant and accurate,.  
• **Incorrect:** If all documents have low relevance scores, indicating they are irrelevant or incorrect,.  
• **Ambiguous:** If the relevance scores are intermediate, indicating uncertainty about the overall quality,.

### Knowledge Refinement (if Correct)

When the documents are deemed correct, a knowledge-refinement process is applied. This involves:

1. **Decomposition:** Breaking down each document into smaller, fine-grained knowledge strips.  
2. **Filtering:** The retrieval evaluator re-assesses each strip, filtering out irrelevant or redundant information.  
3. **Recomposition:** The filtered, high-quality knowledge strips are recomposed to form a coherent and precise knowledge base.

### Web Search (if Incorrect)

If the documents are deemed incorrect, a web search is conducted to retrieve additional relevant information from the internet. This involves:

1. **Query Rewriting:** The input query is rewritten into search-friendly keywords, often using a language model like ChatGPT.  
2. **Web Retrieval:** A search engine API retrieves relevant web pages based on the rewritten query.  
3. **Content Extraction:** The content of these web pages is extracted and refined using the same decomposition, filtering, and recomposition process as in knowledge refinement.

### Combining Knowledge (if Ambiguous)

When the system is uncertain (ambiguous), it combines both internal knowledge (from the initial retrieval) and external knowledge (from the web search). This hybrid approach ensures a broader and more reliable information base.

**1. Internal Knowledge:** Refined from the initial retrieval process.  
**2. External Knowledge:** Gathered and refined from the web search.

### Generation

Finally, the generator component uses the input query X and the optimized knowledge k (derived from the correct, incorrect, or ambiguous actions) to produce the final output Y . This output is now informed by the most relevant and accurate information available, significantly enhancing the reliability and accuracy of the AI-generated content.

## Benefits of CRAG

Self-Corrective Retrieval-Augmented Generation (CRAG) offers significant enhancements over traditional Retrieval-Augmented Generation (RAG). Here are the key benefits:

**Improved Performance:**

CRAG demonstrates superior performance across various datasets and benchmarks, significantly outperforming traditional RAG and Self-RAG models. For example, CRAG showed notable increases in accuracy on tasks like short-form entity generation and long-form biography generation.

**Adaptability and Plug-and-Play Nature:**

CRAG is designed to be adaptable and can be easily integrated into existing RAG-based systems without requiring extensive modifications. This plug-and-play capability allows for seamless enhancements to current AI models, making it a versatile addition to various applications.

**Generalizability Across Tasks:**

CRAG has been tested and proven effective across a range of generation tasks, including short-form entity generation, long-form generation, and closed-set tasks. This versatility underscores its robust capabilities and generalizability across different practical scenarios.

**Enhanced Robustness and Reliability:**

By incorporating a self-corrective mechanism, CRAG significantly improves the reliability of AI-generated content. It reduces the likelihood of errors and hallucinations by ensuring that only the most relevant and accurate information is used in the generation process.

**Efficiency in Knowledge Utilization:**

CRAG employs a decompose-then-recompose algorithm to refine retrieved documents, extracting the most critical knowledge strips while filtering out irrelevant information. This ensures efficient utilization of knowledge and enhances the overall quality of the generated content.

**Integration of Web Search for Broader Knowledge Base:**

In cases where initial retrievals are deemed incorrect, CRAG leverages web search to obtain additional relevant information from the internet. This strategy broadens the scope and diversity of the knowledge base, further enhancing the accuracy of AI-generated responses.

**Flexibility in Replacing Underlying LLM Generators:**

CRAG maintains competitive performance even when the underlying language models (LLMs) are changed. This flexibility ensures that CRAG can be coupled with more advanced LLMs as they become available, without the need for additional instruction tuning.

**Superior Evaluation and Corrective Actions:**

CRAG’s retrieval evaluator effectively assesses the relevance of retrieved documents and triggers appropriate corrective actions (correct, incorrect, and ambiguous) to optimize the retrieval results. This evaluation process significantly contributes to the robustness and reliability of the final output.

Overall, CRAG enhances the robustness, accuracy, and efficiency of AI-generated content by incorporating advanced retrieval and self-correction mechanisms, making it a valuable improvement over traditional RAG methods.

## Key Limitations and challenges

**Detection and Correction of Wrong Knowledge:**

While CRAG aims to improve the RAG framework through corrective mechanisms, detecting and accurately correcting erroneous knowledge still requires further research and development.

**Necessity of Fine-Tuning:**

Fine-tuning a retrieval evaluator is an inevitable part of implementing CRAG, which can add complexity and time to the integration process.

**Potential Bias from Web Searches:**

Web searches can introduce biases due to the varying quality of internet sources. Without careful consideration, this can result in the incorporation of noisy or misleading information into the generated outputs.

**Quality of Internet Sources:**

The variability in the quality of information from internet sources can affect the reliability of the augmented knowledge, posing a challenge for consistent and accurate content generation.

**Need for Stable and Reliable Retrieval Methods:**

Future work is needed to develop more stable and reliable methods for retrieval augmentation to ensure the robustness and accuracy of the system.