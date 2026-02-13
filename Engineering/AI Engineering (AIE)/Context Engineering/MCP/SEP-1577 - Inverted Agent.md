![[sep-1577.png]]
## SEP-1577 "Sampling with Tools": The Inverted Agent Architecture

### What is SEP-1577?

SEP-1577, authored by Olivier Chafik and accepted as part of the November 2025 MCP specification release, extends the existing **sampling** capability in MCP to support **tool calling**.

Previously, MCP's sampling feature allowed servers to ask the client's LLM to generate text (for example, "summarize this data"), but the response was limited to plain text output. SEP-1577 adds the ability to pass **tools** and **tool choice parameters** alongside sampling requests, enabling the server to run full agentic loops using the client's LLM.

### The Core Protocol Changes

The specification adds several key elements:

1. **New parameters for `sampling/createMessage`**: Servers can now include `tools` (with JSON schemas) and `toolChoice` (with modes like `"auto"`, `"required"`, or `"none"`).
    
2. **New content types**: The protocol now supports `ToolUseContent` (for the LLM requesting tool calls) and `ToolResultContent` (for injecting results back into the conversation).
    
3. **New stop reasons**: Results can now indicate `"toolUse"` as a stop reason, signaling the LLM wants to call a tool.
    
4. **Capability negotiation**: Clients advertise `sampling.tools` capability, and servers must check for this before using the new features.
    
5. **Soft deprecation of `includeContext`**: The ambiguous context inclusion parameter is being phased out in favor of explicit capability declarations.
    

---

## The "Inverted Agent" Paradigm Shift

### How Traditional AI Agents Work

In conventional agent frameworks (LangChain, Pydantic AI, CrewAI, etc.), the architecture looks like this:

- **The Client is the "brain"**: A Python script on your machine holds the system prompt, orchestration logic, state, and the agentic loop that decides what steps to take.
- **The Server is passive**: Remote LLM APIs (OpenAI, Anthropic, etc.) simply provide completion functionality. They receive prompts, return text, and hold no workflow logic.
- **Distribution is painful**: To share your agent, you ship a repository. Users must install Python, manage dependencies, configure environment variables, and run the script locally.

### How SEP-1577 Inverts This

With sampling-with-tools, the roles reverse:

- **The Server becomes the "brain"**: The MCP server holds the prompt, workflow logic, tools, and orchestration. It controls the agentic loop and decides when to call tools, how many iterations to run, and what structured output to return.
- **The Client becomes a "compute engine"**: Claude Desktop, Cursor, or any MCP-compatible client simply provides raw LLM inference. It does not need to understand the agent's logic at all.
- **The Server "borrows" the client's LLM**: When you connect to an MCP server, that server can leverage your Claude instance to drive sophisticated multi-step reasoning, tool calling, and structured output generation.

---

## Why This Matters for Agent Design and Deployment

### 1. Solves the Distribution Problem

The biggest practical impact is on how agents get shared and deployed. Consider the difference:

**Before SEP-1577:**

- You build a "Code Janitor Agent" in Python
- To share it, you publish a repo with requirements.txt, README instructions, API key setup, etc.
- Recipients must clone, install dependencies, configure credentials, and run locally
- The "agency" is locked inside the local environment

**After SEP-1577:**

- You deploy your agent logic as an MCP server
- You give users a server connection URL
- They connect Claude Desktop (or any universal client) and your agent "just works"
- The user's LLM handles inference while your server handles logic

This is essentially **"Write Once, Run Anywhere" for AI agents**.

### 2. Universal Clients Replace Thick Clients

The industry is shifting from "thick clients" (specialized apps with embedded agent logic) to "universal clients" (generic interfaces that connect to smart servers). This is similar to how web browsers became universal clients for web applications, with servers holding the application logic.

An MCP client does not need to be rebuilt or updated when agent logic changes. The server can modify its prompts, tools, and workflows at any time, and connected clients automatically benefit.

### 3. Enables Server-Side Agent Loops

Previously, if an MCP server wanted to perform multi-step reasoning, it had to either:

- Use complex prompting and custom parsing to emulate tool calling
- Rely on the client to implement the agentic loop

Now, the server can explicitly request tool-augmented sampling, run its own loop, and coordinate multi-step workflows internally. This unlocks scenarios like:

- **Deep research tools** that spawn multiple internal sub-agents
- **Multi-step automation** for enterprise workflows
- **Autonomous code migration** that runs for extended periods
- **Complex data analysis** that iterates through multiple processing stages

### 4. Structured Output Becomes Practical

Raw sampling returns natural language text, which is difficult for programmatic use. SEP-1577, combined with the tool calling mechanism, enables structured output patterns. A server can define a result schema (via a tool's input schema or through `toolChoice: "required"`) and receive validated, typed data back.

For example, instead of parsing "The temperature is about 72 degrees and it's partly cloudy," the server receives:

```json
{"temperature": 72.0, "conditions": "partly cloudy"}
```

### 5. Reduces Client Implementation Complexity

The soft deprecation of `includeContext` removes one of the more ambiguous and difficult-to-implement parts of the sampling specification. By making context support explicitly optional (via capability declarations), client implementers have a clearer path to supporting sampling without needing to handle complex context aggregation scenarios.

---

## Example: What This Looks Like in Practice

Here is a conceptual example of how an MCP server might implement a research agent using SEP-1577:

```python
@mcp.tool
async def generate_report(topic: str, ctx: Context) -> ResearchReport:
    """A tool that acts as an autonomous research agent."""
    
    # The server orchestrates the entire loop
    result = await ctx.sample(
        messages=[f"Research {topic} and summarize."],
        tools=[search_web, analyze_data, cite_sources],  # Server-defined tools
        result_type=ResearchReport,  # Structured output schema
        max_iterations=5,  # Server controls iteration count
    )
    return result.result
```

When a user connects Claude Desktop to this server and asks "Generate a report on quantum computing," their Claude instance:

1. Receives the sampling request with tools
2. Decides to call `search_web` with relevant queries
3. The server executes those tools and feeds results back
4. Claude continues reasoning, possibly calling more tools
5. After up to 5 iterations, returns a structured `ResearchReport`

The user does not install anything. The server holds all the intelligence. The client is just the inference engine.

---

## The Bigger Picture: Architectural Implications

SEP-1577 is part of a broader trend where MCP is becoming the "HTTP of AI" - a universal protocol for interaction between intelligent agents and software systems. As Rafael Torres from Expedia Group noted, with MCP providing agents structured access to databases, APIs, and runtime environments, the LLM is no longer just generating intent, it is acting on it.

This creates a future where:

- **Backend systems become governance-focused**: Traditional application backends retreat to permission management and audit trails
- **Servers become operational logic engines**: They perform actual CRUD operations, manage transactions, and coordinate across services
- **Clients become interchangeable compute surfaces**: Any MCP-compatible interface can drive any MCP server's agent logic

The "inverted agent" pattern enabled by SEP-1577 is a fundamental building block for this architectural shift, moving us from a world where every agent needs its own deployment infrastructure to one where agents are as easy to share and connect to as websites.