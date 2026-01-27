# CLI Commands

Complete CLI command reference.

---

## Global Options

```bash
-v, --verbose    # Set log level to debug
-q, --quiet      # Set log level to error
--version        # Show version
--help           # Show help
```

## Commands

### `init`

Initialize aistack project.

```bash
npx @blackms/aistack init
npx @blackms/aistack init --path ./myproject
```

### `agent`

Agent management commands.

```bash
# Spawn
npx @blackms/aistack agent spawn -t coder -n my-coder

# List
npx @blackms/aistack agent list

# Stop
npx @blackms/aistack agent stop -i <id>
npx @blackms/aistack agent stop -n <name>

# Status
npx @blackms/aistack agent status -i <id>

# Types
npx @blackms/aistack agent types

# Run (spawn + execute)
npx @blackms/aistack agent run -t coder -p "Write a function"

# Execute (existing agent)
npx @blackms/aistack agent exec -i <id> -p "Refactor this"
```

### `memory`

Memory operations.

```bash
# Store
npx @blackms/aistack memory store -k "key" -c "content" -n "namespace"

# Search
npx @blackms/aistack memory search -q "query" -n "namespace" -l 10
```

### `mcp`

MCP server commands.

```bash
# Start server
npx @blackms/aistack mcp start
npx @blackms/aistack mcp start --verbose
```

### `web`

Web dashboard commands.

```bash
# Start web server
npx @blackms/aistack web start
npx @blackms/aistack web start --port 3001
```

### `plugin`

Plugin management.

```bash
# Add plugin
npx @blackms/aistack plugin add ./my-plugin

# List plugins
npx @blackms/aistack plugin list

# Remove plugin
npx @blackms/aistack plugin remove my-plugin
```

### `workflow`

Workflow commands.

```bash
# Run workflow
npx @blackms/aistack workflow run doc-sync
npx @blackms/aistack workflow run doc-sync --docs ./docs --src ./src
```

### `status`

Show system status.

```bash
npx @blackms/aistack status
```

---

**Related:**
- [Quick Start Tutorial](../Getting-Started/Quick-Start-Tutorial)
- [Configuration Guide](../Getting-Started/Configuration-Guide)
