> **Last Updated**: 2026-02-17

# Code Review with AI Best Practices

## Quick Reference

- [ ] Use AI review as a first pass, not the only review
- [ ] Focus AI on specific review criteria
- [ ] Always have a human reviewer for final approval
- [ ] Document which review comments came from AI

## Do's

- **Focus the review**: "Review for security vulnerabilities" produces better results than "Review this code"
- **Provide context**: Tell the AI what changed and why before asking for a review
- **Use structured output**: Ask for severity ratings, file references, and specific suggestions
- **Layer reviews**: AI catches patterns (style, common bugs); humans catch logic and architecture issues
- **Track AI suggestions**: Document which AI review comments you accepted and which you rejected

## Don'ts

- **Don't skip human review**: AI misses context-dependent issues and business logic errors
- **Don't auto-merge AI-reviewed code**: AI approval is a signal, not a guarantee
- **Don't review everything at once**: Break large PRs into focused reviews (security, performance, style)
- **Don't ignore false positives**: If AI frequently flags correct code, refine your review prompt

## Review Checklist for AI

Ask the AI to check for:

1. **Security**: Injection vulnerabilities, credential exposure, insecure defaults
2. **Bugs**: Null references, off-by-one errors, race conditions
3. **Performance**: N+1 queries, unnecessary allocations, missing caching
4. **Style**: Naming conventions, code organization, documentation
5. **Testing**: Missing test cases, insufficient coverage, brittle tests

---
**Navigation**: [Prompt Design](prompt-design.md) | [Security Considerations](security-considerations.md)
