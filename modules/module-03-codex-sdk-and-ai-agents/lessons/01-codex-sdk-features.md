# Lesson 1: Codex SDK Features

> **Module**: Module 3 -- Codex SDK & AI Agents
> **Estimated Time**: 60 minutes
> **Difficulty**: Intermediate

## Overview

The Codex TypeScript SDK (`@openai/codex`) lets you call the Codex agent programmatically from your own scripts, tools, and pipelines. This lesson covers the core SDK features: calling the agent, streaming responses, structured output, attaching images, working directory controls, and sandbox configuration.

## Learning Objectives

- Install the Codex SDK and make basic agent calls
- Stream responses for real-time feedback
- Define output schemas for structured, parseable responses
- Attach images for multimodal workflows
- Configure working directories and sandbox settings for safe execution

## Prerequisites

- TypeScript/JavaScript proficiency
- Node.js 18+ installed
- OpenAI API key configured

## Content

### Section 1: Installation and Basic Usage

```bash
npm install @openai/codex
```

**Basic call:**

```typescript
import Codex from "@openai/codex";

const client = new Codex();

async function main() {
  const response = await client.run({
    prompt: "Create a utility function that validates email addresses using a regex.",
  });
  console.log(response.output);
}

main();
```

### Section 2: Streaming Responses

Streaming provides real-time feedback as the agent works, essential for long-running tasks:

```typescript
const stream = await client.run({
  prompt: "Refactor the auth module to use JWT tokens.",
  stream: true,
  workDir: "./my-project",
});

for await (const event of stream) {
  if (event.type === "text") {
    process.stdout.write(event.content);
  } else if (event.type === "file_change") {
    console.log(`\nModified: ${event.path}`);
  } else if (event.type === "command") {
    console.log(`\nRunning: ${event.command}`);
  }
}
```

### Section 3: Structured Output

Define a JSON Schema to constrain the agent's response format:

```typescript
const reviewSchema = {
  type: "object",
  properties: {
    summary: { type: "string" },
    issues: {
      type: "array",
      items: {
        type: "object",
        properties: {
          severity: { type: "string", enum: ["critical", "warning", "info"] },
          file: { type: "string" },
          message: { type: "string" },
        },
        required: ["severity", "file", "message"],
      },
    },
    score: { type: "number", minimum: 0, maximum: 10 },
  },
  required: ["summary", "issues", "score"],
};

const response = await client.run({
  prompt: "Review src/auth.ts for security vulnerabilities.",
  outputSchema: reviewSchema,
});

// response.output is typed according to the schema
console.log(`Score: ${response.output.score}/10`);
```

### Section 4: Attaching Images

Codex supports multimodal input for tasks like implementing UIs from mockups:

```typescript
import * as fs from "fs";

const imageBuffer = fs.readFileSync("./mockup.png");

const response = await client.run({
  prompt: "Implement this UI mockup as a React component using Tailwind CSS.",
  images: [
    {
      type: "base64",
      data: imageBuffer.toString("base64"),
      mediaType: "image/png",
    },
  ],
});
```

### Section 5: Working Directory and Sandbox Controls

```typescript
import * as path from "path";

const response = await client.run({
  prompt: "Add input validation to all API route handlers.",
  workDir: path.resolve("./my-project"),
  sandbox: {
    networkAccess: true,
    allowedCommands: ["npm install", "npm test", "npx tsc"],
    writableDirectories: ["./src", "./node_modules"],
    timeout: 120000,
  },
  autonomy: "auto-edit",  // suggest | auto-edit | full-auto
});
```

**Autonomy levels:**

| Level | File Edits | Command Execution |
|-------|-----------|-------------------|
| `suggest` | No (read-only) | No |
| `auto-edit` | Yes | Requires confirmation |
| `full-auto` | Yes | Yes |

## Knowledge Check

1. What is the difference between a streaming and non-streaming call to the SDK?
2. Why would you define an `outputSchema`? Give an example use case.
3. What are the three autonomy levels, and when would you use each?
4. How do you restrict which commands an agent can run?

## Key Takeaways

- The Codex TypeScript SDK turns the Codex agent into a programmable building block
- Streaming responses provide real-time feedback for long-running tasks
- Structured output ensures predictable, parseable responses for downstream automation
- Sandbox controls balance agent capability with safety

## Additional Resources

- [Codex TypeScript SDK](https://github.com/openai/codex/tree/main/sdk/typescript) - Source code and documentation

## Next Steps

- **Next Lesson**: [Building Single-Agent Workflows](02-building-single-agent-workflows.md)

---
**Navigation**: [Module Overview](../module-overview.md) | [Next Lesson: Single-Agent Workflows →](02-building-single-agent-workflows.md)
