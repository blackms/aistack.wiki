# Glossary

Terms and definitions used in aistack.

---

## A

**Agent** - A specialized AI entity with a specific role and capabilities.

**Agent Identity** - A persistent, trackable identity for an agent that survives across sessions with lifecycle management (created → active → dormant → retired) and audit trails.

**Agent Type** - Category of agent (coder, tester, reviewer, etc.).

**Adversarial Review** - Aggressive code testing to find vulnerabilities.

## C

**Capability** - Declared skill of an agent.

**Consensus Checkpoint** - A human-in-the-loop approval point for high-risk task creation. Tasks with high risk levels require explicit approval before execution.

**Coordinator** - Agent that orchestrates other agents.

## D

**Deliverable Checkpoint** - A progress marker indicating meaningful work completion (code commit, tests passing, etc.). Used by Resource Exhaustion Service to track agent productivity.

**Drift Detection** - System that monitors for semantic drift when creating subtasks, comparing task descriptions against ancestors using vector similarity.

## F

**FTS5** - Full-Text Search engine in SQLite.

## M

**MCP** - Model Context Protocol for AI assistant integration.

**Memory Entry** - Key-value data stored in SQLite.

**Message Bus** - Event-driven communication system.

## N

**Namespace** - Logical grouping for memory entries.

## P

**Phase (Resource)** - Stage in resource exhaustion monitoring: `normal` → `warning` → `intervention` → `termination`.

**Plugin** - Extension that adds custom functionality.

**Provider** - LLM service (Anthropic, OpenAI, Ollama, etc.).

## R

**Resource Exhaustion** - System that monitors agent resource consumption (files, API calls, tokens, subtasks) and intervenes when thresholds are exceeded.

**Risk Level** - Classification of task danger: `low`, `medium`, or `high`. Used by consensus system to determine if approval is needed.

## S

**Semantic Drift** - When subtasks gradually deviate from the original task scope. Detected by comparing vector embeddings of task descriptions.

**Session** - Logical grouping of related work.

**System Prompt** - Instructions that define agent behavior.

## T

**Task** - Unit of work assigned to an agent.

**Task Queue** - Priority queue for task distribution.

## V

**Vector Search** - Semantic search using embeddings.

---

**Related:**
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [Memory System](../Core-Concepts/Memory-System)
