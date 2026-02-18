# Assignment: Multi-Agent Development Pipeline

> **Module**: Module 3 -- Codex SDK & AI Agents
> **Points**: 100
> **Due**: End of Week 4
> **Submission Type**: GitHub repository + Report

## Assignment Overview

Build a multi-agent workflow using the Codex SDK and Agents SDK that automates a real development task. Your pipeline should have at least two specialized agents that collaborate through handoffs or shared context.

## Learning Objectives

This assignment assesses your ability to:

- Use the Codex SDK programmatically (streaming, structured output, sandbox controls)
- Design agent architectures with clear role separation
- Implement single and multi-agent workflows with custom tools
- Document your agent design decisions and evaluate tradeoffs

## Requirements

### Functional Requirements

1. **At least 2 agents** with distinct roles (e.g., Planner + Implementer, Coder + Reviewer, etc.)
2. **Custom tools**: At least 3 custom tools used across your agents
3. **Agent communication**: Agents must hand off work to each other with structured context
4. **Working demo**: The pipeline must complete a real development task end-to-end

### Technical Requirements

- Python for the Agents SDK, TypeScript for any SDK-based components
- Include a `requirements.txt` or `package.json` with dependencies
- Provide a `README.md` with setup and run instructions
- Include at least one guardrail

## Suggested Project Ideas

- **Code Review Pipeline**: Analyzer agent + Reviewer agent + Reporter agent
- **Feature Builder**: Planner agent + Coder agent + Tester agent
- **Documentation Generator**: Code Reader agent + Doc Writer agent + Formatter agent
- **Bug Triage System**: Classifier agent + Investigator agent + Fixer agent

## Rubric

| Criteria | Points | Description |
|----------|--------|-------------|
| Agent Architecture | 25 pts | Clear role separation, appropriate tool assignment, thoughtful design |
| Implementation Quality | 25 pts | Working code, proper error handling, clean organization |
| Tool Design | 15 pts | Well-defined tools with clear docstrings and error handling |
| Multi-Agent Communication | 15 pts | Effective handoffs with structured context |
| Documentation & Report | 20 pts | Architecture diagram, design decisions, development log, reflection |
| **Total** | **100 pts** | |

## Deliverables

1. GitHub repository with all source code
2. `README.md` with setup instructions and architecture overview
3. `REPORT.md` with agent design decisions, development log, and reflection

## Resources

- [Lesson 1: SDK Features](lessons/01-codex-sdk-features.md)
- [Lesson 2: Single-Agent Workflows](lessons/02-building-single-agent-workflows.md)
- [Lesson 3: Multi-Agent Workflows](lessons/03-building-multi-agent-workflows.md)
- [Module Resources](resources/external-links.md)

---
**Questions?** Post in the course discussion forum or attend office hours.
