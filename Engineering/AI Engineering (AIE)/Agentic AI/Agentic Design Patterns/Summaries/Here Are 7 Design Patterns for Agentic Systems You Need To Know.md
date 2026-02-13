---
title: "Here Are 7 Design Patterns for Agentic Systems You Need To Know"
source: "https://medium.com/mongodb/here-are-7-design-patterns-for-agentic-systems-you-need-to-know-d74a4b5835a5"
created: 2025-12-09
description: "Learn 7 practical design patterns for agentic systems that we've used with customers. We'll examine each pattern's workings, when to use it, and use cases."
tags:
---
# Here Are 7 Design Patterns for Agentic Systems You Need To Know
---
[*source*](https://medium.com/mongodb/here-are-7-design-patterns-for-agentic-systems-you-need-to-know-d74a4b5835a5)

[Sitemap](https://medium.com/sitemap/sitemap.xml)## [MongoDB](https://medium.com/mongodb?source=post_page---publication_nav-380d02a087f-d74a4b5835a5---------------------------------------)

[![MongoDB](https://miro.medium.com/v2/resize:fill:76:76/1*K6P17P2QS4ZJqgpVoBW6Og.png)](https://medium.com/mongodb?source=post_page---post_publication_sidebar-380d02a087f-d74a4b5835a5---------------------------------------)

MongoDB empowers innovators to create, transform, and disrupt industries by unleashing the power of software and data

## Explore practical design patterns for agentic AI systems, from controlled flows to multi-agent architectures. Learn when to use each pattern, real-world use cases, and best practices for building LLM-powered applications that balance autonomy with reliability.

> This piece was written by Senior AI Developer Advocate, [Apoorva Joshi](https://www.linkedin.com/in/apoorvajoshi95/)

### Key Takeaways

- ***Agentic systems exist on a spectrum*** *— from controlled workflows to autonomous agents, defined by how much decision-making authority is given to LLMs.*
- ***Start simple, scale smart*** *— Begin with basic patterns and only add complexity with clear evidence of benefit, as autonomy increases costs and debugging difficulty.*
- ***Match pattern to requirements*** *— Choose based on reliability needs, task structure, and failure tolerance rather than chasing the latest innovation.*
- ***Build in guardrails*** *— Set iteration limits, plan for human bottlenecks, and define success metrics before adding complexity.*
- ***Use multi-agent systems sparingly*** *— Reserve for experimental tasks where unpredictable outcomes are acceptable due to high costs and complexity.*

Whenever the term “AI agents” is used in the context of generative AI applications, people tend to imagine systems where large language models (LLMs) autonomously perform complex tasks from start to finish. However, most real-world applications don’t require complete, unchecked LLM autonomy.

[This](https://x.com/AndrewYNg/status/1801295202788983136) tweet from Andrew Ng resonated with me, specifically, where he says:

> “Rather than having to choose whether or not something is an agent in a binary way, I thought, it would be more useful to think of systems as being agent-like to different degrees.”

It helps to take a more holistic approach to autonomy and instead use the term “agentic systems” also to encompass systems that lie somewhere between simply prompting an LLM and fully autonomous AI agents.

Therefore, **we define agentic systems as those that use LLMs to decide the execution flow of an application with varying degrees of autonomy**. This ranges from implementations where LLMs make limited decisions within a structured workflow to those where LLMs independently execute tasks with minimal human intervention. The degree of “agenticity” is defined by how much decision-making authority is delegated to the LLM.

In this article, we will cover seven practical design patterns for agentic systems that we have implemented with our customers. We will examine each pattern's workings, when to use it, and specific use cases.

## 1\. Controlled flows

Controlled flows offer a low-risk method to integrate LLMs into your workflows. In this design pattern, LLMs actively perform tasks such as content generation and analysis within each step of the workflow, but the sequence of steps and the rules for moving between them are fixed by design.

This means that the LLM has the freedom to operate within each step but cannot choose which step comes next in the process. Built-in error handling and retry mechanisms ensure the workflow can recover from individual LLM failures without breaking the entire pipeline.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*C-SBBsd75_zrUx1b.png)

Diagram of the Controlled Flow agentic pattern showing LLMs operating within a structured, sequential workflow with predetermined action steps.

> **NOTE:** Throughout this blog, multiple LLM calls in any diagram can represent calls to a single LLM with different prompts or calls to different LLMs.

### When to use

This pattern is ideal in scenarios where the task can be decomposed into a well-defined sequence of subtasks, some of which can be reliably handled by LLMs. The main goal here is to retain the system’s ability to produce reliable and/or deterministic outcomes despite the usage of LLMs.

### Use cases

- Content review: Use LLMs to partially automate content reviews. Correct punctuation and grammatical errors, verify content against style guides, fact-check, and then forward the document for human technical review.
- Natural language to query: Use LLMs as part of a sequential self-querying workflow to identify the query parameters, such as data sources and query filters, and synthesize the final answer.

## 2\. LLM as a router

In this design pattern, queries are routed among a set number of specialized workflows based on an LLM’s categorization of the input. Think of this as a smart switch that looks at incoming information and decides, “Where should this go next?” These specialized workflows may involve the same LLMs with different prompts; a combination of small and large LLMs; domain-specific, fine-tuned models; or microservices and APIs.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*x1nv3S85vc_CxWq9.png)

Diagram showing the LLM Router pattern where a single LLM categorizes inputs and routes them to different specialized workflows based on request type and complexity.

### When to use

This pattern works well when incoming requests span diverse topics and complexity levels, provided they can be reliably categorized based on their content. The main goal is to ensure accurate responses despite the broad scope of the application’s inputs.

### Use cases

- Customer service: Based on the nature of the request, route customer service requests to downstream processes for different departments.
- Resource-efficient routing: Route simple questions to smaller and/or cheaper LLMs and complex questions to reasoning models.

## 3\. Parallelization

In this design pattern, several LLMs work simultaneously on the same task or subtasks of a complex task, and their output is aggregated by another LLM or using some custom logic.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*9viLBql7FVaqEZgR.png)

Diagram of the Parallelization pattern showing multiple LLMs processing input concurrently, with results aggregated to produce the final output for improved speed and reliability.

### When to use

This pattern is useful for handling tasks that can be split into independent subtasks. Running these subtasks in parallel offers two key benefits: reduced overall latency and improved focus, as each LLM can concentrate on solving specific parts of the problem. In some cases, having multiple LLMs attempt the same task and comparing or combining their results can also improve reliability.

### Use cases

- LLM-as-a-judge: A common technique for evaluating LLM responses is using strong LLMs themselves. Using the parallelization design pattern, you can have multiple LLMs or a single LLM with different prompts simultaneously evaluating different aspects of the response.
- Code generation: Given a prompt, use different LLMs to generate code. Then, execute each of the code snippets, use an LLM to analyze their efficiency, and return the most efficient one.

## 4\. Reflect and critique

In this design pattern, one LLM (the generator) generates a response while a second LLM (the evaluator) reflects on it and provides critique or feedback. This process continues in a loop until the evaluator determines that the response is acceptable. Implement a maximum iteration limit (typically 3–5 cycles) to prevent infinite loops and control costs, with fallback logic for when consensus isn’t reached.

### When to use

This pattern is effective for tasks where iterative refinement of LLM responses based on human-like feedback can yield more accurate, reliable, or cohesive results. Since LLMs are used as evaluators, the evaluation criteria should be clearly defined so that the LLM can effectively reason through them and provide human-like feedback.

### Use cases

- Report generation: Have the evaluator LLM check the generated report for adherence to style guides, inclusion of specific details, diagrams, and analyses, and recommendations for improvement.
- Code refinement: Given a prompt, the generator LLM writes code while the evaluator LLM acts as a code reviewer, suggesting ways to optimize the code.

## 5\. Human in the loop

This design pattern incorporates human input into an otherwise automated LLM-based pipeline. This enables LLMs to seek clarification and further details during multi-turn conversations while allowing humans to review, validate, edit, or override LLM outputs at critical points in the pipeline. This can significantly improve the application’s reliability, especially for sensitive tasks.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*QMGzt6pS2izjCoiu.png)

Diagram of the Human in the Loop pattern showing LLM processing with mandatory human approval gates, enabling human oversight and multi-turn conversations for improved reliability and accountability.

### When to use

This pattern is particularly useful in scenarios where complete LLM-based automation is either not feasible due to the system’s fundamental requirements or undesirable due to the potential consequences of a bad outcome. Human input for clarifications and follow-ups, however, can benefit all LLM-based workflows since natural language can be ambiguous.

### Use cases

- Computer use: This technique uses LLMs to automate web-based tasks, but certain authentication steps (logins, 2FA, CAPTCHAs) inherently require human interaction and cannot be automated.
- Health insurance claims processing: Use LLMs to analyze claims and provide detailed reasoning for approval or denial recommendations. However, human adjusters make final determinations after reviewing the analysis.

## 6\. Agents

People typically refer to this design pattern when they say “AI agents.” The main difference between agents and the design patterns mentioned earlier is that agents use LLMs to determine the sequence of steps required to complete a particular task. They do this by taking actions with the help of tools and reasoning through the results of their previous actions to inform their next action. This makes agents extremely flexible and capable of handling a wide range of complex tasks, provided they have access to the right tools.

The diagram below shows a single-agent architecture, which consists of just one LLM with access to tools.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*io1bBzSrGI3hWq4x.png)

Diagram of the Single Agent pattern showing an LLM with tool access that iteratively takes actions, analyzes results, and determines next steps until task completion through autonomous reasoning.

### When to use

AI Agents are ideal for tasks that don’t necessarily have a structured workflow, have a high latency tolerance, and where non-deterministic outputs are acceptable.

### Use cases

- Adaptive learning: Use agents to analyze students’ learning patterns and performance to decide which topics to focus on and adjust difficulty levels.
- Building software apps: Given a prompt, agents can iteratively generate, test, debug, and refine code to create fully functional software apps, including frontend, backend, database integrations, and authentication.

### NOTE: You can combine certain aspects of other design patterns, such as human-in-the-loop and reflect-and-critique, with AI agents to make them more reliable.

## 7\. Multi-agent

This design pattern is the ultimate evolution of AI agents, where multiple agents work together to accomplish complex tasks. There are several ways to architect these systems depending on the needs of your application:

**Supervisor**: A single agent (supervisor) interfaces with a group of agents to determine the next course of action.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*6PlbijrNXCJMhs5x.png)

