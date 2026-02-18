# Final Challenge - Submission Guidelines

> **Last Updated**: 2026-02-17

## Submission Deadline

**End of Week 8** (see [course schedule](../course-info/schedule.md) for the exact date).

Late submissions are accepted up to 5 days late with a penalty of -10 points per day. After 5 days, submissions receive a score of 0.

## What to Submit

### 1. GitHub Repository URL

Provide the URL to your public GitHub repository containing:

- All application source code
- `README.md` with setup and usage instructions
- `DEVLOG.md` development log (minimum 15 entries)
- `docs/adr/` directory with at least 3 Architecture Decision Records
- CI/CD pipeline configuration (e.g., `.github/workflows/`)
- Test suite
- MCP configuration files (if used)

**Repository requirements**:
- Must be **public** (or grant instructor access if private)
- Must have a **meaningful commit history** showing iterative development
- Must **not contain any secrets** (API keys, tokens, passwords)
- Must include a `.gitignore` appropriate for your tech stack

### 2. Reflection Document

Submit a 3-5 page document (PDF or Markdown) addressing all topics in the [Reflection Document Guidelines](challenge-overview.md#reflection-document-guidelines).

**Format**:
- If PDF: Standard margins, 11-12pt font, single or 1.5 spacing
- If Markdown: Include in the repository as `REFLECTION.md`

### 3. Demo Video (Recommended)

A 5-10 minute video walkthrough showing:
- The application running and its key features
- Your development environment and AI tool setup
- One example of an AI-assisted development workflow
- The programmatic AI integration in action

**Format**: Upload to YouTube (unlisted) or a shared drive and include the link in your README.

## How to Submit

1. Ensure your GitHub repository meets all requirements listed above
2. Verify your CI/CD pipeline passes (green check on the latest commit)
3. Run your test suite one final time and confirm all tests pass
4. Submit the following via the course submission portal:
   - GitHub repository URL
   - Reflection document (upload or link to `REFLECTION.md` in repo)
   - Demo video URL (if applicable)

## Pre-Submission Checklist

Use this checklist before submitting:

### Repository
- [ ] Repository is public (or instructor has access)
- [ ] No API keys, tokens, or secrets in the code or commit history
- [ ] `.gitignore` is configured properly
- [ ] Commit history shows iterative development across multiple days

### Application
- [ ] Application runs from a clean clone following README instructions
- [ ] All "Must Have" requirements from [requirements.md](requirements.md) are met
- [ ] Test suite passes with `>60%` coverage on core logic
- [ ] CI/CD pipeline runs successfully

### AI Integration
- [ ] At least one SDK-based AI feature is implemented and working
- [ ] At least two different AI tools were used during development
- [ ] At least one task was done with a local model (Ollama)

### Documentation
- [ ] `README.md` is complete with all required sections
- [ ] `DEVLOG.md` has at least 15 entries spanning the development timeline
- [ ] At least 3 ADRs in `docs/adr/`
- [ ] AI-generated code sections are marked in comments or development log

### Reflection
- [ ] Reflection document is 3-5 pages
- [ ] All 7 reflection topics are addressed
- [ ] Includes specific examples and concrete analysis
- [ ] Discusses both successes and limitations of AI tools

## Grading Timeline

- Submissions reviewed within 2 weeks of the deadline
- Grades posted to the course portal
- Individual feedback provided on each rubric category
- If a demo video is submitted, feedback may reference specific timestamps

## Questions and Support

- **Technical issues**: Post on the course discussion board
- **Scope clarification**: Contact the instructor during office hours or via email
- **Extension requests**: Must be submitted before the deadline with justification

---
**Navigation**: [Challenge Overview](challenge-overview.md) | [Requirements](requirements.md) | [Rubric](rubric.md)
