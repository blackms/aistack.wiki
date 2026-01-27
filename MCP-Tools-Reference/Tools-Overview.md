# Tools Overview

Complete reference for all 36 MCP tools across 7 categories.

---

## Tool Categories

| Category | Count | Tools |
|----------|-------|-------|
| **[Agent Tools](Agent-Tools)** | 6 | agent_spawn, agent_list, agent_stop, agent_status, agent_types, agent_update_status |
| **[Memory Tools](Memory-Tools)** | 5 | memory_store, memory_search, memory_get, memory_list, memory_delete |
| **[Task Tools](Task-Tools)** | 5 | task_create, task_assign, task_complete, task_list, task_get |
| **[Session Tools](Session-Tools)** | 4 | session_start, session_end, session_status, session_active |
| **[System Tools](System-Tools)** | 3 | system_status, system_health, system_config |
| **[GitHub Tools](GitHub-Tools)** | 7 | github_issue_create, github_issue_list, github_issue_get, github_pr_create, github_pr_list, github_pr_get, github_repo_info |
| **[Review Loop Tools](Review-Loop-Tools)** | 6 | review_loop_start, review_loop_status, review_loop_abort, review_loop_issues, review_loop_list, review_loop_get_code |

**Total: 36 Tools**

---

## Quick Reference

### Agent Management
```
agent_spawn          - Create new agent
agent_list           - List active agents
agent_stop           - Stop an agent
agent_status         - Get agent details
agent_types          - List available types
agent_update_status  - Update agent status
```

### Memory Operations
```
memory_store   - Store entry
memory_search  - Search with FTS5/vector
memory_get     - Get by key
memory_list    - List all entries
memory_delete  - Delete entry
```

### Task Management
```
task_create   - Create task
task_assign   - Assign to agent
task_complete - Mark complete
task_list     - List tasks
task_get      - Get task details
```

### Sessions
```
session_start  - Start session
session_end    - End session
session_status - Get status
session_active - List active
```

### System
```
system_status - System stats
system_health - Health check
system_config - Configuration
```

### GitHub
```
github_issue_create - Create issue
github_issue_list   - List issues
github_issue_get    - Get issue
github_pr_create    - Create PR
github_pr_list      - List PRs
github_pr_get       - Get PR
github_repo_info    - Repo info
```

### Adversarial Review
```
review_loop_start    - Start review loop
review_loop_status   - Get status
review_loop_abort    - Stop loop
review_loop_issues   - Get issues
review_loop_list     - List loops
review_loop_get_code - Get code
```

---

## Tool Usage Patterns

### Pattern 1: Agent Workflow
```
1. agent_spawn - Create agent
2. task_create - Create task
3. task_assign - Assign to agent
4. task_complete - Mark done
5. agent_stop - Clean up
```

### Pattern 2: Memory Workflow
```
1. memory_store - Store findings
2. memory_search - Search context
3. memory_get - Retrieve specific
4. memory_delete - Clean up
```

### Pattern 3: Review Workflow
```
1. review_loop_start - Start review
2. review_loop_status - Check progress
3. review_loop_issues - Get feedback
4. review_loop_get_code - Get result
```

---

## Tool Details

For detailed information on each tool category, see:

- **[Agent Tools](Agent-Tools)** - Full agent management
- **[Memory Tools](Memory-Tools)** - Memory operations
- **[Task Tools](Task-Tools)** - Task coordination
- **[Session Tools](Session-Tools)** - Session management
- **[System Tools](System-Tools)** - System monitoring
- **[GitHub Tools](GitHub-Tools)** - GitHub integration
- **[Review Loop Tools](Review-Loop-Tools)** - Adversarial review

---

**Related:**
- [MCP Integration](../Core-Concepts/MCP-Integration)
- [Understanding Agents](../Core-Concepts/Understanding-Agents)
- [API Reference](https://github.com/blackms/aistack/blob/main/docs/API.md)
