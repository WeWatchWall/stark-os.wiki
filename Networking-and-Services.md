# Networking & Services

> **Version**: 0.10.0 &nbsp;|&nbsp; **Updated**: February 2026

Stark Orchestrator provides a full **network data plane** for inter-service communication.
Services are declarative pod groups; the network layer controls _who can talk to whom_ and _how external traffic reaches pods_.

All network enforcement is **namespace-scoped** — services in different namespaces are isolated by default.

This page is the single reference for:

1. [Service Lifecycle](#service-lifecycle) — create, scale, pause, resume, delete
2. [Namespaces](#namespaces) — isolation boundary for services & network policies
3. [Network Visibility Model](#network-visibility-model) — public / private / system
4. [Ingress & Exposure](#ingress--exposure) — external traffic to pods
5. [Network Policies](#network-policies) — allow / deny rules
6. [Service Registry](#service-registry) — pod registration & routing
7. [Inter-Service Communication](#inter-service-communication) — pod-to-pod WebRTC data plane
8. [CLI Reference](#cli-reference) — all `stark service` and `stark network` commands
9. [REST API Reference](#rest-api-reference) — HTTP endpoints

---

## Service Lifecycle

A **Service** is a desired-state declaration bound to a **Pack**.
The reconciler creates and maintains pods to match the service's `replicas` count.

| Replicas | Behaviour |
|----------|-----------|
| `0`      | **DaemonSet mode** — one pod on every eligible node |
| `N > 0`  | Maintain exactly **N** pods across eligible nodes |

### Service Status Values

| Status     | Meaning |
|------------|---------|
| `active`   | Actively reconciling pods |
| `paused`   | Reconciliation stopped; existing pods keep running |
| `scaling`  | Currently adding or removing pods |
| `deleting` | Being torn down |

---

## Namespaces

Every service belongs to a **namespace** (default: `default`).
Namespaces are the primary isolation boundary for both services and network policies.

### Namespace Scoping Rules

| Resource | Scoping |
|----------|---------|
| Service names | Unique within a namespace (`name + namespace` constraint) |
| Network policies | Scoped to a namespace — a policy in namespace `A` only affects services in `A` |
| `allowedSources` | References services within the _same_ namespace |
| Service registry | Keyed by `namespace/serviceName` |
| Internal URLs | `http://<service-name>.internal` resolves within the caller's namespace |

### Cross-Namespace Communication

Services in different namespaces cannot communicate by default.
To enable cross-namespace calls, use the fully-qualified internal URL:

```
http://<service-name>.<namespace>.internal/<path>
```

Cross-namespace traffic is still subject to the target service's visibility and `allowedSources` rules.
The `allowedSources` list accepts qualified names (`<service>.<namespace>`) for cross-namespace callers.

---

## Network Visibility Model

Every service has a **visibility** level that controls _internal_ (service-to-service) access.
Visibility is set at service creation time and can be changed later.

| Visibility | Internal Traffic |
|------------|-----------------|
| `public`   | **Allowed by default** — any service in the same namespace can call this service |
| `private`  | **Denied by default** — only callers listed in `allowedSources` may call |
| `system`   | **Denied by default** — same as private, semantically reserved for infrastructure |

> **Default visibility**: `private` — new services deny all internal traffic until explicitly opened.

### allowedSources

For `private` and `system` services, `allowedSources` is an array of service names permitted to call the target.
If `allowedSources` is empty or omitted, _all_ internal traffic is denied.

Within a namespace, bare service names are sufficient (e.g. `api-gateway`).
For cross-namespace callers, use qualified names (e.g. `api-gateway.production`).

### Policy Evaluation Flow (Internal)

```
Caller Pod → Orchestrator Router
  │
  ├─ Namespace check: same namespace?
  │    └─ different namespace → resolve cross-namespace reference
  │
  ├─ Lookup target service network metadata
  │
  ├─ visibility = 'public'?  → ALLOW
  │
  ├─ visibility = 'private' or 'system'?
  │    └─ caller in allowedSources?  → ALLOW
  │    └─ explicit allow policy exists? → ALLOW
  │    └─ otherwise                  → DENY
  │
  └─ Unknown visibility              → DENY
```

---

## Ingress & Exposure

**Exposure** controls whether a service is reachable from _external_ (ingress) traffic.
It is independent of visibility — a `private` service can still be `exposed`.

| Field     | Type    | Default | Meaning |
|-----------|---------|---------|---------|
| `exposed` | boolean | `false` | If `true`, the ingress manager accepts external requests for this service |

### Ingress Policy Check

When an external HTTP request arrives at an ingress port:

1. Look up target service in the network metadata store
2. Check `exposed` flag
   - `exposed = true` → **allow** (visibility is irrelevant for ingress)
   - `exposed = false` → **deny** with 403

### Ingress Ports

A service can declare an `ingressPort` at creation time (`--expose <port>`).
The orchestrator opens an HTTPS listener on that port and proxies traffic to a healthy pod via WebSocket relay.

---

## Network Policies

Network policies provide fine-grained **allow / deny** rules between service pairs.
Policies are namespace-scoped and work together with the visibility model.

| Concept | Detail |
|---------|--------|
| Default | **Deny-by-default** — all traffic to `private`/`system` services is blocked until an `allow` rule or `allowedSources` entry exists |
| Granularity | Per source→target service pair within a namespace |
| Persistence | Stored in the database and synced to the in-memory `NetworkPolicyEngine` |

### How Policies and Visibility Interact

Visibility and explicit policies form a single unified access-control model:

1. If the target service is `public` → **allow** (no policy needed)
2. If the target service is `private` or `system`:
   - Caller is in `allowedSources` → **allow**
   - An explicit `allow` policy exists for the pair → **allow**
   - An explicit `deny` policy exists for the pair → **deny**
   - Otherwise → **deny** (default)

The `stark network allow` command both creates a policy record _and_ adds the source to the target's `allowedSources`.
The `stark network deny` command creates a deny policy and removes the source from `allowedSources`.

---

## Service Registry

The **ServiceRegistry** is an in-memory map of `namespace/serviceId → pod[]` maintained by the orchestrator.

- Pods send **heartbeats** over WebSocket to register themselves
- The orchestrator uses the registry to **select a healthy pod** for routing requests
- The registry is exposed read-only via `stark network registry` / `GET /api/network/registry`

### Pod Selection

When a caller pod requests routing, the orchestrator picks a healthy pod from the registry.
For non-sticky calls, any healthy pod may be selected.
For sticky calls, the pod-side `PodTargetCache` keeps a cached target until TTL or failure.

---

## Inter-Service Communication

Pods communicate using **virtual internal URLs**:

```
http://<service-name>.internal/<path>
```

For cross-namespace calls:

```
http://<service-name>.<namespace>.internal/<path>
```

### Data Plane Architecture

```
┌────────────┐    WebRTC     ┌────────────┐
│  Caller    │──────────────→│  Target    │
│  Pod       │  (cached)     │  Pod       │
└────────────┘               └────────────┘
      │                            ▲
      │  (cache miss / fallback)   │
      ▼                            │
┌────────────────────────────────────┐
│         Orchestrator               │
│  ┌──────────┐  ┌────────────────┐  │
│  │ Policy   │  │ Service        │  │
│  │ Engine   │  │ Registry       │  │
│  └──────────┘  └────────────────┘  │
└────────────────────────────────────┘
```

1. **Pod-side cache hit**: Caller pod has a cached target pod → sends request directly via WebRTC
2. **Cache miss**: Caller asks orchestrator for a target pod → orchestrator checks policies, selects pod, returns routing info
3. **WebRTC handshake**: Orchestrator relays WebRTC signalling (offer/answer/ICE) between pods
4. **After handshake**: All data flows pod-to-pod — orchestrator is _not_ in the data path

### HTTP Interceptor

Outbound `fetch()` and Axios calls to `*.internal` URLs are automatically intercepted and routed through the service mesh.
No code changes needed — install interceptors once:

```js
import { installOutboundInterceptors } from '@stark-o/shared';
installOutboundInterceptors();

// Same-namespace call:
const res = await fetch('http://users-service.internal/api/users/123');

// Cross-namespace call:
const res2 = await fetch('http://users-service.production.internal/api/users/123');
```

### Server Interceptor (Inbound)

On the target pod, `StarkServerInterceptor` patches `http.createServer` to capture inbound requests and route them to the pod's request handler.

---

## Ephemeral Data Plane (PodGroups)

For **transient, lightweight** pod-to-pod communication that doesn't need the full service mesh (network policies, routing, WebRTC handshakes), Stark provides the **Ephemeral Data Plane** built on **PodGroups**.

PodGroups are overlapping, TTL-scoped, in-memory groupings. Pods self-join named groups, discover group members, and exchange ephemeral queries — all without touching the database or the persistent control plane.

| Feature | Service Mesh | PodGroups |
|---------|-------------|-----------|
| Discovery | ServiceRegistry (orchestrator-managed) | Self-join to named groups |
| Communication | `fetch("http://svc.internal/...")` | `plane.queryPods(podIds, path)` |
| State | Database-backed, survives restarts | In-memory, TTL-scoped |
| Network policies | Visibility + allow/deny rules | None |
| Use case | Durable service-to-service RPC | Presence, signalling, contact tracing |

```js
// Packs access PodGroups via context.ephemeral
const plane = context.ephemeral;
plane.joinGroup('room:lobby', { ttl: 120_000 });
const members = plane.getGroupPods('room:lobby');
const result = await plane.queryPods(members.map(m => m.podId), '/health');
```

> **Full reference:** [PodGroups & Ephemeral Data Plane](PodGroups-and-Ephemeral-Data-Plane)

---

## CLI Reference

### Service Commands

#### `stark service create`

Create a managed service.

```bash
stark service create <name> --pack <pack-name> [options]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--pack <name>` | Pack name **(required)** | — |
| `-V, --ver <version>` | Pack version | `latest` |
| `--namespace <ns>` | Target namespace | `default` |
| `-r, --replicas <n>` | Replica count (0 = DaemonSet) | `1` |
| `--visibility <level>` | Network visibility (`public`, `private`, `system`) | `private` |
| `-l, --label <k=v>` | Service labels (repeatable) | — |
| `--pod-label <k=v>` | Labels on created pods (repeatable) | — |
| `-s, --node-selector <k=v>` | Node selector (repeatable) | — |
| `-t, --toleration <k=v:effect>` | Tolerations (repeatable) | — |
| `--cpu <millicores>` | CPU request | — |
| `--memory <mb>` | Memory request | — |
| `--expose <port>` | Expose an ingress port on the orchestrator | — |

#### `stark service list`

```bash
stark service list [--namespace <ns>] [--status <status>] [--page <n>] [--limit <n>]
```

#### `stark service status`

```bash
stark service status <name> [--namespace <ns>]
```

#### `stark service scale`

```bash
stark service scale <name> --replicas <n> [--namespace <ns>]
```

#### `stark service set-visibility`

Set the network visibility for a service.

```bash
stark service set-visibility <name> <public|private|system> [--namespace <ns>]
```

#### `stark service expose`

Make a service reachable from external (ingress) traffic.

```bash
stark service expose <name> [--namespace <ns>]
```

#### `stark service unexpose`

Remove a service from ingress.

```bash
stark service unexpose <name> [--namespace <ns>]
```

#### `stark service pause`

```bash
stark service pause <name> [--namespace <ns>]
```

#### `stark service resume`

```bash
stark service resume <name> [--namespace <ns>]
```

#### `stark service delete`

```bash
stark service delete <name> [--namespace <ns>] [--force]
```

---

### Network Commands

#### `stark network allow`

Create an allow policy between two services. Also adds the source to the target's `allowedSources`.
Both services must be in the same namespace (use `--namespace` to specify).

```bash
stark network allow <source-service> <target-service> [--namespace <ns>]
```

#### `stark network deny`

Create a deny policy between two services. Also removes the source from the target's `allowedSources`.

```bash
stark network deny <source-service> <target-service> [--namespace <ns>]
```

#### `stark network remove`

Remove the network policy for a source→target pair.

```bash
stark network remove <source-service> <target-service> [--namespace <ns>]
```

#### `stark network policies`

List all network policies. Alias: `stark network list`.

```bash
stark network policies [--namespace <ns>]
```

#### `stark network registry`

Show the service registry (all pods registered per service).

```bash
stark network registry [--namespace <ns>]
```

---

## REST API Reference

All endpoints require a valid Bearer token unless noted.

### Service Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST`   | `/api/services`                     | Create a service (`{ visibility, namespace, ... }`) |
| `GET`    | `/api/services`                     | List services (`?namespace=`) |
| `GET`    | `/api/services/:id`                 | Get service by ID |
| `GET`    | `/api/services/name/:name`          | Get service by name (`?namespace=`) |
| `PATCH`  | `/api/services/:id`                 | Update a service |
| `POST`   | `/api/services/:id/scale`           | Scale a service |
| `DELETE` | `/api/services/:id`                 | Delete a service |
| `POST`   | `/api/services/:id/visibility`      | Set visibility (`{ visibility }`) |
| `POST`   | `/api/services/:id/expose`          | Expose to ingress |
| `POST`   | `/api/services/:id/unexpose`        | Unexpose from ingress |
| `POST`   | `/api/services/:id/allow-source`    | Add allowed source (`{ sourceService }`) |
| `POST`   | `/api/services/:id/deny-source`     | Remove allowed source (`{ sourceService }`) |

### Network Policy Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET`    | `/api/network/policies`              | List all network policies (`?namespace=`) |
| `POST`   | `/api/network/policies`              | Create a policy (`{ sourceService, targetService, action, namespace }`) |
| `DELETE` | `/api/network/policies/:id`          | Delete a policy by ID |
| `POST`   | `/api/network/policies/delete-pair`  | Delete by pair (`{ sourceService, targetService, namespace }`) |

### Service Registry Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET`  | `/api/network/registry`              | Service registry snapshot (`?namespace=`) |
| `POST` | `/api/network/registry/register`     | Register a pod |
| `POST` | `/api/network/registry/unregister`   | Unregister a pod |

### Routing

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/network/route`                 | Request routing for a service call |

---

## Common Recipes

### Create a public service exposed to ingress

```bash
# Create the service with public visibility and an ingress port (one command)
stark service create greeter-service \
  --pack greeter-pack \
  --replicas 0 \
  --visibility public \
  --expose 8080

# Expose it to external traffic
stark service expose greeter-service
```

### Create a private service with explicit callers

```bash
# Create the service (private by default)
stark service create db-proxy --pack db-pack --replicas 2

# Allow specific callers
stark network allow api-gateway db-proxy
stark network allow admin-service db-proxy
```

### Create services in a custom namespace

```bash
# Create services in the 'production' namespace
stark service create api --pack api-pack --namespace production --visibility public
stark service create db --pack db-pack --namespace production

# Allow communication within the namespace
stark network allow api db --namespace production
```

### Inspect the network

```bash
# List all policies (optionally by namespace)
stark network policies
stark network policies --namespace production

# Show registered pods
stark network registry

# Check a service's status (includes visibility/exposed info)
stark service status greeter-service
```
