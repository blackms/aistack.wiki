# Data Model

Complete database schema and data structures.

---

## Database Schema

### Memory Table

```sql
CREATE TABLE memory (
  id TEXT PRIMARY KEY,
  key TEXT NOT NULL,
  namespace TEXT DEFAULT 'default',
  content TEXT NOT NULL,
  embedding BLOB,
  metadata TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(namespace, key)
);
```

### Sessions Table

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  status TEXT NOT NULL,
  started_at INTEGER NOT NULL,
  ended_at INTEGER,
  metadata TEXT
);
```

### Tasks Table

```sql
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  session_id TEXT,
  agent_type TEXT NOT NULL,
  status TEXT NOT NULL,
  input TEXT,
  output TEXT,
  created_at INTEGER NOT NULL,
  completed_at INTEGER,
  FOREIGN KEY (session_id) REFERENCES sessions(id)
);
```

### FTS5 Table

```sql
CREATE VIRTUAL TABLE memory_fts USING fts5(
  key,
  content,
  namespace,
  content=memory,
  content_rowid=rowid,
  tokenize='porter unicode61'
);
```

## TypeScript Interfaces

```typescript
interface MemoryEntry {
  id: string;
  key: string;
  namespace: string;
  content: string;
  embedding?: Float32Array;
  metadata?: Record<string, any>;
  createdAt: Date;
  updatedAt: Date;
}

interface Session {
  id: string;
  status: 'active' | 'ended' | 'error';
  startedAt: Date;
  endedAt?: Date;
  metadata?: Record<string, any>;
}

interface Task {
  id: string;
  sessionId?: string;
  agentType: string;
  status: 'pending' | 'running' | 'completed' | 'failed';
  input?: string;
  output?: string;
  createdAt: Date;
  completedAt?: Date;
}
```

---

**Related:**
- [DATA.md](https://github.com/blackms/aistack/blob/main/docs/DATA.md)
- [Memory System](../Core-Concepts/Memory-System)
