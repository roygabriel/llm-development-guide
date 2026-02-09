# Step 4: Execution & Commits

With your plan, prompts, and work-notes structure in place, it's time to execute. This phase is about disciplined implementation with continuous documentation.

---

## The Execution Loop

```
1. Load phase prompt + current work-notes
2. LLM implements one logical unit
3. LLM updates work-notes
4. LLM proposes commit
5. You review and approve
6. Commit
7. Repeat until phase complete
```

Never skip steps 3-5. This discipline is what makes the workflow sustainable.

---

## Starting Execution

Use this prompt pattern to begin a phase:

```
I'm ready to execute Phase [X].

## Prompt
[Paste from prompts/phase-X.md]

## Current State
[Paste from work-notes/phase-X.md]

## Reference Implementation
[Paste or reference the existing code to follow]

Please:
1. Review the prompt, current state, and reference
2. Confirm your understanding of the task
3. Outline your approach before starting
4. Begin implementation of the first logical unit
```

---

## What's a "Logical Unit"?

A logical unit is the smallest piece of work that:

- Makes sense on its own
- Can be reviewed independently
- Has a clear purpose
- Doesn't leave the codebase broken

**Examples:**

- One Kubernetes resource template
- One function or method
- One configuration file
- One test file

**Not logical units:**

- "All the templates" (too big)
- "Half the deployment" (incomplete)
- "Quick fixes" (unclear scope)

---

## Instructing the LLM During Execution

```
Work incrementally on this phase.

After completing each logical unit:
1. Stop and summarize what changed
2. Explain why you made specific choices
3. Update work-notes/[phase].md with:
   - Any decisions made
   - Any assumptions
   - Session log entry
4. Propose a commit message
5. Wait for my approval before continuing

Do NOT:
- Batch multiple logical units together
- Continue past a unit without my confirmation
- Make changes outside the current phase scope
```

---

## The Commit Message Format

Use conventional commits for consistency:

```
<type>(<scope>): <brief description>

- Bullet point with more detail
- What was specifically changed
- What was intentionally NOT changed

Refs: work-notes/phase-X.md
```

**Types:** feat, fix, refactor, docs, test, chore

**Example:**

```
feat(helm): add metrics-gateway service template

- Adds ClusterIP service exposing port 9090
- Follows event-processor service patterns
- Does not include ingress (deferred to phase-3)

Refs: work-notes/phase-2b-core-resources.md
```

---

## Handling Decisions During Execution

When the LLM needs to make a choice:

```
I need to decide: [description of choice]

Options:
1. [Option A] - [tradeoff]
2. [Option B] - [tradeoff]

The reference implementation uses [what it does].

My recommendation: [Option X] because [reasoning]

Shall I proceed with this choice? I'll log it to work-notes either way.
```

**You respond:**

- "Yes, proceed"
- "No, use option Y because [reason]"
- "Let's discuss this more"

Either way, the decision gets logged.

---

## When Things Go Wrong

### Scope Creep

```
I notice this change would affect [other area]. 
This is outside the current phase scope.

Options:
1. Add to Open Questions for a later phase
2. Expand scope (requires updating the plan)
3. Create a follow-up task

How would you like to handle this?
```

### Blockers

```
I'm blocked on [issue].

I cannot proceed because [reason].

Options:
1. Pause this phase, move to another
2. Make an assumption (document it)
3. Investigate further

I've logged this to work-notes under Blockers.
```

### Mistakes

```
I made an error in [previous work].

- What went wrong: [description]
- Impact: [what's affected]
- Fix: [proposed correction]

Shall I:
1. Fix it now (new commit)
2. Amend the previous commit
3. Revert and redo

I'll update work-notes with the correction.
```

---

## PR Description Generation

At the end of a phase or feature, ask:

```
Generate a PR description for this work.

Include:
1. Summary of changes (2-3 sentences)
2. List of commits with brief descriptions
3. What was intentionally left out of scope
4. Testing performed
5. How reviewers should approach the diff
6. Any follow-up work needed

Reference the work-notes for detailed decisions.
```

---

## Example PR Description

```markdown
## Summary
Adds the metrics-gateway Helm chart following established 
event-processor patterns. Includes core Kubernetes resources
for deployment, service, and configuration.

## Changes
- `abc123` - feat(helm): add chart scaffold
- `def456` - feat(helm): add deployment template  
- `ghi789` - feat(helm): add service template
- `jkl012` - feat(helm): add configmap template

## Out of Scope
- HPA (deferred to v1.1)
- Ingress (not needed for internal service)
- PodDisruptionBudget (follow-up task created)

## Testing
- `helm lint` passes
- `helm template` generates valid YAML
- Deployed to dev cluster successfully

## Review Guide
Start with values.yaml to understand the configuration
surface, then review templates in dependency order:
ConfigMap → Deployment → Service.

## Follow-up
- [ ] Add HPA support (#123)
- [ ] Add Prometheus ServiceMonitor (#124)

Detailed decisions: see work-notes/phase-2*.md
```

---

## Pro Tips

**Review before approving commits:** Don't auto-approve. The review step catches mistakes.

**Keep commits atomic:** One logical change per commit, even if it feels slow.

**Reference work-notes in commits:** Future you will thank present you.

**Don't rush phases:** Better to finish one phase cleanly than to have three half-done.
