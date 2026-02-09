# Building a Prompt Library

A prompt library is a shared collection of proven prompts that your team refines over time. Unlike the templates in this guide (which are structural), a prompt library contains task-specific prompts that have been tested and improved through real usage.

---

## Why Build a Prompt Library?

### Without a Library

- Everyone writes prompts from scratch
- Tribal knowledge stays in individuals' heads
- Same mistakes repeated across the team
- Inconsistent output quality
- New team members start from zero

### With a Library

- Proven prompts ready to use
- Best practices encoded and shared
- Mistakes fixed once, benefit everyone
- Consistent, high-quality output
- New members productive immediately

---

## Library Structure

### Recommended Organization

```
prompt-library/
├── README.md                      # How to use and contribute
├── CONTRIBUTING.md                # Guidelines for adding prompts
│
├── planning/
│   ├── new-microservice.md
│   ├── feature-addition.md
│   ├── migration-plan.md
│   └── technical-rfc.md
│
├── implementation/
│   ├── api-endpoint.md
│   ├── database-migration.md
│   ├── helm-chart.md
│   ├── temporal-workflow.md
│   ├── grpc-service.md
│   └── cli-tool.md
│
├── testing/
│   ├── unit-tests.md
│   ├── integration-tests.md
│   ├── test-fixtures.md
│   └── mocking-strategies.md
│
├── documentation/
│   ├── api-docs.md
│   ├── readme-generation.md
│   ├── architecture-decision-record.md
│   └── runbook.md
│
├── refactoring/
│   ├── extract-function.md
│   ├── improve-error-handling.md
│   ├── add-logging.md
│   └── modernize-patterns.md
│
├── review/
│   ├── code-review-assist.md
│   ├── security-review.md
│   └── performance-review.md
│
└── debugging/
    ├── diagnose-error.md
    ├── trace-investigation.md
    └── performance-profiling.md
```

---

## Prompt Entry Template

Every prompt in the library should follow a consistent format:

```markdown
# [Task Name]

## When to Use
[Describe the specific scenario this prompt addresses]
[Include trigger phrases: "Use this when you need to..."]

## Prerequisites
- [What you need before using this prompt]
- [Files, context, or information required]
- [Reference implementations to have ready]

## Recommended Model
[Flagship / Mid-tier / Fast] — [Brief rationale]

## The Prompt

```

[The actual prompt text with placeholders]

Placeholders:

- {{PLACEHOLDER_1}} — Description of what goes here
- {{PLACEHOLDER_2}} — Description of what goes here

```

## Customization Notes
- [When to modify certain sections]
- [Common variations]
- [What to add for specific use cases]

## Expected Output
[What the LLM should produce]
[Quality indicators to verify]

## Common Issues & Fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| [Problem 1] | [Why it happens] | [How to fix] |
| [Problem 2] | [Why it happens] | [How to fix] |

## Examples
[Link to successful uses or example outputs]

## Changelog
| Date | Author | Change |
|------|--------|--------|
| YYYY-MM-DD | Name | Initial version |
| YYYY-MM-DD | Name | Added X based on feedback |
```

---

## Example Prompt Entries

### Example 1: API Endpoint

```markdown
# API Endpoint Implementation

## When to Use
Use when adding a new REST API endpoint to an existing service.
Trigger: "I need to add an endpoint for..."

## Prerequisites
- Reference endpoint from the same service
- API specification or requirements
- Request/response types (or description)
- Auth requirements

## Recommended Model
Mid-tier (Sonnet, GPT-4o) — Structured task with clear patterns

## The Prompt

```

I need to implement a new API endpoint.

## Context

- Service: {{SERVICE_NAME}}
- Reference endpoint: {{REFERENCE_FILE_PATH}}
- Framework: {{FRAMEWORK}} (e.g., Go Chi, Echo, Gin)

## New Endpoint Requirements

- Method: {{HTTP_METHOD}}
- Path: {{PATH}}
- Purpose: {{DESCRIPTION}}
- Auth: {{AUTH_REQUIREMENTS}}

## Request

{{REQUEST_BODY_DESCRIPTION_OR_TYPE}}

## Response

{{RESPONSE_BODY_DESCRIPTION_OR_TYPE}}

## Reference Implementation

[Paste the reference endpoint code here]

## Constraints

- Follow the exact patterns from the reference
- Use existing middleware for auth
- Use existing error response format
- Add structured logging matching service patterns
- Include input validation

## Session Management

Update work-notes with decisions made.

## Deliverables

1. Handler function
2. Request/response types (if new)
3. Route registration
4. Unit test file

