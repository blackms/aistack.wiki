# Adversarial Agent

Aggressively try to break code with attack scenarios

---

## Purpose

Aggressively try to break code with attack scenarios

## Capabilities

adversarial-review, security-audit, edge-case-analysis, break-code

## When to Use

Security-critical code, Authentication systems, Payment processing

## Examples

### Basic Usage

```
Spawn a adversarial agent to help with aggressively try to break code with attack scenarios
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('adversarial', {
  name: 'my-adversarial',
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
