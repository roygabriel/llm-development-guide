# Example: Converting Ansible Playbook to Go Temporal Workflow

This worked example demonstrates converting an Ansible playbook for Kubernetes namespace creation into a Go Temporal workflow, using an existing reference workflow to match team patterns.

---

## Scenario

**Goal:** Convert an Ansible playbook that creates Kubernetes namespaces (with resource quotas) into a Go Temporal workflow.

**Context:**

- Existing Ansible playbook: `playbooks/create-namespace.yml`
- Reference Temporal workflow: `internal/workflows/provision_cluster.go`
- Must match existing workflow patterns and activity structure
- Temporal provides durability, retries, and observability we lack in Ansible

**Why migrate?**

- Ansible playbooks are hard to test and observe
- No built-in retry logic or state persistence
- Temporal gives us workflow history, automatic retries, and visibility

---

## Source: Ansible Playbook

```yaml
# playbooks/create-namespace.yml
---
- name: Create Kubernetes namespace with quotas
  hosts: localhost
  vars:
    namespace_name: "{{ namespace }}"
    cpu_limit: "{{ cpu | default('4') }}"
    memory_limit: "{{ memory | default('8Gi') }}"
    
  tasks:
    - name: Create namespace
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Namespace
          metadata:
            name: "{{ namespace_name }}"
            labels:
              managed-by: platform-team
              
    - name: Create resource quota
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: ResourceQuota
          metadata:
            name: "{{ namespace_name }}-quota"
            namespace: "{{ namespace_name }}"
          spec:
            hard:
              requests.cpu: "{{ cpu_limit }}"
              requests.memory: "{{ memory_limit }}"
              limits.cpu: "{{ cpu_limit }}"
              limits.memory: "{{ memory_limit }}"
              
    - name: Verify namespace exists
      kubernetes.core.k8s_info:
        kind: Namespace
        name: "{{ namespace_name }}"
      register: ns_result
      failed_when: ns_result.resources | length == 0
```

---

## Reference: Existing Temporal Workflow

```go
// internal/workflows/provision_cluster.go (abbreviated)
package workflows

import (
    "go.temporal.io/sdk/workflow"
    "mycompany/platform/internal/activities"
)

type ProvisionClusterInput struct {
    ClusterName string
    NodeCount   int
    Region      string
}

type ProvisionClusterOutput struct {
    ClusterID string
    Endpoint  string
}

func ProvisionCluster(ctx workflow.Context, input ProvisionClusterInput) (*ProvisionClusterOutput, error) {
    logger := workflow.GetLogger(ctx)
    logger.Info("Starting cluster provisioning", "cluster", input.ClusterName)

    activityOpts := workflow.ActivityOptions{
        StartToCloseTimeout: 10 * time.Minute,
        RetryPolicy: &temporal.RetryPolicy{
            MaximumAttempts: 3,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, activityOpts)

    // Step 1: Create cluster
    var clusterResult activities.CreateClusterOutput
    err := workflow.ExecuteActivity(ctx, activities.CreateCluster, 
        activities.CreateClusterInput{...}).Get(ctx, &clusterResult)
    if err != nil {
        return nil, err
    }

    // Step 2: Configure networking
    // ... similar pattern ...

    return &ProvisionClusterOutput{...}, nil
}
```

---

## Step 1: Planning Prompt

```
I want to convert an Ansible playbook to a Go Temporal workflow.

Source: playbooks/create-namespace.yml (creates namespace + resource quota)
Reference: internal/workflows/provision_cluster.go (existing workflow pattern)

Please:
- Analyze the Ansible playbook to identify discrete steps
- Map each step to a Temporal activity
- Create a plan that follows the reference workflow structure
- Include testing and validation phases
```

---

## Step 1: Generated Plan

**File: `plan/[namespace-workflow.md](http://namespace-workflow.md)`**

