# Module Inventory

This document provides a complete inventory of all modules across the OpenCode AI coding agent project.

## Core Engine Modules

### Module: opencode (Main Engine)

| Property | Description |
|----------|-------------|
| **Package** | `packages/opencode` |
| **Location** | `packages/opencode/src/` |
| **Purpose** | Central AI coding agent engine powering all OpenCode functionality |
| **Tech Stack** | TypeScript, Effect, Bun/Node.js, SQLite, node-pty, WebSocket |
| **Entry Point** | `packages/opencode/src/index.ts` |
| **Dependencies** | 70+ packages including AI SDKs, file utilities, git integration |

#### Sub-Modules

| Module | Location | Purpose | Key Files |
|--------|----------|---------|-----------|
| **CLI** | `src/cli/` | Command-line interface and terminal UI | `src/cli/cmd/run.ts`, `src/cli/ui.ts` |
| **Session** | `src/session/` | Chat session management | `src/session/index.ts`, `src/session/processor.ts` |
| **Provider** | `src/provider/` | AI model provider abstraction | `src/provider/provider.ts`, `src/provider/models.ts` |
| **Tool** | `src/tool/` | Agent tools (bash, edit, search) | `src/tool/bash.ts`, `src/tool/ls.ts` |
| **Agent** | `src/agent/` | Core agent orchestration | `src/agent/agent.ts` |
| **MCP** | `src/mcp/` | Model Context Protocol | `src/mcp/index.ts` |
| **Plugin** | `src/plugin/` | Plugin system | `src/plugin/index.ts`, `src/plugin/loader.ts` |
| **Server** | `src/server/` | Embedded HTTP server | `src/server/router.ts` |
| **Auth** | `src/auth/` | Authentication | `src/auth/index.ts` |
| **Git** | `src/git/` | Git operations | `src/git/index.ts` |
| **File** | `src/file/` | File operations | `src/file/index.ts` |
| **Project** | `src/project/` | Project management | `src/project/index.ts` |
| **Storage** | `src/storage/` | Data persistence | `src/storage/db.ts` |
| **LSP** | `src/lsp/` | Language Server Protocol | `src/lsp/index.ts` |
| **PTY** | `src/pty/` | Terminal emulation | `src/pty/index.ts` |
| **Sync** | `src/sync/` | Synchronization | `src/sync/index.ts` |
| **Account** | `src/account/` | User account management | `src/account/index.ts` |
| **Skill** | `src/skill/` | Skill management | `src/skill/index.ts` |
| **Bus** | `src/bus/` | Event bus | `src/bus/index.ts` |
| **Config** | `src/config/` | Configuration management | `src/config/index.ts` |
| **Format** | `src/format/` | Code formatting | `src/format/formatter.ts` |
| **Patch** | `src/patch/` | Patch operations | `src/patch/index.ts` |
| **Permission** | `src/permission/` | Permission system | `src/permission/index.ts` |
| **Worktree** | `src/worktree/` | Git worktree management | `src/worktree/index.ts` |
| **Snapshot** | `src/snapshot/` | Session snapshots | `src/snapshot/index.ts` |
| **Control-Plane** | `src/control-plane/` | Multi-project management | `src/control-plane/index.ts` |
| **ACP** | `src/acp/` | Agent Communication Protocol | `src/acp/agent.ts` |
| **Effect** | `src/effect/` | Effect runtime integration | `src/effect/instance-registry.ts` |
| **Env** | `src/env/` | Environment variables | `src/env/index.ts` |
| **Global** | `src/global/` | Global state | `src/global/index.ts` |
| **ID** | `src/id/` | ID generation | `src/id/index.ts` |
| **IDE** | `src/ide/` | IDE integration | `src/ide/index.ts` |
| **Installation** | `src/installation/` | Installation tracking | `src/installation/index.ts` |
| **NPM** | `src/npm/` | NPM operations | `src/npm/index.ts` |
| **Question** | `src/question/` | Q&A functionality | `src/question/index.ts` |
| **Command** | `src/command/` | Command execution | `src/command/index.ts` |
| **Filesystem** | `src/filesystem/` | File system abstraction | `src/filesystem/index.ts` |
| **Flag** | `src/flag/` | Feature flags | `src/flag/index.ts` |
| **Share** | `src/share/` | Session sharing | `src/share/index.ts` |
| **Shell** | `src/shell/` | Shell operations | `src/shell/index.ts` |

---

