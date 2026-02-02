# Event Schema

This document describes the event types and schemas used throughout Stark Orchestrator for real-time communication and state synchronization.

## Overview

Stark uses events for:
- **WebSocket communication** between nodes and orchestrator
- **Real-time state updates** for UI and monitoring
- **Audit logging** for compliance and debugging

## Event Structure

All events follow a consistent structure:

```typescript
interface StarkEvent {
  type: string;           // Event type identifier
  timestamp: string;      // ISO 8601 timestamp
  payload: object;        // Event-specific data
  metadata?: {
    source?: string;      // Event source (server, node, client)
    correlationId?: string; // Request correlation ID
    userId?: string;      // Acting user ID
  }
}
```

## Node Events

### `node:register`

Sent by nodes to register with the orchestrator.

```json
{
  "type": "node:register",
  "timestamp": "2026-02-02T10:00:00.000Z",
  "payload": {
    "name": "my-node",
    "runtimeType": "node",
    "labels": {
      "env": "production",
      "tier": "backend"
    },
    "taints": [
      {"key": "dedicated", "value": "gpu", "effect": "NoSchedule"}
    ],
    "allocatable": {
      "cpu": 2000,
      "memory": 4096,
      "pods": 20
    }
  }
}
```

### `node:registered`

Sent by orchestrator confirming registration.

```json
{
  "type": "node:registered",
  "timestamp": "2026-02-02T10:00:01.000Z",
  "payload": {
    "nodeId": "node-uuid",
    "name": "my-node"
  }
}
```

### `node:heartbeat`

Periodic health signal from nodes.

```json
{
  "type": "node:heartbeat",
  "timestamp": "2026-02-02T10:00:15.000Z",
  "payload": {
    "nodeId": "node-uuid",
    "status": "ready",
    "runningPods": ["pod-1", "pod-2"],
    "resources": {
      "usedCpu": 500,
      "usedMemory": 1024
    }
  }
}
```

### `node:offline`

Emitted when a node stops responding.

```json
{
  "type": "node:offline",
  "timestamp": "2026-02-02T10:01:00.000Z",
  "payload": {
    "nodeId": "node-uuid",
    "name": "my-node",
    "lastHeartbeat": "2026-02-02T10:00:15.000Z"
  }
}
```

## Pod Events

### `pod:created`

Emitted when a pod is created.

```json
{
  "type": "pod:created",
  "timestamp": "2026-02-02T10:00:00.000Z",
  "payload": {
    "podId": "pod-uuid",
    "packName": "my-app",
    "packVersion": "1.0.0",
    "namespace": "default",
    "status": "pending"
  }
}
```

### `pod:scheduled`

Emitted when a pod is assigned to a node.

```json
{
  "type": "pod:scheduled",
  "timestamp": "2026-02-02T10:00:01.000Z",
  "payload": {
    "podId": "pod-uuid",
    "nodeId": "node-uuid",
    "nodeName": "my-node"
  }
}
```

### `pod:assign`

Sent to nodes when they should start a pod.

```json
{
  "type": "pod:assign",
  "timestamp": "2026-02-02T10:00:01.000Z",
  "payload": {
    "podId": "pod-uuid",
    "packName": "my-app",
    "packVersion": "1.0.0",
    "packContent": "<base64-encoded-bundle>",
    "config": {
      "env": {},
      "resources": {"cpu": 500, "memory": 256}
    }
  }
}
```

### `pod:status`

Sent by nodes to report pod status changes.

```json
{
  "type": "pod:status",
  "timestamp": "2026-02-02T10:00:02.000Z",
  "payload": {
    "podId": "pod-uuid",
    "status": "running",
    "message": "Pod started successfully",
    "startedAt": "2026-02-02T10:00:02.000Z"
  }
}
```

### `pod:stop`

Sent to nodes to stop a pod.

```json
{
  "type": "pod:stop",
  "timestamp": "2026-02-02T11:00:00.000Z",
  "payload": {
    "podId": "pod-uuid",
    "reason": "user-requested",
    "gracePeriodSeconds": 30
  }
}
```

### `pod:terminated`

Emitted when a pod terminates.

```json
{
  "type": "pod:terminated",
  "timestamp": "2026-02-02T11:00:05.000Z",
  "payload": {
    "podId": "pod-uuid",
    "status": "succeeded",
    "exitCode": 0,
    "terminatedAt": "2026-02-02T11:00:05.000Z"
  }
}
```

### `pod:failed`

Emitted when a pod fails.

```json
{
  "type": "pod:failed",
  "timestamp": "2026-02-02T10:00:05.000Z",
  "payload": {
    "podId": "pod-uuid",
    "status": "failed",
    "reason": "execution-error",
    "message": "Uncaught exception: TypeError",
    "exitCode": 1
  }
}
```

## Pack Events

### `pack:registered`

Emitted when a new pack version is registered.

```json
{
  "type": "pack:registered",
  "timestamp": "2026-02-02T10:00:00.000Z",
  "payload": {
    "packId": "pack-uuid",
    "name": "my-app",
    "version": "1.2.0",
    "runtime": "node",
    "visibility": "private",
    "ownerId": "user-uuid"
  }
}
```

## Deployment Events

### `deployment:created`

Emitted when a deployment is created.

```json
{
  "type": "deployment:created",
  "timestamp": "2026-02-02T10:00:00.000Z",
  "payload": {
    "deploymentId": "deployment-uuid",
    "name": "my-deployment",
    "packName": "my-app",
    "replicas": 3,
    "namespace": "default"
  }
}
```

### `deployment:scaled`

Emitted when a deployment is scaled.

```json
{
  "type": "deployment:scaled",
  "timestamp": "2026-02-02T11:00:00.000Z",
  "payload": {
    "deploymentId": "deployment-uuid",
    "name": "my-deployment",
    "previousReplicas": 3,
    "newReplicas": 5
  }
}
```

### `deployment:rollback`

Emitted when a deployment rolls back.

```json
{
  "type": "deployment:rollback",
  "timestamp": "2026-02-02T12:00:00.000Z",
  "payload": {
    "deploymentId": "deployment-uuid",
    "name": "my-deployment",
    "fromVersion": "1.2.0",
    "toVersion": "1.1.0",
    "reason": "consecutive-failures",
    "failureCount": 3
  }
}
```

## TODO: Complete Event Documentation

<!-- TODO: Document auth events (login, logout, token refresh) -->
<!-- TODO: Document namespace events -->
<!-- TODO: Document error events -->
<!-- TODO: Document metrics events -->
<!-- TODO: Add event subscription patterns -->
<!-- TODO: Document event filtering and querying -->

## Related Topics

- [API Reference](API-Reference) - REST and WebSocket APIs
- [Metrics and Observability](Metrics-and-Observability) - Monitoring events
