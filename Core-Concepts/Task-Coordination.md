# Task Coordination

Guide to coordinating tasks across multiple agents using task queues, message buses, and coordination patterns.

---

## Overview

aistack provides three primary mechanisms for task coordination:

1. **Task Queue** - Priority-based task distribution
2. **Message Bus** - Event-driven agent communication
3. **Coordinator Pattern** - Hierarchical agent orchestration

---

## Task Queue

### What is the Task Queue?

A priority queue that manages task assignment and execution across agents.

```typescript
import { TaskQueue } from '@blackms/aistack';

const queue = new TaskQueue();
```

### Creating Tasks

```javascript
// Via MCP
{
  "tool": "task_create",
  "arguments": {
    "agentType": "coder",
    "input": "Implement JWT validation",
    "sessionId": "session-123"
  }
}

// Via TypeScript API
import { getMemoryManager } from '@blackms/aistack';

const memory = getMemoryManager();
const task = await memory.createTask(
  'coder',
  'Implement JWT validation',
  'session-123'
);
```

### Task Structure

```typescript
interface Task {
  id: string;                    // UUID v4
  sessionId?: string;            // Associated session
  agentType: AgentType | string; // Target agent type
  status: TaskStatus;            // pending | running | completed | failed
  input?: string;                // Task description
  output?: string;               // Task result
  createdAt: Date;
  completedAt?: Date;
}
```

### Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: task_create()
    Pending --> Running: task_assign()
    Running --> Completed: task_complete() with success
    Running --> Failed: task_complete() with error
    Completed --> [*]
    Failed --> [*]
```

### Assigning Tasks

```javascript
// Via MCP
{
  "tool": "task_assign",
  "arguments": {
    "taskId": "task-uuid",
    "agentId": "agent-uuid"
  }
}

// Via TypeScript API
const agent = spawnAgent('coder', { name: 'my-coder' });
await memory.assignTask(task.id, agent.id);
```

### Completing Tasks

```javascript
// Via MCP
{
  "tool": "task_complete",
  "arguments": {
    "taskId": "task-uuid",
    "output": "JWT validation implemented successfully"
  }
}

// Via TypeScript API
await memory.updateTaskStatus(
  task.id,
  'completed',
  'JWT validation implemented successfully'
);
```

### Listing Tasks

```javascript
// Via MCP
{
  "tool": "task_list",
  "arguments": {
    "status": "pending",
    "sessionId": "session-123"
  }
}

// Via TypeScript API
// All pending tasks
const pending = memory.listTasks({ status: 'pending' });

// Tasks for specific session
const sessionTasks = memory.listTasks({ sessionId: 'session-123' });

// Tasks assigned to agent
const agentTasks = memory.listTasks({ agentId: 'agent-uuid' });
```

---

## Message Bus

### What is the Message Bus?

An event-driven communication system for inter-agent messaging.

```typescript
import { getMessageBus } from '@blackms/aistack';

const bus = getMessageBus();
```

### Sending Messages

```javascript
// Direct message (agent to agent)
bus.send(
  fromAgentId,
  toAgentId,
  'task:assign',
  { task: { /* task data */ } }
);

// Broadcast (one to many)
bus.broadcast(
  fromAgentId,
  'status:update',
  { status: 'ready' }
);
```

### Receiving Messages

```javascript
// Subscribe to messages
const unsubscribe = bus.subscribe(agentId, (message) => {
  console.log('Received:', message);
  // {
  //   from: 'sender-agent-id',
  //   to: 'receiver-agent-id',
  //   type: 'task:assign',
  //   payload: { task: {...} },
  //   timestamp: Date
  // }

  if (message.type === 'task:assign') {
    // Handle task assignment
    handleTask(message.payload.task);
  }
});

