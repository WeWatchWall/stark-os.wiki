# What Runs as a Pack (and Why)

In Stark, the unit of distribution is a **pack** — a software package with code, metadata, and configuration.  
When executed, a pack becomes a **pod** — a running process managed by the orchestrator.

---

## Packs Are the Unit of Distribution

A pack contains:

- application code
- dependencies
- config and metadata
- lifecycle information

Packs are **immutable artifacts** that describe how software should run.

This mirrors the concept of software packages used by package managers like npm, pip, etc.

---

## Pods Are the Unit of Execution

A pod in Stark is a **running process** that:

- executes code from a pack
- has a lifecycle
- can fail and be restarted
- is scheduled on a node or runtime

This mirrors how systems like Kubernetes treat pods as the smallest deployable running unit — often encapsulating one or more containers that share resources. :contentReference[oaicite:5]{index=5}

---

## Why UI Runs as a Pack

In Stark, user interfaces are **not special**.  
They are packs that become pods.

This means:

- UI can crash without taking down the system
- UI can restart independently
- multiple UIs can exist simultaneously
- headless operation is trivial

Interfaces are workloads, not privileges.

---

## System Packs vs User Packs

Stark distinguishes:

- **system packs** — trusted, introspective, privileged  
- **user packs** — constrained, isolated, limited

This allows safe operation while enabling extensibility.

---

## The Rule

If software can run, fail, be observed, and be restarted — ⇒ it is instantiated as a **pod**.  
If software can be installed, versioned, distributed — ⇒ it is a **pack**.

Nothing else.

That’s Stark’s model.
