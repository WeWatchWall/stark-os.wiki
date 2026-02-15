# Stark Orchestrator — Architecture

> **Version 0.9.2** · Last updated February 2026

Stark is an isomorphic JavaScript orchestration platform that treats both server-side and browser-side code as deployable, schedulable workloads. It borrows proven Kubernetes concepts — pods, nodes, namespaces, scheduling, services — and maps them onto JavaScript runtimes connected over WebSockets.

---

## 1  Design Philosophy

| Principle | What it means in practice |
|---|---|
| **Desired-state reconciliation** | The system continuously compares what is declared (services, replicas) with what exists, and converges. |
| **Isomorphic first** | Core logic is runtime-agnostic TypeScript. The same pack can be scheduled onto a Node.js process *or* a browser tab. |
| **Kubernetes-inspired, JavaScript-native** | Familiar resource model (pods, nodes, taints, tolerations, affinity) — no YAML, no containers, no complex networking. |
| **Reactive state** | Vue 3 `@vue/reactivity` primitives (`ref`, `reactive`, `computed`, `watch`) propagate state changes through every layer. |
| **UI is just another workload** | The browser is a first-class node. UI packs are scheduled and observed identically to backend packs. |
| **Failure is normal** | Auto-restart, crash-loop back-off, heartbeat-based liveness, automatic service rollback after 3 consecutive failures. |
| **Security by default** | RBAC (admin / user / node / viewer), Supabase RLS, pack namespaces with trust boundaries, JWT auth on every request. |
| **Developer experience first** | A single, consistent CLI: `stark <resource> <action> [name] [options]`. |

---

## 2  Conceptual Model

```
┌──────────────────────────────────────────────────────────────────┐
│                        STARK ORCHESTRATOR                        │
│                                                                  │
│   Source Code ──► Bundle ──► Register ──►  PACK  (the "what")    │
│                                             │                    │
│                                    create / deploy               │
│                                             ▼                    │
│   Browser ─────────────────────────►  NODE  (the "where")        │
│   Node.js process ─────────────────►        │                    │
│                                             │ schedule            │
│                                             ▼                    │
│                                          POD  (the "how")        │
│                               Pending → Scheduled → Running      │
│                                          │            │          │
│                                     Stopping    Succeeded/Failed │
│                                          │                       │
│                                       Stopped                    │
└──────────────────────────────────────────────────────────────────┘
```

| Concept | Kubernetes analogue | Description |
|---|---|---|
| **Pack** | Container Image | Immutable, versioned, bundled JavaScript artifact. Private or public visibility. |
| **Pod** | Container / Pod | Ephemeral running instance of a pack on a specific node. Owns its lifecycle state machine. |
| **Node** | Node | A runtime environment (Node.js process or browser tab) connected via WebSocket. Reports heartbeats, resources, labels. |
| **Namespace** | Namespace | Isolation boundary for resource scoping. |
| **Service** | Service | Declarative desired-state spec: replica count, auto-healing, rolling updates, rollback, DaemonSet mode. |
| **Secret** | Secret | Encrypted key-value store for sensitive data. Types: opaque, tls, docker-registry. Injected into pods as env vars or volume mounts. |
| **Volume** | PersistentVolume | Node-local named persistent storage unit. Mounted into pods via `--volume name:/path`. Data survives pod restarts. |

---

## 3  System Architecture

