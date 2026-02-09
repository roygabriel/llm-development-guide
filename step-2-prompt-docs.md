# Step 2: Creating Prompt Documents

Once you have a plan, the next step is converting it into **reusable, high-quality prompts**. This eliminates the mental overhead of re-explaining tasks and ensures consistency across sessions.

---

## Why Prompt Documents Matter

Prompt documents:

- Encode your intent precisely
- Can be reused for similar future work
- Allow handoff between team members or agents
- Prevent prompt drift (accidentally changing requirements)
- Create an audit trail of what was asked

---

## The Prompt Generation Request

```
Using the PLAN.md above, create a prompts/ directory with:

- One prompt file per phase
- Prompts written so they can be used verbatim with an LLM
- Clear instructions and constraints in each prompt
- References to the relevant work-notes file for that phase
- Instructions to update session notes as work progresses
```

---

## Prompt File Structure

Align prompts with plan phases:

```
prompts/
├── phase-1a-analysis.md
├── phase-1b-design.md
├── phase-2a-scaffolding.md
├── phase-2b-core-resources.md
└── phase-3-validation.md
```

---

## Anatomy of a Good Prompt

```markdown
# Phase 2A — Chart Scaffolding

## Role
You are an expert Kubernetes and Helm engineer.

## Context
- Reference implementation: `charts/event-processor/`
- Target: new chart for `metrics-gateway`
- Plan reference: `plan/phase-2a-scaffolding.md`

## Task
Create the initial Helm chart scaffold for `metrics-gateway`.

## Constraints
- Follow Helm v3 best practices
- Match structure of event-processor exactly
- Do not include environment-specific values yet
- Use the same helper templates naming conventions

## Session Management
- Update `work-notes/phase-2a-scaffolding.md` with:
  - Decisions made and rationale
  - Any assumptions
  - Open questions for later phases
- Do not proceed to next phase until notes are updated

## Deliverables
1. `Chart.yaml`
2. `values.yaml` with sane defaults
3. `templates/` directory structure
4. `templates/_helpers.tpl`

## Completion Criteria
- `helm lint` passes
- Structure matches reference chart
- Session notes updated
```

---

## Key Elements to Include

| Element | Purpose |
| --- | --- |
| **Role** | Sets the LLM's expertise context |
| **Context** | References plans, existing code, environment |
| **Task** | Clear statement of what to accomplish |
| **Constraints** | Boundaries and requirements |
| **Session Management** | Where and how to track progress |
| **Deliverables** | Concrete outputs expected |
| **Completion Criteria** | How to know when done |

---

## Session Management in Prompts

Always include explicit instructions for maintaining session state:

```markdown
## Session Management
As you work:
1. Log decisions to `work-notes/[phase].md` under "## Decisions"
2. Log assumptions under "## Assumptions"
3. Log questions under "## Open Questions"
4. After completing a logical unit, summarize for commit
5. Do not continue past a checkpoint without confirming notes are updated
```

This ensures the LLM acts as both implementer AND scribe.

---

## Commit Instructions in Prompts

Include explicit commit guidance:

```markdown
## Commit Discipline
After completing each logical unit:
1. Summarize what changed
2. Explain why the change was made
3. Propose a commit message following conventional commits
4. Wait for confirmation before proceeding

Commit message format:
feat(scope): brief description

- Bullet point details
- What was intentionally left out
```

---

## Pro Tips

**Be specific about "done":** Vague completion criteria lead to incomplete work or scope creep.

**Include negative constraints:** "Do NOT include X yet" is as important as "DO include Y."

**Reference by path:** Always use exact file paths, not descriptions like "the config file."

**Build in checkpoints:** For longer phases, add explicit pause points where the LLM should stop and sync.
