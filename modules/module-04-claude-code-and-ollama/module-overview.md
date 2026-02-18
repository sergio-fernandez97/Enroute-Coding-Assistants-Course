# Module 4: Claude Code & Ollama

> **Last Updated**: 2026-02-17
> **Status**: Current
> **Tools Version**: Claude Code (latest), Ollama 0.6.x

## Module Description

This module introduces two tools that form a local-first AI development workflow: Ollama for running language models locally, and Claude Code as Anthropic's command-line coding assistant. You will learn why organizations need local model deployment (security, cost, governance, resilience), how to set up and manage Ollama, and how to use Claude Code's features including its hooks system and operating modes (Default, Sub Agent, Agent Team).

The module concludes with hands-on experience using the Anthropic SDK in both Python and JavaScript to build applications powered by locally served models.

## Module Objectives

By the end of this module, you will be able to:

- Explain the strategic reasons for running local models and evaluate when local models are preferable to cloud alternatives
- Install, configure, and manage Ollama and local language models
- Use Claude Code's features, hooks, and modes (Default, Sub Agent, Agent Team)
- Build applications using the Anthropic SDK (Python and JavaScript) with locally served models
- Design a local AI-powered development pipeline combining Ollama and Claude Code

## Prerequisites

- **Knowledge**: Command line proficiency, Python or JavaScript, API concepts
- **Tools**: Computer with 8+ GB RAM (16 GB recommended), Node.js 18+, Python 3.10+
- **Completed Modules**: Module 1, Module 2, Module 3

## Estimated Time to Complete

~1 week (~3 hours of instructional content plus assignment work)

## Module Outline

### Lessons

1. **[Introduction to Ollama and Local Models](lessons/01-introduction-to-ollama-and-local-models.md)** - Why local models matter and when to use them _(~45 min)_
2. **[Setting Up Ollama](lessons/02-setting-up-ollama.md)** - Install Ollama, download models, connect Claude Code _(~30 min)_
3. **[Claude Code: Features and Modes](lessons/03-claude-code-features-and-modes.md)** - Features, hooks, Default/Sub Agent/Agent Team modes _(~60 min)_
4. **[Using the Anthropic SDK with Local Models](lessons/04-using-anthropic-sdk-with-local-models.md)** - Build applications in Python and JavaScript _(~45 min)_

### Module Assignment

**[Local AI Development Environment](assignment.md)** - Set up Ollama, configure Claude Code, and build an application using the Anthropic SDK. _(Due: End of Week 5)_

## Module Resources

- [Ollama Official Documentation](https://ollama.com/)
- [Using Claude Code with Ollama](https://ollama.com/blog/claude) - Official blog post
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic SDK for Python](https://github.com/anthropics/anthropic-sdk-python)
- [Anthropic SDK for TypeScript](https://github.com/anthropics/anthropic-sdk-node)

## Success Criteria

- [ ] Articulate business and technical reasons for running models locally
- [ ] Install Ollama and manage multiple local models
- [ ] Configure Claude Code with Ollama and use hooks and modes effectively
- [ ] Write Python and JavaScript applications connecting to local models via the Anthropic SDK
- [ ] Complete the module assignment with proper documentation

## What's Next

After completing this module, you will be ready for the **[Final Challenge](../../final-challenge/challenge-overview.md)**, the capstone project integrating everything you have learned across all four modules.

---
**Instructor Notes**: This module requires local model downloads (several GB). Ensure lab environments have sufficient disk space and RAM. Consider pre-downloading models for environments with limited bandwidth.