### Module: @opencode-ai/plugin

| Property | Description |
|----------|-------------|
| **Package** | `packages/plugin` |
| **Location** | `packages/plugin/src/` |
| **Purpose** | Plugin system for extending OpenCode functionality |
| **Tech Stack** | TypeScript, Zod |
| **Exports** | `.`, `./tool`, `./tui` |
| **Dependencies** | `@opencode-ai/sdk`, Zod |
| **Peer Dependencies** | `@opentui/core`, `@opentui/solid` (optional) |

**Key Files:**
- `src/index.ts` - Main plugin interface
- `src/tool.ts` - Tool plugin API
- `src/tui.ts` - TUI extension API
- `src/meta.ts` - Plugin metadata

---

### Module: @opencode-ai/script

| Property | Description |
|----------|-------------|
| **Package** | `packages/script` |
| **Location** | `packages/script/src/` |
| **Purpose** | Shared scripts and utilities |
| **Tech Stack** | TypeScript, Semver |

---

### Module: @opencode-ai/util

| Property | Description |
|----------|-------------|
| **Package** | `packages/util` |
| **Location** | `packages/util/src/` |
| **Purpose** | Common utility functions |
| **Tech Stack** | TypeScript, Zod |
| **Exports** | `./*` (wildcard) |

---

## Client Application Modules

### Module: @opencode-ai/app (Web UI)

| Property | Description |
|----------|-------------|
| **Package** | `packages/app` |
| **Location** | `packages/app/src/` |
| **Purpose** | Web-based user interface |
| **Tech Stack** | SolidJS, SolidStart, Vite, Tailwind CSS, TanStack Query |
| **Dependencies** | `@opencode-ai/ui`, `@opencode-ai/sdk`, `@opencode-ai/util` |
| **Exports** | `.`, `./vite`, `./index.css` |

**Key Features:**
- Terminal emulator (ghostty-web)
- File tree with fuzzy search
- Code editing with syntax highlighting
- Markdown rendering
- Drag and drop support
- Playwright E2E testing

**Development:**
```bash
bun run dev          # Development server
bun run build        # Production build
bun run test:e2e     # End-to-end tests
```

---

### Module: @opencode-ai/desktop (Tauri Desktop)

| Property | Description |
|----------|-------------|
| **Package** | `packages/desktop` |
| **Location** | `packages/desktop/` |
| **Purpose** | Native desktop application |
| **Tech Stack** | Tauri v2 (Rust), SolidJS, Vite |
| **Dependencies** | `@opencode-ai/app`, `@opencode-ai/ui` |

**Features:**
- Native window management
- System tray
- Auto-updater (`@tauri-apps/plugin-updater`)
- Deep linking (`@tauri-apps/plugin-deep-link`)
- Clipboard (`@tauri-apps/plugin-clipboard-manager`)
- Shell integration (`@tauri-apps/plugin-shell`)

**Development:**
```bash
bun run --cwd packages/desktop tauri dev    # Dev with Tauri
bun run --cwd packages/desktop tauri build  # Production build
```

---

### Module: @opencode-ai/desktop-electron (Electron Desktop)

| Property | Description |
|----------|-------------|
| **Package** | `packages/desktop-electron` |
| **Location** | `packages/desktop-electron/` |
| **Purpose** | Electron-based desktop application |
| **Tech Stack** | Electron 40, electron-vite, electron-builder |
| **Dependencies** | `@opencode-ai/app`, `@opencode-ai/ui`, node-pty |

**Features:**
- Cross-platform packaging (macOS, Windows, Linux)
- Native terminal emulation
- Auto-update via electron-updater
- Window state persistence

**Build Commands:**
```bash
bun run package:mac   # macOS
bun run package:win   # Windows
bun run package:linux # Linux
```

---

### Module: @opencode-ai/web (Marketing/Documentation)

| Property | Description |
|----------|-------------|
| **Package** | `packages/web` |
| **Location** | `packages/web/` |
| **Purpose** | Public website and documentation |
| **Tech Stack** | Astro 5, Starlight, SolidJS, Cloudflare Pages |
| **Dependencies** | opencode (local) |

**Features:**
- Static site generation
- Markdown documentation with Starlight
- Code syntax highlighting (shiki)
- Custom docs theme

**Development:**
```bash
bun run dev           # Local dev
bun run dev:remote    # Use production API
bun run build         # Production build
```

---

## UI Components Module

### Module: @opencode-ai/ui

