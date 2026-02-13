---
title: 12 coding agents at the cutting edge
source: https://www.infoworld.com/article/4024327/12-coding-agents-at-the-cutting-edge.html
author:
  - "[[Martin Heller]]"
publish_date: 2025-07-17
created: 2025-11-05
description: AI-powered coding agents are now real and usable, if not without their foibles. Here’s a brief look at the top prospects.
tags:
  - Agentic
  - Agents
  - SWE
---

![Robot finger point to laptop button with blue tone image. Chat bot , artificial intelligence , robo advisor , robotic concept.](https://www.infoworld.com/wp-content/uploads/2025/09/4024327-0-05990800-1758748649-shutterstock_664063189.jpg?quality=50&strip=all)

Robot finger point to laptop button with blue tone image. Chat bot, artificial intelligence, robo advisor, robotic concept.

A year ago, almost nobody had heard of coding agents, and if they did, it was in the context of technologies that didn’t yet work.

What a difference a year makes.

Today, coding agents are all around us, touching on every aspect of the software development life cycle. Current coding agent products include Amazon Q Developer, Cline, Cursor, Devstral, GitHub Copilot, Google Jules, Lovable, OpenAI Codex, Solver, Sourcegraph Amp, Windsurf Cascade, and Zencoder.

In this article, we’ll survey what today’s coding agents can do and briefly examine each of these products.

## What is an AI coding agent?

An AI agent is an autonomous tool to which a human can delegate a task. Coding agents have specialized capabilities having to do with the software development life cycle as well as specialized training in computer languages.

AI agents require reasoning, typically implemented with AI models. They require access to other programs, implemented with connectors. They benefit from memory, both short-term and long-term. Using multiple agents requires orchestration. Combining all of these things means implementing a run-time layer.

Allowing these different components to interact takes protocols. As of right now, [MCP](https://www.anthropic.com/news/model-context-protocol), or Model Context Protocol, is shaping up to be the dominant one. MCP is an open standard proposed by Anthropic that provides a universal way for AI models to access external data and tools, for example browsers, or any app with an API. Another important open protocol is Google’s Agent2Agent ([A2A](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)) protocol, which allows agents to connect with other agents and collaborate in teams.

IBM’s Agent Communication Protocol ([ACP](https://agentcommunicationprotocol.dev/introduction/welcome)) is yet another open standard for agent interoperability. It defines a RESTful API supporting synchronous, asynchronous, and streaming interactions, and has an implementation in [BeeAI](https://docs.beeai.dev/).

In addition to models and protocols, agents require permissions to act on other programs and resources. Finally, agents need data, for multiple purposes.

As hinted above, there are special considerations for coding agents, beyond just training them on code. They need to be able to work with software repositories, understand entire projects, understand house styles, write unit tests (and, optionally, the other dozen or so kinds of tests), find the appropriate place to add new code, run code, test code, debug code, revise code based on testing, write commit messages, check in working code, generate pull requests, and so on.

## InfoWorld Smart Answers

[Learn more](https://www.infoworld.com/smart-answers)

There’s also a need for coding agents to allow humans to approve or disapprove proposed changes to the code base.

## Amazon Q Developer

Last fall, [Amazon Q Developer](https://aws.amazon.com/q/developer/) supported two agents, one for generating code (/dev) and one for transforming older Java projects to an updated Java version (/transform). In December 2024, Amazon added three more agents, one for generating documentation in code bases (/doc), one for performing code reviews to detect and resolve security and code quality issues (/review), and one for generating unit tests automatically and improving test coverage (/test).

Amazon Q Developer can supply five kinds of contexts to its prompt: a workspace, folders, files, selected code, and a saved prompt. These can be used whether or not agentic coding is enabled.

![Amazon Q Developer agents](https://b2b-contenthub.com/wp-content/uploads/2025/07/Amazon-Q-Developer.png?quality=50&strip=all)

Amazon Q Developer currently offers five agents: /dev, /test, /review, /doc, and /transform.

Foundry

## Cline

[Cline](https://cline.bot/) is “a fully collaborative AI partner” that is open-source and  [extensible](https://cline.bot/mcp-marketplace), Cline does more than code generation, supporting your developer workflow, keeping an eye on your environment from terminals and files to error logs, automatically detecting issues and applying fixes, and connecting with documents and databases using MCP integration. It has a long list of MCP plug-ins.

Cline supports a couple of dozen AI vendors, as long as you can supply API keys, but currently works best with Anthropic Claude. Unlike most VS Code AI plug-ins, Cline doesn’t watch your VS Code edit session and try to complete your code. Instead, you guide it in a chat window by giving it tasks to accomplish and responding to requests for clarification and permission.

![Cline](https://b2b-contenthub.com/wp-content/uploads/2025/07/Cline.png?quality=50&strip=all)

Cline can generate whole projects and take actions on your behalf. Here it has created a new project folder and generated the HTML for a simple web page.

Foundry

## Cursor

While many coding assistants are plug-ins to [Visual Studio Code](https://www.infoworld.com/article/2335960/what-is-visual-studio-code-microsofts-extensible-code-editor.html), Cursor is a fork of Visual Studio Code. When I [wrote about Cursor in October 2024](https://www.infoworld.com/article/3540474/two-good-visual-studio-code-alternatives.html), I said that its major improvement over VS Code is its handling of code completion and chat. Agent mode was added later, and has continued to improve month by month.

The current chat mode choices in Cursor are Agent (the default), Ask (essentially read-only), Manual (precise code changes with explicit file targeting), and Background (agents in the cloud). The previous Composer mode has become Chat, and Yolo mode has been reduced to an Auto-run toggle in Agent mode.

Cursor’s agent mode can complete tasks end to end. Using custom retrieval models, Cursor can understand a code base. It can automatically write and run terminal commands, by default with your explicit approval. Cursor can detect lint errors automatically and apply fixes. Agent mode can run any MCP models you have installed.

Background agents are asynchronous agents that can edit and run your code in a remote environment. At any point, you can view their status, send a follow-up, or take over. Background agents and privacy mode, in which none of your code will ever be stored by Cursor or any third-party, are mutually exclusive.

Max mode, enabled by a switch in the model picker, allows models to use larger context windows, make more tool calls without confirmation, and read more lines from files. Max mode pricing is calculated based on token usage.

![Cursor](https://b2b-contenthub.com/wp-content/uploads/2025/07/Cursor.png?quality=50&strip=all)

Cursor’s Agent mode can understand a code base, write and run terminal commands, detect and fix lint errors, and run any MCP models you have installed.

Foundry

## Devstral

[Devstral](https://mistral.ai/news/devstral) is an open-source, agentic LLM for software engineering tasks, built under a collaboration between Mistral AI and All Hands AI and released in May 2025. It claims to outperform all open-source models on SWE-Bench Verified by a large margin, and achieve substantially better performance than a number of closed-source alternatives.

Devstral is supposedly light enough to run on a single Nvidia GeForce RTX 4090 or a Mac with 32GB RAM. In fact, I was able to run it under Ollama on a Mac with 24GB RAM with acceptable speed.

I tested Devstral locally with the prompt “Write a C++ program that calculates pi to 20 digits.” Devstral’s first effort used the Gauss-Legendre algorithm, which is OK, but did the calculation with a C++ double type. I pointed that out: “Don’t you need to use multiple-precision floating-point computation to get 20 digit accuracy?” Devstral said “You are correct. The standard C++ double type typically provides about 15-17 decimal places of precision, so calculating Pi accurately up to 20 decimal places requires a library that supports arbitrary-precision arithmetic.”

Devstral then generated a program using the GMP (GNU Multiple Precision Arithmetic Library). That should work, but it’s long-winded, to say the least. I gave it a hint: “Wouldn’t MPFR make the code simpler?” It went with that, but persisted in using the Gauss-Legendre algorithm, again a bit long-winded. I gave it another hint: “Why not use mpfr\_const\_pi?” It took that hint and finally generated code I might have written myself.

I wondered if Devstral knew what [MPFR](https://www.mpfr.org/) is doing under the covers: “What algorithm does mpfr\_const\_pi use?” Instead of looking at the C++ code or the documentation, it gave me a BS answer, including “One commonly used algorithm for computing Pi with high precision is the \*\*Chudnovsky algorithm\*\*.” That’s true, but MPFR actually uses the Brent-Salamin formula, as documented in [MPFR Algorithms](https://www.mpfr.org/algo.html). It’s possible that running Devstral in an environment that allowed for web searches might have helped it do better.

## GitHub Copilot

The [GitHub Copilot coding agent](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/) was released in May 2025 and demonstrated at Microsoft Build. The coding agent starts its work when you assign a GitHub issue to Copilot or prompt it in VS Code. The agent spins up a development environment powered by [GitHub Actions](https://www.infoworld.com/article/2338562/what-is-github-actions-automated-cicd-for-github.html). From there it pushes commits to a draft pull request, and you can track it through the agent session logs. The agent’s pull requests require human approval before any [CI/CD](https://www.infoworld.com/article/2269266/what-is-cicd-continuous-integration-and-continuous-delivery-explained.html) workflows are run. Once Copilot is done, it will tag you for review and you can leave comments asking for it to make changes.

GitHub Copilot also has a code review agent, which has two modes. You can highlight a selection of code and ask for an “initial review,” or you can ask for a “deeper review” of all changes in a pull request. The code review agent will provide feedback in comments and suggest changes that you can implement with a click. If you like, you can configure a repository to automatically request a code review from Copilot for all new pull requests.

![GitHub Copilot](https://b2b-contenthub.com/wp-content/uploads/2025/07/GitHub-Copilot.png?quality=50&strip=all)

GitHub Copilot’s coding agent mode running in VS Code.

Foundry

## Google Jules

[Jules](https://jules.google/) is an experimental AI-powered agent that uses Gemini 2.0 to asynchronously perform Python and JavaScript coding tasks. You can install it in and run it from your GitHub repositories. [This 90-second video](https://jules.google/docs/jules-in-90-seconds) explains how Jules works.

![Google Jules](https://b2b-contenthub.com/wp-content/uploads/2025/07/Google-Jules.png?quality=50&strip=all)

You can invoke Google Jules from your GitHub repos to fix bugs, add features, write docs, or almost anything for which you could write a pull request.

Foundry

## Lovable

[Lovable](https://lovable.dev/) is a vibe-coding website where users can create full-stack web applications without coding expertise by describing what they want in plain English. It includes AI coding tools, real-time collaboration (beta test), and project sharing.

Lovable has two AI modes, Edit and Chat. Chat mode is agentic and helps you plan. When you ask Chat to implement the plan, Lovable switches back to Edit mode and generates code.

In Code mode you can view and edit (with a paid plan) the full code repository backing your Lovable project in the Lovable project editor; it’s a React app. You can import designs from Figma using the Builder.io plug-in, as long as you structure your Figma file properly.

![Lovable](https://b2b-contenthub.com/wp-content/uploads/2025/07/Lovable_2401e3.png?quality=50&strip=all)

Lovable prototype app (right) generated from the prompt “Create a dashboard with user login, monthly sales in a line chart, and customer demographics in a pie chart” (left).

Foundry

## OpenAI Codex

OpenAI Codex contains two components: Codex, which works with GitHub, and Codex CLI, which runs in a command line interface. Codex allows you to delegate tasks to a software engineering agent in the cloud. Codex CLI acts as a lightweight coding agent in your terminal.

- Building the foundation: Data readiness for tomorrow's AI
	By EXL
	Oct 29, 2025
	[View original](https://jadserve.postrelease.com/trk?ntv_at=3&ntv_ui=8c1e83fe-26f9-400b-9199-0e8f0904ef0c&ntv_a=uiAKAe2B1AjMgUA&ntv_fl=R5gheTSWXoggU6K84kOTk3b5tOwxA-y7XUnnOlRX_V2_K0nwh05gzPXSgUW3Z1npeECHC1I9Tl0E2hT32ZB1YPBlRicZoHiVsxAenOywNFR-3LManuXHtT_A2jnpoUXKZkI74A37Pmv7N5810DOQx2HSFlIVTALPIZXfpY31sxFcMvLXIT00-Fx2BLIkCt2PD99HGuMDpfH6NCOzscvH9pV2O8XxCnZ2Eucpc-do63HelxRtY4M755cv-_j2USlFyFo-oNm5aPBHIpO2j46ald38Yuog5jB7N-Kglkoh1Y6v4qf4zoVLtGDRcgGK77dhUwiDPdNCdBaCinRuadwM5cEZLLx1mA2dyy8dROhOVTdUo13ZAkZTda8XvWGFjWpYiZBD9hGKCB0GiysEuNG-izU6zlgMCQ_GCqR7C7wL7y1iqX8gEUTvFMSrXryUg6iqY3zAAXjuq-9iP2wK8TYlXmdBUGGZ2o-SiAvHBmdzb7FSElYF25CciyHvHPsAetwg_cXVDo5wVCQap2XwxppO8Kv8z62MIWFNGfT1DQAM_Uri8qKy0eXuINVgrLmPT1rMGxozJOFCzMVyOpoBbKe5uAsixbkJAc0zmP53mhv2B7TByJ6kLtChAKoSZcuaOwqPLu_pvxOf44uIAmAIH16KJQ1lUrl6-AamQDQ8nKcq3xbCaMYXT-WMdkGbCdXsmtsGdRBsXergVSkTVa7G5WZ5z3gq8yAPdKgfibpIMNsayyBiFZP8WETwZhzMeABJtNnH7m4U7nWUSogRoZcxX92KIvYRGF6TRiBOU4Yyr8Ia-Ao0-o-KuQpvkrmbHd10rxhWQyojuJDsO-_V2wFEtKiNyXPt6TaJ8e8FggWeePmy6KBY990SKjkpPzThtMpi69ugir9ndFfAG3YPdcNguWG7AQ==&ord=-1257384109&ntv_ht=IXULaQA&ntv_tad=16&ntv_r=https://www.cio.com/article/4079658/building-the-foundation-data-readiness-for-tomorrows-ai.html)

Codex takes on many tasks in parallel, such as writing features, answering questions about a code base, running tests, and proposing pull requests for review. Each task runs in its own secure cloud sandbox, preloaded with your repository and an appropriate runtime environment.

![OpenAI Codex 01](https://b2b-contenthub.com/wp-content/uploads/2025/07/OpenAI-Codex-01.png?quality=50&strip=all)

OpenAI Codex main screen. Note that all three tasks ran simultaneously in separate virtual environments.

Foundry

![OpenAI Codex 02](https://b2b-contenthub.com/wp-content/uploads/2025/07/OpenAI-Codex-02.png?quality=50&strip=all)

OpenAI Codex explains the Gorilla WebSocket code base structure and offers pointers and next steps.

Foundry

![OpenAI Codex 03](https://b2b-contenthub.com/wp-content/uploads/2025/07/OpenAI-Codex-03.png?quality=50&strip=all)

OpenAI Codex finds and fixes an important bug in the code base. Note that you can generate a pull request for the bug fix if you wish.

Foundry

![OpenAI Codex 04](https://b2b-contenthub.com/wp-content/uploads/2025/07/OpenAI-Codex-04.png?quality=50&strip=all)

OpenAI Codex identifies and proposes fixes for typos, bugs, documentation, and tests.

Foundry

## Solver

In my [first look](https://www.infoworld.com/article/3617560/first-look-solver-can-code-that-for-you.html) at [Solver](https://solverai.com/) in February 2025, I said “While it’s not yet finished … Solver demonstrably raises the bar on automated software engineering.” Since then, Solver has expanded its pre-configured supported runtimes (Docker images) for code execution from one (Python) to over 20 (that number includes different language versions, so really closer to 10), added MCP server support through [Smithery](https://smithery.ai/), integrated with Slack, added a repository-dependent memories facility for instructions and preferences, and added the ability to provide an image as part of your prompt. And, of course, Solver also continued to improve their models.

Solver claims to be at a Level 4 automation rating, meaning “High automation: Software can write itself with little to no human supervision.” You can [try it out yourself for free](https://solverai.com/#pricing), view nine [videos](https://solverai.com/) about how it works, or even arrange to use the Solver API from your favorite IDE ([contact the company](https://solverai.com/)).

![Solver](https://b2b-contenthub.com/wp-content/uploads/2025/07/Solver.png?quality=50&strip=all)

Solver app with options popped open.

Foundry

## Sourcegraph Amp

[Amp](https://ampcode.com/) is an agentic coding tool from Sourcegraph, the makers of Cody. Amp runs as a plug-in in VS Code (and in compatible forks such as Cursor, Windsurf, and VSCodium) and as a command-line tool. It supports MCP servers such as Playwright and connects to other programs such as GitHub and Slack. Amp can “read” screenshots, generate Mermaid diagrams, perform builds, run code, and fix errors. It also allows team collaboration.

Amp has a different philosophy from Cody, and from most other coding agents. To begin with, you can use as many tokens as you want. You just have to pay for them as you go, rather than pay a fixed monthly subscription. Secondly, you don’t have a choice of large language models. Amp uses the best model available, currently Claude Sonnet 4 for most tasks. Finally, Amp was built to change.

![Sourcegraph Amp](https://b2b-contenthub.com/wp-content/uploads/2025/07/Sourcegraph-Amp.png?quality=50&strip=all)

I asked Amp to find and fix a bug in an important part of https://github.com/meheller/websocket, one of the tasks I gave Codex. Amp and Codex chose and fixed different bugs.

Foundry

## Windsurf Cascade

[Windsurf](https://windsurf.com/) is an AI code editor, formerly known as Codeium, based on [Visual Studio Code OSS](https://github.com/microsoft/vscode). It was recently acquired by OpenAI, which triggered an IP rights dispute between OpenAI and Microsoft.

[Cascade](https://windsurf.com/cascade) is Windsurf’s coding agent, with a chat interface in the right-hand column of the UI. Windsurf claims that Cascade has full contextual awareness, can suggest and run commands, can pick up where you left off, and can perform multi-file editing. It can search the web, use images for reference, use persistent memories, and use the Model Context Protocol.

Cascade currently supports as many as 16 models, depending on your subscription plan and the keys you supply, including its own SWE-1 models. It also has a library of MCP servers you can install.

## Zencoder

When I [reviewed Zencoder in March 2025](https://www.infoworld.com/article/3820199/review-zencoder-has-a-vision-for-ai-coding.html), I said “Zencoder uses its understanding of your code base to help you with repairing code, generating complete unit tests, and resolving issues in real time. At this point, Zencoder only claims that its multi-step repair agents can fix simple bugs.” At the time, [Zencoder](https://zencoder.ai/) had two pre-defined agents. Now it has four, plus a library of over 20 custom agents. Reviewing the custom agent definitions and the tools they are allowed to use is an interesting exercise.

![Zencoder](https://b2b-contenthub.com/wp-content/uploads/2025/07/Zencoder.png?quality=50&strip=all)

At left you can see the definition of a Zencoder custom agent designed for code review.

Foundry

As you have seen, coding agents are now real and usable, and there are over a dozen of them. Ah, you ask, but which one should I use? The usual consultant’s answer would be “It depends.” We’re not even ready for that, however. My current answer is “Wait a few months, and let’s see how this all shakes out.”### [A fresh look at the Spring Framework](https://www.infoworld.com/article/4083578/a-fresh-look-at-the-spring-framework.html)

[

By Matthew Tyson

Nov 5, 2025 8 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/11/4083578-0-46570200-1762333523-shutterstock_1054499546.jpg?quality=50&strip=all&w=375)](https://www.infoworld.com/article/4083578/a-fresh-look-at-the-spring-framework.html)### [JDK 26: The new features in Java 26](https://www.infoworld.com/article/4050993/jdk-26-the-new-features-in-java-26.html)

[

By Paul Krill

Nov 4, 2025 6 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/11/4050993-0-11132800-1762304885-shutterstock_585388175-100963064-orig.jpg?quality=50&strip=all&w=357)](https://www.infoworld.com/article/4050993/jdk-26-the-new-features-in-java-26.html)### [What is vibe coding? AI writes the code so developers can think big](https://www.infoworld.com/article/4078884/what-is-vibe-coding-ai-writes-the-code-so-developers-can-think-big.html)

[

By Josh Fruhlinger

Nov 4, 2025 14 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/11/4078884-0-60439900-1762268086-shutterstock_2469670095.jpg?quality=50&strip=all&w=375)](https://www.infoworld.com/article/4078884/what-is-vibe-coding-ai-writes-the-code-so-developers-can-think-big.html)### [How to make local packages universal across Python venvs](https://www.infoworld.com/video/4084121/how-to-make-local-packages-universal-across-python-venvs.html)

[

Nov 4, 2025 4 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/11/4084121-0-80124800-1762268538-youtube-thumbnail-06gJBKb-AxQ_52f91c.jpg?quality=50&strip=all&w=444)](https://www.infoworld.com/video/4084121/how-to-make-local-packages-universal-across-python-venvs.html)### [X-ray vision for your async activity in Python 3.14](https://www.infoworld.com/video/4076432/x-ray-vision-for-your-async-activity-in-python-3-14.html)

[

Oct 21, 2025 4 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/10/4076432-0-95108900-1761065971-youtube-thumbnail-U4UiqP41V3Y_54276e.jpg?quality=50&strip=all&w=444)](https://www.infoworld.com/video/4076432/x-ray-vision-for-your-async-activity-in-python-3-14.html)### [Why it's so hard to redistribute standalone Python apps](https://www.infoworld.com/video/4074703/why-its-so-hard-to-redistribute-standalone-python-apps.html)

[

Oct 17, 2025 5 mins

![Image](https://www.infoworld.com/wp-content/uploads/2025/10/4074703-0-75799700-1760709646-youtube-thumbnail-3BfGAYfKZIg_b29d80.jpg?quality=50&strip=all&w=444)](https://www.infoworld.com/video/4074703/why-its-so-hard-to-redistribute-standalone-python-apps.html)