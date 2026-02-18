> **Last Updated**: 2026-02-17

# Security Considerations for AI Coding Assistants

## Quick Reference

- [ ] Never paste API keys or credentials into prompts
- [ ] Review AI-generated code for security vulnerabilities before deploying
- [ ] Use local models for sensitive codebases
- [ ] Audit AI tool access permissions regularly
- [ ] Store API keys in environment variables, never in code

## Data Privacy

- **Cloud APIs**: Code sent to cloud APIs leaves your network. Review your provider's data retention policies.
- **Local models**: Keep sensitive code on-premise by using Ollama or similar local runners.
- **Logs**: Coding assistants may log conversations. Ensure logs do not contain secrets.

## Credential Safety

- **Never paste secrets**: Do not include API keys, passwords, or tokens in prompts
- **Environment variables**: Always use `process.env` or `os.environ`, never hardcoded values
- **Git safety**: Add `.env` and credential files to `.gitignore` before using any AI tool
- **API key rotation**: If you suspect a key was exposed in a prompt, rotate it immediately

## AI-Generated Code Risks

- **Injection vulnerabilities**: AI may generate code that concatenates user input into queries or commands
- **Insecure defaults**: AI may use `http://` instead of `https://`, skip input validation, or use weak crypto
- **Dependency risks**: AI may suggest outdated or vulnerable packages
- **Over-permissive access**: AI may generate code with broader permissions than needed

## Mitigation Strategies

1. **Run SAST tools** on all AI-generated code (e.g., Semgrep, Bandit, ESLint security rules)
2. **Review before committing** -- never auto-merge AI changes to production branches
3. **Use sandboxes** -- run AI agents in isolated environments (Codex Cloud, Docker containers)
4. **Limit tool permissions** -- give agents only the tools they need (principle of least privilege)
5. **Audit regularly** -- review what data your AI tools can access and what they log

## Local vs. Cloud: Security Tradeoffs

| Concern | Cloud API | Local Model |
|---------|-----------|-------------|
| Data leaves network | Yes | No |
| Provider can see code | Possible | No |
| Compliance friendly | Varies | Yes |
| Model quality | Higher | Lower |
| Setup complexity | Lower | Higher |

---
**Navigation**: [Prompt Design](prompt-design.md) | [Code Review with AI](code-review-with-ai.md)
