# Roo Code: Autonomous AI Coding for VS Code

Roo Code is an open-source VS Code extension that functions as an autonomous AI coding agent. It originated as a fork of Cline (another popular coding agent) and has since evolved into its own distinct tool with additional features that developers tend to love.

My top 5 features that are unique to Roo Code:

### 1. Custom Modes, Specialized Personas, & The Orchestrator

Roo Code replaces generic chatbots with specialized roles (modes) optimized for specific development stages.

- **Built-in Modes:**
	- **Code Mode:** Default engineer with full file/terminal access.
	- **Architect Mode:** Read-only planner creates plans in Markdown without code changes.
	- **Ask Mode:** Read-only access for codebase queries.
	- **Debug Mode:** Specialized in log analysis and issue diagnosis.

- **Custom Modes:** Limit abilities per mode (e.g., read-only "Reviewer") and automatically switch between models.

- **Orchestrator Mode (Boomerang):** A built-in “manager” system for breaking complex tasks into subtasks and delegating them to specialized modes like Architect, Code, or Debug. Each subtask runs in its own isolated context, and when it completes, it sends a summary back to the Orchestrator, which then decides the next step.

### 2. Multi-Profile Management

Multi-Profile Management lets you create and save distinct setups for different workflows, then switch between them instantly.

- **Custom Profiles**: Each profile stores its own models, API keys, temperature settings, and custom instructions as a complete configuration package.
- **Instant Switching**: Change between completely different AI providers and model setups with a single selection rather than adjusting multiple settings individually.
- **Automatic Mode Integration**: Link specific profiles to different modes so switching from Architect to Code or Debug automatically activates the optimal model configuration for that task type.

### 3. Integrated "Enhance Prompt" Feature

Use the "magic wand" button to upgrade prompts before sending.

- **Context-Aware Optimization:** Analyzes recent history (~10 messages) for relevance.
- **Prompt Engineering:** Rewrites raw input into structured, detailed instructions following best practices (e.g., transforming "fix bug" into a specific diagnostic request).
- **Custom Templates:** Define custom structures for prompt enhancements.

### 4. Memory Bank & Intelligent Context

Helps manage the "stateless" nature of LLMs through a persistent storage layer and active context optimization.

- **The Memory Bank:** Memory Bank uses local Markdown files to track project goals, technical decisions, and progress. This ensures the agent maintains a "long-term memory" across sessions and chat resets.
- **Intelligent Context:** Automatically updates and reads these files to restore context instantly after breaks, avoiding the need to re-read the codebase.

### 5. Diff-Based Editing (Fast Edits)

Utilizes incremental diff-based edits rather than whole-file rewrites. This targeted approach is significantly faster, reduces unintended code changes, and simplifies the review process.

- **Search & Replace Blocks:** Generates targeted "Diffs" to swap specific code blocks rather than rewriting entire files.
- **Safety Previews:** Presents all changes in a standard VS Code "Diff View" for approval before modification, ensuring granular control.