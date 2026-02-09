# Example: Creating a Helm Chart from Reference

This worked example demonstrates the complete workflow for creating a new Helm chart (`metrics-gateway`) based on an existing reference chart (`event-processor`) that already works in our environment.

---

## Scenario

**Goal:** Create a production-ready Helm chart for a new service called `metrics-gateway`.

**Context:**

- We have an existing `event-processor` chart that follows our team's established patterns
- The new chart **must** match those patterns exactly for consistency and maintainability
- Must support dev, staging, and production environments
- The reference chart is our source of truth for structure, naming conventions, and configuration patterns

---

## Why Reference the Existing Chart?

Using an existing chart as a reference is **critical** for several reasons:

1. **Consistency** — All charts in the repo follow the same patterns, making them easier to maintain
2. **Proven patterns** — The reference chart already works; we're not inventing new approaches
3. **Faster review** — Reviewers know what to expect when charts follow team standards
4. **LLM accuracy** — The LLM produces much better output when it can see exactly what "good" looks like

**Without a reference:** The LLM will use generic Helm patterns that may not match your team's conventions, leading to inconsistent charts and review friction.

---

## The Reference Chart Structure

Before starting, we examine our reference chart to understand the patterns we need to follow:

```
charts/event-processor/
├── Chart.yaml                 # Chart metadata, dependencies
├── values.yaml                # Default configuration
├── values-dev.yaml            # Dev environment overrides
├── values-staging.yaml        # Staging environment overrides  
├── values-prod.yaml           # Production environment overrides
└── templates/
    ├── _helpers.tpl           # Template helper functions
    ├── deployment.yaml        # Main workload
    ├── service.yaml           # Service exposure
    ├── configmap.yaml         # Application configuration
    ├── serviceaccount.yaml    # RBAC identity
    └── NOTES.txt              # Post-install instructions
```

**Key patterns to replicate:**

- Helper functions in `_helpers.tpl` for naming consistency
- Labels following Kubernetes recommended labels
- Resource limits/requests always defined
- Health check probes on standardized endpoints
- Environment-specific values files (not one giant values.yaml)

---

## Step 1: Planning Prompt

```
I want to create a new Helm chart for a service called `metrics-gateway`.

I have an existing reference Helm chart at `charts/event-processor/` that 
represents our team's standard patterns. The new chart MUST follow the 
same structure, naming conventions, and configuration patterns.

Here is the reference chart structure:
[Paste the output of: tree charts/event-processor/]

Here is the reference Chart.yaml:
[Paste contents of charts/event-processor/Chart.yaml]

Here is the reference values.yaml:
[Paste contents of charts/event-processor/values.yaml]

Here is the reference _helpers.tpl:
[Paste contents of charts/event-processor/templates/_helpers.tpl]

Please:
- Analyze the reference chart's patterns and conventions
- Create a plan to build metrics-gateway following these EXACT patterns
- Note any metrics-gateway-specific differences (port, endpoints, etc.)
- Produce a structured plan suitable for a production repository
```

**Key point:** We're giving the LLM the actual reference files, not just describing them. This is what makes the output match our standards.

---

## Step 1: Generated Plan

**File: `plan/[phase-1-analysis.md](http://phase-1-analysis.md)`**

