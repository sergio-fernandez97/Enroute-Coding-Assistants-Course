# Final Challenge - Grading Rubric

> **Last Updated**: 2026-02-17

## Total Points: 300

---

### Functionality (90 points / 30%)

| Criteria | Exemplary (81-90) | Proficient (72-80) | Developing (54-71) | Needs Improvement (0-53) |
|----------|-------------------|---------------------|---------------------|--------------------------|
| **Core Features** | All requirements met and exceeded; application is polished and complete | All "Must Have" requirements met; application works reliably | Most "Must Have" requirements met; some features incomplete | Many requirements missing; application does not work reliably |
| **AI Integration** | SDK-based AI feature is sophisticated, well-integrated, and adds clear value | SDK-based AI feature works correctly and is useful | SDK-based AI feature is basic but functional | AI integration missing, broken, or trivial |
| **CI/CD Pipeline** | Pipeline includes multiple AI steps, runs reliably, handles failures gracefully | Pipeline includes one AI step and runs successfully | Pipeline exists but AI step is minimal or unreliable | No CI/CD pipeline or no AI-assisted step |
| **Test Suite** | Comprehensive tests (>80% coverage), includes unit and integration tests | Good test coverage (>60%), tests pass in CI | Basic tests exist but coverage is low or some tests fail | Few or no tests; tests do not run |
| **Edge Cases** | Handles all edge cases; robust error handling throughout | Handles most edge cases; good error handling | Some edge case handling; basic error handling | Poor error handling; crashes on unexpected input |

### Code Quality (60 points / 20%)

| Criteria | Exemplary (54-60) | Proficient (48-53) | Developing (36-47) | Needs Improvement (0-35) |
|----------|-------------------|---------------------|---------------------|--------------------------|
| **Organization** | Excellent separation of concerns; logical module structure; clean architecture | Well organized; clear module boundaries | Adequate organization; some messy areas | Poor organization; no clear structure |
| **Readability** | Exceptionally clear code; self-documenting naming; consistent style | Clear and readable; consistent formatting | Somewhat readable; inconsistent style | Difficult to read; no style consistency |
| **Best Practices** | Exemplifies language best practices; no security issues; proper dependency management | Follows best practices; no major issues | Some best practices followed; minor issues | Ignores conventions; security concerns present |
| **Commit History** | Clean, atomic commits with descriptive messages; logical progression | Good commit history; meaningful messages | Adequate commits; some large or unclear commits | Single large commit or incomprehensible history |

### AI Tool Usage (75 points / 25%)

| Criteria | Exemplary (68-75) | Proficient (60-67) | Developing (45-59) | Needs Improvement (0-44) |
|----------|-------------------|---------------------|---------------------|--------------------------|
| **Prompt Engineering** | Sophisticated, iterative prompts; context-task-constraint pattern used consistently; prompts evolve over time | Effective prompts with good specificity; some iteration shown | Basic prompts; limited refinement; mostly generic instructions | Poor or no prompt documentation; copy-paste without thought |
| **Tool Selection** | Optimal tool choices for each task; clear rationale for when to use which tool; effective multi-tool workflow | Good tool choices; uses at least two tools appropriately | Uses tools but selection seems arbitrary; limited tool diversity | Only one tool used; or tools used inappropriately |
| **Multi-Tool Comparison** | Detailed comparison of tools for the same task; insightful analysis of tradeoffs; data-driven conclusions | Compares two tools with reasonable analysis | Basic comparison present but lacks depth | No comparison or superficial mention only |
| **Critical Thinking** | Excellent judgment on when to use and not use AI; documents cases where manual work was better; shows sophisticated understanding of AI limitations | Good judgment; some discussion of limitations | Some awareness of when AI is not the best approach | Uncritical acceptance of all AI output; no discussion of limitations |
| **Development Log** | 20+ detailed entries; spans full timeline; includes prompts, results, and refinements; insightful notes | 15-19 entries; good coverage; includes key details | 10-14 entries; gaps in timeline or missing details | Fewer than 10 entries; clearly fabricated or superficial |

### Documentation (45 points / 15%)

| Criteria | Exemplary (41-45) | Proficient (36-40) | Developing (27-35) | Needs Improvement (0-26) |
|----------|-------------------|---------------------|---------------------|--------------------------|
| **README** | Professional quality; complete setup instructions that work first try; architecture overview; excellent usage guide | Clear and complete; setup works; good organization | Adequate but missing some sections; setup mostly works | Incomplete; setup instructions fail; missing key sections |
| **ADRs** | 4+ well-written ADRs; clear context, reasoning, and consequences; AI input documented | 3 ADRs with good structure and reasoning | 2 ADRs or ADRs lack depth | Missing or fewer than 2 ADRs |
| **Code Comments** | Strategic comments explaining "why" not "what"; AI-generated sections clearly marked | Good inline documentation; mostly explains rationale | Basic comments; some AI sections marked | No comments or only auto-generated boilerplate |
| **Setup Guide** | Works perfectly from a clean clone; includes troubleshooting section | Clear instructions; works with minor adjustments | Workable but requires assumptions or external knowledge | Does not work; missing critical steps |

### Reflection (30 points / 10%)

| Criteria | Exemplary (27-30) | Proficient (24-26) | Developing (18-23) | Needs Improvement (0-17) |
|----------|-------------------|---------------------|---------------------|--------------------------|
| **Depth of Analysis** | Deep, specific insights about AI-assisted development; connects experience to broader industry trends | Good insights with concrete examples | Surface-level observations; limited specificity | Generic statements; no real analysis |
| **Tool Comparison** | Nuanced comparison with specific examples; discusses context-dependent tradeoffs | Reasonable comparison with some examples | Basic comparison; mostly lists features | No meaningful comparison |
| **Growth and Evolution** | Clear evidence of skill progression; documents how approach changed over time | Shows some evolution in approach | Limited evidence of growth | No discussion of learning or growth |
| **Critical Perspective** | Balanced view; discusses both strengths and limitations; identifies cases where AI was unhelpful; proposes improvements | Good balance of positive and negative; some critical analysis | Mostly positive with limited criticism | Uncritical praise or dismissal; no balanced perspective |
| **Future Application** | Concrete, actionable plans for using AI tools in future work; identifies specific use cases | General plans with some specifics | Vague statements about future use | No forward-looking analysis |

---

## Bonus Points (Up to 15 points)

| Bonus Criteria | Points | Description |
|----------------|--------|-------------|
| Exceptional creativity | Up to 5 | Project idea or implementation is notably creative or innovative |
| Beyond requirements | Up to 5 | Includes "Nice to Have" features or exceeds scope meaningfully |
| Innovative AI usage | Up to 5 | Novel use of AI tools not covered in course (e.g., custom agent architectures, creative MCP integrations) |

## Deductions

| Deduction | Points |
|-----------|--------|
| Late submission | -10 points per day (max 5 days, then 0) |
| Missing deliverable | -30 points per missing item |
| Secrets committed to repository | -20 points |
| Fabricated development log entries | -50 points + academic integrity review |
| Cannot explain submitted code | -50 points + academic integrity review |
| No commit history (single commit) | -15 points |

---

## Grade Scale

| Grade | Points | Percentage |
|-------|--------|------------|
| A | 270-300 | 90-100% |
| B | 240-269 | 80-89% |
| C | 210-239 | 70-79% |
| D | 180-209 | 60-69% |
| F | Below 180 | Below 60% |

---
**Navigation**: [Challenge Overview](challenge-overview.md) | [Requirements](requirements.md) | [Submission Guidelines](submission-guidelines.md)
