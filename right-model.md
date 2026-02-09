# Choosing the Right Model

Model selection is one of the most overlooked aspects of LLM-assisted development. Using the wrong model for a task doesn't just affect quality — it has real consequences for your time, budget, and codebase.

---

## Why Model Choice Matters

Developers often default to one model for everything, either:

- Always using the cheapest option ("it's just AI assistance")
- Always using the most powerful option ("I want the best")

Both approaches waste resources. The goal is **matching model capability to task complexity**.

---

## The Model Spectrum

| Tier | Characteristics | Examples | Relative Cost |
| --- | --- | --- | --- |
| **Flagship** | Highest reasoning, best at novel problems, strongest instruction following | Claude Opus / Sonnet 4.5, GPT-4o, Gemini 2.0 Pro | $$$ (10-30x base) |
| **Mid-tier** | Strong general performance, good for structured tasks with clear patterns | Claude Sonnet 3.5, GPT-4o-mini, Gemini 2.0 Flash | $$ (2-5x base) |
| **Fast/Cheap** | Quick responses, good for simple tasks, higher error rate on complex work | Claude Haiku, GPT-4.1-mini/nano, Gemini Flash Lite | $ (baseline) |

*Model capabilities shift frequently. Focus on the tier characteristics (reasoning depth, speed, cost) rather than specific model names when making selection decisions.*

---

## Choosing Your Interface

The model tier matters, but so does how you interact with it:

| Interface | Best For | Examples |
|-----------|----------|---------|
| **Web UI** | Exploration, brainstorming, one-off questions | ChatGPT, Claude.ai, Gemini |
| **IDE Integration** | Inline code completion, small edits, context-aware suggestions | GitHub Copilot, Cursor, Cody |
| **CLI Agent** | Multi-file changes, project-wide refactors, workflow execution | Claude Code, Aider, Codex CLI |
| **API** | Automation, batch processing, custom tooling | Direct API calls, LangChain |

**Rule of thumb:** Use the interface that gives the LLM the most relevant context with the least effort from you.

---

## Task-to-Model Mapping

### Use Flagship Models For:

**Architecture & Design**

- System design and technical planning
- API design decisions
- Database schema design
- Creating initial project plans

**Complex Problem Solving**

- Debugging multi-system issues
- Performance optimization analysis
- Security-sensitive code review
- Novel algorithms or approaches

**High-Stakes Decisions**

- Code that handles money, PII, or auth
- Infrastructure-as-code for production
- Migration strategies
- Anything where mistakes are expensive to fix

**Working Without References**

- Greenfield projects without existing patterns
- Unfamiliar technologies or frameworks
- Tasks requiring creative solutions

---

### Use Mid-Tier Models For:

**Implementation Work**

- Feature implementation with clear specs
- Following established patterns in your codebase
- CRUD operations and standard endpoints
- Writing tests for existing code

**Documentation**

- Code comments and docstrings
- README files and guides
- API documentation
- Technical writing with clear structure

**Structured Tasks**

- Converting between formats (YAML → JSON, etc.)
- Refactoring with clear patterns
- Adding logging, metrics, or error handling
- Implementing interfaces defined elsewhere

**Reference-Based Work**

- Creating new components based on existing examples
- Adapting templates (Helm charts, Terraform modules)
- Following established conventions

---

### Use Fast/Cheap Models For:

**Quick Lookups**

- Syntax questions
- "How do I do X in language Y?"
- API usage examples
- Command-line flag references

**Boilerplate Generation**

- File headers and imports
- Test scaffolding you'll fill in
- Repetitive code patterns
- Configuration file templates

**Simple Transformations**

- Code formatting
- Renaming variables
- Adding type annotations
- Simple find-and-replace logic

**High-Volume Tasks**

- Processing many similar items
- Batch operations where you'll review output
- Exploratory questions while learning

---

## The Real Cost of Wrong Model Choice

### Scenario 1: Cheap Model for Complex Task

**Task:** Implement a new Temporal workflow with compensation logic

| Approach | Model Cost | Your Time | Total Cost |
| --- | --- | --- | --- |
| Cheap model | $0.02 | 3 hours debugging subtle bugs | $225+ |
| Flagship model | $0.50 | 30 min review and minor tweaks | $38 |

**What went wrong with the cheap model:**

- Workflow looked correct but had subtle state management bugs
- Compensation logic had edge cases that failed in production
- Error handling was incomplete
- Spent hours tracing issues that a better model would have avoided

---

### Scenario 2: Expensive Model for Simple Task

**Task:** Generate 50 unit test stubs for existing functions

