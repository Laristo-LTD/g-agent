# Core Agent Engine - Module Reference

This document provides detailed reference information for each module in the OpenCode Core Agent Engine.

---

## 1. Agent Module

**Source:** `packages/opencode/src/agent/agent.ts`

### Overview

The Agent module defines and manages AI agents with configurable behaviors, permissions, and model assignments.

### Agent.Info Schema

```typescript
export const Info = z.object({
  name: z.string(),
  description: z.string().optional(),
  mode: z.enum(["subagent", "primary", "all"]),
  native: z.boolean().optional(),
  hidden: z.boolean().optional(),
  topP: z.number().optional(),
  temperature: z.number().optional(),
  color: z.string().optional(),
  permission: Permission.Ruleset,
  model: z.object({
    modelID: ModelID.zod,
    providerID: ProviderID.zod,
  }).optional(),
  variant: z.string().optional(),
  prompt: z.string().optional(),
  options: z.record(z.string(), z.any()),
  steps: z.number().int().positive().optional(),
})
```

### Built-in Agent Configurations

| Agent | Mode | Default Model | Edit Tools | Special |
|-------|------|--------------|------------|---------|
| `build` | primary | Config default | Allowed | Default agent |
| `plan` | primary | Config default | Denied | `.opencode/plans/` access |
| `general` | subagent | Config default | todowrite denied | Multi-step research |
| `explore` | subagent | Config default | All denied | Fast exploration |
| `compaction` | primary | Config default | All denied | Hidden, context compression |
| `title` | primary | Config default | All denied | Hidden, title generation |
| `summary` | primary | Config default | All denied | Hidden, summarization |

### Default Permission Rules

```typescript
const defaults = Permission.fromConfig({
  "*": "allow",
  doom_loop: "ask",
  external_directory: {
    "*": "ask",
    ...whitelistedDirs,
  },
  question: "deny",
  plan_enter: "deny",
  plan_exit: "deny",
  read: {
    "*": "allow",
    "*.env": "ask",
    "*.env.*": "ask",
    "*.env.example": "allow",
  },
})
```

### Service Interface

```typescript
export interface Interface {
  readonly get: (agent: string) => Effect.Effect<Agent.Info>
  readonly list: () => Effect.Effect<Agent.Info[]>
  readonly defaultAgent: () => Effect.Effect<string>
  readonly generate: (input: {
    description: string
    model?: { providerID: ProviderID; modelID: ModelID }
  }) => Effect.Effect<{
    identifier: string
    whenToUse: string
    systemPrompt: string
  }>
}
```

---

## 2. Tool System

**Source:** `packages/opencode/src/tool/`

### Tool Definition (`tool.ts`)

The Tool namespace provides the core type definitions and factory functions for creating tools.

```typescript
export interface Def<Parameters extends z.ZodType = z.ZodType, M extends Metadata = Metadata> {
  id: string
  description: string
  parameters: Parameters
  execute(
    args: z.infer<Parameters>,
    ctx: Context,
  ): Promise<{
    title: string
    metadata: M
    output: string
    attachments?: Omit<MessageV2.FilePart, "id" | "sessionID" | "messageID">[]
  }>
  formatValidationError?: (error: z.ZodError) => string
}

export interface Context {
  sessionID: SessionID
  messageID: MessageID
  agent: string
  abort: AbortSignal
  callID?: string
  extra?: { [key: string]: any }
  messages: MessageV2.WithParts[]
  metadata(input: { title?: string; metadata?: M }): void
  ask(input: Omit<Permission.Request, "id" | "sessionID" | "tool">): Promise<void>
}
```

### Tool Registry (`registry.ts`)

The registry manages all available tools including built-in, custom, and plugin-provided tools.

**Tool Loading Order:**
1. Built-in tools (always loaded)
2. Custom tools from `{tool,tools}/*.{js,ts}` directories
3. Plugin-provided tools

**Conditional Tool Loading:**
- `CodeSearchTool`, `WebSearchTool`: Only for `opencode` provider or when `Flag.OPENCODE_ENABLE_EXA` is set
- `ApplyPatchTool`: Only for GPT models (E2E mode)
- `LspTool`: Only when `Flag.OPENCODE_EXPERIMENTAL_LSP_TOOL` is enabled
- `PlanExitTool`: Only in plan mode with CLI client

