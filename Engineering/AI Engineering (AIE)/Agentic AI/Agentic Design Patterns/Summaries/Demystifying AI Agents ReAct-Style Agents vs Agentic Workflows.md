---
title: "Demystifying AI Agents: ReAct-Style Agents vs Agentic Workflows"
source: "https://medium.com/@DanGiannone/demystifying-ai-agents-react-style-agents-vs-agentic-workflows-cedca7e26471"
created: 2025-12-09
description: "Demystifying Agents: ReAct-Style Agents vs “Agentic Workflows” Introduction As the excitement for “AI Agents” has grown to a fever-pitch over the last few months and companies rush to roll …"
tags:
---
# Demystifying AI Agents: ReAct-Style Agents vs Agentic Workflows
---
[*source*](https://medium.com/@DanGiannone/demystifying-ai-agents-react-style-agents-vs-agentic-workflows-cedca7e26471)

[Sitemap](https://medium.com/sitemap/sitemap.xml)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*ihNFoP__mBuykdt0UzVxNA.jpeg)

## Introduction

As the excitement for “AI Agents” has grown to a fever-pitch over the last few months and companies rush to roll out their own agents, I have started to notice the industry coalesce around a particular agent architecture as the “default”. In this article I will make the case that this default architecture — while powerful in certain contexts — should not necessarily be the default, and offer my opinion on how to approach agentic system design in a more thoughtful manner.

## Simple ReAct Agents & the “Generalist” Approach

The pattern that most of the industry is coalescing around is what I call the “Simple ReAct Agent”. Based on the [ReAct pattern](https://arxiv.org/pdf/2210.03629) (Reason->Act), it is essentially a LLM running in a loop that has access to some number of “tools”. A tool is an abstraction in the same way the term “agent” is. It is just a piece of code that does something (often connects to some external system).

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*kvQVlT9Wi3TX-hBDHA4DIQ.png)

Standard ReAct loop

The LLM will look at the user’s input, determine what tool to call, call the tool, evaluate the output, and repeat in a loop until it (hopefully) reaches the goal.

When the term “agent” is used these days, this is what is implied most of the time. The thought process is always “give the LLM tools and let it figure out how to solve the problem”. I call this thought process of agent design the “Generalist” approach. The majority of no-code/low-code platforms today use this pattern. Even many of the leading-edge pro-code agent frameworks such as CrewAI & AutoGen define their agents in this way. These multi-agent frameworks allow you to create some very powerful systems that can solve a wide range of problems.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*GBej4DtrjxiIpt-o4PPVJg.png)

Example of a common pattern in multi-agent systems. The “Planner” agent will create a plan and orchestrate other agents to solve the problem step-by-step.

So what is the problem with the “generalist” approach?

I’ve been building agents for about 2 years now. I’ve experimented with all sorts of different approaches and frameworks. The fundamental reality is this: **for a given task/problem, there is almost always a “best” way to solve the problem.**

## Agentic Workflows

Imagine a new coworker is hired onto your team and you are tasked with getting them up to speed. Their first assignment is helping to put together the monthly financials report to send to the CFO. Imagine two different ways to provide them guidance and what the result would be in each scenario:

1. Here’s access to the database, some scripts/macros, and here’s what the final report looks like. Good luck!
2. Here’s the documented steps to generate the report:
![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*1LF1LJEVry-Wlq32Qtd-eA.png)

In scenario #1, maybe your new coworker ends up figuring it out, but more likely than not they are going to not be able to do it or at minimum will make a mistake. It is also going to take them 10x as long as if you were to just go with scenario #2 and provide them the step-by-step process.

This is the reality for most business processes that organizations are looking to automate with agents. They follow a pre-defined set of steps. Each individual step may require a good bit of advanced reasoning (such as discerning insights from numerous data sources), but there is ultimately a “correct” way to solve the problem.

Take another theoretical example:

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*_6_35PkEYNFmygZNWltuNA.png)

Let’s say we want to build an agent to automate this process. If we know this should always be the process, why would we give the agent the ability to go down a wrong path (say, going from Step B to Step F) and not just hard-wire the agent to always follow this workflow.

This example illustrates the distinction between the two primary schools of thought for AI Agent design: emergent problem solving (ReAct-style/Generalist Approach) and explicit workflow engineering, also known as “ **Agentic Workflows** ”.

