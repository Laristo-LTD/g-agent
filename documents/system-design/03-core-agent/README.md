# Core Agent Engine

## Overview

The OpenCode Core Agent Engine is a sophisticated TypeScript-based AI coding agent built on the Effect framework. It provides a comprehensive system for orchestrating AI-powered coding assistance through a modular architecture that separates concerns across multiple layers: agent management, tool execution, provider abstraction, session handling, and permission control.

**Key Source Files:**
- `packages/opencode/src/index.ts` - Main entry point with CLI setup
- `packages/opencode/src/agent/agent.ts` - Core agent definitions and service
- `packages/opencode/src/effect/` - Effect framework utilities

---

## Architecture Principles

### 1. Effect Framework Foundation

OpenCode is built entirely on the **Effect** functional programming framework, which provides:

- **Type-safe error handling** with typed error unions
- **Dependency injection** through layered services
- **Resource management** with scoped cleanup
- **Concurrent operations** with automatic fiber management
- **Tracing and observability** with built-in span support

```typescript
// Service pattern using Effect
export class Service extends ServiceMap.Service<Service, Interface>()("@opencode/Agent") {}

export const layer = Layer.effect(
  Service,
  Effect.gen(function* () {
    const config = yield* Config.Service
    const auth = yield* Auth.Service
    // ... service implementation
  }),
)
```

### 2. Instance State Management

The `InstanceState` system provides per-directory state isolation using `ScopedCache`:

```typescript
// packages/opencode/src/effect/instance-state.ts
export const make = <A, E = never, R = never>(
  init: (ctx: InstanceContext) => Effect.Effect<A, E, R | Scope.Scope>,
): Effect.Effect<InstanceState<A, E, Exclude<R, Scope.Scope>>>
```

Each project/directory gets its own isolated state, automatically cleaned up when disposed.

### 3. Runtime Construction Pattern

Services use `makeRuntime` for singleton management:

```typescript
// packages/opencode/src/effect/run-service.ts
export function makeRuntime<I, S, E>(service: ServiceMap.Service<I, S>, layer: Layer.Layer<I, E>) {
  let rt: ManagedRuntime.ManagedRuntime<I, E> | undefined
  const getRuntime = () => (rt ??= ManagedRuntime.make(Layer.merge(layer, Observability.layer), { memoMap }))
  return {
    runSync: <A, Err>(fn: (svc: S) => Effect.Effect<A, Err, I>) => getRuntime().runSync(...),
    runPromise: <A, Err>(fn: (svc: S) => Effect.Effect<A, Err, I>) => getRuntime().runPromise(...),
  }
}
```

---

## Agent System

### Agent Definitions

Agents are configured with permissions, models, and behavioral modes:

```typescript
// packages/opencode/src/agent/agent.ts
export const Info = z.object({
  name: z.string(),
  description: z.string().optional(),
  mode: z.enum(["subagent", "primary", "all"]),
  native: z.boolean().optional(),
  hidden: z.boolean().optional(),
  model: z.object({
    modelID: ModelID.zod,
    providerID: ProviderID.zod,
  }).optional(),
  permission: Permission.Ruleset,
  prompt: z.string().optional(),
  steps: z.number().int().positive().optional(),
})
```

### Built-in Agents

| Agent | Mode | Purpose | Permissions |
|-------|------|---------|-------------|
| `build` | primary | Default execution agent | All tools allowed |
| `plan` | primary | Planning mode, no edit tools | Read-only exploration |
| `general` | subagent | Multi-step task research | No todowrite |
| `explore` | subagent | Fast codebase exploration | Limited to search/read tools |
| `compaction` | primary | Context compression | All tools denied |
| `title` | primary | Session title generation | All tools denied |
| `summary` | primary | Message summarization | All tools denied |

### Agent Service Interface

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

## Tool System

### Tool Definition Pattern

Tools follow a consistent definition pattern using Zod schemas:

```typescript
// packages/opencode/src/tool/tool.ts
export namespace Tool {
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

  export function define<Parameters extends z.ZodType, Result extends Metadata, ID extends string = string>(
    id: ID,
    init: (() => Promise<DefWithoutID<Parameters, Result>>) | DefWithoutID<Parameters, Result>,
  ): Info<Parameters, Result> & { id: ID }
}
```

