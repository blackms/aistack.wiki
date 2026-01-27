# Documentation Agent

Create comprehensive documentation

---

## Purpose

Create comprehensive documentation

## Capabilities

api-documentation, user-guides, tutorials, code-documentation, architecture-docs, runbooks

## When to Use

API documentation, User guides, Tutorial creation

## Examples

### Basic Usage

```
Spawn a documentation agent to help with create comprehensive documentation
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('documentation', {
  name: 'my-documentation',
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