| Property | Description |
|----------|-------------|
| **Package** | `packages/ui` |
| **Location** | `packages/ui/src/` |
| **Purpose** | Shared UI component library |
| **Tech Stack** | SolidJS, Tailwind CSS, Kobalte, Motion |
| **Dependencies** | `@opencode-ai/sdk`, `@opencode-ai/util` |

**Export Structure:**

| Export | Location | Description |
|--------|----------|-------------|
| Components | `./src/components/*.tsx` | UI components |
| Theme | `./theme` | Theme system |
| Hooks | `./hooks` | Custom hooks |
| Context | `./context` | React context providers |
| Icons | `./icons/*` | Icon sets (provider, file-type, app) |
| Pierre | `./pierre` | Diff rendering |
| Styles | `./styles` | CSS styles |

**Features:**
- Diff visualization (Pierre)
- Markdown rendering with KaTeX
- Code syntax highlighting
- Virtual lists (virtua)
- Motion animations

**Development:**
```bash
bun run generate:tailwind  # Regenerate Tailwind config
```

---

### Module: @opencode-ai/storybook

| Property | Description |
|----------|-------------|
| **Package** | `packages/storybook` |
| **Location** | `packages/storybook/` |
| **Purpose** | Storybook environment for UI development |
| **Tech Stack** | Storybook 10, SolidJS, Vite |

**Development:**
```bash
bun run storybook      # Start Storybook
bun run build          # Build static Storybook
```

---

## SDK Modules

### Module: @opencode-ai/sdk (JavaScript SDK)

| Property | Description |
|----------|-------------|
| **Package** | `packages/sdk/js` |
| **Location** | `packages/sdk/js/` |
| **Purpose** | JavaScript SDK for OpenCode API |
| **Tech Stack** | TypeScript, OpenAPI code generation |
| **Dependencies** | cross-spawn |

**Exports:**

| Export | Location | Description |
|--------|----------|-------------|
| Main | `.` | Full SDK |
| Client | `./client` | Client SDK |
| Server | `./server` | Server SDK |
| V2 | `./v2` | Version 2 API |
| V2 Client | `./v2/client` | V2 client |
| V2 Gen | `./v2/gen/client` | Generated V2 client |

**Build:**
```bash
bun run build  # Generates SDK from OpenAPI spec
```

---

### Module: opencode (VS Code Extension)

| Property | Description |
|----------|-------------|
| **Location** | `sdks/vscode/` |
| **Purpose** | VS Code extension integrating OpenCode |
| **Tech Stack** | TypeScript, VS Code API, esbuild |

**Features:**
- Terminal-based UI in VS Code
- Quick launch (Cmd+Esc / Ctrl+Esc)
- New session (Cmd+Shift+Esc / Ctrl+Shift+Esc)
- File reference insertion (Cmd+Alt+K / Ctrl+Alt+K)
- Context awareness (current file, selection)

**Development:**
```bash
# Open in VS Code
code sdks/vscode

# Run from extension directory
bun install
# Press F5 to debug
```

---

## Integration Modules

### Module: @opencode-ai/slack

| Property | Description |
|----------|-------------|
| **Package** | `packages/slack` |
| **Location** | `packages/slack/` |
| **Purpose** | Slack bot for OpenCode |
| **Tech Stack** | Slack Bolt, Hono |
| **Dependencies** | `@opencode-ai/sdk` |

**Features:**
- Thread-based sessions
- Message context sharing

**Setup:**
1. Create Slack app at api.slack.com
2. Enable Socket Mode
3. Add OAuth scopes: `chat:write`, `app_mentions:read`, `channels:history`, `groups:history`
4. Set environment variables: `SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET`, `SLACK_APP_TOKEN`

---

### Module: @opencode-ai/github

| Property | Description |
|----------|-------------|
| **Package** | `packages/github` (referenced but not found) |
| **Purpose** | GitHub App integration |

---

## Console Infrastructure Modules

### Module: @opencode-ai/console-core

| Property | Description |
|----------|-------------|
| **Package** | `packages/console/core` |
| **Location** | `packages/console/core/` |
| **Purpose** | Core backend logic for console |
| **Tech Stack** | Hono, Drizzle ORM, PlanetScale MySQL, Stripe, AWS |
| **Dependencies** | `@opencode-ai/console-mail`, `@opencode-ai/console-resource` |

**Features:**
- User management
- Organization management
- Billing (Stripe)
- API keys
- Usage tracking

