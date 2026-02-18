# Lesson 2: Codex Cloud Platform

> **Module**: Module 2 -- Codex Cloud & App
> **Estimated Time**: 45 minutes
> **Difficulty**: Intermediate

## Overview

Codex Cloud is OpenAI's hosted platform for running Codex agents in sandboxed cloud environments. Unlike Codex CLI which runs on your local machine, Codex Cloud provides isolated containers, persistent task history, and native integrations with GitHub and Slack.

## Learning Objectives

- Explain the Codex Cloud execution model and how it differs from CLI
- Navigate the Codex Cloud environment and manage tasks
- Configure the GitHub integration for automated pull requests
- Configure the Slack integration for team notifications and task management

## Prerequisites

- Completed Lesson 1: Codex with Docker MCP Toolkit
- OpenAI account with Codex Cloud access
- GitHub account

## Content

### Section 1: Codex Cloud Features

**Sandboxed Execution**: Each task runs in an isolated Docker container with its own filesystem, network access, and installed dependencies. This means Codex Cloud can clone repos, install packages, run tests, and build projects without affecting your local machine.

**Persistent Task History**: Every task you run is saved with its full conversation, file changes, and command outputs. You can revisit past tasks, continue where you left off, or use them as reference.

**Task Management**: Codex Cloud provides a dashboard for managing tasks -- creating new ones, monitoring progress, reviewing results, and organizing by project or team.

### Section 2: GitHub Integration

The [GitHub integration](https://developers.openai.com/codex/integrations/github) allows Codex Cloud to:

- Clone your repositories directly
- Create branches and commits
- Open pull requests with AI-generated descriptions
- Comment on existing pull requests
- React to GitHub events (issues, PR comments)

**Setup:**

1. Navigate to Codex Cloud settings
2. Connect your GitHub account via OAuth
3. Select which repositories Codex can access
4. Configure permissions (read-only vs. read-write)

**Example use case**: Ask Codex Cloud to "implement the feature described in issue #42" and it will clone the repo, read the issue, implement the changes, run tests, and open a PR.

### Section 3: Slack Integration

The [Slack integration](https://developers.openai.com/codex/integrations/slack) enables:

- Sending task results to Slack channels
- Receiving task requests from Slack messages
- Progress notifications for long-running tasks
- Team collaboration on AI-assisted development

**Setup:**

1. Install the Codex Slack app in your workspace
2. Connect it to your Codex Cloud account
3. Configure which channels can trigger tasks
4. Set notification preferences

## Knowledge Check

1. What is the key architectural difference between Codex CLI and Codex Cloud?
2. Name three things Codex Cloud can do with the GitHub integration.
3. How does sandboxed execution in Codex Cloud protect your environment?
4. Give an example of how the Slack integration could be used in a team workflow.

## Key Takeaways

- Codex Cloud runs tasks in isolated Docker containers, providing safety and reproducibility
- The GitHub integration enables end-to-end development workflows from issue to pull request
- The Slack integration brings AI-assisted development into team communication channels
- Persistent task history allows you to review, continue, and learn from past interactions

## Additional Resources

- [Codex GitHub Integration](https://developers.openai.com/codex/integrations/github) - Official documentation
- [Codex Slack Integration](https://developers.openai.com/codex/integrations/slack) - Official documentation

## Next Steps

- **Practice**: Connect your GitHub account to Codex Cloud and run a task that creates a PR
- **Next Lesson**: [Codex App: Features and Workflows](03-codex-app-features-and-workflows.md)

---
**Navigation**: [← Previous Lesson: Docker MCP Toolkit](01-codex-with-docker-mcp-toolkit.md) | [Module Overview](../module-overview.md) | [Next Lesson: Codex App →](03-codex-app-features-and-workflows.md)
