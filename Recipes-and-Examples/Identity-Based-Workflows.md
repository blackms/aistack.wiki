# Identity-Based Workflows

Patterns for using persistent agent identities in your workflows.

---

## Overview

Agent identities provide persistent, trackable agents across sessions. This recipe covers common patterns for identity-based workflows.

---

## Pattern 1: Team of Specialized Identities

Create a team of specialized agents with persistent identities.

```javascript
// Create identities for your team
const team = [
  { agentType: 'coder', displayName: 'Backend Coder', metadata: { specialty: 'api' } },
  { agentType: 'coder', displayName: 'Frontend Coder', metadata: { specialty: 'ui' } },
  { agentType: 'tester', displayName: 'QA Lead', metadata: { focus: 'integration' } },
  { agentType: 'reviewer', displayName: 'Senior Reviewer' }
];

for (const member of team) {
  await mcp.call('identity_create', {
    ...member,
    autoActivate: true
  });
}
```

---

## Pattern 2: Shift-Based Activation

Activate/deactivate identities based on time or context.

```javascript
// Deactivate production agents during maintenance
const productionAgents = await mcp.call('identity_list', {
  status: 'active',
  agentType: 'devops'
});

for (const agent of productionAgents.identities) {
  await mcp.call('identity_deactivate', {
    agentId: agent.agentId,
    reason: 'Scheduled maintenance window'
  });
}

// Later, reactivate
for (const agent of productionAgents.identities) {
  await mcp.call('identity_activate', {
    agentId: agent.agentId
  });
}
```

---

## Pattern 3: Capability Evolution

Track capability changes over time.

```javascript
// Update capabilities when agent learns new skills
await mcp.call('identity_update', {
  agentId: 'uuid',
  capabilities: [
    { name: 'write-typescript', version: '5.0', enabled: true },
    { name: 'write-rust', version: '1.0', enabled: true },  // New capability
    { name: 'write-tests', version: '2.0', enabled: true }  // Upgraded version
  ],
  actorId: 'admin'
});

// Review changes via audit trail
const audit = await mcp.call('identity_audit', {
  agentId: 'uuid',
  limit: 10
});
```

---

## Pattern 4: Compliance Tracking

Use audit trails for compliance requirements.

```javascript
// Get full audit history for compliance report
const agents = await mcp.call('identity_list', { limit: 100 });

const complianceReport = [];
for (const agent of agents.identities) {
  const audit = await mcp.call('identity_audit', {
    agentId: agent.agentId,
    limit: 1000
  });
  complianceReport.push({
    identity: agent,
    auditEntries: audit.entries
  });
}
```

---

**Related:**
- [Identity Tools](../MCP-Tools-Reference/Identity-Tools)
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [Multi-Agent Collaboration](Multi-Agent-Collaboration)
