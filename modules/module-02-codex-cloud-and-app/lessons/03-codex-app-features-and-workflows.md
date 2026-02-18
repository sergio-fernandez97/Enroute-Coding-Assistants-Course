# Lesson 3: Codex App -- Features and Workflows

> **Module**: Module 2 -- Codex Cloud & App
> **Estimated Time**: 45 minutes
> **Difficulty**: Intermediate

## Overview

The Codex App is the web-based interface for interacting with Codex agents. It provides a graphical way to manage tasks, configure workflows, set up automations, and use worktrees for parallel development. This lesson tours the interface and teaches you to use its key features.

## Learning Objectives

- Navigate the Codex App interface
- Create and manage workflows for multi-step tasks
- Configure automations that trigger on events
- Understand and use worktrees for parallel development

## Prerequisites

- Completed Lessons 1-2 of this module
- Codex Cloud account with app access

## Content

### Section 1: Codex App Overview

The Codex App ([comprehensive guide](https://www.news.aakashg.com/p/openai-codex-guide)) surfaces all Codex Cloud capabilities through a web interface:

- **Task Dashboard**: View, create, and manage development tasks
- **Code Editor**: Review and approve file changes in-browser
- **Conversation View**: See the full agent conversation with tool calls and results
- **Repository Browser**: Navigate connected repositories

### Section 2: Workflows

A **workflow** in Codex App is a multi-step task template that you can reuse. Workflows let you define a sequence of operations that the agent performs.

**Example workflow -- Feature Implementation:**

1. Read the GitHub issue for requirements
2. Create a feature branch
3. Implement the feature
4. Write tests
5. Run the test suite
6. Create a pull request with a descriptive summary

You create workflows through the App interface and can trigger them manually or automatically.

### Section 3: Automations

**Automations** trigger Codex tasks in response to events without human intervention:

- **On PR opened**: Automatically run a code review
- **On issue created**: Generate an implementation plan
- **On CI failure**: Attempt an auto-fix
- **On schedule**: Run daily security scans or dependency checks

Automations combine the power of Codex with event-driven architecture, enabling continuous AI-assisted development.

### Section 4: Worktrees

**Worktrees** in the Codex App allow you to work on multiple tasks in parallel, each in its own isolated environment:

- Each worktree has its own branch, file changes, and conversation
- You can switch between worktrees without losing context
- Changes in one worktree do not affect others
- When a task is complete, you merge the worktree's changes back

This is analogous to Git worktrees but managed through the Codex Cloud infrastructure.

## Knowledge Check

1. What is a workflow in Codex App, and how does it differ from a single task?
2. Give two examples of automations you could set up in Codex App.
3. How do worktrees enable parallel development?
4. What advantage does the Codex App web interface have over the CLI for team collaboration?

## Key Takeaways

- The Codex App provides a graphical interface to all Codex Cloud capabilities
- Workflows define reusable multi-step task templates
- Automations trigger tasks in response to events like PR creation or CI failures
- Worktrees enable parallel development with isolated environments for each task
- The App is particularly valuable for team collaboration and task management

## Additional Resources

- [OpenAI Codex Guide](https://www.news.aakashg.com/p/openai-codex-guide) - Comprehensive walkthrough of Codex App features

## Next Steps

- **Practice**: Create a workflow in Codex App for a common development task
- **Assignment**: [Cloud-Enabled Development Workflow](../assignment.md)

---
**Navigation**: [← Previous Lesson: Codex Cloud](02-codex-cloud-platform.md) | [Module Overview](../module-overview.md)
