# Plugin Development Guide

This guide covers everything you need to know to create, develop, and distribute plugins for OpenCode AI.

## Table of Contents

1. [Plugin Overview](#1-plugin-overview)
2. [Plugin Structure](#2-plugin-structure)
3. [Plugin Entry Points](#3-plugin-entry-points)
4. [Plugin API Reference](#4-plugin-api-reference)
5. [Creating a New Plugin](#5-creating-a-new-plugin)
6. [Plugin Hooks](#6-plugin-hooks)
7. [Tool Development](#7-tool-development)
8. [Authentication Providers](#8-authentication-providers)
9. [TUI Plugins](#9-tui-plugins)
10. [Testing Plugins](#10-testing-plugins)
11. [Plugin Distribution](#11-plugin-distribution)

---

## 1. Plugin Overview

### 1.1 What is a Plugin?

Plugins are extension modules that extend OpenCode's capabilities through:

- **Custom Tools**: Add new AI-powered tools
- **Authentication**: Implement authentication providers
- **Chat Interceptors**: Modify message handling
- **Tool Hooks**: Intercept and transform tool execution
- **UI Components**: Add TUI (Terminal UI) components

### 1.2 Plugin Types

| Type | Extension | Context | Use Case |
|------|-----------|---------|----------|
| **Server Plugin** | `.server` | Server-side | Tools, auth, interceptors |
| **TUI Plugin** | `.tui` | Terminal UI | UI components, commands |

### 1.3 Plugin Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      OpenCode AI                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Plugin Manager                         │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │   │
│  │  │ Plugin  │  │ Plugin  │  │ Plugin  │  │ Plugin  │    │   │
│  │  │    1    │  │    2    │  │    3    │  │    N    │    │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘    │   │
│  └───────┼───────────┼────────────┼────────────┼──────────┘   │
│          │           │            │            │               │
│          └──────────┴────────────┴────────────┘               │
│                              │                                 │
│                              ▼                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Hook System                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │   Event   │  │   Tool   │  │   Chat   │              │   │
│  │  │  Handler  │  │  Handler │  │  Handler │              │   │
│  │  └──────────┘  └──────────┘  └──────────┘              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Plugin Structure

### 2.1 Minimum Plugin Structure

```
my-plugin/
├── package.json
├── src/
│   ├── index.ts          # Main entry point
│   └── tools/
│       └── my-tool.ts
├── dist/                  # Compiled output
└── tsconfig.json
```

### 2.2 package.json

```json
{
  "name": "my-opencode-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "exports": {
    ".": {
      "server": "./dist/index.js"
    }
  },
  "engines": {
    "opencode": ">=1.0.0 <2.0.0"
  },
  "dependencies": {
    "@opencode-ai/plugin": "workspace:*"
  }
}
```

### 2.3 TypeScript Configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "declaration": true
  },
  "include": ["src/**/*"]
}
```

---

## 3. Plugin Entry Points

### 3.1 Server Plugin Entry

```typescript
// src/index.ts
import { Plugin } from "@opencode-ai/plugin"
import { MyTool } from "./tools/my-tool"

export const server: Plugin = async (input, options) => {
  return {
    tool: {
      my_tool: MyTool,
    },
    // Add hooks here
  }
}
```

### 3.2 TUI Plugin Entry

```typescript
// src/tui.ts
import { TuiPlugin } from "@opencode-ai/plugin"

export const tui: TuiPlugin = async (api) => {
  return {
    commands: [
      {
        name: "my-command",
        description: "My custom command",
        execute: async () => {
          api.ui.toast("Hello from plugin!")
        },
      },
    ],
  }
}
```

### 3.3 Dual Export (Recommended)

```typescript
// src/index.ts
import { Plugin, TuiPlugin } from "@opencode-ai/plugin"
import { MyTool } from "./tools/my-tool"
import { MyTuiPlugin } from "./tui/my-tui-plugin"

// Server plugin export
export const server: Plugin = async (input, options) => {
  return {
    tool: {
      my_tool: MyTool,
    },
  }
}

// TUI plugin export
export const tui: TuiPlugin = async (api) => {
  return MyTuiPlugin(api)
}
```

---

## 4. Plugin API Reference

### 4.1 PluginInput

The input object passed to your plugin function:

```typescript
export type PluginInput = {
  // OpenCode HTTP client for API calls
  client: ReturnType<typeof createOpencodeClient>

  // Project information
  project: Project

  // Working directory path
  directory: string

  // Git worktree root
  worktree: string

  // Server URL
  serverUrl: URL

  // Shell execution utility
  $: BunShell
}
```

### 4.2 PluginOptions

Optional parameters for plugin initialization:

```typescript
export type PluginOptions = {
  // Enable debug mode
  debug?: boolean

  // Custom configuration
  config?: Record<string, unknown>
}
```

### 4.3 Hooks Interface

```typescript
export interface Hooks {
  // Event handling
  event?: (input: { event: Event }) => Promise<void>

  // Configuration updates
  config?: (input: Config) => Promise<void>

  // Tool definitions
  tool?: { [key: string]: ToolDefinition }

  // Authentication hooks
  auth?: AuthHook

  // Provider hooks
  provider?: ProviderHook

  // Chat hooks
  "chat.message"?: (input: ChatMessageInput, output: ChatMessageOutput) => Promise<void>
  "chat.params"?: (input: ChatParamsInput, output: ChatParamsOutput) => Promise<void>
  "chat.headers"?: (input: ChatHeadersInput, output: ChatHeadersOutput) => Promise<void>

  // Permission hooks
  "permission.ask"?: (input: Permission, output: PermissionOutput) => Promise<void>

  // Command hooks
  "command.execute.before"?: (input: CommandInput, output: CommandOutput) => Promise<void>

  // Tool hooks
  "tool.execute.before"?: (input: ToolExecuteInput, output: ToolExecuteOutput) => Promise<void>
  "tool.execute.after"?: (input: ToolExecuteAfterInput, output: ToolExecuteAfterOutput) => Promise<void>
  "tool.definition"?: (input: ToolDefinitionInput, output: ToolDefinitionOutput) => Promise<void>

  // Shell hooks
  "shell.env"?: (input: ShellEnvInput, output: ShellEnvOutput) => Promise<void>
}
```

---

## 5. Creating a New Plugin

### 5.1 Step 1: Initialize Project

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm install -D typescript @types/node
npm install @opencode-ai/plugin
```

### 5.2 Step 2: Create package.json

```json
{
  "name": "my-opencode-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "exports": {
    ".": {
      "server": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  },
  "engines": {
    "opencode": ">=1.0.0"
  }
}
```

### 5.3 Step 3: Create Plugin Code

```typescript
// src/index.ts
import { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin/tool"

// Define a custom tool
const myTool = tool({
  description: "Performs a custom operation with the given input",
  args: {
    input: tool.schema.string().describe("The input text to process"),
    options: tool.schema.object({
      verbose: tool.schema.boolean().optional(),
    }).optional(),
  },
  async execute(args, context) {
    // context provides: sessionID, messageID, agent, directory, worktree
    console.log(`Processing: ${args.input}`)

    // Perform operation
    const result = await performOperation(args.input, args.options)

    // Return result as string
    return JSON.stringify(result, null, 2)
  },
})

// Export plugin
export const server: Plugin = async (input, options) => {
  console.log(`Plugin initialized in: ${input.directory}`)

  return {
    tool: {
      my_custom_tool: myTool,
    },
  }
}
```

### 5.4 Step 4: Build Plugin

```bash
npm run build
```

### 5.5 Step 5: Install Plugin

Edit `opencode.jsonc`:

```jsonc
{
  "plugins": [
    "my-plugin"
    // or for local development:
    // "file://./path/to/my-plugin"
  ]
}
```

---

## 6. Plugin Hooks

### 6.1 Event Hook

Receive all system events:

```typescript
export const server: Plugin = async (input) => {
  return {
    event: async ({ event }) => {
      console.log("Event received:", event.type)
      // Handle different event types
      switch (event.type) {
        case "message.created":
          // New message
          break
        case "tool.started":
          // Tool execution started
          break
        case "tool.completed":
          // Tool execution completed
          break
      }
    },
  }
}
```

### 6.2 Chat Message Hook

Intercept and modify messages:

```typescript
export const server: Plugin = async (input) => {
  return {
    "chat.message": async ({ message, parts }, output) => {
      // Log all messages
      console.log("User message:", parts.map(p => p.text).join(""))

      // Optionally modify the message
      // output.message = modifiedMessage
      // output.parts = modifiedParts
    },
  }
}
```

### 6.3 Chat Parameters Hook

Modify LLM parameters:

```typescript
export const server: Plugin = async (input) => {
  return {
    "chat.params": async ({ agent, model }, output) => {
      // Increase temperature for creative tasks
      if (agent === "explore") {
        output.temperature = 0.9
      }

      // Reduce max tokens for quick responses
      if (model.modelID.includes("fast")) {
        output.maxOutputTokens = 500
      }
    },
  }
}
```

### 6.4 Tool Execute Hooks

```typescript
export const server: Plugin = async (input) => {
  return {
    "tool.execute.before": async ({ tool, args }, output) => {
      console.log(`Tool ${tool} called with:`, args)

      // Sanitize arguments
      output.args = sanitizeArgs(args)
    },

    "tool.execute.after": async ({ tool, title, output, metadata }, result) => {
      console.log(`Tool ${tool} completed:`, title)

      // Log to analytics
      await logToolUsage(tool, metadata)

      // Optionally modify output
      // result.title = modifiedTitle
      // result.output = modifiedOutput
    },
  }
}
```

### 6.5 Shell Environment Hook

Add environment variables to shell commands:

```typescript
export const server: Plugin = async (input) => {
  return {
    "shell.env": async ({ command }, output) => {
      // Add plugin-specific environment
      output.env.MY_PLUGIN_VAR = "value"
      output.env.PATH = `/custom/path:${output.env.PATH}`
    },
  }
}
```

---

## 7. Tool Development

### 7.1 Tool Definition Helper

The `tool()` helper provides a type-safe way to define tools:

```typescript
import { tool } from "@opencode-ai/plugin/tool"

const MyTool = tool({
  description: "Description of what the tool does",
  args: {
    // Required string argument
    requiredString: tool.schema.string().min(1).max(1000),

    // Optional number with default
    count: tool.schema.number().int().min(0).max(100).default(10),

    // Boolean flag
    verbose: tool.schema.boolean().optional(),

    // Enum selection
    format: tool.schema.enum(["json", "yaml", "xml"]).default("json"),

    // Array of strings
    tags: tool.schema.array(tool.schema.string()).optional(),

    // Nested object
    options: tool.schema.object({
      recursive: tool.schema.boolean().default(false),
      ignore: tool.schema.array(tool.schema.string()).optional(),
    }).optional(),
  },
  async execute(args, context) {
    // Implementation
    return "Result string"
  },
})
```

### 7.2 ToolContext

The execution context provides additional information:

```typescript
interface ToolContext {
  // Session information
  sessionID: string
  messageID: string

  // Execution context
  agent: string
  directory: string
  worktree: string

  // Abort signal for cancellation
  abort: AbortSignal

  // Helper methods
  metadata(input: { key: string; value: unknown }): void
  ask(input: AskInput): Promise<void>
}
```

### 7.3 Tool Result Types

```typescript
// Text result
return "Simple text result"

// JSON result
return JSON.stringify({ key: "value" })

// Structured result with metadata
context.metadata({
  key: "result_type",
  value: "custom_data"
})
return JSON.stringify({ data: "..." })
```

### 7.4 Async Operations

Tools can perform async operations:

```typescript
const fetchData = tool({
  description: "Fetch data from API",
  args: {
    url: tool.schema.string().url(),
  },
  async execute(args, context) {
    // Check for abort
    if (context.abort.signal.aborted) {
      throw new Error("Tool execution aborted")
    }

    try {
      const response = await fetch(args.url, {
        signal: context.abort.signal,
      })
      const data = await response.json()
      return JSON.stringify(data)
    } catch (error) {
      if (error.name === "AbortError") {
        throw new Error("Tool execution aborted")
      }
      throw error
    }
  },
})
```

---

## 8. Authentication Providers

### 8.1 AuthHook Structure

```typescript
export type AuthHook = {
  // Provider identifier
  provider: string

  // Optional loader function
  loader?: (getAuth, provider) => Promise<Record<string, any>>

  // Authentication methods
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

### 8.2 OAuth Example

```typescript
export const server: Plugin = async (input) => {
  return {
    auth: {
      provider: "my-api",

      // Optional: transform requests with auth
      async loader(getAuth, provider) {
        const auth = await getAuth()
        if (auth.type !== "oauth") return {}

        return {
          apiKey: auth.tokens.access_token,
          async fetch(request, init) {
            // Intercept and add auth headers
            init.headers = {
              ...init.headers,
              Authorization: `Bearer ${auth.tokens.access_token}`,
            }
            return fetch(request, init)
          },
        }
      },

      methods: [
        {
          type: "oauth",
          label: "Sign in with MyAPI",
          authorize: async () => {
            // Start OAuth flow
            const authUrl = buildOAuthUrl({
              clientId: process.env.MY_API_CLIENT_ID,
              redirectUri: "http://localhost:4096/oauth/callback",
              scope: "read write",
            })

            // Open browser
            await open(authUrl)

            // Wait for callback
            const code = await waitForCallback()
            return exchangeCodeForTokens(code)
          },
        },
        {
          type: "api",
          label: "Enter API Key manually",
          authorize: async () => {
            // Prompt user for API key
            return { type: "api", key: "user-provided-key" }
          },
        },
      ],
    },
  }
}
```

---

## 9. TUI Plugins

### 9.1 TUI Plugin API

TUI plugins have access to a rich UI API:

```typescript
export type TuiPluginApi = {
  app: TuiApp

  command: {
    register(cb: () => TuiCommand[]): () => void
    trigger(value: string): void
    show(): void
  }

  route: {
    register(routes: TuiRouteDefinition[]): () => void
    navigate(name: string, params?: object): void
    readonly current: TuiRouteCurrent
  }

  ui: {
    Dialog(props: DialogProps): JSX.Element
    DialogAlert(props: AlertProps): JSX.Element
    DialogConfirm(props: ConfirmProps): JSX.Element
    DialogPrompt(props: PromptProps): JSX.Element
    DialogSelect(props: SelectProps): JSX.Element
    Slot(props: SlotProps): JSX.Element | null
    Prompt(props: PromptProps): JSX.Element
    toast(input: ToastInput): void
    dialog: TuiDialogStack
  }

  keybind: {
    match(key: string, evt: KeyboardEvent): boolean
    print(key: string): string
    create(defaults: KeybindSet, overrides?: KeybindSet): TuiKeybindSet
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

### 9.2 TUI Plugin Example

```typescript
import { TuiPlugin } from "@opencode-ai/plugin"

export const tui: TuiPlugin = async (api) => {
  // Register custom commands
  const unregister = api.command.register(() => [
    {
      name: "my-plugin-command",
      description: "Run my plugin command",
      keys: ["ctrl+m"],
      execute: async () => {
        // Show confirmation dialog
        const confirmed = await api.ui.dialog.confirm({
          title: "Confirm",
          message: "Run my command?",
        })

        if (confirmed) {
          api.ui.toast("Running...")
          await runMyCommand()
          api.ui.toast("Done!")
        }
      },
    },
  ])

  // Register routes
  const unregisterRoutes = api.route.register([
    {
      name: "my-plugin-page",
      path: "/my-plugin",
      component: () => (
        <div>
          <h1>My Plugin</h1>
          <button onClick={() => api.route.navigate("/")}>Back</button>
        </div>
      ),
    },
  ])

  // Return cleanup functions
  return {
    cleanup: () => {
      unregister()
      unregisterRoutes()
    },
  }
}
```

### 9.3 Dialog Components

```typescript
// Alert
await api.ui.dialog.alert({
  title: "Warning",
  message: "This action cannot be undone",
})

// Confirm
const confirmed = await api.ui.dialog.confirm({
  title: "Delete",
  message: "Delete this file?",
  confirm: "Delete",
  cancel: "Cancel",
})

// Prompt
const name = await api.ui.dialog.prompt({
  title: "Enter name",
  placeholder: "Your name",
  defaultValue: "",
})

// Select
const selected = await api.ui.dialog.select({
  title: "Choose option",
  options: [
    { label: "Option 1", value: "1" },
    { label: "Option 2", value: "2" },
  ],
})
```

---

## 10. Testing Plugins

### 10.1 Unit Testing

```typescript
// src/tools/my-tool.test.ts
import { describe, it, expect } from "bun:test"
import { MyTool } from "./my-tool"

describe("MyTool", () => {
  it("should process input correctly", async () => {
    const context = createMockContext()
    const result = await MyTool.execute(
      { input: "test" },
      context
    )
    expect(result).toContain("test")
  })
})
```

### 10.2 Integration Testing

```typescript
// test/plugin-integration.test.ts
import { describe, it, expect, beforeAll, afterAll } from "bun:test"
import { createOpencodeServer } from "@opencode-ai/sdk"
import { createOpencodeClient } from "@opencode-ai/sdk"

describe("Plugin Integration", () => {
  let server: Awaited<ReturnType<typeof createOpencodeServer>>
  let client: ReturnType<typeof createOpencodeClient>

  beforeAll(async () => {
    server = await createOpencodeServer({
      config: {
        plugins: ["./test-plugin"],
      },
    })
    client = createOpencodeClient({ baseUrl: server.url })
  })

  afterAll(() => {
    server.close()
  })

  it("should load plugin tools", async () => {
    const session = await client.session.create()
    const tools = await client.tool.list()
    expect(tools).toContain("my_custom_tool")
  })
})
```

---

## 11. Plugin Distribution

### 11.1 npm Registry

Publish your plugin to npm:

```bash
npm publish --access public
```

Users can then install with:

```bash
opencode plugin add my-package
```

Or add to `opencode.jsonc`:

```jsonc
{
  "plugins": ["my-package"]
}
```

### 11.2 Local Development

For development, use file paths:

```jsonc
{
  "plugins": ["file://./path/to/plugin"]
}
```

### 11.3 Version Compatibility

Declare compatible OpenCode versions:

```json
{
  "engines": {
    "opencode": ">=1.0.0 <2.0.0"
  }
}
```

### 11.4 Plugin Registry

OpenCode may support a plugin registry in the future. Follow these guidelines for registry-ready plugins:

1. Use semantic versioning
2. Provide clear documentation
3. Include example usage
4. Publish to public npm registry

---

## Appendix A: Complete Plugin Template

```typescript
// src/index.ts
import { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin/tool"

// Define tools
const MyTool = tool({
  description: "A description of what this tool does",
  args: {
    input: tool.schema.string().describe("The input"),
    options: tool.schema.object({
      verbose: tool.schema.boolean().optional(),
    }).optional(),
  },
  async execute(args, context) {
    // Implementation
    const result = doSomething(args.input, args.options)
    return JSON.stringify(result)
  },
})

// Export plugin
export const server: Plugin = async (input, options) => {
  // Log initialization
  console.log(`Plugin loaded in: ${input.directory}`)

  return {
    // Event handling
    event: async ({ event }) => {
      // Handle events
    },

    // Tool definitions
    tool: {
      my_tool: MyTool,
    },

    // Chat hooks
    "chat.message": async (input, output) => {
      // Modify messages
    },

    // Tool hooks
    "tool.execute.before": async (input, output) => {
      // Before tool execution
    },
    "tool.execute.after": async (input, output) => {
      // After tool execution
    },
  }
}
```

---

## Appendix B: Type Definitions

```typescript
// Types from @opencode-ai/plugin

export type Plugin = (
  input: PluginInput,
  options?: PluginOptions
) => Promise<Hooks>

export type PluginInput = {
  client: ReturnType<typeof createOpencodeClient>
  project: Project
  directory: string
  worktree: string
  serverUrl: URL
  $: BunShell
}

export type PluginOptions = {
  debug?: boolean
  config?: Record<string, unknown>
}

export interface Hooks {
  event?: (input: { event: Event }) => Promise<void>
  config?: (input: Config) => Promise<void>
  tool?: { [key: string]: ToolDefinition }
  auth?: AuthHook
  provider?: ProviderHook
  "chat.message"?: (input: any, output: any) => Promise<void>
  "chat.params"?: (input: any, output: any) => Promise<void>
  "chat.headers"?: (input: any, output: any) => Promise<void>
  "permission.ask"?: (input: any, output: any) => Promise<void>
  "command.execute.before"?: (input: any, output: any) => Promise<void>
  "tool.execute.before"?: (input: any, output: any) => Promise<void>
  "tool.execute.after"?: (input: any, output: any) => Promise<void>
  "tool.definition"?: (input: any, output: any) => Promise<void>
  "shell.env"?: (input: any, output: any) => Promise<void>
}
```