```

## Customization Notes
- For CRUD endpoints, specify which operations
- For file uploads, add multipart handling constraints
- For async operations, specify callback/webhook patterns

## Expected Output
- Handler function matching reference style
- Types with JSON tags and validation
- Route registration code
- Table-driven unit tests

## Common Issues & Fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| Wrong error format | Didn't see your error types | Paste ErrorResponse type |
| Missing validation | Not in reference | Add explicit validation requirement |
| Different logging style | LLM default patterns | Paste a logging example |

## Changelog
| Date | Author | Change |
|------|--------|--------|
| 2024-01-15 | Jane | Initial version |
| 2024-02-01 | Bob | Added validation requirement |
```

---

### Example 2: Unit Test Generation

```markdown
# Unit Test Generation

## When to Use
Use when you need to add unit tests for existing code.
Trigger: "I need tests for...", "Add test coverage for..."

## Prerequisites
- The code to be tested
- Existing test file from same package (for patterns)
- Understanding of edge cases to cover

## Recommended Model
Mid-tier (Sonnet, GPT-4o) — Can use Fast for simple functions

## The Prompt

```

Generate unit tests for the following code.

## Code to Test

{{PASTE_CODE_HERE}}

## Reference Test File

[Paste an existing test from the same package]

## Testing Patterns

- Framework: {{TEST_FRAMEWORK}} (e.g., Go testing, pytest, Jest)
- Style: {{TABLE_DRIVEN / INDIVIDUAL}} tests
- Mocking: {{MOCKING_APPROACH}}

## Coverage Requirements

- Happy path for each public function
- Error cases: {{LIST_SPECIFIC_ERRORS}}
- Edge cases: {{LIST_EDGE_CASES}}
- Input validation failures

## Constraints

- Follow naming conventions from reference
- Use same assertion style
- Include test descriptions/names that explain intent
- No external dependencies unless in reference

## Deliverables

Complete test file with:

1. All test functions
2. Test helpers if needed
3. Mock setup if needed

```

## Customization Notes
- For database code: specify mock/fake DB approach
- For HTTP handlers: specify httptest patterns
- For concurrent code: specify race condition tests

## Expected Output
- Test functions covering all requirements
- Clear test names explaining scenarios
- Appropriate setup/teardown

## Common Issues & Fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| Wrong assertion library | Multiple options | Paste import statement |
| Tests don't compile | Missing types | Include type definitions |
| Mocks don't match | Interface changed | Paste current interface |

## Changelog
| Date | Author | Change |
|------|--------|--------|
| 2024-01-10 | Alex | Initial version |
| 2024-01-20 | Alex | Added edge case requirement |
```

---

### Example 3: Code Review Assist

```markdown
# Code Review Assistant

## When to Use
Use to get a preliminary review before requesting human review.
Trigger: "Review this code", "What issues do you see?"

## Prerequisites
- Code to review
- Context about what it's supposed to do
- Team coding standards (if documented)

## Recommended Model
Flagship (Opus, GPT-4) — Nuanced judgment required

## The Prompt

```

Review this code as a senior engineer would.

## Code

{{PASTE_CODE_HERE}}

## Context

- Purpose: {{WHAT_THIS_CODE_DOES}}
- Part of: {{LARGER_SYSTEM_CONTEXT}}
- Author experience: {{JUNIOR/MID/SENIOR}}

## Review Focus

Check for:

1. **Correctness** — Does it do what it's supposed to?
2. **Error handling** — Are failures handled properly?
3. **Edge cases** — What inputs might break this?
4. **Security** — Any vulnerabilities?
5. **Performance** — Any obvious inefficiencies?
6. **Maintainability** — Is it clear and well-structured?
7. **Testing** — Is it testable? What's hard to test?

## Team Standards

{{PASTE_RELEVANT_STANDARDS_OR_SAY_NONE}}

## Output Format

For each issue:

- **Location**: Line or section
- **Severity**: Critical / Major / Minor / Nit
- **Issue**: What's wrong
- **Suggestion**: How to fix
- **Example**: Code example if helpful

End with:

- Summary of main concerns
- What's done well
- Recommended focus for human reviewer

```

## Customization Notes
- For security-sensitive code, emphasize security section
- For performance-critical code, add specific perf concerns
- Adjust author experience to calibrate feedback

## Expected Output
- Categorized list of issues with severity
- Specific line references
- Constructive suggestions
- Balanced feedback (issues + positives)

## Common Issues & Fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| Too many nits | Default behavior | Add "Focus on significant issues" |
| Misses domain issues | Lacks context | Add more system context |
| Generic feedback | No standards | Add team coding standards |

## Changelog
| Date | Author | Change |
|------|--------|--------|
| 2024-02-01 | Sarah | Initial version |
| 2024-02-15 | Sarah | Added severity levels |
```

