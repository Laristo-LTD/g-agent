# UI and Desktop Applications

This document provides a system-level overview of the OpenCode AI coding agent's user interface and desktop application architecture.

## Overview

OpenCode provides multiple UI delivery channels for its AI coding agent:

| Channel | Technology | Description |
|---------|------------|-------------|
| Web App | SolidJS + Vite | Browser-based application (`packages/app`) |
| UI Library | SolidJS + TailwindCSS | Shared component library (`packages/ui`) |
| Tauri Desktop | Tauri v2 + Rust | Native desktop app for Windows/macOS/Linux (`packages/desktop`) |
| Electron Desktop | Electron + Node.js | Alternative desktop runtime (`packages/desktop-electron`) |
| Documentation | Astro + Starlight | Developer documentation site (`packages/web`) |
| Component Gallery | Storybook | Interactive component documentation (`packages/storybook`) |

## SolidJS Usage

SolidJS is the foundational UI framework across all OpenCode applications. The framework provides fine-grained reactivity with no virtual DOM overhead, making it ideal for real-time collaborative coding interfaces.

### Why SolidJS?

- **Fine-grained reactivity**: Direct DOM updates without virtual DOM diffing
- **Small bundle size**: Minimal overhead compared to React alternatives
- **TypeScript-first**: Excellent TypeScript support with minimal type gymnastics
- **Component composition**: Familiar patterns for developers from React/Vue backgrounds

### Shared SolidJS Primitives

```typescript
// Common patterns used across packages
import { createSignal, createMemo, createEffect } from "solid-js"
import { createStore } from "solid-js/store"
import { For, Show, Switch, Match } from "solid-js"
```

## Shared Component Library Architecture

### `packages/ui` - Design System Components

The `packages/ui` package provides the foundational design system components used throughout OpenCode. This package is platform-agnostic and depends only on SolidJS.

```
packages/ui/src/
├── components/          # Reusable UI components
│   ├── button.tsx      # Button with variants (primary, secondary, ghost)
│   ├── dialog.tsx      # Modal dialog component
│   ├── tabs.tsx       # Tab navigation with variants
│   ├── select.tsx      # Select dropdown with grouping
│   ├── switch.tsx      # Toggle switch
│   ├── checkbox.tsx    # Checkbox input
│   ├── dropdown-menu.tsx # Context menu system
│   ├── popover.tsx     # Floating content panels
│   ├── markdown.tsx    # Markdown renderer with syntax highlighting
│   ├── icon.tsx        # Icon system (100+ icons)
│   └── ...
├── context/            # Shared context providers
├── i18n/              # Internationalization
├── theme/             # Theme configuration
├── hooks/             # Shared SolidJS hooks
└── styles/            # TailwindCSS configuration
```

### `packages/app` - Application Components

The `packages/app` package provides application-specific components and page layouts built on top of `packages/ui`.

```
packages/app/src/
├── pages/             # Route-level components
│   ├── home.tsx      # Home/landing page
│   ├── layout.tsx    # Main application layout
│   ├── session/      # Session-related views
│   │   ├── session.tsx
│   │   ├── message-timeline.tsx
│   │   ├── terminal-panel.tsx
│   │   └── composer/
│   └── error.tsx     # Error boundary
├── components/       # Application-specific components
│   ├── prompt-input.tsx
│   ├── file-tree.tsx
│   ├── dialog-*.tsx   # Various dialogs
│   └── session/
├── context/          # Application state management
│   ├── command.tsx    # Command palette
│   ├── file.tsx       # File system state
│   ├── models.tsx     # AI model configuration
│   ├── prompt.tsx     # Prompt input state
│   ├── sync.tsx       # Data synchronization
│   └── settings.tsx   # User settings
├── hooks/            # Application hooks
└── i18n/             # Application translations
```

### Dependency Flow

```
packages/app
├── depends on: packages/ui
├── depends on: @opencode-ai/sdk
├── depends on: @opencode-ai/util
└── provides: Complete application UI

packages/ui
├── depends on: solid-js
├── depends on: @kobalte/core
├── depends on: @solid-primitives/*
└── provides: Design system primitives
```

## Tauri Desktop Application

The `packages/desktop` package provides a native desktop application using Tauri v2.

### Architecture Overview

```
packages/desktop/
├── src/                    # SolidJS frontend
│   ├── entry.tsx          # Application entry point
│   ├── app.tsx           # Root component
│   ├── index.tsx         # Public exports
│   ├── bindings.ts       # Generated Tauri bindings
│   └── i18n/            # Translations
├── src-tauri/            # Rust backend
│   ├── src/
│   │   ├── main.rs      # Entry point, display backend detection
│   │   ├── lib.rs       # Main library, Tauri configuration
│   │   ├── server.rs    # Local server management
│   │   ├── cli.rs       # CLI integration
│   │   ├── markdown.rs  # Markdown processing
│   │   └── os/         # Platform-specific code
│   ├── tauri.conf.json  # Tauri configuration
│   └── Cargo.toml       # Rust dependencies
└── package.json          # Node.js configuration
```

