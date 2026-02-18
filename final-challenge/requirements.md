# Final Challenge - Detailed Requirements

> **Last Updated**: 2026-02-17

## Functional Requirements

### Feature 1: Core Application

**Description**: A working application matching your chosen project scenario with complete core functionality.

**Acceptance Criteria**:
- Application runs without errors from a clean setup (documented in README)
- All primary user-facing features work as described in your project proposal
- Input validation and error handling for user-facing interfaces
- At least 3 distinct features or endpoints

**Priority**: Must Have

### Feature 2: Programmatic AI Integration

**Description**: At least one feature that uses an AI model programmatically via an SDK (not just through a CLI tool).

**Acceptance Criteria**:
- Uses Codex SDK (TypeScript), Agents SDK (Python), or Anthropic SDK
- Integration is functional and adds genuine value to the application
- Handles API errors and edge cases gracefully
- Includes at least basic tests for the AI integration

**Priority**: Must Have

**Examples**:
- An agent that reviews code and posts comments
- A documentation generator that reads source files and produces API docs
- A chatbot endpoint that answers questions about your application
- A CLI tool that analyzes logs using an LLM
- A multi-agent pipeline that generates, reviews, and tests code

### Feature 3: CI/CD Pipeline with AI Step

**Description**: A GitHub Actions (or equivalent) pipeline that includes at least one AI-assisted automation step.

**Acceptance Criteria**:
- Pipeline runs on push or pull request
- At least one step uses an AI tool (e.g., Codex for code review, auto-fix, test generation)
- Pipeline results are visible in the repository
- Failures are handled gracefully (AI step failure should not block the entire pipeline)

**Priority**: Must Have

### Feature 4: Multi-Tool Demonstration

**Description**: Evidence of using at least two different AI coding tools during development.

**Acceptance Criteria**:
- Development log shows usage of at least two distinct tools (e.g., Codex CLI + Claude Code, or Codex Cloud + local Ollama model)
- At least one task is performed with both tools for comparison
- Reflection document discusses tradeoffs between tools

**Priority**: Must Have

### Feature 5: Test Suite

**Description**: Automated tests covering core functionality.

**Acceptance Criteria**:
- Tests can be run with a single command (documented in README)
- At least 60% code coverage on core application logic (excluding generated boilerplate)
- Tests include both unit tests and at least one integration test
- Tests pass in CI pipeline

**Priority**: Must Have

### Feature 6: Local Model Usage

**Description**: At least one development task completed using a local model via Ollama.

**Acceptance Criteria**:
- Development log documents the local model task
- Comparison with cloud model for the same or similar task
- Reflection on quality, speed, and privacy tradeoffs

**Priority**: Should Have

### Feature 7: Docker MCP Integration

**Description**: Use of Docker MCP Toolkit to extend AI tool capabilities during development.

**Acceptance Criteria**:
- MCP configuration file present in the repository
- Development log shows at least one task where MCP tools were used
- Documentation of MCP setup and usage

**Priority**: Nice to Have

## Technical Specifications

### Technology Stack

- **Language**: Student choice (Python, TypeScript/JavaScript, Go, or Rust recommended)
- **Framework**: Student choice (appropriate to the project scenario)
- **Database**: Optional, depends on project scenario
- **AI SDKs**: At least one of: `@openai/codex` (TypeScript), `openai-agents` (Python), or `@anthropic-ai/sdk`
- **CI/CD**: GitHub Actions (preferred) or equivalent
- **Version Control**: Git with GitHub

### Code Organization

- Follow language-appropriate style conventions (PEP 8 for Python, ESLint/Prettier for JS/TS)
- Organize code into logical modules or packages
- Separate application code from AI integration code
- Include configuration files for linting and formatting
- Keep secrets out of the repository (use environment variables)

### Performance Requirements

- Application should respond to user actions within 5 seconds for non-AI operations
- AI-powered features should include appropriate loading indicators or async handling
- No memory leaks or resource exhaustion under normal usage

## Documentation Requirements

### README.md Must Include

- Project description and purpose
- Prerequisites and installation instructions
- Configuration (environment variables, API keys)
- Usage guide with examples
- Architecture overview (text or diagram)
- Testing instructions
- AI tools used and how they contributed
- Known limitations

### Development Log Format

Maintain a `DEVLOG.md` file with entries in the following format:

| Date | Task | Tool Used | Prompt/Approach | Result | Refinements | Time Saved Estimate |
|------|------|-----------|-----------------|--------|-------------|---------------------|
| 2026-02-20 | Scaffold project | Codex CLI | "Create a Node.js Express API with TypeScript, ESLint, and Jest" | Generated complete project structure | Added custom ESLint rules manually | ~30 min |
| 2026-02-20 | Write auth middleware | Claude Code | "Add JWT authentication middleware to src/middleware/" | Good initial implementation | Had to fix token refresh logic | ~20 min |

**Minimum entries**: 15 entries spanning the full development timeline.

### Architecture Decision Records (ADRs)

Include at least 3 ADRs in an `docs/adr/` directory. Each ADR should follow this format:

```markdown
# ADR-001: [Decision Title]

## Status: Accepted

## Context
[Why this decision was needed]

## Decision
[What was decided]

## AI Tool Input
[How AI tools informed this decision, if applicable]

## Consequences
[What follows from this decision]
```

## Submission Checklist

- [ ] All "Must Have" functional requirements met
- [ ] Code follows language-appropriate style guidelines
- [ ] README is complete with setup instructions that work from a clean clone
- [ ] Development log has at least 15 entries
- [ ] At least 3 ADRs in docs/adr/
- [ ] Reflection document is 3-5 pages
- [ ] Test suite passes and covers core functionality
- [ ] CI/CD pipeline runs successfully
- [ ] Repository is public and accessible
- [ ] No secrets or API keys committed to the repository
- [ ] Commit history shows iterative development (not a single large commit)

---
**Navigation**: [Challenge Overview](challenge-overview.md) | [Rubric](rubric.md) | [Submission Guidelines](submission-guidelines.md)