| Approach | Model Cost | Your Time | Total Cost |
| --- | --- | --- | --- |
| Flagship model | $15.00 | 20 min review | $40 |
| Cheap model | $0.50 | 25 min review (slightly more fixes) | $31 |

**The "premium" bought nothing:** Test stubs are simple, structured tasks. The cheap model's output needed minor fixes, but the time difference was negligible. The flagship model was 30x more expensive for nearly identical results.

---

### Scenario 3: Right Model for Each Phase

**Task:** Create a new microservice with API, database, and deployment

| Phase | Model | Cost | Outcome |
| --- | --- | --- | --- |
| Planning & architecture | Flagship | $2.00 | Solid design, good decisions |
| API implementation | Mid-tier | $1.50 | Clean code following patterns |
| Database migrations | Mid-tier | $0.75 | Standard schema work |
| Test generation | Cheap | $0.30 | Good coverage, minor fixes |
| Deployment configs | Mid-tier | $0.50 | Following existing Helm patterns |
| **Total** | Mixed | **$5.05** | Production-ready service |

Compare to using flagship for everything ($25+) or cheap for everything (3x the debugging time).

---

## Red Flags: When to Upgrade Models

If you notice these signs, switch to a more capable model:

**Output Quality Issues**

- Multiple attempts needed to get correct output
- Subtle bugs that only appear in testing
- Missing edge cases or error handling
- Code that "looks right" but doesn't work

**Comprehension Problems**

- Model misunderstands requirements repeatedly
- Ignores constraints you've specified
- Produces generic solutions instead of matching your patterns
- Hallucinates APIs or functions that don't exist

**Reasoning Gaps**

- Can't explain why it made certain choices
- Makes contradictory decisions within the same session
- Fails to connect related requirements
- Oversimplifies complex problems

**Time Sink Indicators**

- You're spending more time fixing output than it would take to write it yourself
- Third or fourth attempt at the same prompt
- Constantly adding more context to "help" the model understand

---

## Model Selection by Workflow Phase

Applying this to the LLM development workflow:

| Phase | Recommended Tier | Rationale |
| --- | --- | --- |
| **Planning** | Flagship | Architecture decisions have long-term impact |
| **Prompt Generation** | Flagship | Good prompts save time in execution |
| **Work Notes Setup** | Mid-tier | Structured, template-based task |
| **Implementation** | Mid-tier | Following established patterns with references |
| **Testing** | Mid-tier / Cheap | Depends on test complexity |
| **Documentation** | Mid-tier | Structured writing task |
| **Debugging** | Flagship | Complex reasoning required |
| **Code Review** | Flagship | Nuanced judgment needed |

---

## Practical Guidelines

### Start High, Drop Down

When uncertain, start with a flagship model for the first iteration. Once you have:

- A working pattern established
- Clear examples to reference
- Well-defined structure

...you can often drop to mid-tier for subsequent similar tasks.

### The 10-Minute Rule

If you've spent 10 minutes fighting with a model's output:

1. Stop
2. Upgrade to a more capable model
3. The time you've already lost exceeds any cost savings

### Budget by Phase, Not by Token

Don't optimize for cheapest tokens. Optimize for:

- Time to correct output
- Quality of decisions made
- Debugging time avoided

A $2 planning session that prevents a $200 architectural mistake is a 100x return.

### Know Your Models

Spend time learning each model's strengths:

- Run the same complex prompt through different models
- Note where each excels and struggles
- Build intuition for task-model matching

---

## Model Selection Checklist

Before starting a task, ask:

- [ ]  **Is this novel or following patterns?** Novel → Flagship, Patterns → Mid-tier
- [ ]  **Do I have reference implementations?** Yes → Can use mid-tier, No → Consider flagship
- [ ]  **What's the cost of mistakes?** High → Flagship, Low → Cheaper is fine
- [ ]  **Is this structured or creative?** Structured → Mid-tier, Creative → Flagship
- [ ]  **Am I debugging or implementing?** Debugging → Flagship, Implementing → Mid-tier
- [ ]  **Is this high-volume/repetitive?** Yes → Cheap with review, No → Match to complexity

---

## Summary

| Situation | Model Tier |
| --- | --- |
| "I need to design something new" | Flagship |
| "I need to implement something well-defined" | Mid-tier |
| "I need quick help with syntax/boilerplate" | Cheap |
| "I'm debugging a tricky issue" | Flagship |
| "I'm following an existing pattern" | Mid-tier |
| "I'm generating lots of similar things" | Cheap + review |
| "I'm not sure" | Start flagship, drop down once patterns emerge |

> The cheapest model is the one that gets it right the first time — even if it costs more per token.
>
