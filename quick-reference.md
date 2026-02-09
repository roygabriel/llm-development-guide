# Quick Reference Card

A single-page reference for the LLM development workflow. Print this or keep it open in a tab.

---

## The Workflow (30-Second Version)

```
1. PLAN    → Create plan/ with phases
2. PROMPT  → Create prompts/ for each phase
3. NOTES   → Create work-notes/ to track state
4. EXECUTE → Implement + update notes
5. COMMIT  → After each logical unit
```

---

## Model Selection

| Task Type | Model Tier | Examples |
| --- | --- | --- |
| Planning, architecture, debugging | **Flagship** | Claude Opus / Sonnet 4.5, GPT-4o, Gemini 2.0 Pro |
| Implementation with references | **Mid-tier** | Claude Sonnet 3.5, GPT-4o-mini, Gemini 2.0 Flash |
| Boilerplate, syntax, simple tasks | **Fast** | Claude Haiku, GPT-4.1-mini/nano, Gemini Flash Lite |

**Rule:** If you're fighting the output, upgrade the model.

---

## Before Every Prompt

- [ ]  Include reference implementation
- [ ]  Specify constraints clearly
- [ ]  State what NOT to do
- [ ]  Include path to work-notes
- [ ]  Add commit instructions

---

## Session Start

```
I'm continuing work on Phase [X].

Prompt: [paste from prompts/phase-X.md]
Current state: [paste from work-notes/phase-X.md]
Reference: [paste relevant code]

Review and continue from where we left off.
```

---

## Session End

```
Before stopping:
1. Update Session Log with current status
2. Note any blockers or next steps
3. Ensure all decisions are logged
4. Show me the updated work-notes
```

---

## Commit Discipline

**After each logical unit:**

1. Stop implementing
2. Summarize what changed
3. Propose commit message
4. Wait for approval

**Commit format:**

```
feat(scope): brief description

- What changed
- What was intentionally left out

Refs: work-notes/phase-X.md
```

---

## Work Notes Template

```markdown
# Phase X — [Name]

## Status
- [ ] In Progress

## Decisions
- [Decision]: [Rationale]

## Assumptions
- [Assumption]

## Open Questions
- [ ] [Question]

## Session Log
### [Date Time]
- [What was done]
- Next: [Next step]

## Commits
- `hash` - message
```

---

## NEVER Share with LLMs

| Category | Examples |
| --- | --- |
| Credentials | API keys, passwords, tokens |
| PII | Customer data, emails, names |
| Production data | Real database contents |
| Security configs | Firewall rules, IAM policies |

**Test:** Would this be a problem on a public GitHub repo?

---

## Red Flags → Upgrade Model

- Multiple attempts needed
- Subtle bugs appearing
- Missing edge cases
- Ignoring your constraints
- Hallucinating APIs
- Generic instead of specific output

---

## Red Flags → Don't Use LLM

- Tiny one-line changes
- You can't review the output domain
- Security-critical code (review extra carefully)
- Debugging needs stepping through code
- Novel research with no existing patterns

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Forgetting instructions | Fresh session, repeat key constraints |
| Wrong code style | Paste actual reference code |
| Hallucinated APIs | Paste real documentation/types |
| Generic output | Add specific constraints, examples |
| Ignoring constraints | Put in dedicated section, use MUST/MUST NOT |
| Taking too long | Upgrade model, simplify task, do manually |

---

## The Golden Rules

1. **Plan first** — 10 min planning saves hours
2. **Match model to task** — Cheap ≠ savings if you debug for hours
3. **Keep notes** — LLM can't remember what you don't write
4. **Commit small** — One logical unit per commit
5. **Use references** — Show what "good" looks like
6. **Phase large work** — Each piece fits one session

---

## Quick Links

- [Security: What not to share](security-sensitive-data.md)
- [Models: Selection checklist](right-model.md)
- [Pitfalls: Top 10 mistakes](pitfalls-troubleshooting.md)
- [Templates: Copy-paste starters](templates-checklists.md)
- [Handoffs: Team collaboration](team-collab.md)
