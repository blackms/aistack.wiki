# Multi-Agent Collaboration

Patterns for coordinating multiple agents effectively.

---

## Patterns

### Sequential Chain
```
Architect → Coder → Tester → Reviewer
```

### Parallel Execution
```
Coder (Frontend) + Coder (Backend) + Documentation
```

### Iterative Refinement
```
Coder ↔ Adversarial (until approved)
```

### Hierarchical
```
Coordinator
  ├─ Architect
  ├─ Coder
  ├─ Tester
  └─ Reviewer
```

## Implementation

### Using Coordinator

```javascript
const coordinator = spawnAgent('coordinator', {
  name: 'feature-coordinator'
});

// Coordinator decomposes and assigns tasks
```

### Manual Coordination

```javascript
const session = await memory.createSession({ feature: 'user-auth' });

// Spawn agents
const architect = spawnAgent('architect', { sessionId: session.id });
const coder = spawnAgent('coder', { sessionId: session.id });
const tester = spawnAgent('tester', { sessionId: session.id });

// Coordinate via message bus
import { getMessageBus } from '@blackms/aistack';
const bus = getMessageBus();

bus.send(architect.id, coder.id, 'design:complete', { design: {...} });
```

---

**Related:**
- [Coordinator Agent](../Agent-Guides/Coordinator-Agent)
- [Task Coordination](../Core-Concepts/Task-Coordination)
