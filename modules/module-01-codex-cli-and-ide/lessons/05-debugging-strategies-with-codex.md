# Lesson 5: Debugging Strategies with Codex

> **Module**: Module 1 -- Codex CLI & IDE
> **Estimated Time**: 30 minutes
> **Difficulty**: Intermediate

## Overview

Debugging is where coding assistants provide some of their highest value. Instead of staring at stack traces alone, you can use Codex as a diagnostic partner. This lesson presents systematic debugging strategies that leverage Codex to analyze errors, generate hypotheses, and verify fixes.

## Learning Objectives

- Apply a systematic debugging workflow with Codex
- Use Codex to analyze error messages and stack traces
- Generate and test multiple hypotheses for bug causes
- Know when to rely on Codex and when to debug manually

## Prerequisites

- Completed Lessons 1-4
- Experience encountering and debugging software bugs

## Content

### Section 1: The Systematic Debugging Workflow

A structured approach to debugging with Codex:

1. **Reproduce** -- Capture the exact error, including stack trace, logs, and steps to reproduce
2. **Diagnose** -- Ask Codex to analyze the error and identify likely root causes
3. **Hypothesize** -- Have Codex generate multiple possible explanations
4. **Fix** -- Apply the most likely fix
5. **Verify** -- Run tests or reproduce the scenario to confirm the fix

```bash
# Step 1: Capture the error
npm test 2>&1 | tee error-output.txt

# Step 2: Ask Codex to diagnose
codex --file error-output.txt "Analyze this error output. \
What is the root cause? List the top 3 most likely explanations \
in order of probability."

# Step 3: Apply the fix
codex --approval-mode auto-edit "Fix the most likely cause of this error. \
Explain what you changed and why."

# Step 4: Verify
codex --approval-mode full-auto "Run the tests and confirm the fix works."
```

### Section 2: Error Analysis Patterns

**Stack trace analysis:**

```bash
codex "Here is a stack trace from a production error: [paste trace]. \
Explain what happened step by step, starting from the root cause. \
Which file and line number is the origin of the bug?"
```

**Intermittent failures:**

```bash
codex "This test passes sometimes and fails other times. \
Here is the test code: [paste]. \
What are common causes of flaky tests? Analyze this specific test \
for race conditions, timing dependencies, or shared state."
```

**Performance issues:**

```bash
codex "This function is taking 5 seconds to execute when it should take \
under 100ms. Here is the code: [paste]. \
Identify the performance bottleneck and suggest optimizations."
```

### Section 3: When NOT to Use Codex for Debugging

Codex is a powerful diagnostic partner, but it has limitations:

- **Complex state bugs**: If the bug depends on a specific sequence of events across multiple services, Codex may not have enough context
- **Environment-specific issues**: Bugs caused by OS differences, network configuration, or hardware are hard to diagnose from code alone
- **Security vulnerabilities**: Use specialized security tools (SAST/DAST) alongside Codex, not instead of them
- **Logic errors in business rules**: If you do not understand the business requirements, neither will Codex

**Rule of thumb**: Use Codex as a first pass to narrow down the problem space, then apply your own domain knowledge to confirm the diagnosis.

## Knowledge Check

1. What are the five steps in the systematic debugging workflow?
2. Why is it useful to ask Codex for multiple possible explanations rather than just one?
3. Name two types of bugs that are difficult for Codex to diagnose effectively.
4. Why should you run tests after applying a Codex-suggested fix, even if the fix looks correct?

## Key Takeaways

- A systematic workflow (Reproduce, Diagnose, Hypothesize, Fix, Verify) produces better results than ad-hoc debugging
- Codex excels at stack trace analysis, identifying common patterns, and suggesting fixes
- Always ask for multiple hypotheses -- the first suggestion is not always correct
- Codex has limitations with state-dependent bugs, environment issues, and domain-specific logic
- Always verify fixes with tests; a plausible-looking fix is not the same as a correct one

## Additional Resources

- [Codex CLI Features](https://developers.openai.com/codex/cli/features) - Feature documentation
- [Codex CLI Reference](https://developers.openai.com/codex/cli/reference) - CLI reference

## Next Steps

- **Practice**: Take a real bug from your current project and walk through the systematic debugging workflow
- **Assignment**: [Codex CLI Workflow Challenge](../assignment.md) -- the module assignment that assesses all skills from this module

---
**Navigation**: [← Previous Lesson: CI/CD Integration](04-cicd-integration-with-github-actions.md) | [Module Overview](../module-overview.md)