```
 ┌─────────┐   ┌──────────────┐   ┌──────────────┐
 │   CLI   │   │ Browser Node │   │  Node.js Node│
 │(Commander)  │ (Web Workers) │   │(worker_threads)
 └────┬────┘   └──────┬───────┘   └──────┬───────┘
      │  REST/HTTPS    │  WSS             │  WSS
      ▼                ▼                  ▼
 ┌────────────────────────────────────────────────┐
 │                   SERVER                        │
 │                                                 │
 │  ┌────────────┐  ┌──────────────────────────┐   │
 │  │  REST API   │  │  WebSocket Gateway       │   │
 │  │ (Express)   │  │  (ws)                    │   │
 │  └─────┬──────┘  └──────────┬───────────────┘   │
 │        │                    │                    │
 │        ▼                    ▼                    │
 │  ┌─────────────────────────────────────────┐    │
 │  │             CORE SERVICES               │    │
 │  │                                         │    │
 │  │  PackService   PodService   NodeService │    │
 │  │  SchedulerService   ServiceController│    │
 │  │  NodeHealthService  NamespaceService    │    │
 │  │  AuthService   EventService             │    │
 │  └────────────────┬────────────────────────┘    │
 │                   │                              │
 │  ┌────────────────▼────────────────────────┐    │
 │  │          REACTIVE STORES                │    │
 │  │    (@vue/reactivity refs & computeds)    │    │
 │  └────────────────┬────────────────────────┘    │
 │                   │                              │
 └───────────────────┼──────────────────────────────┘
                     │
                     ▼
 ┌──────────────────────────────────────────────────┐
 │                  SUPABASE                         │
 │  PostgreSQL · RLS · Auth · Realtime (Channels)    │
 └──────────────────────────────────────────────────┘
```

### Layer responsibilities

| Layer | Responsibility |
|---|---|
| **CLI** (`packages/cli`) | User-facing command-line interface built on Commander.js. Outputs JSON, table, or plain text. |
| **Client** (`packages/client`) | Nuxt 3 dashboard for visual cluster management. |
| **Server** (`packages/server`) | Express HTTPS server + WebSocket gateway. Starts scheduler, service controller, and node-health services on boot. Auto-generates self-signed TLS certs for development. |
| **Core** (`packages/core`) | Pure orchestration logic — services, stores (reactive), models, queries, type definitions. Zero I/O side-effects; all external interaction injected. |
| **Shared** (`packages/shared`) | Cross-package types, validation functions (~60+), structured logging, utility helpers (retry, deepClone, debounce, etc.), error classes. |
| **Node Runtime** (`packages/node-runtime`) | Runtime adapter for Node.js. `NodeAgent` connects to the server, `PackExecutor` runs packs in `worker_threads`. File-system credential store. |
| **Browser Runtime** (`packages/browser-runtime`) | Runtime adapter for browsers. `BrowserAgent` connects via WebSocket, `PackExecutor` runs packs in Web Workers (Workerpool). IndexedDB credential store (ZenFS). |

---

## 4  Package Dependency Graph

```
                 ┌──────────┐
                 │  shared  │  (types, validation, logging, utils)
                 └────┬─────┘
                      │
              ┌───────┴────────┐
              ▼                ▼
         ┌────────┐       ┌────────┐
         │  core  │       │  cli   │
         └───┬────┘       └────────┘
             │
     ┌───────┼──────────┐
     ▼       ▼          ▼
 ┌────────┐┌──────────┐┌───────────────┐
 │ server ││node-     ││browser-       │
 │        ││runtime   ││runtime        │
 └────────┘└──────────┘└───────────────┘
```

All packages are ESM (`"type": "module"`), built with **tsup** or **Vite**, managed via **pnpm workspaces**.

---

## 5  Data Flows

### 5.1  Pack lifecycle

```
Developer                 CLI                  Server               Database
    │    stark pack bundle   │                     │                     │
    │───────────────────────►│  POST /api/packs    │                     │
    │                        │────────────────────►│  INSERT pack        │
    │                        │                     │────────────────────►│
    │                        │  201 Created        │                     │
    │◄───────────────────────│◄────────────────────│                     │
```

1. **Bundle** — CLI resolves the entry point, runs Vite/Rollup to produce a single self-contained JS artifact with inlined dependencies.
2. **Register** — The bundle content, metadata (name, version, runtime compatibility, resource requirements), and visibility are sent to the server.
3. **Store** — Server validates, deduplicates version, persists to PostgreSQL. Pack is now available for pod creation.

### 5.2  Pod scheduling

