# Security and Capabilities

This document covers authentication, authorization, and security features in Stark Orchestrator.

## Overview

Stark provides security through:

- **Authentication** - User identity verification via Supabase Auth
- **Authorization** - Role-based access control (RBAC)
- **Ownership Model** - Resource isolation between users
- **Transport Security** - HTTPS/WSS encryption

Stark enforces resource & lifecycle boundaries, not security isolation.

## Authentication

### Authentication Flow

1. User submits credentials (email/password)
2. Supabase Auth validates credentials
3. JWT access token issued
4. Token included in API requests
5. Server validates token on each request

### Initial Setup

Create the first admin user:

```bash
stark auth setup
```

This only works when no users exist, preventing unauthorized access.

### Login

```bash
stark auth login --email user@example.com --password mypassword
```

Credentials are stored in `~/.stark/credentials.json` with restricted permissions.

### Token Management

Tokens are automatically:
- Stored after login
- Refreshed before expiration
- Sent with API requests

## Role-Based Access Control (RBAC)

### User Roles

| Role | Description | Capabilities |
|------|-------------|--------------|
| `admin` | System administrators | Full access to all resources |
| `user` | Regular users | Self-service, manage own resources |
| `node` | Node agents | Register nodes, update pods |
| `viewer` | Read-only access | View resources, no modifications |

### Role Capabilities Matrix

| Action | Admin | User | Node | Viewer |
|--------|:-----:|:----:|:----:|:------:|
| Create users | ✅ | ❌ | ❌ | ❌ |
| List all users | ✅ | ❌ | ❌ | ❌ |
| Register packs | ✅ | ✅ | ❌ | ❌ |
| Create pods | ✅ | ✅ | ❌ | ❌ |
| Manage own nodes | ✅ | ✅ | ✅ | ❌ |
| View resources | ✅ | ✅ | ✅ | ✅ |
| Update own pod status | ✅ | ✅ | ✅ | ❌ |

### Assigning Roles

```bash
# Admin creates a new user with specific role
stark auth add-user --email nodeagent@example.com --role node
```

## Ownership Model

### Resource Ownership

Every resource has an owner:

| Resource | Owner |
|----------|-------|
| Node | User who registered it |
| Pack | User who uploaded it |
| Pod | User who created it |
| Service | User who created it |

### Ownership Enforcement

#### Nodes

- Users can only manage their own nodes
- Admin nodes are shared infrastructure

```bash
# User registers a node - they become the owner
stark node agent start --name my-node
```

#### Packs

- Private packs only visible to owner
- Public packs visible to everyone

```bash
# Private pack (default)
stark pack register ./bundle.js --name my-pack --ver 1.0.0 --runtime node

# Public pack
stark pack register ./bundle.js --name shared-pack --ver 1.0.0 --runtime node --visibility public
```

#### Service Rules

| Pack Visibility | Deployable To |
|-----------------|---------------|
| Private | Owner's nodes or admin nodes |
| Public | Any user's nodes |

This ensures users can't run arbitrary code on each other's nodes.

## Trusted Packs and Trusted Nodes

Stark Orchestrator implements a trust boundary model that controls which packs can run on which nodes. This ensures that privileged system-level workloads only execute on infrastructure controlled by administrators.

### Pack Namespaces

Packs belong to one of two namespaces, defining their trust level:

| Namespace | Description | Who Can Register | Capabilities |
|-----------|-------------|------------------|--------------|
| `user` | Default namespace | Any authenticated user | Scoped access, self-lifecycle only, resource-capped |
| `system` | Privileged namespace | Admin users only | Cluster-wide access, manage packs, subscribe to global events |

```bash
# Register a user pack (default)
stark pack register ./bundle.js --name my-pack --ver 1.0.0 --runtime node

# Register a system pack (admin only)
stark pack register ./bundle.js --name cluster-monitor --ver 1.0.0 --runtime node --namespace system
```

### Trusted Nodes

Nodes are marked as **trusted** based on who registers them:

| Registrant | Node Trusted Status | Can Run System Packs |
|------------|---------------------|----------------------|
| Admin user | `trusted: true` | ✅ Yes |
| Regular user | `trusted: false` | ❌ No |

When an admin registers a node, it automatically becomes trusted and can execute system namespace packs. Nodes registered by non-admin users are untrusted and can only run user namespace packs.

```bash
# Admin registers a trusted node
stark node agent start --name admin-node    # trusted: true

# Regular user registers an untrusted node
stark node agent start --name user-node     # trusted: false
```

### Scheduling Rules

The pod scheduler enforces the trust boundary:

| Pack Namespace | Node Trust | Scheduling Allowed |
|----------------|------------|-------------------|
| `user` | Any | ✅ Scheduled normally |
| `system` | Trusted | ✅ Scheduled to trusted node |
| `system` | Untrusted | ❌ Rejected - no compatible nodes |

System packs can **only** run on trusted nodes. If no trusted nodes are available with sufficient resources, system pods will remain pending.

### Trust Model Benefits

1. **Privilege Separation** - System workloads isolated to admin-controlled infrastructure
2. **Defense in Depth** - Multiple layers of access control (RBAC + trust)
3. **Transparent Policy** - Trust derived from registration, not runtime checks
4. **Resource Protection** - User nodes protected from privileged workloads

### Checking Trust Status