// Unsubscribe when done
unsubscribe();
```

### Message Types

```typescript
// Common message types
'task:assign'      // Assign task to agent
'task:complete'    // Task completed
'task:failed'      // Task failed
'status:update'    // Agent status changed
'data:share'       // Share data between agents
'workflow:step'    // Workflow step completion
```

### Event Listeners

```javascript
// Listen to all messages
bus.on('message', (message) => {
  console.log('Message:', message);
});

// Listen to specific event
bus.on('task:complete', (message) => {
  console.log('Task completed:', message.payload);
});
```

---

## Coordinator Pattern

### Hierarchical Coordinator

Orchestrates multiple agents in a hierarchical structure.

```typescript
import { HierarchicalCoordinator } from '@blackms/aistack';

const coordinator = new HierarchicalCoordinator({
  maxWorkers: 5,
  sessionId: 'session-123'
});

await coordinator.initialize();
```

### Submitting Tasks

```javascript
// Submit complex task
await coordinator.submitTask({
  type: 'build-feature',
  description: 'Implement user authentication system',
  priority: 8
}, 8);  // Priority 1-10
```

### How It Works

```mermaid
sequenceDiagram
    participant User
    participant Coord as Coordinator
    participant Queue as Task Queue
    participant Agent1 as Agent (Architect)
    participant Agent2 as Agent (Coder)
    participant Agent3 as Agent (Tester)

    User->>Coord: submitTask(complex-task)
    Coord->>Coord: Decompose into subtasks
    Coord->>Queue: Enqueue subtask 1 (design)
    Coord->>Queue: Enqueue subtask 2 (implement)
    Coord->>Queue: Enqueue subtask 3 (test)

    Queue->>Agent1: Assign design task
    Agent1-->>Queue: Task complete

    Queue->>Agent2: Assign implement task
    Agent2-->>Queue: Task complete

    Queue->>Agent3: Assign test task
    Agent3-->>Queue: Task complete

    Coord->>Coord: Aggregate results
    Coord-->>User: Final result
```

### Coordinator Status

```javascript
const status = coordinator.getStatus();

console.log(status);
// {
//   workersActive: 3,
//   workersIdle: 2,
//   tasksQueued: 5,
//   tasksCompleted: 12,
//   tasksFailed: 1
// }
```

### Shutdown

```javascript
// Graceful shutdown
await coordinator.shutdown();
```

---

## Coordination Patterns

### Pattern 1: Sequential Chain

Tasks executed in order, each depending on previous:

```javascript
// 1. Research → 2. Design → 3. Implement → 4. Test

const session = await memory.createSession({ project: 'new-feature' });

// Step 1: Research
const researchTask = await memory.createTask(
  'researcher',
  'Research authentication best practices',
  session.id
);

const researcher = spawnAgent('researcher', { sessionId: session.id });
await memory.assignTask(researchTask.id, researcher.id);
// ... wait for completion

// Step 2: Design (depends on research)
const designTask = await memory.createTask(
  'architect',
  'Design authentication system based on research',
  session.id
);

const architect = spawnAgent('architect', { sessionId: session.id });
await memory.assignTask(designTask.id, architect.id);
// ... wait for completion

// Continue chain...
```

### Pattern 2: Parallel Execution

Independent tasks run simultaneously:

```javascript
// Frontend + Backend + Docs in parallel

const session = await memory.createSession({ project: 'full-stack-feature' });

// Spawn agents
const frontendCoder = spawnAgent('coder', {
  name: 'frontend-coder',
  sessionId: session.id
});

const backendCoder = spawnAgent('coder', {
  name: 'backend-coder',
  sessionId: session.id
});

const docWriter = spawnAgent('documentation', {
  sessionId: session.id
});

// Create tasks
const frontendTask = await memory.createTask('coder', 'Build UI', session.id);
const backendTask = await memory.createTask('coder', 'Build API', session.id);
const docTask = await memory.createTask('documentation', 'Write docs', session.id);

