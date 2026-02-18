> **Last Updated**: 2026-02-17

# Glossary of Terms

Key terms used throughout the Coding Assistants & AI-Agents course, organized alphabetically.

---

### AI Agent
A software system that uses an LLM in a reason-act-observe loop to autonomously perform multi-step tasks. Agents can use tools, iterate on results, and make decisions without continuous human guidance.

### Anthropic SDK
The official Python and TypeScript libraries from Anthropic for programmatic access to Claude models. Supports chat completions, tool use, structured output, and streaming.

### CI/CD (Continuous Integration / Continuous Deployment)
Automated practices where code changes are built, tested, and deployed through a pipeline. In this course, refers to GitHub Actions workflows that incorporate coding assistants.

### CLI (Command-Line Interface)
A text-based interface for interacting with software. Codex CLI and Claude Code are both CLI-based coding assistants.

### Claude Code
Anthropic's official command-line coding assistant. Supports hooks, multiple operating modes (Default, Sub Agent, Agent Team), MCP integration, and works with both cloud and local models.

### Codex
OpenAI's family of AI-powered coding tools: Codex CLI, Codex Cloud, Codex App, and Codex SDK.

### Codex App
The web-based interface for Codex with task management, workflows, automations, and worktrees.

### Codex CLI
OpenAI's open-source command-line coding assistant with multiple autonomy modes (suggest, auto-edit, full-auto) and sandboxed execution via Git worktrees.

### Codex Cloud
OpenAI's cloud execution environment where each task runs in an isolated Docker container with GitHub and Slack integrations.

### Codex SDK
The TypeScript SDK for building applications on Codex. Supports programmatic agent calls, streaming, structured output, and sandbox controls.

### Context Window
The maximum amount of text (in tokens) a model can process in a single interaction. Managing context is critical when working with large codebases.

### Docker
A platform for running applications in isolated containers. Used for MCP server deployment and Codex Cloud sandboxes.

### Function Calling
A capability where the model requests execution of predefined tools with structured arguments, enabling interaction with external systems.

### GitHub Actions
GitHub's CI/CD platform for automating workflows triggered by repository events.

### Git Worktree
A Git feature allowing multiple working directories from the same repository. Codex CLI uses worktrees for safe, isolated changes.

### Guardrails
Validation checks that run before or after agent execution to ensure safety. Supported by the Agents SDK.

### Hooks
Custom scripts that execute at specific points in a coding assistant's workflow (e.g., before file writes, after commands). Supported by Claude Code.

### LLM (Large Language Model)
A neural network trained on text data that generates, analyzes, and transforms text. Powers all coding assistants in this course.

### MCP (Model Context Protocol)
An open protocol standardizing how AI applications connect to external tools and data sources. Follows a client-server architecture.

### MCP Server
A service exposing tools, resources, or prompts through MCP. Can run locally or in Docker containers.

### Multi-Agent Workflow
An architecture where multiple specialized agents collaborate on a task, each handling a specific role.

### Ollama
An open-source tool for running language models locally, providing an OpenAI-compatible API.

### Prompt Engineering
The practice of crafting inputs to get desired behavior from language models.

### Sandbox
An isolated execution environment for safe code execution. Codex Cloud uses Docker containers; Codex CLI uses Git worktrees.

### SDK (Software Development Kit)
Libraries and tools for building applications on a platform. The Codex SDK and Anthropic SDK provide programmatic AI access.

### Slash Commands
Special `/` commands that control a coding assistant mid-session (e.g., `/help`, `/model`, `/compact`).

### Structured Output
A feature constraining model responses to follow a specific schema (typically JSON), ensuring parseable output.

### Tool Use
The ability of an agent to invoke external functions during execution, enabling file operations, command execution, and API calls.

### Worktree
See **Git Worktree**.

---
**Navigation**: [Tools Comparison](tools-comparison.md) | [Best Practices](best-practices/) | [Cheatsheets](cheatsheets/)
