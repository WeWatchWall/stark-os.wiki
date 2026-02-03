# Stark Orchestrator Philosophy

## Why Stark Exists

Stark exists to orchestrate **JavaScript-native workloads** with as little ceremony as possible, while still providing the guarantees that matter in production systems: convergence, isolation, and observability.

Stark is opinionated. Those opinions are deliberate.

If you are looking for a general-purpose container orchestrator, Kubernetes already exists. Stark instead focuses on being:

* JavaScript-first
* Developer-centric
* Explicitly opinionated
* Operationally boring

This document outlines the design principles and philosophy that guide Stark Orchestrator's development.

---

## Core Principles

### 1. Desired State Over Imperative Control

In Stark, users declare *what should be running*, not *how to keep it running*.

The orchestrator continuously reconciles:

> **Desired State** → **Actual State**

If reality diverges from intent, Stark converges it back.

### 2. Isomorphic First

> Write once, deploy anywhere.

The same code should run identically in Node.js and browsers. The orchestrator abstracts runtime differences, not the developer.

**In practice:**
- Pack bundles are environment-agnostic
- Runtime adapters handle platform specifics
- Core logic is shared between all environments

### 2. Kubernetes-Inspired, JavaScript-Native

> Borrow proven concepts, adapt for JavaScript.

We adopt Kubernetes patterns that work well:
- Pods, Nodes, Namespaces
- Labels and selectors
- Taints and tolerations
- Resource requests and limits

But we simplify for JavaScript:
- No YAML—use CLI flags or JSON
- No containers—just JavaScript bundles
- No complex networking—WebSockets handle everything

### 3. Declarative State Management

> Describe what you want, not how to get there.

Deployments are declarative resources. You specify:
- Desired replica count
- Scheduling constraints
- Resource requirements

Stark ensures reality matches your declaration.

### 4. Built-in Observability

> If you can't see it, you can't fix it.

All services emit structured JSON logs with consistent fields:
- `timestamp`
- `level`
- `service`
- `nodeId`
- `podId`
- `message`

Real-time WebSocket updates provide immediate visibility into system state.

### 5. Security by Default

> Least privilege, always.

Role-based access control (RBAC) is not optional:

| Role | Capabilities |
|------|-------------|
| **admin** | Full access, manage all resources |
| **user** | Self-service, manage own resources |
| **node** | Node agents, update assigned pods |
| **viewer** | Read-only access |

Pack visibility (private/public) controls deployment permissions.

### 6. Failure Is Normal

Failures are not exceptional — they are expected.

Stark assumes:

* Pods will crash
* Nodes will disconnect
* Networks will partition

When failure occurs:

* Pods are restarted
* Deployments are reconciled
* Desired state is restored automatically

Stark favors **automatic recovery** over manual intervention.

### 7. Isolation Over Cleverness

Stark prefers **process boundaries** and operating-system primitives over complex in-process abstractions.

Isolation is achieved through:

* Separate worker processes
* Explicit resource limits
* Clear lifecycle boundaries

This makes failure domains obvious and predictable.

### 8. Graceful Degradation

> Fail safely, recover automatically.

The system is designed to handle failures:
- **Node failures**: Pods are rescheduled (with deployments)
- **Pod crashes**: Crash-loop protection prevents infinite retries
- **Bad versions**: Automatic rollback after consecutive failures
- **Network issues**: Heartbeat detection identifies offline nodes

### 7. Developer Experience First

> The CLI should feel natural.

Commands follow intuitive patterns:
```bash
stark <resource> <action> [name] [options]
```

Examples:
- `stark pod create --pack my-app`
- `stark node list`
- `stark deployment scale my-app --replicas 5`

## Architectural Principles

### Separation of Concerns

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Core     │    │   Server    │    │   Runtimes  │
│  (Logic)    │    │   (API)     │    │  (Adapters) │
└─────────────┘    └─────────────┘    └─────────────┘
      │                  │                   │
      └──────────────────┼───────────────────┘
                         │
                   ┌─────────────┐
                   │   Shared    │
                   │  (Types)    │
                   └─────────────┘
```

- **Core**: Pure logic, no I/O
- **Server**: HTTP/WebSocket handling
- **Runtimes**: Platform-specific adapters
- **Shared**: Type definitions and utilities

### Reactive State Propagation

State changes flow reactively through the system:

1. User creates a pod via API
2. Server updates database
3. Database triggers real-time event
4. Node receives pod assignment via WebSocket
5. Node executor runs the pack
6. Status updates flow back up

### Versioned Everything

All deployable artifacts are versioned:
- Packs have semver versions
- Pods track their pack version
- Rollbacks are instant (version already exists)

---

## Non-Goals

Stark explicitly does **not** aim to be:

* A general container runtime
* A full Kubernetes replacement
* A policy-heavy platform
* A multi-cloud abstraction layer

Stark focuses on orchestrating JavaScript workloads well, not everything poorly.

---

## Design Tradeoffs

Every design choice in Stark involves tradeoffs.

Stark intentionally trades:

* Flexibility → for clarity
* Implicit behavior → for explicit intent
* Feature breadth → for conceptual simplicity

These tradeoffs are not accidental. Stark prioritizes explicit authority, convergence, and operator clarity over implicit magic

---

## The Stark Mental Model

You can think of Stark as:

> A reconciliation engine for JavaScript services

It continuously asks:

* What should exist?
* What actually exists?
* What needs to change to make them match?

Nothing more. Nothing less.

---

## Closing Notes

Stark is designed to be understandable.

If a feature cannot be explained clearly, it likely does not belong.
If a failure cannot be reasoned about, the system needs improvement.

Stark values boring correctness over clever solutions.

That is the philosophy.

---

## TODO: Additional Philosophy Topics

<!-- TODO: Document testing philosophy -->
<!-- TODO: Explain backward compatibility commitments -->
<!-- TODO: Add section on community and contribution philosophy -->
<!-- TODO: Document performance vs simplicity tradeoffs -->

## Related Reading

- [Why it Exists](Why-it-Exists) - The problems Stark solves
- [Mental Model](Mental-Model) - How to think about Stark
- [Contributing Guide](Contributing-Guide) - How to contribute
