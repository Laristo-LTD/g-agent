# UI Components Reference

This document provides detailed documentation for all UI components in the OpenCode design system.

## Component Architecture Overview

The OpenCode component library is organized into two main packages:

- **`packages/ui`**: Platform-agnostic design system components
- **`packages/app`**: Application-specific components built on top of `packages/ui`

### Component Dependency Hierarchy

```
packages/ui (Design System)
├── @kobalte/core         # Accessible primitives
├── @solid-primitives/*   # Utility primitives
├── solid-js              # Reactivity foundation
└── tailwindcss           # Styling

packages/app (Application)
├── packages/ui           # Design system
├── @opencode-ai/sdk     # SDK types
├── @opencode-ai/util    # Utilities
├── @solidjs/router      # Routing
└── @tanstack/solid-query # State management
```

## Design System Components (packages/ui)

### Button

A versatile button component with multiple variants and sizes.

**File:** `packages/ui/src/components/button.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `size` | `"small" \| "normal" \| "large"` | `"normal"` | Button size |
| `variant` | `"primary" \| "secondary" \| "ghost"` | `"secondary"` | Visual style |
| `icon` | `IconProps["name"]` | `undefined` | Optional leading icon |
| `class` | `string` | `undefined` | Additional CSS class |
| `classList` | `Record<string, boolean>` | `undefined` | Conditional classes |

**Usage:**

```tsx
import { Button } from "@opencode-ai/ui/button"

<Button variant="primary" size="large" icon="plus">
  Create Project
</Button>

<Button variant="ghost" icon="settings">
  Settings
</Button>
```

### Dialog

Modal dialog component with header, description, and customizable content.

**File:** `packages/ui/src/components/dialog.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `title` | `JSXElement` | `undefined` | Dialog title |
| `description` | `JSXElement` | `undefined` | Dialog description |
| `action` | `JSXElement` | `undefined` | Custom action element |
| `size` | `"normal" \| "large" \| "x-large"` | `"normal"` | Dialog size |
| `fit` | `boolean` | `false` | Fit content size |
| `transition` | `boolean` | `false` | Enable animations |
| `open` | `boolean` | `undefined` | Controlled open state |
| `onOpenChange` | `(open: boolean) => void` | `undefined` | Open state change handler |

**Usage:**

```tsx
import { Dialog } from "@opencode-ai/ui/dialog"

<Dialog
  title="Confirm Action"
  description="This action cannot be undone."
  size="large"
>
  <Button onClick={handleConfirm}>Confirm</Button>
</Dialog>
```

### Tabs

Tab navigation component with multiple style variants.

**File:** `packages/ui/src/components/tabs.tsx`

**Sub-components:**

| Component | Purpose |
|-----------|---------|
| `Tabs` | Root container |
| `Tabs.List` | Tab list wrapper |
| `Tabs.Trigger` | Individual tab trigger |
| `Tabs.Content` | Tab content panel |
| `Tabs.SectionTitle` | Section header |

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | `undefined` | Selected tab value |
| `onChange` | `(value: string) => void` | `undefined` | Selection change handler |
| `variant` | `"normal" \| "alt" \| "pill" \| "settings"` | `"normal"` | Visual style |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Layout direction |
| `multiple` | `boolean` | `false` | Allow multiple open |

**Usage:**

```tsx
import { Tabs } from "@opencode-ai/ui/tabs"

<Tabs value={activeTab} onChange={setActiveTab} variant="pill">
  <Tabs.List>
    <Tabs.Trigger value="files">Files</Tabs.Trigger>
    <Tabs.Trigger value="terminal">Terminal</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Content value="files">
    <FileTree />
  </Tabs.Content>
  <Tabs.Content value="terminal">
    <Terminal />
  </Tabs.Content>
</Tabs>
```

### Select

A dropdown select component with support for grouping and search.

**File:** `packages/ui/src/components/select.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `options` | `T[]` | `[]` | Available options |
| `current` | `T \| undefined` | `undefined` | Selected value |
| `value` | `(item: T) => string` | `undefined` | Option value extractor |
| `label` | `(item: T) => string` | `undefined` | Option label extractor |
| `groupBy` | `(item: T) => string` | `undefined` | Grouping function |
| `onSelect` | `(value: T \| undefined) => void` | `undefined` | Selection handler |
| `placeholder` | `string` | `undefined` | Placeholder text |
| `triggerVariant` | `"settings"` | `undefined` | Trigger style variant |

**Usage:**

```tsx
import { Select } from "@opencode-ai/ui/select"

