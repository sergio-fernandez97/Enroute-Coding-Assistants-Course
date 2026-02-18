> **Last Updated**: 2026-02-17
> **Status**: Current

# Getting Started: Coding Assistants & AI-Agents

Welcome to the Coding Assistants & AI-Agents course. This guide walks you through everything you need to set up before diving into Module 1.

## Prerequisites Checklist

Before starting, verify you have the following skills and resources:

- [ ] **Programming experience** in Python, TypeScript, or JavaScript
- [ ] **Git proficiency** -- comfortable with clone, branch, commit, push, pull, and merge
- [ ] **GitHub account** -- you will use this for assignments, CI/CD, and the final challenge
- [ ] **Basic Docker knowledge** -- images, containers, and docker-compose

### Prerequisite Refresher Resources

If you need to brush up on any prerequisites:

- **Git & GitHub**: [Git & GitHub Tutorial for Beginners](https://www.youtube.com/playlist?list=PL4cUxeGkcC9goXbgTDQ0n_4TBzOO0ocPR) (Net Ninja)
- **Docker**: [Docker Crash Course Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hxjeEtdHFNYMtCpjNBm3h7) (Net Ninja)

## Environment Setup

### 1. Install Core Tools

| Tool | Version | Installation |
|------|---------|-------------|
| **Node.js** | 18+ | [nodejs.org](https://nodejs.org/) |
| **Python** | 3.10+ | [python.org](https://www.python.org/) |
| **Git** | 2.x+ | [git-scm.com](https://git-scm.com/) |
| **Docker Desktop** | Latest | [docker.com](https://www.docker.com/products/docker-desktop/) |
| **VS Code** (recommended) | Latest | [code.visualstudio.com](https://code.visualstudio.com/) |

### 2. Create Required Accounts

| Service | Purpose | Sign Up |
|---------|---------|---------|
| **OpenAI Platform** | Codex CLI, SDK, Cloud access | [platform.openai.com](https://platform.openai.com/) |
| **Anthropic Console** | Claude Code, Anthropic SDK | [console.anthropic.com](https://console.anthropic.com/) |
| **GitHub** | Version control, CI/CD | [github.com](https://github.com/) |

### 3. Install Codex CLI

```bash
npm install -g @openai/codex
```

Set your API key:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

Verify the installation:

```bash
codex --version
```

### 4. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Set your API key:

```bash
export ANTHROPIC_API_KEY="your-api-key-here"
```

Verify:

```bash
claude --version
```

### 5. Install Ollama (Module 4)

Ollama is used in Module 4. You can install it ahead of time or wait until that module.

- Download from [ollama.com](https://ollama.com/)
- Or on macOS: `brew install ollama`

## API Cost Expectations

Most exercises require minimal API usage. Estimated total API costs for the entire course are approximately **$10-30 USD** depending on usage patterns. Both OpenAI and Anthropic allow you to set spending limits on your accounts.

## Course Navigation

The course is organized into **4 modules** followed by a **final challenge**:

1. [Module 1: Codex CLI & IDE](../modules/module-01-codex-cli-and-ide/module-overview.md)
2. [Module 2: Codex Cloud & App](../modules/module-02-codex-cloud-and-app/module-overview.md)
3. [Module 3: Codex SDK & AI Agents](../modules/module-03-codex-sdk-and-ai-agents/module-overview.md)
4. [Module 4: Claude Code & Ollama](../modules/module-04-claude-code-and-ollama/module-overview.md)
5. [Final Challenge](../final-challenge/challenge-overview.md)

Each module contains:
- A **module overview** with objectives and outline
- **Lessons** with educational content and knowledge checks
- One graded **assignment**
- **Resources** and external links

## Tips for Success

- **Start assignments early.** Experimenting with AI tools takes iteration. Give yourself time to try different approaches.
- **Keep a development log.** Documenting your prompts and observations as you go makes the final challenge much easier.
- **Do not skip Module 1.** The foundational concepts and CLI skills are used throughout the rest of the course.
- **Use office hours.** Especially during the final challenge, early feedback saves significant time.

---

**Navigation**: [Syllabus](syllabus.md) | [Schedule](schedule.md) | [Grading Policy](grading-policy.md)