```markdown
# Namespace Creation Workflow Plan

## Goals
- Replace Ansible playbook with durable Temporal workflow
- Match existing workflow patterns from provision_cluster.go
- Provide better observability and retry handling
- Enable workflow replay and debugging

## Analysis: Ansible Steps → Temporal Activities

| Ansible Task | Temporal Activity | Notes |
|--------------|-------------------|-------|
| Create namespace | CreateNamespace | Idempotent K8s apply |
| Create resource quota | CreateResourceQuota | Depends on namespace |
| Verify namespace | VerifyNamespace | Validation step |

## Phase 1: Activity Definitions
- Define input/output structs for each activity
- Implement activities in internal/activities/namespace.go
- Add Kubernetes client interaction
- Add logging and metrics

## Phase 2: Workflow Implementation  
- Create workflow in internal/workflows/create_namespace.go
- Follow provision_cluster.go patterns exactly
- Wire up activities with appropriate timeouts
- Add retry policies matching team standards

## Phase 3: Testing
- Unit tests for activities (mock K8s client)
- Workflow tests using Temporal test framework
- Integration test against test cluster

## Phase 4: Registration & Deployment
- Register workflow and activities with worker
- Add to workflow catalog
- Update deployment manifests

## Definition of Done
- [ ] Workflow creates namespace + quota successfully
- [ ] Workflow handles failures with proper retries
- [ ] Workflow history visible in Temporal UI
- [ ] Tests pass
- [ ] Matches provision_cluster.go patterns
```

---

## Step 2: Generated Prompts

**File: `prompts/[phase-1-activities.md](http://phase-1-activities.md)`**

```markdown
# Phase 1 — Activity Definitions

## Role
You are an expert Go developer with Temporal and Kubernetes experience.

## Context
- Converting: playbooks/create-namespace.yml
- Reference pattern: internal/workflows/provision_cluster.go
- Reference activities: internal/activities/cluster.go
- Target: internal/activities/namespace.go

## Task
Create activity definitions for namespace creation workflow.

## Activities to Implement

1. CreateNamespace
   - Input: NamespaceName, Labels map[string]string
   - Output: Created bool, Namespace name
   - Behavior: Idempotent (no error if exists)

2. CreateResourceQuota  
   - Input: NamespaceName, CPULimit, MemoryLimit
   - Output: Created bool, QuotaName
   - Behavior: Idempotent, apply-style

3. VerifyNamespace
   - Input: NamespaceName
   - Output: Exists bool, Status string
   - Behavior: Read-only check

## Constraints
- Follow patterns from internal/activities/cluster.go
- Use structured logging with workflow.GetLogger
- Return typed errors for retry decisions
- All inputs/outputs must be serializable

## Session Management
Update work-notes/phase-1-activities.md with:
- Design decisions for each activity
- Error handling approach
- Any deviations from reference pattern

## Commit Discipline
One commit per activity. Wait for approval between each.
```

**File: `prompts/[phase-2-workflow.md](http://phase-2-workflow.md)`**

```markdown
# Phase 2 — Workflow Implementation

## Role
You are an expert Go developer with Temporal workflow experience.

## Context
- Activities defined in: internal/activities/namespace.go
- Reference workflow: internal/workflows/provision_cluster.go
- Target: internal/workflows/create_namespace.go

## Task
Implement the CreateNamespace workflow.

## Workflow Structure

```

type CreateNamespaceInput struct {

NamespaceName string

CPULimit      string  // default "4"

MemoryLimit   string  // default "8Gi"

Labels        map[string]string

}

type CreateNamespaceOutput struct {

NamespaceName string

QuotaName     string

Success       bool

}

```

## Requirements
- Match provision_cluster.go structure exactly
- Use same activity options pattern
- Use same retry policy approach
- Add structured logging at each step
- Handle partial failures (namespace exists but quota doesn't)

## Constraints
- Activities must be called sequentially (quota needs namespace)
- VerifyNamespace is the final validation step
- Workflow must be deterministic (no random, no time.Now)

## Session Management
Update work-notes/phase-2-workflow.md with decisions.

## Commit Discipline
Commit after:
1. Workflow struct definitions
2. Main workflow function
3. Error handling refinement
```

