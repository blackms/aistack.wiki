# Custom Agent Types

Create specialized agent types for your workflows.

---

## Registering Custom Agents

```typescript
import { registerAgent } from '@blackms/aistack';

registerAgent({
  type: 'my-custom-agent',
  name: 'My Custom Agent',
  description: 'Specialized agent for X',
  systemPrompt: `You are a specialized agent that...

Key responsibilities:
- Responsibility 1
- Responsibility 2

Approach:
1. Step 1
2. Step 2`,
  capabilities: [
    'custom-capability-1',
    'custom-capability-2'
  ]
});
```

## Using Custom Agents

```javascript
// Spawn custom agent
const agent = spawnAgent('my-custom-agent', {
  name: 'my-instance'
});

// Use like any other agent
const task = await memory.createTask('my-custom-agent', 'Do custom work');
await memory.assignTask(task.id, agent.id);
```

## Examples

### Domain-Specific Agent

```typescript
registerAgent({
  type: 'financial-analyst',
  name: 'Financial Analyst',
  description: 'Analyze financial data and reports',
  systemPrompt: `You are a financial analyst specializing in...`,
  capabilities: ['financial-analysis', 'report-generation']
});
```

### Integration Agent

```typescript
registerAgent({
  type: 'slack-bot',
  name: 'Slack Integration Agent',
  description: 'Manage Slack interactions',
  systemPrompt: `You are a Slack bot that...`,
  capabilities: ['slack-messages', 'slack-commands']
});
```

---

**Related:**
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [Plugin Development](Plugin-Development)
