# Lesson 4: Using the Anthropic SDK with Local Models

> **Module**: Module 4 -- Claude Code & Ollama
> **Estimated Time**: 45 minutes
> **Difficulty**: Intermediate

## Overview

This lesson teaches you to build applications using the Anthropic SDK (Python and JavaScript/TypeScript) that connect to locally served models through Ollama. You will learn the SDK patterns for chat completions, tool use, and streaming.

## Learning Objectives

- Install and configure the Anthropic SDK for Python and JavaScript
- Connect the SDK to a local Ollama instance
- Build chat completion, tool-use, and streaming applications
- Handle errors and manage conversations programmatically

## Prerequisites

- Ollama installed with at least one model (Lesson 2)
- Python 3.10+ or Node.js 18+

## Content

### Section 1: Python SDK Setup

```bash
pip install anthropic
```

**Connect to Ollama:**

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # Ollama does not require a real key
)

response = client.messages.create(
    model="llama3.2",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Write a Python function to validate email addresses."}
    ],
)

print(response.content[0].text)
```

### Section 2: JavaScript/TypeScript SDK Setup

```bash
npm install @anthropic-ai/sdk
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "http://localhost:11434/v1",
  apiKey: "ollama",
});

async function main() {
  const response = await client.messages.create({
    model: "llama3.2",
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Write a TypeScript function to parse CSV files." },
    ],
  });

  console.log(response.content[0].text);
}

main();
```

### Section 3: Streaming Responses

**Python:**

```python
with client.messages.stream(
    model="llama3.2",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Explain async/await in Python."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

**JavaScript:**

```typescript
const stream = await client.messages.stream({
  model: "llama3.2",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Explain promises in JavaScript." }],
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}
```

### Section 4: Tool Use with Local Models

```python
import json

tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a location.",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City name"},
            },
            "required": ["location"],
        },
    }
]

response = client.messages.create(
    model="llama3.2",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Madrid?"}],
)

# Check if the model wants to use a tool
for block in response.content:
    if block.type == "tool_use":
        print(f"Tool call: {block.name}({json.dumps(block.input)})")
```

**Note**: Tool use support varies by model. Larger models (8B+) generally handle tool use better than smaller ones.

## Knowledge Check

1. How do you point the Anthropic SDK at a local Ollama instance?
2. What is the key difference between the Python and JavaScript streaming APIs?
3. Why might tool use work better with larger local models?
4. What `api_key` value do you use when connecting to Ollama?

## Key Takeaways

- The Anthropic SDK works with Ollama by changing the `base_url` to the local server
- Both Python and JavaScript SDKs support chat completions, streaming, and tool use
- Streaming provides real-time output, essential for interactive applications
- Tool use capability depends on the model; test with your chosen local model

## Additional Resources

- [Anthropic SDK for Python](https://github.com/anthropics/anthropic-sdk-python) - Official Python SDK
- [Anthropic SDK for TypeScript](https://github.com/anthropics/anthropic-sdk-node) - Official TypeScript SDK
- [Ollama API Documentation](https://github.com/ollama/ollama/blob/main/docs/api.md) - Ollama API reference

## Next Steps

- **Assignment**: [Local AI Development Environment](../assignment.md)

---
**Navigation**: [← Previous Lesson: Claude Code](03-claude-code-features-and-modes.md) | [Module Overview](../module-overview.md)
