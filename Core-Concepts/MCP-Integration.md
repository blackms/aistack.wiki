# MCP Integration

Guide to Model Context Protocol (MCP) integration between aistack and Claude Code.

---

## What is MCP?

**Model Context Protocol (MCP)** is a protocol that enables AI assistants like Claude to:

- Access external tools and data sources
- Execute operations in connected systems
- Maintain context across interactions
- Integrate with development environments

aistack provides an MCP server that exposes **36 tools** for agent orchestration.

---

## Architecture

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant MCP as MCP Server<br/>(aistack)
    participant Core as Core Services
    participant DB as SQLite

    CC->>MCP: MCP Request (stdio)
    MCP->>MCP: Parse & validate
    MCP->>Core: Execute tool
    Core->>DB: Read/write data
    DB-->>Core: Results
    Core-->>MCP: Tool result
    MCP-->>CC: MCP Response (stdio)
```

**Transport:** stdio (standard input/output)

**Format:** JSON-RPC 2.0

---

## Setup

### 1. Install aistack

```bash
npm install @blackms/aistack
```

### 2. Initialize Configuration

```bash
npx @blackms/aistack init
```

Creates `aistack.config.json`:

```json
{
  "version": "1.0.0",
  "providers": {
    "default": "anthropic",
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "memory": {
    "path": "./data/aistack.db"
  }
}
```

### 3. Add to Claude Code

```bash
claude mcp add aistack -- npx @blackms/aistack mcp start
```

This adds aistack to Claude Code's MCP configuration:

```json
{
  "mcpServers": {
    "aistack": {
      "command": "npx",
      "args": ["@blackms/aistack", "mcp", "start"],
      "cwd": "/path/to/your/project"
    }
  }
}
```

### 4. Verify Integration

In Claude Code:

```
List all available MCP tools from aistack
```

Claude should list all 36 tools.

---

## Available Tools

### 36 MCP Tools (7 Categories)

| Category | Tools | Purpose |
|----------|-------|---------|
| **Agent Tools** | 6 | Spawn, list, stop, status, types, update agents |
| **Memory Tools** | 5 | Store, search, get, list, delete memory |
| **Task Tools** | 5 | Create, assign, complete, list, get tasks |
| **Session Tools** | 4 | Start, end, status, list sessions |
| **System Tools** | 3 | System status, health, config |
| **GitHub Tools** | 7 | Issues, PRs, repo info |
| **Review Loop Tools** | 6 | Adversarial review loops |

See [Tools Overview](../MCP-Tools-Reference/Tools-Overview) for complete list.

---

## Using MCP Tools

### Basic Pattern

In Claude Code, describe what you want in natural language:

```
Spawn a coder agent named "my-coder" to implement JWT validation
```

Claude Code automatically:
1. Selects appropriate MCP tool (`agent_spawn`)
2. Constructs arguments
3. Calls aistack MCP server
4. Receives and interprets response

### Direct Tool Usage

You can also request specific tools:

```
Use agent_spawn to create a researcher agent
```

Or with explicit parameters:

```
Call agent_spawn with:
- type: "tester"
- name: "integration-tester"
- metadata: { "project": "auth" }
```

---

## Tool Examples

### Agent Management

```
# Spawn agent
"Spawn a coder agent named auth-coder"

# List agents
"Show me all active agents"

# Stop agent
"Stop the agent named auth-coder"

# Agent status
"What's the status of auth-coder?"

# Available types
"What agent types are available?"
```

### Memory Operations

```
# Store
"Store in memory: Use bcrypt for password hashing"

# Search
"Search memory for authentication patterns"

# Get specific entry
"Get memory entry with key pattern:hashing"

# List all
"List all memory entries in the security namespace"

# Delete
"Delete memory entry pattern:old-approach"
```

### Task Coordination

```
# Create task
"Create a task for the coder agent to implement login endpoint"

# Assign task
"Assign task {task-id} to agent {agent-id}"

# Complete task
"Mark task {task-id} as completed with output: Implementation finished"

# List tasks
"Show all pending tasks"

# Get task details
"Get details for task {task-id}"
```

### Session Management

```
# Start session
"Start a new session for the authentication feature"

# End session
"End session {session-id}"

# Get status
"What's the status of session {session-id}?"

# List active
"Show all active sessions"
```

### System Monitoring

```
# System status
"Show system status"

# Health check
"Check system health"

# Configuration
"Show current configuration"
```

### GitHub Integration

```
# Create issue
"Create a GitHub issue titled 'Add JWT support' in repo owner/repo"

# List issues
"List open issues in owner/repo"

# Get issue
"Get details for issue #42 in owner/repo"

# Create PR
"Create a pull request from feature-branch to main"

# Get repo info
"Get repository information for owner/repo"
```

### Adversarial Review

```
# Start review loop
"Start an adversarial review loop for this authentication function"

# Get loop status
"What's the status of review loop {loop-id}?"

# Get issues found
"Show me all issues found in review loop {loop-id}"

# Get current code
"Get the current code from review loop {loop-id}"

# Abort loop
"Stop review loop {loop-id}"
```

---

## MCP Protocol Details

### Request Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "agent_spawn",
    "arguments": {
      "type": "coder",
      "name": "my-coder"
    }
  }
}
```

### Response Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"success\":true,\"agent\":{\"id\":\"550e8400-...\",\"type\":\"coder\",\"name\":\"my-coder\",\"status\":\"idle\"}}"
      }
    ]
  }
}
```

### Error Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32603,
    "message": "Invalid agent type: invalid-type"
  }
}
```

