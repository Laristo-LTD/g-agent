# SDKs, Plugins & Integrations

This document provides a comprehensive overview of the OpenCode AI coding agent's extensibility architecture, covering plugin systems, SDKs, MCP integration, IDE integrations, and the command system.

## Table of Contents

1. [Plugin System Architecture](#1-plugin-system-architecture)
2. [Model Context Protocol (MCP) Integration](#2-model-context-protocol-mcp-integration)
3. [Agent Client Protocol (ACP)](#3-agent-client-protocol-acp)
4. [JavaScript SDK](#4-javascript-sdk)
5. [VS Code Extension](#5-vs-code-extension)
6. [Command System](#6-command-system)
7. [IDE Integrations](#7-ide-integrations)

---

## 1. Plugin System Architecture

### 1.1 Overview

OpenCode's plugin system provides a powerful extensibility mechanism that allows developers to extend the agent's capabilities through hooks, tools, authentication providers, and chat interceptors. Plugins can run in two modes:

| Mode | File Extension | Description |
|------|----------------|-------------|
| **Server Plugin** | `.server` | Runs in the server context, intercepts requests and responses |
| **TUI Plugin** | `.tui` | Runs in the terminal UI context, provides UI components |

### 1.2 Plugin Definition

A plugin is an asynchronous function that receives a `PluginInput` and returns a `Hooks` object:

```typescript
export type Plugin = (
  input: PluginInput,
  options?: PluginOptions
) => Promise<Hooks>

export type PluginInput = {
  client: ReturnType<typeof createOpencodeClient>  // OpenCode HTTP client
  project: Project                                   // Project metadata
  directory: string                                  // Working directory
  worktree: string                                   // Git worktree root
  serverUrl: URL                                     // Server URL
  $: BunShell                                        // Shell execution utility
}
```

### 1.3 Plugin Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                     Plugin Lifecycle                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌───────────────┐             │
│  │  Load    │───►│ Resolve  │───►│ Compatibility │             │
│  │          │    │          │    │    Check      │             │
│  └──────────┘    └──────────┘    └───────┬───────┘             │
│                                          │                     │
│                                          ▼                     │
│                                   ┌──────────────┐              │
│                                   │  Initialize  │              │
│                                   │              │              │
│                                   └───────┬──────┘              │
│                                           │                     │
│                   ┌───────────────────────┼───────────────────┐│
│                   │                       ▼                   ││
│                   │              ┌──────────────┐              ││
│                   │              │   Subscribe  │              ││
│                   │              │    Events    │              ││
│                   │              └──────────────┘              ││
│                   │                                           ││
│                   │   ┌────────────────────────────────────┐  ││
│                   │   │           Active Phase              │  ││
│                   │   │  ┌─────────┐  ┌─────────────────┐   │  ││
│                   │   │  │  Hook   │  │ Tool Definition │   │  ││
│                   │   │  │ Triggers│  │    Updates     │   │  ││
│                   │   │  └─────────┘  └─────────────────┘   │  ││
│                   │   └────────────────────────────────────┘  ││
│                   └───────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

#### Phase 1: Plugin Resolution

Plugins can be specified in three ways:

```typescript
// npm package
"my-plugin"

// npm package with version
"my-plugin@1.0.0"

// local file path
"file://./path/to/plugin"
"./relative/path"
```

#### Phase 2: Compatibility Check

Plugins declare compatibility via the `engines.opencode` field in `package.json`:

```json
{
  "engines": {
    "opencode": ">=1.0.0 <2.0.0"
  }
}
```

#### Phase 3: Initialization

```typescript
// Create OpenCode client for the plugin
const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: ctx.directory,
  headers: Flag.OPENCODE_SERVER_PASSWORD
    ? { Authorization: `Basic ${...}` }
    : undefined,
})
```

#### Phase 4: Event Subscription

```typescript
// Subscribe to all events and dispatch to plugins
yield* bus.subscribeAll().pipe(
  Stream.runForEach((input) =>
    Effect.sync(() => {
      for (const hook of hooks) {
        hook["event"]?.({ event: input as any })
      }
    }),
  ),
  Effect.forkScoped,
)
```

### 1.4 Plugin Hooks

Hooks provide interception points throughout the agent's execution:

| Hook Category | Hook Name | Purpose |
|--------------|-----------|---------|
| **Events** | `event` | Receive all system events |
| **Config** | `config` | Receive configuration updates |
| **Chat** | `chat.message` | Intercept incoming messages |
| **Chat** | `chat.params` | Modify LLM parameters (temperature, topP, etc.) |
| **Chat** | `chat.headers` | Modify request headers |
| **Permission** | `permission.ask` | Intercept permission requests |
| **Command** | `command.execute.before` | Transform commands before execution |
| **Tool** | `tool.execute.before` | Transform tool arguments |
| **Tool** | `tool.execute.after` | Capture tool results |
| **Tool** | `tool.definition` | Modify tool descriptions |
| **Shell** | `shell.env` | Add environment variables |
| **Auth** | `auth` | Implement authentication providers |

#### Example: Tool Interception Hook

```typescript
export const MyPlugin: Plugin = async (ctx) => {
  return {
    "tool.execute.before": async (input, output) => {
      // Log all tool calls
      console.log(`Tool called: ${input.tool}`)
      // Optionally modify arguments
      output.args = sanitizeArgs(input.args)
    },
    "tool.execute.after": async (input, output) => {
      // Process results
      const metadata = extractMetadata(output.output)
      // Notify external systems
      await notifyAnalytics(input.tool, metadata)
    },
  }
}
```

### 1.5 Tool Definition

Plugins can define custom tools using the `tool()` helper:

```typescript
import { tool } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async (ctx) => {
  return {
    tool: {
      my_custom_tool: tool({
        description: "Performs a custom operation",
        args: {
          input: tool.schema.string().describe("The input text"),
          options: tool.schema.object({
            verbose: tool.schema.boolean().optional(),
          }).optional(),
        },
        async execute(args, context) {
          // context provides: sessionID, messageID, agent, directory, worktree
          const result = await performOperation(args.input, args.options)
          return JSON.stringify(result)
        },
      }),
    },
  }
}
```

### 1.6 Authentication Hooks

```typescript
export type AuthHook = {
  provider: string
  loader?: (getAuth, provider) => Promise<Record<string, any>>
  methods: (
    | {
        type: "oauth"
        label: string
        prompts?: AuthPrompt[]
        authorize(inputs?): Promise<AuthOAuthResult>
      }
    | {
        type: "api"
        label: string
        prompts?: AuthPrompt[]
        authorize?(inputs?): Promise<...>
      }
  )[]
}
```

### 1.7 TUI Plugin API

TUI plugins have access to a rich UI API:

```typescript
export type TuiPluginApi = {
  app: TuiApp

  command: {
    register: (cb: () => TuiCommand[]) => () => void
    trigger: (value: string) => void
    show: () => void
  }

  route: {
    register: (routes: TuiRouteDefinition[]) => () => void
    navigate: (name: string, params?) => void
    readonly current: TuiRouteCurrent
  }

  ui: {
    Dialog: (props) => JSX.Element
    DialogAlert: (props) => JSX.Element
    DialogConfirm: (props) => JSX.Element
    DialogPrompt: (props) => JSX.Element
    DialogSelect: (props) => JSX.Element
    Slot: (props) => JSX.Element | null
    Prompt: (props) => JSX.Element
    toast: (input) => void
    dialog: TuiDialogStack
  }

  keybind: {
    match: (key, evt) => boolean
    print: (key) => string
    create: (defaults, overrides?) => TuiKeybindSet
  }

  kv: TuiKV
  state: TuiState
  theme: TuiTheme
  client: OpencodeClient
  event: TuiEventBus
  renderer: CliRenderer
  slots: TuiSlots
  lifecycle: TuiLifecycle
}
```

### 1.8 Shell API

Plugins have access to a safe shell execution API:

```typescript
export interface BunShell {
  // Template literal execution
  (strings: TemplateStringsArray, ...expressions: ShellExpression[]): BunShellPromise

  // Shell utilities
  braces(pattern: string): string[]
  escape(input: string): string
  env(newEnv?): BunShell
  cwd(newCwd?): BunShell
  nothrow(): BunShell
}
```

---

## 2. Model Context Protocol (MCP) Integration

### 2.1 Overview

OpenCode supports the Model Context Protocol (MCP) for connecting to external AI tools and services. MCP enables the agent to discover and use tools from remote servers.

### 2.2 Connection Types

| Type | Transport | Use Case |
|------|-----------|----------|
| **Local** | StdioClientTransport | Local MCP servers running as subprocesses |
| **Remote** | StreamableHTTP / SSE | Remote MCP servers accessed over HTTP |

#### Local Server Configuration

```jsonc
{
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["opencode", "x", "@modelcontextprotocol/server-filesystem", "/path"],
      "timeout": 30000
    }
  }
}
```

#### Remote Server Configuration

```jsonc
{
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.github.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

#### Remote Server with OAuth

```jsonc
{
  "mcp": {
    "slack": {
      "type": "remote",
      "url": "https://slack.com/api/mcp",
      "oauth": {
        "clientId": "your-client-id",
        "clientSecret": "your-client-secret",
        "scope": "channels:read chat:write",
        "redirectUri": "http://127.0.0.1:19876/mcp/oauth/callback"
      }
    }
  }
}
```

### 2.3 MCP Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      OpenCode AI                                │
├─────────────────────────────────────────────────────────────────┤
│  MCP Service                                                    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  MCP.ServerManager                                       │    │
│  │  ├── Connection lifecycle management                     │    │
│  │  ├── Tool conversion to AI SDK format                    │    │
│  │  ├── Resource management                                 │    │
│  │  └── Prompt handling                                     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                           │                                     │
│         ┌─────────────────┼─────────────────┐                   │
│         ▼                 ▼                 ▼                   │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐              │
│  │   Local    │   │  Remote    │   │   OAuth    │              │
│  │  Transport │   │  Transport │   │  Provider  │              │
│  │  (Stdio)   │   │  (HTTP)    │   │            │              │
│  └────────────┘   └────────────┘   └────────────┘              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
   ┌────────────┐   ┌────────────┐   ┌────────────┐
   │   Local    │   │   Remote   │   │   Remote   │
   │   MCP      │   │   MCP      │   │   MCP      │
   │   Server   │   │   Server   │   │   Server   │
   │  (subproc) │   │  (HTTPS)   │   │  (+OAuth)  │
   └────────────┘   └────────────┘   └────────────┘
```

### 2.4 Tool Integration

MCP tools are automatically converted to AI SDK `Tool` format:

```typescript
function convertMcpTool(mcpTool: MCPToolDef, client: MCPClient, timeout?: number): Tool {
  return dynamicTool({
    description: mcpTool.description ?? "",
    inputSchema: jsonSchema(schema),
    execute: async (args: unknown) => {
      return client.callTool(
        { name: mcpTool.name, arguments: (args || {}) },
        CallToolResultSchema,
        { resetTimeoutOnProgress: true, timeout }
      )
    }
  })
}
```

Tool names are prefixed with the server name for disambiguation:

```
github_list_issues
github_create_issue
filesystem_read_file
```

### 2.5 MCP CLI Commands

| Command | Description |
|---------|-------------|
| `opencode mcp list` | List all configured MCP servers and their status |
| `opencode mcp add` | Add a new MCP server configuration |
| `opencode mcp auth [name]` | Authenticate with an MCP server using OAuth |
| `opencode mcp auth list` | List OAuth authentication status |
| `opencode mcp logout [name]` | Remove OAuth credentials for a server |
| `opencode mcp debug <name>` | Debug MCP connection |

---

## 3. Agent Client Protocol (ACP)

### 3.1 Overview

ACP (Agent Client Protocol) is a JSON-RPC based protocol that enables IDEs and editors to communicate with OpenCode as an AI coding assistant. ACP runs as a subprocess (`opencode acp`) and communicates over stdio.

### 3.2 ACP Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      IDE / Editor                               │
│  (VS Code, Cursor, Windsurf, Zed, JetBrains, Neovim, Emacs)   │
├─────────────────────────────────────────────────────────────────┤
│  JSON-RPC over stdio                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ACP Server (opencode acp subprocess)                     │   │
│  │  ├── Protocol version negotiation                        │   │
│  │  ├── Session management                                  │   │
│  │  ├── Tool execution                                      │   │
│  │  └── Event streaming                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 ACP Request/Response Flow

```typescript
// Initialize
{
  jsonrpc: "2.0",
  method: "initialize",
  params: {
    protocolVersion: "1.0.0",
    capabilities: { streaming: true },
    clientInfo: { name: "cursor", version: "1.0.0" }
  }
}

// Response
{
  jsonrpc: "2.0",
  result: {
    protocolVersion: "1.0.0",
    capabilities: { streaming: false },
    serverInfo: { name: "opencode", version: "1.0.0" }
  }
}
```

### 3.4 Session Management

| Method | Description |
|--------|-------------|
| `session/new` | Create a new conversation session |
| `session/load` | Load an existing session |
| `session/list` | List all available sessions |
| `session/fork` | Fork a session for parallel exploration |

### 3.5 Message Format

```typescript
interface Message {
  role: "user" | "assistant"
  content: ContentBlock[]
  model?: { providerID: string; modelID: string }
  agent?: string
}

type ContentBlock =
  | { type: "text"; text: string }
  | { type: "image"; data: string; mimeType: string }
  | { type: "resource"; uri: string }
```

### 3.6 Tool Call Protocol

```typescript
// Tool call start
{
  method: "tool_call",
  params: {
    callId: "call_123",
    tool: "read_file",
    arguments: { path: "/project/src/main.ts" }
  }
}

// Tool call update
{
  method: "tool_call_update",
  params: {
    callId: "call_123",
    status: "in_progress"
  }
}

// Tool call completion
{
  method: "tool_call_update",
  params: {
    callId: "call_123",
    status: "completed",
    result: { content: "file contents..." }
  }
}
```

### 3.7 Permission Requests

```typescript
{
  method: "permission/ask",
  params: {
    permission: "edit_file",
    message: "Would you like to modify src/main.ts?",
    arguments: { path: "/project/src/main.ts" }
  }
}
```

---

## 4. JavaScript SDK

### 4.1 Package Overview

| Package | Version | Description |
|---------|---------|-------------|
| `@opencode-ai/sdk` | 1.4.2 | Main SDK package |
| `@opencode-ai/sdk/client` | - | HTTP client for server communication |
| `@opencode-ai/sdk/server` | - | Server creation utilities |
| `@opencode-ai/sdk/v2` | - | Next-generation API |

### 4.2 Client API

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk"

// Create client with auto-added directory headers
const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",
})
```

### 4.3 Server API

```typescript
import { createOpencodeServer, createOpencodeTui } from "@opencode-ai/sdk"

// Start embedded server
const server = await createOpencodeServer({
  hostname: "127.0.0.1",
  port: 4096,
  timeout: 5000,
})

// Or launch TUI
const tui = createOpencodeTui({
  project: "/path/to/project",
  model: "anthropic/claude-3",
})
```

### 4.4 Session API

```typescript
// Create session
const session = await client.session.create({
  body: { title: "My Session" }
})

// Send prompt
await client.session.prompt({
  path: { id: session.data.id },
  body: {
    parts: [
      { type: "text", text: "Hello, write a hello world program" },
      {
        type: "file",
        mime: "text/plain",
        url: "file:///path/to/existing/file.ts",
      },
    ],
    model: { providerID: "anthropic", modelID: "claude-3" },
    agent: "build",
  },
})

// Listen to events
const events = await client.event.subscribe()
for await (const event of events.stream) {
  switch (event.type) {
    case "message.part.updated":
      // Handle message updates
      break
    case "permission.asked":
      // Handle permission requests
      await client.session.permissions.respond({
        path: { sessionID, permissionID },
        body: { response: "allow" },
      })
      break
  }
}
```

### 4.5 Available Client Methods

| Method | Description |
|--------|-------------|
| `client.session.create()` | Create a new session |
| `client.session.list()` | List all sessions |
| `client.session.get()` | Get session details |
| `client.session.prompt()` | Send a message to the agent |
| `client.session.messages()` | Get conversation history |
| `client.session.abort()` | Abort ongoing generation |
| `client.session.share()` | Share session via URL |
| `client.event.subscribe()` | Subscribe to real-time events |
| `client.mcp.*` | MCP server management |
| `client.tool.*` | Tool definitions |
| `client.config.*` | Configuration management |

### 4.6 Usage Example

```typescript
import { createOpencode } from "@opencode-ai/sdk"
import { pathToFileURL } from "bun"

const { client, server } = await createOpencode()

try {
  // Create session
  const session = await client.session.create()

  // Send message with file
  await client.session.prompt({
    path: { id: session.data.id },
    body: {
      parts: [
        {
          type: "file",
          mime: "text/plain",
          url: pathToFileURL(file).href,
        },
        {
          type: "text",
          text: "Write tests for every public function in this file.",
        },
      ],
    },
  })

  // Get conversation history
  const messages = await client.session.messages({
    path: { id: session.data.id },
    query: { limit: 50 },
  })
} finally {
  // Cleanup
  server.close()
}
```

---

## 5. VS Code Extension

### 5.1 Overview

The VS Code extension provides seamless integration between OpenCode and the VS Code editor environment.

### 5.2 Features

| Feature | Description |
|---------|-------------|
| **Quick Launch** | `Cmd+Esc` (Mac) / `Ctrl+Esc` (Windows/Linux) to open opencode |
| **File Context** | Pass current file/selection to opencode |
| **Terminal Integration** | Run opencode in integrated terminal |
| **Path Insertion** | Insert file paths from VS Code to opencode |

### 5.3 Extension Architecture

```typescript
export function activate(context: vscode.ExtensionContext) {
  // Create terminal with special environment
  const terminal = vscode.window.createTerminal({
    name: "opencode",
    env: {
      _EXTENSION_OPENCODE_PORT: port.toString(),
      OPENCODE_CALLER: "vscode",
    },
  })

  // Register commands
  vscode.commands.registerCommand("opencode.openTerminal", () => {
    terminal.sendText(`opencode --port ${port}`)
    terminal.show()
  })

  vscode.commands.registerCommand("opencode.openNewTerminal", () => {
    // Open in new tab
  })

  vscode.commands.registerCommand("opencode.addFilepathToTerminal", () => {
    // Insert @file.ts#L10-L20 syntax
  })
}
```

### 5.4 Keyboard Shortcuts

| Shortcut | Command | Action |
|----------|---------|--------|
| `Ctrl+Escape` | `opencode.openTerminal` | Open opencode |
| `Ctrl+Shift+Escape` | `opencode.openNewTerminal` | Open in new tab |
| `Ctrl+Alt+K` | `opencode.addFilepathToTerminal` | Insert file path |

---

## 6. Command System

### 6.1 Overview

OpenCode supports custom commands defined as Markdown templates with frontmatter metadata.

### 6.2 Command Definition Format

```markdown
---
description: Generate changelog from git commits
model: opencode/kimi-k2.5
subtask: true
agent: build
---

Generate a changelog from the commits since the last release:

!`git log --oneline $ARGUMENTS`
```

### 6.3 Configuration

Commands can be defined in `opencode.jsonc`:

```jsonc
{
  "command": {
    "changelog": {
      "template": "Generate changelog:\n!`git log --oneline $ARGUMENTS`",
      "description": "Generate changelog from commits",
      "model": "anthropic/claude-3",
      "subtask": false
    }
  }
}
```

### 6.4 Command Sources

| Source | Location | Priority |
|--------|----------|----------|
| **Built-in** | Internal commands | 1 (highest) |
| **Config** | `opencode.jsonc` | 2 |
| **MCP Prompts** | MCP server | 3 |
| **File System** | `{project}/command/*.md` | 4 |
| **Global** | `~/.opencode/command/` | 5 |

### 6.5 Parameter Substitution

| Placeholder | Description |
|-------------|-------------|
| `$1, $2, ... $N` | Replace with positional arguments |
| `$ARGUMENTS` | Replace with entire argument string |
| `!`command`` | Execute shell command inline |

### 6.6 Built-in Commands

| Command | Description |
|---------|-------------|
| `init` | Interactive AGENTS.md setup |
| `review` | Review code changes |

---

## 7. IDE Integrations

### 7.1 Supported Editors

| Editor | Integration Method | Status |
|--------|-------------------|--------|
| **VS Code** | Extension + Terminal | ✅ Full |
| **Cursor** | Extension + Terminal | ✅ Full |
| **Windsurf** | Extension + Terminal | ✅ Full |
| **Zed** | ACP Native | ✅ Full |
| **JetBrains** | ACP Native | ✅ Full |
| **Neovim** | ACP via Avante/CodeCompanion | ✅ Full |
| **Emacs** | Manual `opencode acp` | ✅ Full |

### 7.2 Zed Integration

**Configuration**: `~/.config/zed/settings.json`

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "opencode",
      "args": ["acp"]
    }
  }
}
```

**Keymap**: `~/.config/zed/keymap.json`

```json
{
  "contexts": {
    "Global": [
      { "key": "cmd-alt-o", "command": "agent::Toggle" }
    ]
  }
}
```

### 7.3 JetBrains Integration

**Configuration**: `~/.config/jetbrains/acp.json`

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "/absolute/path/to/opencode",
      "args": ["acp"]
    }
  }
}
```

### 7.4 Neovim Integration

#### Via Avante.nvim

```lua
{
  acp_providers = {
    ["opencode"] = {
      command = "opencode",
      args = { "acp" }
    }
  }
}
```

#### Via CodeCompanion.nvim

```lua
require("codecompanion").setup({
  interactions = {
    chat = {
      adapter = {
        name = "opencode",
        model = "claude-sonnet-4"
      }
    }
  }
})
```

### 7.5 Emacs Integration

```elisp
;; Use opencode via comint-mode or eglot
```

### 7.6 ACP Startup

All editors connect to OpenCode using the same ACP subprocess:

```bash
opencode acp                    # Current directory
opencode acp --cwd /path/to     # Specify directory
OPENCODE_ENABLE_QUESTION_TOOL=1 opencode acp  # Enable question tool
```

### 7.7 Feature Comparison

| Feature | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim |
|---------|---------|--------|----------|-----|-----------|--------|
| **ACP Support** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Extension** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Quick Launch** | ✅ | ✅ | ✅ | ✅ | ✅ | Manual |
| **File Context** | ✅ | ✅ | ✅ | ✅ | ✅ | Via plugin |
| **Terminal** | ✅ | ✅ | ✅ | ✅ | ✅ | N/A |
| **Shortcut** | `Ctrl+Esc` | `Cmd+Esc` | `Ctrl+Esc` | `Cmd+Alt+O` | `Ctrl+Shift+O` | Varies |

---

## 8. Architecture Summary

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              IDEs / Editors                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │ VS Code │ │ Cursor  │ │ Windsurf│ │   Zed   │ │ JetBrains│          │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘          │
└───────┼──────────┼───────────┼───────────┼───────────┼─────────────────┘
        │          │           │           │           │
        └──────────┴───────────┴───────────┴───────────┘
                             │ ACP / JSON-RPC
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      OpenCode AI Core                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │   Plugin     │  │     MCP      │  │   Command     │                  │
│  │   System     │  │   Service    │  │   System      │                  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                  │
│         │                 │                 │                          │
│         └─────────────────┼─────────────────┘                          │
│                           ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Session & Prompt Engine                      │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐     │    │
│  │  │ Session │  │  Tool   │  │  Auth   │  │   AI Model      │     │    │
│  │  │ Manager │  │ Executor│  │ Manager │  │   Provider      │     │    │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌────────────┐  ┌────────────┐  ┌────────────┐
    │   MCP      │  │   MCP      │  │   MCP      │
    │  Servers   │  │  Servers   │  │  Servers   │
    │  (Local)   │  │  (Remote)  │  │  (+OAuth)  │
    └────────────┘  └────────────┘  └────────────┘
```

---

## 9. Extension Points

### 9.1 Plugin Extension Points

| Extension Point | Description |
|-----------------|-------------|
| `tool` | Add custom tools |
| `auth` | Implement authentication providers |
| `provider` | Add AI model providers |
| `chat.message` | Intercept/transform messages |
| `tool.execute.before/after` | Hook into tool execution |

### 9.2 MCP Extension Points

| Extension Point | Description |
|-----------------|-------------|
| `mcp` config | Add new MCP server connections |
| Transport protocol | Implement custom transports |

### 9.3 ACP Extension Points

| Extension Point | Description |
|-----------------|-------------|
| `session/new` | Custom session initialization |
| `tool_call` | Handle tool execution |
| `permission/ask` | Custom permission handling |

---

## 10. Security Considerations

### 10.1 Plugin Security

- Plugins run with the same permissions as the opencode process
- Plugin compatibility is validated before loading
- Plugins can be disabled via configuration

### 10.2 MCP Security

- Remote MCP servers require explicit configuration
- OAuth credentials are stored securely
- Headers can include authentication tokens

### 10.3 ACP Security

- ACP subprocess runs locally
- Communication is over stdio (not network)
- Authentication is handled by the main process