```markdown
# metrics-gateway Helm Chart Plan

## Goals
- Deploy metrics-gateway into Kubernetes using Helm
- Follow EXACT conventions from event-processor chart
- Support dev, staging, and production environments
- Pass helm lint and template validation

## Reference Chart Analysis

### Structure to Replicate
- Chart.yaml: apiVersion v2, type application
- values.yaml: Nested structure (image.repository, image.tag, etc.)
- _helpers.tpl: fullname, labels, selectorLabels helpers
- Environment files: values-{env}.yaml pattern

### Naming Conventions
- Helper prefix: metrics-gateway (not metrics_gateway)
- Label format: app.kubernetes.io/* standard labels
- Resource naming: {{ include "metrics-gateway.fullname" . }}

### Configuration Patterns
- Image config: repository + tag (not combined)
- Resources: Always defined, with defaults
- Probes: httpGet on /healthz and /ready
- Service: ClusterIP default, named ports

## Phase 1: Analysis
- [x] Review event-processor chart structure (complete)
- [x] Document patterns to follow (above)
- [ ] Confirm metrics-gateway-specific requirements

## Phase 2: Chart Scaffold  
- Create Chart.yaml matching event-processor format
- Create values.yaml with same nested structure
- Scaffold templates/ directory
- Adapt _helpers.tpl with metrics-gateway naming

## Phase 3: Core Resources
- Deployment template (following event-processor exactly)
- Service template (port 9090 instead of 8080)
- ConfigMap template
- ServiceAccount template

## Phase 4: Environment Overrides
- values-dev.yaml
- values-staging.yaml  
- values-prod.yaml

## Phase 5: Validation
- helm lint
- helm template with each values file
- Diff against event-processor to verify pattern match
- Test install in dev cluster

## Definition of Done
- [ ] All templates generate valid YAML
- [ ] helm lint passes with no warnings
- [ ] Structure matches event-processor exactly
- [ ] Deploys successfully to dev cluster
```

---

## Step 2: Generated Prompts

**File: `prompts/[phase-2-scaffold.md](http://phase-2-scaffold.md)`**

```markdown
# Phase 2 — Chart Scaffold

## Role
You are an expert Kubernetes and Helm engineer.

## Context
- Reference chart: charts/event-processor/
- Target: charts/metrics-gateway/
- Plan: plan/phase-1-analysis.md

## Reference Files (use these as templates)
[Include actual content of event-processor Chart.yaml]
[Include actual content of event-processor values.yaml]
[Include actual content of event-processor _helpers.tpl]

## Task
Create the initial Helm chart scaffold for metrics-gateway by adapting 
the reference chart files.

## Constraints
- Follow Helm v3 best practices
- Match event-processor structure EXACTLY
- Replace "event-processor" with "metrics-gateway" in naming
- Use port 9090 (metrics) instead of 8080 (http)
- Do not include environment-specific values yet

## Session Management
Update work-notes/phase-2-scaffold.md with:
- Any deviations from reference (with justification)
- Decisions made about metrics-gateway-specific config
- Open questions

## Deliverables
1. Chart.yaml (adapted from reference)
2. values.yaml (same structure, metrics-gateway defaults)
3. templates/_helpers.tpl (adapted naming)

## Commit Discipline
After each file, propose a commit message and wait for approval.

## Completion Criteria
- helm lint passes
- File structure matches reference
- Naming conventions match reference
- Work-notes updated
```

**File: `prompts/[phase-3-resources.md](http://phase-3-resources.md)`**

```markdown
# Phase 3 — Core Resources

## Role
You are an expert Kubernetes and Helm engineer.

## Context  
- Reference templates: charts/event-processor/templates/
- Target: charts/metrics-gateway/templates/
- Previous: work-notes/phase-2-scaffold.md

## Reference Files (adapt these exactly)
[Include actual content of event-processor deployment.yaml]
[Include actual content of event-processor service.yaml]
[Include actual content of event-processor configmap.yaml]

## Task
Create the core Kubernetes resource templates by adapting the reference.

## Resources to Create
1. deployment.yaml
   - Adapt from event-processor deployment.yaml
   - Change port from 8080 to 9090
   - Update container name to metrics-gateway

2. service.yaml
   - Adapt from event-processor service.yaml
   - Port 9090 named "metrics"

3. configmap.yaml
   - Adapt from event-processor configmap.yaml
   - Include metrics-gateway-specific config keys

## Constraints
- Follow event-processor patterns EXACTLY
- Use helpers from _helpers.tpl
- No hardcoded values — everything via values.yaml
- Maintain same comment style and formatting

## Session Management
Update work-notes/phase-3-resources.md after each resource.

## Commit Discipline  
One commit per resource template. Wait for approval between each.
```

---

## Step 3: Work Notes Structure

**File: `work-notes/[phase-2-scaffold.md](http://phase-2-scaffold.md)`**