---

## Building Your Library

### Starting From Zero

**Week 1-2: Seed the library**

1. Identify 5-10 most common tasks your team does
2. Write initial prompts based on what's worked
3. Use the template format for consistency
4. Get 2-3 team members to try each prompt

**Week 3-4: Refine and expand**

1. Collect feedback on initial prompts
2. Fix common issues discovered
3. Add prompts for the next tier of common tasks
4. Establish contribution guidelines

**Ongoing: Maintain and grow**

1. Add prompts as new patterns emerge
2. Update when prompts stop working well
3. Archive prompts that become obsolete
4. Review library quarterly

---

### Contribution Guidelines

Include in your [CONTRIBUTING.md](http://CONTRIBUTING.md):

```markdown
# Contributing to the Prompt Library

## When to Add a Prompt
- You've used it successfully 3+ times
- Others would benefit from it
- It's not already covered by an existing prompt

## Before Submitting
- [ ] Used the prompt successfully at least 3 times
- [ ] Followed the template format
- [ ] Included all required sections
- [ ] Tested with recommended model tier
- [ ] Added at least one common issue/fix
- [ ] Had one other team member try it

## Submission Process
1. Create prompt file in appropriate directory
2. Open PR with:
   - What task this addresses
   - Evidence it works (link to successful use)
   - Any caveats or limitations
3. Get review from prompt library maintainer
4. Merge and announce in team channel

## Updating Existing Prompts
- Add changelog entry
- Explain what changed and why
- If breaking change, notify team

## Quality Bar
- Prompts must be specific enough to be useful
- Prompts must be general enough to be reusable
- "Works for me" isn't enough — must work for others
```

---

## Governance

### Maintainership

Assign 1-2 prompt library maintainers responsible for:

- Reviewing contributions
- Ensuring consistency
- Archiving obsolete prompts
- Quarterly review and cleanup
- Announcing new/updated prompts

### Quality Standards

**Prompts should be:**

- Tested (3+ successful uses)
- Documented (all template sections)
- Maintained (updated when they break)
- Specific (clear when to use)
- General (reusable across similar tasks)

**Prompts should NOT be:**

- One-off experiments
- Overly specific to one project
- Duplicates of existing prompts
- Unmaintained (owner left, no updates)

---

## Measuring Library Value

### Usage Metrics

- Which prompts are used most?
- Which prompts have the most issues?
- How often are prompts updated?
- How many team members contribute?

### Quality Metrics

- Success rate per prompt (works first try?)
- Time saved vs. writing from scratch
- Consistency of output across users

### Health Indicators

| Indicator | Healthy | Unhealthy |
| --- | --- | --- |
| Prompts added/month | 2-5 | 0 or 20+ |
| Prompts updated/quarter | 20-50% | <10% |
| Contributors | 50%+ of team | 1-2 people |
| "Prompt didn't work" complaints | Rare | Frequent |

---

## Common Prompt Patterns

As you build your library, you'll notice patterns. Here are common ones:

### The Adapter Pattern

"Convert X to Y following reference Z"

Useful for: migrations, format conversions, modernization

### The Scaffold Pattern

"Create the structure for X based on reference Y"

Useful for: new services, new components, boilerplate

### The Analyzer Pattern

"Analyze X and produce report on Y"

Useful for: code review, security review, documentation gaps

### The Generator Pattern

"Generate X for each item in Y"

Useful for: tests, documentation, repetitive code

### The Refactor Pattern

"Improve X by applying Y while preserving Z"

Useful for: cleanup, modernization, standardization

---

## Getting Started Checklist

- [ ]  Create prompt-library directory in your repo
- [ ]  Add [README.md](http://README.md) with usage instructions
- [ ]  Add [CONTRIBUTING.md](http://CONTRIBUTING.md) with guidelines
- [ ]  Create initial directory structure
- [ ]  Identify 5 most common tasks
- [ ]  Write first 5 prompts using the template
- [ ]  Have 3 team members test each prompt
- [ ]  Refine based on feedback
- [ ]  Assign a maintainer
- [ ]  Announce to team and explain how to contribute
- [ ]  Schedule quarterly review

---

## Key Takeaways

1. **Start small** — 5-10 prompts that work beats 50 untested ones
2. **Require evidence** — "Works for me" isn't enough
3. **Maintain actively** — Outdated prompts erode trust
4. **Make contributing easy** — Clear template, simple process
5. **Measure value** — Track usage and success rates
6. **Iterate** — Prompts improve with feedback

> A prompt library is a living document. Its value comes from continuous refinement, not initial creation.
>
