# Templates & Checklists

Ready-to-use templates for plans, prompts, work-notes, and checklists. Copy and adapt for your projects.

---

## Plan Template

```markdown
# [Project Name] Plan

## Overview
[1-2 sentence description of what we're building]

## Goals
- [Primary goal]
- [Secondary goal]
- [Success criteria]

## Context
- Reference implementation: [path or link]
- Environment: [dev/staging/prod]
- Timeline: [estimated duration]

## Phase 1: [Phase Name]
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

## Phase 2: [Phase Name]
- [ ] Task 1
- [ ] Task 2

## Phase N: Validation
- [ ] Tests pass
- [ ] Deployed to [environment]
- [ ] Reviewed and approved

## Definition of Done
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

## Out of Scope
- [What we're explicitly NOT doing]
- [Deferred to future work]

## Risks & Open Questions
- [Risk 1]
- [Question 1]
```

---

## Prompt Template

```markdown
# Phase [X] — [Phase Name]

## Role
You are an expert [relevant expertise].

## Context
- Plan reference: [path to plan]
- Reference implementation: [path to reference code]
- Previous phase: [path to previous work-notes]
- Current target: [what we're creating]

## Task
[Clear statement of what to accomplish in this phase]

## Deliverables
1. [Deliverable 1]
2. [Deliverable 2]
3. [Deliverable 3]

## Constraints
- [Constraint 1]
- [Constraint 2]
- Do NOT [negative constraint]

## Session Management
As you work, update `work-notes/phase-[X].md` with:
- Decisions made (with rationale)
- Assumptions
- Open questions
- Session log entries

Do not proceed to next phase until notes are updated.

## Commit Discipline
After completing each logical unit:
1. Stop and summarize what changed
2. Explain why choices were made
3. Propose a commit message (conventional commits format)
4. Wait for approval before continuing

Do not batch multiple logical units into one commit.

## Completion Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] Work-notes updated
- [ ] All commits approved
```

---

## Work Notes Template

```markdown
# Phase [X] — [Phase Name]

## Status
- [ ] Not Started
- [ ] In Progress
- [ ] Blocked
- [ ] Complete

## Decisions
<!-- Log every decision with rationale -->

### [Decision Title]
- **Decision:** [What was decided]
- **Rationale:** [Why this choice was made]
- **Alternatives considered:** [Other options]
- **Date:** [YYYY-MM-DD]

## Assumptions
<!-- Things we're assuming to be true -->
- [Assumption 1]
- [Assumption 2]

## Open Questions
<!-- Unresolved items -->
- [ ] [Question 1]
- [ ] [Question 2]

## Blockers
<!-- Things preventing progress -->
- [Blocker 1] - [Status/Owner]

## Session Log
<!-- Chronological log of work sessions -->

### Session [YYYY-MM-DD HH:MM]
- [What was accomplished]
- [Decisions made]
- [Blockers encountered]
- **Next:** [What to do next session]

## Commits
<!-- Track commits made during this phase -->
- `[hash]` - [commit message]

## References
<!-- Links to related docs, issues, PRs -->
- [Reference 1]
```

---

## PR Description Template

```markdown
## Summary
[2-3 sentences describing what this PR accomplishes]

## Changes
- `[commit hash]` - [brief description]
- `[commit hash]` - [brief description]

## Out of Scope
- [What was intentionally NOT included]
- [Deferred to follow-up work]

## Testing
- [How this was tested]
- [Test commands or results]

## Review Guide
[How reviewers should approach this PR]
- Start with [file/area]
- Key decisions explained in [location]

## Follow-up
- [ ] [Follow-up task 1] (#issue)
- [ ] [Follow-up task 2] (#issue)

## References
- Work notes: [path to work-notes]
- Plan: [path to plan]
```

---

## Session Start Checklist

```markdown
## Starting a Session

- [ ] Identify which phase I'm working on
- [ ] Load the phase prompt from `prompts/`
- [ ] Load current work-notes for the phase
- [ ] Review any blockers or open questions
- [ ] Confirm the LLM understands current state
- [ ] Set clear goal for this session

## Prompt to Resume Work

I'm continuing work on Phase [X].

Here's the prompt:
[Paste from prompts/phase-X.md]

Here's the current state:
[Paste from work-notes/phase-X.md]

Please:
1. Review the prompt and current state
2. Summarize where we left off (3-4 sentences)
3. List any blockers or open questions
4. Confirm the next step to take
```

---

## Session End Checklist

```markdown
## Ending a Session

- [ ] All work committed (no uncommitted changes)
- [ ] Work-notes updated with:
  - [ ] Session log entry with timestamp
  - [ ] Any new decisions logged
  - [ ] Any new assumptions logged
  - [ ] Open questions updated
  - [ ] Next steps documented
- [ ] Status checkbox updated
- [ ] No blockers left undocumented

## Prompt to End Session

Before we stop, please:
1. Update the Session Log with:
   - What we accomplished
   - Any decisions made
   - Current blockers
   - Exact next step for resumption
2. Show me the complete updated work-notes section
3. Confirm all changes are committed
```

---

## Phase Completion Checklist

```markdown
## Completing a Phase

- [ ] All deliverables created
- [ ] All completion criteria met
- [ ] Tests passing (if applicable)
- [ ] All commits have clear messages
- [ ] Work-notes marked complete
- [ ] Open questions either resolved or moved to next phase
- [ ] PR created (if applicable)
- [ ] Ready for next phase

## Handoff to Next Phase

Phase [X] is complete.

### Summary
[What was accomplished]

### Decisions Made
[Key decisions that affect future phases]

### Remaining Questions
[Questions deferred to later phases]

### Ready for Phase [X+1]
- Artifacts created: [list]
- Dependencies satisfied: [list]
```

---

## Directory Structure Template

```
project/
├── plan/
│   ├── overview.md           # High-level plan
│   ├── phase-1-analysis.md   # Detailed phase plans
│   ├── phase-2-design.md
│   └── phase-3-implement.md
├── prompts/
│   ├── phase-1-analysis.md   # Reusable prompts
│   ├── phase-2-design.md
│   └── phase-3-implement.md
├── work-notes/
│   ├── phase-1-analysis.md   # Session state
│   ├── phase-2-design.md
│   └── phase-3-implement.md
└── [actual project files]
```

---

## .gitignore Addition

```
# LLM planning and execution artifacts
plan/
prompts/
work-notes/

# Per-developer LLM artifacts
.llm/
.ai/
.cursor/
```

---

## Quick Reference Card

| Situation | Action |
| --- | --- |
| Starting new work | Create plan first |
| Plan > 200 lines | Split into phases |
| Starting a session | Load prompt + work-notes |
| Made a decision | Log to work-notes immediately |
| Completed logical unit | Propose commit, wait for approval |
| Ending session | Update session log, confirm commits |
| Returning after break | Ask LLM to summarize state |
| Blocked | Document blocker, move to different phase |
| Scope creep detected | Add to Open Questions, don't act |
| Phase complete | Update status, create PR description |
