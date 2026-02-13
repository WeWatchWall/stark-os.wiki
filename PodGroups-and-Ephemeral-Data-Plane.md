# PodGroups & Ephemeral Data Plane

> **Version**: 0.10.0 &nbsp;|&nbsp; **Updated**: February 2026

PodGroups are Stark Orchestrator's mechanism for **ephemeral, overlapping, TTL-scoped pod groupings** that live entirely outside the persistent control plane. They power lightweight pod-to-pod communication patterns — presence, signal exchange, contact tracing — without touching the database or the service mesh.

---

## Overview

The persistent control plane (Services, Pods, ServiceRegistry) answers: _"which pods **should** exist?"_
The ephemeral data plane (PodGroups, Ephemeral Queries) answers: _"which pods are **talking to each other** right now?"_

| Dimension | Control Plane | Ephemeral Data Plane |
|-----------|--------------|----------------------|
| State storage | PostgreSQL (Supabase) | In-memory (`node-cache`) |
| Lifetime | Persistent until deleted | TTL-scoped, auto-reaped |
| Scope | Services, replicas, scheduling | Ad-hoc groupings, transient queries |
| Identity | `serviceId` / `podId` | `groupId` (locally computed by the pod) |
| Membership | Managed by reconciler | Self-join / self-leave by pods |

### When to Use PodGroups

- **Presence** — track which pods are "online" in a shared room/channel
- **Ephemeral fan-out queries** — ask all group members for transient state (health, counters, feature flags)
- **Signal exchange** — relay WebRTC SDP offers/answers between pods via ephemeral queries
- **Contact tracing** — audit which pods talked to which, using ephemeral event hooks
- **Lightweight pub/sub** — periodic polling of group membership + targeted queries

> **Not a replacement for services.** PodGroups do not create pods, schedule workloads, or enforce network policies. They are a _collaboration_ layer atop the existing service mesh.

### ⚠️ Security Warning

> **PodGroups bypass network policies entirely.** Unlike the service mesh (which enforces visibility, `allowedSources`, and deny-by-default rules), ephemeral group membership and queries are **not subject to any policy checking**. Any pod that knows a `groupId` can join the group, discover every other member, and send ephemeral queries to them.
>
> This is **security by obscurity** — the only barrier to entry is knowledge of the group name. If a `groupId` is easily guessable (e.g. `"chat"`, `"lobby"`, `"default"`), any pod in the cluster can join and interact with your pods.
>
> **Best practices:**
> - Use **namespaced, high-entropy group IDs** (e.g. `"myapp:session:a3f8c2e1"`) to reduce the risk of unintended membership.
> - **Never expose sensitive data** through ephemeral query handlers — treat all group peers as untrusted.
> - For communication that requires access control, use the [service mesh](Networking-and-Services) with proper visibility and network policies instead.

---

## Architecture

```
┌──────────────┐          ┌──────────────┐          ┌──────────────┐
│   Pod A      │          │ Orchestrator │          │   Pod B      │
│              │  WS      │              │  WS      │              │
│ Ephemeral    │◄────────►│  Central     │◄────────►│ Ephemeral    │
│ DataPlane    │  group:* │  PodGroup    │  group:* │ DataPlane    │
│              │          │  Store       │          │              │
│ ┌──────────┐ │          │ ┌──────────┐ │          │ ┌──────────┐ │
│ │ Handlers │ │          │ │node-cache│ │          │ │ Handlers │ │
│ │ /echo    │ │          │ │  + TTL   │ │          │ │ /health  │ │
│ │ /health  │ │          │ │  indices │ │          │ │ /state   │ │
│ └──────────┘ │          │ └──────────┘ │          │ └──────────┘ │
└──────────────┘          └──────────────┘          └──────────────┘
       ▲                                                   ▲
       │              WebRTC / direct transport             │
       └───────────────────────────────────────────────────┘
                    (query fan-out after discovery)
```

**Two operational modes:**

| Mode | Group state lives on | Use case |
|------|---------------------|----------|
| **Remote (default)** | Orchestrator server — central `PodGroupStore` accessed via `group:*` WebSocket messages | Production: authoritative membership across all runtimes |
| **Local** | Pod process — local `PodGroupStore` instance | Testing, single-process simulations, offline packs |

---

## Core Concepts

### PodGroup