<Select
  options={models}
  current={selectedModel}
  value={(m) => m.id}
  label={(m) => m.name}
  groupBy={(m) => m.provider}
  onSelect={(model) => setSelectedModel(model)}
>
  {(model) => (
    <div>
      <span>{model.name}</span>
      <span class="text-text-weak">{model.provider}</span>
    </div>
  )}
</Select>
```

### Switch

A toggle switch component for boolean settings.

**File:** `packages/ui/src/components/switch.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `checked` | `boolean` | `undefined` | Controlled checked state |
| `onChange` | `(checked: boolean) => void` | `undefined` | Change handler |
| `hideLabel` | `boolean` | `false` | Hide label visually (still accessible) |
| `description` | `string` | `undefined` | Helper text |

**Usage:**

```tsx
import { Switch } from "@opencode-ai/ui/switch"

<Switch checked={autoSave} onChange={setAutoSave}>
  Auto-save changes
</Switch>
```

### Checkbox

A checkbox component with label and description support.

**File:** `packages/ui/src/components/checkbox.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `checked` | `boolean` | `undefined` | Controlled checked state |
| `indeterminate` | `boolean` | `false` | Indeterminate state |
| `hideLabel` | `boolean` | `false` | Hide label visually |
| `description` | `string` | `undefined` | Helper text |
| `icon` | `JSXElement` | `undefined` | Custom checkmark |

**Usage:**

```tsx
import { Checkbox } from "@opencode-ai/ui/checkbox"

<Checkbox checked={rememberMe} onChange={setRememberMe}>
  Remember me
</Checkbox>
```

### DropdownMenu

A context menu component with submenus, checkboxes, and radio items.

**File:** `packages/ui/src/components/dropdown-menu.tsx`

**Sub-components:**

| Component | Purpose |
|-----------|---------|
| `DropdownMenu` | Root container |
| `DropdownMenu.Trigger` | Menu trigger |
| `DropdownMenu.Content` | Menu content |
| `DropdownMenu.Item` | Menu item |
| `DropdownMenu.Separator` | Divider |
| `DropdownMenu.Group` | Item grouping |
| `DropdownMenu.CheckboxItem` | Checkbox item |
| `DropdownMenu.RadioItem` | Radio item |
| `DropdownMenu.Sub` | Submenu container |
| `DropdownMenu.SubTrigger` | Submenu trigger |
| `DropdownMenu.SubContent` | Submenu content |

**Usage:**

```tsx
import { DropdownMenu } from "@opencode-ai/ui/dropdown-menu"

<DropdownMenu>
  <DropdownMenu.Trigger>
    <IconButton icon="menu" />
  </DropdownMenu.Trigger>
  <DropdownMenu.Content>
    <DropdownMenu.Item onSelect={handleNew}>New File</DropdownMenu.Item>
    <DropdownMenu.Separator />
    <DropdownMenu.CheckboxItem checked={showHidden} onChange={setShowHidden}>
      Show Hidden Files
    </DropdownMenu.CheckboxItem>
  </DropdownMenu.Content>
</DropdownMenu>
```

### Popover

A floating content panel triggered by user interaction.

**File:** `packages/ui/src/components/popover.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `trigger` | `JSXElement` | `undefined` | Trigger element |
| `title` | `JSXElement` | `undefined` | Popover title |
| `description` | `JSXElement` | `undefined` | Popover description |
| `portal` | `boolean` | `true` | Render via portal |
| `open` | `boolean` | `undefined` | Controlled state |
| `onOpenChange` | `(open: boolean) => void` | `undefined` | State change handler |

**Usage:**

```tsx
import { Popover } from "@opencode-ai/ui/popover"

<Popover trigger={<IconButton icon="info" />}>
  <Popover.Title>Information</Popover.Title>
  <Popover.Body>Helpful information here</Popover.Body>
</Popover>
```

### Icon

A comprehensive icon system with 100+ SVG icons.

**File:** `packages/ui/src/components/icon.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `name` | `keyof typeof icons` | `required` | Icon name |
| `size` | `"small" \| "normal" \| "medium" \| "large"` | `"normal"` | Icon size |

**Available Icons:**

Categories include navigation, file operations, editing, UI controls, providers, and more. Full list in `packages/ui/src/components/icon.tsx`.

**Usage:**

```tsx
import { Icon } from "@opencode-ai/ui/icon"