### Tool Implementations

#### Read Tool (`read.ts`)
Reads file contents with optional line range support.

```typescript
parameters: z.object({
  filePath: z.string(),
  lines: z.number().optional(),
  offset: z.number().optional(),
})
```

#### Write Tool (`write.ts`)
Writes content to files, creating parent directories as needed.

```typescript
parameters: z.object({
  filePath: z.string(),
  content: z.string(),
})
```

#### Edit Tool (`edit.ts`)
Applies text replacements using old_string/new_string patterns.

```typescript
parameters: z.object({
  filePath: z.string(),
  old_string: z.string(),
  new_string: z.string(),
})
```

#### Bash Tool (`bash.ts`)
Executes shell commands with timeout and directory control.

```typescript
parameters: z.object({
  command: z.string(),
  timeout: z.number().optional(),
  dir: z.string().optional(),
  env: z.record(z.string(), z.string()).optional(),
})
```

#### Glob Tool (`glob.ts`)
Finds files matching glob patterns.

```typescript
parameters: z.object({
  pattern: z.string(),
  path: z.string().optional(),
})
```

#### Grep Tool (`grep.ts`)
Searches file contents with regex support.

```typescript
parameters: z.object({
  pattern: z.string(),
  path: z.string().optional(),
  regex: z.boolean().optional(),
  caseSensitive: z.boolean().optional(),
  include: z.string().optional(),
  exclude: z.string().optional(),
})
```

#### WebFetch Tool (`webfetch.ts`)
Fetches content from URLs.

```typescript
parameters: z.object({
  url: z.string().url(),
})
```

#### WebSearch Tool (`websearch.ts`)
Performs web searches using Exa.

```typescript
parameters: z.object({
  query: z.string(),
})
```

#### CodeSearch Tool (`codesearch.ts`)
Performs code search using Exa.

```typescript
parameters: z.object({
  query: z.string(),
})
```

#### TodoWrite Tool (`todo.ts`)
Manages task lists within sessions.

```typescript
parameters: z.object({
  todos: z.array(z.object({
    id: z.string(),
    status: z.enum(["in_progress", "completed", "pending"]),
    content: z.string(),
  })),
})
```

#### Task Tool (`task.ts`)
Spawns subagents for parallel task execution.

```typescript
parameters: z.object({
  description: z.string(),
  subagent_type: z.string(),
})
```

#### Skill Tool (`skill.ts`)
Executes skill-defined behaviors.

```typescript
parameters: z.object({
  name: z.string(),
  args: z.record(z.string(), z.string()).optional(),
})
```

#### Question Tool (`question.ts`)
Asks the user questions during execution.

```typescript
parameters: z.object({
  prompt: z.string(),
})
```

#### ApplyPatch Tool (`apply_patch.ts`)
Applies unified diff patches.

```typescript
parameters: z.object({
  patch: z.string(),
})
```

#### LspTool (`lsp.ts`)
Provides LSP-based operations (experimental).

```typescript
parameters: z.object({
  method: z.enum(["hover", "definition", "references", "documentSymbol", "workspaceSymbol"]),
  file: z.string(),
  line: z.number(),
  character: z.number(),
  query: z.string().optional(),
})
```

#### PlanExitTool (`plan.ts`)
Exits plan mode and switches to build agent.

---

## 3. Provider System

**Source:** `packages/opencode/src/provider/`

### Provider Schema

```typescript
export const Provider.Info = z.object({
  id: ProviderID.zod,
  name: z.string(),
  source: z.enum(["env", "config", "custom", "api"]),
  env: z.string().array(),
  key: z.string().optional(),
  options: z.record(z.string(), z.any()),
  models: z.record(z.string(), Model),
})
```

### Model Schema