```
Client/CLI          Server               Scheduler            Node (agent)
    │ POST /api/pods   │                     │                     │
    │─────────────────►│  validate           │                     │
    │                  │──► pod = Pending     │                     │
    │                  │                     │                     │
    │                  │  scheduleIfPending() │                     │
    │                  │────────────────────►│                     │
    │                  │   Filter → Score     │                     │
    │                  │   → Select node      │                     │
    │                  │◄────────────────────│                     │
    │                  │  pod = Scheduled     │                     │
    │                  │  ws: pod:assign ─────┼────────────────────►│
    │                  │                     │   executor.run(pack) │
    │                  │  ◄── ws: pod:status (Running) ────────────│
    │  200 OK          │                     │                     │
    │◄─────────────────│                     │                     │
```

### 5.3  Node heartbeat & health (lease-based model)

```
Node Agent              Server                    NodeHealthService
    │  ws: node:heartbeat  │                           │
    │─────────────────────►│  update lastHeartbeat     │
    │                      │──────────────────────────►│
    │                      │                           │ (check every 30s)
    │                      │                           │
    │                      │                     ┌─────┴──────────────────────┐
    │                      │                     │ Phase 1: SUSPECT (60s)     │
    │                      │                     │  No heartbeat for 60s →    │
    │                      │                     │  node marked Suspect.      │
    │                      │                     │  Pods remain logically     │
    │                      │                     │  owned. NO replacements.   │
    │                      │                     ├────────────────────────────┤
    │                      │                     │ Phase 2: OFFLINE (120s)    │
    │                      │                     │  Lease expires at 120s →   │
    │                      │                     │  node → Offline. Pods are  │
    │                      │                     │  REVOKED and rescheduled.  │
    │                      │                     ├────────────────────────────┤
    │                      │                     │ Recovery:                  │
    │                      │                     │  Reconnects before lease   │
    │                      │                     │  expires → restored to     │
    │                      │                     │  Online, nothing changes.  │
    │                      │                     └────────────────────────────┘
```

Nodes send heartbeats at a configurable interval (default 15s). The health service uses a **two-phase lease model** to prevent double-deploy bugs:

| Phase | Timeout | Behaviour |
|---|---|---|
| Online → Suspect | 60s without heartbeat | Node marked suspect; pods remain logically owned, no replacements created |
| Suspect → Offline | 120s lease timeout | Lease expires; pods are **revoked** (not just failed) and rescheduled to healthy nodes |
| Suspect → Online | Reconnects before lease | Restored to online; nothing changes |

**Incarnation tracking** prevents stale reconnections (e.g., a node that reconnects after its lease expired) from reclaiming pods that have already been rescheduled, eliminating double-deploy scenarios.

### 5.4  Service reconciliation

```
                  ServiceController (reconciliation loop, every 10s)
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   Count running     Compare to       Handle failures
   pods for service  desired replicas  (crash-loop backoff,
          │                │            auto-rollback after 3
          │                │            consecutive failures)
          │                ▼
          │          Create / delete       ┌─────────────────┐
          │          pods to converge      │  followLatest?  │
          │                │               │  Check for new  │
          │                │               │  pack version → │
          ▼                ▼               │  rolling update │
   DaemonSet mode:   Replica mode:        └─────────────────┘
   one pod per       maintain exactly
   matching node     N running pods
```

**Implementation details:**

| Mechanism | Detail |
|---|---|
| **Reconciliation interval** | Default 10s. Each cycle processes all active services. |
| **Per-service locking** | A `reconcilingServices` set prevents double-creation races when concurrent triggers arrive. |
| **Debounced triggers** | External events (node join, pod failure) call `triggerReconcile()` with a 3s cooldown to batch rapid changes. |
| **Pending reconcile queue** | If a trigger arrives mid-cycle, another full cycle runs immediately after the current one finishes. |
| **followLatest** | When enabled, the controller checks for newer pack versions each cycle and initiates a **rolling update** — stopping old pods and creating new ones with the latest version. |
| **Crash-loop detection** | Counts pod failures within a configurable window (default 60s). After 3 consecutive failures: auto-rollback to `lastSuccessfulVersion` if one exists, otherwise pause the service. Exponential backoff (1 min → 1 hour max). |
| **DaemonSet mode** (`replicas=0`) | One pod per node matching runtime type, labels, taints, and ownership rules. Auto-adapts as nodes join or leave. |

