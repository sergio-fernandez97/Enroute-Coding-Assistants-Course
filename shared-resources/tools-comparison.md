> **Last Updated**: 2026-02-17

# Coding Assistant Tools Comparison

A comparison of the primary coding assistants covered in this course.

## Core Tools Covered

| Feature | Codex CLI | Codex Cloud | Codex App | Claude Code |
|---------|-----------|-------------|-----------|-------------|
| **Provider** | OpenAI | OpenAI | OpenAI | Anthropic |
| **Interface** | Terminal | Cloud sandbox | Web UI | Terminal |
| **Open Source** | Yes | No | No | Partially |
| **Autonomy Modes** | suggest, auto-edit, full-auto | full-auto | full-auto | Default, Sub Agent, Agent Team |
| **MCP Support** | Yes | Yes | Yes | Yes |
| **Hooks** | No (custom commands) | No | No | Yes |
| **Local Models** | No | No | No | Yes (via Ollama) |
| **GitHub Integration** | Via MCP/Actions | Native | Native | Via MCP |
| **Slack Integration** | No | Native | Native | Via MCP |
| **Sandbox** | Git worktree | Docker container | Docker container | None (direct) |
| **SDK** | TypeScript | N/A | N/A | Python, TypeScript |
| **Pricing** | API usage | API usage | API usage | API usage |

## Other Notable Tools (Not Covered in Depth)

| Tool | Provider | Type | Key Strength |
|------|----------|------|-------------|
| GitHub Copilot | GitHub/Microsoft | IDE extension | Inline completions, deep IDE integration |
| Cursor | Cursor Inc. | AI-native IDE | Multi-file editing, built-in chat |
| Windsurf | Codeium | AI IDE | Flows, Cascade agent |
| Ollama | Ollama | Local model runtime | Run models locally, free |

## Choosing the Right Tool

- **For CLI-first workflows**: Codex CLI or Claude Code
- **For cloud/team collaboration**: Codex Cloud + Codex App
- **For programmatic automation**: Codex SDK or Anthropic SDK
- **For local/private development**: Claude Code + Ollama
- **For IDE integration**: GitHub Copilot or Cursor

---
**Navigation**: [Glossary](glossary.md) | [Best Practices](best-practices/) | [Cheatsheets](cheatsheets/)