**Scripts:**
```bash
bun run db              # Drizzle Kit
bun run shell           # SST shell
bun run update-models   # Update database models
bun run promote-models-to-dev    # Promote to dev
bun run promote-models-to-prod   # Promote to prod
```

---

### Module: @opencode-ai/console-function

| Property | Description |
|----------|-------------|
| **Package** | `packages/console/function` |
| **Location** | `packages/console/function/` |
| **Purpose** | Cloudflare Workers API functions |
| **Tech Stack** | Hono, Cloudflare Workers, AI SDK |
| **Dependencies** | `@opencode-ai/console-core`, `@opencode-ai/console-resource` |

**Features:**
- Authentication (OpenAuth.js)
- API routing with Zod validation
- Resource management

---

### Module: @opencode-ai/console-mail

| Property | Description |
|----------|-------------|
| **Package** | `packages/console/mail` |
| **Location** | `packages/console/mail/` |
| **Purpose** | Email templates |
| **Tech Stack** | JSX Email, React |

**Development:**
```bash
bun run dev   # Email preview server
```

---

### Module: @opencode-ai/console-resource

| Property | Description |
|----------|-------------|
| **Package** | `packages/console/resource` |
| **Location** | `packages/console/resource/` |
| **Purpose** | Shared Cloudflare Workers resources |
| **Tech Stack** | Cloudflare Workers |

**Exports:**
- Production: Cloudflare Workers (`resource.cloudflare.ts`)
- Development: Node.js fallback (`resource.node.ts`)

---

### Module: @opencode-ai/console-app

| Property | Description |
|----------|-------------|
| **Package** | `packages/console/app` |
| **Location** | `packages/console/app/` |
| **Purpose** | Console web application |
| **Tech Stack** | SolidStart, Nitro, Chart.js, Stripe |
| **Dependencies** | `@opencode-ai/console-core`, `@opencode-ai/ui` |

**Features:**
- Dashboard with analytics
- Organization management
- Subscription management
- API key management
- Stripe integration

**Development:**
```bash
bun run dev         # Local dev
bun run dev:remote  # Use remote auth and Stripe
bun run build       # Production build
```

---

## Enterprise Module

### Module: @opencode-ai/enterprise

| Property | Description |
|----------|-------------|
| **Package** | `packages/enterprise` |
| **Location** | `packages/enterprise/` |
| **Purpose** | Enterprise server deployment |
| **Tech Stack** | SolidStart, Hono, Nitro, Cloudflare Workers, AWS Signature v4 |
| **Dependencies** | `@opencode-ai/util`, `@opencode-ai/ui` |

**Features:**
- Self-hosted deployment
- SSO integration
- Audit logging
- Enhanced security

**Build Targets:**
```bash
bun run build              # Default (Node.js)
bun run build:cloudflare   # Cloudflare Workers
```

---

## Function Package Module

### Module: @opencode-ai/function

| Property | Description |
|----------|-------------|
| **Package** | `packages/function` |
| **Location** | `packages/function/` |
| **Purpose** | Serverless function utilities |
| **Tech Stack** | Hono, jose, Octokit |
| **Dependencies** | Cloudflare Workers types |

---

## OpenCode Core Engine Detail

### src/cli/ - Command Line Interface

| File | Purpose |
|------|---------|
| `index.ts` | CLI entry point with yargs |
| `ui.ts` | Terminal UI helpers |
| `logo.ts` | ASCII logo |
| `error.ts` | Error formatting |
| `heap.ts` | Memory profiling |
| `network.ts` | Network utilities |
| `bootstrap.ts` | Bootstrap logic |

**Commands (src/cli/cmd/):**

| Command | File | Purpose |
|---------|------|---------|
| run | `run.ts` | Main execution |
| generate | `generate.ts` | Code generation |
| serve | `serve.ts` | Server mode |
| tui | `tui/` | Terminal UI |
| debug | `debug/` | Debug commands |
| account | `account.ts` | Account management |
| providers | `providers.ts` | Provider management |
| agent | `agent.ts` | Agent operations |
| models | `models.ts` | Model listing |
| upgrade | `upgrade.ts` | Upgrade management |
| uninstall | `uninstall.ts` | Uninstallation |
| mcp | `mcp.ts` | MCP management |
| github | `github.ts` | GitHub integration |
| pr | `pr.ts` | PR operations |
| session | `session.ts` | Session management |
| db | `db.ts` | Database operations |
| export | `export.ts` | Export functionality |
| import | `import.ts` | Import functionality |
| web | `web.ts` | Web interface |
| plug | `plug.ts` | Plugin management |