### 5.5  Networking & inter-service data plane

See also: [Networking & Services](Networking-and-Services)

```
  Pod A (caller)                      Orchestrator                     Pod B (target)
      │                                    │                                │
      │  fetch("http://svc-b.internal/api")│                                │
      │──► HTTP interceptor catches *.internal                              │
      │──► ServiceCaller                   │                                │
      │     │                              │                                │
      │     │ cache hit?──── yes ──► WebRTC data channel ─────────────────►│
      │     │                              │                                │
      │     │ cache miss ──► ws: route:request                              │
      │     │                              │                                │
      │     │              ┌───────────────┤                                │
      │     │              │ Policy check  │                                │
      │     │              │ (visibility + │                                │
      │     │              │  NetworkPolicy│                                │
      │     │              │  Engine)      │                                │
      │     │              │ Pod selection │                                │
      │     │              └───────┬───────┘                                │
      │     │                      │                                        │
      │     │  ◄── ws: route:response (target pod ID)                       │
      │     │                      │                                        │
      │     │  WebRTC signalling   │   WebRTC signalling                    │
      │     │  (offer/answer/ICE)  │   (offer/answer/ICE)                   │
      │     │ ◄───────────────────►│◄──────────────────────────────────────►│
      │     │                      │                                        │
      │     │  WebRTC data channel established ◄──────────────────────────►│
      │     │  (peer-to-peer, orchestrator NOT in data path)                │
      │     │                      │                                        │
      │  ◄──┘  ServiceRequest/ServiceResponse over data channel             │
      │                                                                     │
```

**Key components** (all in `packages/shared/src/network/`):

| Component | File | Role |
|---|---|---|
| `NetworkPolicyEngine` | `network-policy.ts` | Deny-by-default policy engine. In-memory allow/deny rules per source → target pair. Isomorphic. |
| `ServiceRegistry` | `service-registry.ts` | Orchestrator-side map of `namespace/serviceId → pod[]`. Tracks pod health, supports `selectPod()` with random load-balancing. |
| `PodTargetCache` | `pod-cache.ts` | Pod-side sticky-session cache with TTL. Callers reuse the same target pod until expiry or failure. |
| `WebRTCConnectionManager` | `webrtc-manager.ts` | Manages persistent WebRTC data-channel connections between pods. Pluggable `PeerFactory` (simple-peer). Isomorphic. |
| `ServiceCaller` | `service-caller.ts` | Pod-side API for making service calls. Parses `*.internal` URLs → policy check → cache lookup → orchestrator routing on miss → WebRTC send → await response. |
| `PodRequestRouter` | `orchestrator-router.ts` | Server-side routing handler. Evaluates unified policy (visibility + policy engine), selects a healthy pod. **Orchestrator never proxies traffic** — only assists routing and signalling. |
| `interceptFetch` | `http-interceptor.ts` | Transparent outbound interception: monkey-patches `globalThis.fetch` and provides Axios interceptors. Requests to `*.internal` are rerouted through `ServiceCaller`. |
| `StarkServerInterceptor` | `server-interceptor.ts` | Transparent inbound interception for Node.js: patches `http.createServer`. Incoming WebRTC requests become synthetic HTTP requests via loopback. |
| `StarkBrowserListener` | `browser-listener.ts` | Browser inbound handler: explicit `handle(path, fn)` registration for browser packs (no `http.createServer` in workers). |
| `EphemeralDataPlane` | `ephemeral-data-plane.ts` | High-level API for transient pod communication: PodGroup membership, ephemeral fan-out queries, and handler registration. Injected into packs as `context.ephemeral`. |
| `PodGroupStore` | `pod-group-store.ts` | In-memory, TTL-scoped store for ephemeral PodGroup memberships. Backed by `node-cache` with automatic reaping and audit hooks. |

**Network visibility model:**

