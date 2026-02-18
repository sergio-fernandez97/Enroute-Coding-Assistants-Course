# Lesson 1: Foundations of AI-Powered Development

> **Module**: Module 1 -- Codex CLI & IDE
> **Estimated Time**: 60 minutes
> **Difficulty**: Beginner

## Overview

Before using any coding assistant effectively, you need to understand the conceptual landscape. This lesson establishes the foundational vocabulary and mental models you will use throughout the course: what large language models are, how AI agents differ from simple LLM calls, what tools mean in this context, what coding assistants do, and how the Model Context Protocol (MCP) ties everything together.

## Learning Objectives

- Explain what a large language model (LLM) is and what it can and cannot do
- Distinguish between an LLM and an AI agent
- Define what "tools" mean in the context of AI systems
- Describe the coding assistant landscape and where key products fit
- Explain the Model Context Protocol (MCP) and its client-server architecture

## Prerequisites

- Basic programming experience in any language
- General familiarity with APIs and how software components communicate

## Content

### Section 1: LLMs -- What They Are and What They Are Not

A **large language model (LLM)** is a neural network trained on massive amounts of text data that can generate, analyze, and transform text. Models like OpenAI's GPT-4, Anthropic's Claude, and open-source alternatives like Llama and Qwen are all LLMs.

**What LLMs can do:**
- Generate code from natural language descriptions
- Explain and summarize existing code
- Translate code between programming languages
- Answer technical questions
- Suggest fixes for bugs based on error messages

**What LLMs cannot do on their own:**
- Read files on your computer
- Run shell commands
- Access the internet or APIs
- Remember information between separate conversations
- Verify that generated code actually works

This distinction is critical: an LLM is a text-in, text-out system. It generates plausible responses based on patterns in its training data, but it has no ability to act on the world unless something else gives it that ability.

### Section 2: LLM ≠ AI Agent

An **AI agent** is a system that wraps an LLM in a loop that allows it to reason, act, and observe results. The key difference is the loop:

1. **Receive a goal** -- "Fix the failing test in auth.test.js"
2. **Reason** -- The agent reads the error message and decides to look at the test file
3. **Act** -- The agent calls a tool to read the file contents
4. **Observe** -- The agent sees the file contents and identifies the problem
5. **Iterate** -- The agent edits the file, runs the test, and checks if it passes

An LLM on its own does step 2 once and stops. An agent keeps going until the task is done (or it gives up).

| Characteristic | LLM | AI Agent |
|---------------|-----|----------|
| Can generate text | Yes | Yes |
| Can use tools | No | Yes |
| Can iterate on results | No | Yes |
| Can execute code | No | Yes (via tools) |
| Has autonomy | No | Yes, within bounds |

### Section 3: What Are Tools?

In the context of AI systems, a **tool** is a function that an agent can call to interact with the outside world. Tools bridge the gap between "generating text about what to do" and "actually doing it."

Common tools for coding assistants include:

- **File operations**: Read, write, create, and delete files
- **Shell execution**: Run terminal commands (build, test, lint)
- **Search**: Find files by name, search code by content
- **Git operations**: Stage, commit, create branches, push
- **API calls**: Interact with external services (GitHub, Jira, Slack)
- **Web browsing**: Fetch documentation or search for solutions

When a coding assistant "reads your code" or "runs your tests," it is using tools. The LLM decides which tool to call and with what arguments; the tool executes and returns the result; the LLM incorporates the result into its reasoning.

### Section 4: Coding Assistants -- The Landscape

A **coding assistant** is an AI agent specialized for software development tasks. It combines an LLM with a set of development-oriented tools and a system prompt that encodes software engineering knowledge.

**Key coding assistants covered in this course:**

| Tool | Provider | Type | Key Strength |
|------|----------|------|-------------|
| Codex CLI | OpenAI | Terminal-based agent | Open-source, full-auto mode, sandboxed execution |
| Codex Cloud | OpenAI | Cloud platform | Sandboxed containers, GitHub/Slack integration |
| Codex App | OpenAI | Web interface | Workflows, automations, worktrees |
| Claude Code | Anthropic | Terminal-based agent | Hooks, agent modes, MCP support |
| GitHub Copilot | GitHub/Microsoft | IDE integration | Inline completions, chat, workspace context |
| Cursor | Cursor Inc. | AI-native IDE | Deep editor integration, multi-file editing |

These tools differ in how they expose AI capabilities (CLI vs IDE vs web), what autonomy they offer, and what integrations they support. This course focuses on Codex (Modules 1-3) and Claude Code (Module 4).

### Section 5: The Model Context Protocol (MCP)

The **Model Context Protocol (MCP)** is an open standard that defines how AI applications connect to external data sources and tools. Think of it as a USB standard for AI integrations: any MCP-compatible client can work with any MCP-compatible server.

**MCP Architecture:**

```
┌─────────────────┐     MCP Protocol     ┌─────────────────┐
│  MCP Client      │ ←──────────────────→ │  MCP Server      │
│  (Coding         │                      │  (Tool Provider)  │
│   Assistant)     │                      │                   │
│                  │  - List tools        │  Examples:        │
│  - Codex CLI     │  - Call tools        │  - GitHub API     │
│  - Claude Code   │  - Get resources     │  - Database       │
│  - Cursor        │  - Stream results    │  - File system    │
│                  │                      │  - Slack           │
└─────────────────┘                      └─────────────────┘
```

**Key MCP concepts:**

- **Client**: The coding assistant that connects to MCP servers (e.g., Codex CLI, Claude Code)
- **Server**: A service that exposes tools, resources, or prompts through the MCP protocol
- **Tools**: Functions the server makes available (e.g., "search_issues", "create_pr")
- **Resources**: Data the server exposes (e.g., file contents, database schemas)

**Why MCP matters:**

Without MCP, every coding assistant would need custom integrations for every external service. MCP standardizes this so a GitHub MCP server works with Codex, Claude Code, Cursor, and any other MCP-compatible client. You will use MCP extensively in Module 2 when working with Docker MCP Toolkit.

## Knowledge Check

1. What is the fundamental difference between an LLM and an AI agent?
2. Name three types of tools that a coding assistant might use during a development task.
3. In the MCP architecture, what is the role of the "client" and what is the role of the "server"?
4. Why can an LLM not run your tests on its own? What additional component does it need?
5. Give an example of when you would choose a CLI-based coding assistant over an IDE-integrated one.

## Key Takeaways

- An LLM is a text generation engine; an AI agent is an LLM plus tools plus a reasoning loop
- Tools are what give coding assistants the ability to read files, run commands, and interact with external services
- Coding assistants are AI agents specialized for software development, available as CLI tools, IDE integrations, and web platforms
- MCP is an open protocol that standardizes how AI clients connect to external tool providers
- Understanding these concepts is essential for using any coding assistant effectively and knowing its limitations

## Additional Resources

- [Model Context Protocol Specification](https://modelcontextprotocol.io/) - Official MCP documentation
- [OpenAI Codex Overview](https://developers.openai.com/codex/) - Codex product documentation
- [Anthropic Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) - Claude Code overview

## Next Steps

- **Next Lesson**: [Codex CLI Quickstart](02-codex-cli-quickstart.md) -- install Codex CLI and start using it

---
**Navigation**: [Module Overview](../module-overview.md) | [Next Lesson: Codex CLI Quickstart →](02-codex-cli-quickstart.md)
