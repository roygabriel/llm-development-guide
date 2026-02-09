# Common Pitfalls & Troubleshooting

This page covers the mistakes we see most often when using LLMs for development work, and how to avoid or fix them.

---

## The Top 10 Pitfalls

### 1. Trusting Output Without Review

**The mistake:** Accepting LLM-generated code without careful review because "it looks right."

**What goes wrong:**

- Subtle bugs that only appear in edge cases
- Hallucinated APIs or methods that don't exist
- Security vulnerabilities (SQL injection, missing auth checks)
- Code that works but violates team patterns

**The fix:**

- Review LLM output with the same rigor as human code
- Run the code — don't just read it
- Check imports and dependencies actually exist
- Verify against your reference implementations

> If you wouldn't merge a junior dev's PR without review, don't merge LLM code without review.
> 

---

### 2. Skipping the Planning Phase

**The mistake:** Jumping straight to "write me code for X" without creating a plan first.

**What goes wrong:**

- Scope creep mid-implementation
- Inconsistent approaches across the codebase
- Rework when requirements clarify
- Lost context when you return to the work

**The fix:**

- Always create at least a minimal plan, even for small tasks
- 10 minutes of planning saves hours of rework
- Use the planning prompts from this guide

---

### 3. Not Providing Reference Implementations

**The mistake:** Asking the LLM to create something without showing it your existing patterns.

**What goes wrong:**

- Generic output that doesn't match your codebase style
- Different conventions than your team uses
- Missing standard elements (logging, error handling, metrics)
- Review friction when patterns don't match

**The fix:**

- Always include relevant reference code in your prompts
- "Follow the patterns in [file]" is worth 1000 words of description
- Paste actual code, not just descriptions of code

---

### 4. Letting Sessions Run Too Long

**The mistake:** Working with an LLM for hours without checkpoints, commits, or note updates.

**What goes wrong:**

- Context degrades as conversation grows
- Earlier instructions get "forgotten"
- If something breaks, you lose significant work
- Can't resume cleanly if interrupted

**The fix:**

- Commit after each logical unit of work
- Update work-notes every 30-60 minutes
- Start fresh sessions for new phases
- Keep individual prompts focused

---

### 5. Scope Creep Mid-Session

**The mistake:** Letting the LLM (or yourself) expand scope beyond the current phase.

**What goes wrong:**

- Half-finished work across multiple areas
- Commits that mix unrelated changes
- Difficult to review or revert
- Lost track of what's actually done

**The fix:**

- When scope expansion is suggested, add it to "Open Questions" for later
- Stick to one phase at a time
- "That's a good idea, let's add it to the plan for a future phase"

---

### 6. Vague or Ambiguous Prompts

**The mistake:** "Make this better" or "Fix the bugs" without specifics.

**What goes wrong:**

- LLM guesses at what you want (often wrong)
- Multiple iterations to get the right output
- Inconsistent results across sessions

**The fix:**

- Be specific: what, where, how, constraints
- Include acceptance criteria
- Show examples of desired output
- Use the prompt templates from this guide

**Bad:** "Improve the error handling"

**Good:** "Add error handling to the CreateUser function that: catches database connection errors and retries 3 times, validates email format before insert, returns structured errors matching our ErrorResponse type in pkg/api/errors.go"

---

### 7. Not Capturing Decisions

**The mistake:** Making decisions during implementation without logging them.

**What goes wrong:**

- Forget why choices were made
- Repeat the same debates later
- Can't explain decisions in code review
- New team members don't understand the rationale

**The fix:**

- Log every decision to work-notes immediately
- Include rationale, not just the decision
- Reference decisions in commit messages

---

### 8. Using the Wrong Model

**The mistake:** Using a cheap model for complex tasks, or expensive model for simple ones.

**What goes wrong:**

- Cheap model: Subtle bugs, missing edge cases, hours of debugging
- Expensive model: Wasted budget, same quality as cheaper option

**The fix:**

- Match model to task complexity (see Choosing the Right Model page)
- Start with flagship for planning, drop to mid-tier for implementation
- Upgrade immediately if you're fighting with output quality

---

