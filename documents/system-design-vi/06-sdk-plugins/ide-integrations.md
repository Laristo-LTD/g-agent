# Tích Hợp IDE

Tài liệu này cung cấp tài liệu chi tiết về cách tích hợp OpenCode với các IDE và trình soạn thảo khác nhau, bao gồm phần mở rộng VS Code, giao thức ACP và các tính năng dành riêng cho trình soạn thảo khác.

## Mục Lục

1. [Tổng Quan Tích Hợp](#1-tổng-quan-tích-hợp)
2. [Phần Mở Rộng VS Code](#2-phần-mở-rộng-vs-code)
3. [Chi Tiết Giao Thức ACP](#3-chi-tiết-giao-thức-acp)
4. [Tích Hợp Zed](#4-tích-hợp-zed)
5. [Tích Hợp JetBrains](#5-tích-hợp-jetbrains)
6. [Tích Hợp Neovim](#6-tích-hợp-neovim)
7. [Tích Hợp Emacs](#7-tích-hợp-emacs)
8. [So Sánh Tính Năng](#8-so-sánh-tính-năng)

---

## 1. Tổng Quan Tích Hợp

### 1.1 Kiến Trúc Tích Hợp

OpenCode cung cấp nhiều đường dẫn tích hợp cho các trình soạn thảo khác nhau:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Các Phương Thức Tích Hợp                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    VS Code / Cursor / Windsurf                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │  Extension  │  │   Terminal  │  │   Quick     │            │   │
│  │  │             │  │ Integration │  │   Launch    │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │              Zed / JetBrains / Neovim / Emacs                    │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │                    Tích Hợp ACP Native                    │    │   │
│  │  │              (JSON-RPC over stdio subprocess)           │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Các Phương Thức Tích Hợp

| Phương Thức | Mô Tả | Các Trình Soạn Thảo |
|--------|-------------|--------|
| **Extension** | Phần mở rộng native của IDE | VS Code, Cursor, Windsurf |
| **ACP Native** | Hỗ trợ ACP có sẵn | Zed, JetBrains |
| **Plugin** | Plugin bên thứ ba | Neovim (nhiều), Emacs |
| **Manual** | Khởi chạy thủ công | Bất kỳ trình soạn thảo nào |

---

## 2. Phần Mở Rộng VS Code

### 2.1 Cài Đặt

Phần mở rộng VS Code có sẵn trên VS Code Marketplace:

```
View → Extensions → Search "OpenCode"
```

Hoặc qua command line:

```bash
code --install-extension opencode-ai.opencode
```

### 2.2 Các Tính Năng

| Tính Năng | Mô Tả |
|---------|-------------|
| **Khởi Chạy Nhanh** | Mở OpenCode với file/lựa chọn hiện tại |
| **Tích Hợp Terminal** | Chạy trong terminal tích hợp |
| **Chèn Đường Dẫn** | Chèn tham chiếu file vào chat |
| **Hỗ Trợ Phím Tắt** | Phím tắt có thể cấu hình |

### 2.3 Kiến Trúc Extension

```typescript
// Core extension implementation
export function activate(context: vscode.ExtensionContext) {
  // 1. Tạo terminal với environment
  const terminal = vscode.window.createTerminal({
    name: "opencode",
    env: {
      _EXTENSION_OPENCODE_PORT: port.toString(),
      OPENCODE_CALLER: "vscode",
    },
  })

  // 2. Đăng ký các commands
  const commands = [
    vscode.commands.registerCommand("opencode.openTerminal", () => {
      terminal.sendText(`opencode --port ${port}`)
      terminal.show()
    }),

    vscode.commands.registerCommand("opencode.openNewTerminal", () => {
      // Mở trong tab terminal mới
      const newTerminal = vscode.window.createTerminal({
        name: "opencode",
        env: { _EXTENSION_OPENCODE_PORT: port.toString() },
      })
      newTerminal.sendText(`opencode --port ${port}`)
      newTerminal.show()
    }),

    vscode.commands.registerCommand("opencode.addFilepathToTerminal", async () => {
      // Lấy file/lựa chọn hiện tại
      const editor = vscode.window.activeTextEditor
      const selection = editor?.selection
      const document = editor?.document

      if (document) {
        const filePath = document.uri.fsPath
        const lineStart = selection?.start.line ?? 1
        const lineEnd = selection?.end.line ?? lineStart

        // Chèn path syntax
        terminal.sendText(`@${filePath}${lineStart !== lineEnd ? `#L${lineStart}-L${lineEnd}` : ''}`)
      }
    }),
  ]

  context.subscriptions.push(...commands)
}
```

### 2.4 Phím Tắt

| Phím Tắt | Lệnh | Hành Động |
|----------|---------|--------|
| `Ctrl+Escape` | `opencode.openTerminal` | Mở OpenCode |
| `Ctrl+Shift+Escape` | `opencode.openNewTerminal` | Mở trong tab mới |
| `Ctrl+Alt+K` | `opencode.addFilepathToTerminal` | Chèn đường dẫn file |

### 2.5 Các Tùy Chọn Cấu Hình

```json
{
  "opencode.port": {
    "type": "number",
    "default": 4096,
    "description": "Port cho OpenCode server"
  },
  "opencode.autoOpen": {
    "type": "boolean",
    "default": true,
    "description": "Tự động mở terminal"
  },
  "opencode.includeSelection": {
    "type": "boolean",
    "default": true,
    "description": "Bao gồm lựa chọn hiện tại khi mở"
  }
}
```

### 2.6 Giao Thức Giao Tiếp

Extension giao tiếp với OpenCode qua:

1. **HTTP API**: Cấu hình và trạng thái
2. **Terminal Input/Output**: Tin nhắn chat
3. **Environment Variables**: Port và thông tin caller

---

## 3. Chi Tiết Giao Thức ACP

### 3.1 Tổng Quan Giao Thức

Giao Thức Client Tác Nhân (ACP) là giao thức dựa trên JSON-RPC 2.0 cho giao tiếp IDE-trình soạn thảo:

- **Transport**: stdio (subprocess)
- **Format**: JSON-RPC 2.0
- **Direction**: Streaming hai chiều

### 3.2 Luồng Khởi Tạo

```typescript
// Bước 1: IDE gửi initialize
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

// Bước 2: Server phản hồi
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

### 3.3 Quản Lý Phiên

#### Tạo Phiên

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

#### Gửi Tin Nhắn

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

### 3.4 Thực Thi Công Cụ

#### Yêu Cầu Gọi Công Cụ

```typescript
// IDE nhận notification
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

// IDE phản hồi
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tool_call/update",
  "params": {
    "callId": "call_123",
    "status": "in_progress"
  }
}

// IDE gửi kết quả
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

### 3.5 Hệ Thống Quyền

```typescript
// Yêu cầu quyền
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

// Phản hồi quyền
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "permission/respond",
  "params": {
    "permission": "edit_file",
    "response": "allow"  // hoặc "deny" hoặc "once"
  }
}
```

### 3.6 Thông Báo Sự Kiện

```typescript
// Message part được cập nhật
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

// Thực thi công cụ bắt đầu
{
  "jsonrpc": "2.0",
  "method": "tool/executing",
  "params": {
    "tool": "read_file",
    "arguments": {...}
  }
}

// Thực thi công cụ hoàn thành
{
  "jsonrpc": "2.0",
  "method": "tool/completed",
  "params": {
    "tool": "read_file",
    "result": {...}
  }
}
```

### 3.7 Tóm Tắt Các Phương Thức ACP

| Phương Thức | Hướng | Mô Tả |
|--------|-----------|-------------|
| `initialize` | Hai chiều | Khởi tạo giao thức |
| `session/new` | IDE → Server | Tạo phiên mới |
| `session/load` | IDE → Server | Tải phiên hiện có |
| `session/list` | IDE → Server | Liệt kê tất cả phiên |
| `session/prompt` | IDE → Server | Gửi tin nhắn |
| `session/abort` | IDE → Server | Hủy generation |
| `tool_call` | Server → IDE | Yêu cầu thực thi công cụ |
| `tool_call/update` | IDE → Server | Báo cáo trạng thái công cụ |
| `permission/ask` | Server → IDE | Yêu cầu quyền |
| `permission/respond` | IDE → Server | Phản hồi quyền |
| `message/part_updated` | Server → IDE | Cập nhật tin nhắn |
| `session/shared` | Server → IDE | Phiên được chia sẻ |

---

## 4. Tích Hợp Zed

### 4.1 Cấu Hình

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

### 4.2 Cấu Hình Keymap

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

### 4.3 Các Tính Năng

| Tính Năng | Trạng Thái | Ghi Chú |
|---------|--------|-------|
| ACP Native | ✅ Đầy đủ | Hỗ trợ có sẵn |
| Quản Lý Phiên | ✅ | Tạo, tải, liệt kê |
| Gọi Công Cụ | ✅ | Qua ACP |
| Streaming | ⚠️ Hạn chế | Hỗ trợ một phần |
| Permissions | ✅ | Qua ACP |

---

## 5. Tích Hợp JetBrains

### 5.1 Cấu Hình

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

### 5.2 Thiết Lập Plugin

1. Cài đặt plugin **OpenCode** từ JetBrains Marketplace
2. Cấu hình đường dẫn executable trong plugin settings
3. Đặt phím tắt (mặc định: `Ctrl+Shift+O`)

### 5.3 Các Tính Năng

| Tính Năng | Trạng Thái | Ghi Chú |
|---------|--------|-------|
| ACP Native | ✅ Đầy đủ | Qua plugin |
| Quản Lý Phiên | ✅ | Qua ACP |
| Gọi Công Cụ | ✅ | Qua ACP |
| Inline Completion | ✅ | Với extension |
| Phím Tắt | ✅ | Có thể cấu hình |

---

## 6. Tích Hợp Neovim

### 6.1 Các Tùy Chọn Tích Hợp

Neovim có nhiều đường dẫn tích hợp:

| Plugin | Mô Tả | Hỗ Trợ ACP |
|--------|-------------|-------------| 
| **Avante.nvim** | Tích hợp AI tổng quát | ✅ |
| **CodeCompanion.nvim** | AI dựa trên chat | ✅ |
| **ollama** | Mô hình cục bộ | ❌ |
| **copilot.lua** | GitHub Copilot | ❌ |

### 6.2 Cấu Hình Avante.nvim

```lua
-- ~/.config/nvim/lua/plugins/avante.lua
return {
  "yetone/avante.nvim",
  opts = {
    provider = "opencode",
    opencode = {
      -- Cấu hình OpenCode
      command = "opencode",
      args = { "acp" },
    },
  },
}
```

```lua
-- Thay thế: Nhiều providers
return {
  "yetone/avante.nvim",
  opts = {
    providers = {
      opencode = {
        -- Provider chính
        command = "opencode",
        args = { "acp" },
      },
      anthropic = {
        -- Provider dự phòng
        command = "openai-compatible",
        url = "https://api.anthropic.com",
      },
    },
    default_provider = "opencode",
  },
}
```

### 6.3 Cấu Hình CodeCompanion.nvim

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

### 6.4 Tích Hợp LSP

Cho các tính năng dựa trên LSP:

```lua
-- Cấu hình OpenCode như LSP server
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

## 7. Tích Hợp Emacs

### 7.1 Thiết Lập ACP Thủ Công

Emacs có thể kết nối với OpenCode qua `comint-mode` hoặc `eglot`:

```elisp
;; Tùy chọn 1: Manual comint process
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

;; Tùy chọn 2: Sử dụng eglot cho các tính năng LSP-like
(use-package eglot
  :ensure t
  :config
  (add-to-list 'eglot-server-programs
               '((typescript-mode python-mode rust-mode)
                 "opencode"
                 "lsp")))
```

### 7.2 Các Package Bên Thứ Ba

| Package | Mô Tả |
|--------|-------------| 
| **copilot.el** | GitHub Copilot (giao thức khác) |
| **llm.el** | Tích hợp LLM tổng quát |
| **consult-ai** | Hoàn thành dựa trên AI |

### 7.3 Ví Dụ Cấu Hình

```elisp
;; ~/.emacs.d/init.el

;; Khởi động OpenCode theo yêu cầu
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

## 8. So Sánh Tính Năng

### 8.1 Ma Trận Tính Năng Trình Soạn Thảo

| Tính Năng | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim | Emacs |
|---------|---------|--------|----------|-----|-----------|--------|-------|
| **Extension** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| **ACP Native** | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ | ❌ |
| **Hỗ Trợ Plugin** | N/A | N/A | N/A | ✅ | N/A | ✅ | ✅ |
| **Khởi Chạy Nhanh** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Ngữ Cảnh File** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Tích Hợp Terminal** | ✅ | ✅ | ✅ | ✅ | ✅ | N/A | N/A |
| **Inline Suggestions** | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |

### 8.2 Hỗ Trợ Tính Năng ACP

| Tính Năng ACP | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim |
|-------------|---------|--------|----------|-----|-----------|--------|
| `initialize` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `session/new` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `session/prompt` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `tool_call` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| `permission/ask` | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ |
| Streaming | ❌ | ❌ | ❌ | ⚠️ | ⚠️ | ❌ |

*⚠️ = Qua tích hợp terminal, không phải ACP native*

### 8.3 Nỗ Lực Cài Đặt

| Trình Soạn Thảo | Độ Khó Cài Đặt | Thời Gian |
|--------|-----------------|---------------|
| VS Code | Dễ | < 5 phút |
| Cursor | Dễ | < 5 phút |
| Windsurf | Dễ | < 5 phút |
| Zed | Dễ | < 5 phút |
| JetBrains | Trung bình | 5-10 phút |
| Neovim | Khó | 15-30 phút |
| Emacs | Khó | 15-30 phút |

---

## Phụ Lục A: Các File Cấu Hình Theo Trình Soạn Thảo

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

-- hoặc CodeCompanion.nvim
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

## Phụ Lục B: Xử Lý Sự Cố

### B.1 Các Vấn Đề Thường Gặp

| Vấn Đề | Nguyên Nhân | Giải Pháp |
|-------|-------|----------|
| ACP không kết nối | Sai đường dẫn lệnh | Xác minh vị trí executable |
| Phiên không lưu | ACP không lưu trạng thái | Sử dụng cloud sync |
| Công cụ không hoạt động | Plugin không load | Kiểm tra trạng thái plugin |
| Permission prompts | ACP yêu cầu tương tác | Sử dụng terminal cho auth lần đầu |

### B.2 Chế Độ Debug

Bật ACP debugging:

```bash
# Đặt biến môi trường
OPENCODE_ACP_DEBUG=1 opencode acp

# Xem logs
tail -f ~/.opencode/logs/acp.log
```

### B.3 Kiểm Tra Kết Nối

Kiểm tra kết nối ACP:

```bash
# Khởi động ACP
opencode acp

# Gửi tin nhắn test
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"1.0.0","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}' | opencode acp
```
