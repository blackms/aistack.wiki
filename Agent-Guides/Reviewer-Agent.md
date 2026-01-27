# Reviewer Agent

Review code for quality, security, and best practices

---

## Purpose

Review code for quality, security, and best practices

## Capabilities

code-review, security-review, performance-review, best-practices, feedback

## When to Use

Pre-commit reviews, Pull request reviews, Code quality audits

## Examples

### Basic Usage

```
Spawn a reviewer agent to help with review code for quality, security, and best practices
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('reviewer', {
  name: 'my-reviewer',
  sessionId: session.id
});
```

## Best Practices

- Provide clear, specific requirements
- Give context about the work
- Use sessions for related tasks
- Combine with other agents for complete workflows

## Common Workflows

See [Agent Overview](Agent-Overview) for common agent combination patterns.

## Related

- [Agent Overview](Agent-Overview)
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [Agent Tools](../MCP-Tools-Reference/Agent-Tools)