Diagram of the Multi-Agent Supervisor pattern showing a central supervisor agent that coordinates and delegates work among multiple specialized agents in a hierarchical structure

**Network**: Each agent can communicate with every other agent and decide which one to call next or end the execution.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*On7hHXeysjK5TIA8.png)

Diagram of the Multi-Agent Network pattern showing agents communicating directly with each other in a decentralized structure, where any agent can coordinate with others or terminate the process independently.

**Custom**: In this custom setup, you decide which agents can interact with each other and how the control flows between them.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/0*OUh3xnP91HCDcm92.png)

Diagram of the Multi-Agent Custom pattern showing a developer-defined network where specific agent interactions and control flows are customized based on application requirements rather than following standard hierarchical or fully networked approaches.

### When to use

Multi-agent architectures can push the limits of LLM autonomy to explore open-ended, novel, or experimental tasks, the outcomes of which are hard to predict. For practical, real-world use cases, start with simpler design patterns, and if you must, use multi-agent architectures only for tasks where unpredictable outcomes are acceptable.

Bear in mind that fully autonomous multi-agent workflows mean higher costs, latency, and a system that is hard to debug, so use them with caution. Debugging multi-agent failures often requires analyzing 10–50+ LLM calls across multiple agents, making troubleshooting exponentially more complex than single-agent systems.