| Visibility | Default access | Override |
|---|---|---|
| `public` | Any pod in any namespace | — |
| `private` (default) | Denied | `allowedSources` array or explicit network policy |
| `system` | Denied | `allowedSources` array (admin-only services) |

**Policy evaluation order:** Namespace check → Visibility check → `allowedSources` check → Explicit policy check → Default **DENY**.

### 5.6  Ingress & external traffic

```
  External Client           Stark Server (IngressManager)           Node Agent
      │                              │                                  │
      │  HTTPS request               │                                  │
      │  on exposed port ───────────►│                                  │
      │                              │  evaluateNetworkPolicy()         │
      │                              │  selectPod() (modulus-based      │
      │                              │   round-robin across healthy     │
      │                              │   pods)                          │
      │                              │                                  │
      │                              │  ws: relay request ─────────────►│
      │                              │                                  │  forward to pod
      │                              │  ◄── ws: relay response ─────────│
      │  ◄── HTTPS response ─────────│                                  │
```

Services may declare an `--expose <port>` flag at creation. The `IngressManager` opens an HTTPS listener on that port and proxies external HTTP requests to healthy pods via the orchestrator's WebSocket connection to the node agent. TLS uses auto-generated self-signed certs in development or `SSL_CERT`/`SSL_KEY` in production.

### 5.7  Ephemeral data plane (PodGroups)

See also: [PodGroups & Ephemeral Data Plane](PodGroups-and-Ephemeral-Data-Plane)

```
  Pod A                         Orchestrator                        Pod B
    │  group:join                    │                                 │
    │───────────────────────────────►│◄────────────────────────────────│ group:join
    │                                │ Central PodGroupStore           │
    │  group:get-pods                │ (in-memory, TTL-scoped)         │
    │───────────────────────────────►│                                 │
    │  ◄── group:get-pods:ack ───────│                                 │
    │  (discovers Pod B)             │                                 │
    │                                                                  │
    │  queryPods([pod-b], '/echo')   (direct transport — WebRTC etc.)  │
    │──────────────────────────────────────────────────────────────────►│
    │  ◄── EphemeralResponse ──────────────────────────────────────────│
```

Pods self-join **PodGroups** — ephemeral, overlapping, TTL-scoped groupings managed by the orchestrator's in-memory `PodGroupStore`. Group membership is used for lightweight discovery; actual data exchange (ephemeral queries) flows directly between pods. All state is transient and automatically reaped — no database writes.

---

## 6  Scheduling Algorithm

The scheduler runs **Filter → Score → Select → Assign**:

### Filter (hard constraints — any failure excludes the node)

| # | Criterion | Detail |
|---|---|---|
| 1 | Resource capacity | `allocatable - allocated ≥ requested` for CPU (millicores) and memory (MB) |
| 2 | Pod count limit | Node's `maxPods` not exceeded |
| 3 | Node selectors | Pod's `nodeSelector` labels match node labels |
| 4 | Taints / tolerations | `NoSchedule` taints block unless tolerated |
| 5 | Runtime type | Pod's required runtime (`node` / `browser`) matches node type |
| 6 | Node schedulable | Node not cordoned (`unschedulable: false`) |
| 7 | Ownership | Private packs only schedule to owner's or admin-registered (trusted) nodes |

### Score (soft preferences — higher is better)

- **Resource balance** — prefer nodes with more headroom.
- **Existing pod count** — spread across nodes.
- **`PreferNoSchedule` taints** — penalty if tolerated but not preferred.
- **Priority** — 0–1000; higher-priority pods may **preempt** lower-priority ones.

### DaemonSet mode

When `replicas = 0`, the controller ensures exactly **one pod per matching node**, automatically adapting as nodes join or leave.

---

## 7  State Management

All in-process state lives in **Vue 3 reactive primitives** exposed by the core stores:

```typescript
// Simplified example
const pods = reactive(new Map<string, Pod>());
const podCount = computed(() => pods.size);

watch(pods, (newPods) => {
  // react to any pod change
});
```

Changes propagate through a reactive pipeline:

