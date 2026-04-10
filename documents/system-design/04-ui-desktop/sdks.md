# SDK Documentation

This document provides detailed documentation for the OpenCode SDK packages and IDE integrations.

## SDK Overview

OpenCode provides multiple SDK packages for different integration scenarios:

| Package | Purpose | Technology |
|---------|---------|------------|
| `packages/sdk/js` | JavaScript/TypeScript SDK | TypeScript |
| `sdks/vscode` | VS Code Extension | TypeScript |

### SDK Directory Structure

```
g-agent/
├── packages/sdk/           # Core SDK packages
│   └── js/                # JavaScript SDK
│       ├── src/           # Source code
│       │   ├── index.ts   # Main exports
│       │   ├── client.ts  # Client implementation
│       │   ├── server.ts  # Server implementation
│       │   └── v2/       # API v2 implementation
│       ├── openapi.json   # OpenAPI specification
│       └── package.json
│
└── sdks/                   # IDE integrations
    └── vscode/             # VS Code extension
        ├── src/           # Extension source
        ├── images/        # Icons and assets
        └── script/        # Build scripts
```

## JavaScript SDK (`packages/sdk/js`)

The JavaScript SDK provides programmatic access to the OpenCode API for building integrations and extensions.

### Version History

| Version | API | Notes |
|---------|-----|-------|
| `v1` | REST | Original REST-based client |
| `v2` | REST | Enhanced with workspace support |

### Installation

```bash
npm install @opencode-ai/sdk
# or
bun add @opencode-ai/sdk
```

### Quick Start

```typescript
import { createOpencode } from "@opencode-ai/sdk"

// Create a client-server pair for testing
const { client, server } = await createOpencode()

// Or create just a client
import { createOpencodeClient } from "@opencode-ai/sdk/client"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",
})

// Make API calls
const models = await client.models.list()
```

### API Versions

#### v1 Client

**File:** `packages/sdk/js/src/client.ts`

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk/client"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",  // Optional: sets working directory
})
```

**Features:**
- REST API integration
- Directory header injection
- Custom fetch configuration

#### v2 Client

**File:** `packages/sdk/js/src/v2/client.ts`

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk/v2/client"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",
  experimental_workspaceID: "workspace-id",  // Optional workspace
})
```

**Features:**
- Enhanced workspace support
- Multi-project context
- Improved type safety

### Core Types

The SDK exports comprehensive TypeScript types generated from the OpenAPI specification:

```typescript
import type {
  Message,
  Part,
  Session,
  Model,
  Provider,
  Config,
  SnapshotFileDiff,
} from "@opencode-ai/sdk/v2"
```

**Key Types:**

| Type | Description |
|------|-------------|
| `Message` | Chat message with role and parts |
| `Part` | Message content part (text, tool, reasoning, etc.) |
| `Session` | Conversation session |
| `Model` | AI model configuration |
| `Provider` | API provider configuration |
| `Config` | Client configuration |
| `SnapshotFileDiff` | File change diff |

### Message Parts

Messages contain `Part` objects representing different content types:

```typescript
// Text content
{ type: "text", text: "Hello, how can I help?" }

// Tool execution
{ type: "tool", tool: "read", state: { status: "completed", ... } }

// Reasoning/thinking
{ type: "reasoning", text: "Let me think about this..." }

// File compaction summary
{ type: "compaction" }
```

### Server Integration

The SDK can also spawn a local server for testing:

```typescript
import { createOpencodeServer } from "@opencode-ai/sdk/server"

const server = await createOpencodeServer({
  port: 4096,  // Optional, defaults to random port
  directory: "/path/to/project",
})

console.log(`Server running at ${server.url}`)

// Clean up
await server.stop()
```

### Build Process

SDK types are generated from the OpenAPI specification:

```bash
# Build SDK types from OpenAPI
cd packages/sdk/js
bun run build
```

The build script:
1. Reads `openapi.json`
2. Generates TypeScript types using `@hey-api/openapi-ts`
3. Creates typed client from specification

### Generated Files

```
packages/sdk/js/src/gen/
├── client/
│   ├── client.gen.ts      # Generated client
│   ├── types.gen.ts       # Request/response types
│   └── utils.gen.ts      # Utility types
├── core/
│   ├── auth.gen.ts        # Auth types
│   ├── params.gen.ts      # Parameter types
│   └── types.gen.ts       # Core types
└── sdk.gen.ts             # Main SDK exports
```

## VS Code Extension (`sdks/vscode`)

The VS Code extension integrates OpenCode directly into the Visual Studio Code IDE.

### Features

| Feature | Description |
|---------|-------------|
| Quick Launch | Open OpenCode in split terminal |
| New Session | Start fresh session |
| Context Awareness | Share selection/tab with OpenCode |
| File References | Insert file path references |

### Keybindings

