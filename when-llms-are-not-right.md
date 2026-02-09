# When LLMs Aren't the Answer

LLMs are powerful tools, but they're not always the right tool. Knowing when to skip LLM assistance saves time and produces better outcomes.

---

## The Core Question

Before reaching for an LLM, ask:

> **Will the time to prompt, review, and fix exceed the time to just do it?**
> 

If yes, do it manually.

---

## Tasks Where Manual is Faster

### Tiny Changes

**Skip LLM when:**

- Changing a single line
- Fixing a typo
- Updating a version number
- Renaming a variable
- Adding a log statement

**Why:** The overhead of explaining the change exceeds the change itself.

**Time comparison:**

- Manual: 30 seconds
- LLM: 2 minutes (prompt + review + apply)

---

### Changes You Can See Entirely

**Skip LLM when:**

- The entire change fits on one screen
- You know exactly what to type
- No ambiguity in the solution

**Why:** If you can hold the entire change in your head, just type it.

**Example:**

Changing a function parameter from `string` to `int` across 5 call sites — faster to find-and-replace or do manually than to explain to an LLM.

---

### Highly Contextual Fixes

**Skip LLM when:**

- You just wrote the code and remember everything
- The bug is obvious once you see it
- The fix requires understanding runtime state

**Why:** Transferring your mental context to the LLM takes longer than using it.

---

## Tasks Where LLMs Struggle

### Novel Research

**Problem:** LLMs can only work with existing knowledge. They can't:

- Discover new algorithms
- Know about libraries released after training
- Understand your undocumented internal systems

**Better approach:**

- Do the research yourself
- Use LLMs to implement once you know what to build
- Paste documentation for new libraries into prompts

---

### Debugging That Requires Execution

**Problem:** LLMs can't:

- Step through code with a debugger
- See actual runtime values
- Reproduce timing-dependent bugs
- Observe system behavior

**LLMs are useful for:**

- Suggesting where to add debug logging
- Explaining error messages
- Hypothesizing causes based on symptoms

**LLMs are not useful for:**

- Determining actual variable values at runtime
- Understanding race conditions
- Diagnosing environment-specific issues

**Better approach:**

- Debug manually with tools (debugger, logging, tracing)
- Use LLM to help interpret what you find

---

### Performance Optimization

**Problem:** LLMs don't have access to:

- Your actual performance profiles
- Production traffic patterns
- Hardware characteristics
- Real bottleneck data

**LLMs can help with:**

- Suggesting optimization patterns
- Explaining algorithmic complexity
- Reviewing code for obvious inefficiencies

**LLMs can't help with:**

- Identifying what's actually slow
- Measuring improvement
- Understanding cache behavior in your environment

**Better approach:**

- Profile first, identify actual bottlenecks
- Ask LLM about specific optimization techniques
- Measure after changes

---

### Decisions Requiring Business Context

**Problem:** LLMs don't know:

- Your company's priorities
- Political considerations
- Budget constraints
- Team preferences and history
- Undocumented requirements

**Example:**

"Should we use Postgres or MongoDB?" — LLM can list tradeoffs, but can't know that your team has deep Postgres expertise and a DBA who hates MongoDB.

**Better approach:**

- Use LLM to enumerate options and tradeoffs
- Make the decision yourself with full context

---

## Tasks Requiring Extra Caution

### Security-Critical Code

**Higher risk with LLMs:**

- Authentication and authorization
- Cryptographic implementations
- Input validation and sanitization
- Session management
- Access control logic

**Why:**

- Security bugs are subtle and high-impact
- LLMs may use outdated patterns
- Common patterns aren't always secure patterns
- Testing security is harder than testing functionality

**If you do use LLMs:**

- Use flagship models only
- Review with extra scrutiny
- Have security-focused team members review
- Test explicitly for security issues
- Consider security-focused static analysis

---

### Code You Don't Understand

**Problem:** If you can't evaluate the output, you can't review it.

**Dangerous pattern:**

```
You: "Write me a Kubernetes operator"
LLM: [200 lines of Go]
You: [Doesn't understand operators, commits anyway]
```

