# Tài Liệu SDK

Tài liệu này cung cấp tài liệu chi tiết cho các gói SDK của OpenCode và tích hợp IDE.

## Tổng Quan SDK

OpenCode cung cấp nhiều gói SDK cho các kịch bản tích hợp khác nhau:

| Gói | Mục Đích | Công Nghệ |
|--------|---------|------------|
| `packages/sdk/js` | SDK JavaScript/TypeScript | TypeScript |
| `sdks/vscode` | Extension VS Code | TypeScript |

## JavaScript SDK (`packages/sdk/js`)

JavaScript SDK cung cấp quyền truy cập lập trình vào API OpenCode để xây dựng các tích hợp và extension.

### Lịch Sử Phiên Bản

| Phiên Bản | API | Ghi Chú |
|---------|-----|-------|
| `v1` | REST | Client gốc dựa trên REST |
| `v2` | REST | Cải tiến với hỗ trợ workspace |

### Cài Đặt

```bash
npm install @opencode-ai/sdk
# hoặc
bun add @opencode-ai/sdk
```

### Bắt Đầu Nhanh

```typescript
import { createOpencode } from "@opencode-ai/sdk"

// Tạo cặp client-server để kiểm thử
const { client, server } = await createOpencode()

// Hoặc chỉ tạo client
import { createOpencodeClient } from "@opencode-ai/sdk/client"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
  directory: "/path/to/project",
})

// Gọi API
const models = await client.models.list()
```

### Các Type Cốt Lõi

SDK export các type TypeScript toàn diện được tạo từ đặc tả OpenAPI:

| Type | Mô Tả |
|------|-------------|
| `Message` | Tin nhắn chat với role và các phần |
| `Part` | Phần nội dung tin nhắn (text, tool, reasoning, v.v.) |
| `Session` | Phiên hội thoại |
| `Model` | Cấu hình model AI |
| `Provider` | Cấu hình provider API |
| `Config` | Cấu hình client |
| `SnapshotFileDiff` | Diff thay đổi file |

### Các Phần Tin Nhắn

Tin nhắn chứa các đối tượng `Part` đại diện cho các loại nội dung khác nhau:

```typescript
// Nội dung text
{ type: "text", text: "Xin chào, tôi có thể giúp gì?" }

// Thực thi tool
{ type: "tool", tool: "read", state: { status: "completed", ... } }

// Reasoning/suy nghĩ
{ type: "reasoning", text: "Để tôi suy nghĩ về điều này..." }

// Tóm tắt compaction file
{ type: "compaction" }
```

### Tích Hợp Server

SDK cũng có thể khởi tạo một server cục bộ để kiểm thử:

```typescript
import { createOpencodeServer } from "@opencode-ai/sdk/server"

const server = await createOpencodeServer({
  port: 4096,
  directory: "/path/to/project",
})

console.log(`Server đang chạy tại ${server.url}`)

// Dọn dẹp
await server.stop()
```

## VS Code Extension (`sdks/vscode`)

VS Code extension tích hợp OpenCode trực tiếp vào IDE Visual Studio Code.

### Tính Năng

| Tính Năng | Mô Tả |
|---------|-------------|
| Khởi Động Nhanh | Mở OpenCode trong terminal chia tách |
| Phiên Mới | Bắt đầu phiên mới |
| Nhận Thức Ngữ Cảnh | Chia sẻ lựa chọn/tab với OpenCode |
| Tham Chiếu File | Chèn đường dẫn file |

### Phím Tắt

| Hành Động | Windows/Linux | macOS |
|--------|---------------|-------|
| Mở Terminal | `Ctrl+Escape` | `Cmd+Escape` |
| Terminal Mới | `Ctrl+Shift+Escape` | `Cmd+Shift+Escape` |
| Thêm Đường Dẫn File | `Ctrl+Alt+K` | `Cmd+Alt+K` |

### Kiến Trúc

```
sdks/vscode/
├── src/
│   └── extension.ts      # Điểm vào extension chính
├── images/
│   ├── icon.png         # Icon extension
├── script/
│   ├── publish          # Script release
│   └── release          # Script build
└── package.json         # Manifest VS Code
```

### Tích Hợp Terminal

Extension tạo các phiên terminal với các biến môi trường.

### Giao Thức Giao Tiếp

Extension giao tiếp với OpenCode qua HTTP.

## Tạo Type SDK

Các type SDK được tạo từ đặc tả OpenAPI.

```
Đặc Tả OpenAPI (openapi.json)
         │
         ▼
  @hey-api/openapi-ts
         │
         ▼
 Các Type Được Tạo (gen/)
         │
         ▼
 Gói SDK (@opencode-ai/sdk)
```

## Tài Liệu Liên Quan

- [Tổng Quan UI/Desktop](./README.md)
- [Thư Viện Component](./components.md)
- [Kiến Trúc Backend](../05-console-backend/README.md)
