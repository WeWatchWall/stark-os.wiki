# Glossary

A comprehensive glossary of terms used in Stark Orchestrator.

## Core Concepts

### Pack

A **bundled, versioned JavaScript package** that can be deployed to nodes. Packs are immutable once registered—a version 1.0.0 pack will always contain the same code.

- Created via: `stark pack bundle` then `stark pack register`
- Has: name, version, runtime type, visibility
- Analogous to: Docker image, npm package

### Pod

A **running instance of a pack** on a specific node. Pods are ephemeral and track execution state.

- Created via: `stark pod create` or by a Service
- Has: status, assigned node, pack reference, labels
- Lifecycle: Pending → Scheduled → Running → Succeeded/Failed
- Analogous to: Docker container, Kubernetes pod

### Node

An **execution environment** that runs pods. Nodes can be Node.js servers or browsers.

- Types: Node.js runtime, Browser runtime
- Has: labels, taints, resources (CPU, memory), status
- Connects via WebSocket
- Analogous to: Kubernetes node

### Service

A **declarative resource** that manages pods automatically. Services ensure the desired state is maintained.

- Created via: `stark service create`
- Features: auto-healing, scaling, rolling updates
- Modes: replica-based, DaemonSet (replicas=0)

### Secret

An **encrypted key-value store** for sensitive data injected into pods at runtime. Secrets are encrypted at rest using AES-256-GCM and never exposed in CLI output or logs.

- Created via: `stark secret create`
- Types: `opaque` (generic), `tls` (certificate + key), `docker-registry` (registry credentials)
- Injection modes: environment variables (`env`) or volume mounts (`volume`)
- Referenced by services via `--secret <name>`

### Volume

A **node-local named persistent storage unit** managed by the orchestrator. Volumes persist data across pod restarts and can be shared by multiple pods on the same node.

- Created via: `stark volume create`
- Has: name, nodeId, createdAt, updatedAt
- Uniqueness: name is unique per node
- Storage backend: file system (Node.js) or IndexedDB (browser)
- See: [Volumes & Persistent Storage](Volumes-and-Persistent-Storage)

### Volume Mount

A **mapping from a volume name to a mount path** inside the pack runtime. Specified as `<name>:<mount-path>` when creating pods or services.

```bash
--volume counter-data:/app/data
```

- Pack code accesses volume data via `context.readFile()` / `context.writeFile()`
- Paths outside mounted volumes are rejected (sandboxed I/O)
- Max 20 mounts per pod/service
- See: [Volumes & Persistent Storage](Volumes-and-Persistent-Storage)

### PodGroup

An **ephemeral, overlapping collection of pods** grouped by a locally-computed `groupId`. PodGroups are created lazily on the first join and garbage-collected when all members expire. Unlike Services (which are persistent and managed by the reconciler), PodGroups are in-memory, TTL-scoped, and self-managed by pods.

- Created via: `context.ephemeral.joinGroup(groupId)`
- Has: groupId, members (each with their own TTL), createdAt, updatedAt
- Stored in: in-memory `PodGroupStore` (not persisted to database)
- Use for: presence, signalling, contact tracing, ephemeral fan-out queries
- See: [PodGroups & Ephemeral Data Plane](PodGroups-and-Ephemeral-Data-Plane)

### Ephemeral Data Plane

The **transient communication layer** for pod-to-pod state that lives outside the persistent control plane. Consists of the `PodGroupStore` (membership) and `EphemeralDataPlane` (high-level API). All state is in-memory with automatic TTL-based expiration.

- Contrast with: Control plane (ServiceRegistry, PodStore) which is persistent and database-backed
- API: `context.ephemeral` injected into packs
- See: [PodGroups & Ephemeral Data Plane](PodGroups-and-Ephemeral-Data-Plane)

### Ephemeral Query

A **lightweight, non-persistent probe** sent to one or more pods for transient state. Unlike `ServiceRequest` (which is a full HTTP-like RPC via the service mesh), ephemeral queries are fan-out reads that bypass routing, policies, and WebRTC handshakes.

