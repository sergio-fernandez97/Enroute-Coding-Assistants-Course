> **Last Updated**: 2026-02-17

# Codex CLI Cheatsheet

## Installation

```bash
npm install -g @openai/codex
export OPENAI_API_KEY="sk-..."
```

## Basic Commands

```bash
codex "your prompt"              # One-shot command
codex                            # Interactive session
codex --help                     # Show help
codex --version                  # Show version
```

## Flags

```bash
--approval-mode suggest|auto-edit|full-auto
--model codex-mini-latest
--cwd /path/to/project
--file src/auth.ts               # Add context file
--quiet                          # Suppress interactive prompts
```

## Slash Commands (Interactive)

| Command | Action |
|---------|--------|
| `/help` | Show commands |
| `/model` | Switch model |
| `/approval` | Change approval mode |
| `/undo` | Undo last change |
| `/diff` | Show pending changes |
| `/compact` | Compress context |
| `/clear` | Clear conversation |

## Autonomy Modes

| Mode | File Edits | Commands |
|------|-----------|----------|
| `suggest` | No | No |
| `auto-edit` | Yes | Ask first |
| `full-auto` | Yes | Yes |

## Custom Commands

Place markdown files in `.codex/commands/`:

```bash
codex /my-command    # Runs .codex/commands/my-command.md
```

## MCP Configuration

`.codex/mcp.json`:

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
**Navigation**: [Claude Code Cheatsheet](claude-code-cheatsheet.md)
