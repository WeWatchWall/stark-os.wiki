# Stark Orchestrator Philosophy

## Why Stark Exists

Stark exists to orchestrate **JavaScript-native workloads** with as little ceremony as possible, while still providing the guarantees that matter in production systems: convergence, isolation, and observability.

Stark is opinionated. Those opinions are deliberate.

If you are looking for a general-purpose container orchestrator, Kubernetes already exists. Stark instead focuses on being:

* JavaScript-first
* Developer-centric
* Explicitly opinionated
* Operationally boring

---

## Core Principles

### 1. Desired State Over Imperative Control

In Stark, users declare *what should be running*, not *how to keep it running*.

The orchestrator continuously reconciles:

> **Desired State** → **Actual State**

If reality diverges from intent, Stark converges it back.

This applies to:

* Pods
* Deployments
* Nodes
* Packs

There is no concept of "fire and forget" execution. Everything is reconciled.

---

### 2. Packs Are the Unit of Truth

A **pack** is a self-contained execution unit.

A pack:

* Encapsulates its own startup and readiness semantics
* Owns its runtime behavior
* Defines what it means to be "healthy"

If a pack is running, it is considered ready.

Stark does not attempt to introspect or second-guess user code. This keeps the boundary between orchestrator and workload clear and explicit.

---

### 3. Failure Is Normal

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

---

### 4. Isolation Over Cleverness

Stark prefers **process boundaries** and operating-system primitives over complex in-process abstractions.

Isolation is achieved through:

* Separate worker processes
* Explicit resource limits
* Clear lifecycle boundaries

This makes failure domains obvious and predictable.

---

### 5. Minimal Ceremony, Maximum Clarity

Stark avoids unnecessary abstraction layers.

There are:

* No hidden side effects
* No implicit magic
* No dynamic rewriting of user intent

If something happens, it should be explainable by:

* Desired state
* Current state
* Reconciliation logic

This makes Stark debuggable by humans.

---

### 6. Convergence Beats Perfection

Stark does not promise zero downtime, perfect scheduling, or global optimality.

Instead, it promises:

* Deterministic reconciliation
* Eventual convergence
* Predictable behavior under stress

A system that converges reliably is more valuable than one that is theoretically optimal.

---

### 7. Observability Is a First-Class Concern

Stark treats observability as core infrastructure, not an add-on.

This includes:

* Structured JSON logs
* Explicit lifecycle events
* Metrics describing system behavior

If an operator cannot explain what Stark is doing, Stark has failed.

---

### 8. Explicit Over Implicit Scaling

Scaling decisions in Stark are intentional.

Users define:

* Resource requests
* Limits
* Scheduling constraints

Stark enforces these constraints rather than inferring intent.

Automatic behavior exists only where it is deterministic and explainable.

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

These tradeoffs are not accidental.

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