### Rust Backend Structure

The Rust backend handles platform-specific operations and native system integration:

| Module | Purpose |
|--------|---------|
| `main.rs` | Entry point, WSL/display backend detection |
| `lib.rs` | Tauri command registration, app initialization |
| `server.rs` | Local server spawning and health checks |
| `cli.rs` | CLI installation and synchronization |
| `markdown.rs` | Server-side markdown rendering |
| `windows.rs` | Windows-specific implementations |
| `linux_windowing.rs` | Linux display backend selection |
| `linux_display.rs` | Wayland/X11 detection |

### Key Tauri Plugins

```toml
# Cargo.toml dependencies
tauri-plugin-opener = "2"
tauri-plugin-shell = "2"
tauri-plugin-dialog = "2"
tauri-plugin-store = "2"
tauri-plugin-clipboard-manager = "2"
tauri-plugin-http = "2"
tauri-plugin-notification = "2"
tauri-plugin-window-state = "2"
tauri-plugin-single-instance = "2"
tauri-plugin-deep-link = "2"
tauri-plugin-decorum = "1.1.1"
```

### Security Model - Capabilities

Tauri v2 uses a capability-based security model. The default capability (`src-tauri/capabilities/default.json`) grants:

```json
{
  "permissions": [
    "core:default",
    "opener:default",
    "shell:default",
    "dialog:default",
    "store:default",
    "os:default",
    "notification:default",
    "http:default",  // Limited to http://* and https://*
    "clipboard-manager:allow-read-image"
  ]
}
```

## Electron Desktop Application

The `packages/desktop-electron` package provides an alternative desktop runtime using Electron.

### Architecture Overview

```
packages/desktop-electron/
├── src/
│   ├── main/           # Main process (Node.js)
│   │   ├── index.ts    # App initialization
│   │   ├── ipc.ts      # IPC handler registration
│   │   ├── windows.ts  # Window management
│   │   ├── server.ts   # Local server spawning
│   │   ├── store.ts    # Persistent storage
│   │   ├── menu.ts     # Application menu
│   │   └── logging.ts   # Logging setup
│   ├── preload/        # Preload scripts
│   │   ├── index.ts    # Context bridge
│   │   └── types.ts    # Type definitions
│   └── renderer/       # Renderer process (SolidJS)
│       ├── index.tsx   # Application entry
│       └── i18n/      # Translations
├── electron-builder.config.ts
└── package.json
```

### IPC Communication

Electron uses a traditional IPC model for main/renderer communication:

**Main Process Handlers:**

| Handler | Purpose |
|---------|---------|
| `await-initialization` | Wait for server startup |
| `store-get/set/delete` | Persistent key-value storage |
| `open-directory-picker` | Native directory dialog |
| `open-file-picker` | Native file dialog |
| `open-path` | Open files/folders externally |
| `check-app-exists` | Check if application is installed |
| `wsl-path` | WSL path conversion |
| `parse-markdown` | Server-side markdown rendering |

**Preload Context Bridge:**

```typescript
contextBridge.exposeInMainWorld("api", {
  killSidecar: () => ipcRenderer.invoke("kill-sidecar"),
  awaitInitialization: (onStep) => ipcRenderer.invoke("await-initialization"),
  storeGet: (name, key) => ipcRenderer.invoke("store-get", name, key),
  storeSet: (name, key, value) => ipcRenderer.invoke("store-set", name, key, value),
  openDirectoryPicker: (opts) => ipcRenderer.invoke("open-directory-picker", opts),
  // ... more methods
})
```

## Web Documentation Site

The `packages/web` package provides the developer documentation using Astro and Starlight.

### Configuration

```javascript
// astro.config.mjs
starlight({
  title: "OpenCode",
  defaultLocale: "root",
  locales: {
    root: { label: "English", lang: "en" },
    "zh-cn": { label: "简体中文", lang: "zh-CN" },
    // ... 20+ supported locales
  },
  // Integration with SolidJS for interactive components
  integrations: [solidJs()],
})
```

### Supported Locales

- English, Chinese (Simplified/Traditional), Japanese, Korean
- German, French, Spanish, Portuguese, Italian
- Russian, Polish, Dutch, Danish, Norwegian
- Arabic, Thai, Turkish, Bosnian

## Storybook Component Gallery

The `packages/storybook` package provides an interactive component documentation site.

### Configuration

```typescript
// .storybook/main.ts
export default defineMain({
  framework: { name: "storybook-solidjs-vite" },
  stories: ["../../ui/src/**/*.stories.@(js|jsx|mjs|ts|tsx)"],
  addons: [
    "@storybook/addon-onboarding",
    "@storybook/addon-docs",
    "@storybook/addon-a11y",
    "@storybook/addon-vitest",
  ],
})
```

