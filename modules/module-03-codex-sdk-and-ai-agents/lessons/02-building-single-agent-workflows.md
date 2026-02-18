# Lesson 2: Building Single-Agent Workflows

> **Module**: Module 3 -- Codex SDK & AI Agents
> **Estimated Time**: 60 minutes
> **Difficulty**: Intermediate

## Overview

A single-agent workflow wraps the Codex model inside an agent framework that can plan, execute tools, and iterate autonomously. This lesson teaches you how to build single-agent workflows using the OpenAI Agents SDK with Codex as the underlying model.

## Learning Objectives

- Explain how an agent differs from a simple API call
- Set up the OpenAI Agents SDK with Codex
- Define custom tools for an agent to use
- Implement a complete single-agent workflow
- Add guardrails for safety

## Prerequisites

- Completed Lesson 1: Codex SDK Features
- Python proficiency (the Agents SDK is Python-based)

## Content

### Section 1: The Agent Loop

The critical difference between a simple API call and an agent is the **reason-act-observe loop**:

1. Receive a goal
2. Reason about what to do next
3. Call a tool (read a file, run a command)
4. Observe the result
5. Decide whether to loop or finish

| Scenario | Raw SDK Call | Single Agent |
|----------|-------------|--------------|
| Generate a function | Good fit | Overkill |
| Fix a failing test (read errors, edit, re-run) | Poor fit | Good fit |
| Implement a feature across multiple files | Poor fit | Good fit |

### Section 2: Setting Up the Agents SDK

```bash
pip install openai-agents
```

**Basic agent definition:**

```python
from agents import Agent, Runner

codex_agent = Agent(
    name="CodexDeveloper",
    instructions="""You are a senior software developer. When given a task:
    1. Analyze the requirements
    2. Plan your approach
    3. Write clean, documented code
    4. Test your implementation
    5. Report what you did""",
    model="codex-mini-latest",
)

result = Runner.run_sync(
    codex_agent,
    "Create a Python utility module for date formatting with ISO 8601 support."
)
print(result.final_output)
```

### Section 3: Defining Tools

Tools give agents the ability to interact with the outside world:

```python
from agents import Agent, Runner, function_tool

@function_tool
def run_tests(test_path: str) -> str:
    """Run pytest on the specified path and return results."""
    import subprocess
    result = subprocess.run(
        f"python -m pytest {test_path} -v --tb=short",
        shell=True, capture_output=True, text=True, timeout=120,
    )
    return f"Exit code: {result.returncode}\n\n{result.stdout}\n{result.stderr}"

@function_tool
def read_file(path: str) -> str:
    """Read a file and return its contents."""
    try:
        with open(path) as f:
            return f.read()
    except Exception as e:
        return f"Error: {e}"

@function_tool
def write_file(path: str, content: str) -> str:
    """Write content to a file."""
    with open(path, "w") as f:
        f.write(content)
    return f"Wrote {len(content)} chars to {path}"

agent = Agent(
    name="TestFixer",
    instructions="Fix failing tests. Only modify test files, not source code.",
    model="codex-mini-latest",
    tools=[run_tests, read_file, write_file],
)
```

**Tool design principles:**

1. Clear docstrings (the agent reads them to decide when to use each tool)
2. Typed parameters
3. Error handling inside tools (return error messages, do not crash)
4. Single responsibility per tool

### Section 4: Guardrails

Guardrails validate inputs and outputs for safety:

```python
from agents import Agent, input_guardrail, GuardrailFunctionOutput

@input_guardrail
async def validate_scope(ctx, agent, input_text: str) -> GuardrailFunctionOutput:
    """Block dangerous operations."""
    dangerous = ["rm -rf", "drop table", "format disk"]
    for pattern in dangerous:
        if pattern.lower() in input_text.lower():
            return GuardrailFunctionOutput(
                output_info={"reason": f"Blocked: {pattern}"},
                tripwire_triggered=True,
            )
    return GuardrailFunctionOutput(
        output_info={"reason": "Passed"},
        tripwire_triggered=False,
    )

safe_agent = Agent(
    name="SafeDeveloper",
    instructions="You are a careful developer.",
    model="codex-mini-latest",
    input_guardrails=[validate_scope],
)
```

### Section 5: Effective Task Design

```python
# Too vague
result = Runner.run_sync(agent, "Fix the bugs.")

# Specific, scoped, with success criteria
result = Runner.run_sync(agent, """Fix the failing tests in tests/test_auth.py.
Context: Auth was refactored to use JWT instead of sessions.
Constraints: Do NOT modify source code, only tests.
Success criteria: All tests pass when running pytest tests/test_auth.py -v""")
```

## Knowledge Check

1. What is the reason-act-observe loop, and why does it make agents more capable than single API calls?
2. Why are tool docstrings important for agent performance?
3. What are guardrails and when would you use them?
4. Compare a vague task description with a specific one. Which produces better results and why?

## Key Takeaways

- Agents use a reason-act-observe loop to plan, execute, and iterate on tasks
- The Agents SDK provides `Agent`, `Runner`, and `function_tool` as core primitives
- Well-designed instructions and task descriptions are the most important factor in agent quality
- Guardrails add safety by validating inputs and outputs

## Additional Resources

- [Use Codex with Agents SDK](https://developers.openai.com/codex/guides/agents-sdk/) - Official guide

## Next Steps

- **Next Lesson**: [Building Multi-Agent Workflows](03-building-multi-agent-workflows.md)

---
**Navigation**: [← Previous Lesson: SDK Features](01-codex-sdk-features.md) | [Module Overview](../module-overview.md) | [Next Lesson: Multi-Agent Workflows →](03-building-multi-agent-workflows.md)