```typescript
export const Model = z.object({
  id: ModelID.zod,
  providerID: ProviderID.zod,
  api: z.object({
    id: z.string(),
    url: z.string(),
    npm: z.string(),
  }),
  name: z.string(),
  family: z.string().optional(),
  capabilities: z.object({
    temperature: z.boolean(),
    reasoning: z.boolean(),
    attachment: z.boolean(),
    toolcall: z.boolean(),
    input: z.object({
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    output: z.object({
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    interleaved: z.union([z.boolean(), z.object({ field: z.enum(["reasoning_content", "reasoning_details"]) })]),
  }),
  cost: z.object({
    input: z.number(),
    output: z.number(),
    cache: z.object({
      read: z.number(),
      write: z.number(),
    }),
  }),
  limit: z.object({
    context: z.number(),
    input: z.number().optional(),
    output: z.number(),
  }),
  status: z.enum(["alpha", "beta", "deprecated", "active"]),
})
```

### Provider Configuration Flow

1. Load from `models.dev` database
2. Apply config file overrides
3. Check environment variables
4. Check stored API keys (Auth)
5. Apply plugin auth loaders
6. Apply custom provider functions
7. Filter by enabled/disabled lists

### Bundled Providers Map

```typescript
const BUNDLED_PROVIDERS: Record<string, (options: any) => BundledSDK> = {
  "@ai-sdk/amazon-bedrock": createAmazonBedrock,
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/azure": createAzure,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/openai-compatible": createOpenAICompatible,
  "@openrouter/ai-sdk-provider": createOpenRouter,
  "@ai-sdk/github-copilot": createGitHubCopilotOpenAICompatible,
  "gitlab-ai-provider": createGitLab,
  // ... more
}
```

---

## 4. Effect Services

**Source:** `packages/opencode/src/effect/`

### Runtime Service (`run-service.ts`)

Provides singleton runtime management for services.

```typescript
export function makeRuntime<I, S, E>(service: ServiceMap.Service<I, S>, layer: Layer.Layer<I, E>) {
  let rt: ManagedRuntime.ManagedRuntime<I, E> | undefined
  const getRuntime = () => (rt ??= ManagedRuntime.make(Layer.merge(layer, Observability.layer), { memoMap }))

  return {
    runSync: ...,
    runPromiseExit: ...,
    runPromise: ...,
    runFork: ...,
    runCallback: ...,
  }
}
```

### Instance State (`instance-state.ts`)

Provides per-directory state isolation.

```typescript
export const make = <A, E = never, R = never>(
  init: (ctx: InstanceContext) => Effect.Effect<A, E, R | Scope.Scope>,
): Effect.Effect<InstanceState<A, E, Exclude<R, Scope.Scope>>>

// Usage
const state = yield* InstanceState.make<State>(
  Effect.fn("Service.state")(function* (ctx) {
    return { /* state for this directory */ }
  }),
)
```

### Instance Registry (`instance-registry.ts`)

Manages lifecycle of multiple instances.

### Cross-Spawn Spawner (`cross-spawn-spawner.ts`)

Provides child process spawning capabilities.

### Observability (`oltp.ts`)

Implements OpenTelemetry tracing for Effect operations.

---

## 5. Session Management

**Source:** `packages/opencode/src/session/`

### Session Schema (`schema.ts`)

```typescript
export const SessionID = Schema.String.pipe(
  Schema.brand("SessionID"),
  // with descending/ascending ID generation
)

export const MessageID = Schema.String.pipe(
  Schema.brand("MessageID"),
  // with ascending ID generation
)

export const PartID = Schema.String.pipe(
  Schema.brand("PartID"),
  // with ascending ID generation
)
```

### Session SQL Schema (`session.sql.ts`)

Uses Drizzle ORM with SQLite backend:

```typescript
export const SessionTable = sqliteTable("session", {
  id: text("id").primaryKey(),
  project_id: text("project_id").notNull(),
  slug: text("slug").notNull(),
  parent_id: text("parent_id"),
  directory: text("directory").notNull(),
  title: text("title").notNull(),
  time_created: integer("time_created").notNull(),
  time_updated: integer("time_updated").notNull(),
  // ... more columns
})
```

### Message System (`message.ts`, `message-v2.ts`)

