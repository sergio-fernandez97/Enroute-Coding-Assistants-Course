# Lesson 3: Claude Code -- Features and Modes

> **Module**: Module 4 -- Claude Code & Ollama
> **Estimated Time**: 60 minutes
> **Difficulty**: Intermediate

## Overview

Claude Code is Anthropic's official command-line coding assistant. This lesson provides a comprehensive tour of its features, the hooks system for workflow customization, and its three operating modes: Default, Sub Agent, and Agent Team.

## Learning Objectives

- Use Claude Code's core features for development tasks
- Configure hooks to customize Claude Code's behavior
- Explain and apply the three operating modes (Default, Sub Agent, Agent Team)
- Compare Claude Code with Codex CLI

## Prerequisites

- Completed Lessons 1-2 of this module
- Claude Code installed and connected to Ollama or Anthropic API

## Content

### Section 1: Claude Code Features

Claude Code operates directly in your terminal and provides:

- **File operations**: Read, write, create, and edit files across your project
- **Shell execution**: Run commands, build projects, execute tests
- **Search**: Find files by name, search code by content
- **Git integration**: Stage, commit, create branches, generate diffs
- **MCP support**: Connect to external tools through MCP servers
- **Context management**: `/compact` to compress context, `/clear` to reset

**Basic usage:**

```bash
# Start an interactive session
claude

# Run a one-shot command
claude "Explain the architecture of this project"

# Specify files for context
claude "Refactor this file" --file src/auth.ts
```

### Section 2: Hooks

**Hooks** are custom scripts or commands that execute at specific points in Claude Code's workflow. They let you enforce rules, run validations, or trigger actions automatically.

**Types of hooks:**

| Hook | When It Runs |
|------|-------------|
| `PreToolUse` | Before Claude executes a tool (e.g., before writing a file) |
| `PostToolUse` | After Claude executes a tool |
| `Notification` | When Claude sends a notification |
| `Stop` | When Claude completes a task |

**Configuration** (in `~/.claude/hooks.json` or `.claude/hooks.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "scripts/validate-write.sh $FILE_PATH"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash",
        "command": "scripts/log-command.sh"
      }
    ]
  }
}
```

**Use cases for hooks:**

- Run a linter before every file write
- Log all shell commands for audit purposes
- Validate that sensitive files are not modified
- Send notifications when long tasks complete

### Section 3: Operating Modes

Claude Code supports three modes that determine how it approaches tasks:

**Default Mode**

The standard interactive mode. Claude Code responds to your prompts, uses tools as needed, and asks for approval on actions.

```bash
claude  # Starts in Default mode
```

**Sub Agent Mode**

In Sub Agent mode, Claude Code acts as a subordinate to another process or script. It receives structured instructions, executes them, and returns structured results. This is ideal for embedding Claude Code in automated pipelines.

```bash
claude --mode sub-agent "Analyze src/auth.ts and return a JSON summary of all exported functions"
```

**Agent Team Mode**

Agent Team mode enables multiple Claude Code instances to collaborate on a task. Each instance takes on a specific role (e.g., coder, reviewer, tester), and they coordinate through shared context.

```bash
# Start a team with defined roles
claude --mode agent-team \
  --team-config team.json \
  "Implement the feature described in FEATURE.md"
```

**Comparison of modes:**

| Aspect | Default | Sub Agent | Agent Team |
|--------|---------|-----------|------------|
| Interaction | Interactive | Programmatic | Collaborative |
| Best for | Daily development | Automation scripts | Complex multi-step tasks |
| Human involvement | High | Low | Low-Medium |
| Coordination | None | Parent process | Between agents |

### Section 4: Claude Code vs. Codex CLI

| Feature | Claude Code | Codex CLI |
|---------|------------|-----------|
| Provider | Anthropic | OpenAI |
| Models | Claude family | Codex/GPT family |
| Hooks | Yes | No (uses custom commands) |
| Agent modes | Default, Sub Agent, Agent Team | suggest, auto-edit, full-auto |
| MCP support | Yes | Yes |
| Local models | Yes (via Ollama) | No |
| Open source | Partially | Yes |

Both tools are powerful coding assistants. Claude Code's hooks and agent modes provide more workflow customization, while Codex CLI's open-source nature and full-auto sandboxing offer different advantages.

## Knowledge Check

1. What are hooks in Claude Code, and name two practical use cases?
2. Explain the difference between Default mode and Sub Agent mode.
3. When would you use Agent Team mode instead of Default mode?
4. Name two features where Claude Code and Codex CLI differ significantly.

## Key Takeaways

- Claude Code is a terminal-based coding assistant with file, shell, search, and git capabilities
- Hooks let you customize behavior at key points in the workflow (before/after tool use)
- Three modes serve different use cases: Default for daily work, Sub Agent for automation, Agent Team for collaboration
- Claude Code and Codex CLI have overlapping capabilities but different strengths

## Additional Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) - Official docs
- [Using Claude Code with Ollama](https://ollama.com/blog/claude) - Local model integration

## Next Steps

- **Next Lesson**: [Using the Anthropic SDK with Local Models](04-using-anthropic-sdk-with-local-models.md)

---
**Navigation**: [← Previous Lesson: Setting Up Ollama](02-setting-up-ollama.md) | [Module Overview](../module-overview.md) | [Next Lesson: Anthropic SDK →](04-using-anthropic-sdk-with-local-models.md)
