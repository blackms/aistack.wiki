# Troubleshooting

Common issues and solutions for aistack.

---

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Problems](#configuration-problems)
- [MCP Integration](#mcp-integration)
- [Provider Errors](#provider-errors)
- [Memory Issues](#memory-issues)
- [Agent Problems](#agent-problems)
- [GitHub Integration](#github-integration)
- [Performance Issues](#performance-issues)
- [Error Messages](#error-messages)

---

## Installation Issues

### NPM Install Fails

**Problem:**
```bash
npm install @blackms/aistack
# Error: EACCES: permission denied
```

**Solution:**
```bash
# Don't use sudo with npm
# Instead, fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Then install again
npm install @blackms/aistack
```

### Node Version Mismatch

**Problem:**
```
Error: The engine "node" is incompatible with this module.
Expected version ">=20.0.0". Got "18.x.x"
```

**Solution:**
```bash
# Install Node.js 20+ using nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# Verify
node --version  # Should be v20.x.x or higher
```

### better-sqlite3 Build Fails

**Problem:**
```
Error: Failed to build better-sqlite3
```

**Solution:**

**macOS:**
```bash
xcode-select --install
npm install @blackms/aistack
```

**Linux:**
```bash
sudo apt-get install build-essential python3
npm install @blackms/aistack
```

**Windows:**
```bash
npm install --global windows-build-tools
npm install @blackms/aistack
```

---

## Configuration Problems

### Config File Not Found

**Problem:**
```
Error: Configuration file not found: aistack.config.json
```

**Solution:**
```bash
# Initialize creates default config
npx @blackms/aistack init

# Or create manually
cat > aistack.config.json << 'EOF'
{
  "version": "1.0.0",
  "providers": {
    "default": "anthropic",
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "memory": {
    "path": "./data/aistack.db"
  }
}
EOF
```

### Environment Variable Not Interpolated

**Problem:**
```json
{
  "apiKey": "${ANTHROPIC_API_KEY}"
}
```
Results in literal string `"${ANTHROPIC_API_KEY}"` instead of value.

**Solution:**
```bash
# Make sure variable is exported
export ANTHROPIC_API_KEY="sk-ant-api03-..."

# Verify it's set
echo $ANTHROPIC_API_KEY

# Restart aistack
```

### Invalid JSON Configuration

**Problem:**
```
Error: Unexpected token } in JSON at position 123
```

**Solution:**
```bash
# Validate JSON syntax
cat aistack.config.json | jq .

# Common issues:
# - Trailing commas: { "key": "value", }
# - Missing quotes: { key: "value" }
# - Comments: Not allowed in JSON
```

### Missing Required Fields

**Problem:**
```
Error: Configuration validation failed
- providers.default is required
- memory.path is required
```

**Solution:**
```json
{
  "version": "1.0.0",
  "providers": {
    "default": "anthropic",  // Add this
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "memory": {
    "path": "./data/aistack.db"  // Add this
  }
}
```

---

## MCP Integration

### MCP Server Won't Start

**Problem:**
```bash
npx @blackms/aistack mcp start
# Error: Address already in use
```

**Solution:**
```bash
# Check if another instance is running
ps aux | grep aistack

# Kill existing process
kill <PID>

# Or use a different port
# In aistack.config.json:
{
  "mcp": {
    "transport": "http",
    "port": 3001
  }
}
```

### Claude Code Can't Connect

**Problem:**
Claude Code shows "MCP server not responding"

**Solution:**

1. **Verify MCP configuration in Claude Code:**
```bash
# Check Claude Code MCP config
cat ~/.claude-code/mcp-config.json
```

Should include:
```json
{
  "mcpServers": {
    "aistack": {
      "command": "npx",
      "args": ["@blackms/aistack", "mcp", "start"],
      "cwd": "/path/to/your/project"
    }
  }
}
```

2. **Test manually:**
```bash
cd /path/to/your/project
npx @blackms/aistack mcp start
# Should see: MCP server listening on stdio
```

3. **Restart Claude Code**

### MCP Tools Not Available

**Problem:**
MCP server starts but tools not visible in Claude Code

**Solution:**
```bash
# 1. Verify tools are registered
npx @blackms/aistack mcp start --verbose

# Should list all 36 tools

# 2. Check Claude Code integration
# In Claude Code, type: "List available MCP tools"
# Should include aistack tools

# 3. Restart Claude Code MCP connection
# Claude Code > Command Palette > "Reload MCP Servers"
```

---

## Provider Errors

### Anthropic API Key Invalid

**Problem:**
```
Error: Invalid API key
Status: 401 Unauthorized
```

**Solution:**
```bash
# 1. Verify key is correct
echo $ANTHROPIC_API_KEY
# Should start with: sk-ant-api03-

# 2. Check key in Anthropic Console
# https://console.anthropic.com/settings/keys

# 3. Generate new key if needed

# 4. Update environment variable
export ANTHROPIC_API_KEY="sk-ant-api03-NEW-KEY"
```

### OpenAI Rate Limit

**Problem:**
```
Error: Rate limit exceeded
Status: 429 Too Many Requests
```

**Solution:**
```bash
# 1. Check your rate limits in OpenAI dashboard
# https://platform.openai.com/account/rate-limits

# 2. Add retry logic to config
{
  "agents": {
    "retryAttempts": 5,
    "retryDelay": 2000
  }
}

# 3. Reduce concurrent agents
{
  "agents": {
    "maxConcurrent": 3
  }
}

# 4. Upgrade OpenAI tier if needed
```

### Ollama Connection Refused

**Problem:**
```
Error: connect ECONNREFUSED 127.0.0.1:11434
```

**Solution:**
```bash
# 1. Check if Ollama is running
curl http://localhost:11434/api/tags

# 2. If not running, start Ollama
ollama serve

# 3. Verify model is pulled
ollama list
ollama pull llama3.2

# 4. Check baseUrl in config
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434",
      "model": "llama3.2"
    }
  }
}
```

### Provider Timeout

**Problem:**
```
Error: Request timeout after 30000ms
```

**Solution:**
```json
{
  "agents": {
    "defaultTimeout": 120
  }
}
```

Or for specific requests:
```typescript
const response = await provider.chat(messages, {
  timeout: 120000  // 120 seconds
});
```

---

## Memory Issues

### Database Locked

**Problem:**
```
Error: SQLITE_BUSY: database is locked
```

**Solution:**
```bash
# 1. Check for other processes using database
lsof ./data/aistack.db

# 2. Close other connections

# 3. Increase timeout
{
  "memory": {
    "options": {
      "timeout": 10000
    }
  }
}

# 4. As last resort, restart
npx @blackms/aistack mcp start
```

### FTS5 Not Available

**Problem:**
```
Error: no such module: fts5
```

**Solution:**
```bash
# Check SQLite version
sqlite3 --version
# Should be 3.9.0 or higher with FTS5

# macOS: Update SQLite
brew upgrade sqlite3

# Linux: Install from source or package manager
sudo apt-get install sqlite3 libsqlite3-dev

# Verify FTS5 is available
echo "CREATE VIRTUAL TABLE test USING fts5(content);" | sqlite3 test.db
rm test.db
```

### Memory Search Returns No Results

**Problem:**
```javascript
await memory.search("test query");
// Returns: { count: 0, results: [] }
```

**Solution:**
```javascript
// 1. Check if data exists
const all = await memory.list({ limit: 100 });
console.log('Total entries:', all.length);

// 2. Check namespace
await memory.search("test query", {
  namespace: "default"  // Specify namespace
});

// 3. Try exact key lookup
await memory.get("exact-key", "namespace");

// 4. Check FTS query syntax
await memory.search("test AND query");  // AND operator
await memory.search("\"exact phrase\"");  // Exact phrase
```

### Vector Search Not Working

**Problem:**
```javascript
await memory.search("query", { useVector: true });
// Falls back to FTS
```

**Solution:**
```json
// 1. Verify vector search is enabled
{
  "memory": {
    "vectorSearch": {
      "enabled": true,
      "provider": "openai"
    }
  }
}

// 2. Check embeddings were generated
// When storing:
await memory.store("key", "content", {
  generateEmbedding: true
});

// 3. Verify provider has embed() method
// OpenAI and Ollama support embeddings
// Anthropic does not (use OpenAI for embeddings)
```

---

## Agent Problems

### Agent Spawn Fails

**Problem:**
```
Error: Failed to spawn agent: Invalid agent type
```

**Solution:**
```javascript
// 1. Check valid agent types
import { listAgentTypes } from '@blackms/aistack';
console.log(listAgentTypes());
// Returns: ['coder', 'researcher', 'tester', ...]

// 2. Use correct type name
spawnAgent('coder', { name: 'my-coder' });
// Not: 'code', 'coding', 'programmer'
```

### Agent Stuck in Running State

**Problem:**
Agent status shows "running" but no response

**Solution:**
```bash
# 1. Check agent status
npx @blackms/aistack agent status -n agent-name

# 2. Check for timeout issues
# Increase timeout in config
{
  "agents": {
    "defaultTimeout": 600
  }
}

# 3. Stop and respawn agent
npx @blackms/aistack agent stop -n agent-name
npx @blackms/aistack agent spawn -t coder -n agent-name
```

### Too Many Concurrent Agents

**Problem:**
```
Error: Maximum concurrent agents reached (10)
```

**Solution:**
```json
// Option 1: Increase limit
{
  "agents": {
    "maxConcurrent": 20
  }
}

// Option 2: Stop unused agents
```

```bash
npx @blackms/aistack agent list
npx @blackms/aistack agent stop -n unused-agent
```

---

## GitHub Integration

### gh CLI Not Found

**Problem:**
```
Error: gh command not found
```

**Solution:**
```bash
# macOS
brew install gh

# Linux
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh

# Windows
winget install --id GitHub.cli

# Authenticate
gh auth login
```

### GitHub API Rate Limit

**Problem:**
```
Error: API rate limit exceeded
```

**Solution:**
```bash
# 1. Check rate limit status
gh api rate_limit

# 2. Use authenticated requests (higher limit)
gh auth login

# 3. Wait for rate limit reset
# Or use personal access token

# In config:
{
  "github": {
    "enabled": true,
    "token": "${GITHUB_TOKEN}"
  }
}
```

---

## Performance Issues

### Slow Memory Search

**Problem:**
Search takes several seconds on large databases

**Solution:**
```json
// 1. Enable vector search for semantic queries
{
  "memory": {
    "vectorSearch": {
      "enabled": true,
      "provider": "openai"
    }
  }
}

// 2. Use smaller result limits
await memory.search("query", { limit: 10 });

// 3. Use namespaces to partition data
await memory.store("key", "content", {
  namespace: "specific-feature"
});

// 4. Vacuum database periodically
sqlite3 ./data/aistack.db "VACUUM;"
```

### High Memory Usage

**Problem:**
Process uses excessive RAM

**Solution:**
```json
// 1. Limit concurrent agents
{
  "agents": {
    "maxConcurrent": 5
  }
}

// 2. Use smaller models
{
  "providers": {
    "openai": {
      "model": "gpt-4o-mini"  // Instead of gpt-4o
    }
  }
}

// 3. Clean up old sessions
DELETE FROM sessions WHERE ended_at < datetime('now', '-7 days');
```

---

## Error Messages

### Common Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `ENOENT` | File not found | Check file path |
| `EACCES` | Permission denied | Fix file permissions |
| `EADDRINUSE` | Port in use | Change port or kill process |
| `ECONNREFUSED` | Connection refused | Check service is running |
| `SQLITE_BUSY` | Database locked | Close other connections |
| `401` | Authentication failed | Check API key |
| `429` | Rate limit exceeded | Reduce requests or upgrade |
| `500` | Internal server error | Check logs |

### Debug Mode

Enable debug logging:

```bash
# CLI
npx @blackms/aistack --verbose mcp start

# Environment variable
export LOG_LEVEL=debug
npx @blackms/aistack mcp start

# Programmatic
import { setLogLevel } from '@blackms/aistack';
setLogLevel('debug');
```

### Log Files

```bash
# Check logs
tail -f ~/.aistack/logs/aistack.log

# Or use system journal (Linux)
journalctl -u aistack -f
```

---

## Getting Help

### Check Documentation

- [Installation](Installation)
- [Configuration Guide](Configuration-Guide)
- [API Reference](../MCP-Tools-Reference/Tools-Overview)

### Community Support

- **GitHub Issues**: https://github.com/blackms/aistack/issues
- **Discussions**: https://github.com/blackms/aistack/discussions

### Reporting Bugs

Include:
1. aistack version: `npx @blackms/aistack --version`
2. Node version: `node --version`
3. Operating system
4. Configuration (redact API keys!)
5. Full error message and stack trace
6. Steps to reproduce

---

**Related:**
- [Installation](Installation)
- [Configuration Guide](Configuration-Guide)
- [Error Codes](../Reference/Error-Codes)