It’s important to think about the back story of each of these approaches and what they are trying to solve in order to understand which to use. ReAct came from a research paper, and many of the generalist multi-agent approaches (MagenticOne, AutoGen) are also coming out of the research world. It’s important to understand that researchers are trying to push the boundaries of what is possible, and create multi-agent systems that are capable of solving any problem. This work is no doubt cutting edge, and I ultimately believe the future will belong to the generalist approach.

However, most organizations are not trying to build AGI. They are trying to solve specific business problems with well-defined workflows. This is where **agentic workflows** shine.

LangGraph was the first framework to embrace this school of thought. They realized that in the generalist approach, the system would often end up going off the rails. The LangGraph approach emphasizes pre-defined steps, control, and guardrails to maximize achieving the goal for a given use-case. Let’s look at some example flows:

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*d5EZvGq-_NO405c5tj0daQ.jpeg)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*h3NnRwTUF3bqVEQJEgAWiw.png)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*3TIlL07hadhmOE0mG5iB7g.png)

The ability to constraint the system to always follow a set of pre-defined pathways and guardrails is key in a large portion of modern agent use-cases. If you can articulate how a person would solve the problem step-by-step, you will almost always get a better, more reliable result if you build your process that way.

I often opt for a combination of LangGraph and pure python in many of the agents I build. The notion that “you should always use frameworks for everything” is another damaging trend that has unfortunately become the norm (a topic for another day). For now, I will just say that good old-fashioned, clever programming can go a long way to improve your system in ways that the pre-defined frameworks won’t be able to help with. Let’s look at an example.

[Here](https://github.com/DanGiannone1/Agentic_RAG) is an “Agentic RAG” implementation I put together for a client recently.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*qOqZhZXQGT8jIjtXkZCodQ.png)

Agentic RAG via LangGraph & Pure Python

As opposed to standard one-shot RAG, agentic RAG takes multiple attempts at finding the best documents to answer the user’s query. There are a number of agentic RAG implementations out there that use a ReAct loop with a single LLM call to iteratively call the search tool with a different search query. While that approach will certainly work, it is not the most optimal. You are giving a single LLM 3 jobs: the search query, reviewing the results, and responding to the question.

A best practice I prefer to follow when building agents is give each LLM call only 1 job. You can see from the diagram above that we have a separate LLM call for generating the search, one for reviewing/vetting the results, and one for generating the final answer from the vetted results. Similar to people, the more tasks you give them to juggle at once, the more likely they are to make a mistake.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*-1q07FMfJjmWzJBqBf40Cg.png)

The perils of multi-tasking

We also use pure python to discard the document chunks that were deemed not useful and persist the valuable ones to the next iteration. This way we don’t waste tokens looking at irrelevant chunks a second time.

Let’s look at another example:

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*xj4GcRHMqEzifViGZGrW2A.png)

Report Generation Agent

This is a fairly common use-case: **report generation**. The idea is that we take a user prompt, create a report outline with various sections, do research for each section, and then write the intro/conclusion. We know the process is always going to be the same workflow, so we codify that into the system. This leads to reliable results.

Most vertical AI Agent startups are following the explicit workflow approach for this reason (quality and consistency are more important than flexibility, particularly in regulated industries).

## Reminiscence of Default RAG

