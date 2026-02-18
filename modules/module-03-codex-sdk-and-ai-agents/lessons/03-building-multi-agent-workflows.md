# Lesson 3: Building Multi-Agent Workflows

> **Module**: Module 3 -- Codex SDK & AI Agents
> **Estimated Time**: 60 minutes
> **Difficulty**: Advanced

## Overview

Multi-agent workflows orchestrate multiple specialized agents that collaborate to complete complex tasks. Instead of one agent doing everything, each agent focuses on a specific role (e.g., planner, coder, tester, reviewer) and hands off work to the next. This lesson covers multi-agent architectures, orchestration patterns, and implementation.

## Learning Objectives

- Explain when multi-agent workflows are preferable to single-agent approaches
- Design a multi-agent architecture with clear role separation
- Implement agent handoffs using the Agents SDK
- Build a complete multi-agent pipeline for a development task

## Prerequisites

- Completed Lessons 1-2 of this module
- Solid understanding of single-agent workflows

## Content

### Section 1: When to Use Multi-Agent Workflows

| Scenario | Single Agent | Multi-Agent |
|----------|-------------|-------------|
| Fix a single test | Good fit | Overkill |
| Implement a feature with review | Possible | Better fit |
| Full feature: plan, code, test, review, document | Difficult | Ideal |

Multi-agent is preferable when:
- The task requires different types of expertise
- You want checks and balances (one agent reviews another's work)
- The workflow has clear, separable stages

### Section 2: Multi-Agent Architectures

**Sequential Pipeline:**

```
Planner → Coder → Tester → Reviewer
```

Each agent completes its work and passes results to the next.

**Orchestrator Pattern:**

```
         Orchestrator
        /     |      \
    Coder  Tester  Reviewer
```

A central orchestrator assigns tasks and collects results.

**Handoff Pattern** (Agents SDK native):

```python
from agents import Agent, Runner

planner = Agent(
    name="Planner",
    instructions="Break the task into implementation steps. Hand off to Coder.",
    model="codex-mini-latest",
    handoffs=["coder"],
)

coder = Agent(
    name="Coder",
    instructions="Implement the plan. Hand off to Tester when done.",
    model="codex-mini-latest",
    tools=[read_file, write_file],
    handoffs=["tester"],
)

tester = Agent(
    name="Tester",
    instructions="Run tests and verify the implementation. Hand off to Reviewer.",
    model="codex-mini-latest",
    tools=[run_tests, read_file],
    handoffs=["reviewer"],
)

reviewer = Agent(
    name="Reviewer",
    instructions="Review code quality, suggest improvements, provide a final report.",
    model="codex-mini-latest",
    tools=[read_file],
)
```

### Section 3: Building Consistent Workflows

The [Building Consistent Workflows with Codex CLI & Agents SDK](https://github.com/openai/openai-cookbook/blob/main/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk.ipynb) cookbook demonstrates how to build reliable multi-agent pipelines.

**Key principles:**

1. **Clear handoff criteria**: Each agent should know exactly when its job is done and what to pass to the next agent
2. **Shared context**: Pass structured data (not free-text) between agents when possible
3. **Error recovery**: If an agent fails, the orchestrator should handle it (retry, fall back, or report)
4. **Bounded autonomy**: Each agent should only have the tools it needs for its specific role

### Section 4: Complete Example -- Feature Implementation Pipeline

```python
from agents import Agent, Runner, function_tool
import json

@function_tool
def read_file(path: str) -> str:
    """Read a file."""
    with open(path) as f:
        return f.read()

@function_tool
def write_file(path: str, content: str) -> str:
    """Write a file."""
    with open(path, "w") as f:
        f.write(content)
    return f"Wrote {path}"

@function_tool
def run_tests(path: str = "tests/") -> str:
    """Run tests."""
    import subprocess
    r = subprocess.run(f"python -m pytest {path} -v", shell=True, capture_output=True, text=True)
    return f"Exit: {r.returncode}\n{r.stdout}\n{r.stderr}"

planner = Agent(
    name="Planner",
    instructions="""Analyze the feature request and create an implementation plan.
    Output a JSON object with: steps (array of strings), files_to_modify (array),
    and test_strategy (string). Then hand off to Implementer.""",
    model="codex-mini-latest",
    tools=[read_file],
    handoffs=["implementer"],
)

implementer = Agent(
    name="Implementer",
    instructions="""Follow the plan from Planner. Implement the changes.
    After implementation, hand off to QA.""",
    model="codex-mini-latest",
    tools=[read_file, write_file],
    handoffs=["qa"],
)

qa = Agent(
    name="QA",
    instructions="""Run all tests. If tests fail, attempt to fix them.
    Report final test results.""",
    model="codex-mini-latest",
    tools=[read_file, write_file, run_tests],
)

async def implement_feature(description: str):
    result = await Runner.run(
        planner,
        f"Implement this feature: {description}"
    )
    return result.final_output
```

## Knowledge Check

1. When should you use a multi-agent workflow instead of a single agent?
2. What is the difference between the sequential pipeline and orchestrator patterns?
3. Why should agents pass structured data between each other rather than free text?
4. What does "bounded autonomy" mean in the context of multi-agent systems?

## Key Takeaways

- Multi-agent workflows decompose complex tasks into specialized roles
- The Agents SDK supports native handoffs between agents
- Clear handoff criteria and shared structured context are essential for reliable pipelines
- Each agent should have only the tools it needs (principle of least privilege)
- Multi-agent is best for tasks with separable stages that benefit from different expertise

## Additional Resources

- [Use Codex with Agents SDK](https://developers.openai.com/codex/guides/agents-sdk/) - Official guide
- [Building Consistent Workflows](https://github.com/openai/openai-cookbook/blob/main/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk.ipynb) - Cookbook notebook

## Next Steps

- **Assignment**: [Multi-Agent Development Pipeline](../assignment.md)

---
**Navigation**: [← Previous Lesson: Single-Agent](02-building-single-agent-workflows.md) | [Module Overview](../module-overview.md)
