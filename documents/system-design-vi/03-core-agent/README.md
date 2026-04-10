# Động Cơ Agent Cốt Lõi

## Tổng Quan

Động Cơ Agent Cốt Lõi OpenCode là một hệ thống agent lập trình AI phức tạp được xây dựng bằng TypeScript trên nền tảng Effect framework. Nó cung cấp một hệ thống toàn diện để điều phối hỗ trợ lập trình dựa trên AI thông qua kiến trúc mô-đun tách biệt các mối quan tâm trên nhiều lớp: quản lý agent, thực thi công cụ, trừu tượng hóa nhà cung cấp, xử lý phiên, và kiểm soát quyền.

## Nguyên Tắc Kiến Trúc

### 1. Nền Tảng Effect Framework

OpenCode được xây dựng hoàn toàn trên Effect framework lập trình hàm, cung cấp:
- Xử lý lỗi an toàn kiểu với hợp nhất lỗi có kiểu
- Tiêm phụ thuộc thông qua các dịch vụ phân lớp
- Quản lý tài nguyên với dọn dẹp theo phạm vi
- Các hoạt động đồng thời với quản lý sợi tự động
- Theo dõi và quan sát với hỗ trợ span tích hợp

### 2. Quản Lý Trạng Thái Instance

Hệ thống `InstanceState` cung cấp cô lập trạng thái theo thư mục sử dụng `ScopedCache`. Mỗi dự án/thư mục nhận được trạng thái cô lập riêng, tự động dọn dẹp khi được giải phóng.

### 3. Mẫu Khởi Tạo Runtime

Các dịch vụ sử dụng `makeRuntime` để quản lý singleton.

## Hệ Thống Agent

### Các Agent Tích Hợp Sẵn

| Agent | Chế Độ | Mục Đích | Quyền Hạn |
|-------|--------|----------|------------|
| `build` | chính | Agent thực thi mặc định | Tất cả công cụ được phép |
| `plan` | chính | Chế độ lập kế hoạch, không có công cụ chỉnh sửa | Khám phá chỉ đọc |
| `general` | subagent | Nghiên cứu tác vụ đa bước | Không có todowrite |
| `explore` | subagent | Khám phá codebase nhanh | Giới hạn công cụ tìm kiếm/đọc |
| `compaction` | chính | Nén ngữ cảnh | Tất cả công cụ bị từ chối |
| `title` | chính | Tạo tiêu đề phiên | Tất cả công cụ bị từ chối |
| `summary` | chính | Tóm tắt tin nhắn | Tất cả công cụ bị từ chối |

## Hệ Thống Công Cụ

### Các Công Cụ Tích Hợp Sẵn

| Công Cụ | ID | Mục Đích | Tham Số Chính |
|---------|-----|----------|---------------|
| Đọc | `read` | Đọc nội dung tệp | `filePath`, `lines`, `offset` |
| Ghi | `write` | Ghi nội dung tệp | `filePath`, `content` |
| Chỉnh Sửa | `edit` | Áp dụng bản vá tệp | `filePath`, `old_string`, `new_string` |
| Bash | `bash` | Thực thi lệnh shell | `command`, `timeout` |
| Glob | `glob` | Tìm tệp theo mẫu | `pattern`, `path` |
| Grep | `grep` | Tìm kiếm nội dung tệp | `pattern`, `path` |
| WebFetch | `webfetch` | Lấy nội dung web | `url` |
| WebSearch | `websearch` | Tìm kiếm web | `query` |
| TodoWrite | `todowrite` | Quản lý danh sách tác vụ | `todos` |
| Task | `task` | Tạo subagent | `description`, `subagent_type` |
| Skill | `skill` | Thực thi skill | `name`, `args` |

## Trừu Tượng Hóa Nhà Cung Cấp

### Các Nhà Cung Cấp Được Hỗ Trợ

