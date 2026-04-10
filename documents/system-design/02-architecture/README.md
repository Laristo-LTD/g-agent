# Architecture

This document describes the system architecture of the OpenCode AI coding agent project.

## Overview

OpenCode is a comprehensive AI-powered development tool built as a monorepo using Bun workspaces and Turbo for efficient build orchestration. The project consists of 19 packages across multiple layers: core engine, clients, SDKs, integrations, and enterprise infrastructure.

```mermaid
graph TB
    subgraph Core["Core Engine"]
        OC[opencode<br/>Main Engine]
        PL[plugin<br/>Plugin System]
        SCR[script<br/>Scripts]
        UT[util<br/>Utilities]
    end

    subgraph Clients["Client Applications"]
        APP[app<br/>Web UI]
        DESK[desktop<br/>Tauri Desktop]
        DESKE[desktop-electron<br/>Electron Desktop]
        WEB[web<br/>Marketing/Docs]
    end

    subgraph Integrations["Integrations"]
        SDK[sdks/vscode<br/>VS Code Extension]
        SLACK[slack<br/>Slack Bot]
        GIT[github<br/>GitHub App]
    end

    subgraph Console["Console Infrastructure"]
        CORE[console-core<br/>Core Logic]
        FUNC[console-function<br/>Cloudflare Workers]
        MAIL[console-mail<br/>Email Templates]
        RES[console-resource<br/>Resources]
        CAPP[console-app<br/>Console Web UI]
    end

    subgraph Enterprise["Enterprise"]
        ENT[enterprise<br/>Enterprise Server]
    end

    subgraph Shared["Shared"]
        UI[ui<br/>UI Components]
        SB[storybook<br/>Storybook]
    end

    OC --> PL
    OC --> UT
    OC --> SCR
    APP --> SDK
    DESK --> APP
    DESKE --> APP
    APP --> UI
    CORE --> UT
    CAPP --> UI
    CAPP --> CORE
    FUNC --> CORE
    ENT --> UT
    ENT --> UI
```

## Monorepo Structure

### Workspace Configuration

The root `package.json` defines Bun workspaces that include:
- `packages/*` - All packages under packages directory
- `packages/console/*` - Console-specific packages
- `packages/sdk/js` - JavaScript SDK
- `packages/slack` - Slack integration

### Build System (Turbo)

Turbo is configured with the following pipeline stages:

| Task | Description |
|------|-------------|
| `typecheck` | TypeScript type checking for all packages |
| `build` | Production builds with `dist/**` outputs |
| `test` | Unit tests (runs from package directories) |
| `test:ci` | CI test with JUnit XML output |

### Global Environment Variables

Turbo passes through the following environment variables globally:
- `CI` - CI environment detection
- `OPENCODE_DISABLE_SHARE` - Disable sharing features

## Package Inventory

### Core Packages

#### opencode (Main Engine)

**Location:** `packages/opencode/`

**Purpose:** The central AI coding agent engine that powers all OpenCode functionality.

**Technology Stack:**
- TypeScript with Effect framework
- Bun runtime (primary) / Node.js (fallback)
- SQLite (via Drizzle ORM) for local storage
- node-pty for terminal emulation
- WebSocket for real-time communication

**Key Modules:**
| Module | Location | Purpose |
|--------|----------|---------|
| CLI | `src/cli/` | Command-line interface and TUI |
| Session | `src/session/` | Chat session management and LLM orchestration |
| Provider | `src/provider/` | AI model provider abstraction (OpenAI, Anthropic, etc.) |
| Tool | `src/tool/` | Agent tools (bash, edit, search, etc.) |
| Agent | `src/agent/` | Core agent logic |
| MCP | `src/mcp/` | Model Context Protocol integration |
| Plugin | `src/plugin/` | Plugin system |
| Server | `src/server/` | Embedded HTTP server for desktop/web clients |

**Dependencies:** 70+ packages including AI SDKs, file system utilities, git integration

---

#### @opencode-ai/plugin

**Location:** `packages/plugin/`

**Purpose:** Plugin system for extending OpenCode functionality.

**Technology Stack:** TypeScript, Zod for schema validation

**Exports:**
- `.` - Main plugin interface
- `./tool` - Tool plugin API
- `./tui` - TUI extension API

