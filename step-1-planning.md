The first step in any LLM-assisted development is turning a vague task into a **clear, ordered plan**. This isn't optional — it's the foundation everything else builds on.

---

## Why Planning First Matters

Without a plan, you'll find yourself:

- Re-explaining context every few prompts
- Getting inconsistent outputs as the LLM loses track
- Making decisions on the fly that contradict earlier choices
- Unable to resume work after breaks

A plan becomes the **shared source of truth** between you and the LLM.

---

## The Planning Prompt Template

```
I want to [describe the goal].

I already have [reference implementation / existing patterns] that works correctly in my environment.

Please:
- Analyze what steps are required
- Assume the new work should follow the same patterns as the reference
- Produce a structured PLAN.md suitable for [context: production repo, personal project, etc.]
- Break into phases that can be executed independently
```

---

## Sizing Your Plan

| Effort Level | Plan Structure | Example |
| --- | --- | --- |
| Small (1-2 days) | Single [`PLAN.md`](http://PLAN.md) | Add a new API endpoint |
| Medium (1-2 weeks) | [`PLAN.md`](http://PLAN.md)  • Phase sections | New microservice |
| Large (multi-week) | Multiple phase files in `plan/` | Platform migration |

**The rule:** If a single file would exceed ~200 lines, split it.

---

## Plan Directory Structure (Large Projects)

```
plan/
├── phase-1a-analysis.md
├── phase-1b-design.md
├── phase-2a-scaffolding.md
├── phase-2b-core-resources.md
└── phase-3-validation.md
```

Each phase file should be self-contained enough that:

- An LLM can load just that phase and work effectively
- A different developer could pick up that phase
- You can parallelize phases across multiple sessions

---

## What Makes a Good Plan

**Include:**

- Clear goals and success criteria
- Ordered phases with dependencies noted
- References to existing patterns or implementations
- Environment assumptions (dev, staging, prod)
- Known constraints or requirements

**Avoid:**

- Implementation details (save for prompts)
- Code snippets (save for execution)
- Ambiguous language ("make it better")

---

## Example: Helm Chart Plan

See the **Example: Helm Chart** page for a complete worked example of planning a new Helm chart based on an existing reference.

---

## Example: Ansible to Temporal Plan

See the **Example: Ansible to Temporal** page for planning a migration from Ansible playbooks to Go Temporal workflows.

---

## Pro Tips

**Ask for critique:** After the LLM generates a plan, ask: "What are the risks or gaps in this plan? What might we be missing?"

**Version your plans:** When requirements change, don't edit the plan in place — create a new version so you can track evolution.

**Include "Definition of Done":** Each phase should have clear completion criteria that you can verify.

**Reference existing work:** Always point the LLM at working examples in your codebase. "Follow the patterns in X" is worth 1000 words of description.
