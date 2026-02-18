# Lesson 2: Setting Up Ollama

> **Module**: Module 4 -- Claude Code & Ollama
> **Estimated Time**: 30 minutes
> **Difficulty**: Beginner

## Overview

This hands-on lesson walks you through installing Ollama, downloading models, and connecting Claude Code to use Ollama as its model backend.

## Learning Objectives

- Install Ollama on your operating system
- Download and manage language models
- Connect Claude Code with Ollama
- Verify the setup works correctly

## Prerequisites

- Computer with at least 8 GB RAM (16 GB recommended)
- Completed Lesson 1

## Content

### Section 1: Install Ollama

**macOS:**

```bash
brew install ollama
# Or download from https://ollama.com/download
```

**Linux:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Windows:**

Download from [ollama.com/download](https://ollama.com/download).

**Verify:**

```bash
ollama --version
```

### Section 2: Download Models

```bash
# Download a model
ollama pull llama3.2

# List available models
ollama list

# Run a model interactively
ollama run llama3.2

# Remove a model
ollama rm llama3.2
```

**Recommended models for development:**

| Model | Size | Use Case |
|-------|------|----------|
| `llama3.2` | 2 GB | Fast, general purpose |
| `qwen2.5-coder` | 4-8 GB | Code-focused |
| `codellama` | 4-7 GB | Code generation |
| `mistral` | 4 GB | General purpose, fast |

### Section 3: Connect Claude Code with Ollama

See the official guide: [Using Claude Code with Ollama](https://ollama.com/blog/claude)

**Step 1: Start the Ollama server**

```bash
ollama serve
```

This starts the API server on `http://localhost:11434`.

**Step 2: Configure Claude Code**

Set the environment variables to point Claude Code at your Ollama instance:

```bash
export ANTHROPIC_BASE_URL="http://localhost:11434/v1"
export ANTHROPIC_MODEL="llama3.2"
```

**Step 3: Verify the connection**

```bash
claude "Hello, what model are you running?"
```

### Section 4: Managing Models

```bash
# Check running models
ollama ps

# Show model details
ollama show llama3.2

# Copy a model with custom settings
ollama cp llama3.2 my-custom-model

# Check disk usage
ollama list
```

## Knowledge Check

1. What command do you use to download a new model in Ollama?
2. What URL does the Ollama server run on by default?
3. How do you connect Claude Code to use a local Ollama model?
4. Which model would you choose for code-focused tasks, and why?

## Key Takeaways

- Ollama installs easily on macOS, Linux, and Windows
- Models are downloaded with `ollama pull` and managed with `ollama list/rm/show`
- Claude Code connects to Ollama through environment variables pointing at the local API
- Choose models based on your use case and available hardware

## Additional Resources

- [Using Claude Code with Ollama](https://ollama.com/blog/claude) - Official setup guide
- [Ollama Model Library](https://ollama.com/library) - Browse available models

## Next Steps

- **Practice**: Download 2-3 models and compare their speed and quality on a coding task
- **Next Lesson**: [Claude Code: Features and Modes](03-claude-code-features-and-modes.md)

---
**Navigation**: [← Previous Lesson: Introduction](01-introduction-to-ollama-and-local-models.md) | [Module Overview](../module-overview.md) | [Next Lesson: Claude Code →](03-claude-code-features-and-modes.md)