<Icon name="settings-gear" size="large" />
<Icon name="terminal" size="small" />
<Icon name="check-small" />
```

### Markdown

A markdown renderer with syntax highlighting, copy buttons, and streaming support.

**File:** `packages/ui/src/components/markdown.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `text` | `string` | `required` | Markdown content |
| `cacheKey` | `string` | `undefined` | Cache key for performance |
| `streaming` | `boolean` | `false` | Enable streaming mode |
| `class` | `string` | `undefined` | Additional class |
| `classList` | `Record<string, boolean>` | `undefined` | Conditional classes |

**Features:**

- DOMPurify sanitization
- Syntax highlighting via Shiki
- Copy-to-clipboard for code blocks
- URL detection in inline code
- Streaming animation support
- LRU cache (200 entries)

**Usage:**

```tsx
import { Markdown } from "@opencode-ai/ui/markdown"

<Markdown text={response} streaming={isStreaming} />
```

### SessionTurn

Displays a complete conversation turn with user message, assistant responses, and file diffs.

**File:** `packages/ui/src/components/session-turn.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `sessionID` | `string` | `required` | Session identifier |
| `messageID` | `string` | `required` | Message identifier |
| `messages` | `Message[]` | `undefined` | Message list |
| `actions` | `UserActions` | `undefined` | User action handlers |
| `showReasoningSummaries` | `boolean` | `true` | Show reasoning summaries |
| `active` | `boolean` | `undefined` | Active state |
| `status` | `SessionStatus` | `undefined` | Session status |

**Usage:**

```tsx
import { SessionTurn } from "@opencode-ai/ui/session-turn"

<SessionTurn
  sessionID={session.id}
  messageID={userMessage.id}
  showReasoningSummaries={true}
/>
```

### Accordion

An expandable content container with sticky header support.

**File:** `packages/ui/src/components/accordion.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string \| string[]` | `undefined` | Expanded item(s) |
| `onChange` | `(value: string \| string[]) => void` | `undefined` | Change handler |
| `multiple` | `boolean` | `false` | Allow multiple expanded |
| `style` | `JSX.CSSProperties` | `undefined` | CSS variables for offsets |

### Card

A card container with variants for different content types.

**File:** `packages/ui/src/components/card.tsx`

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `"default" \| "error" \| "warning"` | `"default"` | Card variant |
| `class` | `string` | `undefined` | Additional class |

### Other UI Components

| Component | File | Purpose |
|-----------|------|---------|
| `Avatar` | `avatar.tsx` | User/provider avatars |
| `Badge` | `tag.tsx` | Small labels |
| `Collapsible` | `collapsible.tsx` | Expandable sections |
| `FileIcon` | `file-icon.tsx` | File type icons |
| `FileMedia` | `file-media.tsx` | Image/video preview |
| `HoverCard` | `hover-card.tsx` | Hover-triggered popover |
| `ImagePreview` | `image-preview.tsx` | Image viewer |
| `InlineInput` | `inline-input.tsx` | Inline editing |
| `LineComment` | `line-comment.tsx` | Line annotations |
| `List` | `list.tsx` | Virtualized list |
| `Logo` | `logo.tsx` | App logo |
| `Progress` | `progress.tsx` | Progress bar |
| `RadioGroup` | `radio-group.tsx` | Radio button group |
| `ResizeHandle` | `resize-handle.tsx` | Resizable panels |
| `ScrollView` | `scroll-view.tsx` | Scrollable container |
| `Spinner` | `spinner.tsx` | Loading indicator |
| `StickyAccordionHeader` | `sticky-accordion-header.tsx` | Sticky accordion header |
| `TextField` | `text-field.tsx` | Text input with label |
| `TextShimmer` | `text-shimmer.tsx` | Shimmer loading text |
| `TextReveal` | `text-reveal.tsx` | Reveal animation |
| `Typewriter` | `typewriter.tsx` | Typewriter effect |

## Application Components (packages/app)

### PromptInput

The main user input component for interacting with the AI.

**File:** `packages/app/src/components/prompt-input.tsx`

**Features:**

- Multi-line text input with syntax highlighting
- File attachment via drag-and-drop
- Image attachment via clipboard
- Context item selection (@ mentions)
- Slash command support
- Submit handling with Enter/Cmd+Enter

**Usage:**

```tsx
import { PromptInput } from "@/components/prompt-input"

<PromptInput
  onSubmit={(text) => handleSubmit(text)}
  onFileDrop={handleFileDrop}