### Mock System

Storybook uses a mock system to provide isolated component testing:

```
.storybook/mocks/
├── app/context/     # Mocked application contexts
├── solid-router.tsx # Mocked router
└── ...
```

## TailwindCSS Styling Approach

### Configuration

TailwindCSS is configured as a Vite plugin across all UI packages:

```javascript
// vite.config.ts
import tailwindcss from "@tailwindcss/vite"
```

### Design Tokens

The design system uses TailwindCSS for consistent styling:

| Token | Usage |
|-------|-------|
| `text-*-*` | Typography (size, weight) |
| `bg-*-*` | Background colors |
| `text-*-*` | Text colors |
| `border-*-*` | Border colors |
| `data-component` | Component identification |
| `data-slot` | Component part identification |

### Component Data Attributes

Components use consistent data attributes for styling hooks:

```html
<div data-component="button" data-size="normal" data-variant="secondary">
  <span data-slot="button-content">Click me</span>
</div>
```

## Component Design System Principles

### 1. Composition Over Configuration

Components are designed for composition rather than having numerous props:

```typescript
// Preferred: Composable sub-components
<Dialog>
  <Dialog.Title>Settings</Dialog.Title>
  <Dialog.Content>
    <Tabs.List>
      <Tabs.Trigger value="general">General</Tabs.Trigger>
    </Tabs.List>
  </Dialog.Content>
</Dialog>
```

### 2. Consistent Slot Patterns

Every component follows consistent slot naming:

| Slot | Purpose |
|------|---------|
| `*-content` | Main content area |
| `*-trigger` | Interactive trigger element |
| `*-header` | Header section |
| `*-footer` | Footer section |
| `*-label` | Label text |
| `*-description` | Descriptive text |

### 3. Accessibility First

All components implement proper ARIA patterns via Kobalte:

```typescript
// Kobalte provides accessible primitives
import { Dialog } from "@kobalte/core/dialog"
import { Select } from "@kobalte/core/select"
```

## State Management

### TanStack Query

Server state is managed with TanStack Query (solid-query):

```typescript
import { QueryClient, QueryClientProvider } from "@tanstack/solid-query"

// Wrap application with QueryProvider
<QueryClientProvider client={client}>
  {children}
</QueryClientProvider>
```

### Application Context

Client-side state is managed through SolidJS context providers:

| Provider | Purpose |
|---------|---------|
| `SettingsProvider` | User preferences |
| `ModelsProvider` | AI model configuration |
| `CommandProvider` | Command palette state |
| `FileProvider` | File system state |
| `TerminalProvider` | Terminal session state |
| `SyncProvider` | Data synchronization |

### SolidJS Store Pattern

```typescript
import { createStore } from "solid-js/store"

const [state, setState] = createStore({
  expanded: [] as string[],
  loading: false,
})
```

## Key Frontend Libraries

| Library | Purpose |
|---------|---------|
| `@kobalte/core` | Accessible UI primitives (dialog, select, tabs, etc.) |
| `motion` | Animation library for smooth transitions |
| `remeda` | Functional programming utilities |
| `@tanstack/solid-query` | Server state management |
| `@solidjs/router` | Client-side routing |
| `@solidjs/meta` | Document metadata (title, meta tags) |
| `shiki` | Syntax highlighting |
| `marked` | Markdown parsing |
| `virtua` | Virtual list for large datasets |
| `solid-list` | List virtualization |

## Platform Integration Patterns

### Web Platform

```typescript
// entry.tsx
const platform: Platform = {
  platform: "web",
  version: pkg.version,
  openLink: (url) => window.open(url, "_blank"),
  notify: (title, body) => new Notification(title, { body }),
  back: () => window.history.back(),
  // ...
}
```

### Tauri Platform

Uses native Tauri APIs for system integration:

```typescript
import { invoke } from "@tauri-apps/api/core"
import { open } from "@tauri-apps/plugin-dialog"

const path = await open({ directory: true })
```

### Electron Platform

Uses Node.js APIs via preload context bridge:

```typescript
const api = window.api
const path = await api.openDirectoryPicker({ title: "Select folder" })
```

## Build and Development

### Development Commands

```bash
# Web app
cd packages/app && bun run dev

# Tauri desktop
cd packages/desktop && bun run tauri dev

# Electron desktop
cd packages/desktop-electron && bun run dev

# Storybook
cd packages/storybook && bun run storybook

# Documentation
cd packages/web && bun run dev
```

### Production Builds

```bash
# Web app
cd packages/app && bun run build

# Tauri desktop
cd packages/desktop && bun run tauri build

# Electron desktop
cd packages/desktop-electron && bun run build
```

## Related Documentation

- [Component Library Details](./components.md)
- [SDK Documentation](./sdks.md)
- [Backend Architecture](../02-backend/README.md)
- [SDK Architecture](../03-sdks/README.md)
