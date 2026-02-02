# Contributing Guide

Thank you for your interest in contributing to Stark Orchestrator! This guide will help you get started.

## Getting Started

### Prerequisites

- Node.js 20+
- pnpm 9+
- Docker (for local Supabase)
- Git

### Setting Up the Development Environment

1. **Fork the repository** on GitHub

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/stark-orchestrator.git
   cd stark-orchestrator
   ```

3. **Install dependencies**
   ```bash
   pnpm install
   ```

4. **Start local database**
   ```bash
   pnpm db:start
   pnpm db:migrate
   ```

5. **Build all packages**
   ```bash
   pnpm build
   ```

6. **Run tests** to verify setup
   ```bash
   pnpm test
   ```

## Development Workflow

### Branch Naming

Use descriptive branch names:
- `feature/add-pod-affinity`
- `fix/heartbeat-timeout`
- `docs/update-cli-reference`
- `refactor/scheduler-cleanup`

### Making Changes

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```

2. Make your changes

3. Run tests and linting:
   ```bash
   pnpm test
   pnpm lint
   pnpm typecheck
   ```

4. Commit with a descriptive message

5. Push and create a Pull Request

### Commit Messages

We prefer [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add node affinity scheduling
fix: handle WebSocket reconnection
docs: update CLI reference
test: add integration tests for rollback
refactor: simplify scheduler logic
chore: update dependencies
```

## Code Standards

### TypeScript

- **Strict mode enabled** - no `any` types unless absolutely necessary
- **Explicit types** - prefer explicit type annotations
- **ESLint** - follow the project's ESLint configuration

### Testing

- **Vitest** for all tests
- **80% coverage target** for new code
- **Unit tests** for utilities and pure functions
- **Integration tests** for API endpoints and database operations

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test:coverage

# Run tests in watch mode
pnpm test:watch
```

### Formatting

```bash
# Format code
pnpm format

# Check formatting
pnpm lint
```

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
│   └── migrations/      # Database migrations
├── tests/
│   └── integration/     # Integration tests
└── docs/
    └── wiki/            # Documentation
```

### Package Guidelines

| Package | Purpose | Dependencies |
|---------|---------|--------------|
| `core` | Pure business logic | Only `shared` |
| `shared` | Types and utilities | None (leaf package) |
| `server` | HTTP/WS server | `core`, `shared` |
| `cli` | Command-line | `shared` |
| `*-runtime` | Runtime adapters | `core`, `shared` |

## Adding Features

### 1. Start with Types

Add types to `packages/shared/src/types/`:

```typescript
// packages/shared/src/types/my-feature.ts
export interface MyFeature {
  id: string;
  name: string;
}
```

### 2. Add Core Logic

Implement business logic in `packages/core/src/`:

```typescript
// packages/core/src/services/my-feature.ts
import { MyFeature } from '@stark-o/shared';

export function processFeature(feature: MyFeature): void {
  // Implementation
}
```

### 3. Add API Endpoints

Add routes in `packages/server/src/api/`:

### 4. Add CLI Commands

Add commands in `packages/cli/src/commands/`:

### 5. Add Tests

Add tests alongside your code or in `tests/`:

```typescript
// packages/core/tests/unit/my-feature.test.ts
import { describe, it, expect } from 'vitest';
import { processFeature } from '../../src/services/my-feature';

describe('processFeature', () => {
  it('should process correctly', () => {
    expect(processFeature({})).toBeDefined();
  });
});
```

### 6. Update Documentation

Add or update wiki pages in `docs/wiki/`.

## Database Changes

### Adding Migrations

Create a new migration file:

```bash
# supabase/migrations/XXX_your_migration.sql
```

Number migrations sequentially.

### Migration Guidelines

- **Backward compatible** when possible
- **Test locally** before committing
- **Document changes** in migration file comments

```sql
-- supabase/migrations/020_add_feature.sql
-- Description: Add support for X feature
-- Author: your-name

ALTER TABLE pods ADD COLUMN new_field TEXT;
```

## Pull Request Process

1. **Create PR** against `main` branch
2. **Fill out PR template** completely
3. **Ensure CI passes** (tests, lint, typecheck)
4. **Request review** from maintainers
5. **Address feedback** promptly
6. **Squash and merge** when approved

### PR Checklist

- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Lint and type checks pass
- [ ] Conventional commit format
- [ ] No breaking changes (or documented in PR)

## Reporting Issues

### Bug Reports

Include:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Environment (OS, Node version, etc.)
- Relevant logs

### Feature Requests

Include:
- Use case description
- Proposed solution
- Alternatives considered

## Getting Help

- **GitHub Discussions** - Questions and ideas
- **GitHub Issues** - Bugs and feature requests

## TODO: Expand Contributing Guide

<!-- TODO: Add PR template -->
<!-- TODO: Document CI/CD pipeline -->
<!-- TODO: Add code review guidelines -->
<!-- TODO: Document release process -->
<!-- TODO: Add contributor recognition -->

## Related Topics

- [Code of Conduct](Code-of-Conduct)
- [Installation](Installation)
- [Home](Home)
