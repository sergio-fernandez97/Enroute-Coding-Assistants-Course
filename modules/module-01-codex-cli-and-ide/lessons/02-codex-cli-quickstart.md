# Lesson 2: Codex CLI Quickstart

> **Module**: Module 1 -- Codex CLI & IDE
> **Estimated Time**: 45 minutes
> **Difficulty**: Beginner

## Overview

This lesson walks you through installing, configuring, and running your first tasks with OpenAI's Codex CLI. You will learn the core features, command-line options, slash commands, MCP integration, and how to create custom commands tailored to your workflow.

## Learning Objectives

- Install and configure Codex CLI with your OpenAI API key
- Use core features including interactive mode and autonomy levels
- Navigate command-line options and slash commands
- Set up MCP server connections
- Create and use custom commands

## Prerequisites

- Node.js 18+ installed
- An OpenAI API key
- Completed Lesson 1: Foundations of AI-Powered Development

## Content

### Section 1: Installation and Setup

**Install Codex CLI globally:**

```bash
npm install -g @openai/codex
```

**Set your API key:**

```bash
export OPENAI_API_KEY="sk-your-key-here"
```

Add this to your shell profile (`~/.zshrc` or `~/.bashrc`) to persist it.

**Verify the installation:**

```bash
codex --version
codex --help
```

**Run your first command:**

```bash
codex "Explain the structure of this project"
```

### Section 2: Features Overview

Codex CLI provides several key capabilities. See the full documentation at [Codex CLI Features](https://developers.openai.com/codex/cli/features).

**Autonomy Modes:**

| Mode | Behavior |
|------|----------|
| `suggest` | Suggests changes but does not apply them (safest) |
| `auto-edit` | Edits files automatically but asks before running commands |
| `full-auto` | Edits files and runs commands without asking (most autonomous) |

```bash
# Run in suggest mode (read-only)
codex --approval-mode suggest "Review this code for bugs"

# Run in full-auto mode
codex --approval-mode full-auto "Fix the failing tests"
```

**Sandboxed Execution:**

Codex CLI uses Git worktrees to create an isolated copy of your codebase. Changes are made in the worktree, and you approve them before they are applied to your main working directory.

### Section 3: Command-Line Options

Full reference: [Codex CLI Reference](https://developers.openai.com/codex/cli/reference)

**Common flags:**

```bash
# Specify a model
codex --model codex-mini-latest "Generate a REST API"

# Set the working directory
codex --cwd /path/to/project "Add tests for the auth module"

# Provide context files
codex --file src/auth.ts --file src/types.ts "Refactor auth to use JWT"

# Set approval mode
codex --approval-mode full-auto "Fix lint errors"

# Quiet mode (suppress interactive prompts)
codex --quiet "Generate a README"
```

### Section 4: Slash Commands

During an interactive Codex session, you can use slash commands. Full reference: [Slash Commands](https://developers.openai.com/codex/cli/slash-commands/)

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/model` | Switch the active model |
| `/approval` | Change the approval mode mid-session |
| `/undo` | Undo the last file change |
| `/diff` | Show pending changes |
| `/compact` | Compress conversation context |
| `/clear` | Clear the conversation |

### Section 5: MCP Integration

Codex CLI supports MCP (Model Context Protocol) servers, allowing it to connect to external tools and data sources.

**Configure MCP servers** by creating a `.codex/mcp.json` file in your project root:

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your-token-here"
      }
    }
  }
}
```

Once configured, Codex can use the tools exposed by those MCP servers (e.g., searching GitHub issues, creating pull requests).

### Section 6: Custom Commands

Custom commands let you define reusable prompt templates. See [Custom Prompts](https://developers.openai.com/codex/custom-prompts/).

**Create a custom command** by adding a markdown file to `.codex/commands/`:

```markdown
<!-- .codex/commands/review.md -->
Review the code changes in the current branch compared to main.
Focus on:
1. Potential bugs
2. Security issues
3. Performance concerns
4. Code style consistency

Provide a summary with severity ratings.
```

**Use the custom command:**

```bash
codex /review
```

## Exercise: First Codex Session

1. Install Codex CLI and set your API key
2. Navigate to any project directory
3. Run: `codex "Explain the structure of this project"`
4. Start an interactive session: `codex`
5. Try these slash commands: `/help`, `/model`, `/approval`
6. Create a custom command in `.codex/commands/explain.md` that asks Codex to explain a specific file

## Knowledge Check

1. What are the three autonomy modes in Codex CLI, and when would you use each?
2. How does Codex CLI isolate changes to protect your working directory?
3. What file do you create to configure MCP servers for Codex?
4. Where do custom command files go, and what format do they use?

## Key Takeaways

- Codex CLI installs via npm and requires an OpenAI API key
- Three autonomy modes (`suggest`, `auto-edit`, `full-auto`) let you control how much the agent can do independently
- Slash commands provide mid-session control over the agent's behavior
- MCP integration connects Codex to external tools through a standardized protocol
- Custom commands turn your common workflows into reusable, one-word prompts

## Additional Resources

- [Codex CLI Features](https://developers.openai.com/codex/cli/features) - Official documentation
- [Codex Custom Prompts](https://developers.openai.com/codex/custom-prompts/) - Custom commands guide
- [Codex CLI Reference](https://developers.openai.com/codex/cli/reference) - Full CLI reference
- [Codex Slash Commands](https://developers.openai.com/codex/cli/slash-commands/) - Slash command reference

## Next Steps

- **Practice**: Create 2-3 custom commands for tasks you do frequently
- **Next Lesson**: [CLI Patterns and Workflows](03-cli-patterns-and-workflows.md)

---
**Navigation**: [← Previous Lesson: Foundations](01-foundations-of-ai-powered-development.md) | [Module Overview](../module-overview.md) | [Next Lesson: CLI Patterns →](03-cli-patterns-and-workflows.md)
