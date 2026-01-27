# Sessions and Context

Guide to session management and context sharing in aistack.

---

## What is a Session?

A **session** is a logical grouping of related work that provides:

- **Shared context** across multiple agents
- **Resource scoping** for tasks and memory
- **Lifecycle management** for workflows
- **Audit trail** of what was accomplished

---

## Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: session_start()
    Active --> Ended: session_end()
    Active --> Error: error occurs
    Ended --> [*]
    Error --> [*]

    note right of Active: Agents can be spawned<br/>Tasks can be created
    note right of Ended: Context preserved<br/>Resources cleaned up
```

---

## Creating Sessions

### Via MCP

```javascript
{
  "tool": "session_start",
  "arguments": {
    "metadata": {
      "project": "user-authentication",
      "goal": "Implement JWT-based authentication",
      "developer": "alice"
    }
  }
}
```

### Via TypeScript API

```typescript
import { getMemoryManager } from '@blackms/aistack';

const memory = getMemoryManager();

const session = await memory.createSession({
  project: 'user-authentication',
  goal: 'Implement JWT-based authentication',
  developer: 'alice'
});

console.log('Session ID:', session.id);
```

---

## Session Structure

```typescript
interface Session {
  id: string;                      // UUID v4
  status: SessionStatus;           // 'active' | 'ended' | 'error'
  startedAt: Date;                 // When session started
  endedAt?: Date;                  // When session ended
  metadata?: Record<string, any>;  // Custom metadata
}

type SessionStatus = 'active' | 'ended' | 'error';
```

---

## Using Sessions

### Spawn Agents in Session

```javascript
// Spawn multiple agents in same session
const coder = spawnAgent('coder', {
  name: 'auth-coder',
  sessionId: session.id
});

const tester = spawnAgent('tester', {
  name: 'auth-tester',
  sessionId: session.id
});

const reviewer = spawnAgent('reviewer', {
  name: 'auth-reviewer',
  sessionId: session.id
});

// All agents share session context
```

### Create Tasks in Session

```javascript
const task1 = await memory.createTask(
  'coder',
  'Implement JWT generation',
  session.id
);

const task2 = await memory.createTask(
  'tester',
  'Test JWT validation',
  session.id
);

// Tasks associated with session
```

### Store Memory in Session Context

```javascript
// Store findings in session
await memory.store('design:jwt-flow', 'JWT flow diagram...', {
  namespace: `session:${session.id}`,
  metadata: {
    sessionId: session.id,
    phase: 'design'
  }
});