Messages contain parts representing different content types:
- `text`: Text content
- `tool`: Tool calls and results
- `step-start`: Step boundary marker
- `step-finish`: Step completion with usage stats
- `reasoning`: Thinking/reasoning content
- `patch`: File change information

### Session Processor (`processor.ts`)

Handles LLM streaming and tool execution:

```typescript
export namespace SessionProcessor {
  export type Result = "compact" | "stop" | "continue"

  export interface Handle {
    readonly message: MessageV2.Assistant
    readonly updateToolCall: (toolCallID: string, update: ...) => Effect.Effect<...>
    readonly completeToolCall: (toolCallID: string, output: ...) => Effect.Effect<void>
    readonly process: (streamInput: LLM.StreamInput) => Effect.Effect<Result>
  }
}
```

### Other Session Components

| File | Purpose |
|------|---------|
| `retry.ts` | Retry policy for LLM calls |
| `system.ts` | System prompt construction |
| `revert.ts` | Session reversion logic |
| `run-state.ts` | Run state tracking |
| `overflow.ts` | Context overflow detection |
| `status.ts` | Session status management |
| `summary.ts` | Usage summarization |
| `instruction.ts` | Instruction loading |
| `prompt.ts` | Prompt construction |
| `compaction.ts` | Context compaction |
| `projectors.ts` | Session projection queries |

---

## 6. Storage Layer

**Source:** `packages/opencode/src/storage/`

### Database Schema (`schema.sql.ts`)

Uses Drizzle ORM with SQLite:

```typescript
// Common timestamp columns
export const Timestamps = {
  time_created: integer().notNull().$default(() => Date.now()),
  time_updated: integer().notNull().$onUpdate(() => Date.now()),
}
```

### Storage Files

| File | Purpose |
|------|---------|
| `db.ts` | Database connection management |
| `db.bun.ts` | Bun-specific database setup |
| `db.node.ts` | Node.js database setup |
| `schema.ts` | Schema exports |
| `schema.sql.ts` | Drizzle table definitions |
| `storage.ts` | JSON storage utilities |
| `json-migration.ts` | Legacy JSON to SQLite migration |

---

## 7. CLI Commands

**Source:** `packages/opencode/src/cli/cmd/`

### Command Structure

All commands follow a consistent pattern:

```typescript
export const Command = cmd({
  command: "name [args]",
  describe: "description",
  builder: (yargs: Argv) => {
    return yargs
      .option("option", { describe: "...", type: "string" })
      .positional("positional", { describe: "...", type: "string" })
  },
  handler: async (args) => {
    // Implementation
  },
})
```

### Key Commands

| Command | File | Purpose |
|---------|------|---------|
| `run` | `run.ts` | Execute agent with message |
| `generate` | `generate.ts` | Generate agent configs |
| `serve` | `serve.ts` | Start server mode |
| `session` | `session.ts` | Session management |
| `providers` | `providers.ts` | List providers |
| `models` | `models.ts` | List models |
| `mcp` | `mcp.ts` | MCP management |
| `plugin` | `plug.ts` | Plugin management |
| `debug` | `debug/index.ts` | Debug utilities |
| `upgrade` | `upgrade.ts` | Self-upgrade |
| `account` | `account.ts` | Account management |

### CLI Bootstrap (`bootstrap.ts`)

Initializes the application environment before command execution.

### UI Module (`ui.ts`)

Provides terminal UI utilities including logo, styling, and output formatting.

---

## 8. Server API

**Source:** `packages/opencode/src/server/`

### Server Architecture (`server.ts`)

Built on Hono framework with WebSocket support:

```typescript
export function create(opts: { cors?: string[] }) {
  const app = new Hono()
  const ws = createNodeWebSocket({ app })
  return {
    app: ControlPlaneRoutes(ws.upgradeWebSocket, app, opts),
    ws,
  }
}
```

### Route Modules

| Route | Purpose |
|-------|---------|
| `routes/file.ts` | File operations |
| `routes/session.ts` | Session CRUD |
| `routes/message.ts` | Message handling |
| `routes/permission.ts` | Permission queries |
| `routes/config.ts` | Configuration |
| `routes/provider.ts` | Provider info |
| `routes/global.ts` | Global endpoints |
| `routes/pty.ts` | PTY management |
| `routes/mcp.ts` | MCP operations |
| `routes/tui.ts` | TUI state sync |