An ephemeral, overlapping collection of pods grouped by a `groupId`. Groups are **created lazily** on the first `join` and **garbage-collected** when all members expire or leave.

```typescript
interface PodGroup {
  groupId: string;              // Locally computed by the joining pod
  members: PodGroupMembership[];
  createdAt: number;            // Epoch ms
  updatedAt: number;            // Epoch ms (last membership change)
}
```

### PodGroupMembership

A single pod's membership within a group. Each membership has its own TTL — stale members are reaped automatically.

```typescript
interface PodGroupMembership {
  podId: string;
  joinedAt: number;             // Epoch ms
  lastRefreshedAt: number;      // Epoch ms
  ttl: number;                  // ms (0 = infinite, manual removal only)
  metadata?: Record<string, unknown>;  // e.g. { role: 'echo' }
}
```

### PodGroupHandle

A high-level handle returned by `EphemeralDataPlane.joinGroup()`. Encapsulates group membership, member discovery, fan-out queries, and lifecycle (`refresh()` / `leave()`) into a single ergonomic object. See [Pack API](#pack-api-contextephemeral) below.

### EphemeralDataPlane

The high-level API injected into packs as `context.ephemeral`. Wraps `PodGroupStore` and provides group management (via `PodGroupHandle`), ephemeral queries, and handler registration.

### EphemeralQuery / EphemeralResponse

Lightweight, non-persistent probes for transient state — distinct from the HTTP-like `ServiceRequest`/`ServiceResponse` used in the service mesh.

```typescript
interface EphemeralQuery {
  queryId: string;
  targetPodIds: string[];
  path: string;                 // e.g. '/echo', '/health'
  query?: Record<string, string>;
  issuedAt: number;
  timeout?: number;
}

interface EphemeralResponse {
  queryId: string;
  podId: string;
  status: number;               // HTTP-like status code
  body?: unknown;
  respondedAt: number;
}
```

---

## Pack API (`context.ephemeral`)

The orchestrator injects an `EphemeralDataPlane` instance as `context.ephemeral` for packs that opt into PodGroup messaging.

### `joinGroup(groupId, options?)` → `PodGroupHandle`

Join (or refresh membership in) a PodGroup. Returns a **`PodGroupHandle`** — a high-level object that encapsulates the group's membership, member list, fan-out queries, and lifecycle.

```js
const group = await plane.joinGroup('room:lobby', {
  ttl: 120_000,                // 2 minutes (default: 60s)
  metadata: { role: 'echo' },  // arbitrary metadata
});
console.log(group.membership.ttl);   // 120000
console.log(group.podIds);           // ['pod-self', ...]
console.log(group.otherPodIds);      // everyone except me
```

- If the pod already holds a handle for the given `groupId`, the existing handle is refreshed and returned (no duplicate handles).
- Groups are created lazily on first join.
- Use `group.refresh()` periodically to prevent automatic expiration (heartbeat pattern).

### PodGroupHandle API

The handle returned by `joinGroup()` is the primary way to interact with a group:

| Property / Method | Type | Description |
|---|---|---|
| `groupId` | `string` | The group identifier |
| `membership` | `PodGroupMembership` | This pod's membership record (updated on `refresh()`) |
| `podIds` | `string[]` | All current member pod IDs (updated on `refresh()`) |
| `members` | `PodGroupMembership[]` | Full membership records for all members |
| `otherPodIds` | `string[]` | Member pod IDs excluding this pod |
| `isLeft` | `boolean` | Whether `leave()` has been called |
| `queryPods(path, query?, timeout?, includeSelf?)` | `Promise<EphemeralQueryResult>[]` | Fan-out query — one promise per target pod |
| `refresh()` | `Promise<void>` | Re-join (refreshing TTL) and update member list |
| `leave()` | `Promise<void>` | Leave the group and mark the handle as dead |

#### `group.queryPods(path, query?, timeout?, includeSelf?)`

Fan-out a query to every other pod in the group. Returns an **array of promises** — one per target pod — so callers can `await Promise.all()` or process individually.

```js
const results = await Promise.all(
  group.queryPods('/echo', { from: 'greeter', seq: '1' }, 5000)
);

for (const result of results) {
  for (const [podId, response] of result.responses) {
    console.log(`${podId}: ${response.body.message}`);
  }
  for (const timedOutPod of result.timedOut) {
    console.warn(`No response from ${timedOutPod}`);
  }
}
```

Pass `includeSelf = true` as the fourth argument to include this pod in the fan-out.

#### `group.refresh()`

Re-join the group (resetting TTL and `lastRefreshedAt`) and update the cached member list. Call periodically as a heartbeat.

```js
setInterval(async () => {
  await group.refresh();
  console.log(`${group.podIds.length} members in group`);
}, 3_000);
```

#### `group.leave()`

Leave the group and mark the handle as dead. After calling `leave()`, `isLeft` is `true` and all methods become no-ops.

```js
await group.leave();
console.log(group.isLeft); // true
```

### `leaveGroup(groupId)`

Leave a specific group. Also marks and cleans up the associated `PodGroupHandle` (if any).

```js
plane.leaveGroup('room:lobby');
```

### `leaveAllGroups()`

Leave every group and mark all active handles as left. Call during graceful shutdown.

```js
context.onShutdown(() => {
  plane.leaveAllGroups();
});
```

### `getGroupPods(groupId)`

Get all active members of a group (low-level — prefer `group.members` via the handle).

```js
const members = plane.getGroupPods('room:lobby');
```

### `myGroups()`

List all groups this pod currently belongs to.

```js
const groups = plane.myGroups(); // ['room:lobby', 'room:vip']
```

### `queryPods(podIds, path, query?, timeout?)`

Low-level fan-out an ephemeral query to a list of pods. Returns an aggregated result. **Prefer `group.queryPods()` on the handle** — it automatically targets the right pods.

```js
const result = await plane.queryPods(
  ['pod-abc', 'pod-def'],
  '/echo',
  { from: 'greeter', seq: '1' },
  5000, // timeout ms
);
```

### `handle(pathPrefix, handler)`

Register a handler for incoming ephemeral queries.

```js
plane.handle('/echo', (path, query) => {
  return {
    status: 200,
    body: { message: 'Hello BACK', echo: query },
  };
});

plane.handle('/health', () => ({
  status: 200,
  body: { status: 'healthy', uptime: Date.now() - startTime },
}));
```

Handlers use longest-prefix matching, mirroring the `PodRequestRouter` pattern.

### `getQueryResult(queryId)` / `getResponses(queryId)`

Retrieve stored results from previous queries.

```js
const result = plane.getQueryResult('pod-abc-eq-1-1707700000000');
const responseMap = plane.getResponses('pod-abc-eq-1-1707700000000');
```

### `evictStaleResults(maxAgeMs?)`

Clear stored query results older than the given age (default: 60 seconds).

```js
plane.evictStaleResults(30_000); // evict results older than 30s
```

### `onEvent(hook)`

Register an audit hook for ephemeral events (local mode only).

```js
const dispose = plane.onEvent((event) => {
  console.log(`[audit] ${event.type}: ${event.message}`);
});
// Later: dispose();
```

### `dispose()`

Graceful shutdown: leaves all groups, clears results, disposes the backing store.

---

## WebSocket Protocol

PodGroup operations use the `group:*` WebSocket message namespace. The orchestrator routes these to the central `PodGroupStore`.

### Message Types

| Type | Direction | Description |
|------|-----------|-------------|
| `group:join` | Pod → Server | Join a group |
| `group:join:ack` | Server → Pod | Confirm join, return membership |
| `group:leave` | Pod → Server | Leave a specific group |
| `group:leave:ack` | Server → Pod | Confirm leave |
| `group:leave-all` | Pod → Server | Leave all groups (graceful shutdown) |
| `group:leave-all:ack` | Server → Pod | Confirm leave-all, return removed groups |
| `group:get-pods` | Pod → Server | List members of a group |
| `group:get-pods:ack` | Server → Pod | Return member list |
| `group:get-groups` | Pod → Server | List groups a pod belongs to |
| `group:get-groups:ack` | Server → Pod | Return group list |
| `group:error` | Server → Pod | Error response |

### Payloads

#### `group:join`

```json
{
  "type": "group:join",
  "correlationId": "req-123",
  "payload": {
    "podId": "pod-abc-123",
    "groupId": "demo:podgroup-chat",
    "ttl": 120000,
    "metadata": { "role": "echo" }
  }
}
```

#### `group:join:ack`

```json
{
  "type": "group:join:ack",
  "correlationId": "req-123",
  "payload": {
    "membership": {
      "podId": "pod-abc-123",
      "joinedAt": 1707700000000,
      "lastRefreshedAt": 1707700000000,
      "ttl": 120000,
      "metadata": { "role": "echo" }
    }
  }
}
```

#### `group:leave`

```json
{
  "type": "group:leave",
  "correlationId": "req-124",
  "payload": {
    "podId": "pod-abc-123",
    "groupId": "demo:podgroup-chat"
  }
}
```

#### `group:get-pods`

```json
{
  "type": "group:get-pods",
  "correlationId": "req-125",
  "payload": { "groupId": "demo:podgroup-chat" }
}
```

#### `group:get-pods:ack`

```json
{
  "type": "group:get-pods:ack",
  "correlationId": "req-125",
  "payload": {
    "members": [
      { "podId": "pod-abc-123", "joinedAt": 1707700000000, "lastRefreshedAt": 1707700060000, "ttl": 120000, "metadata": { "role": "echo" } },
      { "podId": "pod-def-456", "joinedAt": 1707700010000, "lastRefreshedAt": 1707700070000, "ttl": 120000, "metadata": { "role": "greeter" } }
    ]
  }
}
```

#### `group:get-groups`

```json
{
  "type": "group:get-groups",
  "correlationId": "req-126",
  "payload": { "podId": "pod-abc-123" }
}
```

#### `group:error`

```json
{
  "type": "group:error",
  "correlationId": "req-123",
  "payload": { "error": "Missing podId or groupId" }
}
```

### Identity Enforcement

Pod connections can only join/leave as themselves. If a `pod`-type connection sends a `group:join` with a `podId` that doesn't match its authenticated identity, the server rejects with a `group:error` (`"Pod identity mismatch"`). Agent connections are not subject to this restriction.

### Automatic Cleanup

When a pod disconnects (WebSocket close), the server automatically calls `leaveAllGroups(podId)` on the central store, removing the pod from every group it belonged to.

---

## PodGroupStore

The in-memory backing store for group memberships. Backed by `node-cache` for automatic TTL expiration.

### Configuration

```typescript
interface EphemeralDataPlaneConfig {
  defaultMembershipTtl?: number;   // Default: 60_000 (1 minute)
  reapIntervalMs?: number;         // Default: 10_000 (10 seconds)
  defaultQueryTimeout?: number;    // Default: 5_000 (5 seconds)
  maxGroups?: number;              // 0 = unlimited
  maxMembersPerGroup?: number;     // 0 = unlimited
  useNodeCache?: boolean;          // Default: true
}
```

### Internal Indices

The store maintains three indices for efficient lookups:

| Index | Structure | Purpose |
|-------|-----------|---------|
| **Cache** | `node-cache` keyed by `grp:<groupId>:pod:<podId>` | Primary storage with per-key TTL |
| **Group index** | `Map<groupId, Set<podId>>` | Fast group → members lookup |
| **Pod index** | `Map<podId, Set<groupId>>` | Fast pod → groups lookup (enables efficient `leaveAllGroups`) |

### TTL & Reaping

- Each membership has its own TTL (default: 60 seconds).
- `node-cache` handles expiration internally; a configurable **reap interval** (default: 10 seconds) sweeps entries that node-cache hasn't expired yet.
- Groups with zero remaining members are **dissolved** automatically.
- A membership TTL of `0` means infinite — the membership persists until explicitly removed.

### Limits

| Limit | Default | Effect |
|-------|---------|--------|
| `maxGroups` | 0 (unlimited) | Throws if exceeded on `joinGroup()` |
| `maxMembersPerGroup` | 0 (unlimited) | Throws if exceeded on `joinGroup()` |

---

## Ephemeral Events

The ephemeral data plane emits its own event stream, separate from the control plane's `StarkEvent` system.

### Event Types

| Event | Emitted When |
|-------|-------------|
| `PodJoinedGroup` | A pod joins a group for the first time |
| `PodLeftGroup` | A pod leaves a group (explicit or `leaveAllGroups`) |
| `PodGroupCreated` | A group is created (first member joins) |
| `PodGroupDissolved` | A group is dissolved (last member leaves or expires) |
| `PodMembershipExpired` | A membership is reaped due to TTL expiration |
| `PodMembershipRefreshed` | A pod refreshes its existing membership (re-join) |
| `EphemeralQueryIssued` | An ephemeral query is sent |
| `EphemeralResponseReceived` | An ephemeral response is received |

### Event Structure

```typescript
interface EphemeralEvent {
  type: EphemeralEventType;
  timestamp: string;          // ISO 8601
  groupId?: string;
  podId?: string;
  queryId?: string;
  message?: string;
  metadata?: Record<string, unknown>;
}
```

### Audit Hooks

Register a hook on either the `PodGroupStore` or the `EphemeralDataPlane`:

```typescript
const dispose = store.onEvent((event) => {
  if (event.type === 'PodGroupDissolved') {
    console.log(`Group ${event.groupId} dissolved`);
  }
});

// Later: dispose();
```

Hooks are fire-and-forget — they must not throw or block.

---

## Example: Echo & Greeter

Two complementary example packs demonstrate bidirectional PodGroup communication:

### Registering & Running

```bash
# Register packs
stark pack register --name podgroup-echo-pack \
  --file examples/podgroup_echo/bundle_podgroup_echo.js --enable-ephemeral

stark pack register --name podgroup-greeter-pack \
  --file examples/podgroup_greeter/bundle_podgroup_greeter.js

# Create services (both join the same group: "demo:podgroup-chat")
stark service create podgroup-echo-service \
  --pack podgroup-echo-pack --replicas 2

stark service create podgroup-greeter-service \
  --pack podgroup-greeter-pack --replicas 1 --enable-ephemeral
```

### Echo Pack (responder)

1. Joins group `"demo:podgroup-chat"` via `plane.joinGroup()` → gets a `PodGroupHandle`
2. Registers `/echo` and `/health` handlers via `plane.handle()`
3. Calls `group.refresh()` every 3 seconds to prevent TTL expiration and update member list
4. Responds to incoming queries with `"Hello BACK from echo"`
5. Calls `group.leave()` on shutdown

### Greeter Pack (initiator)

1. Joins the same group `"demo:podgroup-chat"` via `plane.joinGroup()` → gets a `PodGroupHandle`
2. Every 10 seconds, refreshes via `group.refresh()` and reads `group.otherPodIds`
3. Sends `/echo` queries to all discovered pods via `group.queryPods()` + `Promise.all()`
4. Logs responses and round-trip times
5. Calls `group.leave()` on shutdown

### Communication Flow

```
Greeter Pod                    Orchestrator                    Echo Pod(s)
    │                               │                               │
    │  group:join                   │                               │
    │──────────────────────────────►│                               │
    │  ◄── PodGroupHandle ──────────│                               │
    │                               │  group:join                   │
    │                               │◄──────────────────────────────│
    │                               │  ──► PodGroupHandle ──────────│
    │                               │                               │
    │  group.refresh()              │                               │
    │  (re-joins + updates members) │                               │
    │──────────────────────────────►│                               │
    │  ◄── updated member list ─────│                               │
    │                               │                               │
    │  group.queryPods('/echo')     │                               │
    │  (fan-out to otherPodIds)     │                               │
    │───────────────────────────────────────────────────────────────►│
    │                                                               │
    │  ◄── EphemeralResponse { message: "Hello BACK from echo" } ───│
```

---

## Comparison: PodGroups vs Service Mesh

| Feature | Service Mesh (Services + WebRTC) | PodGroups (Ephemeral Data Plane) |
|---------|--------------------------------|----------------------------------|
| Discovery | ServiceRegistry (orchestrator-managed) | Self-join to named groups |
| Communication | `fetch(\"http://svc.internal/...\")` | `group.queryPods(path)` via PodGroupHandle |
| Routing | Orchestrator selects pod + WebRTC handshake | Direct fan-out to known pod IDs |
| Persistence | Database-backed, survives restarts | In-memory only, TTL-scoped |
| Network policies | Visibility + allow/deny rules | None (pods can query any group member) |
| Use case | Durable service-to-service RPC | Transient coordination, presence, signalling |

---

## Related Topics

- [Networking & Services](Networking-and-Services) — the persistent service mesh
- [Architecture](Architecture) — system overview and data flows
- [Event Schema](Event-Schema) — persistent event system (separate from ephemeral events)
- [Glossary](Glossary) — term definitions
- [API Reference](API-Reference) — REST & WebSocket API docs
