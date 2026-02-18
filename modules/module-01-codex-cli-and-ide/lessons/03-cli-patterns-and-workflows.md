# Lesson 3: CLI Patterns and Workflows

> **Module**: Module 1 -- Codex CLI & IDE
> **Estimated Time**: 45 minutes
> **Difficulty**: Beginner/Intermediate

## Overview

Knowing the commands is one thing; knowing when and how to apply them is another. This lesson covers four repeatable CLI patterns that address the most common development tasks: exploring an unfamiliar codebase, fixing failing tests, refactoring safely, and generating pull request summaries.

## Learning Objectives

- Apply the "Explore Codebase" pattern to understand unfamiliar projects
- Use the "Fix Failing Test" workflow to diagnose and resolve test failures
- Perform safe refactoring with Codex using the "Refactor Safely" pattern
- Generate comprehensive PR summaries automatically

## Prerequisites

- Completed Lesson 2: Codex CLI Quickstart
- A project with a test suite (for the fix-test pattern)

## Content

### Pattern 1: Explore Codebase

**When to use**: You have just joined a project or opened an unfamiliar repository.

**Workflow:**

```bash
# Step 1: Get a high-level overview
codex "Explain the architecture of this project. What are the main components, \
how do they interact, and where is the entry point?"

# Step 2: Understand the tech stack
codex "What dependencies does this project use? List the key libraries \
and frameworks and explain what each one does."

# Step 3: Dive into a specific area
codex --file src/api/routes.ts "Explain the API routes in this file. \
What endpoints are available and what does each one do?"

# Step 4: Map the data flow
codex "Trace the data flow from when a user submits a login form \
to when they receive a response. Which files are involved?"
```

**Tips:**

- Start broad, then narrow. Ask about architecture first, then specific files.
- Use `--file` to focus Codex on specific files when you want detailed analysis.
- Ask "why" questions: "Why does this project use Redis instead of in-memory caching?"

### Pattern 2: Fix Failing Test

**When to use**: A test is failing and you need to understand why and fix it.

**Workflow:**

```bash
# Step 1: Run the tests to capture the error
npm test 2>&1 | head -50

# Step 2: Ask Codex to diagnose
codex "The test suite is failing with this error: [paste error]. \
Read the relevant test file and source code, diagnose the issue, \
and fix it. Run the tests after to verify."

# Step 3: Use full-auto for confidence
codex --approval-mode full-auto "Fix the failing tests in tests/auth.test.ts. \
Do not modify source code, only fix the tests. Run them after each change."
```

**Tips:**

- Always tell Codex whether to fix the test or the source code (not both).
- Use `full-auto` mode so Codex can run tests after each change to verify.
- If the fix is complex, break it into smaller asks: diagnose first, then fix.

### Pattern 3: Refactor Safely

**When to use**: You want to restructure code without changing behavior.

**Workflow:**

```bash
# Step 1: Ensure tests pass before refactoring
codex --approval-mode full-auto "Run the test suite and confirm all tests pass."

# Step 2: Describe the refactoring goal
codex "Refactor src/utils/validation.ts to extract the email and phone \
validation logic into separate functions. Keep the existing API unchanged. \
All current tests should still pass after refactoring."

# Step 3: Verify tests still pass
codex --approval-mode full-auto "Run the full test suite and report results."
```

**Tips:**

- Always run tests before and after refactoring.
- Be explicit about what should NOT change (the API, the behavior, the tests).
- Use `suggest` mode first to review the proposed changes before applying them.

### Pattern 4: Generate PR Summary

**When to use**: You have finished a set of changes and need to create a pull request with a clear description.

**Workflow:**

```bash
# Step 1: Generate a summary from the diff
codex "Look at the git diff between this branch and main. Write a PR description \
that includes: a summary of changes, the motivation, any breaking changes, \
and testing instructions. Format it in markdown."

# Step 2: Alternatively, create the PR directly (with MCP)
codex "Create a pull request from this branch to main with an appropriate \
title and description based on the changes."
```

**Tips:**

- Codex reads the git diff, so make sure your changes are committed.
- For better summaries, give context: "This PR implements the new auth flow discussed in issue #42."

## Knowledge Check

1. In the "Explore Codebase" pattern, why should you start with broad questions before specific ones?
2. When fixing a failing test, why is it important to specify whether Codex should modify the test or the source code?
3. What is the first step in the "Refactor Safely" pattern, and why?
4. How does Codex generate a PR summary -- what information does it use?

## Key Takeaways

- Repeatable patterns reduce cognitive load and produce consistent results
- The "Explore Codebase" pattern works broad-to-narrow: architecture, then stack, then specifics
- The "Fix Failing Test" pattern separates diagnosis from repair and verifies the fix
- Safe refactoring always runs tests before and after to ensure behavior is preserved
- PR summaries leverage git diff context and should include motivation, not just what changed

## Additional Resources

- [Codex CLI Features](https://developers.openai.com/codex/cli/features) - Feature documentation
- [Codex CLI Reference](https://developers.openai.com/codex/cli/reference) - Full CLI reference

## Next Steps

- **Practice**: Apply each pattern to a real project you are working on
- **Next Lesson**: [CI/CD Integration with GitHub Actions](04-cicd-integration-with-github-actions.md)

---
**Navigation**: [← Previous Lesson: Quickstart](02-codex-cli-quickstart.md) | [Module Overview](../module-overview.md) | [Next Lesson: CI/CD Integration →](04-cicd-integration-with-github-actions.md)
