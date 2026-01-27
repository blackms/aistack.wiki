# DevOps Agent

Manage deployment, CI/CD, containers, and infrastructure

---

## Purpose

Manage deployment, CI/CD, containers, and infrastructure

## Capabilities

ci-cd-setup, containerization, kubernetes-deployment, infrastructure-automation, monitoring-setup, security-hardening

## When to Use

Docker containerization, Kubernetes deployment, CI/CD pipeline setup

## Examples

### Basic Usage

```
Spawn a devops agent to help with manage deployment, ci/cd, containers, and infrastructure
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('devops', {
  name: 'my-devops',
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