**Dependencies:** `@opencode-ai/sdk`, Zod

---

#### @opencode-ai/script

**Location:** `packages/script/`

**Purpose:** Shared scripts and utilities for build and deployment tasks.

**Technology Stack:** TypeScript, Semver

---

#### @opencode-ai/util

**Location:** `packages/util/`

**Purpose:** Common utility functions shared across packages.

**Technology Stack:** TypeScript, Zod

---

### Client Applications

#### @opencode-ai/app (Web UI)

**Location:** `packages/app/`

**Purpose:** Web-based user interface for OpenCode, serving as the primary frontend for both browser and embedded usage.

**Technology Stack:**
- SolidJS with SolidStart
- Vite build system
- Tailwind CSS
- TanStack Query for data fetching
- Playwright for E2E testing

**Features:**
- Terminal emulator (ghostty-web)
- File tree with fuzzy search (fuzzysort)
- Code editing with syntax highlighting (shiki)
- Markdown rendering (marked)
- Drag and drop support (@thisbeyond/solid-dnd)

**Dependencies:** `@opencode-ai/ui`, `@opencode-ai/sdk`, `@opencode-ai/util`

---

#### @opencode-ai/desktop (Tauri Desktop)

**Location:** `packages/desktop/`

**Purpose:** Native desktop application built with Tauri v2.

**Technology Stack:**
- Tauri v2 (Rust backend)
- SolidJS frontend
- Vite build system
- Tailwind CSS

**Features:**
- Native window management
- System tray integration
- Auto-updater
- Deep linking support
- Clipboard access
- Shell integration

**Dependencies:** `@opencode-ai/app`, `@opencode-ai/ui`

---

#### @opencode-ai/desktop-electron (Electron Desktop)

**Location:** `packages/desktop-electron/`

**Purpose:** Alternative desktop application using Electron.

**Technology Stack:**
- Electron 40
- Electron-vite
- Electron-builder for packaging

**Features:**
- Cross-platform support (macOS, Windows, Linux)
- node-pty for terminal emulation
- Auto-update via electron-updater

**Dependencies:** `@opencode-ai/app`, `@opencode-ai/ui`

---

#### @opencode-ai/web (Marketing/Documentation)

**Location:** `packages/web/`

**Purpose:** Public website with marketing content and documentation.

**Technology Stack:**
- Astro 5 with Starlight
- SolidJS components
- Cloudflare Pages deployment
- Shiki for code syntax highlighting

**Features:**
- Static site generation
- Markdown documentation
- Dark/light theme support
- Custom docs theme (toolbeam-docs-theme)

---

### UI Components

#### @opencode-ai/ui

**Location:** `packages/ui/`

**Purpose:** Shared UI component library for all OpenCode applications.

**Technology Stack:**
- SolidJS
- Tailwind CSS
- Kobalte for accessible components
- Motion for animations

**Exports:**
- Components (`./src/components/*.tsx`)
- Theme system (`./theme`)
- Hooks (`./hooks`)
- Context (`./context`)
- Icons (provider, file-type, app)

**Features:**
- Pierre diff rendering
- Markdown with KaTeX support
- Code highlighting
- Virtual lists for large datasets

**Dependencies:** `@opencode-ai/sdk`, `@opencode-ai/util`

---

#### @opencode-ai/storybook

**Location:** `packages/storybook/`

**Purpose:** Storybook environment for UI component development and documentation.

**Technology Stack:**
- Storybook 10
- SolidJS integration
- Vite builder

---

### SDKs

#### @opencode-ai/sdk (JavaScript SDK)

**Location:** `packages/sdk/js/`

**Purpose:** JavaScript SDK for interacting with OpenCode API.

**Technology Stack:** TypeScript, OpenAPI code generation

**Exports:**
- `.` - Main SDK
- `./client` - Client SDK
- `./server` - Server SDK
- `./v2` - Version 2 API

---

#### opencode (VS Code Extension)

**Location:** `sdks/vscode/`

**Purpose:** Visual Studio Code extension integrating OpenCode into the IDE.

**Technology Stack:**
- TypeScript
- VS Code extension API
- esbuild for bundling

**Features:**
- Terminal-based UI in VS Code
- Quick launch via keyboard shortcuts
- File reference insertion
- Context awareness (current file, selection)

