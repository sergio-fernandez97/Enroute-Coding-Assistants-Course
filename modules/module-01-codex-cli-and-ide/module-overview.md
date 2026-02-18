# Module 1: Codex CLI & IDE

> **Last Updated**: 2026-02-17
> **Status**: Current
> **Tools Version**: OpenAI Codex CLI (latest stable)

## Module Description

This module introduces you to OpenAI's Codex, a coding assistant available as both a command-line interface (CLI) tool and an IDE integration. Before diving into Codex itself, you will build a solid conceptual foundation: understanding the difference between large language models and AI agents, learning what tools and coding assistants are in this landscape, and grasping the Model Context Protocol (MCP) that enables rich integrations between AI models and external systems.

From there, you will move into hands-on work with Codex CLI -- installing and configuring it, mastering its features and slash commands, and setting up custom commands tailored to your workflow. You will learn repeatable CLI patterns for everyday development tasks such as exploring unfamiliar codebases, fixing failing tests, refactoring safely, and generating pull request summaries.

The module culminates with two advanced topics: integrating Codex into CI/CD pipelines through GitHub Actions (including self-healing pipelines and automated code review), and developing systematic debugging strategies that leverage Codex as a thinking partner.

## Module Objectives

By the end of this module, you will be able to:

- Distinguish between large language models, AI agents, tools, and coding assistants, and explain how they relate to one another
- Install, configure, and operate Codex CLI including custom commands, slash commands, and MCP integrations
- Apply CLI workflow patterns to common development tasks such as codebase exploration, test fixing, refactoring, and PR summarization
- Integrate Codex into GitHub Actions for automated code review and self-healing CI/CD pipelines
- Use systematic debugging strategies with Codex to diagnose and resolve code issues efficiently

## Prerequisites

- **Knowledge**: Programming experience in Python, TypeScript, or JavaScript; familiarity with the command line; basic understanding of Git and version control
- **Tools**: Git, a GitHub account, Docker, Node.js (v18+), a terminal, and an OpenAI API key
- **Completed Modules**: None (this is the first module)

## Estimated Time to Complete

~2 weeks (approximately 4-5 hours of lesson content plus assignment work)

## Module Outline

### Lessons

1. **[Foundations of AI-Powered Development](lessons/01-foundations-of-ai-powered-development.md)** - Understand the conceptual landscape: LLMs vs. AI agents, what tools are, what coding assistants do, and how MCP connects them _(~60 min)_
2. **[Codex CLI Quickstart](lessons/02-codex-cli-quickstart.md)** - Install Codex CLI, explore its features, configure custom commands, and learn slash commands and MCP integration _(~45 min)_
3. **[CLI Patterns and Workflows](lessons/03-cli-patterns-and-workflows.md)** - Master repeatable patterns for codebase exploration, test fixing, safe refactoring, and PR summary generation _(~45 min)_
4. **[CI/CD Integration with GitHub Actions](lessons/04-cicd-integration-with-github-actions.md)** - Build self-healing pipelines, automate code review with Codex, and auto-fix CI failures _(~60 min)_
5. **[Debugging Strategies with Codex](lessons/05-debugging-strategies-with-codex.md)** - Develop systematic approaches to debugging with Codex as a diagnostic partner _(~30 min)_

### Module Assignment

**[Codex CLI Workflow Challenge](assignment.md)** - Demonstrate end-to-end proficiency with Codex CLI by setting up a project, applying CLI patterns, integrating with CI/CD, and debugging issues. _(Due: End of Week 2)_

### Additional Components

- **[Discussion](discussions/discussion-01-ai-coding-future.md)**: The Future of AI-Assisted Development

## Module Resources

- [Codex CLI Features](https://developers.openai.com/codex/cli/features) - Official feature documentation
- [Codex Custom Prompts](https://developers.openai.com/codex/custom-prompts/) - Guide to custom commands
- [Codex CLI Reference](https://developers.openai.com/codex/cli/reference) - Complete command-line options
- [Codex Slash Commands](https://developers.openai.com/codex/cli/slash-commands/) - Slash command reference
- [Build Code Review with Codex SDK](https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk) - Cookbook example
- [Auto-fix GitHub Actions with Codex](https://developers.openai.com/cookbook/examples/codex/autofix-github-actions/) - Cookbook example
- [Model Context Protocol Specification](https://modelcontextprotocol.io/) - MCP documentation

## Success Criteria

You have successfully completed this module when you can:

- [ ] Explain the difference between an LLM, an AI agent, a tool, and a coding assistant
- [ ] Set up Codex CLI from scratch and configure it with custom commands
- [ ] Use Codex CLI to explore an unfamiliar codebase and summarize its architecture
- [ ] Fix a failing test using Codex CLI with minimal manual intervention
- [ ] Create a GitHub Actions workflow that uses Codex for automated code review
- [ ] Apply a systematic debugging process with Codex to resolve an unfamiliar bug

## What's Next

After completing this module, you will be ready for **[Module 2: Codex Cloud & App](../module-02-codex-cloud-and-app/module-overview.md)**, where you will learn about Codex's cloud-based capabilities, Docker MCP Toolkit, and the Codex App interface.

---
**Instructor Notes**: This module assumes students have programming experience but no prior exposure to AI coding assistants. The foundational lesson (Lesson 1) is critical for establishing shared vocabulary used throughout the course.
