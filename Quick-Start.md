# Quick Start

Get up and running with Stark Orchestrator in just a few minutes. This guide walks you through deploying your first pack.

## Prerequisites

Make sure you've completed the [Installation](Installation) guide and have:
- Stark Orchestrator running locally
- The CLI built and ready

## Step 1: Create an Admin Account

If this is a fresh installation, create the initial admin user:

```bash
node packages/cli/dist/index.js auth setup
```

Follow the prompts to enter your email, password, and display name.

## Step 2: Login

```bash
node packages/cli/dist/index.js auth login --email your@email.com
```

Verify your login:

```bash
node packages/cli/dist/index.js auth whoami
```

## Step 3: Enable Node Registration (Optional)

For easier node setup, enable automatic registration:

```bash
node packages/cli/dist/index.js server-config set --enable-registration
```

## Step 4: Start a Node Agent

Open a new terminal and start a node agent:

```bash
node packages/cli/dist/index.js node agent start \
  --url wss://localhost/ws \
  --name my-first-node
```

The node will connect to the orchestrator and register itself.

## Step 5: Bundle a Pack

Create a simple JavaScript file to bundle as a pack:

```javascript
// hello-world.js
console.log('Hello from Stark Orchestrator!');
```

Bundle it:

```bash
node packages/cli/dist/index.js pack bundle ./hello-world.js --out ./hello-bundle.js
```

## Step 6: Register the Pack

```bash
node packages/cli/dist/index.js pack register ./hello-bundle.js \
  --name hello-world \
  --ver 1.0.0 \
  --runtime node
```

Verify the pack is registered:

```bash
node packages/cli/dist/index.js pack list
```

## Step 7: Create a Pod

Deploy the pack to your node:

```bash
node packages/cli/dist/index.js pod create --pack hello-world --node my-first-node
```

## Step 8: Check Pod Status

```bash
node packages/cli/dist/index.js pod list
```

You should see your pod running!

## What Just Happened?

1. **Node Registration**: The node agent connected via WebSocket and registered with the orchestrator
2. **Pack Registration**: Your code was bundled and stored as a versioned pack
3. **Pod Creation**: The orchestrator scheduled the pack to run on your node
4. **Execution**: The node agent received the pod assignment and executed the pack

## Next Steps

Now that you have a basic deployment working:

- [Packs vs Pods](Packs-vs-Pods) - Understand the deployment model
- [CLI Reference](CLI-Reference) - Explore all available commands
- [Tutorial: Writing a Pack](Tutorial-Writing-a-Pack) - Create more complex packs
- [Scheduling Policies](Scheduling-Policies) - Learn about advanced scheduling

## Example: Create a Deployment

For production workloads, use deployments for auto-healing and scaling:

```bash
# Create a deployment with 3 replicas
node packages/cli/dist/index.js deployment create my-deployment \
  --pack hello-world \
  --replicas 3
```

Check deployment status:

```bash
node packages/cli/dist/index.js deployment status my-deployment
```

## Troubleshooting

### Node won't connect

- Ensure the server is running (`pnpm dev:server`)
- Check that you're using the correct WebSocket URL (`wss://localhost/ws`)
- Use the `-k` flag to accept self-signed certificates in development

### Pack bundle fails

- Make sure you have the correct path to your source file
- Check that the source file is valid JavaScript/TypeScript

### Pod stays in Pending state

- Verify the node is online: `node packages/cli/dist/index.js node list`
- Check that the node has sufficient resources
- Review pod scheduling constraints vs node labels