// Assign in parallel
await Promise.all([
  memory.assignTask(frontendTask.id, frontendCoder.id),
  memory.assignTask(backendTask.id, backendCoder.id),
  memory.assignTask(docTask.id, docWriter.id)
]);
```

### Pattern 3: Fan-Out/Fan-In

One task splits into many, then results merge:

```javascript
// Review multiple files, then aggregate feedback

// Fan-Out: Create review tasks for each file
const files = ['auth.ts', 'user.ts', 'session.ts'];
const reviewTasks = await Promise.all(
  files.map(file =>
    memory.createTask('reviewer', `Review ${file}`, session.id)
  )
);

// Assign to reviewers
const reviewers = files.map((_, i) =>
  spawnAgent('reviewer', { name: `reviewer-${i}`, sessionId: session.id })
);

await Promise.all(
  reviewTasks.map((task, i) =>
    memory.assignTask(task.id, reviewers[i].id)
  )
);

// Wait for all reviews
// ...

// Fan-In: Aggregate results
const results = await Promise.all(
  reviewTasks.map(task => memory.getTask(task.id))
);

const aggregatedFeedback = results.map(r => r.output).join('\n\n');
```

### Pattern 4: Iterative Refinement

Task repeated until quality threshold met:

```javascript
// Adversarial review loop

let iteration = 0;
const maxIterations = 3;
let approved = false;

while (!approved && iteration < maxIterations) {
  iteration++;

  // Coder implements/fixes
  const codeTask = await memory.createTask(
    'coder',
    `Implement feature (iteration ${iteration})`,
    session.id
  );

  const coder = spawnAgent('coder', { sessionId: session.id });
  await memory.assignTask(codeTask.id, coder.id);
  // Wait for completion

  // Adversarial reviews
  const reviewTask = await memory.createTask(
    'adversarial',
    'Review code for issues',
    session.id
  );

  const adversarial = spawnAgent('adversarial', { sessionId: session.id });
  await memory.assignTask(reviewTask.id, adversarial.id);
  // Wait for review

  const review = await memory.getTask(reviewTask.id);
  approved = review.output.includes('APPROVED');
}
```

Or use built-in review loop:

```javascript
{
  "tool": "review_loop_start",
  "arguments": {
    "code": "function to review",
    "maxIterations": 3
  }
}
```

---

## Best Practices

### Task Decomposition

Break complex tasks into manageable pieces:

```
✓ GOOD:
  1. "Design user authentication schema"
  2. "Implement JWT generation"
  3. "Add password hashing"
  4. "Create login endpoint"
  5. "Write authentication tests"

✗ BAD:
  1. "Build complete authentication system"
```

### Session Usage

Group related tasks in sessions:

```javascript
// ✓ GOOD: Session per feature
const authSession = await memory.createSession({ feature: 'auth' });
const paymentSession = await memory.createSession({ feature: 'payment' });

// ✗ BAD: One session for everything
const globalSession = await memory.createSession({ name: 'all-work' });
```

### Agent Naming

Use descriptive names for clarity:

```javascript
// ✓ GOOD
spawnAgent('coder', { name: 'auth-backend-coder' });
spawnAgent('tester', { name: 'auth-unit-tester' });

// ✗ BAD
spawnAgent('coder', { name: 'agent1' });
spawnAgent('tester', { name: 'agent2' });
```

### Error Handling

Always handle task failures:

```javascript
const task = await memory.getTask(taskId);

if (task.status === 'failed') {
  console.error('Task failed:', task.output);

  // Retry logic
  const retryTask = await memory.createTask(
    task.agentType,
    task.input,
    task.sessionId
  );

  // Or assign to different agent type
  const reviewTask = await memory.createTask(
    'reviewer',
    `Review why this task failed: ${task.input}`,
    task.sessionId
  );
}
```

### Resource Cleanup

Clean up when done:

```javascript
// Stop agents
for (const agent of agents) {
  await stopAgent(agent.id);
}

// End session
await memory.endSession(session.id);