- API: `plane.queryPods(podIds, path, query)`
- Returns: aggregated `EphemeralQueryResult` with per-pod responses and timeout tracking

### Namespace

An **isolated resource boundary** for organizing resources. Provides logical separation without infrastructure isolation.

- Default: `default`
- Use for: environment separation (dev/staging/prod), team isolation

## Scheduling Concepts

### Label

A **key-value pair** attached to resources for identification and selection.

```bash
--label env=production
--label tier=frontend
```

### Selector

A **query** that matches resources by their labels.

```bash
--node-selector env=production
```

### Taint

A **node attribute** that repels pods unless they have a matching toleration. Used for dedicated workloads.

```bash
# On node
--taint gpu=dedicated:NoSchedule

# Format: key=value:effect
# Effects: NoSchedule, PreferNoSchedule, NoExecute
```

### Toleration

A **pod attribute** that allows scheduling on tainted nodes.

```bash
# On pod
--toleration gpu=dedicated:NoSchedule
```

### Affinity

Rules that **attract** pods to certain nodes based on criteria.

<!-- TODO: Document node affinity and pod affinity options -->

### Resource Request

The **minimum resources** a pod requires to run.

```bash
--cpu 500      # 500 millicores (0.5 CPU)
--memory 256   # 256 MB RAM
```

### Priority

A **numeric value** (0-1000) that determines scheduling order and preemption eligibility. Higher priority pods are scheduled first.

```bash
--priority 200
```

## Authentication & Authorization

### Role

A **set of permissions** assigned to users.

| Role | Description |
|------|-------------|
| `admin` | Full access to all resources |
| `user` | Self-service, manage own resources |
| `node` | Node agents, update assigned pods |
| `viewer` | Read-only access |

### Visibility

Controls who can deploy a pack.

| Visibility | Who Can Deploy |
|------------|----------------|
| `private` | Only the owner |
| `public` | Any user |

## Runtime Types

### Node.js Runtime

The **server-side runtime** for running packs in Node.js environments.

- Use for: API servers, workers, background jobs
- Runtime identifier: `node`

### Browser Runtime

The **client-side runtime** for running packs in web browsers.

- Use for: UI applications, client-side logic
- Runtime identifier: `browser`
- Requires: Self-contained bundle with inlined assets

## Service Concepts

### Replica

An individual **pod instance** managed by a service.

```bash
--replicas 3  # Create 3 pod instances
```

### DaemonSet Mode

A service mode where replicas=0 means **deploy to all matching nodes**.

```bash
--replicas 0  # Deploy to all nodes matching selectors
```

### Rolling Update

A service update strategy where **new pods are created before old pods are removed**.

### Rollback

**Reverting to a previous pack version** when the current version fails.

```bash
stark pod rollback <pod-id> --ver 1.0.0
```

### Follow Latest

A service setting that **automatically updates** to new pack versions.

```bash
--follow-latest
```

## State & Lifecycle

### Pod States

| State | Description |
|-------|-------------|
| `Pending` | Created, waiting for scheduling |
| `Scheduled` | Assigned to node, waiting for execution |
| `Running` | Actively executing |
| `Succeeded` | Completed successfully |
| `Failed` | Execution failed |
| `Stopping` | Graceful shutdown in progress |
| `Stopped` | Terminated |

### Node States

| State | Description |
|-------|-------------|
| `Ready` | Online and accepting pods |
| `NotReady` | Not accepting new pods |
| `Offline` | Disconnected from orchestrator |

### Heartbeat

A **periodic signal** from nodes to the orchestrator indicating the node is alive.

## API Concepts

### REST API

The **HTTP API** for managing resources. Available at `https://<host>/api/`.

### WebSocket API

The **real-time API** for node connections and live updates. Available at `wss://<host>/ws`.

## TODO: Add More Terms

<!-- TODO: Add bundle, bundler terminology -->
<!-- TODO: Document event types -->
<!-- TODO: Add error code glossary -->
<!-- TODO: Document metric types -->

## Related Topics

- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
- [Mental Model](Mental-Model)