```
API request
  → Core service mutates reactive store
    → Database write (Supabase)
      → Realtime channel broadcast
        → WebSocket push to connected nodes / clients
          → Node executor acts on change
            → Status update flows back
```

This eliminates manual pub/sub wiring; adding a `watch()` or `computed()` on any store value is enough to react to cluster-wide state changes.

---

## 8  Security Architecture

### Authentication

```
User ──► POST /auth/login ──► Supabase Auth ──► JWT
                                                  │
                              every request carries │
                              Authorization: Bearer ◄┘
```

Initial admin bootstrap: `stark auth setup` (only works when zero users exist).

### Authorization (RBAC)

| Role | Capabilities |
|---|---|
| **admin** | Full cluster access. Register system packs. Mark nodes trusted. Manage all users. |
| **user** | Self-service: own packs, pods, services, namespaces. Cannot access other users' private resources. |
| **node** | Agent role. Receives only its assigned pod data. |
| **viewer** | Read-only across visible resources. |

### Trust boundaries

```
┌──────────────────────────────────────────────┐
│               Pack Namespaces                │
│                                              │
│  ┌──────────────┐     ┌──────────────────┐   │
│  │   "system"   │     │     "user"       │   │
│  │  Admin-only  │     │  Any user can    │   │
│  │  Cluster-wide│     │  register packs  │   │
│  │  access      │     │  Scoped access   │   │
│  └──────┬───────┘     └────────┬─────────┘   │
│         │                      │             │
│         ▼                      ▼             │
│  Trusted nodes only     Any node             │
│  (admin-registered)     (including user)     │
└──────────────────────────────────────────────┘
```

### Database security

Every table enforces Supabase **Row-Level Security** (RLS) policies. Users can only query rows they own or that are public. Service-role access (used by the server) bypasses RLS.

### Secrets management

Secrets are encrypted at rest using **AES-256-GCM**. A master key is derived from the `STARK_MASTER_KEY` environment variable via SHA-256. If no master key is set, an ephemeral random key is generated (suitable for development only).

```
Plaintext data ──► JSON.stringify ──► AES-256-GCM encrypt ──► { ciphertext, iv, authTag }
                                         │
                              Master key (SHA-256 of STARK_MASTER_KEY)
```

Secret values are **never logged**, **never echoed** in CLI output, and **wiped from memory** after pod injection. Services reference secrets by name; the `SecretManager` resolves, decrypts, and injects them at pod creation time as either environment variables or volume mounts.

---

## 9  Event System

Events are **first-class, structured, persistent, queryable** records:

```json
{
  "id": "uuid",
  "eventType": "PodScheduled",
  "category": "pod",
  "severity": "info",
  "resourceType": "pod",
  "resourceId": "pod-uuid",
  "resourceName": "my-api-pod",
  "previousState": "Pending",
  "newState": "Scheduled",
  "reason": "Scheduled",
  "message": "Pod scheduled to node web-node-1",
  "correlationId": "request-uuid",
  "timestamp": "2026-02-05T12:00:00Z"
}
```

**Categories:** Pod · Node · Service · Pack · System · Auth · Scheduler

Events are emitted by database triggers and programmatic calls, delivered in real time over WebSocket channels, and queryable via `GET /api/events`.

---

## 10  Database Schema

31 incremental migrations define the schema in `supabase/migrations/`:

| Table | Purpose |
|---|---|
| `users` | User accounts (synced from Supabase Auth) with roles |
| `packs` | Registered pack metadata, bundle content, version history |
| `nodes` | Connected runtime nodes — labels, taints, resources, heartbeat, trust |
| `pods` | Running instances — state, assigned node, resource requests, config |
| `pod_history` | Audit trail of pod state transitions |
| `namespaces` | Isolation boundaries |
| `cluster_config` | Singleton cluster-wide settings |
| `services` | Desired-state declarations with replica targets |
| `priority_classes` | Named priority levels for preemption |
| `events` | Structured event log |
| `network_policies` | Source → target allow/deny rules per namespace |
| `secrets` | Encrypted secret data — type, injection config, AES-256-GCM ciphertext |