// Shutdown coordinator
await coordinator.shutdown();
```

---

## Drift Detection

Drift detection prevents **semantic drift** - when subtasks gradually deviate from the original task scope. This is especially important in multi-agent systems where tasks can spawn subtasks recursively.

### How Drift Detection Works

```mermaid
sequenceDiagram
    participant Agent
    participant DriftService
    participant EmbeddingProvider
    participant TaskStore

    Agent->>DriftService: checkDrift(taskInput, parentId)
    DriftService->>TaskStore: getAncestors(parentId, depth=3)
    TaskStore-->>DriftService: ancestor tasks
    DriftService->>EmbeddingProvider: embed(taskInput)
    EmbeddingProvider-->>DriftService: embedding vector
    loop For each ancestor
        DriftService->>DriftService: cosineSimilarity(new, ancestor)
    end
    DriftService-->>Agent: {isDrift, similarity, action}
```

### Enabling Drift Detection

```javascript
// Via configuration
{
  "driftDetection": {
    "enabled": true,
    "threshold": 0.95,
    "warningThreshold": 0.85,
    "ancestorDepth": 3,
    "behavior": "warn"
  }
}
```

### Using Drift Detection

```javascript
// Create task with parent link for drift checking
{
  "tool": "task_create",
  "arguments": {
    "agentType": "coder",
    "input": "Implement user authentication",
    "parentTaskId": "parent-task-uuid"
  }
}

// Manually check for drift
{
  "tool": "task_check_drift",
  "arguments": {
    "taskInput": "Add shopping cart functionality",
    "taskType": "coder",
    "parentTaskId": "auth-task-uuid"
  }
}
// Result: High drift detected - shopping cart unrelated to auth
```

### Drift Detection Behaviors

| Behavior | Description |
|----------|-------------|
| `warn` | Log warning, allow task creation |
| `prevent` | Block task creation if drift detected |

### Monitoring Drift

```javascript
// Get drift metrics
{
  "tool": "task_drift_metrics",
  "arguments": {
    "since": "2026-01-01T00:00:00Z"
  }
}

// View task relationships
{
  "tool": "task_get_relationships",
  "arguments": {
    "taskId": "task-uuid",
    "direction": "both"
  }
}
```

---

## Consensus Checkpoints

Consensus checkpoints provide human-in-the-loop approval for high-stakes task creation, preventing uncontrolled agent recursion.

### When Consensus is Required

1. Task risk level is `high` or `medium`
2. Task has a parent (is a subtask)
3. Task depth is within configured `maxDepth`

### How Consensus Works

```mermaid
sequenceDiagram
    participant Agent
    participant ConsensusService
    participant Human
    participant TaskStore

    Agent->>ConsensusService: task_create(high-risk task)
    ConsensusService->>ConsensusService: requiresConsensus() = true
    ConsensusService->>TaskStore: createCheckpoint()
    ConsensusService-->>Agent: {consensusRequired: true, checkpointId}

    Note over Agent,Human: Task blocked until approved

    Human->>ConsensusService: consensus_approve(checkpointId)
    ConsensusService->>TaskStore: updateStatus('approved')
    ConsensusService-->>Human: {success: true}

    Agent->>ConsensusService: task_create (retry)
    ConsensusService-->>Agent: {success: true, task}
```

### Enabling Consensus

```javascript
// Via configuration
{
  "consensus": {
    "enabled": true,
    "requireForRiskLevels": ["high", "medium"],
    "reviewerStrategy": "adversarial",
    "timeout": 300000,
    "maxDepth": 5
  }
}
```

### Risk Level Estimation

Risk is automatically estimated based on:

```javascript
// High risk agents
["coder", "devops", "security-auditor"]

// Medium risk agents
["architect", "coordinator", "analyst"]

// High risk patterns in input
["delete", "remove", "drop", "deploy", "production",
 "credentials", "secret", "password", "token", "api key"]

// Medium risk patterns
["modify", "update", "change", "configure", "install"]
```

### Working with Checkpoints

```javascript
// List pending checkpoints
{
  "tool": "consensus_list_pending",
  "arguments": { "limit": 10 }
}