**Keybindings:**
- `Cmd+Esc` / `Ctrl+Esc` - Open OpenCode
- `Cmd+Shift+Esc` / `Ctrl+Shift+Esc` - New session
- `Cmd+Alt+K` / `Ctrl+Alt+K` - Insert file reference

---

### Integrations

#### @opencode-ai/slack

**Location:** `packages/slack/`

**Purpose:** Slack bot for creating OpenCode sessions from Slack conversations.

**Technology Stack:**
- Slack Bolt framework
- Hono web framework

**Features:**
- Thread-based sessions
- Message context sharing

---

#### @opencode-ai/github

**Location:** `packages/github/`

**Purpose:** GitHub App integration (referenced but package.json not found).

---

### Console Infrastructure

#### @opencode-ai/console-core

**Location:** `packages/console/core/`

**Purpose:** Core backend logic for the OpenCode console web application.

**Technology Stack:**
- Hono framework
- Drizzle ORM
- PlanetScale MySQL
- Stripe for payments
- AWS SDK for S3

**Features:**
- User and organization management
- Billing and subscription handling
- API key management
- Usage tracking

---

#### @opencode-ai/console-function

**Location:** `packages/console/function/`

**Purpose:** Cloudflare Workers functions for console API endpoints.

**Technology Stack:**
- Hono framework
- Cloudflare Workers runtime
- AI SDK (Anthropic, OpenAI)

**Features:**
- Authentication via OpenAuth.js
- API routing and validation
- Resource management

---

#### @opencode-ai/console-mail

**Location:** `packages/console/mail/`

**Purpose:** Email templates for transactional emails.

**Technology Stack:**
- JSX Email
- React for template rendering

---

#### @opencode-ai/console-resource

**Location:** `packages/console/resource/`

**Purpose:** Shared resources for Cloudflare Workers.

**Technology Stack:**
- Cloudflare Workers
- TypeScript

**Exports:**
- Cloudflare-specific (production)
- Node.js fallback (development)

---

#### @opencode-ai/console-app

**Location:** `packages/console/app/`

**Purpose:** Console web application for OpenCode platform management.

**Technology Stack:**
- SolidStart
- Nitro server
- Chart.js for analytics
- Stripe integration

**Features:**
- Dashboard with usage analytics
- Organization management
- Subscription management
- API key management

---

### Enterprise

#### @opencode-ai/enterprise

**Location:** `packages/enterprise/`

**Purpose:** Enterprise server deployment with enhanced security and control.

**Technology Stack:**
- SolidStart
- Hono framework
- Nitro server
- Cloudflare Workers support
- AWS Signature v4

**Features:**
- Self-hosted deployment option
- SSO integration
- Audit logging
- Enhanced security

---

### Function Package

#### @opencode-ai/function

**Location:** `packages/function/`

**Purpose:** Serverless function utilities.

**Technology Stack:**
- Hono framework
- jose for JWT handling
- Octokit for GitHub API

---

## Technology Choices by Layer

### Frontend Layer

| Component | Technology | Rationale |
|-----------|------------|------------|
| UI Framework | SolidJS | Fine-grained reactivity, excellent performance |
| Styling | Tailwind CSS | Utility-first, consistent design system |
| Animation | Motion | Smooth, performant animations |
| Data Fetching | TanStack Query | Caching, optimistic updates |
| Markdown | marked + shiki | Customizable rendering with syntax highlighting |
| Icons | Custom sprite sheet | Optimal bundle size |

### Backend Layer

| Component | Technology | Rationale |
|-----------|------------|------------|
| Web Framework | Hono | Edge-ready, fast, TypeScript-first |
| API Framework | Zod + OpenAPI | Type-safe validation and documentation |
| Database | MySQL (PlanetScale) | Serverless, globally distributed |
| ORM | Drizzle | Type-safe, lightweight |
| Auth | OpenAuth.js | OAuth 2.0 / OpenID Connect |

### AI/ML Layer

| Component | Technology | Rationale |
|-----------|------------|------------|
| AI SDK | Vercel AI SDK | Unified API for multiple providers |
| Providers | OpenAI, Anthropic, Google, etc. | Support for major LLM providers |
| Embeddings | Various via AI SDK | Flexible embedding provider support |

