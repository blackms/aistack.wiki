# Session Tools

4 MCP tools for session management.

---

## Tools

### session_start

Create a new session.

**Input:**
```json
{
  "metadata": {
    "project": "user-auth",
    "goal": "Implement authentication"
  }
}
```

**Output:**
```json
{
  "success": true,
  "session": {
    "id": "uuid",
    "status": "active",
    "startedAt": "2026-01-27T..."
  }
}
```

---

### session_end

End an active session.

**Input:**
```json
{
  "sessionId": "session-id"
}
```

---

### session_status

Get session information.

**Input:**
```json
{
  "sessionId": "session-id"
}
```

---

### session_active

List all active sessions.

**Output:**
```json
{
  "sessions": [...],
  "count": 2
}
```

---

**Related:**
- [Tools Overview](Tools-Overview)
- [Sessions and Context](../Core-Concepts/Sessions-and-Context)
