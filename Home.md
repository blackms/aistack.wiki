# Welcome to aistack Wiki

**Production-grade multi-agent orchestration for Claude Code with adversarial validation, persistent memory, and real-time web dashboard.**

[![npm version](https://img.shields.io/npm/v/@blackms/aistack?style=flat-square)](https://www.npmjs.com/package/@blackms/aistack)
[![CI](https://img.shields.io/github/actions/workflow/status/blackms/aistack/ci.yml?style=flat-square)](https://github.com/blackms/aistack/actions)
[![codecov](https://img.shields.io/codecov/c/github/blackms/aistack?style=flat-square)](https://codecov.io/gh/blackms/aistack)

---

## Quick Links

### Getting Started
- **[Installation](Getting-Started/Installation)** - Complete setup guide with troubleshooting
- **[Quick Start Tutorial](Getting-Started/Quick-Start-Tutorial)** - 5-minute first agent tutorial
- **[Configuration Guide](Getting-Started/Configuration-Guide)** - Environment variables, API keys, configuration schema
- **[First Agent Tutorial](Getting-Started/First-Agent-Tutorial)** - Interactive walkthrough
- **[Troubleshooting](Getting-Started/Troubleshooting)** - Common issues and solutions

### Core Concepts
- **[Understanding Agents](Core-Concepts/Understanding-Agents)** - What agents are, how they work
- **[Memory System](Core-Concepts/Memory-System)** - Persistent storage, FTS5 search, vector search
- **[Task Coordination](Core-Concepts/Task-Coordination)** - Task queue, message bus, coordinator pattern
- **[Sessions and Context](Core-Concepts/Sessions-and-Context)** - Session management
- **[MCP Integration](Core-Concepts/MCP-Integration)** - How aistack integrates with Claude Code

### Agent Guides
- **[Agent Overview](Agent-Guides/Agent-Overview)** - Comparison of all 11 agents
- [Coder Agent](Agent-Guides/Coder-Agent) - Write, edit, refactor, debug code
- [Researcher Agent](Agent-Guides/Researcher-Agent) - Search code, analyze patterns
- [Tester Agent](Agent-Guides/Tester-Agent) - Write tests, run tests, coverage
- [Reviewer Agent](Agent-Guides/Reviewer-Agent) - Code review, best practices
- [Adversarial Agent](Agent-Guides/Adversarial-Agent) - Attack surface analysis
- [Architect Agent](Agent-Guides/Architect-Agent) - System design, technical decisions
- [Coordinator Agent](Agent-Guides/Coordinator-Agent) - Multi-agent orchestration
- [Analyst Agent](Agent-Guides/Analyst-Agent) - Data analysis, performance profiling
- [DevOps Agent](Agent-Guides/DevOps-Agent) - Deployment, infrastructure
- [Documentation Agent](Agent-Guides/Documentation-Agent) - Documentation writing
- [Security Auditor Agent](Agent-Guides/Security-Auditor-Agent) - Security audits, compliance

### MCP Tools Reference
- **[Tools Overview](MCP-Tools-Reference/Tools-Overview)** - Complete list of 46 tools
- [Agent Tools](MCP-Tools-Reference/Agent-Tools) - 6 tools for agent management
- [Memory Tools](MCP-Tools-Reference/Memory-Tools) - 5 tools for memory operations
- [Task Tools](MCP-Tools-Reference/Task-Tools) - 8 tools for task management + 5 consensus tools
- [Session Tools](MCP-Tools-Reference/Session-Tools) - 4 tools for session management
- [System Tools](MCP-Tools-Reference/System-Tools) - 3 tools for system status
- [GitHub Tools](MCP-Tools-Reference/GitHub-Tools) - 7 tools for GitHub integration
- [Review Loop Tools](MCP-Tools-Reference/Review-Loop-Tools) - 6 tools for adversarial review
- [Identity Tools](MCP-Tools-Reference/Identity-Tools) - 8 tools for agent identity management

### Recipes & Examples
- **[Recipes Index](Recipes-and-Examples/Recipes-Index)** - Categorized recipes by difficulty
- [Code Review Workflow](Recipes-and-Examples/Code-Review-Workflow) - Complete code review pattern
- [Documentation Sync](Recipes-and-Examples/Documentation-Sync) - Keep docs synchronized
- [Multi-Agent Collaboration](Recipes-and-Examples/Multi-Agent-Collaboration) - Coordination patterns
- [Adversarial Testing](Recipes-and-Examples/Adversarial-Testing) - Step-by-step adversarial review
- [Full-Stack Feature Development](Recipes-and-Examples/Full-Stack-Feature-Development) - End-to-end feature
- [Memory Patterns](Recipes-and-Examples/Memory-Patterns) - Best practices for memory
- [GitHub Integration Examples](Recipes-and-Examples/GitHub-Integration-Examples) - Automate GitHub workflows

### Advanced Topics
- [Plugin Development](Advanced-Topics/Plugin-Development) - Create custom plugins
- [Custom Agent Types](Advanced-Topics/Custom-Agent-Types) - Register your own agents
- [Workflow Engine](Advanced-Topics/Workflow-Engine) - Multi-phase workflows
- [Vector Search Setup](Advanced-Topics/Vector-Search-Setup) - Enable vector embeddings
- [Web Dashboard](Advanced-Topics/Web-Dashboard) - Using the React dashboard
- [Programmatic API](Advanced-Topics/Programmatic-API) - TypeScript/JavaScript API

### Reference
- [System Architecture](Reference/System-Architecture) - Architecture overview
- [Data Model](Reference/Data-Model) - Database schemas
- [Security Model](Reference/Security-Model) - Security controls
- [Design Decisions](Reference/Design-Decisions) - Architectural decisions
- [CLI Commands](Reference/CLI-Commands) - Complete CLI reference
- [Configuration Schema](Reference/Configuration-Schema) - Full config options
- [TypeScript API](Reference/TypeScript-API) - Programmatic API reference
- [Error Codes](Reference/Error-Codes) - Common errors
- [Glossary](Reference/Glossary) - Terms and definitions
- [FAQ](Reference/FAQ) - Frequently asked questions

---

## What is aistack?

aistack is a production-grade multi-agent orchestration framework that enables you to:

- **Spawn specialized AI agents** - 11 agent types with distinct capabilities
- **Coordinate complex tasks** - Hierarchical task management with message bus
- **Maintain persistent memory** - SQLite with FTS5 full-text and vector search
- **Integrate with Claude Code** - 46 MCP tools for seamless IDE integration
- **Run adversarial validation** - Coder ↔ Adversarial review loops
- **Monitor in real-time** - React web dashboard with live updates

## System at a Glance

```
11 agents · 46 MCP tools · 6 LLM providers · SQLite + FTS5 · Web dashboard · Adversarial review
```

### Architecture

```
Claude Code ←→ MCP Server ←→ Agent Manager ←→ 11 Agent Types
                    ↓              ↓
              Memory Manager   Task Queue
                    ↓              ↓
               SQLite + FTS5  Message Bus
```

### Key Features

- **Multi-Agent Orchestration**: Coordinate coder, researcher, tester, reviewer, adversarial, architect, coordinator, analyst, devops, documentation, and security-auditor agents
- **Adversarial Review Loop**: Iterative code validation with coder ↔ adversarial feedback (max 3 iterations)
- **Persistent Memory**: SQLite with FTS5 full-text search and optional vector embeddings
- **MCP Integration**: 46 tools exposed via Model Context Protocol for Claude Code
- **6 LLM Providers**: Anthropic, OpenAI, Ollama, ClaudeCode CLI, Gemini CLI, Codex
- **Web Dashboard**: React 18 + Material-UI with real-time WebSocket updates
- **GitHub Integration**: Issues, PRs, repo info via gh CLI
- **Plugin System**: Runtime extensibility without modifying core
- **Drift Detection**: Semantic drift monitoring with configurable thresholds to prevent task scope creep
- **Consensus Checkpoints**: Human-in-the-loop approval for high-risk tasks
- **Agent Identity**: Persistent agent identities with lifecycle management and audit trails
- **Resource Monitoring**: Track and limit agent resource consumption with automatic intervention

---

## Quick Start

```bash
# Install
npm install @blackms/aistack

# Initialize
npx @blackms/aistack init

# Add to Claude Code
claude mcp add aistack -- npx @blackms/aistack mcp start

# Start web dashboard
npx @blackms/aistack web start
```

See **[Installation](Getting-Started/Installation)** for detailed setup instructions.

---

## Popular Topics

### For New Users
1. [Quick Start Tutorial](Getting-Started/Quick-Start-Tutorial) - Get up and running in 5 minutes
2. [Understanding Agents](Core-Concepts/Understanding-Agents) - Learn about agent types
3. [Memory System](Core-Concepts/Memory-System) - How persistent memory works

### For Developers
1. [Agent Overview](Agent-Guides/Agent-Overview) - Detailed agent capabilities
2. [Tools Overview](MCP-Tools-Reference/Tools-Overview) - All 46 MCP tools
3. [Programmatic API](Advanced-Topics/Programmatic-API) - TypeScript SDK

### For Advanced Users
1. [Plugin Development](Advanced-Topics/Plugin-Development) - Extend aistack
2. [Custom Agent Types](Advanced-Topics/Custom-Agent-Types) - Create custom agents
3. [Workflow Engine](Advanced-Topics/Workflow-Engine) - Multi-phase workflows

---

## Community & Support

- **GitHub Repository**: https://github.com/blackms/aistack
- **NPM Package**: https://www.npmjs.com/package/@blackms/aistack
- **Issues**: https://github.com/blackms/aistack/issues
- **Discussions**: https://github.com/blackms/aistack/discussions

---

## Contributing

Contributions are welcome! See the [Contributing Guide](https://github.com/blackms/aistack/blob/main/CONTRIBUTING.md) for details.

---

<sub>Last updated: 2026-01-29 | Version: 1.5.3</sub>
