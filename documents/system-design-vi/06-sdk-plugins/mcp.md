# Tích Hợp Model Context Protocol (MCP)

Tài liệu này cung cấp tài liệu chi tiết về cách triển khai MCP của OpenCode, bao gồm các công cụ có sẵn, tài nguyên, prompt và các phương thức mở rộng.

## Tổng Quan Giao Thức

OpenCode triển khai Model Context Protocol (MCP) để kết nối với các công cụ và dịch vụ AI bên ngoài. MCP cho phép:
- Khám Phá Công Cụ: Tự động khám phá các công cụ có sẵn từ máy chủ MCP
- Truy Cập Tài Nguyên: Đọc tài nguyên từ máy chủ từ xa
- Mẫu Prompt: Sử dụng prompt từ xa làm mẫu lệnh
- Giao Tiếp Chuẩn Hóa: Giao tiếp dựa trên JSON-RPC

### Các Giao Thức Truyền Tải

| Giao Thức | Mô Tả | Trường Hợp Sử Dụng |
|-----------|-------------|----------|
| Stdio | Ống I/O tiêu chuẩn tới tiến trình con | Máy chủ MCP cục bộ |
| StreamableHTTP | HTTP với hỗ trợ streaming | Máy chủ từ xa (ưu tiên) |
| SSE | Server-Sent Events | Phương án dự phòng cho máy chủ từ xa |

## Cấu Hình Máy Chủ MCP

### Vị Trí Cấu Hình

Máy chủ MCP được cấu hình trong `opencode.jsonc`.

### Cấu Hình Máy Chủ Cục Bộ

```jsonc
{
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["opencode", "x", "@modelcontextprotocol/server-filesystem", "/home/user/projects"],
      "timeout": 30000
    }
  }
}
```

### Cấu Hình Máy Chủ Từ Xa

```jsonc
{
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.github.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Máy Chủ Từ Xa với OAuth

```jsonc
{
  "mcp": {
    "slack": {
      "type": "remote",
      "url": "https://slack.com/api/mcp",
      "oauth": {
        "clientId": "your-client-id.apps.slack.com",
        "clientSecret": "your-client-secret",
        "scope": "channels:read chat:write groups:read",
        "redirectUri": "http://127.0.0.1:19876/mcp/oauth/callback"
      }
    }
  }
}
```

## Các Công Cụ MCP Có Sẵn

### Quy Ước Đặt Tên Công Cụ

Các công cụ từ máy chủ MCP có tiền tố là tên máy chủ:

```
{server_name}_{tool_name}
```

Ví dụ:
- `github_list_issues`
- `github_create_issue`
- `filesystem_read_file`
- `brave_web_search`

### Các Máy Chủ MCP Phổ Biến

#### Máy Chủ Filesystem

| Công Cụ | Mô Tả |
|------|-------------|
| `filesystem_read_file` | Đọc nội dung tệp |
| `filesystem_write_file` | Ghi nội dung tệp |
| `filesystem_list_directory` | Liệt kê nội dung thư mục |
| `filesystem_create_directory` | Tạo thư mục |
| `filesystem_move` | Di chuyển/đổi tên tệp hoặc thư mục |
| `filesystem_delete` | Xóa tệp hoặc thư mục |
| `filesystem_search` | Tìm kiếm tệp |
| `filesystem_get_file_info` | Lấy metadata tệp |

#### Máy Chủ Brave Search

| Công Cụ | Mô Tả |
|------|-------------|
| `brave_web_search` | Tìm kiếm web |
| `brave_local_search` | Tìm kiếm cục bộ (nếu có) |

#### Máy Chủ GitHub

| Công Cụ | Mô Tả |
|------|-------------|
| `github_list_issues` | Liệt kê các issue của repository |
| `github_create_issue` | Tạo một issue |
| `github_update_issue` | Cập nhật một issue |
| `github_search_code` | Tìm kiếm mã trong repository |
| `github_search_repositories` | Tìm kiếm repository |
| `github_get_file_contents` | Lấy tệp từ repository |
| `github_list_pull_requests` | Liệt kê PR |

## Tài Nguyên MCP

### Định Dạng URI Tài Nguyên

```
{server_name}://{resource_path}
```

Ví dụ:
- `github://owner/repo/README.md`
- `filesystem:///home/user/project/config.json`

### Các Loại Tài Nguyên

| Loại | MIME Type | Mô Tả |
|------|-----------|-------------|
| `text` | `text/plain` | Văn bản thuần |
| `json` | `application/json` | Dữ liệu JSON |
| `image` | `image/*` | Dữ liệu hình ảnh |
| `binary` | `application/octet-stream` | Dữ liệu nhị phân |

## Xác Thực OAuth

### Luồng OAuth

1. Bắt đầu OAuth
2. Mở trình duyệt tới URL ủy quyền
3. Người dùng cấp quyền
4. Nhận mã ủy quyền
5. Đổi mã lấy token
6. Lưu trữ token một cách bảo mật
7. Sử dụng token cho các yêu cầu API

### Lưu Trữ Token

Token OAuth được lưu trữ trong `~/.opencode/mcp-auth.json`.

## Các Lệnh CLI

| Lệnh | Mô Tả |
|---------|-------------|
| `opencode mcp list` | Liệt kê tất cả máy chủ MCP đã cấu hình và trạng thái của chúng |
| `opencode mcp add` | Thêm cấu hình máy chủ MCP mới |
| `opencode mcp auth [name]` | Xác thực với máy chủ MCP sử dụng OAuth |
| `opencode mcp auth list` | Liệt kê trạng thái xác thực OAuth |
| `opencode mcp logout [name]` | Xóa thông tin xác thực OAuth cho một máy chủ |
| `opencode mcp debug <name>` | Gỡ lỗi kết nối MCP |

## Mở Rộng MCP

### Tạo Máy Chủ MCP Tùy Chỉnh

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js"
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js"

const server = new Server(
  {
    name: "my-mcp-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
      resources: {},
    },
  }
)
```

### Xuất Bản Máy Chủ Của Bạn

Tùy Chọn 1: Gói npm
```bash
npm publish
```

Người dùng có thể thêm:
```json
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-server"]
    }
  }
}
```

## Xử Lý Sự Cố

### Các Vấn Đề Thường Gặp

| Vấn Đề | Nguyên Nhân | Giải Pháp |
|-------|-------|----------|
| Máy chủ không kết nối | Sai lệnh | Xác minh đường dẫn lệnh |
| Công cụ không tải | Timeout | Tăng giá trị timeout |
| OAuth thất bại | Redirect URI không khớp | Kiểm tra cấu hình redirectUri |
| Token hết hạn | Refresh token không được lưu | Xác thực lại |
| Permission bị từ chối | Thiếu scopes | Cập nhật OAuth scopes |