```bash
# View node trust status
stark node list
# NAME          RUNTIME  STATUS  TRUSTED  PODS
# admin-node    node     online  true     2/10
# user-node     node     online  false    1/10

# View pack namespace
stark pack list
# NAME            VERSION  RUNTIME  NAMESPACE
# my-pack         1.0.0    node     user
# cluster-monitor 1.0.0    node     system
```

## Transport Security

### HTTPS

All HTTP communication uses TLS:

```bash
# Server runs on HTTPS
https://localhost:443

# Self-signed certificates in development
curl -k https://localhost/health
```

### WebSocket Security

Node connections use WSS (WebSocket Secure):

```bash
stark node agent start --url wss://localhost/ws
```

### Certificate Configuration

**Development (auto-generated):**
```bash
# Certificates auto-generated if not provided
pnpm dev:server
```

**Production:**
```bash
export SSL_CERT=/path/to/cert.pem
export SSL_KEY=/path/to/key.pem
```

## Database Security

### Supabase Row Level Security (RLS)

Database tables use RLS policies:
- Users can only access their own resources
- Admin bypasses for administrative access
- Node role has limited access to assigned pods

### Secure Connection

```bash
# Environment variables for production
export SUPABASE_URL=https://your-project.supabase.co
export SUPABASE_ANON_KEY=your-anon-key
```

## Node Security

### Node Registration

Control whether nodes can self-register:

```bash
# Enable auto-registration (less secure)
stark server-config set --enable-registration

# Disable auto-registration (more secure)
stark server-config set --disable-registration
```

When disabled, nodes must authenticate with valid credentials.

### Node Authentication Options

```bash
# Option 1: Pre-shared token
stark node agent start --token <auth-token>

# Option 2: User credentials
stark node agent start --email user@example.com --password mypassword
```

### Node Isolation

Nodes only receive:
- Pods assigned to them
- Pack content for those pods
- No access to other nodes' data

## Security Best Practices

### Credential Management

| Practice | Description |
|----------|-------------|
| Secure storage | Credentials stored with mode 0700 |
| No password in CLI | Prompt for passwords, don't pass as arguments |
| Environment variables | Use env vars for sensitive values |
| Token rotation | Tokens auto-refresh |

### Production Service

```bash
# Use real SSL certificates
export SSL_CERT=/etc/ssl/certs/stark.crt
export SSL_KEY=/etc/ssl/private/stark.key

# Use production Supabase
export SUPABASE_URL=https://your-project.supabase.co
export SUPABASE_ANON_KEY=<your-anon-key>

# Disable dev features
export NODE_ENV=production

# Restrict CORS
export CORS_ORIGINS=https://your-domain.com
```

### Network Security

| Recommendation | Description |
|----------------|-------------|
| Firewall | Restrict access to orchestrator ports |
| VPN | Use VPN for node connections |
| Load balancer | Terminate SSL at load balancer |
| Rate limiting | Prevent brute-force attacks |

<!-- TODO: Document rate limiting configuration -->

## TODO: Additional Security Features

<!-- TODO: Document rate limiting configuration -->
<!-- TODO: Add multi-factor authentication -->
<!-- TODO: Document audit logging for compliance -->
<!-- TODO: Add network policy support -->
<!-- TODO: Document pack signing and verification -->

## Secrets Management

Stark Orchestrator provides a built-in secrets management system for securely storing and injecting sensitive data into pods.

### Encryption at Rest

All secret data is encrypted using **AES-256-GCM** before storage:

| Property | Value |
|----------|-------|
| Algorithm | AES-256-GCM |
| Key derivation | SHA-256 of `STARK_MASTER_KEY` |
| IV | Random 12-byte nonce per encryption |
| Auth tag | 16-byte GCM authentication tag |
| Fallback | Ephemeral random key (dev only) |

```bash
# Set the master encryption key (required for production)
export STARK_MASTER_KEY="your-256-bit-secret-key"
```

### Secret Types

| Type | Required Keys | Use Case |
|------|---------------|----------|
| `opaque` | Any key-value pairs | Generic secrets (passwords, API keys, tokens) |
| `tls` | `tls.crt`, `tls.key` | TLS certificates and private keys |
| `docker-registry` | `server`, `username`, `password` | Container registry authentication |

### Injection Modes

Secrets are injected into pods at creation time via two modes:

**Environment Variables (`env`):**
- Keys become environment variables
- Optional prefix (e.g., `DB_` → `DB_USERNAME`, `DB_PASSWORD`)
- Optional key mapping for custom variable names

**Volume Mounts (`volume`):**
- Keys written as files in a mount path
- Optional file mapping for custom filenames
- Mount path conflict detection across secrets

### Security Guarantees

| Guarantee | Description |
|-----------|-------------|
| Never logged | Secret values are excluded from all logs |
| Never echoed | CLI never displays secret data |
| Memory wiping | Decrypted material is wiped after pod injection |
| Namespace scoping | Secrets are isolated by namespace |
| Validation | Type-specific key requirements enforced at creation |
| Mount conflicts | Overlapping volume mount paths are rejected |

### Best Practices

| Practice | Description |
|----------|-------------|
| Set `STARK_MASTER_KEY` | Always set in production; ephemeral keys lose data on restart |
| Use namespaces | Isolate secrets per environment (dev/staging/prod) |
| Prefer `env` mode | Simpler and more portable than volume mounts |
| Rotate secrets | Use `stark secret update` to rotate without downtime |
| Least privilege | Only attach secrets that a service actually needs |

## Related Topics

- [Installation](Installation) - Setting up securely
- [CLI Reference](CLI-Reference) - Authentication commands
- [API Reference](API-Reference) - API authentication
