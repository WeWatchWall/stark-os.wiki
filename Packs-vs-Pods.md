# Packs vs Pods

Understanding the difference between packs and pods is fundamental to using Stark Orchestrator effectively.

## Quick Comparison

| Aspect | Pack | Pod |
|--------|------|-----|
| **What** | Bundled code | Running instance |
| **Nature** | Static artifact | Dynamic process |
| **Lifecycle** | Versioned, immutable | Created, runs, terminates |
| **Storage** | In registry | On a node |
| **Analogy** | Docker image | Docker container |

## Packs: The Deployable Unit

A **pack** is a bundled, versioned JavaScript package ready for deployment.

### Pack Characteristics

- **Immutable**: Once registered, a pack version never changes
- **Versioned**: Semantic versioning (1.0.0, 2.1.3, etc.)
- **Self-contained**: All dependencies bundled
- **Runtime-agnostic**: Can target Node.js or browser

### Pack Lifecycle

```
Source Code → Bundle → Register → (stored in registry)
```

### Pack Commands

```bash
# Bundle a pack from source
stark pack bundle ./src/my-app --out ./bundle.js

# Register a pack without prompting for Node.js version
stark pack register ./bundle.js --name my-app --ver 1.0.0 --runtime node -y

# Register with minimum Node.js version requirement
stark pack register ./bundle.js --name my-app --ver 1.0.0 --runtime node --min-node-version 20.0.0

# List all packs
stark pack list

# List versions
stark pack versions my-app
```

### Pack Visibility

| Visibility | Who Can Deploy |
|------------|----------------|
| **private** (default) | Only the owner |
| **public** | Anyone |

```bash
# Register a public pack
stark pack register ./bundle.js --name shared-lib --ver 1.0.0 --visibility public
```

## Pods: The Running Instance

A **pod** is a running instance of a pack on a specific node.

### Pod Characteristics

- **Ephemeral**: Can be created, stopped, deleted
- **Stateful**: Tracks execution status
- **Scheduled**: Assigned to a node by the scheduler
- **Monitored**: Reports status back to orchestrator

### Pod Lifecycle

```
Create → Pending → Scheduled → Running → Succeeded/Failed
```

### Pod Commands

```bash
# Create a pod
stark pod create --pack my-app --node my-node

# List pods
stark pod list

# Check status
stark pod status <pod-id>

# Rollback to previous version
stark pod rollback <pod-id> --ver 0.9.0

# Delete a pod
stark pod delete <pod-id>
```

## The Relationship

```
┌─────────────────────────────────────────────────────────┐
│                    Pack Registry                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │ my-app:1.0.0│  │ my-app:1.1.0│  │ my-app:2.0.0│      │
│  └─────────────┘  └─────────────┘  └─────────────┘      │
└───────────────────────────┬─────────────────────────────┘
                            │
                            ▼ (creates instances)
┌─────────────────────────────────────────────────────────┐
│                       Pods                              │
│  ┌─────────────────┐  ┌─────────────────┐               │
│  │ Pod A           │  │ Pod B           │               │
│  │ pack: my-app    │  │ pack: my-app    │               │
│  │ version: 1.1.0  │  │ version: 2.0.0  │               │
│  │ node: server-1  │  │ node: server-2  │               │
│  │ status: running │  │ status: running │               │
│  └─────────────────┘  └─────────────────┘               │
└─────────────────────────────────────────────────────────┘
```

## Common Patterns

### One Pack, Many Pods

Scale by creating multiple pods from the same pack:

```bash
stark pod create --pack web-api --replicas 5
```

### Multiple Versions Running

Different pods can run different versions simultaneously:

```bash
# Production on stable version
stark pod create --pack my-app --ver 1.0.0 --label env=prod

# Canary on new version
stark pod create --pack my-app --ver 1.1.0 --label env=canary
```

### Rollback via Version Change

Rollback is just switching the pack version:

```bash
stark pod rollback <pod-id> --ver 0.9.0
```

## Deployments: Managing Pods Declaratively

For production workloads, use **deployments** instead of managing pods directly:

```bash
# Create a deployment
stark deployment create my-app --pack my-app --replicas 3

# Scale
stark deployment scale my-app --replicas 10

# Automatic rollback on failures
# (built-in crash-loop protection)
```

See [CLI Reference: Deployment Management](CLI-Reference#deployment-management) for details.

## TODO: Additional Examples

<!-- TODO: Add real-world examples of pack/pod workflows -->
<!-- TODO: Document pack update strategies -->
<!-- TODO: Add troubleshooting for common pack/pod issues -->

## Related Topics

- [What Runs as a Pod and Why](What-Runs-as-a-Pod-and-Why)
- [CLI Reference](CLI-Reference)
- [Tutorial: Writing a Pack](Tutorial-Writing-a-Pack)
