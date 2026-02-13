# MCP Sampling and SEP-1577: A Complete Guide

## Understanding MCP Architecture

Before diving into sampling, it's important to understand the division of responsibilities in MCP.
### MCP Server Features

MCP servers expose capabilities that clients can consume:

- **Tools**: Functions the LLM can invoke to perform actions (e.g., `create_file`, `search_database`, `send_email`)
- **Resources**: Data sources the application can access, similar to GET endpoints (e.g., file contents, database records)
- **Prompts**: Pre-defined templates that help users interact with tools and resources optimally

In the standard flow, servers are passive. They expose an interface and wait for the client to call them.
### MCP Client Features

MCP clients are the intelligent orchestrators:

- **Roots**: Filesystem or workspace boundaries the client exposes to servers
- **Sampling**: The ability for clients to provide LLM completions on behalf of servers

Clients typically run the LLM, decide which tools to call, manage conversation state, and handle user interaction.

## What is Sampling?

Sampling inverts the typical MCP flow. Instead of only the client calling server tools, **the server can request LLM completions from the client**.

### The Standard Flow

```
User -> Client -> Server (tool call) -> External System
                       |
                       v
                   Result back to Client
```

![[Gemini_Generated_Image_qt9t3hqt9t3hqt9t 2.jpg]]

The client has the LLM. The server just executes deterministic logic.
### The Sampling Flow

```
User -> Client -> Server (tool call)
                       |
                       v
                  Server needs LLM reasoning
                       |
                       v
                  Server -> Client (sampling request)
                       |
                       v
                  Client -> LLM -> Client
                       |
                       v
                  Client -> Server (completion result)
                       |
                       v
                  Server continues execution
```

The server "borrows" the client's LLM to perform reasoning as part of its tool execution.

![[Gemini_Generated_Image_1ge3ld1ge3ld1ge3.jpg]]
### Why This Matters

Sampling enables servers to incorporate AI capabilities without:

- Embedding their own model
- Managing API keys
- Choosing a specific LLM provider
- Handling authentication and billing

The client retains control over model access, selection, costs, and security.
## Sampling vs Tool Calling

These are complementary but distinct concepts.

|Aspect|Tool Calling|Sampling|
|---|---|---|
|Direction|Client calls server|Server calls client|
|Who decides|LLM decides to invoke a tool|Server decides it needs LLM help|
|Purpose|Execute actions/retrieve data|Generate text/reasoning|
|Intelligence location|Client-side|Borrowed from client by server|

**Tool calling** is how an LLM takes action in the world.

**Sampling** is how a server gets access to LLM intelligence without hosting one.

## SEP-1577: Sampling With Tools

SEP-1577, shipped in the 2025-11-25 MCP spec release, addresses a critical limitation: original sampling only returned text completions. It couldn't leverage tool calling, which is foundational to modern agentic behavior.
### What SEP-1577 Adds

The enhancement introduces `tools` and `toolChoice` parameters to `sampling/createMessage`. This allows:

- **Tool definitions in sampling requests**: Servers can specify what tools the LLM should have access to
- **Tool choice behavior**: Servers can control whether tools are required, optional, or specific
- **Server-side agent loops**: Servers can implement multi-step reasoning with tool use
- **Parallel tool calls**: Support for concurrent tool execution

It also soft-deprecates the ambiguous `includeContext` parameter in favor of explicit capability declarations.

![[Gemini_Generated_Image_690med690med690m.jpg]]
### The Inverted Agent Pattern

SEP-1577 enables a powerful architectural shift. The server can now say:

> "Here's a goal, here are the tools you need to achieve it. You provide the raw intelligence, but I control the flow."

The server holds:

- The prompt and goal
- The workflow logic
- The tool definitions

The client provides:

- The LLM compute
- Tool execution routing
- User oversight

Any generic MCP client that connects to such a server instantly "becomes" that agent without knowing anything about its internal logic.
## Why SEP-1577 Beats an Agent Behind a Tool Call

A common alternative pattern: wrap your agent in a standard MCP tool. The tool internally makes its own LLM API calls and executes its own tool logic. This works, but SEP-1577 offers significant advantages.
### No Server-Side API Keys

With sampling, the server never needs LLM credentials. It borrows the client's existing subscription. Benefits:

- No key management on the server
- No separate billing
- No credential leakage risk
- Users don't trust random servers with their API keys

With a self-contained agent tool, you must embed and secure your own API access.
### User Retains Control

Sampling enforces human-in-the-loop review at the client level. Users can see, approve, modify, or deny prompts before they execute. A black-box agent tool provides no such visibility.
### Model Flexibility

The client decides which model fulfills sampling requests. Your server can hint at preferences (cost, speed, intelligence), but the user might have:

- Enterprise agreements with specific providers
- Local models for privacy
- Cost constraints favoring cheaper options

A hardcoded agent locks you to one provider.
### Unified Security Posture

Enterprises can enforce policies at the client: rate limits, content filtering, audit logging, data loss prevention. All LLM traffic flows through existing security infrastructure rather than bypassing it via server-side API calls.
### Simpler Server Implementation

No need to bundle LLM SDKs, handle retries, manage connection pools, or deal with provider-specific quirks. The server declares what it needs and gets structured results back.
### Composable Tool Access

This is perhaps the most powerful benefit.

A self-contained agent server must integrate every external system itself. Want web search? Integrate a search API. GitHub access? Add GitHub credentials and SDK code. Slack? Another integration. You rebuild tools that already exist as MCP servers.

With SEP-1577, the client can forward tools from other connected MCP servers into sampling requests. Your server focuses purely on orchestration while the user's existing MCP ecosystem provides the capabilities.

From the SEP discussion:

> "The end user would allow list tools from any other MCP server for use in a sampling request, without the server having to ask for anything."

Your research agent doesn't need to integrate GitHub. It just requests sampling with tools, and the client routes to whatever GitHub MCP server the user already has configured.
### Distribution and Portability

The killer feature: write an agent once as an MCP server, and it works with any MCP client. Each user brings their own model subscription and tool ecosystem. Compare that to shipping a standalone agent requiring users to configure API keys, pick providers, and set up integrations.

It's "write once, run anywhere" for AI agents.
## How It Works in an Agentic Context

Consider a research agent implemented as an MCP server:

1. **User** invokes the `research` tool via their MCP client
2. **Server** receives the request and initiates a sampling call with:
    - A system prompt defining the research methodology
    - Tool definitions (or requests for client-provided tools)
    - The user's research question
3. **Client** presents the sampling request for user approval
4. **Client** forwards approved request to its LLM with the specified tools
5. **LLM** reasons about the task, potentially calling tools (web search, file read, etc.)
6. **Client** executes tool calls (possibly routing to other MCP servers)
7. **LLM** continues until task completion
8. **Client** returns the final result to the server
9. **Server** processes/formats the result and returns to the user

The server orchestrated a complex multi-step agent workflow without:

- Hosting an LLM
- Managing API credentials
- Implementing tool integrations
- Handling provider-specific details

![[sep-1577.png]]
## Summary

|Concept|What It Is|
|---|---|
|**MCP Server Features**|Tools, Resources, Prompts - capabilities servers expose|
|**MCP Client Features**|Roots, Sampling - capabilities clients provide to servers|
|**Sampling**|Server requesting LLM completions from the client|
|**SEP-1577**|Adding tool calling support to sampling requests|
|**Inverted Agent**|Server controls agent logic, client provides compute and tools|

SEP-1577 transforms MCP from a tool-exposure protocol into a full agent distribution platform. Servers become portable agent definitions that leverage whatever LLM and tool ecosystem the client provides.