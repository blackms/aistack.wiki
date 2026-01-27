# Review Loop Tools

6 MCP tools for adversarial review loops.

---

## Tools

### review_loop_start

Start adversarial review loop (coder ↔ adversarial).

**Input:**
```json
{
  "code": "function to review",
  "maxIterations": 3,
  "sessionId": "session-id"
}
```

**Output:**
```json
{
  "success": true,
  "loop": {
    "id": "loop-id",
    "status": "approved",
    "iteration": 2,
    "finalVerdict": "APPROVED"
  },
  "finalCode": "...",
  "message": "Code approved after 2 iteration(s)"
}
```

---

### review_loop_status

Get current status of review loop.

**Input:**
```json
{
  "loopId": "loop-id"
}
```

---

### review_loop_abort

Stop a running review loop.

**Input:**
```json
{
  "loopId": "loop-id"
}
```

---

### review_loop_issues

Get detailed issues from all reviews.

**Input:**
```json
{
  "loopId": "loop-id"
}
```

**Output:**
```json
{
  "reviews": [
    {
      "iteration": 1,
      "verdict": "NEEDS_CHANGES",
      "issueCount": 2,
      "issues": [...]
    }
  ]
}
```

---

### review_loop_list

List all active review loops.

**Output:**
```json
{
  "count": 2,
  "loops": [...]
}
```

---

### review_loop_get_code

Get current code from loop.

**Input:**
```json
{
  "loopId": "loop-id"
}
```

---

**Related:**
- [Tools Overview](Tools-Overview)
- [Adversarial Agent](../Agent-Guides/Adversarial-Agent)
- [Adversarial Testing](../Recipes-and-Examples/Adversarial-Testing)
