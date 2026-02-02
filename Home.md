# Stark Orchestrator

Welcome to the **Stark Orchestrator** wiki! Stark is an isomorphic JavaScript orchestration platform for deploying and managing software packages ("packs") across Node.js and browser runtimes.

## What is Stark Orchestrator?

Stark Orchestrator enables you to:

- 🚀 **Deploy Isomorphically**: Shared logic works identically in Node.js and browsers
- 📦 **Manage Packs**: Register, version, and deploy software packages
- 🖥️ **Multi-Runtime Support**: Deploy to Node.js servers or browser clients
- 🔄 **Reactive State**: Vue reactivity for automatic state propagation
- 🎯 **Kubernetes-Like Scheduling**: Namespaces, taints/tolerations, affinity rules
- 🔐 **Authentication & RBAC**: Secure access with role-based permissions
- 📡 **Real-Time Updates**: WebSocket connections for live status updates
- 🛡️ **Built-in Rollback**: Version management with instant rollback capability

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Pack** | A bundled software package that can be deployed (private or public visibility) |
| **Node** | A runtime environment (Node.js or browser) that executes packs |
| **Pod** | A running instance of a pack on a specific node |
| **Namespace** | Isolated resource boundary with quotas |
| **Deployment** | A persistent resource that automatically manages pods |

## Technology Stack

- **Language**: TypeScript 5.x (strict mode)
- **Reactivity**: Vue 3 (`@vue/reactivity`)
- **Database**: Supabase (PostgreSQL)
- **Testing**: Vitest
- **Build**: Vite

## Getting Started

1. [Installation](Installation) - Set up your development environment
2. [Quick Start](Quick-Start) - Deploy your first pack in minutes
3. [Mental Model](Mental-Model) - Understand how Stark thinks

## Project Structure

```
stark-orchestrator/
├── packages/
│   ├── core/            # Isomorphic reactive core
│   ├── shared/          # Shared types, validation, utilities
│   ├── server/          # REST API & WebSocket server
│   ├── cli/             # Command-line interface
│   ├── node-runtime/    # Node.js runtime adapter
│   └── browser-runtime/ # Browser runtime adapter
├── supabase/
│   └── migrations/      # Database schema migrations
├── tests/
│   ├── integration/     # Integration tests
│   └── e2e/            # End-to-end tests
└── docs/
    └── architecture.md  # Architecture documentation
```

## Need Help?

- Check the [Glossary](Glossary) for terminology
- Browse the [CLI Reference](CLI-Reference) for command documentation
- Read the [API Reference](API-Reference) for REST and WebSocket APIs