```markdown
# Phase 2 — Chart Scaffold

## Status
- [x] Complete

## Decisions
- Chart version starting at 0.1.0
  - Rationale: Matches event-processor initial version pattern
- appVersion set to 1.2.0  
  - Rationale: Current metrics-gateway release version

## Deviations from Reference
- NONE - all patterns followed exactly
- Port changed 8080 → 9090 (expected, documented in plan)

## Assumptions
- metrics-gateway is a stateless service (like event-processor)
- Single container per pod
- No init containers needed

## Open Questions
- [x] RESOLVED: Port number → 9090 (confirmed with team)
- [ ] Should we add PodDisruptionBudget? (defer to v0.2.0)

## Session Log

### Session 2024-01-15 10:00
- Copied and adapted Chart.yaml from event-processor
- Copied and adapted values.yaml, updated defaults
- Adapted _helpers.tpl with metrics-gateway naming
- Verified structure matches reference: ✓

## Commits
- `a1b2c3d` - feat(helm): add metrics-gateway chart scaffold
- `e4f5g6h` - feat(helm): add values.yaml defaults
```

---

## Step 4: Execution Example

**Session prompt:**

```
I'm executing Phase 3 - Core Resources.

Here's the prompt: [prompts/phase-3-resources.md]
Here's current state: [work-notes/phase-3-resources.md]

Here's the reference deployment to adapt:
[Paste event-processor/templates/deployment.yaml]

Start with the Deployment template. Adapt it for metrics-gateway while 
following the reference patterns exactly.
```

**LLM response (abbreviated):**

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "metrics-gateway.fullname" . }}
  labels:
    {{- include "metrics-gateway.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "metrics-gateway.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "metrics-gateway.selectorLabels" . | nindent 8 }}
    spec:
      serviceAccountName: {{ include "metrics-gateway.fullname" . }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: metrics
              containerPort: 9090
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /healthz
              port: metrics
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready  
              port: metrics
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

**Decision logged:**

```
- Using /healthz and /ready endpoints
  - Rationale: Matches event-processor pattern exactly
  - Assumption: metrics-gateway implements these endpoints
- Probe timings match event-processor (initialDelay 10/5, period 10/5)
```

**Proposed commit:**

```
feat(helm): add metrics-gateway deployment template

- Adapts event-processor deployment template
- Changes port from 8080 to 9090 for metrics
- Maintains all probe, resource, and label patterns

Refs: work-notes/phase-3-resources.md
```

---

## Validation: Comparing to Reference

Before completing, verify the new chart matches the reference:

```bash
# Compare structure
diff <(tree charts/event-processor) <(tree charts/metrics-gateway)

# Compare template patterns (should only differ in naming/ports)
diff charts/event-processor/templates/deployment.yaml \
     charts/metrics-gateway/templates/deployment.yaml

# Lint both charts
helm lint charts/event-processor
helm lint charts/metrics-gateway
```

---

## Final Structure

```
charts/metrics-gateway/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-staging.yaml
├── values-prod.yaml
└── templates/
    ├── _helpers.tpl
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── serviceaccount.yaml
    └── NOTES.txt

plan/
└── phase-1-analysis.md

prompts/
├── phase-2-scaffold.md
├── phase-3-resources.md
├── phase-4-overrides.md
└── phase-5-validation.md

work-notes/
├── phase-2-scaffold.md
├── phase-3-resources.md
├── phase-4-overrides.md
└── phase-5-validation.md
```

---

## Key Takeaways

1. **Always provide the actual reference files** — Don't just describe patterns; paste the real code so the LLM can adapt it accurately.
2. **Reference implementation is your source of truth** — The LLM produced consistent output because it had working examples to follow, not generic patterns.
3. **Document deviations explicitly** — When something differs from the reference (like port numbers), note it clearly so reviewers understand it was intentional.
4. **Validate against reference** — Use diff and lint to verify the new chart matches the established patterns.
5. **Commits tell a story** — Each commit references the reference chart, making it clear this isn't greenfield work.
