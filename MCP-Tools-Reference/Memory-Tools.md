# Memory Tools

5 MCP tools for persistent memory operations.

---

## Tools

### memory_store

Store a key-value entry with optional embedding.

**Input:**
```json
{
  "key": "pattern:di",
  "content": "Use dependency injection",
  "namespace": "best-practices",
  "metadata": {},
  "generateEmbedding": false
}
```

---

### memory_search

Search memory with FTS5 or vector search.

**Input:**
```json
{
  "query": "dependency injection",
  "namespace": "best-practices",
  "limit": 10,
  "useVector": false,
  "threshold": 0.7
}
```

**Output:**
```json
{
  "count": 1,
  "results": [
    {
      "entry": {...},
      "score": 0.95,
      "matchType": "fts"
    }
  ]
}
```

---

### memory_get

Retrieve entry by key.

**Input:**
```json
{
  "key": "pattern:di",
  "namespace": "best-practices"
}
```

---

### memory_list

List all memory entries.

**Input:**
```json
{
  "namespace": "best-practices",
  "limit": 20,
  "offset": 0
}
```

---

### memory_delete

Delete a memory entry.

**Input:**
```json
{
  "key": "pattern:di",
  "namespace": "best-practices"
}
```

---

**Related:**
- [Tools Overview](Tools-Overview)
- [Memory System](../Core-Concepts/Memory-System)
- [Memory Patterns](../Recipes-and-Examples/Memory-Patterns)