| Nhà Cung Cấp | NPM Package | Tính Năng |
|--------------|-------------|-----------|
| Anthropic | `@ai-sdk/anthropic` | Các mô hình Claude |
| OpenAI | `@ai-sdk/openai` | Các mô hình GPT |
| Google | `@ai-sdk/google` | Các mô hình Gemini |
| Azure | `@ai-sdk/azure` | Azure OpenAI |
| AWS Bedrock | `@ai-sdk/amazon-bedrock` | Claude trên Bedrock |
| OpenRouter | `@openrouter/ai-sdk-provider` | Truy cập thống nhất |
| GitHub Copilot | `@ai-sdk/github-copilot` | Các mô hình Copilot |
| GitLab | `gitlab-ai-provider` | Các mô hình Duo |
| Vertex | `@ai-sdk/google-vertex` | Các mô hình GCP |
| Tùy Chỉnh | `@ai-sdk/openai-compatible` | API tương thích OpenAI |

## Quản Lý Phiên

Phiên quản lý trạng thái hội thoại với lịch sử tin nhắn. Phiên hỗ trợ tạo nhánh, streaming tin nhắn, và nén ngữ cảnh cho các cuộc hội thoại dài.

## Mô Hình Quyền Hạn

Quyền hạn kiểm soát quyền truy cập công cụ tại thời điểm chạy với ba hành động:
- `allow` - Cho phép ngay lập tức
- `deny` - Từ chối ngay lập tức
- `ask` - Yêu cầu người dùng phê duyệt

## Hệ Thống Plugin

Plugin mở rộng chức năng thông qua các hook:
- Plugin công cụ - Mở rộng khả năng agent với công cụ tùy chỉnh
- Plugin TUI - Thêm thành phần giao diện vào giao diện terminal
- Plugin nhà cung cấp - Hỗ trợ các nhà cung cấp AI bổ sung

## Hỗ Trợ MCP (Giao Thức Ngữ Cảnh Mô Hình)

OpenCode hỗ trợ MCP để kết nối với các công cụ và dịch vụ AI bên ngoài. MCP cho phép khám phá công cụ, truy cập tài nguyên, mẫu prompt, và giao tiếp JSON-RPC chuẩn hóa.

Loại truyền tải:
- `local` - Máy chủ cục bộ dựa trên stdio
- `remote` - Máy chủ từ xa dựa trên HTTP

## Các Lệnh CLI

Các lệnh chính:
- `run` - Thực thi agent với tin nhắn
- `generate` - Tạo cấu hình agent
- `serve` - Bắt đầu chế độ máy chủ
- `providers` - Liệt kê các nhà cung cấp có sẵn
- `models` - Liệt kê các mô hình có sẵn
- `mcp` - Quản lý máy chủ MCP
- `session` - Quản lý phiên
- `plugin` - Quản lý plugin

## Tóm Tắt

Động Cơ Agent Cốt Lõi OpenCode triển khai một trợ lý lập trình AI cấp sản xuất với:
1. Nền Tảng Effect Framework - Hoạt động an toàn kiểu, có thể kết hợp, đồng thời
2. Hệ Thống Đa Agent - Các agent tích hợp với quyền có thể cấu hình
3. Hệ Thống Công Cụ Mở Rộng - 15+ công cụ tích hợp cộng với công cụ tùy chỉnh/plugin
4. Trừu Tượng Hóa Nhà Cung Cấp - Hỗ trợ 15+ nhà cung cấp AI
5. Quản Lý Phiên - Trạng thái hội thoại với tạo nhánh và nén
6. Kiểm Soát Quyền Hạn - Kiểm soát truy cập công cụ chi tiết
7. Kiến Trúc Plugin - Khả năng mở rộng dựa trên hook
8. Tích Hợp MCP - Hỗ trợ Giao Thức Ngữ Cảnh Mô Hình gốc
9. CLI Phong Phú - Giao diện dòng lệnh đầy đủ tính năng