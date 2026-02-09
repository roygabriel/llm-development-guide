# Team Collaboration Patterns

This page covers how to effectively use LLM-assisted development in a team setting, including handoffs, shared contexts, and collaborative workflows.

---

## The Challenge of Team LLM Work

LLM sessions are inherently individual — your conversation history, context, and decisions exist only in your session. This creates challenges:

- How do you hand off work to a teammate?
- How do you share effective prompts?
- How do you maintain consistency across the team?
- How do you review LLM-assisted work?

The workflow in this guide (plans, prompts, work-notes) solves these problems by **externalizing context into shareable artifacts**.

---

## Handoff Patterns

### Pattern 1: Mid-Phase Handoff

**Scenario:** You need to hand off work in the middle of a phase (vacation, priority shift, etc.)

**What to provide:**

1. **Updated work-notes** with:
    - Current status clearly marked
    - All decisions made so far (with rationale)
    - Open questions and blockers
    - Detailed session log of recent work
    - Exact next step to take
2. **The prompt file** for the current phase
3. **Context files:**
    - Reference implementations mentioned
    - Any files modified so far
    - Test results or validation output

**Handoff template:**

```markdown
## Handoff: [Phase Name]

### Current Status
[One paragraph: what's done, what's in progress, what's blocked]

### Files to Review
- [List of files created/modified]
- [Reference files being used]

### Key Decisions Made
- [Decision 1]: [Rationale]
- [Decision 2]: [Rationale]

### Open Questions (Need Resolution)
- [ ] [Question 1]
- [ ] [Question 2]

### Immediate Next Step
[Exactly what to do next, as specific as possible]

### How to Resume
1. Load the prompt: prompts/phase-X.md
2. Load work-notes: work-notes/phase-X.md
3. Start with: "[Specific prompt to continue]"
```

---

### Pattern 2: Phase Boundary Handoff

**Scenario:** You completed a phase, someone else will do the next phase.

**What to provide:**

1. **Completed work-notes** for your phase (marked complete)
2. **Summary of decisions** that affect future phases
3. **PR or commits** for review
4. **Updated plan** if anything changed

**This is cleaner than mid-phase** because the work is at a natural boundary. The next person can start fresh with the next phase's prompt.

---

### Pattern 3: Pair/Mob Programming with LLMs

**Scenario:** Two or more people working together with LLM assistance.

**Approaches:**

**Driver/Navigator with LLM:**

- Driver: Executes prompts, manages the LLM session
- Navigator: Reviews output, catches issues, suggests improvements
- Rotate roles every 30-60 minutes

**Shared Screen, Shared Context:**

- One person runs the session, others observe and contribute
- Anyone can suggest prompt improvements
- Decisions are made collaboratively and logged immediately

**Parallel Phases:**

- Split work by phase (Person A: phase 2a, Person B: phase 2b)
- Sync at phase boundaries
- Requires clear interfaces between phases

---

## Shared Prompt Libraries

### Why Maintain Shared Prompts

- **Consistency:** Everyone follows the same patterns
- **Efficiency:** Don't reinvent prompts for common tasks
- **Quality:** Prompts improve over time with team input
- **Onboarding:** New team members start with proven prompts

### Organizing a Prompt Library

```
team-prompts/
├── README.md                    # How to use this library
├── planning/
│   ├── new-service.md           # Planning a new microservice
│   ├── feature-work.md          # Planning a feature addition
│   └── migration.md             # Planning a migration
├── implementation/
│   ├── helm-chart.md            # Creating Helm charts
│   ├── temporal-workflow.md     # Creating Temporal workflows
│   ├── api-endpoint.md          # Adding API endpoints
│   └── database-migration.md    # Database schema changes
├── testing/
│   ├── unit-tests.md            # Generating unit tests
│   └── integration-tests.md     # Generating integration tests
└── review/
    ├── code-review.md           # Reviewing code with LLM assistance
    └── security-review.md       # Security-focused review
```

### Prompt Library Entry Template

```markdown
# [Task Type] Prompt

## When to Use
[Describe the scenario this prompt is designed for]

## Prerequisites
- [What you need before using this prompt]
- [Reference files required]

## The Prompt
[The actual prompt template with placeholders]

## Customization Points
- [PLACEHOLDER_1]: [What to put here]
- [PLACEHOLDER_2]: [What to put here]

## Expected Output
[What the LLM should produce]

## Common Issues
- [Issue 1]: [How to fix]
- [Issue 2]: [How to fix]

## Examples
[Link to successful uses of this prompt]

## Changelog
- [Date]: [Who] - [What changed and why]
```

---

## Code Review for LLM-Assisted Work

### What Reviewers Should Know

When reviewing LLM-assisted work:

1. **The workflow artifacts exist** — Plans, prompts, and work-notes were used
2. **Decisions are documented** — Check work-notes for rationale
3. **Reference implementations were followed** — Output should match team patterns
4. **Commits are atomic** — Each commit should be one logical unit

### LLM-Specific Review Checklist

