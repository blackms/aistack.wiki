# Task Tools

5 MCP tools for task coordination.

---

## Tools

### task_create

Create a new task for an agent type.

**Input:**
```json
{
  "agentType": "coder",
  "input": "Implement JWT validation",
  "sessionId": "session-id"
}
```

---

### task_assign

Assign task to specific agent.

**Input:**
```json
{
  "taskId": "task-id",
  "agentId": "agent-id"
}
```

---

### task_complete

Mark task as completed.

**Input:**
```json
{
  "taskId": "task-id",
  "output": "Implementation completed"
}
```

---

### task_list

List tasks with filters.

**Input:**
```json
{
  "sessionId": "session-id",
  "status": "pending"
}
```

---

### task_get

Get task details.

**Input:**
```json
{
  "taskId": "task-id"
}
```

---

**Related:**
- [Tools Overview](Tools-Overview)
- [Task Coordination](../Core-Concepts/Task-Coordination)