/>
```

### FileTree

A hierarchical file browser with expand/collapse.

**File:** `packages/app/src/components/file-tree.tsx`

**Features:**

- Expandable folder nodes
- File type icons
- Selection state
- Drag-and-drop support

### Terminal

Embedded terminal emulator using ghostty-web.

**File:** `packages/app/src/components/terminal.tsx`

**Features:**

- Terminal emulator integration
- Terminal tab management
- Session state synchronization

### Session Components

**Session Page Layout:**

```tsx
// packages/app/src/pages/session/session.tsx
├── MessageTimeline      // Scrollable message history
├── TerminalPanel       // Bottom terminal panel
├── SessionSidePanel   // Context and tools sidebar
├── FileTabs           // Open file tabs
└── Composer           // Prompt input and suggestions
```

**Key Session Files:**

| File | Purpose |
|------|---------|
| `session.tsx` | Main session page component |
| `message-timeline.tsx` | Message list container |
| `terminal-panel.tsx` | Bottom terminal drawer |
| `file-tabs.tsx` | Tab bar for open files |
| `session-layout.ts` | Layout configuration |

### Dialog Components

| Component | Purpose |
|-----------|---------|
| `dialog-settings.tsx` | Settings dialog |
| `dialog-select-model.tsx` | Model selection |
| `dialog-select-provider.tsx` | Provider selection |
| `dialog-select-server.tsx` | Server selection |
| `dialog-select-directory.tsx` | Directory picker |
| `dialog-select-file.tsx` | File picker |
| `dialog-select-mcp.tsx` | MCP server selection |
| `dialog-edit-project.tsx` | Project editor |
| `dialog-fork.tsx` | Fork dialog |
| `dialog-manage-models.tsx` | Model management |
| `dialog-connect-provider.tsx` | Provider connection |
| `dialog-custom-provider.tsx` | Custom provider form |
| `dialog-release-notes.tsx` | Release notes display |

### Context Providers

| Provider | File | Purpose |
|---------|------|---------|
| `SettingsProvider` | `context/settings.tsx` | User settings |
| `ModelsProvider` | `context/models.tsx` | AI model config |
| `CommandProvider` | `context/command.tsx` | Command palette |
| `FileProvider` | `context/file.tsx` | File system state |
| `PromptProvider` | `context/prompt.tsx` | Prompt input state |
| `TerminalProvider` | `context/terminal.tsx` | Terminal sessions |
| `SyncProvider` | `context/sync.tsx` | Data synchronization |
| `GlobalSyncProvider` | `context/global-sync.tsx` | Global sync state |
| `ServerProvider` | `context/server.tsx` | Server connections |
| `PermissionProvider` | `context/permission.tsx` | Permission state |
| `NotificationProvider` | `context/notification.tsx` | Notifications |
| `CommentsProvider` | `context/comments.tsx` | Comment threads |
| `LayoutProvider` | `context/layout.tsx` | Layout state |
| `HighlightsProvider` | `context/highlights.tsx` | Text highlights |
| `GlobalSDKProvider` | `context/global-sdk.tsx` | SDK wrapper |

## Key Frontend Libraries

### Kobalte

Kobalte provides accessible UI primitives built on top of SolidJS.

**Components Used:**

- `Dialog`
- `Select`
- `Tabs`
- `Popover`
- `DropdownMenu`
- `Switch`
- `Checkbox`
- `Toast`
- `HoverCard`

**Why Kobalte?**

- Full ARIA compliance
- Keyboard navigation
- Screen reader support
- Customizable styling via data attributes

### Motion

Animation library for smooth transitions.

```tsx
import { motion } from "motion"

<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
/>
```

### TanStack Query

Server state management with caching and synchronization.

```tsx
import { createQuery } from "@tanstack/solid-query"

const modelsQuery = createQuery(() => ({
  queryKey: ["models"],
  queryFn: fetchModels,
  staleTime: 5 * 60 * 1000,
}))
```

## Tauri Desktop Components

### Generated Bindings

The Tauri frontend uses generated TypeScript bindings from Rust code:

**File:** `packages/desktop/src/bindings.ts`

```typescript
import { invoke } from "@tauri-apps/api/core"
import { Channel } from "@tauri-apps/api/event"

// Available commands
export const commands = {
  killSidecar: () => invoke("kill_sidecar"),
  installCli: () => invoke<string>("install_cli"),
  awaitInitialization: (events: Channel) => invoke<ServerReadyData>("await_initialization", { events }),
  getDefaultServerUrl: () => invoke<string | null>("get_default_server_url"),
  setDefaultServerUrl: (url: string | null) => invoke("set_default_server_url", { url }),
  // ... more commands
}