### Use cases

- Scientific discovery: A team of AI agents collaborates to generate and test novel hypotheses in complex domains, with different agents specialized in literature review, experimental design, testing, and validation.
- Multimedia storytelling: AI Agents with different artistic specialties work together to create dynamic storylines, characters, visuals, and music scores to explore new forms of interactive or generative storytelling.

## Conclusion

In this article, we covered 7 agentic design patterns ranging from tightly controlled systems to highly autonomous ones that push the boundaries of what’s possible with LLMs.

While new design patterns are emerging weekly, chasing the latest innovation isn’t always the best strategy. Instead, focus on your specific needs and technical requirements. Start with the simplest architecture that could work, carefully evaluate its performance, and add additional components only if there is clear evidence that they are needed.

New to building AI agents?

Visit our [AI Learning Hub](https://www.mongodb.com/resources/use-cases/artificial-intelligence/?utm_campaign=devrel&utm_source=third-party-content&utm_medium=cta&utm_content=7+Practical+Design%C2%A0Patterns&utm_term=apoorva.joshi) and [Generative AI Showcase GitHub repo](https://github.com/mongodb-developer/GenAI-Showcase/tree/main/notebooks/agents) for an extensive list of content and examples to get started.

What agentic design patterns have worked well for you?

Please share them with us in our [Generative AI community forums.](https://www.mongodb.com/community/forums/c/generative-ai/162/?utm_campaign=devrel&utm_source=third-party-content&utm_medium=cta&utm_content=7+Practical+Design%C2%A0Patterns&utm_term=apoorva.joshi)

## FAQs

### 1\. How do agentic AI systems differ from AI-powered agents?

In the generative AI era, AI agents represent systems where LLMs autonomously perform complex tasks from start to finish. Agentic AI systems, however, represent a more holistic approach to LLM autonomy by encompassing systems that lie somewhere between simply prompting an LLM and fully autonomous AI agents.

These systems range from implementations where LLMs make limited decisions within a structured workflow to those where LLMs independently execute tasks with minimal human intervention. The degree of “agenticity” is defined by how much decision-making authority is delegated to the LLM.

### 2\. What are some common design patterns for agentic systems?

Some common design patterns for agentic systems are as follows:

- Controlled flows
- LLM as a router
- Parallelization
- Reflect and critique
- Human in the loop
- Agents
- Multi-agent

### 3\. How do I choose the right agentic design patterns for my AI application?

The “right” design pattern depends on your application's core requirements. Some parameters to consider are the reliability of responses, the structuredness of the workflow, the complexity of the tasks to be performed, and the consequences of bad outcomes.

### 4\. What are some of the best practices for building agentic systems?

Start with the simplest architecture that could work, carefully evaluate its performance, and add additional components only if there is clear evidence that they are needed.

[![MongoDB](https://miro.medium.com/v2/resize:fill:96:96/1*K6P17P2QS4ZJqgpVoBW6Og.png)](https://medium.com/mongodb?source=post_page---post_publication_info--d74a4b5835a5---------------------------------------)

[![MongoDB](https://miro.medium.com/v2/resize:fill:128:128/1*K6P17P2QS4ZJqgpVoBW6Og.png)](https://medium.com/mongodb?source=post_page---post_publication_info--d74a4b5835a5---------------------------------------)

[Last published Nov 20, 2025](https://medium.com/mongodb/reciprocal-rank-fusion-and-relative-score-fusion-classic-hybrid-search-techniques-3bf91008b81d?source=post_page---post_publication_info--d74a4b5835a5---------------------------------------)

MongoDB empowers innovators to create, transform, and disrupt industries by unleashing the power of software and data

MongoDB unleashes the power of software and data for innovators everywhere.

## More from MongoDB and MongoDB

## Recommended from Medium

[

See more recommendations

](https://medium.com/?source=post_page---read_next_recirc--d74a4b5835a5---------------------------------------)