**Common LLM Mistakes to Watch For:**

- [ ]  **Hallucinated APIs** — Do all imports and method calls actually exist?
- [ ]  **Outdated patterns** — Is the code using current library versions?
- [ ]  **Missing error handling** — LLMs often generate happy-path only
- [ ]  **Generic instead of specific** — Does it match YOUR codebase patterns?
- [ ]  **Incomplete implementations** — Are there TODOs or placeholder comments?
- [ ]  **Copy-paste artifacts** — Comments or names from reference that weren't updated?
- [ ]  **Security gaps** — Auth checks, input validation, SQL injection?
- [ ]  **Test quality** — Do tests actually test behavior, or just exist?

**Review Efficiency Tips:**

- Start with work-notes to understand decisions
- Check that output matches stated reference implementations
- Focus on logic and edge cases, not style (LLMs are good at style)
- Verify the code runs, not just that it looks right

### Commit Message Expectations

LLM-assisted commits should follow the same standards as any other commits:

```
feat(scope): brief description

- What changed
- Why it changed
- What was intentionally NOT changed

Refs: work-notes/phase-X.md
```

The `Refs:` line helps reviewers find detailed decision rationale.

---

## Maintaining Team Consistency

### Shared Reference Implementations

Maintain a set of "golden examples" that everyone references:

```
reference-implementations/
├── README.md                    # Index and usage guide
├── services/
│   └── example-service/         # Reference microservice
├── helm-charts/
│   └── example-chart/           # Reference Helm chart
├── workflows/
│   └── example-workflow.go      # Reference Temporal workflow
└── api/
    └── example-endpoint.go      # Reference API endpoint
```

**Rules for reference implementations:**

- Keep them up to date with current standards
- Document WHY patterns are the way they are
- Review changes to references carefully (they affect all future work)
- Version them if patterns evolve

### Team Conventions Document

Maintain a conventions doc that LLM prompts can reference:

```markdown
# Team Conventions

## Naming
- Services: kebab-case (metrics-gateway, not metricsGateway)
- Go packages: lowercase, no underscores
- Helm charts: same as service name

## Code Patterns
- Error handling: Wrap with pkg/errors, include context
- Logging: Use structured logging with zap
- Configuration: Environment variables via internal/config

## File Locations
- API handlers: internal/api/
- Business logic: internal/service/
- Database: internal/repository/

## Testing
- Unit tests: *_test.go next to source
- Integration tests: test/integration/
- Minimum coverage: 80%
```

Include this in prompts: "Follow the conventions in docs/[conventions.md](http://conventions.md)"

---

## Onboarding New Team Members

### LLM Workflow Onboarding Checklist

**Week 1: Fundamentals**

- [ ]  Read this LLM Development guide (all pages)
- [ ]  Set up approved LLM tools (see Security page)
- [ ]  Review team prompt library
- [ ]  Review reference implementations

**Week 2: Guided Practice**

- [ ]  Complete a small task using the full workflow (with mentor)
- [ ]  Create plan, prompts, work-notes for a real task
- [ ]  Practice handoff by documenting for mentor review
- [ ]  Submit first LLM-assisted PR

**Week 3: Independent Work**

- [ ]  Complete a task independently using the workflow
- [ ]  Contribute improvement to team prompt library
- [ ]  Review someone else's LLM-assisted PR

### Pairing New Members with Power Users

Pair new team members with experienced LLM users for:

- First few tasks using the workflow
- Prompt crafting and refinement
- Model selection decisions
- Learning team-specific patterns

---

## Communication Patterns

### Async Updates

When working async, post updates that help teammates understand LLM-assisted work:

```
**Update: metrics-gateway Helm chart**

Completed Phase 2 (scaffold) using the Helm chart workflow.
- Work-notes: work-notes/phase-2-scaffold.md
- Commits: abc123, def456
- Decisions: Using event-processor as reference (rationale in notes)

Starting Phase 3 tomorrow. @jane can take over if needed - 
handoff notes are current.
```

### Requesting Help

When asking for help with LLM work:

```
**Stuck on: Temporal workflow compensation logic**

- Prompt I'm using: [paste or link]
- What I expected: [description]
- What I got: [description]
- Model: Claude Sonnet
- Attempts: 3 variations, same issue

Suspect it's a model capability issue. Should I try Opus, 
or is there a better prompt pattern for this?
```

---

## Anti-Patterns to Avoid

### "It worked for me"

**Problem:** Sharing prompts without context, then wondering why others get different results.

**Solution:** Document the model, the reference files used, and any specific context.

### Siloed Prompt Development

**Problem:** Everyone develops their own prompts, no sharing or improvement.

**Solution:** Contribute effective prompts to the team library; iterate together.

### Undocumented Handoffs

**Problem:** "Here's the code, you figure it out" without work-notes or context.

**Solution:** Enforce handoff documentation as part of the workflow.

### Review Theater

**Problem:** Rubber-stamping LLM-assisted PRs because "the AI wrote it."

**Solution:** Apply the same review standards; use the LLM-specific checklist.