---

### src/session/ - Session Management

| File | Purpose |
|------|---------|
| `index.ts` | Session entry point |
| `processor.ts` | Message processing |
| `llm.ts` | LLM interaction |
| `message.ts` | Message handling |
| `message-v2.ts` | New message format |
| `schema.ts` | Session schema |
| `session.sql.ts` | SQL operations |
| `summary.ts` | Session summarization |
| `compaction.ts` | Session compaction |
| `overflow.ts` | Overflow handling |
| `revert.ts` | Revert functionality |
| `retry.ts` | Retry logic |
| `projectors.ts` | State projectors |
| `system.ts` | System prompts |
| `prompt.ts` | Prompt management |
| `instruction.ts` | Instruction handling |
| `status.ts` | Status tracking |
| `todo.ts` | Todo management |
| `run-state.ts` | Runtime state |

---

### src/provider/ - AI Provider Abstraction

| File | Purpose |
|------|---------|
| `index.ts` | Provider entry |
| `provider.ts` | Base provider interface |
| `models.ts` | Model definitions |
| `auth.ts` | Authentication |
| `error.ts` | Provider errors |
| `schema.ts` | Schema definitions |
| `transform.ts` | Message transformation |
| `sdk/copilot/` | GitHub Copilot SDK |

**Copilot SDK Structure (src/provider/sdk/copilot/):**

| Directory/File | Purpose |
|----------------|---------|
| `index.ts` | SDK entry |
| `copilot-provider.ts` | Provider implementation |
| `chat/` | Chat completion handling |
| `responses/` | Response processing |
| `responses/tool/` | Tool response handling |

---

### src/tool/ - Agent Tools

| File | Purpose |
|------|---------|
| `bash.ts` | Shell command execution |
| `ls.ts` | Directory listing |
| `edit.ts` | File editing |
| `read.ts` | File reading |
| `glob.ts` | File globbing |
| `grep.ts` | Text search |
| `ripgrep.ts` | Fast text search |
| `codesearch.ts` | Code search |
| `lsp.ts` | LSP integration |
| `websearch.ts` | Web search |
| `question.ts` | Q&A tool |
| `apply_patch.ts` | Patch application |
| `multiedit.ts` | Multi-file editing |
| `todowrite.ts` | Todo writing |

---

### src/server/ - Embedded HTTP Server

| File | Purpose |
|------|---------|
| `index.ts` | Server entry |
| `router.ts` | HTTP router |
| `proxy.ts` | Proxy functionality |
| `mdns.ts` | mDNS discovery |
| `error.ts` | Error handling |
| `routes/` | API route handlers |

---

### src/mcp/ - Model Context Protocol

| File | Purpose |
|------|---------|
| `index.ts` | MCP entry |
| `oauth-callback.ts` | OAuth handling |

---

### src/plugin/ - Plugin System

| File | Purpose |
|------|---------|
| `index.ts` | Plugin entry |
| `loader.ts` | Plugin loader |
| `meta.ts` | Plugin metadata |
| `github-copilot/copilot.ts` | Copilot plugin |

---

### src/lsp/ - Language Server Protocol

| File | Purpose |
|------|---------|
| `index.ts` | LSP entry |
| `client.ts` | LSP client |
| `launch.ts` | Server launch |

---

### src/pty/ - Terminal Emulation

| File | Purpose |
|------|---------|
| `index.ts` | PTY entry |
| `pty.bun.ts` | Bun implementation |
| `pty.node.ts` | Node implementation |

---

### src/storage/ - Data Persistence

| File | Purpose |
|------|---------|
| `db.ts` | Database connection |
| `db.bun.ts` | Bun SQLite |
| `db.node.ts` | Node SQLite |
| `json-migration.ts` | Migration handling |
| `schema.sql.ts` | SQL schema |

---

### src/acp/ - Agent Communication Protocol

| File | Purpose |
|------|---------|
| `index.ts` | ACP entry |
| `agent.ts` | Agent protocol |
| `session.ts` | Session handling |
| `README.md` | Protocol documentation |

---

## Specs Directory

### Module: specs/project.md

| Property | Description |
|----------|-------------|
| **Location** | `specs/project.md` |
| **Purpose** | Project API specification |
| **Content** | REST API endpoints for project management |