All tables include `created_at`, `updated_at`, and owner references. RLS policies enforce access control at the database level.

---

## 11  Runtime Adapters

Both runtime adapters implement the same conceptual interface — only the underlying primitives differ:

| Concern | Node.js (`node-runtime`) | Browser (`browser-runtime`) |
|---|---|---|
| Pack execution | `worker_threads` | Web Workers (Workerpool) |
| Credential storage | File system (`~/.stark/`) | IndexedDB (ZenFS) |
| HTTP client | Axios / Node fetch | Axios / Fetch API |
| WebSocket | `ws` library | Native `WebSocket` |
| Agent class | `NodeAgent` | `BrowserAgent` |

### Execution contract for root packages

Root packs run on the **main thread** and share fate with their node. They **must not** perform unbounded synchronous work. The runtime may terminate and restart any pack that blocks the event loop beyond its execution budget.

---

## 12  CLI Design

```
stark <resource> <action> [name] [options]

  auth          login | logout | whoami | setup | add-user | list-users
  pack          bundle | register | list | versions
  pod           create | status | rollback | delete | list
  service       create | list | status | scale | pause | resume | delete
  node          list | status | update | rm | agent start
  namespace     list | create | delete
  server-config get | set
  network       allow | deny | list | delete
  chaos         start | stop | status | list | stats
  secret        create | list | get | update | delete
  status        (cluster-wide health summary)
```

Global options: `--output json|table|plain`, `--api-url`, `--no-color`, `-k/--insecure`.

---

## 13  WebSocket Protocol

All persistent connections use WSS. Messages are JSON with a `type` field:

### Core messages

| Direction | Message | Payload |
|---|---|---|
| Node → Server | `node:register` | Node metadata, labels, resources, capabilities |
| Node → Server | `node:heartbeat` | Timestamp, resource usage snapshot |
| Server → Node | `pod:assign` | Pod spec + pack bundle content |
| Node → Server | `pod:status` | Pod ID, new state, optional exit code / error |
| Server → Node | `pod:stop` | Pod ID, reason |

### Networking & routing messages

| Direction | Message | Payload |
|---|---|---|
| Pod → Server | `route:request` | Source service/pod, target service ID, namespace |
| Server → Pod | `route:response` | Target pod ID and connection metadata |
| Pod ↔ Server | `signal:offer` | WebRTC SDP offer for peer connection |
| Pod ↔ Server | `signal:answer` | WebRTC SDP answer |
| Pod ↔ Server | `signal:ice` | ICE candidate exchange |

### Ingress relay messages

| Direction | Message | Payload |
|---|---|---|
| Server → Node | `ingress:request` | HTTP method, path, headers, body for external request |
| Node → Server | `ingress:response` | Status code, headers, body from pod |

### PodGroup messages (ephemeral data plane)

| Direction | Message | Payload |
|---|---|---|
| Pod → Server | `group:join` | `podId`, `groupId`, optional `ttl` & `metadata` |
| Server → Pod | `group:join:ack` | Confirmed `PodGroupMembership` |
| Pod → Server | `group:leave` | `podId`, `groupId` |
| Server → Pod | `group:leave:ack` | Boolean `removed` |
| Pod → Server | `group:leave-all` | `podId` |
| Server → Pod | `group:leave-all:ack` | Array of removed `groupId`s |
| Pod → Server | `group:get-pods` | `groupId` |
| Server → Pod | `group:get-pods:ack` | Array of `PodGroupMembership[]` |
| Pod → Server | `group:get-groups` | `podId` |
| Server → Pod | `group:get-groups:ack` | Array of `groupId`s |
| Server → Pod | `group:error` | Error message |

---

## 14  Observability

