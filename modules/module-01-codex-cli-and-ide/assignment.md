# Assignment: Codex CLI Workflow Challenge

> **Module**: Module 1 -- Codex CLI & IDE
> **Points**: 100
> **Due**: End of Week 2
> **Submission Type**: GitHub repository link + Markdown report

## Assignment Overview

This assignment assesses your ability to use Codex CLI across the full range of development tasks covered in Module 1. You will set up Codex CLI on a project, apply CLI workflow patterns, integrate Codex with a CI/CD pipeline, and debug an issue -- all while documenting your process in a development log.

## Learning Objectives

This assignment assesses your ability to:

- Install, configure, and use Codex CLI with custom commands and MCP
- Apply CLI patterns for codebase exploration, test fixing, refactoring, and PR summarization
- Integrate Codex into a GitHub Actions CI/CD pipeline
- Use systematic debugging strategies with Codex
- Document your AI-assisted development process

## Requirements

### Functional Requirements

1. **Project Setup**: Create or fork a small project (100-500 lines of code) with a test suite. Configure Codex CLI with at least one custom command.
2. **Codebase Exploration**: Use Codex to analyze and document the project's architecture (or the forked project if you did not write it).
3. **CLI Pattern Application**: Demonstrate at least two of the four CLI patterns from Lesson 3 (explore, fix test, refactor, PR summary).
4. **CI/CD Integration**: Create a GitHub Actions workflow that uses Codex for either automated code review OR auto-fixing CI failures.
5. **Debugging Exercise**: Introduce (or find) a bug, then use the systematic debugging workflow from Lesson 5 to fix it.

### Technical Requirements

- Programming language: Any (Python, TypeScript, or JavaScript recommended)
- The project must have at least 5 passing tests
- GitHub repository must be public (or shared with the instructor)
- GitHub Actions workflow must be functional (at least one successful run)

## Instructions

### Step 1: Set Up Your Project

Choose one of the following:
- Create a small utility library or API (100-500 lines)
- Fork an existing small open-source project

Configure Codex CLI with your API key and create at least one custom command in `.codex/commands/`.

### Step 2: Apply CLI Patterns

Use Codex to perform at least two of these tasks, documenting the prompts and results:
- Explore and summarize the codebase architecture
- Fix a failing test
- Refactor a module or function
- Generate a PR summary for your changes

### Step 3: Set Up CI/CD Integration

Create a `.github/workflows/` file that integrates Codex. Choose one:
- Automated code review on pull requests
- Auto-fix pipeline that attempts to repair failures

Ensure at least one successful workflow run is visible in your repository.

### Step 4: Debug an Issue

Either find an existing bug or intentionally introduce one. Then walk through the systematic debugging workflow:
1. Reproduce and capture the error
2. Use Codex to diagnose
3. Generate hypotheses
4. Fix and verify

Document each step in your development log.

### Step 5: Write Your Report

Create a `REPORT.md` in the repository root that includes:
- Summary of what you built
- Custom commands you created (with explanations)
- CLI patterns you applied (with prompts and outcomes)
- CI/CD workflow description
- Debugging walkthrough
- Reflection: what worked well, what did not, what surprised you

## Deliverables

Submit the following:
1. **GitHub repository URL** with all code, configuration, and the GitHub Actions workflow
2. **REPORT.md** in the repository root (your assignment report)
3. **Development log** (can be in REPORT.md or a separate `DEV-LOG.md`) showing prompts used and results

## Rubric

| Criteria | Points | Description |
|----------|--------|-------------|
| Project Setup & Custom Commands | 15 pts | Codex configured correctly, at least one functional custom command |
| CLI Pattern Application | 25 pts | At least 2 patterns demonstrated with clear prompts and results |
| CI/CD Integration | 20 pts | Working GitHub Actions workflow with Codex integration |
| Debugging Walkthrough | 15 pts | Systematic debugging process documented step-by-step |
| Documentation & Report | 15 pts | Clear, complete REPORT.md with reflection and development log |
| Code Quality | 10 pts | Clean code, passing tests, well-organized repository |
| **Total** | **100 pts** | |

## Tips for Success

- Start with the project setup early. Getting Codex CLI configured and working takes experimentation.
- Document your prompts as you go -- reconstructing them later is difficult.
- Your CI/CD workflow does not need to be complex. A simple code review step counts.
- For the debugging exercise, a small, focused bug is better than a complex one.
- Use the custom command feature to encode your most-used prompts.

## Common Pitfalls

- **Not documenting prompts**: The development log is a key deliverable. Capture prompts and responses in real time.
- **Over-scoping the project**: A 200-line utility library is a better choice than a full-stack application.
- **Forgetting to commit GitHub Actions**: Make sure your `.github/workflows/` directory is committed and pushed.
- **Not verifying fixes**: Always run tests after applying Codex-suggested changes.

## Resources

- [Lesson 1: Foundations](lessons/01-foundations-of-ai-powered-development.md)
- [Lesson 2: Quickstart](lessons/02-codex-cli-quickstart.md)
- [Lesson 3: CLI Patterns](lessons/03-cli-patterns-and-workflows.md)
- [Lesson 4: CI/CD Integration](lessons/04-cicd-integration-with-github-actions.md)
- [Lesson 5: Debugging](lessons/05-debugging-strategies-with-codex.md)
- [External Links](resources/external-links.md)

## Submission

Submit the URL to your public GitHub repository. Ensure the repository contains:
- Source code with passing tests
- `.codex/commands/` with your custom commands
- `.github/workflows/` with your CI/CD integration
- `REPORT.md` (or `REPORT.md` + `DEV-LOG.md`)

---
**Questions?** Post in the course discussion forum or attend office hours.
