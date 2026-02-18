> **Last Updated**: 2026-02-17

# Claude Code Cheatsheet

## Installation

```bash
npm install -g @anthropic-ai/claude-code
export ANTHROPIC_API_KEY="sk-ant-..."
```

## Basic Commands

```bash
claude                           # Interactive session
claude "your prompt"             # One-shot command
claude --help                    # Show help
claude --version                 # Show version
```

## Modes

| Mode | Usage | Best For |
|------|-------|----------|
| Default | `claude` | Daily interactive development |
| Sub Agent | `claude --mode sub-agent` | Automated pipelines |
| Agent Team | `claude --mode agent-team` | Multi-agent collaboration |

## Slash Commands

| Command | Action |
|---------|--------|
| `/help` | Show commands |
| `/compact` | Compress context |
| `/clear` | Clear conversation |
| `/model` | Switch model |

## Hooks Configuration

`~/.claude/hooks.json` or `.claude/hooks.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Write", "command": "scripts/validate.sh $FILE_PATH" }
    ],
    "PostToolUse": [
      { "matcher": "Bash", "command": "scripts/log.sh" }
    ]
  }
}
```

## Hook Types

| Hook | Trigger |
|------|---------|
| `PreToolUse` | Before a tool executes |
| `PostToolUse` | After a tool executes |
| `Notification` | On notification |
| `Stop` | On task completion |

## Connect to Ollama

```bash
export ANTHROPIC_BASE_URL="http://localhost:11434/v1"
export ANTHROPIC_MODEL="llama3.2"
claude "Hello"
```

## MCP Configuration

`.claude/mcp.json`:

```json
{
  "servers": {
    "name": {
      "command": "npx",
      "args": ["-y", "@mcp/server-name"]
    }
  }
}
```

---
**Navigation**: [Codex CLI Cheatsheet](codex-cli-cheatsheet.md)
