# SDK, Plugin & Tích Hợp

Tài liệu này cung cấp tổng quan toàn diện về kiến trúc mở rộng của tác nhân mã hóa AI OpenCode, bao gồm hệ thống plugin, SDK, tích hợp MCP, tích hợp IDE và hệ thống lệnh.

## 1. Kiến Trúc Hệ Thống Plugin

### Tổng Quan

Hệ thống plugin của OpenCode cung cấp cơ chế mở rộng mạnh mẽ cho phép các nhà phát triển mở rộng khả năng của tác nhân thông qua các hook, công cụ, nhà cung cấp xác thực và bộ chặn chat. Plugin có thể chạy ở hai chế độ:

| Chế Độ | Phần Mở Rộng | Mô Tả |
|--------|--------------|-------|
| Plugin Máy Chủ | `.server` | Chạy trong ngữ cảnh máy chủ, chặn các yêu cầu và phản hồi |
| Plugin TUI | `.tui` | Chạy trong ngữ cảnh giao diện terminal, cung cấp các thành phần giao diện |

### Định Nghĩa Plugin

Plugin là một hàm bất đồng bộ nhận `PluginInput` và trả về một đối tượng `Hooks`.

### Vòng Đời Plugin

1. **Phân Giải Plugin** - Plugin có thể được chỉ định dưới dạng gói npm, gói npm có phiên bản hoặc đường dẫn tệp cục bộ
2. **Kiểm Tra Tương Thích** - Plugin khai báo tương thích thông qua trường `engines.opencode` trong `package.json`
3. **Khởi Tạo** - Tạo client OpenCode cho plugin
4. **Đăng Ký Sự Kiện** - Đăng ký tất cả sự kiện và gửi đến các plugin

### Các Hook Của Plugin

Hooks cung cấp các điểm chặn xuyên suốt quá trình thực thi của tác nhân:

| Danh Mục Hook | Tên Hook | Mục Đích |
|--------------|---------|----------|
| Sự Kiện | `event` | Nhận tất cả sự kiện hệ thống |
| Cấu Hình | `config` | Nhận cập nhật cấu hình |
| Chat | `chat.message` | Chặn tin nhắn đến |
| Chat | `chat.params` | Sửa đổi tham số LLM |
| Công Cụ | `tool.execute.before` | Chuyển đổi tham số công cụ |
| Công Cụ | `tool.execute.after` | Ghi nhận kết quả công cụ |
| Công Cụ | `tool.definition` | Sửa đổi mô tả công cụ |
| Shell | `shell.env` | Thêm biến môi trường |
| Xác Thực | `auth` | Triển khai nhà cung cấp xác thực |

## 2. Tích Hợp Giao Thức Ngữ Cảnh Mô Hình (MCP)

### Loại Kết Nối

| Loại | Transport | Trường Hợp Sử Dụng |
|------|-----------|---------------------|
| Cục Bộ | StdioClientTransport | Máy chủ MCP cục bộ chạy dưới dạng tiến trình con |
| Từ Xa | StreamableHTTP / SSE | Máy chủ MCP từ xa truy cập qua HTTP |

### Kiến Trúc MCP

```
OpenCode AI
  ├── Dịch Vụ MCP
  │     ├── ServerManager
  │     ├── Chuyển đổi công cụ sang định dạng AI SDK
  │     └── Quản lý tài nguyên
  └── Transports
        ├── Cục Bộ (Stdio)
        ├── HTTP Từ Xa
        └── Nhà Cung Cấp OAuth
```

## 3. Giao Thức Khách Hàng Tác Nhân (ACP)

### Tổng Quan

ACP (Agent Client Protocol) là giao thức dựa trên JSON-RPC cho phép các IDE và trình soạn thảo giao tiếp với OpenCode như một tác nhân mã hóa AI. ACP chạy như một tiến trình con (`opencode acp`) và giao tiếp qua stdio.

### Quản Lý Phiên

| Phương Thức | Mô Tả |
|-------------|-------|
| `session/new` | Tạo phiên hội thoại mới |
| `session/load` | Tải phiên hiện có |
| `session/list` | Liệt kê tất cả phiên khả dụng |
| `session/fork` | Tạo nhánh phiên để khám phá song song |