### Built-in Tools

| Tool | ID | Purpose | Key Parameters |
|------|-----|---------|----------------|
| Read | `read` | Read file contents | `filePath`, `lines`, `offset` |
| Write | `write` | Write file contents | `filePath`, `content` |
| Edit | `edit` | Edit file patches | `filePath`, `old_string`, `new_string` |
| Bash | `bash` | Execute shell commands | `command`, `timeout` |
| Glob | `glob` | Find files by pattern | `pattern`, `path` |
| Grep | `grep` | Search file contents | `pattern`, `path` |
| WebFetch | `webfetch` | Fetch web content | `url` |
| WebSearch | `websearch` | Search the web | `query` |
| TodoWrite | `todowrite` | Manage task list | `todos` |
| Task | `task` | Spawn subagent | `description`, `subagent_type` |
| Skill | `skill` | Execute skill | `name`, `args` |
| Question | `question` | Ask user questions | `prompt` |
| ApplyPatch | `apply_patch` | Apply unified diff | `patch` |
| LSP | `lsp` | LSP operations | Various LSP methods |

### Tool Registry

```typescript
// packages/opencode/src/tool/registry.ts
export namespace ToolRegistry {
  export interface Interface {
    readonly ids: () => Effect.Effect<string[]>
    readonly all: () => Effect.Effect<Tool.Def[]>
    readonly tools: (model: {
      providerID: ProviderID
      modelID: ModelID
      agent: Agent.Info
    }) => Effect.Effect<Tool.Def[]>
  }
}
```

The registry supports:
- Built-in tools (compiled into the binary)
- Custom tools from `{tool,tools}/*.{js,ts}` directories
- Plugin-provided tools via the plugin system

---

## Provider Abstraction

### Provider Architecture

The provider system abstracts over multiple AI model providers:

```typescript
// packages/opencode/src/provider/provider.ts
export namespace Provider {
  export interface Interface {
    readonly list: () => Effect.Effect<Record<ProviderID, Info>>
    readonly getProvider: (providerID: ProviderID) => Effect.Effect<Info>
    readonly getModel: (providerID: ProviderID, modelID: ModelID) => Effect.Effect<Model>
    readonly getLanguage: (model: Model) => Effect.Effect<LanguageModelV3>
    readonly defaultModel: () => Effect.Effect<{ providerID: ProviderID; modelID: ModelID }>
  }
}
```

### Supported Providers

| Provider | NPM Package | Features |
|----------|-------------|----------|
| Anthropic | `@ai-sdk/anthropic` | Claude models |
| OpenAI | `@ai-sdk/openai` | GPT models |
| Google | `@ai-sdk/google` | Gemini models |
| Azure | `@ai-sdk/azure` | Azure OpenAI |
| AWS Bedrock | `@ai-sdk/amazon-bedrock` | Claude on Bedrock |
| OpenRouter | `@openrouter/ai-sdk-provider` | Unified access |
| GitHub Copilot | `@ai-sdk/github-copilot` | Copilot models |
| GitLab | `gitlab-ai-provider` | Duo models |
| Vertex | `@ai-sdk/google-vertex` | GCP models |
| Custom | `@ai-sdk/openai-compatible` | OpenAI-compatible APIs |

### Provider Configuration

```typescript
export const Provider = z.object({
  api: z.string().optional(),
  name: z.string(),
  env: z.array(z.string()),
  id: z.string(),
  npm: z.string().optional(),
  options: z.object({
    apiKey: z.string().optional(),
    baseURL: z.string().optional(),
    timeout: z.number().optional(),
  }).optional(),
  models: z.record(z.string(), Model).optional(),
})
```

---

## Session Management

### Session Architecture

Sessions manage conversation state with message history:

```typescript
// packages/opencode/src/session/index.ts
export namespace Session {
  export const Info = z.object({
    id: SessionID.zod,
    slug: z.string(),
    projectID: ProjectID.zod,
    directory: z.string(),
    parentID: SessionID.zod.optional(),
    title: z.string(),
    summary: z.object({
      additions: z.number(),
      deletions: z.number(),
      files: z.number(),
    }).optional(),
    time: z.object({
      created: z.number(),
      updated: z.number(),
    }),
  })
}
```

