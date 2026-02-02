# Mental Model — Stark as an Operating System

To understand Stark, stop thinking in layers like frontend/backend or UI/server. Instead, think of Stark as:

> **a programmable operating environment where orchestration is the core runtime.**

---

## The Kernel

In Stark, the **orchestrator functions like a kernel**:

- It schedules pods (running processes)
- It enforces constraints (CPU, memory, policies)
- It restarts failed pods
- It tracks desired vs actual state
- It emits system events for observation

Nothing bypasses the orchestrator.

---

## Packs vs Pods

- A **pack** is a software package — a bundle of code, metadata, and dependencies  
  (analogous to a library or installable artifact). :contentReference[oaicite:2]{index=2}
- A **pod** is an **instantiation** of a pack — a running process scheduled by the orchestrator  
  (similar in concept to how Kubernetes schedules pods as execution units). :contentReference[oaicite:3]{index=3}

Packs are inert until they become pods.

---

## The Shell

The “client” or “UI” in Stark is:

- Just another set of packs instantiated as pods
- Capable of rendering interfaces
- Not required for the system to function

Stark’s shell is composable and replaceable.

---

## The Key Shift

Traditional systems separate:

- processes vs user interfaces  
- orchestration vs execution  
- system vs application

Stark blurs those lines.

Everything in Stark:
- is **packable**
- becomes **schedulable**
- runs as **a process**
- is **observable and restartable**

That is the operating environment.
