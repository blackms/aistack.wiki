# Consensus-Controlled Tasks

Patterns for implementing human-in-the-loop approval workflows for high-risk tasks.

---

## Overview

Consensus checkpoints ensure human oversight for high-stakes operations. This recipe covers common patterns for consensus-controlled workflows.

---

## Pattern 1: Production Deployment Gate

Require approval before any production deployment.

```javascript
// Check if consensus is required
const check = await mcp.call('consensus_check', {
  agentType: 'devops',
  input: 'Deploy application to production cluster',
  parentTaskId: 'feature-task-uuid',
  riskLevel: 'high'
});

if (check.requiresConsensus) {
  console.log('Approval required:', check.reason);

  // Create the task (will create checkpoint)
  const result = await mcp.call('task_create', {
    agentType: 'devops',
    input: 'Deploy application to production cluster',
    parentTaskId: 'feature-task-uuid',
    riskLevel: 'high'
  });

  if (result.consensusRequired) {
    // Notify team for approval
    notifySlack(`Deployment pending approval: ${result.checkpointId}`);
  }
}
```

---

## Pattern 2: Approval Dashboard

Build a simple approval workflow.

```javascript
// List all pending checkpoints
const pending = await mcp.call('consensus_list_pending', { limit: 20 });

for (const checkpoint of pending.checkpoints) {
  // Get full details
  const details = await mcp.call('consensus_get', {
    checkpointId: checkpoint.id
  });

  console.log(`
    Checkpoint: ${checkpoint.id}
    Risk Level: ${checkpoint.riskLevel}
    Subtasks: ${checkpoint.subtaskCount}
    Expires: ${checkpoint.expiresAt}
  `);

  // Display proposed subtasks for review
  for (const subtask of details.checkpoint.proposedSubtasks) {
    console.log(`  - [${subtask.agentType}] ${subtask.input}`);
  }
}
```

---

## Pattern 3: Partial Approval

Approve some subtasks while rejecting others.

```javascript
// Get checkpoint with multiple subtasks
const details = await mcp.call('consensus_get', {
  checkpointId: 'checkpoint-uuid'
});

// Review each subtask
const riskySubtasks = details.checkpoint.proposedSubtasks
  .filter(s => s.input.includes('delete') || s.input.includes('drop'))
  .map(s => s.id);

if (riskySubtasks.length > 0) {
  // Partially reject - only the risky ones
  await mcp.call('consensus_reject', {
    checkpointId: 'checkpoint-uuid',
    reviewedBy: 'security-team',
    feedback: 'Rejected destructive operations pending further review',
    rejectedSubtaskIds: riskySubtasks
  });
} else {
  // Approve all
  await mcp.call('consensus_approve', {
    checkpointId: 'checkpoint-uuid',
    reviewedBy: 'security-team',
    feedback: 'All operations verified safe'
  });
}
```

---

## Pattern 4: Automated Pre-Screening

Use adversarial review before human approval.

```javascript
// Configure consensus to use adversarial reviewer
// In config:
// "consensus": { "reviewerStrategy": "adversarial" }

// When checkpoint is created, system spawns adversarial agent
// to pre-screen the proposed subtasks

// Human reviewer sees adversarial feedback in checkpoint
const details = await mcp.call('consensus_get', {
  checkpointId: 'checkpoint-uuid'
});

if (details.checkpoint.decision?.feedback) {
  console.log('Adversarial Review:', details.checkpoint.decision.feedback);
}

// Make final decision based on adversarial feedback
await mcp.call('consensus_approve', {
  checkpointId: 'checkpoint-uuid',
  reviewedBy: 'human-reviewer',
  feedback: 'Approved after adversarial review passed'
});
```

---

## Pattern 5: Timeout Handling

Handle expired checkpoints gracefully.

```javascript
// Configure auto-reject on timeout
// "consensus": { "autoReject": true, "timeout": 300000 }

// Or handle manually
const pending = await mcp.call('consensus_list_pending', {});

for (const checkpoint of pending.checkpoints) {
  const expiresAt = new Date(checkpoint.expiresAt);
  const now = new Date();

  if (expiresAt < now) {
    // Already expired - will be auto-handled
    console.log(`Checkpoint ${checkpoint.id} expired`);
  } else {
    const minutesLeft = (expiresAt - now) / 60000;
    if (minutesLeft < 2) {
      // Urgent - notify immediately
      notifyUrgent(`Checkpoint expiring in ${minutesLeft.toFixed(1)} minutes!`);
    }
  }
}
```

---

## Configuration Tips

```json
{
  "consensus": {
    "enabled": true,
    "requireForRiskLevels": ["high"],
    "reviewerStrategy": "human",
    "timeout": 600000,
    "maxDepth": 3,
    "highRiskPatterns": [
      "production", "deploy", "delete", "drop",
      "credentials", "secret", "payment"
    ]
  }
}
```

---

**Related:**
- [Task Tools](../MCP-Tools-Reference/Task-Tools)
- [Task Coordination](../Core-Concepts/Task-Coordination)
- [Adversarial Testing](Adversarial-Testing)