**Better approach:**

- Learn enough to review the output
- Start with smaller pieces you can understand
- Ask the LLM to explain, but verify independently
- Pair with someone who knows the domain

**Rule:** Never commit code you couldn't explain in a review.

---

### Compliance and Legal

**Higher risk with LLMs:**

- Code handling regulated data (HIPAA, GDPR, PCI)
- License compliance
- Audit trail requirements
- Data retention logic

**Why:**

- LLMs don't know your compliance requirements
- Subtle mistakes have legal consequences
- "It looked right" is not a defense

**Better approach:**

- Involve compliance/legal stakeholders
- Use LLMs for boilerplate only, not logic
- Have compliance-aware reviewers

---

## The Diminishing Returns Point

### When You've Hit the Wall

Signs that LLM assistance isn't working:

- **Third+ attempt** at the same prompt
- **More time fixing** output than it would take to write
- **Fighting the model** to follow constraints
- **Explaining the same thing** multiple ways

**What to do:**

1. Stop prompting
2. Consider: Is this task a poor fit for LLMs?
3. Options:
    - Upgrade to a more capable model
    - Simplify the task
    - Do it manually
    - Break into smaller pieces

---

### The 10-Minute Rule

If you've spent 10 minutes without useful output:

1. **Stop and assess** — What's not working?
2. **Change approach:**
    - Different prompt strategy?
    - More capable model?
    - Smaller task scope?
    - Manual is faster?
3. **Don't sink cost fallacy** — Time spent doesn't justify more time

---

## Decision Framework

### Quick Decision Tree

```
Is this a tiny change (<1 min manual)?
  → Yes: Do manually
  → No: Continue

Do I know exactly what to do?
  → Yes, and it's simple: Do manually
  → Yes, but it's tedious: Use LLM
  → No: Use LLM for exploration

Is this security/compliance critical?
  → Yes: Extra caution, flagship model, expert review
  → No: Continue

Can I review the output competently?
  → Yes: Use LLM
  → No: Learn first, or don't use LLM

Do I have good reference implementations?
  → Yes: Use LLM (likely good results)
  → No: Use LLM cautiously (expect more iteration)
```

---

### Task Fit Matrix

| Task Characteristic | LLM Fit | Notes |
| --- | --- | --- |
| Well-defined, follows patterns | ✅ Good | Sweet spot for LLMs |
| Tedious, repetitive | ✅ Good | LLMs don't get bored |
| Requires explanation/docs | ✅ Good | LLMs excel at this |
| Novel, research-heavy | ⚠️ Partial | LLM for implementation, not discovery |
| Tiny, trivial | ❌ Skip | Overhead exceeds benefit |
| Highly contextual | ❌ Skip | Context transfer takes too long |
| Security-critical | ⚠️ Caution | Extra review required |
| You can't review it | ❌ Skip | Dangerous |
| Debugging runtime issues | ⚠️ Partial | LLM for hypothesis, you for investigation |

---

## Hybrid Approaches

Some tasks benefit from partial LLM assistance:

### Research + Implement

1. **You:** Research the approach manually
2. **LLM:** Implement once you know what to build
3. **You:** Review and test

### Debug + Fix

1. **You:** Identify the bug through debugging
2. **LLM:** Help write the fix
3. **You:** Verify the fix

### Design + Generate

1. **You:** Design the API/interface
2. **LLM:** Generate implementation
3. **You:** Review and refine

### Explore + Refine

1. **LLM:** Generate initial options/approaches
2. **You:** Evaluate with full context
3. **LLM:** Implement chosen approach

---

## Key Takeaways for Model Fit

1. **Small tasks are often faster manually** — Don't over-engineer simple changes
2. **LLMs can't execute or observe** — They reason about code, not runtime
3. **You must be able to review** — Never commit what you can't explain
4. **Security requires extra care** — Higher stakes, more scrutiny
5. **Know when to stop** — Fighting the LLM means wrong tool or wrong approach
6. **Hybrid works well** — Use LLMs for parts where they excel, do the rest yourself

> The best developers know when NOT to use their tools, not just when to use them.
>
