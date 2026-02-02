# Scheduling Policies

This document explains how Stark Orchestrator schedules pods to nodes, including all available scheduling constraints and policies.

## Overview

The scheduler is responsible for:
1. Finding suitable nodes for pods
2. Respecting resource constraints
3. Applying scheduling rules (selectors, taints, tolerations)
4. Honoring priority and preemption policies

## Scheduling Flow

```
┌─────────────────┐
│  Pod Created    │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Filter Nodes    │ ── Exclude nodes that don't meet requirements
└────────┬────────┘
         ▼
┌─────────────────┐
│  Score Nodes    │ ── Rank remaining nodes by preference
└────────┬────────┘
         ▼
┌─────────────────┐
│ Select Best     │ ── Choose highest-scoring node
└────────┬────────┘
         ▼
┌─────────────────┐
│  Assign Pod     │ ── Bind pod to node
└─────────────────┘
```

## Filtering: Which Nodes Can Run the Pod?

### 1. Resource Availability

Pods specify resource requests, and nodes must have sufficient capacity:

```bash
# Pod requests
--cpu 500      # 500 millicores
--memory 256   # 256 MB

# Node allocatable
--cpu 2000     # 2000 millicores total
--memory 4096  # 4096 MB total
```

A node can run the pod if:
- `allocatable.cpu - allocated.cpu >= pod.cpu`
- `allocatable.memory - allocated.memory >= pod.memory`
- `allocatable.pods - runningPods >= 1`

### 2. Node Selectors

Pods can require nodes with specific labels:

```bash
# Pod node selectors
--node-selector env=production
--node-selector tier=backend
```

A node matches if it has **all** specified labels with matching values.

**Example:**
```bash
# Node with labels
stark node update my-node --label env=production --label tier=backend

# This pod schedules on my-node
stark pod create --pack my-app --node-selector env=production
```

### 3. Taints and Tolerations

Taints repel pods unless they have matching tolerations.

#### Taint Effects

| Effect | Behavior |
|--------|----------|
| `NoSchedule` | Pod will not be scheduled unless it tolerates the taint |
| `PreferNoSchedule` | Scheduler tries to avoid, but may schedule if necessary |
| `NoExecute` | Evict running pods that don't tolerate (and prevent new scheduling) |

#### Adding Taints

```bash
# Taint a node
stark node update gpu-node --taint dedicated=gpu:NoSchedule
```

#### Adding Tolerations

```bash
# Pod tolerates the taint
stark pod create --pack ml-training --toleration dedicated=gpu:NoSchedule
```

#### Toleration Matching

A toleration matches a taint if:
- Keys match
- Values match (or toleration value is empty)
- Effects match (or toleration effect is empty for "match all")

### 4. Runtime Type Matching

Pods are scheduled to nodes with matching runtime types:
- `node` runtime packs → Node.js nodes
- `browser` runtime packs → Browser nodes

### 5. Node Schedulability

Cordoned nodes (`unschedulable: true`) don't receive new pods:

```bash
# Cordon a node
stark node update my-node --unschedulable

# Uncordon
stark node update my-node --schedulable
```

### 6. Ownership Rules

Pack deployment respects ownership:

| Pack Visibility | Deployable To |
|-----------------|---------------|
| `private` | Owner's nodes OR admin nodes |
| `public` | Any node |

## Scoring: Which Node is Best?

After filtering, remaining nodes are scored and ranked.

### Scoring Factors

| Factor | Description |
|--------|-------------|
| Resource balance | Prefer nodes with even resource distribution |
| Existing pods | May prefer spreading or packing based on policy |
| Priority | Higher priority pods get better placement |

<!-- TODO: Document actual scoring algorithm used -->
<!-- TODO: Add configurable scoring weights -->

## Priority and Preemption

### Priority Classes

Pods can specify priority (0-1000):

```bash
stark pod create --pack critical-app --priority 900
```

| Priority Range | Typical Use |
|----------------|-------------|
| 900-1000 | Critical system workloads |
| 500-899 | Production workloads |
| 100-499 | Normal workloads |
| 0-99 | Best-effort, preemptible |

### Preemption

When a high-priority pod can't be scheduled:
1. Find a node where preempting lower-priority pods would make room
2. Evict lower-priority pods
3. Schedule the high-priority pod

```bash
# High-priority pod may preempt others
stark pod create --pack urgent-task --priority 800
```

<!-- TODO: Document preemption policies and configuration -->

## DaemonSet Scheduling

When `replicas=0` on a deployment, it operates in DaemonSet mode:

```bash
stark deployment create monitoring --pack monitor --replicas 0 --node-selector tier=backend
```

- Deploys one pod per matching node
- Automatically deploys to new nodes that match
- Removes pods when nodes are removed or no longer match

## Scheduling Constraints Summary

| Constraint | Pod Option | Node Config |
|------------|------------|-------------|
| Node selector | `--node-selector key=value` | `--label key=value` |
| Toleration | `--toleration key=value:effect` | `--taint key=value:effect` |
| Resources | `--cpu 500 --memory 256` | `--cpu 2000 --memory 4096` |
| Priority | `--priority 200` | - |
| Direct assignment | `--node node-name` | - |

## Examples

### Production Workload

```bash
stark pod create --pack api-server \
  --node-selector env=production \
  --node-selector tier=api \
  --priority 500 \
  --cpu 1000 \
  --memory 512
```

### GPU Workload

```bash
# Node setup
stark node update gpu-node --label gpu=true --taint gpu=dedicated:NoSchedule

# Pod deployment
stark pod create --pack ml-training \
  --node-selector gpu=true \
  --toleration gpu=dedicated:NoSchedule \
  --cpu 4000 \
  --memory 8192
```

### DaemonSet for Monitoring

```bash
stark deployment create node-monitor \
  --pack monitoring-agent \
  --replicas 0 \
  --node-selector monitor=enabled
```

## TODO: Additional Scheduling Features

<!-- TODO: Document node affinity and anti-affinity -->
<!-- TODO: Document pod affinity and anti-affinity -->
<!-- TODO: Add topology spread constraints -->
<!-- TODO: Document scheduling retry and backoff -->
<!-- TODO: Add scheduling event logging -->

## Related Topics

- [What Runs as a Pod and Why](What-Runs-as-a-Pod-and-Why)
- [CLI Reference](CLI-Reference)
- [Glossary](Glossary)
