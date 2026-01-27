# TypeScript API

Complete programmatic API reference.

---

## Core Exports

```typescript
import {
  // Configuration
  loadConfig,
  getConfig,
  saveConfig,
  validateConfig,

  // Agents
  spawnAgent,
  getAgent,
  listAgents,
  stopAgent,
  registerAgent,
  listAgentTypes,

  // Memory
  getMemoryManager,
  MemoryManager,

  // Coordination
  TaskQueue,
  MessageBus,
  getMessageBus,
  HierarchicalCoordinator,

  // Workflows
  WorkflowRunner,
  getWorkflowRunner,
  runDocSync,

  // MCP
  startMCPServer,
  MCPServer,

  // Providers
  createProvider,
  AnthropicProvider,
  OpenAIProvider,
  OllamaProvider,

  // Plugins
  loadPlugin,
  listPlugins,
  getPlugin,

  // Hooks
  registerHook,
  executeHooks,

  // Types
  AgentDefinition,
  SpawnedAgent,
  MemoryEntry,
  Session,
  Task,
  AgentStackConfig
} from '@blackms/aistack';
```

## Usage Examples

See [Programmatic API Guide](../Advanced-Topics/Programmatic-API) for detailed examples.

---

**Related:**
- [Programmatic API](../Advanced-Topics/Programmatic-API)
- [API.md](https://github.com/blackms/aistack/blob/main/docs/API.md)