### Middleware

- CORS handling
- Basic auth
- Request logging
- Compression
- Error handling

---

## 9. Plugin System

**Source:** `packages/opencode/src/plugin/`

### Plugin Interface

```typescript
export interface Interface {
  readonly trigger: <Name extends TriggerName, Input, Output>(
    name: Name,
    input: Input,
    output: Output,
  ) => Effect.Effect<Output>
  readonly list: () => Effect.Effect<Hooks[]>
  readonly init: () => Effect.Effect<void>
}
```

### Plugin Loader (`loader.ts`)

Handles external plugin loading from npm packages.

### Supported Hooks

```typescript
type Hooks = {
  "tool.definition"?: (input, output) => Promise<void>
  "experimental.chat.system.transform"?: ...
  "experimental.text.complete"?: ...
  "shell.env"?: ...
  config?: (config) => Promise<void>
  provider?: { models: ... }
  auth?: { provider: string, loader: ... }
  event?: (event) => void
}
```

---

## 10. Skill System

**Source:** `packages/opencode/src/skill/`

### Skill Discovery

Skills are markdown files with frontmatter:

```markdown
---
name: skill-name
description: What this skill does
---

Skill content here...
```

### Skill Loading Locations

1. `~/.claude/skills/**/SKILL.md`
2. `~/.agents/skills/**/SKILL.md`
3. `{project}/.claude/skills/**/SKILL.md`
4. `{project}/.agents/skills/**/SKILL.md`
5. `{opencode_dirs}/{skill,skills}/**/SKILL.md`
6. Config-specified paths
7. Remote URLs (pulled)

### Service Interface

```typescript
export interface Interface {
  readonly get: (name: string) => Effect.Effect<Info | undefined>
  readonly all: () => Effect.Effect<Info[]>
  readonly dirs: () => Effect.Effect<string[]>
  readonly available: (agent?: Agent.Info) => Effect.Effect<Info[]>
}
```

---

## 11. Auth Module

**Source:** `packages/opencode/src/auth/`

### Auth Types

```typescript
export namespace Auth {
  export class Oauth extends Schema.Class<Oauth>({
    type: Schema.Literal("oauth"),
    refresh: Schema.String,
    access: Schema.String,
    expires: Schema.Number,
  }) {}

  export class Api extends Schema.Class<Api>({
    type: Schema.Literal("api"),
    key: Schema.String,
  }) {}

  export class WellKnown extends Schema.Class<WellKnown>({
    type: Schema.Literal("wellknown"),
    key: Schema.String,
    token: Schema.String,
  }) {}
}
```

### Storage

Auth data is stored in `~/.opencode/auth.json` with permissions `0o600`.

---

## 12. Git Integration

**Source:** `packages/opencode/src/git/`

### Git Service Interface

```typescript
export interface Interface {
  readonly run: (args: string[], opts: Options) => Effect.Effect<Result>
  readonly branch: (cwd: string) => Effect.Effect<string | undefined>
  readonly defaultBranch: (cwd: string) => Effect.Effect<Base | undefined>
  readonly status: (cwd: string) => Effect.Effect<Item[]>
  readonly diff: (cwd: string, ref: string) => Effect.Effect<Item[]>
  readonly stats: (cwd: string, ref: string) => Effect.Effect<Stat[]>
}
```

### Git Configuration

Always uses safe defaults:
```typescript
const cfg = [
  "--no-optional-locks",
  "-c", "core.autocrlf=false",
  "-c", "core.fsmonitor=false",
  "-c", "core.longpaths=true",
  "-c", "core.symlinks=true",
  "-c", "core.quotepath=false",
]
```

---

## 13. LSP Module

**Source:** `packages/opencode/src/lsp/`

### LSP Service Interface

