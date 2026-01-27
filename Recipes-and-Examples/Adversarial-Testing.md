# Adversarial Testing

Step-by-step guide for security-focused code testing.

---

## When to Use

- Security-critical code
- Authentication/authorization
- Payment processing
- API endpoints
- Data validation

## Workflow

### 1. Start Review Loop

```javascript
{
  "tool": "review_loop_start",
  "arguments": {
    "code": "function authenticateUser(...) { ... }",
    "maxIterations": 3
  }
}
```

### 2. Monitor Progress

```javascript
{
  "tool": "review_loop_status",
  "arguments": {
    "loopId": "loop-id"
  }
}
```

### 3. Get Issues

```javascript
{
  "tool": "review_loop_issues",
  "arguments": {
    "loopId": "loop-id"
  }
}
```

### 4. Get Final Code

```javascript
{
  "tool": "review_loop_get_code",
  "arguments": {
    "loopId": "loop-id"
  }
}
```

## Example

```
Input: Basic authentication function
Iteration 1: Adversarial finds SQL injection
Iteration 2: Coder fixes, Adversarial finds timing attack
Iteration 3: Coder fixes, Adversarial approves
Result: Hardened authentication function
```

---

**Related:**
- [Adversarial Agent](../Agent-Guides/Adversarial-Agent)
- [Review Loop Tools](../MCP-Tools-Reference/Review-Loop-Tools)
- [Security Model](../Reference/Security-Model)
