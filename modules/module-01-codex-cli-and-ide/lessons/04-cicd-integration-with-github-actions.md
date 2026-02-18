# Lesson 4: CI/CD Integration with GitHub Actions

> **Module**: Module 1 -- Codex CLI & IDE
> **Estimated Time**: 60 minutes
> **Difficulty**: Intermediate

## Overview

Codex is not limited to interactive use on your local machine. This lesson shows how to integrate Codex into CI/CD pipelines using GitHub Actions, enabling automated code review, self-healing pipelines that fix their own failures, and continuous quality enforcement.

## Learning Objectives

- Explain what a self-healing CI/CD pipeline is and when it is useful
- Build an automated code review workflow using Codex in GitHub Actions
- Configure Codex to automatically fix CI failures
- Evaluate the tradeoffs of automated AI actions in production pipelines

## Prerequisites

- Completed Lessons 1-3
- A GitHub repository with a CI workflow (or willingness to create one)
- Familiarity with GitHub Actions YAML syntax

## Content

### Section 1: Self-Healing Pipelines

A **self-healing pipeline** is a CI/CD workflow that, when a build or test fails, automatically attempts to fix the issue instead of just reporting the failure.

**How it works:**

1. A developer pushes code to a branch
2. CI runs tests and detects a failure
3. Instead of just failing, the pipeline invokes Codex to diagnose and fix the issue
4. Codex reads the error, modifies the code, and runs the tests again
5. If the fix works, Codex commits the change and pushes it
6. If the fix fails, the pipeline reports both the original error and the attempted fix

**When to use self-healing pipelines:**

- Lint and formatting failures (highly automatable)
- Simple test failures caused by recent changes
- Dependency updates that require minor code adjustments

**When NOT to use them:**

- Complex architectural issues
- Security-sensitive code paths
- Situations where understanding the root cause matters more than the fix

### Section 2: Automated Code Review with Codex

You can use Codex to automatically review pull requests. The [Build Code Review with Codex SDK](https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk) cookbook provides a complete example.

**Example GitHub Actions workflow:**

```yaml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Codex
        run: npm install -g @openai/codex

      - name: Review PR
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          DIFF=$(git diff origin/main...HEAD)
          codex --quiet --approval-mode suggest \
            "Review the following code changes for bugs, security issues, \
            and code quality. Provide specific, actionable feedback. \
            Changes: $DIFF"
```

**Key considerations:**

- Store your API key as a GitHub secret (`OPENAI_API_KEY`)
- Use `suggest` mode for reviews (read-only, no modifications)
- Limit the scope to prevent excessive API costs (e.g., only review changed files)

### Section 3: Auto-Fixing CI Failures

The [Auto-fix GitHub Actions with Codex](https://developers.openai.com/cookbook/examples/codex/autofix-github-actions/) cookbook shows how to automatically fix CI failures.

**Example workflow that auto-fixes lint errors:**

```yaml
name: Auto-Fix CI
on:
  push:
    branches: [main, 'feature/**']

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm ci
      - run: npm test
        id: test
        continue-on-error: true

      - name: Auto-fix if tests failed
        if: steps.test.outcome == 'failure'
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          npm install -g @openai/codex
          codex --approval-mode full-auto --quiet \
            "The CI tests failed. Read the test output, diagnose the issue, \
            fix the code, and verify the tests pass."

      - name: Commit fixes
        if: steps.test.outcome == 'failure'
        run: |
          git config user.name "codex-bot"
          git config user.email "codex-bot@example.com"
          git add -A
          git diff --staged --quiet || git commit -m "fix: auto-fix CI failure via Codex"
          git push
```

### Section 4: Tradeoffs and Best Practices

**Benefits:**

- Reduces developer toil for routine fixes
- Faster feedback loops on PRs
- Catches issues human reviewers might miss

**Risks:**

- Codex may make incorrect fixes that introduce new bugs
- API costs can accumulate, especially on active repositories
- Over-reliance on automated fixes can mask underlying design problems

**Best practices:**

1. Always require human review of auto-generated fixes before merging to main
2. Set API spending limits in your OpenAI account
3. Use `suggest` mode for reviews, `full-auto` only for well-scoped fixes (lint, formatting)
4. Log all AI-generated changes for audit purposes
5. Start with low-risk automation (formatting) and gradually expand scope

## Knowledge Check

1. What is a self-healing pipeline, and what types of failures is it best suited for?
2. Why should you use `suggest` mode instead of `full-auto` for automated code reviews?
3. What are two risks of using Codex to auto-fix CI failures?
4. How do you pass your OpenAI API key securely in a GitHub Actions workflow?

## Key Takeaways

- Codex can be integrated into GitHub Actions for automated code review and self-healing CI
- Self-healing pipelines work best for routine, well-scoped issues like lint failures
- Automated code review uses `suggest` mode to provide feedback without modifying code
- Auto-fix workflows use `full-auto` mode but should always be paired with human review
- Start with low-risk automation and expand gradually as you build confidence

## Additional Resources

- [Build Code Review with Codex SDK](https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk) - Complete cookbook example
- [Auto-fix GitHub Actions with Codex](https://developers.openai.com/cookbook/examples/codex/autofix-github-actions/) - Complete cookbook example
- [GitHub Actions Documentation](https://docs.github.com/en/actions) - GitHub Actions reference

## Next Steps

- **Practice**: Add an automated code review step to one of your existing GitHub repositories
- **Next Lesson**: [Debugging Strategies with Codex](05-debugging-strategies-with-codex.md)

---
**Navigation**: [← Previous Lesson: CLI Patterns](03-cli-patterns-and-workflows.md) | [Module Overview](../module-overview.md) | [Next Lesson: Debugging Strategies →](05-debugging-strategies-with-codex.md)
