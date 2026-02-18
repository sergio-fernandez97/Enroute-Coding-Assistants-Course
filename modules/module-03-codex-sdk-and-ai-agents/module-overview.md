# Module 3: Codex SDK & AI Agents

> **Last Updated**: 2026-02-17
> **Status**: Current
> **Tools Version**: Codex TypeScript SDK, OpenAI Agents SDK (Python)

## Module Description

This module takes you from using Codex interactively to using it programmatically. You will learn the Codex TypeScript SDK for embedding Codex capabilities into your own scripts and tools, then progress to building AI agent workflows using the OpenAI Agents SDK -- first with a single agent, then orchestrating multiple agents that collaborate on complex development tasks.

By the end of this module, you will be able to build custom AI-powered development tools and multi-agent pipelines that automate workflows like code review, testing, and documentation generation.

## Module Objectives

By the end of this module, you will be able to:

- Use the Codex TypeScript SDK to call the agent programmatically with streaming, structured output, and image attachments
- Configure sandbox settings and working directory controls for safe agent execution
- Build a single-agent workflow using the Agents SDK with custom tools and guardrails
- Design and implement a multi-agent workflow where specialized agents collaborate on a task
- Evaluate when to use single-agent vs. multi-agent architectures

## Prerequisites

- **Knowledge**: TypeScript/JavaScript and Python, async programming patterns, API design
- **Tools**: Node.js 18+, Python 3.10+, OpenAI API key
- **Completed Modules**: Module 1, Module 2

## Estimated Time to Complete

~1 week (3 hours of instructional content plus assignment work)

## Module Outline

### Lessons

1. **[Codex SDK Features](lessons/01-codex-sdk-features.md)** - Calling the agent programmatically, streaming, structured output, images, sandbox controls _(~60 min)_
2. **[Building Single-Agent Workflows](lessons/02-building-single-agent-workflows.md)** - Using the Agents SDK to build autonomous coding agents with tools and guardrails _(~60 min)_
3. **[Building Multi-Agent Workflows](lessons/03-building-multi-agent-workflows.md)** - Orchestrating multiple agents for complex development tasks _(~60 min)_

### Module Assignment

**[Multi-Agent Development Pipeline](assignment.md)** - Build a multi-agent workflow using the Codex SDK that automates a real development task. _(Due: End of Week 4)_

## Module Resources

- [Codex TypeScript SDK](https://github.com/openai/codex/tree/main/sdk/typescript) - Official SDK source code and README
- [Use Codex with Agents SDK](https://developers.openai.com/codex/guides/agents-sdk/) - Official integration guide
- [Building Consistent Workflows with Codex CLI & Agents SDK](https://github.com/openai/openai-cookbook/blob/main/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk.ipynb) - Cookbook notebook

## Success Criteria

- [ ] Write a TypeScript script that calls the Codex agent with streaming responses and structured output
- [ ] Build a single-agent workflow with custom tools that completes a development task autonomously
- [ ] Implement a multi-agent system where at least two agents collaborate on a task
- [ ] Document the agent architectures and design decisions in your assignment report

## What's Next

After completing this module, you will be ready for **[Module 4: Claude Code & Ollama](../module-04-claude-code-and-ollama/module-overview.md)**, where you will explore Anthropic's Claude Code and learn to run models locally with Ollama.

---
**Instructor Notes**: This module requires programming proficiency in both TypeScript and Python. Students who are only comfortable in one language may need additional support. Consider pairing students or providing starter code for the less familiar language.
