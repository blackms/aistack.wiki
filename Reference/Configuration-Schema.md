# Configuration Schema

Complete configuration schema reference.

---

## Full Schema

```typescript
interface AgentStackConfig {
  version: string;
  providers: ProvidersConfig;
  memory: MemoryConfig;
  agents: AgentsConfig;
  github: GitHubConfig;
  plugins: PluginsConfig;
  mcp: MCPConfig;
  auth: AuthConfig;
  hooks: HooksConfig;
}

interface ProvidersConfig {
  default: string;
  anthropic?: {
    apiKey: string;
    model?: string;
    maxTokens?: number;
    temperature?: number;
  };
  openai?: {
    apiKey: string;
    model?: string;
    maxTokens?: number;
    temperature?: number;
  };
  ollama?: {
    baseUrl: string;
    model?: string;
    maxTokens?: number;
    temperature?: number;
  };
}

interface MemoryConfig {
  path: string;
  defaultNamespace: string;
  vectorSearch?: {
    enabled: boolean;
    provider: 'openai' | 'ollama';
    model?: string;
    dimensions?: number;
  };
  options?: {
    verbose?: boolean;
    fileMustExist?: boolean;
    timeout?: number;
  };
}

interface AgentsConfig {
  maxConcurrent: number;
  defaultTimeout: number;
  retryAttempts?: number;
  retryDelay?: number;
}

interface GitHubConfig {
  enabled: boolean;
  useGhCli?: boolean;
  token?: string;
}

interface PluginsConfig {
  enabled: boolean;
  directory: string;
  autoload?: boolean;
}

interface MCPConfig {
  transport: 'stdio' | 'http';
  port?: number;
  host?: string;
  verbose?: boolean;
  timeout?: number;
}

interface AuthConfig {
  enabled: boolean;
  jwtSecret?: string;
  accessTokenExpiry?: string;
  refreshTokenExpiry?: string;
}

interface HooksConfig {
  sessionStart: boolean;
  sessionEnd: boolean;
  preTask: boolean;
  postTask: boolean;
}
```

## Example

```json
{
  "version": "1.0.0",
  "providers": {
    "default": "anthropic",
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}",
      "model": "claude-sonnet-4-20250514"
    }
  },
  "memory": {
    "path": "./data/aistack.db",
    "defaultNamespace": "default",
    "vectorSearch": {
      "enabled": true,
      "provider": "openai"
    }
  },
  "agents": {
    "maxConcurrent": 10,
    "defaultTimeout": 300
  },
  "github": {
    "enabled": true,
    "useGhCli": true
  },
  "plugins": {
    "enabled": true,
    "directory": "./plugins"
  },
  "mcp": {
    "transport": "stdio"
  },
  "auth": {
    "enabled": true,
    "jwtSecret": "${JWT_SECRET}"
  },
  "hooks": {
    "sessionStart": true,
    "sessionEnd": true,
    "preTask": true,
    "postTask": true
  }
}
```

---

**Related:**
- [Configuration Guide](../Getting-Started/Configuration-Guide)
