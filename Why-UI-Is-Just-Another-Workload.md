# Why UI Is Just Another Workload

Stark treats user interfaces as workloads for the same reason it treats services as workloads: **they are fallible, stateful, and expensive**.

---

## UI Is Not Special

Most systems treat UI as sacred.

Stark does not.

UI:
- allocates resources
- depends on services
- can deadlock
- can crash
- can become outdated

These are not UI problems — they are *workload problems*.

So Stark schedules UI the same way it schedules everything else.

---

## Interfaces Are Capabilities

A UI pack does not automatically get control.

Instead, it requests capabilities:
- visibility into system state
- the ability to render views
- permission to trigger actions

The orchestrator decides what is allowed.

This enables:
- multiple frontends
- restricted operator views
- automated or AI-driven interfaces
- future interaction models (CLI, TUI, voice, etc.)

---

## Rendering Is an Implementation Detail

UI packs describe *what they want to present*.

The client decides *how it is rendered*.

This separation allows:
- different renderers
- accessibility-first interfaces
- remote or embedded shells
- evolution without breaking packs

The UI is not the system.

It is a view into it.

---

## Failure Is Normal

When a UI pack fails:
- the system keeps running
- state is preserved
- the UI can be restarted
- another UI can take over

This is not a bug.

It is the design.

---

## The Outcome

By treating UI as a workload:

- interaction becomes composable
- management becomes distributable
- the system becomes explainable while running

Stark does not ask:
> “How do we build a dashboard?”

Stark asks:
> “How do we make the system observable and interactive by default?”
