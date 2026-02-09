# Measuring Success

How do you know if LLM-assisted development is actually helping your team? This page covers what to measure, what signals to look for, and how to communicate value.

---

## Why Measure?

Without measurement:

- You can't tell if the workflow is helping or hurting
- Hard to justify tool costs to leadership
- Can't identify what to improve
- Anecdotes replace data ("it feels faster")

With measurement:

- Objective assessment of productivity impact
- Data for budget conversations
- Clear improvement targets
- Evidence-based workflow refinement

---

## What to Measure

### Velocity Indicators

| Metric | How to Measure | What It Tells You |
| --- | --- | --- |
| **Time to first commit** | Timestamp from task start to first commit | Planning + setup efficiency |
| **Commits per day** | Count commits on LLM-assisted work | Execution pace |
| **Phase completion time** | Time from phase start to "done" | Workflow efficiency |
| **PR cycle time** | Time from PR open to merge | Quality of output (fewer revisions = faster merge) |

### Quality Indicators

| Metric | How to Measure | What It Tells You |
| --- | --- | --- |
| **PR revision rounds** | Comments/changes requested before merge | Output quality |
| **Bugs found in review** | Issues caught by reviewers | LLM mistake rate |
| **Post-merge bugs** | Bugs reported after merging | Missed issues |
| **Test coverage** | Coverage % on new code | Completeness |

### Efficiency Indicators

| Metric | How to Measure | What It Tells You |
| --- | --- | --- |
| **Rework rate** | Time spent fixing LLM output vs. total time | Model/prompt fit |
| **Session count per task** | How many sessions to complete work | Context preservation |
| **Handoff success** | Can someone else continue without re-explaining? | Documentation quality |

---

## Before/After Comparison

### Setting a Baseline

Before adopting the workflow, capture:

1. **Pick 3-5 representative tasks** that you'll likely do again
2. **Record for each:**
    - Total time from start to merged PR
    - Number of commits
    - PR revision rounds
    - Bugs found in review
    - Bugs found post-merge (track for 2 weeks)
3. **Document the task type** so you can compare apples to apples

### After Adopting the Workflow

For similar tasks:

1. **Track the same metrics**
2. **Compare to baseline**
3. **Note confounding factors** (task complexity, familiarity, etc.)

### Example Comparison

| Metric | Before (Manual) | After (LLM + Workflow) | Change |
| --- | --- | --- | --- |
| Time to first commit | 4 hours | 1.5 hours | -62% |
| Total task time | 16 hours | 10 hours | -37% |
| PR revision rounds | 3 | 1.5 | -50% |
| Bugs in review | 4 | 2 | -50% |
| Post-merge bugs | 2 | 1 | -50% |

---

## Leading vs. Lagging Indicators

### Leading Indicators (Predict Future Success)

These tell you if you're on track:

- **Work notes being updated** → Context will be preserved
- **Commits are atomic** → PRs will be reviewable
- **References included in prompts** → Output will match patterns
- **Model upgraded when stuck** → Won't waste time fighting output

### Lagging Indicators (Confirm Past Success)

These tell you if it worked:

- **PR merged without rework** → Quality was good
- **No post-merge bugs** → Edge cases covered
- **Handoff succeeded** → Documentation was sufficient
- **Task completed faster** → Workflow was efficient

**Focus on leading indicators for daily work; track lagging indicators for retrospectives.**

---

## Qualitative Signals

Not everything is quantifiable. Watch for:

### Positive Signals

- "I didn't have to re-explain the context"
- "The PR review was mostly style nits"
- "I picked up where [teammate] left off easily"
- "I knew exactly why that decision was made"
- "The LLM output matched our patterns"

### Warning Signals

- "I spent more time fixing the output than writing it myself"
- "I forgot what decisions we made last session"
- "The reviewer didn't understand why I did X"
- "I had to start over because context was lost"
- "The code looked right but didn't work"

### Collecting Qualitative Feedback

**Weekly check-in questions:**

1. What went well with LLM-assisted work this week?
2. What was frustrating?
3. Did the workflow help or feel like overhead?
4. Any patterns you'd add to the prompt library?

---

## Team-Level Metrics

### Adoption Metrics

| Metric | Target | Why It Matters |
| --- | --- | --- |
| % of team using workflow | 80%+ | Consistency |
| Prompt library contributions | 1+ per person/month | Shared learning |
| Work notes completion rate | 90%+ | Context preservation |
| Handoffs without re-explanation | 90%+ | Documentation quality |

### Aggregate Quality

| Metric | Target | Why It Matters |
| --- | --- | --- |
| Average PR revision rounds | <2 | Output quality |
| Bugs attributed to LLM code | Decreasing | Process improvement |
| Model upgrade rate | Stable | Right model selection |

---

## Cost Analysis

### Calculating ROI

**Costs:**

- LLM API/subscription costs
- Time learning the workflow
- Time maintaining prompt library

**Benefits:**

- Hours saved per task
- Reduced bug fix time
- Faster onboarding (new members use prompts)
- Better documentation (work notes exist)

**Simple ROI formula:**

```
Hours saved per week × Hourly cost
─────────────────────────────────── = ROI multiple
    Weekly LLM costs + Overhead
```

**Example:**

- 5 hours saved/week × $75/hour = $375 value
- LLM costs: $50/week
- Overhead: $25/week (prompt maintenance)
- ROI: $375 / $75 = **5x return**

### Cost Per Task Type

Track LLM costs by task type to optimize:

| Task Type | Avg LLM Cost | Avg Time Saved | Worth It? |
| --- | --- | --- | --- |
| New Helm chart | $2.50 | 4 hours | Yes (160x) |
| API endpoint | $1.00 | 2 hours | Yes (150x) |
| Test generation | $0.50 | 1 hour | Yes (150x) |
| Boilerplate | $0.10 | 15 min | Yes (188x) |
| Complex debugging | $3.00 | 30 min | Maybe (12x) |

---

## Reporting to Leadership

### Monthly Summary Template

```markdown
## LLM-Assisted Development — [Month] Summary

### Adoption
- Team members using workflow: X/Y (Z%)
- Tasks completed with workflow: N

### Velocity Impact
- Average time saved per task: X hours
- Total hours saved this month: Y hours
- Equivalent value: $Z (at $W/hour)

### Quality Impact
- PR revision rounds: X (down from Y baseline)
- Bugs caught in review: X (down from Y baseline)
- Post-merge bugs: X (down from Y baseline)

### Costs
- LLM API/subscription: $X
- Net savings: $Y

### Highlights
- [Specific win or efficiency gain]
- [New prompt pattern that helped]

### Areas for Improvement
- [Challenge or friction point]
- [Planned improvement]
```

---

## Continuous Improvement

### Monthly Retrospective Questions

1. **What task types benefited most from LLM assistance?**
2. **Where did we waste time fighting LLM output?**
3. **Are work notes actually helping with context?**
4. **What prompts should we add to the library?**
5. **Are we using the right models for each task type?**

### Improvement Actions

| Signal | Action |
| --- | --- |
| High rework rate | Improve prompts, add more reference code |
| Context loss between sessions | Enforce work notes updates |
| Inconsistent output | Add to prompt library, share patterns |
| High costs, low value | Move task type to manual or cheaper model |
| Low adoption | Training, pair programming, simplify workflow |

---

## Quick Wins to Track First

If you're just starting to measure, focus on:

1. **Time from task start to first commit** — Easy to track, shows planning impact
2. **PR revision rounds** — Already visible in your PR tool
3. **Weekly qualitative check-in** — 5-minute team pulse

Expand measurement as the workflow matures.
