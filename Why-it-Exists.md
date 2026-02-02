# Why This Exists — The Stark Manifesto

> **Stark exists because orchestration stopped at the backend, and operating systems stopped at the device.**

Modern systems are split in an unnatural way:

- Backends orchestrate compute, but treat UI as an afterthought  
- Operating systems manage UI, but have no concept of distributed workloads  
- Dashboards observe systems, but do not *participate* in them  

Stark rejects that split.

Stark is built on the idea that **orchestration is the kernel**, not an add-on — and that **UI is a workload**, not a privileged snowflake.

---

## The Core Idea

In Stark:

- Everything runs as a **pack**
- Packs are scheduled, restarted, and observed uniformly
- UI, monitoring, management, and compute are peers
- Failure is expected, isolated, and recoverable
- State is observable, not hidden behind abstractions

There is no “control plane UI” bolted on top of the system.  
There is no special process that is allowed to never fail.

If something deserves to exist, it should be **schedulable**.  
If something can fail, it should be **restartable**.  
If something is important, it should be **observable**.

---

## What Stark Is Exploring

Stark exists to explore a different axis of system design:

- Operating environments that are **distributed by default**
- Interfaces that are **composable services**
- Systems that can **explain themselves while they are running**

This is not about adding more dashboards.  
This is about removing the distinction between *the system* and *how you interact with it*.

---

## What Stark Is Not

Stark is **not** trying to replace traditional operating systems.  
Stark is **not** Kubernetes in JavaScript.  
Stark is **not** a UI framework with a backend bolted on.

Those systems solve adjacent problems.

Stark exists because **no existing system treats orchestration, execution, and interaction as the same problem**.

So Stark does.

---

## In One Sentence

Stark treats orchestration as an operating system primitive and user interfaces as first-class workloads.