---

## Step 3: Work Notes Example

**File: `work-notes/[phase-1-activities.md](http://phase-1-activities.md)`**

```markdown
# Phase 1 — Activities

## Status
- [x] Complete

## Decisions

### Error Handling Strategy
- Kubernetes "already exists" errors: Return success (idempotent)
- Kubernetes "not found" on verify: Return typed NotFoundError
- Kubernetes API errors: Return for retry
- Rationale: Matches provision_cluster.go approach

### Kubernetes Client
- Using controller-runtime client (same as cluster activities)
- Client injected via activity context
- Rationale: Consistency with existing codebase

### Logging
- Log at INFO for start/complete of each activity
- Log at WARN for idempotent "already exists" cases
- Include namespace name in all log entries

## Assumptions
- Kubernetes client is pre-configured in worker
- Labels always include "managed-by: platform-team"
- Resource quota name follows pattern: {namespace}-quota

## Open Questions
- [x] RESOLVED: Timeout for K8s operations → 30s (matches cluster activities)
- [ ] Should we support LimitRange? (defer to v2)

## Session Log

### Session 2024-01-15 14:00
- Created CreateNamespace activity
- Created CreateResourceQuota activity  
- Created VerifyNamespace activity
- Added unit tests with mock client

## Commits
- `abc123` - feat(workflows): add CreateNamespace activity
- `def456` - feat(workflows): add CreateResourceQuota activity
- `ghi789` - feat(workflows): add VerifyNamespace activity
- `jkl012` - test(workflows): add namespace activity tests
```

---

## Step 4: Generated Code (Abbreviated)

**File: `internal/activities/namespace.go`**

```go
package activities

import (
    "context"
    "fmt"
    
    corev1 "k8s.io/api/core/v1"
    "k8s.io/apimachinery/pkg/api/errors"
    "k8s.io/apimachinery/pkg/api/resource"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "sigs.k8s.io/controller-runtime/pkg/client"
)

// Input/Output structs
type CreateNamespaceInput struct {
    NamespaceName string
    Labels        map[string]string
}

type CreateNamespaceOutput struct {
    Created       bool
    NamespaceName string
}

type CreateResourceQuotaInput struct {
    NamespaceName string
    CPULimit      string
    MemoryLimit   string
}

type CreateResourceQuotaOutput struct {
    Created   bool
    QuotaName string
}

// Activities struct holds dependencies
type NamespaceActivities struct {
    K8sClient client.Client
}

func (a *NamespaceActivities) CreateNamespace(ctx context.Context, input CreateNamespaceInput) (*CreateNamespaceOutput, error) {
    logger := activity.GetLogger(ctx)
    logger.Info("Creating namespace", "name", input.NamespaceName)
    
    ns := &corev1.Namespace{
        ObjectMeta: metav1.ObjectMeta{
            Name:   input.NamespaceName,
            Labels: input.Labels,
        },
    }
    
    err := a.K8sClient.Create(ctx, ns)
    if errors.IsAlreadyExists(err) {
        logger.Warn("Namespace already exists", "name", input.NamespaceName)
        return &CreateNamespaceOutput{Created: false, NamespaceName: input.NamespaceName}, nil
    }
    if err != nil {
        return nil, fmt.Errorf("failed to create namespace: %w", err)
    }
    
    return &CreateNamespaceOutput{Created: true, NamespaceName: input.NamespaceName}, nil
}

// CreateResourceQuota and VerifyNamespace follow same pattern...
```

**File: `internal/workflows/create_namespace.go`**