**API Endpoints:**
- `GET /project` - List projects
- `POST /project/init` - Initialize project
- `GET /project/:projectID/session` - List sessions
- `POST /project/:projectID/session` - Create session
- `DELETE /project/:projectID/session/:sessionID` - Delete session
- `POST /project/:projectID/session/:sessionID/init` - Initialize session
- `POST /project/:projectID/session/:sessionID/abort` - Abort session
- `POST /project/:projectID/session/:sessionID/share` - Share session
- `GET /project/:projectID/session/:sessionID/message` - Get messages
- `POST /project/:projectID/session/:sessionID/message` - Send message
- `POST /project/:projectID/session/:sessionID/revert` - Revert changes
- `POST /project/:projectID/session/:sessionID/permission/:permissionID` - Handle permission

---

## Technology Stack Summary

### Programming Languages

| Language | Usage |
|----------|-------|
| TypeScript | Primary language for all packages |
| Rust | Tauri desktop backend |
| Python | (Not used in current codebase) |

### Runtimes

| Runtime | Usage |
|---------|-------|
| Bun | Primary runtime for development and CLI |
| Node.js | Fallback runtime, server deployments |
| Cloudflare Workers | Edge deployment |
| Electron | Desktop application |

### Frameworks

| Framework | Usage |
|-----------|-------|
| SolidJS | UI components |
| SolidStart | Full-stack SolidJS |
| Astro | Static site, documentation |
| Hono | API servers |
| Yargs | CLI argument parsing |

### Build Tools

| Tool | Usage |
|------|-------|
| Turbo | Monorepo build orchestration |
| Vite | Frontend bundling |
| esbuild | VS Code extension bundling |
| electron-vite | Electron app bundling |
| electron-builder | Electron app packaging |

### Databases

| Database | Usage |
|----------|-------|
| SQLite (Bun) | Local storage in opencode |
| PlanetScale (MySQL) | Console backend |
| Drizzle ORM | Database abstraction |

### AI/ML

| Tool | Usage |
|------|-------|
| Vercel AI SDK | Unified AI API |
| Anthropic | Claude models |
| OpenAI | GPT models |
| Google Vertex | Gemini models |
| GitHub Copilot | Copilot integration |

---

## Dependencies Summary

### Workspace Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| effect | 4.0.0-beta.43 | Functional programming |
| hono | 4.10.7 | Web framework |
| solid-js | 1.9.10 | UI framework |
| tailwindcss | 4.1.11 | Styling |
| vite | 7.1.4 | Build tool |
| zod | 4.1.8 | Validation |
| ai | 6.0.149 | AI SDK |
| drizzle-orm | 1.0.0-beta.19-d95b7a4 | ORM |
| shiki | 3.20.0 | Syntax highlighting |
| marked | 17.0.1 | Markdown parsing |

### AI Provider SDKs

| SDK | Purpose |
|-----|---------|
| @ai-sdk/anthropic | Anthropic/Claude |
| @ai-sdk/openai | OpenAI/GPT |
| @ai-sdk/google | Google/Gemini |
| @ai-sdk/amazon-bedrock | AWS Bedrock |
| @ai-sdk/azure | Azure OpenAI |
| @ai-sdk/cohere | Cohere |
| @ai-sdk/groq | Groq |
| @ai-sdk/xai | xAI/Grok |
| @modelcontextprotocol/sdk | MCP support |

---

## File Count Summary

| Directory | File Count |
|-----------|------------|
| packages/opencode/src | 450+ files |
| packages/app | React/Solid app |
| packages/ui | UI components |
| packages/sdk/js | SDK code |
| sdks/vscode | VS Code extension |
| packages/console | Console infrastructure |

---

## Development Commands Reference

### Root Level

```bash
bun install              # Install all dependencies
bun dev                  # Run opencode engine
bun dev:desktop          # Run Tauri desktop
bun dev:web              # Run web UI
bun dev:console          # Run console app
bun dev:storybook        # Run Storybook
bun typecheck            # Type check all packages
```

### Package Level

```bash
# opencode
cd packages/opencode && bun run dev
cd packages/opencode && bun run build
cd packages/opencode && bun run test

# app
cd packages/app && bun run dev
cd packages/app && bun run build
cd packages/app && bun run test:e2e

# desktop
cd packages/desktop && bun run tauri dev
cd packages/desktop && bun run tauri build

# console
cd packages/console/app && bun run dev

# sdk
cd packages/sdk/js && bun run build
```