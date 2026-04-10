# IDE Integrations

This document provides detailed documentation on OpenCode's integration with various IDEs and editors, covering VS Code extension, ACP protocol, and other editor-specific features.

## Table of Contents

1. [Integration Overview](#1-integration-overview)
2. [VS Code Extension](#2-vs-code-extension)
3. [ACP Protocol Details](#3-acp-protocol-details)
4. [Zed Integration](#4-zed-integration)
5. [JetBrains Integration](#5-jetbrains-integration)
6. [Neovim Integration](#6-neovim-integration)
7. [Emacs Integration](#7-emacs-integration)
8. [Feature Comparison](#8-feature-comparison)

---

## 1. Integration Overview

### 1.1 Integration Architecture

OpenCode provides multiple integration paths for different editors:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Integration Methods                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    VS Code / Cursor / Windsurf                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │  Extension  │  │   Terminal  │  │   Quick     │            │   │
│  │  │             │  │ Integration │  │   Launch    │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │              Zed / JetBrains / Neovim / Emacs                    │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │                    ACP Native Integration                │    │   │
│  │  │              (JSON-RPC over stdio subprocess)            │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Integration Methods

| Method | Description | Editors |
|--------|-------------|---------|
| **Extension** | Native IDE extension | VS Code, Cursor, Windsurf |
| **ACP Native** | Built-in ACP support | Zed, JetBrains |
| **Plugin** | Third-party plugins | Neovim (multiple), Emacs |
| **Manual** | Manual process launch | Any editor |

---

## 2. VS Code Extension

### 2.1 Installation

The VS Code extension is available on the VS Code Marketplace:

```
View → Extensions → Search "OpenCode"
```

Or via command line:

```bash
code --install-extension opencode-ai.opencode
```

### 2.2 Features

| Feature | Description |
|---------|-------------|
| **Quick Launch** | Open OpenCode with current file/selection |
| **Terminal Integration** | Run in integrated terminal |
| **Path Insertion** | Insert file references into chat |
| **Shortcut Support** | Configurable keyboard shortcuts |

### 2.3 Extension Architecture

```typescript
// Core extension implementation
export function activate(context: vscode.ExtensionContext) {
  // 1. Create terminal with environment
  const terminal = vscode.window.createTerminal({
    name: "opencode",
    env: {
      _EXTENSION_OPENCODE_PORT: port.toString(),
      OPENCODE_CALLER: "vscode",
    },
  })

  // 2. Register commands
  const commands = [
    vscode.commands.registerCommand("opencode.openTerminal", () => {
      terminal.sendText(`opencode --port ${port}`)
      terminal.show()
    }),

    vscode.commands.registerCommand("opencode.openNewTerminal", () => {
      // Open in new terminal tab
      const newTerminal = vscode.window.createTerminal({
        name: "opencode",
        env: { _EXTENSION_OPENCODE_PORT: port.toString() },
      })
      newTerminal.sendText(`opencode --port ${port}`)
      newTerminal.show()
    }),

    vscode.commands.registerCommand("opencode.addFilepathToTerminal", async () => {
      // Get current file/selection
      const editor = vscode.window.activeTextEditor
      const selection = editor?.selection
      const document = editor?.document

      if (document) {
        const filePath = document.uri.fsPath
        const lineStart = selection?.start.line ?? 1
        const lineEnd = selection?.end.line ?? lineStart

        // Insert path syntax
        terminal.sendText(`@${filePath}${lineStart !== lineEnd ? `#L${lineStart}-L${lineEnd}` : ''}`)
      }
    }),
  ]

  context.subscriptions.push(...commands)
}
```

### 2.4 Keyboard Shortcuts

| Shortcut | Command | Action |
|----------|---------|--------|
| `Ctrl+Escape` | `opencode.openTerminal` | Open OpenCode |
| `Ctrl+Shift+Escape` | `opencode.openNewTerminal` | Open in new tab |
| `Ctrl+Alt+K` | `opencode.addFilepathToTerminal` | Insert file path |

### 2.5 Configuration Options

```json
{
  "opencode.port": {
    "type": "number",
    "default": 4096,
    "description": "Port for OpenCode server"
  },
  "opencode.autoOpen": {
    "type": "boolean",
    "default": true,
    "description": "Open terminal automatically"
  },
  "opencode.includeSelection": {
    "type": "boolean",
    "default": true,
    "description": "Include current selection when opening"
  }
}
```

### 2.6 Communication Protocol

The extension communicates with OpenCode via:

1. **HTTP API**: Configuration and status
2. **Terminal Input/Output**: Chat messages
3. **Environment Variables**: Port and caller info

---

## 3. ACP Protocol Details

### 3.1 Protocol Overview

The Agent Client Protocol (ACP) is a JSON-RPC 2.0 based protocol for IDE-editor communication:

- **Transport**: stdio (subprocess)
- **Format**: JSON-RPC 2.0
- **Direction**: Bidirectional streaming

### 3.2 Initialization Flow

```typescript
// Step 1: IDE sends initialize
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "1.0.0",
    "capabilities": {
      "streaming": true,
      "tools": true,
      "resources": true
    },
    "clientInfo": {
      "name": "cursor",
      "version": "1.0.0"
    }
  }
}

// Step 2: Server responds
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "1.0.0",
    "capabilities": {
      "streaming": false,
      "tools": true
    },
    "serverInfo": {
      "name": "opencode",
      "version": "1.0.0"
    }
  }
}
```

### 3.3 Session Management

#### Create Session

```typescript
// Request
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/new",
  "params": {
    "options": {
      "title": "My Session",
      "agent": "build"
    }
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "sessionId": "sess_abc123",
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

#### Send Message

```typescript
// Request
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123",
    "message": {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Write a hello world program"
        },
        {
          "type": "resource",
          "uri": "file:///path/to/existing.ts"
        }
      ]
    }
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "messageId": "msg_xyz789",
    "stopReason": "end_turn",
    "usage": {
      "inputTokens": 100,
      "outputTokens": 250
    }
  }
}
```

### 3.4 Tool Execution

#### Tool Call Request

```typescript
// IDE receives notification
{
  "jsonrpc": "2.0",
  "method": "tool_call",
  "params": {
    "callId": "call_123",
    "tool": "read_file",
    "arguments": {
      "path": "/project/src/main.ts"
    }
  }
}

// IDE responds
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tool_call/update",
  "params": {
    "callId": "call_123",
    "status": "in_progress"
  }
}

// IDE sends result
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tool_call/update",
  "params": {
    "callId": "call_123",
    "status": "completed",
    "result": {
      "content": [
        {
          "type": "text",
          "text": "console.log('Hello, World!');"
        }
      ]
    }
  }
}
```

### 3.5 Permission System

```typescript
// Permission request
{
  "jsonrpc": "2.0",
  "method": "permission/ask",
  "params": {
    "permission": "edit_file",
    "message": "Would you like to edit src/main.ts?",
    "arguments": {
      "path": "/project/src/main.ts"
    }
  }
}

// Permission response
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "permission/respond",
  "params": {
    "permission": "edit_file",
    "response": "allow"  // or "deny" or "once"
  }
}
```

### 3.6 Event Notifications

```typescript
// Message part updated
{
  "jsonrpc": "2.0",
  "method": "message/part_updated",
  "params": {
    "messageId": "msg_xyz789",
    "partId": "part_001",
    "part": {
      "type": "text",
      "text": "I'll help you write a hello world program...",
      "delta": true
    }
  }
}

// Tool execution started
{
  "jsonrpc": "2.0",
  "method": "tool/executing",
  "params": {
    "tool": "read_file",
    "arguments": {...}
  }
}

// Tool execution completed
{
  "jsonrpc": "2.0",
  "method": "tool/completed",
  "params": {
    "tool": "read_file",
    "result": {...}
  }
}
```

### 3.7 ACP Methods Summary

| Method | Direction | Description |
|--------|-----------|-------------|
| `initialize` | Bidirectional | Protocol initialization |
| `session/new` | IDE → Server | Create new session |
| `session/load` | IDE → Server | Load existing session |
| `session/list` | IDE → Server | List all sessions |
| `session/prompt` | IDE → Server | Send message |
| `session/abort` | IDE → Server | Abort generation |
| `tool_call` | Server → IDE | Request tool execution |
| `tool_call/update` | IDE → Server | Report tool status |
| `permission/ask` | Server → IDE | Request permission |
| `permission/respond` | IDE → Server | Permission response |
| `message/part_updated` | Server → IDE | Message update |
| `session/shared` | Server → IDE | Session shared |

---

## 4. Zed Integration

### 4.1 Configuration

**File**: `~/.config/zed/settings.json`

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

### 4.2 Keymap Configuration

**File**: `~/.config/zed/keymap.json`

```json
{
  "contexts": {
    "Global": [
      {
        "key": "cmd-alt-o",
        "command": "agent::Toggle"
      }
    ]
  }
}
```

### 4.3 Features

| Feature | Status | Notes |
|---------|--------|-------|
| ACP Native | ✅ Full | Built-in support |
| Session Management | ✅ | Create, load, list |
| Tool Calls | ✅ | Via ACP |
| Streaming | ⚠️ Limited | Partial support |
| Permissions | ✅ | Via ACP |

---

## 5. JetBrains Integration

### 5.1 Configuration

**File**: `~/.config/jetbrains/acp.json`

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

### 5.2 Plugin Setup

1. Install the **OpenCode** plugin from JetBrains Marketplace
2. Configure the executable path in plugin settings
3. Set keyboard shortcut (default: `Ctrl+Shift+O`)

### 5.3 Features

| Feature | Status | Notes |
|---------|--------|-------|
| ACP Native | ✅ Full | Via plugin |
| Session Management | ✅ | Via ACP |
| Tool Calls | ✅ | Via ACP |
| Inline Completion | ✅ | With extension |
| Keyboard Shortcut | ✅ | Configurable |

---

## 6. Neovim Integration

### 6.1 Integration Options

Neovim has multiple integration paths:

| Plugin | Description | ACP Support |
|--------|-------------|-------------|
| **Avante.nvim** | General AI integration | ✅ |
| **CodeCompanion.nvim** | Chat-based AI | ✅ |
| **ollama** | Local models | ❌ |
| **copilot.lua** | GitHub Copilot | ❌ |

### 6.2 Avante.nvim Configuration

```lua
-- ~/.config/nvim/lua/plugins/avante.lua
return {
  "yetone/avante.nvim",
  opts = {
    provider = "opencode",
    opencode = {
      -- OpenCode configuration
      command = "opencode",
      args = { "acp" },
    },
  },
}
```

```lua
-- Alternative: Multiple providers
return {
  "yetone/avante.nvim",
  opts = {
    providers = {
      opencode = {
        -- Primary provider
        command = "opencode",
        args = { "acp" },
      },
      anthropic = {
        -- Fallback provider
        command = "openai-compatible",
        url = "https://api.anthropic.com",
      },
    },
    default_provider = "opencode",
  },
}
```

### 6.3 CodeCompanion.nvim Configuration

```lua
-- ~/.config/nvim/lua/plugins/codecompanion.lua
return {
  "olimorris/codecompanion.nvim",
  opts = {
    adapters = {
      opencode = function()
        return require("codecompanion.adapters").extend({
          name = "OpenCode",
          env = {
            url = "http://localhost:4096",
          },
          headers = function()
            return {
              ["Content-Type"] = "application/json",
            }
          end,
        })
      end,
    },
    interactions = {
      chat = {
        adapter = { name = "opencode" },
        model = "claude-sonnet-4",
      },
    },
  },
}
```

### 6.4 LSP Integration

For LSP-based features:

```lua
-- Configure OpenCode as LSP server
local lspconfig = require("lspconfig")

lspconfig.opencode.setup({
  cmd = { "opencode", "lsp" },
  root_dir = lspconfig.util.root_pattern(".git", "package.json"),
  capabilities = {
    textDocument = {
      completion = { completionItem = { snippetSupport = true } },
    },
  },
})
```

### 6.5 Key Mappings

```lua
-- ~/.config/nvim/lua/keymaps.lua
vim.keymap.set("n", "<leader>ai", "<cmd>AvanteAsk<cr>", { desc = "Ask Avante" })
vim.keymap.set("v", "<leader>ai", ":<cmd>AvanteAsk<cr>", { desc = "Ask Avante (visual)" })
vim.keymap.set("n", "<leader>ah", "<cmd>AvanteChat<cr>", { desc = "Open Avante Chat" })
```

---

## 7. Emacs Integration

### 7.1 Manual ACP Setup

Emacs can connect to OpenCode via `comint-mode` or `eglot`:

```elisp
;; Option 1: Manual comint process
(defun opencode-acp ()
  "Start OpenCode ACP process"
  (interactive)
  (let ((process (start-process "opencode-acp"
                                 "*opencode-acp*"
                                 "opencode"
                                 "acp")))
    (set-process-filter process 'jsonrpc-process-filter)
    (set-process-sentinel process (lambda (proc _)
                                     (message "OpenCode process ended")))))

;; Option 2: Use eglot for LSP-like features
(use-package eglot
  :ensure t
  :config
  (add-to-list 'eglot-server-programs
               '((typescript-mode python-mode rust-mode)
                 "opencode"
                 "lsp")))
```

### 7.2 Third-Party Packages

| Package | Description |
|---------|-------------|
| **copilot.el** | GitHub Copilot (different protocol) |
| **llm.el** | Generic LLM integration |
| **consult-ai** | AI-powered completion |

### 7.3 Configuration Example

```elisp
;; ~/.emacs.d/init.el

;; Start OpenCode on demand
(defun opencode-chat ()
  "Start OpenCode chat in a buffer"
  (interactive)
  (let ((buf (get-buffer-create "*opencode*")))
    (switch-to-buffer buf)
    (comint-mode)
    (make-process
     :name "opencode"
     :buffer buf
     :command '("opencode" "acp")
     :filter (lambda (proc output)
               (with-current-buffer (process-buffer proc)
                 (insert output))))
    (insert "Connecting to OpenCode...\n")))
```

---

## 8. Feature Comparison

### 8.1 Editor Feature Matrix

| Feature | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim | Emacs |
|---------|---------|--------|----------|-----|-----------|--------|-------|
| **Extension** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| **ACP Native** | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ | ❌ |
| **Plugin Support** | N/A | N/A | N/A | ✅ | N/A | ✅ | ✅ |
| **Quick Launch** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **File Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Terminal Integration** | ✅ | ✅ | ✅ | ✅ | ✅ | N/A | N/A |
| **Inline Suggestions** | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |

### 8.2 ACP Feature Support

| ACP Feature | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim |
|-------------|---------|--------|----------|-----|-----------|--------|
| `initialize` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `session/new` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `session/prompt` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `tool_call` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `permission/ask` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| Streaming | ❌ | ❌ | ❌ | ⚠️ | ⚠️ | ❌ |

*⚠️ = Via terminal integration, not native ACP*

### 8.3 Installation Effort

| Editor | Setup Difficulty | Time Required |
|--------|-----------------|---------------|
| VS Code | Easy | < 5 min |
| Cursor | Easy | < 5 min |
| Windsurf | Easy | < 5 min |
| Zed | Easy | < 5 min |
| JetBrains | Medium | 5-10 min |
| Neovim | Hard | 15-30 min |
| Emacs | Hard | 15-30 min |

---

## Appendix A: Editor-Specific Configuration Files

### A.1 VS Code (settings.json)

```json
{
  "opencode.port": 4096,
  "opencode.autoOpen": true,
  "opencode.includeSelection": true,
  "terminal.integrated.defaultProfile.windows": "opencode"
}
```

### A.2 Zed (settings.json)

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

### A.3 JetBrains (acp.json)

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "/path/to/opencode",
      "args": ["acp"]
    }
  }
}
```

### A.4 Neovim (init.lua)

```lua
-- Avante.nvim
require("avante_config")

-- or CodeCompanion.nvim
require("codecompanion").setup({
  adapters = {
    opencode = function()
      return require("codecompanion.adapters").extend({
        name = "OpenCode",
        env = { url = "http://localhost:4096" }
      })
    end
  }
})
```

---

## Appendix B: Troubleshooting

### B.1 Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| ACP not connecting | Wrong command path | Verify executable location |
| Session not persisting | ACP doesn't save state | Use cloud sync |
| Tools not working | Plugin not loaded | Check plugin status |
| Permission prompts | ACP requires interaction | Use terminal for first auth |

### B.2 Debug Mode

Enable ACP debugging:

```bash
# Set environment variable
OPENCODE_ACP_DEBUG=1 opencode acp

# View logs
tail -f ~/.opencode/logs/acp.log
```

### B.3 Connection Testing

Test ACP connection:

```bash
# Start ACP
opencode acp

# Send test message
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"1.0.0","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}' | opencode acp
```
