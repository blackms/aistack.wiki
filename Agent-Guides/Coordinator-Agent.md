# Coordinator Agent

Orchestrate multi-agent tasks and manage workflows

---

## Purpose

Orchestrate multi-agent tasks and manage workflows

## Capabilities

task-decomposition, agent-coordination, progress-tracking, result-synthesis, workflow-management

## When to Use

Complex features, End-to-end workflows, Multi-component systems

## Examples

### Basic Usage

```
Spawn a coordinator agent to help with orchestrate multi-agent tasks and manage workflows
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('coordinator', {
  name: 'my-coordinator',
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