```typescript
export interface Interface {
  readonly init: () => Effect.Effect<void>
  readonly status: () => Effect.Effect<Status[]>
  readonly hasClients: (file: string) => Effect.Effect<boolean>
  readonly touchFile: (input: string, waitForDiagnostics?: boolean) => Effect.Effect<void>
  readonly diagnostics: () => Effect.Effect<Record<string, LSPClient.Diagnostic[]>>
  readonly hover: (input: LocInput) => Effect.Effect<any>
  readonly definition: (input: LocInput) => Effect.Effect<any[]>
  readonly references: (input: LocInput) => Effect.Effect<any[]>
  // ... more methods
}
```

### Supported LSP Servers

Configured via `opencode.json`:

```typescript
lsp: {
  "typescript": {
    command: ["typescript-language-server", "--stdio"],
    extensions: [".ts", ".tsx", ".js", ".jsx"],
  },
  // ... more servers
}
```

---

## 14. MCP Module

**Source:** `packages/opencode/src/mcp/`

### MCP Configuration

```typescript
export const McpLocal = z.object({
  type: z.literal("local"),
  command: z.string().array(),
  environment: z.record(z.string(), z.string()).optional(),
  enabled: z.boolean().optional(),
  timeout: z.number().int().positive().optional(),
})

export const McpRemote = z.object({
  type: z.literal("remote"),
  url: z.string(),
  enabled: z.boolean().optional(),
  headers: z.record(z.string(), z.string()).optional(),
  oauth: McpOAuth.optional(),
  timeout: z.number().int().positive().optional(),
})
```

### Transport Types

| Type | Implementation |
|------|----------------|
| `local` | `StdioClientTransport` |
| `remote` | `StreamableHTTPClientTransport` or `SSEClientTransport` |

---

## 15. PTY Module

**Source:** `packages/opencode/src/pty/`

### PTY Service Interface

```typescript
export interface Interface {
  readonly list: () => Effect.Effect<Info[]>
  readonly get: (id: PtyID) => Effect.Effect<Info | undefined>
  readonly create: (input: CreateInput) => Effect.Effect<Info>
  readonly update: (id: PtyID, input: UpdateInput) => Effect.Effect<Info | undefined>
  readonly remove: (id: PtyID) => Effect.Effect<void>
  readonly resize: (id: PtyID, cols: number, rows: number) => Effect.Effect<void>
  readonly write: (id: PtyID, data: string) => Effect.Effect<void>
  readonly connect: (id: PtyID, ws: Socket, cursor?: number) => Effect.Effect<...>
}
```

### Buffer Management

- Buffer limit: 2MB (`BUFFER_LIMIT`)
- Chunk size: 64KB (`BUFFER_CHUNK`)
- Automatic trimming when exceeded

---

## 16. Config Module

**Source:** `packages/opencode/src/config/`

### Config File Locations

Priority (highest to lowest):
1. Environment variable `OPENCODE_CONFIG_CONTENT`
2. Managed preferences (macOS MDM)
3. `~/.opencode/opencode.json` / `.opencode/opencode.jsonc`
4. Project `.opencode/config.json` / `config.json`

### Config Schema Categories

| Category | Description |
|----------|-------------|
| `server` | Server configuration |
| `agent` | Agent definitions |
| `provider` | Provider settings |
| `mcp` | MCP server configs |
| `lsp` | LSP server configs |
| `skills` | Skill paths |
| `permission` | Default permissions |
| `compaction` | Compaction settings |
| `experimental` | Feature flags |

---

## 17. Command Module

**Source:** `packages/opencode/src/command/`

### Command Definition

```typescript
export const Info = z.object({
  name: z.string(),
  description: z.string().optional(),
  agent: z.string().optional(),
  model: z.string().optional(),
  source: z.enum(["command", "mcp", "skill"]),
  template: z.promise(z.string()).or(z.string()),
  subtask: z.boolean().optional(),
  hints: z.array(z.string()),
})
```

### Default Commands

| Command | Source | Description |
|---------|--------|-------------|
| `init` | command | Guided AGENTS.md setup |
| `review` | command | Review changes |

---

## 18. Permission Module

**Source:** `packages/opencode/src/permission/`

### Permission Evaluation