### 9. Ignoring Context Limits

**The mistake:** Pasting entire codebases or very long files into prompts.

**What goes wrong:**

- Important details get lost in the noise
- Model focuses on wrong parts
- Responses become shallow or generic
- Costs increase dramatically

**The fix:**

- Include only relevant code sections
- Summarize context, paste specifics
- Break large tasks into focused phases
- Use file paths and let the LLM ask for what it needs

---

### 10. No Verification Step

**The mistake:** Considering work "done" when the LLM says it's done.

**What goes wrong:**

- Code that doesn't compile
- Tests that don't actually test anything
- Configurations that fail at runtime
- Missing files or incomplete implementations

**The fix:**

- Always verify: compile, lint, test, run
- Add verification steps to your prompts
- "Show me how to verify this works"
- Include validation in Definition of Done

---

## Troubleshooting Common Issues

### "The LLM keeps forgetting my instructions"

**Causes:**

- Session too long, context degraded
- Instructions buried in long prompts
- Conflicting instructions

**Solutions:**

- Start a fresh session
- Put critical instructions at the start AND end of prompts
- Use clear section headers in prompts
- Keep sessions focused on one phase

---

### "Output doesn't match our codebase style"

**Causes:**

- No reference implementation provided
- Reference too different from target
- Style requirements not explicit

**Solutions:**

- Paste actual code from your codebase as reference
- Be explicit: "Use tabs not spaces" or "Follow Google Go style"
- Include your linter config or style guide
- Ask the LLM to analyze your reference before generating

---

### "The LLM hallucinates APIs or methods"

**Causes:**

- Working with newer libraries (post-training cutoff)
- Obscure or less common libraries
- Similar-sounding methods from different libraries

**Solutions:**

- Paste the actual API documentation or types
- Include import statements you know are correct
- Ask "What version of X are you assuming?"
- Verify all imports and method calls exist

---

### "I keep getting generic/boilerplate output"

**Causes:**

- Prompt too vague
- No context about your specific environment
- Model defaulting to common patterns

**Solutions:**

- Add specific constraints and requirements
- Include your actual code as context
- Specify what makes your case different from typical examples
- Ask for explanation of choices, then refine

---

### "The LLM won't follow my constraints"

**Causes:**

- Constraints buried in long prompts
- Conflicting or unclear constraints
- Model capability limitations

**Solutions:**

- Put constraints in a dedicated section with clear formatting
- Use "MUST" and "MUST NOT" language
- Repeat critical constraints
- Try a more capable model

**Example format:**

```
## Constraints (Follow these exactly)
- MUST use the existing DatabaseClient, not create a new one
- MUST NOT add any new dependencies
- MUST follow error handling pattern from pkg/errors/errors.go
- MUST include unit tests
```

---

### "Work takes longer with LLMs than without"

**Causes:**

- Wrong model for task complexity
- Fighting with output instead of regenerating
- Not using the workflow (no plans, no notes)
- Tasks not well-suited for LLM assistance

**Solutions:**

- Upgrade model if quality is the issue
- Regenerate with better prompt instead of fixing bad output
- Adopt the full workflow (plan → prompts → notes → execute)
- Some tasks are faster done manually — that's okay

---

## When NOT to Use LLMs

Some tasks are faster or safer done manually:

- **Tiny changes** — Changing one line is faster than explaining what to change
- **Highly sensitive code** — Auth, crypto, payment processing (review very carefully if you do)
- **Novel research** — LLMs can't know what doesn't exist yet
- **When you don't understand the domain** — You can't review what you don't understand
- **Debugging with full context** — Sometimes you need to step through code yourself

---

## Quick Recovery Checklist

When things go wrong:

- [ ]  **Stop** — Don't keep iterating on bad output
- [ ]  **Assess** — Is this a prompt problem, model problem, or task problem?
- [ ]  **Simplify** — Break the task into smaller pieces
- [ ]  **Add context** — Include more reference code or constraints
- [ ]  **Upgrade model** — If quality is the issue
- [ ]  **Fresh session** — If context is degraded
- [ ]  **Manual fallback** — Some things are faster to just do yourself