- **Structured JSON logging** — every log line carries `timestamp`, `level`, `service`, `nodeId`, `podId`, `userId`.
- **Health endpoint** — `GET /health` returns server status.
- **Lease-based node health** — two-phase suspect/offline model with incarnation tracking (see §5.3).
- **Real-time WebSocket events** — subscribe to `node:*`, `pod:*`, `service:*` channels.
- **Crash-loop detection** — exponential back-off with automatic service rollback after 3 consecutive failures.
- **Resource monitoring** — `stark node status` shows allocatable vs. allocated CPU/memory; `stark pod status` shows per-pod resource usage.
- **Event audit trail** — 7 event categories with correlation IDs, persistent storage, and queryable REST API (see §9).
- **JSON output** — `--output json` for scripting and pipeline integration.
- **Chaos testing** — built-in fault injection for validating resilience (see §17).

---

## 15  Service Topology

### Development

```
pnpm dev
  └─► Vite dev server (hot reload)
  └─► Supabase local (Docker)
  └─► Express + WSS on https://localhost:443  (self-signed cert)
```

### Production

```
┌───────────────┐       ┌───────────────┐
│  Load Balancer│──────►│  Stark Server │──► Supabase (managed)
│  (TLS term.)  │       │  (Express+WSS)│
└───────────────┘       └───────┬───────┘
                                │ WSS
                   ┌────────────┼────────────┐
                   ▼            ▼            ▼
              Node Agent   Node Agent   Browser Agent
              (worker_     (worker_     (Web Workers)
               threads)     threads)
```

---

## 16  Technology Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5.x (strict, ESM) |
| Reactivity | `@vue/reactivity` (Vue 3 standalone) |
| HTTP server | Express 4 |
| WebSocket | `ws` |
| Database | PostgreSQL (via Supabase) |
| Auth | Supabase Auth (JWT) |
| Realtime | Supabase Realtime (Postgres Changes) |
| CLI framework | Commander.js |
| Bundler | Vite / Rollup / tsup |
| Testing | Vitest |
| Monorepo | pnpm workspaces |
| Linting | ESLint 9 + Prettier 3 |

---

## 17  Chaos Testing Architecture

See also: [Chaos Testing](Chaos-Testing)

Stark includes a **built-in chaos testing framework** for validating cluster resilience. It is server-side only, gated by `STARK_CHAOS_ENABLED=true`, and **refuses to enable in production** (`NODE_ENV=production`).

```
  CLI / ChaosController           ChaosIntegration              ChaosProxyService
      │                                │                              │
      │  chaos start <scenario>        │                              │
      │───────────────────────────────►│                              │
      │                                │  wrap ConnectionManager      │
      │                                │──────────────────────────────►│
      │                                │                              │
      │                                │     intercept every WS msg   │
      │                                │  ◄──────────────────────────►│
      │                                │     apply: drop, delay,      │
      │                                │     partition, ban, pause     │
      │                                │                              │
      │  chaos stats / events          │                              │
      │◄───────────────────────────────│                              │
```

**Fault injection primitives:**

| Primitive | Effect |
|---|---|
| Node kill / connection kill | Severs WebSocket connection |
| Network freeze (pause/resume) | Queues messages, keeps connection open |
| Node ban | Severs connection **and** blocks reconnection |
| Network partition | Isolates sets of nodes/connections |
| Latency injection | Per-node/connection delay with jitter and expiry |
| Heartbeat delay / drop | Per-node heartbeat manipulation |
| Message dropping | By type or probability, per direction |
| Flaky API | Configurable error rate + timeout rate on REST endpoints |
| Force node offline | Direct node status manipulation |

**Pre-built scenarios:** `node-loss`, `pod-crash`, `heartbeat-delay`, `scheduler-conflict`, `service-backoff`, `orchestrator-restart`, `api-flakiness`, `node-ban-reconciliation`, `heartbeat-delay-convergence`, `service-shape-change`

All primitives use a **seeded RNG** for reproducible chaos runs.

---

## 18  What Stark Is Not

- **Not a Kubernetes replacement.** It orchestrates JavaScript workloads, not arbitrary containers.
- **Not a serverless platform.** Nodes are persistent; packs are long-running or short-lived but explicitly managed.
- **Not a build system.** Bundling is a CLI convenience — you can bring your own artifacts.
- **Not a multi-cloud abstraction.** It operates within a single Stark cluster (one server, many nodes).
