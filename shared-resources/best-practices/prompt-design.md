> **Last Updated**: 2026-02-17

# Prompt Design Best Practices

## Quick Reference

- [ ] Be specific about what you want
- [ ] Provide context (files, error messages, constraints)
- [ ] Define success criteria
- [ ] Specify what should NOT change
- [ ] Break complex tasks into smaller prompts

## Do's

- **Be specific**: "Add input validation to the email field in src/forms/signup.ts" not "Add validation"
- **Provide context**: Include error messages, file names, and relevant code snippets
- **Set boundaries**: "Only modify files in src/api/, do not change tests"
- **Define done**: "The task is complete when all tests in tests/auth.test.ts pass"
- **Use incremental prompts**: Break complex tasks into smaller, verifiable steps
- **Ask for explanations**: "Explain what you changed and why" helps verify correctness

## Don'ts

- **Don't be vague**: "Fix the code" gives the agent no direction
- **Don't assume context**: The agent does not remember previous sessions
- **Don't skip verification**: Always ask the agent to run tests or verify changes
- **Don't give conflicting instructions**: "Refactor but don't change anything" is contradictory
- **Don't trust blindly**: Review AI-generated code before merging

## Prompt Patterns

### The Context-Task-Constraint Pattern

```
Context: The auth module was recently migrated from sessions to JWT.
Task: Update the tests in tests/auth.test.ts to match the new JWT-based API.
Constraints: Do not modify src/auth.ts. All existing test intentions should be preserved.
```

### The Diagnosis Pattern

```
Here is the error: [paste error]
1. What is the root cause?
2. List the top 3 most likely explanations
3. Suggest a fix for the most likely cause
```

### The Incremental Pattern

```
Step 1: Read src/api/routes.ts and list all endpoints
Step 2: For each endpoint, identify missing error handling
Step 3: Add try-catch blocks to endpoints that lack them
Step 4: Run the test suite and report results
```

---
**Navigation**: [Code Review with AI](code-review-with-ai.md) | [Security Considerations](security-considerations.md)