## 4. JavaScript SDK

### Tổng Quan Gói

| Gói | Phiên Bản | Mô Tả |
|-----|-----------|-------|
| `@opencode-ai/sdk` | 1.4.2 | Gói SDK chính |
| `@opencode-ai/sdk/client` | - | HTTP client để giao tiếp máy chủ |
| `@opencode-ai/sdk/server` | - | Tiện ích tạo máy chủ |
| `@opencode-ai/sdk/v2` | - | API thế hệ tiếp theo |

### API Client

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",
})
```

### API Phiên

```typescript
// Tạo phiên
const session = await client.session.create()

// Gửi prompt
await client.session.prompt({
  path: { id: session.data.id },
  body: {
    parts: [
      { type: "text", text: "Xin chào, viết chương trình hello world" },
    ],
  },
})
```

## 5. Phần Mở Rộng VS Code

### Tính Năng

| Tính Năng | Mô Tả |
|-----------|-------|
| Khởi Chạy Nhanh | Mở OpenCode với tệp/lựa chọn hiện tại |
| Tích Hợp Terminal | Chạy trong terminal tích hợp |
| Chèn Đường Dẫn | Chèn tham chiếu tệp vào chat |
| Hỗ Trợ Phím Tắt | Phím tắt có thể cấu hình |

### Phím Tắt

| Phím Tắt | Lệnh | Hành Động |
|----------|------|-----------|
| `Ctrl+Escape` | `opencode.openTerminal` | Mở OpenCode |
| `Ctrl+Shift+Escape` | `opencode.openNewTerminal` | Mở trong tab mới |
| `Ctrl+Alt+K` | `opencode.addFilepathToTerminal` | Chèn đường dẫn tệp |

## 6. Hệ Thống Lệnh

### Tổng Quan

OpenCode hỗ trợ các lệnh tùy chỉnh được định nghĩa dưới dạng mẫu Markdown với metadata frontmatter.

### Nguồn Lệnh

| Nguồn | Vị Trí | Ưu Tiên |
|-------|--------|---------|
| Tích Hợp | Lệnh nội bộ | 1 (cao nhất) |
| Cấu Hình | `opencode.jsonc` | 2 |
| MCP Prompts | Máy chủ MCP | 3 |
| Hệ Thống Tệp | `{project}/command/*.md` | 4 |
| Toàn Cục | `~/.opencode/command/` | 5 |

## 7. Tích Hợp IDE

### Trình Soạn Thảo Được Hỗ Trợ

| Trình Soạn Thảo | Phương Thức Tích Hợp | Trạng Thái |
|-----------------|---------------------|------------|
| VS Code | Extension + Terminal | Đầy đủ |
| Cursor | Extension + Terminal | Đầy đủ |
| Windsurf | Extension + Terminal | Đầy đủ |
| Zed | ACP Native | Đầy đủ |
| JetBrains | ACP Native | Đầy đủ |
| Neovim | ACP qua Avante/CodeCompanion | Đầy đủ |
| Emacs | Thủ công `opencode acp` | Đầy đủ |

### Tích Hợp Zed

**Cấu Hình:** `~/.config/zed/settings.json`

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

### Tích Hợp JetBrains

**Cấu Hình:** `~/.config/jetbrains/acp.json`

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

### Tích Hợp Neovim

**Qua Avante.nvim:**

```lua
{
  acp_providers = {
    ["opencode"] = {
      command = "opencode",
      args = { "acp" }
    }
  }
}
```

## 8. So Sánh Tính Năng

| Tính Năng | VS Code | Cursor | Windsurf | Zed | JetBrains | Neovim |
|-----------|---------|--------|----------|-----|-----------|--------|
| Hỗ Trợ ACP | Qua terminal | Qua terminal | Qua terminal | Native | Native | Qua plugin |
| Extension | Có | Có | Có | Không | Không | Không |
| Khởi Chạy Nhanh | Có | Có | Có | Có | Có | Qua plugin |
| Ngữ Cảnh Tệp | Có | Có | Có | Có | Có | Qua plugin |