---

## Configuration

### MCP Server Options

In `aistack.config.json`:

```json
{
  "mcp": {
    "transport": "stdio",
    "verbose": false,
    "timeout": 30000
  }
}
```

**Options:**
- `transport` - "stdio" (default) or "http" (planned)
- `verbose` - Enable debug logging
- `timeout` - Request timeout in ms

### Environment Variables

```bash
# Debug MCP protocol
export DEBUG="mcp:*"

# Log level
export LOG_LEVEL="debug"

# Custom database path
export AISTACK_DB_PATH="./data/aistack.db"
```

---

## Advanced Usage

### Programmatic MCP Server

```typescript
import { startMCPServer } from '@blackms/aistack';

const server = await startMCPServer(config);

console.log('MCP server started');
console.log('Tool count:', server.getToolCount());
console.log('Tools:', server.getToolNames());
```

### Custom Tools

Add custom tools via plugins:

```typescript
// In plugin
export function initialize(config) {
  registerMCPTool({
    name: 'custom_tool',
    description: 'My custom tool',
    inputSchema: {
      type: 'object',
      properties: {
        param: { type: 'string' }
      }
    },
    handler: async (input) => {
      return { result: 'custom result' };
    }
  });
}
```

See [Plugin Development](../Advanced-Topics/Plugin-Development).

---

## Best Practices

### Natural Language

```
✓ GOOD:
"Spawn a coder agent to implement user authentication"

✗ BAD:
"Execute agent_spawn with parameters type=coder and task=auth"
```

Let Claude Code handle tool selection and parameter construction.

### Error Handling

```
# If tool fails:
"Try that again with a different approach"

# Or check status:
"Check the system status to see if there's an issue"
```

### Context Awareness

```
# Provide context for better results:
"In the user-auth session, spawn a tester agent to test the login endpoint"

# Not:
"Spawn a tester"
```

### Batch Operations

```
# Good: Let Claude coordinate
"Create a complete authentication system with coding, testing, and review"

# Claude will:
# 1. Spawn multiple agents
# 2. Create tasks
# 3. Coordinate execution
# 4. Synthesize results
```

---

## Troubleshooting

### MCP Server Not Starting

**Problem:**
```bash
npx @blackms/aistack mcp start
# Error: Configuration not found
```

**Solution:**
```bash
# Initialize first
npx @blackms/aistack init

# Then start
npx @blackms/aistack mcp start
```

### Tools Not Available in Claude Code

**Problem:** Claude Code doesn't see aistack tools

**Solution:**

1. **Check MCP configuration:**
```bash
cat ~/.claude-code/mcp-config.json
```

2. **Restart Claude Code**

3. **Verify server starts:**
```bash
npx @blackms/aistack mcp start --verbose
```

4. **Check logs for errors**

### Tool Execution Fails

**Problem:** Tool call returns error

**Solution:**

1. **Check parameters:**
```
"Show me the schema for agent_spawn"
```

2. **Verify configuration:**
```
"Check system health"
```

3. **View detailed error:**
```bash
export DEBUG="mcp:*"
npx @blackms/aistack mcp start
```

### Slow Response Times

**Problem:** Tools take long to respond

**Solution:**

1. **Check provider latency:**
```json
{
  "providers": {
    "default": "ollama"  // Use local model
  }
}
```

2. **Increase timeout:**
```json
{
  "mcp": {
    "timeout": 60000  // 60 seconds
  }
}
```

3. **Optimize database:**
```bash
sqlite3 ./data/aistack.db "VACUUM;"
```

---

## Next Steps

- **[Tools Overview](../MCP-Tools-Reference/Tools-Overview)** - Complete tool reference
- **[Understanding Agents](Understanding-Agents)** - Agent fundamentals
- **[Quick Start Tutorial](../Getting-Started/Quick-Start-Tutorial)** - Hands-on guide
- **[Programmatic API](../Advanced-Topics/Programmatic-API)** - TypeScript SDK

---

**Related:**
- [Installation](../Getting-Started/Installation)
- [Configuration Guide](../Getting-Started/Configuration-Guide)
- [All MCP Tools](../MCP-Tools-Reference/Tools-Overview)
