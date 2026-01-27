# Tester Agent

Write and run tests to ensure code quality

---

## Purpose

Write and run tests to ensure code quality

## Capabilities

write-tests, run-tests, identify-edge-cases, coverage-analysis, test-debugging

## When to Use

Creating test suites, Improving coverage, Testing edge cases

## Examples

### Basic Usage

```
Spawn a tester agent to help with write and run tests to ensure code quality
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('tester', {
  name: 'my-tester',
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