The coalescing around the simple ReAct agent loop as the “default” design pattern for agents is reminiscent of the early days of RAG. The default pattern of chunking up documents into 500–1000 token “chunks”, vectorizing the chunks, and then running a hybrid search to pull back the right context to ground the LLM quickly became the norm. However, the gaps in this approach quickly became apparent to those of us developing RAG systems. As it turns out, retrieving the right data to answer a user’s question is actually quite hard and requires thoughtful design depending on the domain and question sets. While default RAG was the right choice for some scenarios (corporate FAQ/employee handbook), often times it wasn’t. [My first article](https://www.linkedin.com/pulse/my-first-rag-use-case-key-insights-lessons-learned-dan-giannone-sa7ne/?trackingId=6sVQ3wJ%2B6RNZRCNlQa3eBQ%3D%3D) detailed this realization and walked through how I had to get creative to resolve some of the issues & ultimately boost the quality. The industry is just now realizing the limitations of default RAG, and I suspect it will be a while before people have this same realization with the “default” agent pattern.

To be clear, I am not saying that the generalist/ReAct approach is always the wrong approach, or even mostly the wrong approach. What I am saying is that **considering it at the default approach is a mistake**. Similarly to how we can look back at a giant graveyard of failed RAG POCs, I suspect a year from now we will likewise look back at an equally large graveyard of failed agent POCs. In both cases the limitation will have not been with the underlying technology, but the lack of thought put into the design process. The unfortunate part is that the failure of the POC is often blamed on the former without realizing it was the latter, hampering overall adoption & investment.

## The Case for the Generalist Approach

There are rarely absolutes when it comes to architecture & design; there are always trade-offs. While it is likely clear by now that I lean towards the agentic workflow approach overall, I can recognize the trade-offs.

### Sometimes We Don’t Know the Solution

Let’s face it: **requirements gathering is hard**. In order to build an explicitly defined workflow, you need to know the following:

1. The input data — What specific systems, tables, columns, documents, etc? (including sample data)
2. What does the output look like? Including samples
3. What specific steps do you need to go through to get from input -> output?

Often times when clients come to me with an idea for an AI Agent use-case, I will start by asking these 3 questions and more often than not get met with blank stares. It can be difficult to find the right SMEs who know the process to this level of depth, or maybe it’s an “unsolved problem”. Often times the “right” process is within individuals’ heads, and codifying that into detailed requirements can be a time-consuming undertaking.

Rolling out a generalist agent or multi-agent system to hundreds or thousands of internal users, while it might fail miserably at certain user tasks, it will likely succeed at some sizeable percentage. This provides quick value, and can also help elicit additional use-cases by looking at the types of tasks users are asking the system. For the tasks that the generalist system fails at, you can consider building agentic workflows.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*U2II_SzqtcC_Ov6GFTDkig.png)

No-code/low-code platforms are a good way to quickly get agents in front of business users and see what they can come up with, with can help define where you might need to opt for a pro-code approach.

### The Future Belongs to the Generalist Approach

We are marching towards AGI, so it stands to reason that there will come a point in time when approaches like [Magentic-One](https://www.microsoft.com/en-us/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/), powered by extremely powerful state-of-the-art models, will overtake pre-defined, explicit workflows. We have also seen the emergence of “computer use” from OpenAI and Anthropic (the ability to control mouse/keyboard and reason over what’s on the screen). While it’s still early days, we can envision a future within the next few years where agents can be dropped into a company and use the computer the same as any other employee. There is definitely value for an organization putting some amount of resources into trying to stay on the leading edge of research and positioning themselves to capitalize when we reach that point.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*UXfFcWboQeo4S7b9ZsArug.png)

The current state of agent architectures. When will the balance shift?

### Not Swimming Against the Tide

Even if it is not the most efficient or optimal approach, the fact remains that the industry is coalescing around ReAct as the “default” pattern. “Swimming against the tide” may add complexity and cause integration headaches with companies that adhere to the “industry standard”. I am not convinced of this argument, but wanted to call it out regardless.

## Choosing the Right Approach Today

To summarize, Agentic Workflows excel when you have:

1. Well-defined business processes requiring advanced reasoning at specific steps
2. Clear input/output requirements
3. Strong subject matter expertise to define the workflow
4. Need for consistency and reliability in execution

The Generalist Approach makes sense when:

1. Use cases are still emerging or poorly defined
2. You need flexibility to handle diverse tasks
3. Quick deployment and iteration are priorities
![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*Yc27vsN0XK8-MPdI9WOE3Q.png)

Also, consider that **you might not need an agent at all**. There are many ways to solve problems, some do not require AI at all, some might not even need a technical solution. Often times friction and challenges at large companies stem from business process & organizational problems, or poor data quality/data governance. Avoid the temptation to throw an “agentic hand-grenade” at every problem.

Ultimately, understanding the different architectural approaches and deciding which one suits your needs matters more than following trends. Focus on the core problem you’re trying to solve, and identify the most effective method. Gaining hands-on experience is key to developing the engineering intuition necessary to balance trade-offs. Your goal should be to build systems that deliver real value, not just to chase what’s popular. Take the time to make thoughtful technology choices — it will pay off in the long run.

## More from Dan Giannone

## Recommended from Medium

[

See more recommendations

](https://medium.com/?source=post_page---read_next_recirc--cedca7e26471---------------------------------------)