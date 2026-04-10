# Model Context Protocol (MCP) Integration

This document provides detailed documentation on OpenCode's MCP implementation, including available tools, resources, prompts, and extension methods.

## Table of Contents

1. [Protocol Overview](#1-protocol-overview)
2. [MCP Servers Configuration](#2-mcp-servers-configuration)
3. [Available MCP Tools](#3-available-mcp-tools)
4. [MCP Resources](#4-mcp-resources)
5. [MCP Prompts](#5-mcp-prompts)
6. [OAuth Authentication](#6-oauth-authentication)
7. [CLI Commands](#7-cli-commands)
8. [Extending MCP](#8-extending-mcp)

---

## 1. Protocol Overview

OpenCode implements the Model Context Protocol (MCP) to connect with external AI-powered tools and services. MCP enables:

- **Tool Discovery**: Automatic discovery of available tools from MCP servers
- **Resource Access**: Read resources from remote servers
- **Prompt Templates**: Use remote prompts as command templates
- **Standardized Communication**: JSON-RPC based communication

### 1.1 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     OpenCode AI                                  │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    MCP Service                           │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │   │
│  │  │   Server       │  │    Client     │  │    Auth     │  │   │
│  │  │   Manager      │◄─┤    Manager    │  │   Manager   │  │   │
│  │  └───────────────┘  └───────────────┘  └─────────────┘  │   │
│  └───────────────────────────┬───────────────────────────────┘   │
│                              │                                    │
│         ┌────────────────────┼────────────────────┐               │
│         ▼                    ▼                    ▼               │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐        │
│  │   Stdio     │      │  Streamable │      │    SSE      │        │
│  │  Transport  │      │    HTTP     │      │  Transport  │        │
│  │  (Local)     │      │  Transport  │      │  Transport  │        │
│  └─────────────┘      └─────────────┘      └─────────────┘        │
└───────────────────────────────┬───────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌─────────────┐          ┌─────────────┐          ┌─────────────┐
│    Local    │          │   Remote    │          │   Remote    │
│    MCP      │          │    MCP       │          │    MCP       │
│   Server    │          │   Server     │          │   Server     │
│             │          │  (OAuth)     │          │  (Token)     │
└─────────────┘          └─────────────┘          └─────────────┘
```

### 1.2 Transport Protocols

| Transport | Description | Use Case |
|-----------|-------------|----------|
| **Stdio** | Standard I/O pipes to subprocess | Local MCP servers |
| **StreamableHTTP** | HTTP with streaming support | Remote servers (preferred) |
| **SSE** | Server-Sent Events | Fallback for remote servers |

---

## 2. MCP Servers Configuration

### 2.1 Configuration Location

MCP servers are configured in `opencode.jsonc`:

```jsonc
{
  "mcp": {
    // Server configuration here
  }
}
```

### 2.2 Local Server Configuration

Local servers run as subprocesses using the Stdio transport:

```jsonc
{
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["opencode", "x", "@modelcontextprotocol/server-filesystem", "/home/user/projects"],
      "timeout": 30000
    },
    "brave-search": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-brave-search"],
      "environment": {
        "BRAVE_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"local"` | Yes | Connection type |
| `command` | `string[]` | Yes | Command and arguments to execute |
| `environment` | `Record<string, string>` | No | Environment variables |
| `timeout` | `number` | No | Request timeout in milliseconds |
| `enabled` | `boolean` | No | Enable/disable server |

### 2.3 Remote Server Configuration

Remote servers use HTTP-based transports:

```jsonc
{
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.github.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}",
        "Accept": "application/json"
      },
      "timeout": 30000
    },
    "slack": {
      "type": "remote",
      "url": "https://slack.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${SLACK_TOKEN}"
      }
    }
  }
}
```

#### Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"remote"` | Yes | Connection type |
| `url` | `string` | Yes | Server URL |
| `headers` | `Record<string, string>` | No | HTTP headers |
| `timeout` | `number` | No | Request timeout |
| `enabled` | `boolean` | No | Enable/disable server |
| `oauth` | `McpOAuthConfig` | No | OAuth configuration |

### 2.4 Remote Server with OAuth

```jsonc
{
  "mcp": {
    "slack": {
      "type": "remote",
      "url": "https://slack.com/api/mcp",
      "oauth": {
        "clientId": "your-client-id.apps.slack.com",
        "clientSecret": "your-client-secret",
        "scope": "channels:read chat:write groups:read",
        "redirectUri": "http://127.0.0.1:19876/mcp/oauth/callback"
      }
    }
  }
}
```

#### OAuth Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `clientId` | `string` | Yes | OAuth client ID |
| `clientSecret` | `string` | Yes | OAuth client secret |
| `scope` | `string` | Yes | OAuth scopes |
| `redirectUri` | `string` | Yes | OAuth redirect URI |

---

## 3. Available MCP Tools

### 3.1 Tool Naming Convention

Tools from MCP servers are prefixed with the server name:

```
{server_name}_{tool_name}
```

Examples:
- `github_list_issues`
- `github_create_issue`
- `filesystem_read_file`
- `brave_web_search`

### 3.2 Tool Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool Execution Flow                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. AI decides to call tool                                     │
│     │                                                           │
│     ▼                                                           │
│  2. Plugin hook: tool.execute.before                           │
│     │                                                           │
│     ▼                                                           │
│  3. Request permission if needed                                │
│     │                                                           │
│     ▼                                                           │
│  4. Execute tool via MCP client                                 │
│     │                                                           │
│     ▼                                                           │
│  5. Plugin hook: tool.execute.after                            │
│     │                                                           │
│     ▼                                                           │
│  6. Return result to AI                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Common MCP Servers

#### Filesystem Server

Provides file system operations:

```json
{
  "type": "local",
  "command": ["opencode", "x", "@modelcontextprotocol/server-filesystem", "/path"]
}
```

| Tool | Description |
|------|-------------|
| `filesystem_read_file` | Read file contents |
| `filesystem_write_file` | Write file contents |
| `filesystem_list_directory` | List directory contents |
| `filesystem_create_directory` | Create directory |
| `filesystem_move` | Move/rename file or directory |
| `filesystem_delete` | Delete file or directory |
| `filesystem_search` | Search for files |
| `filesystem_get_file_info` | Get file metadata |

#### Brave Search Server

Provides web search capabilities:

```json
{
  "type": "local",
  "command": ["npx", "-y", "@modelcontextprotocol/server-brave-search"],
  "environment": { "BRAVE_API_KEY": "..." }
}
```

| Tool | Description |
|------|-------------|
| `brave_web_search` | Search the web |
| `brave_local_search` | Local search (if available) |

#### GitHub Server

Provides GitHub API integration:

```json
{
  "type": "remote",
  "url": "https://api.github.com/mcp"
}
```

| Tool | Description |
|------|-------------|
| `github_list_issues` | List repository issues |
| `github_create_issue` | Create an issue |
| `github_update_issue` | Update an issue |
| `github_search_code` | Search code in repositories |
| `github_search_repositories` | Search repositories |
| `github_get_file_contents` | Get file from repository |
| `github_list_pull_requests` | List PRs |

### 3.4 MCP Tool Result Types

MCP tools can return different content types:

| Type | Description |
|------|-------------|
| `text` | Plain text response |
| `image` | Base64 encoded image |
| `resource` | Reference to a resource |

---

## 4. MCP Resources

### 4.1 Resource Overview

Resources provide read access to data from MCP servers. They are similar to files but can represent any data source.

### 4.2 Resource URI Format

```
{server_name}://{resource_path}
```

Examples:
- `github://owner/repo/README.md`
- `filesystem:///home/user/project/config.json`

### 4.3 Accessing Resources

Resources are automatically loaded when referenced in prompts:

```typescript
// In SDK
const resource = await client.mcp.readResource({
  serverName: "github",
  uri: "github://owner/repo/README.md"
})
```

### 4.4 Resource Types

| Type | MIME Type | Description |
|------|-----------|-------------|
| `text` | `text/plain` | Plain text |
| `json` | `application/json` | JSON data |
| `image` | `image/*` | Image data |
| `binary` | `application/octet-stream` | Binary data |

### 4.5 Resource Subscription

Some servers support resource subscriptions for live updates:

```typescript
// Subscribe to resource changes
client.mcp.subscribeResource({
  serverName: "github",
  uri: "github://owner/repo/status"
})
```

---

## 5. MCP Prompts

### 5.1 Prompt Overview

Prompts from MCP servers are automatically registered as commands in OpenCode.

### 5.2 Prompt Registration

Prompts appear as commands with the prefix `mcp:{server_name}:`:

```
mcp:github:create-pr-review
mcp:github:summarize-repo
```

### 5.3 Using MCP Prompts

Prompts are invoked like regular commands:

```
/mcp:github:create-pr-review owner=my-org repo=my-repo pr=123
```

### 5.4 Dynamic Prompt Arguments

MCP prompts can have required and optional arguments:

```typescript
interface MCPPrompt {
  name: string
  description: string
  arguments?: {
    name: string
    description: string
    required: boolean
  }[]
}
```

---

## 6. OAuth Authentication

### 6.1 OAuth Flow

OpenCode implements OAuth 2.0 for MCP servers that require authentication:

```
┌─────────────────────────────────────────────────────────────────┐
│                     OAuth Flow                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Start OAuth                                                 │
│     │                                                           │
│     ▼                                                           │
│  2. Open browser to authorization URL                          │
│     │                                                           │
│     ▼                                                           │
│  3. User grants permission                                      │
│     │                                                           │
│     ▼                                                           │
│  4. Receive authorization code                                  │
│     │                                                           │
│     ▼                                                           │
│  5. Exchange code for tokens                                    │
│     │                                                           │
│     ▼                                                           │
│  6. Store tokens securely                                      │
│     │                                                           │
│     ▼                                                           │
│  7. Use token for API requests                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 OAuth Provider Implementation

```typescript
export class McpOAuthProvider implements OAuthClientProvider {
  constructor(
    private mcpName: string,
    private serverUrl: string,
    private config: McpOAuthConfig,
    private callbacks: McpOAuthCallbacks
  ) {}

  // Get client information
  async clientInformation(): Promise<OAuthClientInformation | undefined>

  // Save client registration
  async saveClientInformation(info: OAuthClientInformationFull): Promise<void>

  // Get stored tokens
  async tokens(): Promise<OAuthTokens | undefined>

  // Save new tokens
  async saveTokens(tokens: OAuthTokens): Promise<void>

  // Redirect to authorization
  async redirectToAuthorization(authorizationUrl: URL): Promise<void>

  // Save code verifier for PKCE
  async saveCodeVerifier(codeVerifier: string): Promise<void>

  // Get OAuth state
  async state(): Promise<string>

  // Clear credentials
  async invalidateCredentials(type: "all" | "client" | "tokens"): Promise<void>
}
```

### 6.3 Callback Server

OpenCode runs a local callback server for OAuth redirects:

| Setting | Value |
|---------|-------|
| Port | 19876 |
| Path | `/mcp/oauth/callback` |
| Timeout | 5 minutes |

### 6.4 Token Storage

OAuth tokens are stored in `~/.opencode/mcp-auth.json`:

```json
{
  "github": {
    "tokens": {
      "access_token": "...",
      "refresh_token": "...",
      "expires_at": "2024-01-01T00:00:00Z"
    },
    "clientInfo": {
      "client_id": "...",
      "client_secret_encrypted": "..."
    }
  }
}
```

### 6.5 Starting OAuth

```bash
opencode mcp auth github
```

This will:
1. Start the callback server
2. Open browser for authorization
3. Handle the callback
4. Store credentials securely

---

## 7. CLI Commands

### 7.1 MCP Command Overview

| Command | Description |
|---------|-------------|
| `opencode mcp list` | List all MCP servers and their status |
| `opencode mcp add` | Add a new MCP server |
| `opencode mcp auth` | Authenticate with an MCP server |
| `opencode mcp auth list` | List OAuth authentication status |
| `opencode mcp logout` | Remove OAuth credentials |
| `opencode mcp debug` | Debug MCP connection |

### 7.2 List Servers

```bash
$ opencode mcp list

┌──────────────┬─────────────┬──────────┬─────────────────────┐
│ Name          │ Type        │ Status   │ Tools               │
├──────────────┼─────────────┼──────────┼─────────────────────┤
│ github        │ remote      │ ✅       │ 12 tools            │
│ filesystem    │ local       │ ✅       │ 8 tools             │
│ slack         │ remote       │ 🔒 needs_auth │ 5 tools     │
│ brave-search  │ local       │ ❌ failed│ -                   │
└──────────────┴─────────────┴──────────┴─────────────────────┘
```

### 7.3 Add Server

Interactive mode:

```bash
opencode mcp add
```

Non-interactive mode:

```bash
opencode mcp add github --type remote --url https://api.github.com/mcp
```

### 7.4 OAuth Authentication

```bash
# Authenticate with specific server
opencode mcp auth slack

# List auth status
opencode mcp auth list

# Remove credentials
opencode mcp logout slack
```

### 7.5 Debug Connection

```bash
# Debug specific server
opencode mcp debug github

# Output shows:
# - Connection attempts
# - Request/response logs
# - Error messages
```

---

## 8. Extending MCP

### 8.1 Creating a Custom MCP Server

#### Project Structure

```
my-mcp-server/
├── src/
│   ├── index.ts          # Main entry point
│   ├── tools/
│   │   ├── tool1.ts
│   │   └── tool2.ts
│   └── resources/
│       └── resource1.ts
├── package.json
└── tsconfig.json
```

#### Basic Implementation

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js"
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js"
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
  ListResourcesRequestSchema,
  ReadResourceRequestSchema,
} from "@modelcontextprotocol/sdk/types.js"

const server = new Server(
  {
    name: "my-mcp-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
      resources: {},
    },
  }
)

// List available tools
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "my_tool",
        description: "Performs a custom operation",
        inputSchema: {
          type: "object",
          properties: {
            input: {
              type: "string",
              description: "The input text",
            },
          },
          required: ["input"],
        },
      },
    ],
  }
})

// Handle tool calls
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params

  switch (name) {
    case "my_tool":
      const result = await performOperation(args.input)
      return {
        content: [
          {
            type: "text",
            text: JSON.stringify(result),
          },
        ],
      }

    default:
      throw new Error(`Unknown tool: ${name}`)
  }
})

// Start server
const transport = new StdioServerTransport()
await server.connect(transport)
```

### 8.2 Publishing Your Server

#### Option 1: npm Package

```bash
# Publish to npm
npm publish

# Users can then add:
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-server"]
    }
  }
}
```

#### Option 2: Local Development

```jsonc
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["node", "./path/to/my-mcp-server/dist/index.js"]
    }
  }
}
```

### 8.3 MCP SDK Reference

#### Server SDK

| Class/Function | Description |
|----------------|-------------|
| `Server` | Main MCP server class |
| `StdioServerTransport` | Transport for stdio communication |
| `StreamableHTTPServerTransport` | Transport for HTTP |
| `SSEServerTransport` | Transport for SSE |

#### Request Handlers

| Schema | Handler | Description |
|--------|---------|-------------|
| `ListToolsRequestSchema` | `list_tools()` | Return available tools |
| `CallToolRequestSchema` | `call_tool()` | Execute a tool |
| `ListResourcesRequestSchema` | `list_resources()` | List available resources |
| `ReadResourceRequestSchema` | `read_resource()` | Read a resource |
| `ListPromptsRequestSchema` | `list_prompts()` | List available prompts |
| `GetPromptRequestSchema` | `get_prompt()` | Get a prompt template |

#### Notification Handlers

| Schema | Handler | Description |
|--------|---------|-------------|
| `ToolListChangedNotification` | `on_tool_list_changed()` | Tools have changed |
| `ResourceListChangedNotification` | `on_resource_list_changed()` | Resources have changed |
| `RootsListChangedNotification` | `on_roots_list_changed()` | Root directories changed |

### 8.4 Tool Best Practices

1. **Descriptive Names**: Use `verb_noun` format (e.g., `create_file`, `search_code`)
2. **Clear Descriptions**: Explain what the tool does and its parameters
3. **Input Validation**: Validate all inputs before processing
4. **Error Handling**: Return meaningful error messages
5. **Progress Updates**: Use progress notifications for long operations
6. **Resource Cleanup**: Clean up resources after execution

### 8.5 Testing Your MCP Server

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js"
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js"

async function testServer() {
  const transport = new StdioClientTransport({
    command: "node",
    args: ["./dist/index.js"],
  })

  const client = new Client(
    { name: "test-client", version: "1.0.0" },
    { capabilities: {} }
  )

  await client.connect(transport)

  // List tools
  const tools = await client.request(
    { method: "tools/list" },
    ListToolsRequestSchema
  )
  console.log("Tools:", tools)

  // Call tool
  const result = await client.request(
    {
      method: "tools/call",
      params: {
        name: "my_tool",
        arguments: { input: "test" },
      },
    },
    CallToolRequestSchema
  )
  console.log("Result:", result)
}
```

---

## 9. Troubleshooting

### 9.1 Common Issues

| Issue | Cause | Solution |
|-------|-------|---------|
| Server not connecting | Wrong command | Verify command path |
| Tools not loading | Timeout | Increase timeout value |
| OAuth failing | Redirect URI mismatch | Check redirectUri config |
| Token expired | Refresh token not stored | Re-authenticate |
| Permission denied | Missing scopes | Update OAuth scopes |

### 9.2 Debug Mode

Enable debug logging:

```jsonc
{
  "logLevel": "DEBUG",
  "mcp": {
    "my-server": {
      "debug": true
    }
  }
}
```

### 9.3 Connection Testing

```bash
# Test connection manually
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | node ./my-server.js
```

---

## 10. Security Considerations

### 10.1 Credential Storage

- OAuth tokens are stored in `~/.opencode/mcp-auth.json`
- File permissions should be restricted to owner only
- Tokens are encrypted at rest

### 10.2 Network Security

- Remote servers should use HTTPS
- Validate server certificates
- Use token-based authentication

### 10.3 Input Sanitization

- Sanitize all tool inputs
- Validate file paths for filesystem operations
- Escape special characters in commands
