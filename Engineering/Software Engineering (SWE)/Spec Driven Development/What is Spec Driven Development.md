
![[Pasted image 20251214132549.png]]
# What is Spec Driven Development?

Spec-Driven Development (SDD) is a software development methodology designed specifically for the age of AI coding agents. It shifts the developer's role from writing lines of code to authoring and managing detailed natural-language "specs" (specifications) that an AI then translates into functional software.

Rather than "vibe coding"—where a developer iteratively prompts an AI with vague requests—SDD requires a structured, upfront definition of *what* to build, allowing the AI to handle the *how* with greater precision and context.

### Core Principles of SDD

SDD treats the specification as the "source of truth" and the primary interface for development.

* **Spec-First:** Developers write a structured, behavior-oriented specification in natural language before any code is generated. This captures the "what" (user stories, outcomes) and the "why" (motivations) without getting bogged down in the "how" (implementation details).
* **Iterative \& Evolving:** Unlike traditional "Waterfall" requirements, SDD specs are living documents. They evolve alongside the project; if requirements change, the developer updates the spec and regenerates the implementation plan, rather than manually patching the code.
* **Context-Rich:** The spec provides the AI with full context—including design systems, security requirements, and data contracts—ensuring the generated code aligns with project standards rather than being a generic solution.


### The SDD Workflow

The process typically follows a four-step cycle that moves from high-level intent to granular code execution.

1. **Specify:** The developer outlines high-level goals and user journeys. The AI assists in expanding this into a detailed Product Requirements Document (PRD), clarifying functional requirements and success criteria.
2. **Plan:** The AI analyzes the spec and generates a technical plan. This includes architectural decisions, data models, and technology choices, which the developer reviews to ensure they align with the system's broader goals.
3. **Task:** The technical plan is broken down into small, isolated, and testable tasks (e.g., "create user registration endpoint"). This prevents the AI from trying to "do everything at once" and failing.
4. **Implement:** The AI executes the tasks one by one. Because the AI has a clear map (the spec and plan), it can generate code, run tests, and fix errors autonomously, while the developer reviews focused, manageable changes.

### Benefits Over "Vibe Coding"

* **Consistency \& Quality:** By anchoring the AI to a written spec, SDD reduces hallucinations and "drift," where the AI forgets previous instructions or context over long sessions.
* **Maintainability:** It creates a paper trail of technical decisions. Instead of logic being trapped in a chat history, it is version-controlled in the spec, making it easier to onboard new developers or revisit decisions later.
* **Scalability:** It allows developers to manage larger, more complex features by acting as an architect or product manager, rather than a typist.
<span style="display:none">[^1_1][^1_2][^1_3][^1_4][^1_5][^1_6][^1_7][^1_8]</span>

<div align="center">⁂</div>

[^1_1]: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

[^1_2]: https://developer.microsoft.com/blog/spec-driven-development-spec-kit

[^1_3]: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/

[^1_4]: https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html

[^1_5]: https://dev.to/danielsogl/spec-driven-development-sdd-a-initial-review-2llp

[^1_6]: https://developers.redhat.com/articles/2025/10/22/how-spec-driven-development-improves-ai-coding-quality

[^1_7]: https://frontendatscale.com/issues/49/

[^1_8]: https://docs.zencoder.ai/user-guides/tutorials/spec-driven-development-guide

