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
| Deployment | User who created it |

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

#### Deployment Rules

| Pack Visibility | Deployable To |
|-----------------|---------------|
| Private | Owner's nodes or admin nodes |
| Public | Any user's nodes |

This ensures users can't run arbitrary code on each other's nodes.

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

### Production Deployment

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

<!-- TODO: Document API key authentication -->
<!-- TODO: Add multi-factor authentication -->
<!-- TODO: Document secrets management for packs -->
<!-- TODO: Add network policy support -->
<!-- TODO: Document audit logging for compliance -->
<!-- TODO: Add pack signing and verification -->

## Related Topics

- [Installation](Installation) - Setting up securely
- [CLI Reference](CLI-Reference) - Authentication commands
- [API Reference](API-Reference) - API authentication