### Native/Desktop Layer

| Component | Technology | Rationale |
|-----------|------------|------------|
| Desktop Framework | Tauri v2 | Rust-based, secure, lightweight |
| Terminal | node-pty + ghostty-web | Cross-platform terminal emulation |
| Auto-update | Tauri's updater | Secure code signing and updates |

### Build/DevOps Layer

| Component | Technology | Rationale |
|-----------|------------|------------|
| Runtime | Bun | Fast installation, native TypeScript |
| Monorepo | Bun workspaces | Native workspace support |
| Build | Turbo | Incremental builds, caching |
| Hosting | Cloudflare Pages/Workers | Edge deployment |
| Database | PlanetScale (MySQL) | Serverless, highly available |

## Environment and Deployment Targets

### Package Deployment Matrix

| Package | Deployment Target | Environment |
|---------|-------------------|-------------|
| opencode | Local CLI / Server | Node.js / Bun |
| @opencode-ai/app | Vite dev server / Static | Browser |
| @opencode-ai/desktop | Native executable | Windows/macOS/Linux |
| @opencode-ai/desktop-electron | Native executable | Windows/macOS/Linux |
| @opencode-ai/web | Cloudflare Pages | Edge |
| @opencode-ai/sdk | npm registry | Browser / Node.js |
| @opencode-ai/console-app | Cloudflare Workers | Edge |
| @opencode-ai/console-function | Cloudflare Workers | Edge |
| @opencode-ai/console-core | SST (AWS) | Cloud |
| @opencode-ai/enterprise | Cloudflare Workers / Node | Cloud / Self-hosted |
| @opencode-ai/slack | Node.js | Server |

### Development Workflows

```bash
# Full development setup
bun install

# Run web UI development
bun dev:web

# Run desktop app (Tauri)
bun dev:desktop

# Run Electron desktop
bun --cwd packages/desktop-electron dev

# Run console app
bun dev:console

# Run Storybook
bun dev:storybook

# Run opencode engine directly
bun dev

# Type checking across all packages
bun typecheck
```

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant TUI as TUI (opencode)
    participant Server as Server
    participant Provider as AI Provider
    participant Storage as SQLite

    User->>TUI: Input command
    TUI->>Server: API request
    Server->>Provider: LLM request
    Provider-->>Server: LLM response
    Server->>Storage: Persist session
    Storage-->>Server: Ack
    Server-->>TUI: Response
    TUI-->>User: Display result
```

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Client as @opencode-ai/app
    participant Auth as OpenAuth.js
    participant Console as Console API

    User->>Client: Login request
    Client->>Auth: Redirect to OAuth
    Auth->>User: OAuth consent
    User->>Auth: Approve
    Auth-->>Client: Authorization code
    Client->>Auth: Exchange code for tokens
    Auth-->>Client: Access tokens
    Client->>Console: API request with token
    Console-->>Client: Protected resource
```

### Plugin Security

- Plugins run in isolated contexts
- Permission system for sensitive operations (file system, network)
- Sandboxed execution for untrusted plugins
- Configurable tool allowlists

## Extension Points

### Plugin System

The plugin system (`@opencode-ai/plugin`) provides:

1. **Tool Plugins** - Extend agent capabilities with custom tools
2. **TUI Plugins** - Add UI components to the terminal interface
3. **Provider Plugins** - Support additional AI providers

### MCP Integration

Model Context Protocol support via `@modelcontextprotocol/sdk`:
- Connect to external MCP servers
- Expose OpenCode tools as MCP resources
- Bi-directional tool invocation

## Performance Considerations

### Build Optimization

- Turbo caching for incremental builds
- Native Bun module resolution
- Vite for fast HMR in development
- esbuild for VS Code extension bundling

### Runtime Optimization

- SolidJS fine-grained reactivity
- Virtual scrolling for large lists
- Streaming responses for LLM interactions
- Lazy loading for heavy components

### Database Optimization

- SQLite for local data (fast, no server)
- PlanetScale for global deployment (MySQL compatible)
- Connection pooling via Drizzle
- Query optimization with indexes

## Future Considerations

- Enhanced collaboration features
- Advanced code search capabilities
- Improved enterprise security features
- Additional IDE integrations