// Event emitters
export const events = {
  loadingWindowComplete: makeEvent("loading-window-complete"),
  sqliteMigrationProgress: makeEvent<SqliteMigrationProgress>("sqlite-migration-progress"),
}
```

### Tauri Plugins

| Plugin | Purpose |
|--------|---------|
| `@tauri-apps/plugin-dialog` | Native file/directory dialogs |
| `@tauri-apps/plugin-shell` | Shell command execution |
| `@tauri-apps/plugin-clipboard-manager` | Clipboard operations |
| `@tauri-apps/plugin-notification` | System notifications |
| `@tauri-apps/plugin-store` | Persistent key-value storage |
| `@tauri-apps/plugin-window-state` | Window position persistence |
| `@tauri-apps/plugin-deep-link` | Deep link handling |
| `@tauri-apps/plugin-opener` | Open URLs/files externally |
| `@tauri-apps/plugin-http` | HTTP requests |
| `@tauri-apps/plugin-os` | OS information |
| `@tauri-apps/plugin-process` | Process management |

## Electron Desktop Components

### Preload API

The preload script exposes a safe API to the renderer:

```typescript
// packages/desktop-electron/src/preload/index.ts
export const api = {
  killSidecar: () => ipcRenderer.invoke("kill-sidecar"),
  awaitInitialization: (onStep) => ipcRenderer.invoke("await-initialization"),
  storeGet: (name, key) => ipcRenderer.invoke("store-get", name, key),
  storeSet: (name, key, value) => ipcRenderer.invoke("store-set", name, key, value),
  storeDelete: (name, key) => ipcRenderer.invoke("store-delete", name, key),
  storeClear: (name) => ipcRenderer.invoke("store-clear", name),
  
  openDirectoryPicker: (opts) => ipcRenderer.invoke("open-directory-picker", opts),
  openFilePicker: (opts) => ipcRenderer.invoke("open-file-picker", opts),
  saveFilePicker: (opts) => ipcRenderer.invoke("save-file-picker", opts),
  
  openPath: (path, app) => ipcRenderer.invoke("open-path", path, app),
  openLink: (url) => ipcRenderer.send("open-link", url),
  
  readClipboardImage: () => ipcRenderer.invoke("read-clipboard-image"),
  showNotification: (title, body) => ipcRenderer.send("show-notification", title, body),
  
  // Window controls
  getWindowFocused: () => ipcRenderer.invoke("get-window-focused"),
  setWindowFocus: () => ipcRenderer.invoke("set-window-focus"),
  showWindow: () => ipcRenderer.invoke("show-window"),
  setTitlebar: (theme) => ipcRenderer.invoke("set-titlebar", theme),
  setBackgroundColor: (color) => ipcRenderer.invoke("set-background-color", color),
  
  // Event listeners
  onSqliteMigrationProgress: (cb) => ipcRenderer.on("sqlite-migration-progress", cb),
  onMenuCommand: (cb) => ipcRenderer.on("menu-command", cb),
  onDeepLink: (cb) => ipcRenderer.on("deep-link", cb),
  
  // Auto-updater
  runUpdater: (alertOnFail) => ipcRenderer.invoke("run-updater", alertOnFail),
  checkUpdate: () => ipcRenderer.invoke("check-update"),
  installUpdate: () => ipcRenderer.invoke("install-update"),
}
```

### Main Process Modules

| Module | File | Purpose |
|--------|------|---------|
| `index.ts` | `src/main/` | App entry point, initialization |
| `ipc.ts` | `src/main/` | IPC handler registration |
| `windows.ts` | `src/main/` | Window creation and management |
| `server.ts` | `src/main/` | Local server spawning |
| `store.ts` | `src/main/` | Persistent storage (electron-store) |
| `menu.ts` | `src/main/` | Application menu |
| `logging.ts` | `src/main/` | Logging setup |
| `markdown.ts` | `src/main/` | Markdown processing |
| `apps.ts` | `src/main/` | Application detection |
| `shell-env.ts` | `src/main/` | Shell environment |
| `migrate.ts` | `src/main/` | Migration utilities |

## Storybook Stories

Each UI component has a corresponding `.stories.tsx` file for documentation and testing:

```
packages/ui/src/components/
├── button.stories.tsx
├── dialog.stories.tsx
├── tabs.stories.tsx
├── select.stories.tsx
├── dropdown-menu.stories.tsx
├── popover.stories.tsx
├── icon.stories.tsx
├── markdown.stories.tsx
├── session-turn.stories.tsx
├── accordion.stories.tsx
├── avatar.stories.tsx
├── card.stories.tsx
└── ...
```

Stories include:

- Default usage examples
- Variant demonstrations
- Interactive controls
- Accessibility checks via @storybook/addon-a11y

## Related Documentation

- [UI/Desktop Overview](./README.md)
- [SDK Documentation](./sdks.md)