// Get checkpoint details
{
  "tool": "consensus_get",
  "arguments": { "checkpointId": "checkpoint-uuid" }
}

// Approve checkpoint
{
  "tool": "consensus_approve",
  "arguments": {
    "checkpointId": "checkpoint-uuid",
    "reviewedBy": "user-123",
    "feedback": "Approved after review"
  }
}

// Reject checkpoint (optionally partial)
{
  "tool": "consensus_reject",
  "arguments": {
    "checkpointId": "checkpoint-uuid",
    "reviewedBy": "user-123",
    "feedback": "Security concern",
    "rejectedSubtaskIds": ["subtask-2"]
  }
}
```

### Reviewer Strategies

| Strategy | Description |
|----------|-------------|
| `adversarial` | Spawn adversarial agent to review proposed tasks |
| `different-model` | Use a different LLM model for review |
| `human` | Wait for human approval (default timeout: 5 minutes) |

---

## Advanced Topics

### Custom Task Queue

```typescript
import { TaskQueue } from '@blackms/aistack';

class CustomQueue extends TaskQueue {
  enqueue(task: Task, priority: number = 5) {
    // Custom priority logic
    if (task.metadata?.urgent) {
      priority = 10;
    }

    super.enqueue(task, priority);
  }
}

const queue = new CustomQueue();
```

### Message Bus Middleware

```typescript
const bus = getMessageBus();

// Add middleware
bus.use((message, next) => {
  console.log('Message:', message.type);

  // Modify message
  message.metadata = { processedAt: new Date() };

  // Continue
  next();
});
```

### Workflow Engine

For complex multi-phase workflows:

```typescript
import { WorkflowRunner } from '@blackms/aistack';

const runner = new WorkflowRunner();

await runner.run({
  id: 'auth-workflow',
  name: 'Authentication Implementation',
  phases: ['design', 'implement', 'test', 'review'],
  maxIterations: 3
});
```

See [Workflow Engine](../Advanced-Topics/Workflow-Engine) for details.

---

## Performance Tips

### Limit Concurrency

```json
{
  "agents": {
    "maxConcurrent": 5
  }
}
```

### Use Priority

```javascript
// High priority tasks first
queue.enqueue(criticalTask, 10);
queue.enqueue(normalTask, 5);
queue.enqueue(lowTask, 1);
```

### Batch Operations

```javascript
// Create multiple tasks in one transaction
const tasks = await Promise.all(
  items.map(item => memory.createTask('coder', item.description))
);
```

---

## Troubleshooting

### Tasks Stuck in Pending

**Problem:** Tasks created but never assigned

**Solution:**
```javascript
// Check for available agents
const agents = listAgents();
if (agents.length === 0) {
  spawnAgent('coder');  // Spawn agent to process tasks
}

// Or manually assign
const task = memory.listTasks({ status: 'pending' })[0];
const agent = spawnAgent(task.agentType);
await memory.assignTask(task.id, agent.id);
```

### Message Not Received

**Problem:** Subscription not working

**Solution:**
```javascript
// Ensure agent subscribed before message sent
const unsubscribe = bus.subscribe(agent.id, handler);

// Then send message
bus.send(senderAgent.id, agent.id, 'message:type', payload);
```

---

## Next Steps

- **[Sessions and Context](Sessions-and-Context)** - Session management
- **[Understanding Agents](Understanding-Agents)** - Agent fundamentals
- **[Multi-Agent Collaboration](../Recipes-and-Examples/Multi-Agent-Collaboration)** - Coordination patterns
- **[Workflow Engine](../Advanced-Topics/Workflow-Engine)** - Complex workflows

---

**Related:**
- [Task Tools](../MCP-Tools-Reference/Task-Tools)
- [Agent Tools](../MCP-Tools-Reference/Agent-Tools)
- [Coordinator Agent](../Agent-Guides/Coordinator-Agent)