```typescript
export function evaluate(permission: string, pattern: string, ...rulesets: Ruleset[]): Rule {
  return evalRule(permission, pattern, ...rulesets)
}
```

### Permission Actions

| Action | Behavior |
|--------|----------|
| `allow` | Permit immediately |
| `deny` | Reject immediately |
| `ask` | Request user approval |

### Error Types

| Error | Cause |
|-------|-------|
| `DeniedError` | Rule explicitly denies action |
| `RejectedError` | User rejected request |
| `CorrectedError` | User rejected with feedback |

---

## 19. Global Module

**Source:** `packages/opencode/src/global/`

### Global Paths

```typescript
export namespace Global {
  export const Path = {
    home: process.env.OPENCODE_TEST_HOME || os.homedir(),
    data: path.join(xdgData, "opencode"),
    bin: path.join(cache, "bin"),
    log: path.join(data, "log"),
    cache: path.join(xdgCache, "opencode"),
    config: path.join(xdgConfig, "opencode"),
    state: path.join(xdgState, "opencode"),
  }
}
```

### Cache Versioning

Cache is versioned and cleared on version mismatch to prevent stale data issues.

---

## 20. Bus Module

**Source:** `packages/opencode/src/bus/`

### Event Bus Architecture

```typescript
export interface Interface {
  readonly publish: <D extends BusEvent.Definition>(
    def: D,
    properties: z.output<D["properties"]>,
  ) => Effect.Effect<void>
  readonly subscribe: <D extends BusEvent.Definition>(def: D) => Stream.Stream<Payload<D>>
  readonly subscribeAll: () => Stream.Stream<Payload>
  readonly subscribeCallback: <D extends BusEvent.Definition>(
    def: D,
    callback: (event: Payload<D>) => unknown,
  ) => Effect.Effect<() => void>
  readonly subscribeAllCallback: (callback: (event: any) => unknown) => Effect.Effect<() => void>
}
```

### Global Bus

Cross-instance event distribution via `GlobalBus` for multi-process scenarios.

---

## 21. Additional Modules

### Flag Module (`src/flag/`)
Feature flags controlling experimental features and client-specific behaviors.

### ID Module (`src/id/`)
ID generation with descending/ascending ordering for time-based sorting.

### Util Modules (`src/util/`)
- `log.ts` - Structured logging
- `filesystem.ts` - File operations
- `glob.ts` - Glob utilities
- `process.ts` - Process utilities
- `error.ts` - Error handling

### Snapshot Module (`src/snapshot/`)
Filesystem snapshot tracking for change detection and undo/redo.

### Question Module (`src/question/`)
User interaction handling for permission requests.

### Shell Module (`src/shell/`)
Shell detection and preference management.

---

## Module Dependency Graph

```
┌──────────────┐
│    index    │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────┐
│                         CLI Bootstrap                               │
└──────────────────────────────────────────────────────────────────┘
                                │
       ┌────────────────────────┼────────────────────────┐
       ▼                        ▼                        ▼
┌─────────────┐          ┌─────────────┐          ┌─────────────┐
│ Agent       │◄──────────│ Provider    │◄─────────│ Config      │
│ Service     │           │ Service     │           │ Service     │
└─────────────┘           └─────────────┘           └─────────────┘
       │                        │                        │
       │                        │                        │
       ▼                        ▼                        ▼
┌─────────────┐          ┌─────────────┐          ┌─────────────┐
│ Tool        │◄─────────│ Auth        │          │ Bus         │
│ Registry    │           │ Service     │          │ Service     │
└─────────────┘           └─────────────┘          └─────────────┘
       │                                                │
       │                                                │
       ▼                                                ▼
┌─────────────┐          ┌─────────────────────────────────────┐
│ MCP         │◄─────────│ Session                              │
│ Service     │           │ Service                               │
└─────────────┘           └─────────────────────────────────────┘
                                    │
                                    ▼
                            ┌─────────────┐
                            │ Storage     │
                            │ (Drizzle)   │
                            └─────────────┘
```

This comprehensive module reference provides the foundation for understanding and extending the OpenCode Core Agent Engine.
