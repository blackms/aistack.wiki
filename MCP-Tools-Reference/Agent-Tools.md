# Agent Tools

6 MCP tools for agent lifecycle management.

---

## Tools

### agent_spawn

Create a new agent instance.

**Input:**
```json
{
  "type": "coder",
  "name": "my-coder",
  "sessionId": "optional-session-id",
  "metadata": {}
}
```

**Output:**
```json
{
  "success": true,
  "agent": {
    "id": "uuid",
    "type": "coder",
    "name": "my-coder",
    "status": "idle"
  }
}
```

---

### agent_list

List all active agents.

**Input:**
```json
{
  "sessionId": "optional-filter"
}
```

**Output:**
```json
{
  "agents": [...],
  "count": 3
}
```

---

### agent_stop

Stop a running agent.

**Input:**
```json
{
  "id": "agent-id"
}
```

---

### agent_status

Get agent details and capabilities.

**Input:**
```json
{
  "id": "agent-id"
}
```

**Output:**
```json
{
  "agent": {...},
  "capabilities": ["write-code", "edit-code"],
  "systemPrompt": "..."
}
```

---

### agent_types

List all available agent types.

**Output:**
```json
{
  "types": [
    {
      "type": "coder",
      "name": "Coder Agent",
      "description": "...",
      "capabilities": [...]
    }
  ]
}
```

---

### agent_update_status

Update agent status.

**Input:**
```json
{
  "id": "agent-id",
  "status": "running"
}
```

---

**Related:**
- [Tools Overview](Tools-Overview)
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [Agent Guides](../Agent-Guides/Agent-Overview)