// Retrieve session-specific memory
const results = await memory.search('jwt', {
  namespace: `session:${session.id}`
});
```

---

## Ending Sessions

### Via MCP

```javascript
{
  "tool": "session_end",
  "arguments": {
    "sessionId": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

### Via TypeScript API

```typescript
await memory.endSession(session.id);
```

### What Happens on End

1. Status changes to 'ended'
2. `endedAt` timestamp set
3. Associated agents stopped
4. Resources cleaned up
5. Context preserved in database

---

## Session Management

### Get Session Status

```javascript
// Via MCP
{
  "tool": "session_status",
  "arguments": {
    "sessionId": "550e8400-..."
  }
}

// Via TypeScript API
const sessionInfo = memory.getSession(session.id);

console.log(sessionInfo);
// {
//   id: '550e8400-...',
//   status: 'active',
//   startedAt: Date,
//   metadata: { project: 'user-authentication', ... }
// }
```

### List Active Sessions

```javascript
// Via MCP
{
  "tool": "session_active",
  "arguments": {}
}

// Via TypeScript API
const activeSessions = memory.listSessions({ status: 'active' });

console.log(`${activeSessions.length} active sessions`);
```

### List All Sessions

```typescript
// All sessions
const allSessions = memory.listSessions();

// Filter by status
const endedSessions = memory.listSessions({ status: 'ended' });

// Filter by date
const recentSessions = memory.listSessions({
  startedAfter: new Date(Date.now() - 24 * 60 * 60 * 1000) // Last 24 hours
});
```

---

## Context Sharing

### Between Agents

Agents in the same session can access shared context:

```javascript
// Agent 1 stores findings
const researcher = spawnAgent('researcher', { sessionId: session.id });
// Researcher stores: "Use bcrypt for password hashing"

// Agent 2 retrieves and uses
const coder = spawnAgent('coder', { sessionId: session.id });
// Coder searches session context and implements bcrypt
```

### Via Memory Namespace

```javascript
// Store in session namespace
await memory.store('pattern:hashing', 'Use bcrypt with 10 rounds', {
  namespace: `session:${session.id}`,
  metadata: { phase: 'design' }
});

// All agents in session can search this namespace
const patterns = await memory.search('hashing', {
  namespace: `session:${session.id}`
});
```

### Via Message Bus

```javascript
import { getMessageBus } from '@blackms/aistack';

const bus = getMessageBus();

// Agent A shares data
bus.broadcast(agentA.id, 'data:share', {
  finding: 'JWT secret should be 256 bits',
  sessionId: session.id
});

// Agent B receives in same session
bus.subscribe(agentB.id, (message) => {
  if (message.type === 'data:share' && message.payload.sessionId === session.id) {
    console.log('Received finding:', message.payload.finding);
  }
});
```

---

## Session Patterns

### Pattern 1: Feature Development

```javascript
// 1. Start session
const session = await memory.createSession({
  feature: 'user-registration',
  sprint: 'sprint-42'
});

// 2. Design phase
const architect = spawnAgent('architect', { sessionId: session.id });
// Architect designs solution...

// 3. Implementation phase
const coder = spawnAgent('coder', { sessionId: session.id });
// Coder implements...

// 4. Testing phase
const tester = spawnAgent('tester', { sessionId: session.id });
// Tester creates tests...

// 5. Review phase
const reviewer = spawnAgent('reviewer', { sessionId: session.id });
// Reviewer validates...

// 6. End session
await memory.endSession(session.id);
```

### Pattern 2: Code Review

```javascript
// Session for PR review
const session = await memory.createSession({
  type: 'code-review',
  pr: 'PR-123',
  repository: 'awesome-app'
});

// Spawn reviewers
const codeReviewer = spawnAgent('reviewer', { sessionId: session.id });
const securityReviewer = spawnAgent('security-auditor', { sessionId: session.id });

// Review happens...

// End and preserve feedback
await memory.endSession(session.id);
```

### Pattern 3: Research and Analysis

```javascript
// Session for codebase analysis
const session = await memory.createSession({
  type: 'analysis',
  target: 'legacy-auth-module',
  goal: 'Identify refactoring opportunities'
});

const researcher = spawnAgent('researcher', { sessionId: session.id });
const analyst = spawnAgent('analyst', { sessionId: session.id });

// Analysis happens...
// Findings stored in session context

await memory.endSession(session.id);

// Later: Retrieve analysis
const findings = await memory.search('refactoring', {
  namespace: `session:${session.id}`
});
```

---

## Best Practices

### Metadata Usage

```javascript
✓ GOOD:
await memory.createSession({
  feature: 'payment-processing',
  jira: 'PROJ-123',
  priority: 'high',
  developer: 'bob',
  deadline: '2026-02-01'
});

✗ BAD:
await memory.createSession({
  name: 'session1'
});
```

### Session Scope

```javascript
✓ GOOD: Session per feature/task
- Session 1: User registration
- Session 2: Payment processing
- Session 3: Email notifications

✗ BAD: One session for everything
- Session 1: All development work
```

### Session Cleanup

```javascript
// End sessions when done
await memory.endSession(session.id);

// Periodic cleanup of old sessions
const oldSessions = memory.listSessions({
  status: 'ended',
  endedBefore: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) // 30 days
});

for (const session of oldSessions) {
  // Archive or delete session data
  // Delete session-specific memory
  const entries = await memory.list({
    namespace: `session:${session.id}`
  });

  for (const entry of entries) {
    await memory.delete(entry.key, `session:${session.id}`);
  }
}
```

### Context Organization

```javascript
// Use consistent namespace pattern
const namespace = `session:${session.id}`;

// Phase-based organization
await memory.store('design:architecture', '...', {
  namespace,
  metadata: { phase: 'design' }
});

await memory.store('impl:jwt-gen', '...', {
  namespace,
  metadata: { phase: 'implementation' }
});

await memory.store('test:integration', '...', {
  namespace,
  metadata: { phase: 'testing' }
});
```

---

## Advanced Usage

### Session Hierarchies

```typescript
// Parent session
const parentSession = await memory.createSession({
  project: 'e-commerce-platform'
});

// Child sessions
const authSession = await memory.createSession({
  project: 'e-commerce-platform',
  feature: 'authentication',
  parentSessionId: parentSession.id
});

const paymentSession = await memory.createSession({
  project: 'e-commerce-platform',
  feature: 'payment-processing',
  parentSessionId: parentSession.id
});
```

### Session Templates

```typescript
// Template for feature development
interface FeatureSessionMetadata {
  feature: string;
  jira: string;
  priority: 'low' | 'medium' | 'high';
  developer: string;
  sprint?: string;
}

function createFeatureSession(metadata: FeatureSessionMetadata) {
  return memory.createSession({
    type: 'feature-development',
    ...metadata
  });
}

// Use template
const session = await createFeatureSession({
  feature: 'user-profile',
  jira: 'PROJ-456',
  priority: 'high',
  developer: 'alice'
});
```

### Session Recovery

```typescript
// Handle session errors
try {
  // Work in session
  await doWork(session.id);
} catch (error) {
  // Mark session as error
  await memory.updateSession(session.id, { status: 'error' });

  // Create recovery session
  const recoverySession = await memory.createSession({
    type: 'error-recovery',
    originalSessionId: session.id,
    error: error.message
  });
}
```

---

## Troubleshooting

### Session Not Found

```javascript
// Problem: Session ID invalid
const session = memory.getSession('invalid-id');
// Returns: undefined

// Solution: Verify session exists
const activeSessions = memory.listSessions({ status: 'active' });
console.log('Active sessions:', activeSessions.map(s => s.id));
```

### Agents Not Sharing Context

```javascript
// Problem: Agents spawned in different sessions
const agent1 = spawnAgent('coder', { sessionId: 'session-1' });
const agent2 = spawnAgent('tester', { sessionId: 'session-2' });

// Solution: Use same session
const session = await memory.createSession({ project: 'shared-work' });
const agent1 = spawnAgent('coder', { sessionId: session.id });
const agent2 = spawnAgent('tester', { sessionId: session.id });
```

### Session Already Ended

```javascript
// Problem: Trying to use ended session
await memory.endSession(session.id);
const task = await memory.createTask('coder', 'task', session.id); // Error

// Solution: Create new session or reuse active session
const newSession = await memory.createSession({ project: 'continued-work' });
const task = await memory.createTask('coder', 'task', newSession.id);
```

---

## Next Steps

- **[Understanding Agents](Understanding-Agents)** - Agent fundamentals
- **[Memory System](Memory-System)** - Persistent storage
- **[Task Coordination](Task-Coordination)** - Multi-agent coordination
- **[Multi-Agent Collaboration](../Recipes-and-Examples/Multi-Agent-Collaboration)** - Practical patterns

---

**Related:**
- [Session Tools](../MCP-Tools-Reference/Session-Tools)
- [Memory Tools](../MCP-Tools-Reference/Memory-Tools)
- [Task Tools](../MCP-Tools-Reference/Task-Tools)
