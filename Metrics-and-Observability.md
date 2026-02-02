# Metrics and Observability

This document covers monitoring, logging, and observability features in Stark Orchestrator.

## Overview

Stark provides observability through:
- **Structured Logging** - JSON logs with consistent fields
- **Real-time Events** - WebSocket-based live updates
- **Health Endpoints** - HTTP health checks
- **Node Heartbeats** - Continuous node health monitoring

## Logging

### Log Format

All services emit structured JSON logs:

```json
{
  "timestamp": "2026-02-02T10:00:00.000Z",
  "level": "info",
  "service": "server",
  "message": "Pod created",
  "podId": "pod-uuid",
  "packName": "my-app",
  "nodeId": "node-uuid"
}
```

### Standard Fields

| Field | Description |
|-------|-------------|
| `timestamp` | ISO 8601 timestamp |
| `level` | Log level: debug, info, warn, error |
| `service` | Service name (server, cli, node-runtime) |
| `message` | Human-readable message |
| `nodeId` | Node identifier (when applicable) |
| `podId` | Pod identifier (when applicable) |
| `userId` | Acting user ID (when applicable) |

### Log Levels

| Level | Use Case |
|-------|----------|
| `debug` | Detailed debugging information |
| `info` | Normal operational events |
| `warn` | Potential issues, degraded operation |
| `error` | Failures, exceptions |

Configure log level via environment variable:

```bash
export LOG_LEVEL=debug  # debug, info, warn, error
```

## Health Checks

### Server Health

```bash
curl -k https://localhost/health
```

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2026-02-02T10:00:00.000Z",
  "version": "0.0.1"
}
```

### Health Check Fields

| Field | Description |
|-------|-------------|
| `status` | `healthy` or `unhealthy` |
| `timestamp` | Current server time |
| `version` | Server version |

## Node Monitoring

### Heartbeat Mechanism

Nodes send periodic heartbeats to indicate they're alive:

```javascript
// Heartbeat message
{
  "type": "node:heartbeat",
  "payload": {
    "nodeId": "node-uuid",
    "timestamp": "2026-02-02T10:00:00.000Z"
  }
}
```

Configure heartbeat interval:

```bash
stark node agent start --heartbeat 15  # seconds
```

### Node Status

| Status | Description |
|--------|-------------|
| `Ready` | Online, accepting pods |
| `NotReady` | Online, not accepting pods |
| `Offline` | No recent heartbeat |

Check node status:

```bash
stark node list
stark node status my-node
```

## Resource Monitoring

### Node Resources

View node resource allocation:

```bash
stark node status my-node
```

**Output includes:**
- Allocatable resources (total capacity)
- Allocated resources (currently used)
- Running pods list

### Pod Resources

View pod resource usage:

```bash
stark pod status <pod-id>
```

## Real-time Updates

### WebSocket Events

Subscribe to real-time updates via WebSocket:

```javascript
const ws = new WebSocket('wss://localhost/ws');

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log('Event:', message.type, message.payload);
};
```

### Event Types for Monitoring

| Event | Description |
|-------|-------------|
| `node:registered` | New node joined |
| `node:offline` | Node stopped responding |
| `pod:created` | Pod created |
| `pod:scheduled` | Pod assigned to node |
| `pod:status` | Pod status changed |
| `pod:failed` | Pod execution failed |

See [Event Schema](Event-Schema) for full event documentation.

## Deployment Health

### Deployment Status

```bash
stark deployment status my-deployment
```

**Shows:**
- Desired vs actual replica count
- Pod states
- Recent events
- Failure information

### Crash-Loop Detection

The deployment controller tracks consecutive failures:

| Metric | Description |
|--------|-------------|
| Failure count | Consecutive pod failures |
| Backoff period | Wait time before retry (exponential) |
| Last successful version | Version to rollback to |

When failures exceed threshold (default: 3), automatic rollback occurs.

## Integrating with External Tools

### Log Aggregation

Forward JSON logs to aggregation systems:

```bash
# Example: Forward to stdout for Docker/Kubernetes log collection
pnpm --filter @stark-o/server run start 2>&1 | tee /var/log/stark.log
```

### Metrics Export

<!-- TODO: Document Prometheus metrics endpoint -->
<!-- TODO: Document custom metrics collection -->
<!-- TODO: Add OpenTelemetry integration -->

### Alerting

Set up alerts based on:
- Node offline events
- Pod failure rates
- Deployment health checks
- Resource utilization thresholds

<!-- TODO: Document alerting integration patterns -->

## CLI Monitoring Commands

| Command | Description |
|---------|-------------|
| `stark node list` | List all nodes with status |
| `stark node status <name>` | Detailed node info |
| `stark pod list` | List all pods with status |
| `stark pod status <id>` | Detailed pod info |
| `stark deployment status <name>` | Deployment health |

### JSON Output for Scripts

```bash
# Get machine-readable output
stark node list --output json
stark pod list -o json | jq '.pods[] | select(.status == "failed")'
```

## TODO: Enhanced Observability

<!-- TODO: Add Prometheus metrics endpoint (/metrics) -->
<!-- TODO: Implement distributed tracing (OpenTelemetry) -->
<!-- TODO: Add resource usage dashboards -->
<!-- TODO: Document Grafana dashboard templates -->
<!-- TODO: Add SLI/SLO documentation -->
<!-- TODO: Implement audit logging for compliance -->

## Related Topics

- [Event Schema](Event-Schema)
- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