### Session Service Interface

```typescript
export interface Interface {
  readonly create: (input?: { parentID?: SessionID; title?: string }) => Effect.Effect<Info>
  readonly fork: (input: { sessionID: SessionID; messageID?: MessageID }) => Effect.Effect<Info>
  readonly get: (id: SessionID) => Effect.Effect<Info>
  readonly messages: (input: { sessionID: SessionID; limit?: number }) => Effect.Effect<MessageV2.WithParts[]>
  readonly updateMessage: <T extends MessageV2.Info>(msg: T) => Effect.Effect<T>
}
```

### Session Processor

The processor handles LLM interaction and tool execution:

```typescript
// packages/opencode/src/session/processor.ts
export namespace SessionProcessor {
  export interface Handle {
    readonly message: MessageV2.Assistant
    readonly updateToolCall: (toolCallID: string, update: ...) => Effect.Effect<MessageV2.ToolPart | undefined>
    readonly completeToolCall: (toolCallID: string, output: ...) => Effect.Effect<void>
    readonly process: (streamInput: LLM.StreamInput) => Effect.Effect<Result>
  }
}
```

---

## Permission Model

### Permission Ruleset

Permissions control tool access at runtime:

```typescript
// packages/opencode/src/permission/index.ts
export namespace Permission {
  export const Action = z.enum(["allow", "deny", "ask"])
  export const Rule = z.object({
    permission: z.string(),
    pattern: z.string(),
    action: Action,
  })
  export const Ruleset = Rule.array()
}
```

### Permission Resolution

```typescript
export function evaluate(permission: string, pattern: string, ...rulesets: Ruleset[]): Rule {
  return evalRule(permission, pattern, ...rulesets)
}
```

### Permission Events

```typescript
export const Event = {
  Asked: BusEvent.define("permission.asked", Request),
  Replied: BusEvent.define("permission.replied", z.object({
    sessionID: SessionID.zod,
    requestID: PermissionID.zod,
    reply: z.enum(["once", "always", "reject"]),
  })),
}
```

---

## Plugin System

### Plugin Architecture

Plugins extend functionality through hooks:

```typescript
// packages/opencode/src/plugin/index.ts
export namespace Plugin {
  export interface Interface {
    readonly trigger: <Name extends TriggerName, Input, Output>(
      name: Name,
      input: Input,
      output: Output,
    ) => Effect.Effect<Output>
    readonly list: () => Effect.Effect<Hooks[]>
    readonly init: () => Effect.Effect<void>
  }
}
```

### Internal Plugins

| Plugin | Purpose |
|--------|---------|
| CodexAuthPlugin | Codex authentication |
| CopilotAuthPlugin | GitHub Copilot auth |
| GitlabAuthPlugin | GitLab authentication |
| PoeAuthPlugin | Poe platform auth |
| CloudflareWorkersAuthPlugin | Cloudflare Workers AI |
| CloudflareAIGatewayAuthPlugin | Cloudflare AI Gateway |

### Hook Types

```typescript
type Hooks = {
  "tool.definition"?: (input: { toolID: string }, output: { description: string }) => Promise<void>
  "experimental.chat.system.transform"?: ...
  "shell.env"?: ...
  config?: (config: Config.Info) => Promise<void>
  provider?: ...
  event?: (event: BusEvent) => void
}
```

---

## MCP (Model Context Protocol) Support

### MCP Client Implementation

```typescript
// packages/opencode/src/mcp/index.ts
export namespace MCP {
  export interface Interface {
    readonly status: () => Effect.Effect<Record<string, Status>>
    readonly clients: () => Effect.Effect<Record<string, MCPClient>>
    readonly tools: () => Effect.Effect<Record<string, Tool>>
    readonly prompts: () => Effect.Effect<Record<string, PromptInfo>>
    readonly resources: () => Effect.Effect<Record<string, ResourceInfo>>
    readonly add: (name: string, mcp: Config.Mcp) => Effect.Effect<{ status: Record<string, Status> }>
    readonly connect: (name: string) => Effect.Effect<void>
    readonly disconnect: (name: string) => Effect.Effect<void>
  }
}
```

### Transport Types

