# System Architecture

Complete system architecture reference for aistack.

---

## System Overview

```
Claude Code ←→ MCP Server ←→ Agent Manager ←→ 11 Agent Types
                    ↓              ↓
              Memory Manager   Task Queue
                    ↓              ↓
               SQLite + FTS5  Message Bus
```

## Components

### MCP Layer
- MCP Server (stdio/HTTP transport)
- 36 MCP Tools (7 categories)
- Request/response handling

### Core Layer
- Agent Registry (11 agent types)
- Agent Spawner (lifecycle management)
- Memory Manager (SQLite + FTS5 + vector)
- Task Queue (priority-based)
- Message Bus (event-driven)
- Workflow Runner (multi-phase)

### Storage Layer
- SQLite Database
- FTS5 Full-Text Search
- Optional Vector Search
- Session Management
- Task Tracking

### Provider Layer
- Anthropic API
- OpenAI API
- Ollama API
- Claude Code CLI
- Gemini CLI
- Codex CLI

### Extension Layer
- Plugin System
- Custom Agents
- Custom Tools
- Lifecycle Hooks

## Technology Stack

- **Runtime:** Node.js 20+
- **Language:** TypeScript 5.7
- **Database:** SQLite 3 (better-sqlite3)
- **Search:** FTS5
- **Validation:** Zod
- **CLI:** Commander.js
- **Protocol:** MCP SDK
- **Web:** React 18 + Material-UI
- **Build:** Vite

---

**Related:**
- [ARCHITECTURE.md](https://github.com/blackms/aistack/blob/main/docs/ARCHITECTURE.md)
- [Data Model](Data-Model)
- [Design Decisions](Design-Decisions)
