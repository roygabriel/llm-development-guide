# Using LLMs to Plan, Prompt, and Execute Development Work

This guide shows how AI agents and LLMs can dramatically improve developer productivity through structured workflows. The key insight: **LLMs excel at structured thinking, repetition, and documentation** — but only when you give them the right scaffolding.

---

## Why Most LLM-Assisted Development Fails

Traditional approaches fail because developers:

- Jump straight into "make this code" prompts without planning
- Lose context across sessions and days
- Repeat the same planning work for similar features
- Don't preserve decisions and assumptions anywhere
- Let the LLM make choices without tracking them
- **Use the wrong model for the task**

The solution isn't better prompts — it's a **better workflow** and **choosing the right tool**.

---

## Choosing the Right Model

Not all models are equal. Using the wrong model has real consequences:

| Wrong Choice | Consequence |
| --- | --- |
| Cheap model for complex architecture | Subtle bugs, tech debt, hours of debugging |
| Expensive model for boilerplate | Wasted budget, no quality improvement |
| Any model without references | Generic output that doesn't match your patterns |

**Rule of thumb:**

- **Flagship models** (Opus, GPT-4) → Planning, architecture, debugging, novel problems
- **Mid-tier models** (Sonnet, GPT-4o) → Implementation with clear patterns and references
- **Fast models** (Haiku, GPT-4o-mini) → Boilerplate, syntax questions, simple tasks

See the **Choosing the Right Model** page for detailed guidance, cost analysis, and a selection checklist.

---

## The Core Workflow

```
Idea / Requirement
       ↓
LLM creates plan/        ← Use flagship model
       ↓
LLM creates prompts/     ← Use flagship model  
       ↓
LLM scaffolds work-notes/
       ↓
LLM executes tasks       ← Mid-tier usually sufficient
       ↓
Commit after each completed task
```

Each artifact reduces cognitive load and prevents context loss. The LLM becomes your planning partner, prompt engineer, implementer, and technical scribe.

---

## Quick Start Guide

**For small tasks (hours to 1-2 days):**

1. Create a single [PLAN.md](http://PLAN.md)
2. Execute with session notes
3. Commit after each logical unit

**For medium tasks (1-2 weeks):**

1. Create `plan/` directory with phase files
2. Generate matching `prompts/` files
3. Maintain `work-notes/` per phase
4. Commit per phase or sub-task

**For large tasks (multi-week / system-level):**

1. Break into sub-phases (1a, 1b, 2a, 2b)
2. Keep each file under ~200 lines
3. Consider parallelizing across agents
4. Commit frequently with clear messages

---

## The Golden Rules

1. **Plan before you prompt** — Spend 10 minutes planning to save hours of rework
2. **Match model to task** — Don't use a cheap model for complex work; the "savings" will cost you
3. **Keep session notes** — The LLM can't remember what you don't write down
4. **Commit after each task** — Small commits are reviewable commits
5. **Use reference implementations** — Show the LLM what "good" looks like in your codebase
6. **Phase large work** — Break it down until each piece fits in one session

> Treat your LLM like a senior engineer who never forgets — but only if you give it structure and pick the right one for the job.
> 

---

## Start Here

[Quick Reference Card](https://www.notion.so/Quick-Reference-Card-302d31d12be2812c916df13fd0988668?pvs=21)

[Security & Sensitive Data](https://www.notion.so/Security-Sensitive-Data-302d31d12be28127a1c8fae563b71ae0?pvs=21)

[Choosing the Right Model](https://www.notion.so/Choosing-the-Right-Model-302d31d12be28122be3cd384907fb924?pvs=21)

[When LLMs Aren't the Answer](https://www.notion.so/When-LLMs-Aren-t-the-Answer-302d31d12be2816d911bfe2f01a895e7?pvs=21)

## The Workflow

[Step 1: Planning](https://www.notion.so/Step-1-Planning-302d31d12be2814ba4c3e593182dbcf8?pvs=21)

[Step 2: Prompt Documents](https://www.notion.so/Step-2-Prompt-Documents-302d31d12be2817fabcad488f1279450?pvs=21)

[Step 3: Session Management](https://www.notion.so/Step-3-Session-Management-302d31d12be28195b64be29c3c02d1b6?pvs=21)

[Step 4: Execution & Commits](https://www.notion.so/Step-4-Execution-Commits-302d31d12be281339d2cd3a84bcef057?pvs=21)

[Step 5: Scaling the Workflow](https://www.notion.so/Step-5-Scaling-the-Workflow-302d31d12be2819dbf4ee5077bc78247?pvs=21)

## Team & Operations

[Team Collaboration Patterns](https://www.notion.so/Team-Collaboration-Patterns-302d31d12be28112ade5d45cebd89208?pvs=21)

[Common Pitfalls & Troubleshooting](https://www.notion.so/Common-Pitfalls-Troubleshooting-302d31d12be2814b955cff00336a2a07?pvs=21)

[Measuring Success](https://www.notion.so/Measuring-Success-302d31d12be28165b7d8d696a84ab369?pvs=21)

## Worked Examples

[Example: Helm Chart](https://www.notion.so/Example-Helm-Chart-302d31d12be28174bc95d5469e8f1c6d?pvs=21)

[Example: Ansible to Temporal](https://www.notion.so/Example-Ansible-to-Temporal-302d31d12be281e7a6b5d230a7b4de39?pvs=21)

## Resources

[Templates & Checklists](https://www.notion.so/Templates-Checklists-302d31d12be281bb94cdf561faa47475?pvs=21)

[Building a Prompt Library](https://www.notion.so/Building-a-Prompt-Library-302d31d12be2815491e8ee216644d78a?pvs=21)
