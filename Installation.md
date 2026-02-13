# Installation

This guide covers installing and setting up Stark Orchestrator for development and production use.

## Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Node.js | 20+ | Runtime environment |

> pnpm 9+ and Docker are only needed for [development from source](#development-installation).

## Quick Install

Install globally from npm:

```bash
npm i -g stark-os
```

This gives you the `stark` CLI and the server out of the box. Skip to [Verify Installation](#6-verify-installation) to confirm it's working.

## Development Installation

> Use this path if you want to contribute or work on the source code.

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/stark-orchestrator.git
cd stark-orchestrator
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Build All Packages

```bash
pnpm build
```

### 4. Start Local Database

Stark uses Supabase for database and authentication. Start the local instance:

```bash
# Start Supabase (database, auth, storage)
pnpm db:start

# Apply database migrations
pnpm db:migrate
```

### 5. Start the Development Server

```bash
pnpm dev:server
```

The server will start at `https://localhost:443`.

### 6. Verify Installation

```bash
# Health check (use -k for self-signed certificates in development)
curl -k https://localhost/health
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2026-01-10T12:00:00.000Z",
  "version": "0.0.1"
}
```

## Production Installation

### Set Environment Variables

```bash
export SUPABASE_URL=https://your-project.supabase.co
export SUPABASE_ANON_KEY=your-anon-key
export NODE_ENV=production
```

### Start the Server

```bash
stark server start
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `443` | HTTPS server port |
| `HOST` | `0.0.0.0` | Server bind address |
| `NODE_ENV` | `development` | Environment mode |
| `CORS_ORIGINS` | `https://localhost:*` | Allowed CORS origins |
| `SSL_CERT` | - | Path to SSL certificate (auto-generated if not set) |
| `SSL_KEY` | - | Path to SSL private key (auto-generated if not set) |
| `SUPABASE_URL` | - | Supabase project URL |
| `SUPABASE_ANON_KEY` | - | Supabase anonymous key |
| `LOG_LEVEL` | `info` | Logging level (debug, info, warn, error) |

## CLI Configuration

The CLI stores its configuration in `~/.stark/`:
- Windows: `C:\Users\<username>\.stark\`
- Linux/macOS: `/home/<username>/.stark/`

### Configuration File

Create `~/.stark/config.json` to customize CLI behavior:

```json
{
  "apiUrl": "https://127.0.0.1:443",
  "supabaseUrl": "http://127.0.0.1:54321",
  "supabaseAnonKey": "your-supabase-anon-key",
  "defaultNamespace": "default",
  "defaultOutputFormat": "table"
}
```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `apiUrl` | Stark orchestrator API URL | `https://127.0.0.1:443` |
| `supabaseUrl` | Supabase instance URL | `http://127.0.0.1:54321` |
| `supabaseAnonKey` | Supabase anonymous key | Local dev key |
| `defaultNamespace` | Default namespace for commands | `default` |
| `defaultOutputFormat` | Output format: `json`, `table`, or `plain` | `table` |

### Production Configuration Example

```json
{
  "apiUrl": "https://your-orchestrator.example.com",
  "supabaseUrl": "https://your-project.supabase.co",
  "supabaseAnonKey": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "defaultNamespace": "production",
  "defaultOutputFormat": "json"
}
```

## Database Management

```bash
# Start local Supabase
pnpm db:start

# Stop Supabase
pnpm db:stop

# Reset database (apply migrations from scratch)
pnpm db:reset

# Apply new migrations
pnpm db:migrate
```

## Initial Setup

After installation, create the first admin account:

```bash
stark auth setup
```

This will prompt for an email, password, and optional display name. The first user is automatically granted the admin role.

## Next Steps

- [Quick Start](Quick-Start) - Deploy your first pack
- [CLI Reference](CLI-Reference) - Learn the CLI commands
- [Mental Model](Mental-Model) - Understand Stark's architecture