| Action | Windows/Linux | macOS |
|-------|---------------|-------|
| Open Terminal | `Ctrl+Escape` | `Cmd+Escape` |
| New Terminal | `Ctrl+Shift+Escape` | `Cmd+Shift+Escape` |
| Add File Path | `Ctrl+Alt+K` | `Cmd+Alt+K` |

### Architecture

```
sdks/vscode/
├── src/
│   └── extension.ts      # Main extension entry
├── images/
│   ├── icon.png         # Extension icon
│   ├── button-light.svg # Toolbar icon (light)
│   └── button-dark.svg  # Toolbar icon (dark)
├── script/
│   ├── publish          # Release script
│   └── release          # Build script
└── package.json         # VS Code manifest
```

### Extension Entry Point

**File:** `sdks/vscode/src/extension.ts`

```typescript
export function activate(context: vscode.ExtensionContext) {
  // Register commands
  const openTerminal = vscode.commands.registerCommand("opencode.openTerminal", ...)
  const openNewTerminal = vscode.commands.registerCommand("opencode.openNewTerminal", ...)
  const addFilepath = vscode.commands.registerCommand("opencode.addFilepathToTerminal", ...)
  
  // Add to subscriptions for cleanup
  context.subscriptions.push(openTerminal, addFilepath)
}
```

### Commands

| Command | Purpose |
|---------|---------|
| `opencode.openTerminal` | Open/focus OpenCode terminal |
| `opencode.openNewTerminal` | Create new terminal |
| `opencode.addFilepathToTerminal` | Insert file path reference |

### Terminal Integration

The extension creates terminal sessions with environment variables:

```typescript
const terminal = vscode.window.createTerminal({
  name: "opencode",
  env: {
    _EXTENSION_OPENCODE_PORT: port.toString(),
    OPENCODE_CALLER: "vscode",
  },
})

terminal.sendText(`opencode --port ${port}`)
```

### File Path References

When inserting file paths, the extension:

1. Gets active editor selection
2. Builds relative path from workspace root
3. Appends line numbers if selection exists
4. Formats as `@path#Lstart-Lend` syntax

```typescript
// Single line: @src/utils/helper.ts#L37
// Multi-line: @src/utils/helper.ts#L37-L42
```

### Communication Protocol

The extension communicates with OpenCode via HTTP:

```typescript
// Wait for server to be ready
await fetch(`http://localhost:${port}/app`)

// Append prompt via TUI endpoint
await fetch(`http://localhost:${port}/tui/append-prompt`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ text }),
})
```

### Build and Publish

**Development:**

```bash
cd sdks/vscode
bun install
# Press F5 in VS Code to debug
```

**Production Build:**

```bash
# Compile TypeScript and bundle
bun run compile
bun run package
```

**Publish:**

```bash
# Publish to VS Code Marketplace
./script/publish

# Or manually
vsce package
vsce publish
```

### Extension Manifest

**File:** `sdks/vscode/package.json`

Key configuration:

```json
{
  "name": "opencode",
  "displayName": "opencode",
  "description": "opencode for VS Code",
  "version": "1.4.2",
  "engines": { "vscode": "^1.94.0" },
  "categories": ["Other"],
  "contributes": {
    "commands": [...],
    "menus": {
      "editor/title": [{
        "command": "opencode.openNewTerminal"
      }]
    },
    "keybindings": [...]
  }
}
```

### Dependencies

| Dependency | Purpose |
|-----------|---------|
| `typescript` | Type checking |
| `esbuild` | Bundling |
| `@vscode/test-cli` | Testing |
| `@vscode/test-electron` | E2E testing |

## Platform Communication

### Web Platform

Web applications communicate with the backend via HTTP:

```typescript
const response = await fetch("http://localhost:4096/api/sessions")
const data = await response.json()
```

### Tauri Desktop

Tauri apps use IPC for secure native communication:

```typescript
import { invoke } from "@tauri-apps/api/core"

// Invoke Rust command
const result = await invoke<ServerReadyData>("await_initialization", { events })
```

### Electron Desktop

Electron uses context bridge for safe IPC:

```typescript
// Preload exposes api to renderer
const api = window.api
await api.openDirectoryPicker({ title: "Select folder" })
```

### VS Code Extension

VS Code extensions communicate via HTTP to local server:

```typescript
await fetch(`http://localhost:${port}/tui/append-prompt`, {
  method: "POST",
  body: JSON.stringify({ text }),
})
```

## SDK Type Generation

SDK types are generated from the OpenAPI specification:

```
OpenAPI Spec (openapi.json)
         │
         ▼
  @hey-api/openapi-ts
         │
         ▼
 Generated Types (gen/)
         │
         ▼
 SDK Package (@opencode-ai/sdk)
```

### Regenerating Types

```bash
cd packages/sdk/js
# Update openapi.json first
bun run build
```

## Related Documentation

- [UI/Desktop Overview](./README.md)
- [Component Library](./components.md)
- [Backend Architecture](../02-backend/README.md)
