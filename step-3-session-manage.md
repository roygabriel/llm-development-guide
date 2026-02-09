# Step 3: Session Management & Context Preservation

This is the most overlooked aspect of LLM-assisted development. Without proper session management, you lose context, repeat work, and make inconsistent decisions.

---

## The Problem

LLMs have no memory between sessions. Every time you start a new chat:

- Previous decisions are forgotten
- Assumptions need re-explanation
- The LLM might make contradictory choices
- You waste time re-establishing context

The solution: **externalize memory into work-notes**.

---

## Work Notes Directory Structure

Mirror your plan and prompt phases exactly:

```
work-notes/
├── phase-1a-analysis.md
├── phase-1b-design.md
├── phase-2a-scaffolding.md
├── phase-2b-core-resources.md
└── phase-3-validation.md
```

This alignment allows any session to:

- Load only relevant context
- Avoid reprocessing unrelated phases
- Resume work deterministically

---

## Work Note Template

```markdown
# Phase 2A — Chart Scaffolding

## Status
- [ ] Started
- [ ] In Progress  
- [ ] Blocked
- [ ] Complete

## Decisions
<!-- Log every decision with rationale -->
- Decision: Using RollingUpdate strategy for Deployment
  - Rationale: Matches event-processor pattern, safer for stateless services
  - Date: 2024-01-15

## Assumptions
<!-- Things we're assuming to be true -->
- metrics-gateway exposes metrics on port 9090
- Service will be ClusterIP only (no external access)

## Open Questions
<!-- Unresolved items for later -->
- [ ] Should we support HPA in v1?
- [ ] What's the memory baseline for sizing?

## Session Log
<!-- Chronological log of work sessions -->

### Session 2024-01-15 10:30
- Created initial Chart.yaml
- Scaffolded values.yaml with defaults from event-processor
- **Blocker:** Need to confirm image repository naming convention
- **Next:** Complete templates/ structure once blocker resolved

### Session 2024-01-15 14:00
- Resolved: Using `registry.internal/platform/` prefix
- Completed templates/ directory structure
- Ready for phase-2b

## Commits
<!-- Track commits made during this phase -->
- `abc123` - feat(helm): add metrics-gateway chart scaffold
- `def456` - feat(helm): add deployment template
```

---

## The Session Discipline

### Starting a Session

1. Load the relevant phase prompt from `prompts/`
2. Load the current work-notes for that phase
3. Tell the LLM: "Review the work notes and continue from where we left off"

```
I'm continuing work on Phase 2A.

Here's the prompt: [paste from prompts/phase-2a-scaffolding.md]

Here's the current state: [paste from work-notes/phase-2a-scaffolding.md]

Review the notes and continue from the last session.
```

### During a Session

Instructing the LLM to maintain notes:

```
As you work:
1. Update the Session Log with what you're doing
2. Add any new Decisions with rationale
3. Add any new Assumptions
4. Move resolved questions out of Open Questions
5. After each logical unit, pause and show me the updated notes section
```

### Ending a Session

```
Before we stop:
1. Update the Session Log with current status
2. Note any blockers or next steps
3. Ensure all decisions made today are logged
4. Show me the complete updated work-notes file
```

---

## Commit After Each Task

The commit discipline is essential:

```
After completing each logical unit of work:

1. Stop implementation
2. Summarize what changed and why
3. Propose a commit message
4. Update work-notes with the commit reference
5. Wait for my approval before continuing

Do not batch multiple logical changes into one commit.
```

**Why this matters:**

- Small commits are reviewable
- Easy to revert specific changes
- Clear history of decisions
- Reviewers understand intent

---

## Example Commit Flow

**LLM output:**

```
Completed: Deployment template for metrics-gateway

Changes:
- Created templates/deployment.yaml
- Configured image, resources, probes via values.yaml
- Followed event-processor patterns exactly

Proposed commit message:
feat(helm): add metrics-gateway deployment template

- Adds Deployment template following event-processor patterns
- Configures image, resources, and probes via values.yaml
- No service or ingress changes included

Shall I proceed with the commit, or would you like changes?
```

---

## Handling Multi-Day Work

For work spanning multiple days:

1. **End of day:** Complete work-notes update, commit everything in progress
2. **Start of day:** Load notes, ask LLM to summarize current state
3. **Context refresh prompt:**

```
I'm resuming work after a break. Please:
1. Read the work-notes for the current phase
2. Summarize the current state in 3-4 sentences
3. List any blockers or open questions
4. Confirm what the next step should be
```

---

## Handling Interruptions

If you need to switch context mid-task:

```
I need to pause this work. Before we stop:
1. Document exactly where we are in the Session Log
2. Note any partially completed work
3. List the exact next step to resume
4. Show me the updated notes
```

---

## Pro Tips

**Be paranoid about context:** If it's not written down, it doesn't exist next session.

**Date everything:** Include timestamps in session logs so you can track velocity and patterns.

**Link commits to notes:** Reference commit hashes in work-notes, reference work-notes in commit messages.

**Use status checkboxes:** Quick visual scan shows where you are across phases.

**Keep notes in the repo:** Even if gitignored, keep them locally with the code for easy reference.
