# Security-Auditor Agent

Comprehensive security analysis and compliance

---

## Purpose

Comprehensive security analysis and compliance

## Capabilities

vulnerability-scanning, code-security-review, penetration-testing, compliance-checking, dependency-audit, threat-modeling

## When to Use

OWASP compliance, Security audits, Vulnerability scanning

## Examples

### Basic Usage

```
Spawn a security-auditor agent to help with comprehensive security analysis and compliance
```

### In Workflow

```javascript
const session = await memory.createSession({ feature: 'my-feature' });

const agent = spawnAgent('security-auditor', {
  name: 'my-security-auditor',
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
