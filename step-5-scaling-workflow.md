# Step 5: Scaling the Workflow

This workflow scales cleanly from small tasks to large system migrations. The key is knowing when and how to adjust the structure.

---

## Scaling Dimensions

| Dimension | Small | Medium | Large |
| --- | --- | --- | --- |
| Duration | Hours to 2 days | 1-2 weeks | Multi-week |
| Files | Single [PLAN.md](http://PLAN.md) | plan/ directory | Phased sub-directories |
| Phases | 2-3 | 4-6 | 10+ with sub-phases |
| Parallelization | None | Optional | Recommended |
| Team size | 1 person | 1-2 people | Multiple contributors |

---

## Sub-Phasing for Large Projects

When phases are too large, break them into sub-phases:

```
plan/
├── phase-1a-analysis.md
├── phase-1b-design.md
├── phase-2a-scaffolding.md
├── phase-2b-core-resources.md
├── phase-2c-advanced-resources.md
├── phase-3a-unit-tests.md
├── phase-3b-integration-tests.md
└── phase-4-validation.md
```

**Rule of thumb:** Each file should be under ~200 lines and completable in 1-2 sessions.

---

## Parallel Execution

For large projects, you can parallelize across:

- Multiple LLM sessions (different chat windows)
- Multiple agents (Cursor, Codex, Claude, etc.)
- Multiple team members

**Requirements for parallelization:**

1. Clear phase boundaries (no overlapping files)
2. Defined interfaces between phases
3. Shared work-notes repository
4. Merge strategy for conflicts

**Example parallel setup:**

```
Agent A → phase-1a-analysis
Agent B → phase-1b-design (waits for 1a interface)
Agent C → phase-2a-scaffolding (independent)
```

---

## Repository Hygiene

### .gitignore Recommendations

LLM working artifacts are execution scaffolding, not production artifacts:

```
# LLM planning and execution artifacts
plan/
prompts/
work-notes/

# Optional: per-developer overrides
.llm/
.ai/
```

### When to Commit These Files

**Keep gitignored (default):**

- Day-to-day development work
- Personal productivity artifacts
- Exploratory work

**Commit deliberately:**

- Architectural RFCs becoming documentation
- Cross-team handoff plans
- Onboarding examples or workshops
- Template libraries for team reuse

**If committing:** Move to `docs/` and clean up for human readers.

---

## Team Guidelines

For teams adopting this workflow:

> LLM-generated planning, prompts, and work notes are ignored by default
> 

> and never required for code review. The code and commit messages speak
> 

> for themselves.
> 

This keeps reviews focused on outcomes, not process artifacts.

---

## Reusable Templates

Once established, templatize your artifacts:

```
templates/
├── PLAN-template.md
├── PROMPT-template.md
├── WORK-NOTES-template.md
└── PR-DESCRIPTION-template.md
```

This pattern works for:

- New microservices
- Terraform modules
- CI/CD pipelines
- Kubernetes operators
- Internal tools
- Database migrations
- API integrations

---

## Agent-Based Workflows

This workflow integrates well with agent frameworks:

**Cursor / Windsurf:**

- Load plan and prompts as context
- Use work-notes as persistent memory
- Let the agent propose commits

**Claude Projects:**

- Upload plan and reference implementations
- Maintain work-notes in project knowledge
- Export completed work

**LangGraph / Custom Agents:**

- Plan becomes the task graph
- Prompts become node instructions
- Work-notes become state persistence

---

## Measuring Success

Track these metrics to validate the workflow:

| Metric | What it tells you |
| --- | --- |
| Commits per phase | Are units appropriately sized? |
| Session count per phase | Is context being preserved? |
| Questions in work-notes | Are assumptions being documented? |
| PR review time | Are commits clear enough? |
| Rework rate | Is planning sufficient? |

---

## Common Failure Modes

**"I'll just do it without the plan"**

- Works for trivial tasks, fails for anything complex
- Leads to rework when requirements clarify

**"The plan is too detailed"**

- Move implementation details to prompts
- Keep plans at the "what" level, not "how"

**"I forgot to update work-notes"**

- Make it part of the prompt (LLM does it)
- Review notes before ending sessions

**"Commits are too big"**

- Enforce the pause-and-commit discipline
- Add explicit checkpoint instructions to prompts

**"Phases have too much overlap"**

- Redefine phase boundaries
- Add explicit "interfaces" between phases

---

## Pro Tips

**Start small:** Try the workflow on a 1-day task before a multi-week project.

**Iterate the templates:** Your first templates won't be perfect. Refine after each project.

**Share what works:** When you find a good prompt pattern, add it to the team library.

**Automate the boring parts:** Script the creation of directories and template files.