| Type | Description |
|------|-------------|
| `local` | stdio-based local servers |
| `remote` | HTTP-based remote servers |

### OAuth Support

MCP servers can use OAuth authentication with automatic token management.

---

## CLI Commands

### Main Entry Point

```typescript
// packages/opencode/src/index.ts
const cli = yargs(args)
  .command(RunCommand)
  .command(GenerateCommand)
  .command(ConsoleCommand)
  .command(ProvidersCommand)
  .command(AgentCommand)
  .command(UpgradeCommand)
  .command(ServeCommand)
  .command(ModelsCommand)
  // ... more commands
```

### Key Commands

| Command | Description |
|---------|-------------|
| `run [message..]` | Run agent with message |
| `generate` | Generate agent configuration |
| `serve` | Start server mode |
| `providers` | List available providers |
| `models` | List available models |
| `mcp` | MCP server management |
| `session` | Session management |
| `plugin` | Plugin management |
| `debug` | Debug utilities |

### Run Command Options

```typescript
.option("continue", { alias: ["c"], describe: "continue the last session" })
.option("session", { alias: ["s"], describe: "session id to continue" })
.option("model", { alias: ["m"], describe: "model to use (provider/model)" })
.option("agent", { describe: "agent to use" })
.option("format", { choices: ["default", "json"] })
.option("thinking", { describe: "show thinking blocks" })
```

---

## Effect Layer Composition

### Service Dependencies

```
┌─────────────────────────────────────────────────────────────┐
│                      Application                             │
├─────────────────────────────────────────────────────────────┤
│  Agent.Service → Provider.Service → ToolRegistry.Service   │
│        ↓               ↓                  ↓               │
│  Config.Service    Auth.Service    Session.Service        │
│        ↓               ↓                  ↓               │
│  Bus.Service ←─── Storage Layer ←──────────────────────   │
├─────────────────────────────────────────────────────────────┤
│               Effect Runtime (ManagedRuntime)               │
└─────────────────────────────────────────────────────────────┘
```

### Layer Pattern

```typescript
export const defaultLayer = Layer.suspend(() =>
  layer.pipe(
    Layer.provide(Provider.defaultLayer),
    Layer.provide(Auth.defaultLayer),
    Layer.provide(Config.defaultLayer),
    Layer.provide(Skill.defaultLayer),
  ),
)
```

---

## Key Design Patterns

### 1. Service Pattern

All major systems are implemented as Effect services with:
- A `Service` class extending `ServiceMap.Service`
- An `Interface` defining the contract
- A `layer` providing the implementation
- A `defaultLayer` composing dependencies

### 2. Instance-scoped State

Per-directory state using `ScopedCache` with automatic cleanup:

```typescript
const state = yield* InstanceState.make<State>(
  Effect.fn("Service.state")(function* (ctx) {
    // State initialized per directory
    return { ... }
  }),
)
```

### 3. Async Facades

Public APIs expose both Effect-based and Promise-based interfaces:

```typescript
// Effect-based (internal)
const get: (id: SessionID) => Effect.Effect<Info>

// Promise-based (public API)
export async function get(id: SessionID) {
  return runPromise((svc) => svc.get(id))
}
```

### 4. Event Bus

Decoupled communication through typed events:

```typescript
export const Event = {
  Created: SyncEvent.define({ type: "session.created", ... }),
  Updated: SyncEvent.define({ type: "session.updated", ... }),
  Deleted: SyncEvent.define({ type: "session.deleted", ... }),
}
```

---

## Summary

The OpenCode Core Agent Engine implements a production-grade AI coding assistant with:

1. **Effect Framework Foundation** - Type-safe, composable, concurrent operations
2. **Multi-Agent System** - Built-in agents with configurable permissions
3. **Extensible Tool System** - 15+ built-in tools plus custom/plugin tools
4. **Provider Abstraction** - Support for 15+ AI providers
5. **Session Management** - Conversation state with forking and compaction
6. **Permission Control** - Fine-grained tool access control
7. **Plugin Architecture** - Hook-based extensibility
8. **MCP Integration** - Native Model Context Protocol support
9. **Rich CLI** - Full-featured command-line interface

The modular design allows each component to be tested, configured, and extended independently while maintaining type safety throughout the system.