```go
package workflows

import (
    "time"
    
    "go.temporal.io/sdk/temporal"
    "go.temporal.io/sdk/workflow"
    "mycompany/platform/internal/activities"
)

type CreateNamespaceInput struct {
    NamespaceName string
    CPULimit      string
    MemoryLimit   string
    Labels        map[string]string
}

type CreateNamespaceOutput struct {
    NamespaceName string
    QuotaName     string
    Success       bool
}

func CreateNamespace(ctx workflow.Context, input CreateNamespaceInput) (*CreateNamespaceOutput, error) {
    logger := workflow.GetLogger(ctx)
    logger.Info("Starting namespace creation", "namespace", input.NamespaceName)
    
    // Apply defaults (matching Ansible defaults)
    if input.CPULimit == "" {
        input.CPULimit = "4"
    }
    if input.MemoryLimit == "" {
        input.MemoryLimit = "8Gi"
    }
    if input.Labels == nil {
        input.Labels = make(map[string]string)
    }
    input.Labels["managed-by"] = "platform-team"
    
    // Activity options matching provision_cluster.go
    activityOpts := workflow.ActivityOptions{
        StartToCloseTimeout: 30 * time.Second,
        RetryPolicy: &temporal.RetryPolicy{
            MaximumAttempts: 3,
            InitialInterval: 1 * time.Second,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, activityOpts)
    
    // Step 1: Create namespace
    var nsResult activities.CreateNamespaceOutput
    err := workflow.ExecuteActivity(ctx, "CreateNamespace",
        activities.CreateNamespaceInput{
            NamespaceName: input.NamespaceName,
            Labels:        input.Labels,
        }).Get(ctx, &nsResult)
    if err != nil {
        return nil, err
    }
    logger.Info("Namespace ready", "created", nsResult.Created)
    
    // Step 2: Create resource quota
    var quotaResult activities.CreateResourceQuotaOutput
    err = workflow.ExecuteActivity(ctx, "CreateResourceQuota",
        activities.CreateResourceQuotaInput{
            NamespaceName: input.NamespaceName,
            CPULimit:      input.CPULimit,
            MemoryLimit:   input.MemoryLimit,
        }).Get(ctx, &quotaResult)
    if err != nil {
        return nil, err
    }
    logger.Info("Resource quota ready", "created", quotaResult.Created)
    
    // Step 3: Verify
    var verifyResult activities.VerifyNamespaceOutput
    err = workflow.ExecuteActivity(ctx, "VerifyNamespace",
        activities.VerifyNamespaceInput{
            NamespaceName: input.NamespaceName,
        }).Get(ctx, &verifyResult)
    if err != nil {
        return nil, err
    }
    
    if !verifyResult.Exists {
        return nil, fmt.Errorf("verification failed: namespace not found")
    }
    
    logger.Info("Namespace creation complete", "namespace", input.NamespaceName)
    
    return &CreateNamespaceOutput{
        NamespaceName: input.NamespaceName,
        QuotaName:     quotaResult.QuotaName,
        Success:       true,
    }, nil
}
```

---

## Commit History

```
abc123 - feat(workflows): add CreateNamespace activity
def456 - feat(workflows): add CreateResourceQuota activity  
ghi789 - feat(workflows): add VerifyNamespace activity
jkl012 - test(workflows): add namespace activity tests
mno345 - feat(workflows): add CreateNamespace workflow
pqr678 - test(workflows): add CreateNamespace workflow tests
stu901 - chore(workflows): register namespace workflow with worker
```

---

## Key Takeaways

1. **Reference workflow was essential** — Activity options, retry policies, and error handling matched team patterns because we had provision_cluster.go to follow.
2. **Ansible tasks map cleanly to activities** — Each Ansible task became one activity with clear input/output.
3. **Work notes captured design decisions** — Error handling strategy, logging approach, and timeout values are documented for future reference.
4. **Commits tell the migration story** — A reviewer can see the logical progression from activities → workflow → tests → registration.
5. **Temporal adds value** — Automatic retries, workflow history, and observability we didn't have with Ansible.
