# Core Agent Engine - Tài liệu Tham khảo Mô-đun

Tài liệu này cung cấp thông tin tham khảo chi tiết cho từng mô-đun trong OpenCode Core Agent Engine.

## 1. Mô-đun Tác tử

Mô-đun Tác tử định nghĩa và quản lý các tác tử AI với hành vi có thể cấu hình, quyền hạn và phân bổ mô hình.

### Cấu hình Tác tử Tích hợp sẵn

| Tác tử | Chế độ | Mô hình mặc định | Công cụ chỉnh sửa | Đặc biệt |
|--------|--------|-----------------|-------------------|----------|
| `build` | primary | Mặc định cấu hình | Được phép | Tác tử mặc định |
| `plan` | primary | Mặc định cấu hình | Bị từ chối | Truy cập `.opencode/plans/` |
| `general` | subagent | Mặc định cấu hình | todowrite bị từ chối | Nghiên cứu đa bước |
| `explore` | subagent | Mặc định cấu hình | Tất cả bị từ chối | Khám phá nhanh |
| `compaction` | primary | Mặc định cấu hình | Tất cả bị từ chối | Ẩn, nén ngữ cảnh |
| `title` | primary | Mặc định cấu hình | Tất cả bị từ chối | Ẩn, tạo tiêu đề |
| `summary` | primary | Mặc định cấu hình | Tất cả bị từ chối | Ẩn, tóm tắt |

## 2. Hệ thống Công cụ

### Triển khai Công cụ

#### Công cụ Đọc
Đọc nội dung tệp với hỗ trợ dải dòng tùy chọn.

Tham số: `filePath`, `lines`, `offset`

#### Công cụ Ghi
Ghi nội dung vào tệp, tạo thư mục cha khi cần.

Tham số: `filePath`, `content`

#### Công cụ Chỉnh sửa
Áp dụng thay thế văn bản sử dụng mẫu old_string/new_string.

Tham số: `filePath`, `old_string`, `new_string`

#### Công cụ Bash
Thực thi lệnh shell với kiểm soát thời gian chờ và thư mục.

Tham số: `command`, `timeout`, `dir`, `env`

#### Công cụ Glob
Tìm tệp khớp với các mẫu glob.

Tham số: `pattern`, `path`

#### Công cụ Grep
Tìm kiếm nội dung tệp với hỗ trợ regex.

Tham số: `pattern`, `path`, `regex`, `caseSensitive`, `include`, `exclude`

#### Công cụ WebFetch
Truy xuất nội dung từ URL.

Tham số: `url`

#### Công cụ WebSearch
Thực hiện tìm kiếm web sử dụng Exa.

Tham số: `query`

#### Công cụ TodoWrite
Quản lý danh sách tác vụ trong phiên.

Tham số: `todos` (mảng với id, status, content)

#### Công cụ Task
Tạo tác tử con để thực thi tác vụ song song.

Tham số: `description`, `subagent_type`

## 3. Hệ thống Nhà cung cấp

### Lược đồ Nhà cung cấp

Nhà cung cấp được cấu hình với:
- `id` - Định danh nhà cung cấp
- `name` - Tên hiển thị
- `source` - Nguồn cấu hình (env, config, custom, api)
- `env` - Biến môi trường yêu cầu
- `key` - Khóa API (tùy chọn)
- `options` - Tùy chọn dành riêng cho nhà cung cấp
- `models` - Cấu hình mô hình

### Lược đồ Mô hình

Mô hình bao gồm:
- `id` - Định danh mô hình
- `providerID` - Tham chiếu nhà cung cấp
- `api` - Cấu hình API (id, url, gói npm)
- `name` - Tên hiển thị
- `capabilities` - Hỗ trợ tính năng (temperature, reasoning, toolcall, v.v.)
- `cost` - Giá (token đầu vào/đầu ra)
- `limit` - Giới hạn ngữ cảnh/đầu ra
- `status` - Trạng thái mô hình (alpha, beta, deprecated, active)

### Bản đồ Nhà cung cấp Được Đóng gói

| Gói NPM | Nhà cung cấp |
|---------|-------------|
| @ai-sdk/amazon-bedrock | AWS Bedrock |
| @ai-sdk/anthropic | Anthropic |
| @ai-sdk/azure | Azure OpenAI |
| @ai-sdk/google | Google Gemini |
| @ai-sdk/openai | OpenAI |
| @ai-sdk/openai-compatible | Tương thích OpenAI |
| @openrouter/ai-sdk-provider | OpenRouter |
| @ai-sdk/github-copilot | GitHub Copilot |
| gitlab-ai-provider | GitLab |

## 4. Dịch vụ Effect

### Dịch vụ Runtime

Cung cấp quản lý runtime singleton cho các dịch vụ với các phương thức:
- `runSync` - Thực thi đồng bộ
- `runPromiseExit` - Promise với mã thoát
- `runPromise` - Thực thi Promise
- `runFork` - Thực thi dạng fork
- `runCallback` - Thực thi dựa trên callback

### Instance State

Cung cấp cô lập trạng thái theo thư mục sử dụng `ScopedCache` với dọn dẹp tự động.

## 5. Quản lý Phiên

### Lược đồ Phiên

Các trường chính:
- `id` - Định danh phiên (thương hiệu SessionID)
- `slug` - Slug thân thiện với URL
- `projectID` - Tham chiếu dự án
- `directory` - Thư mục làm việc
- `parentID` - Phiên cha cho việc tạo nhánh
- `title` - Tiêu đề phiên
- `summary` - Thống kê sử dụng (thêm, xóa, tệp)
- `time` - Dấu thời gian (tạo, cập nhật)

### Hệ thống Tin nhắn

Tin nhắn chứa các phần đại diện cho các loại nội dung khác nhau:
- `text` - Nội dung văn bản
- `tool` - Lệnh gọi công cụ và kết quả
- `step-start` - Đánh dấu ranh giới bước
- `step-finish` - Hoàn thành bước với thống kê sử dụng
- `reasoning` - Nội dung suy nghĩ/lập luận
- `patch` - Thông tin thay đổi tệp

## 6. Lớp Lưu trữ

### Lược đồ Cơ sở dữ liệu

Sử dụng Drizzle ORM với SQLite:
- Các cột dấu thời gian phổ biến (time_created, time_updated)
- Khóa chính dựa trên ULID
- Phạm vi workspace và dự án
- Lưu trữ phiên và tin nhắn

### Các Tệp Lưu trữ

- `db.ts` - Quản lý kết nối cơ sở dữ liệu
- `db.bun.ts` - Thiết lập cơ sở dữ liệu dành riêng cho Bun
- `db.node.ts` - Thiết lập cơ sở dữ liệu cho Node.js
- `schema.ts` - Xuất lược đồ
- `schema.sql.ts` - Định nghĩa bảng Drizzle
- `storage.ts` - Tiện ích lưu trữ JSON
- `json-migration.ts` - Di chuyển từ JSON cũ sang SQLite

## 7. Các Lệnh CLI

### Cấu trúc Lệnh

Tất cả các lệnh tuân theo mẫu nhất quán với:
- `command` - Tên lệnh và đối số
- `describe` - Mô tả
- `builder` - Cấu hình Yargs
- `handler` - Triển khai

### Các Lệnh Chính

| Lệnh | Tệp | Mục đích |
|------|------|----------|
| `run` | `run.ts` | Thực thi tác tử với tin nhắn |
| `generate` | `generate.ts` | Tạo cấu hình tác tử |
| `serve` | `serve.ts` | Bắt đầu chế độ máy chủ |
| `session` | `session.ts` | Quản lý phiên |
| `providers` | `providers.ts` | Liệt kê nhà cung cấp |
| `models` | `models.ts` | Liệt kê mô hình |
| `mcp` | `mcp.ts` | Quản lý MCP |
| `plugin` | `plug.ts` | Quản lý plugin |
| `debug` | `debug/index.ts` | Tiện ích gỡ lỗi |

## 8. API Máy chủ

### Kiến trúc Máy chủ

Được xây dựng trên Hono framework với hỗ trợ WebSocket.

### Các Mô-đun Route

| Route | Mục đích |
|-------|----------|
| `routes/file.ts` | Các hoạt động tệp |
| `routes/session.ts` | CRUD phiên |
| `routes/message.ts` | Xử lý tin nhắn |
| `routes/permission.ts` | Truy vấn quyền |
| `routes/config.ts` | Cấu hình |
| `routes/provider.ts` | Thông tin nhà cung cấp |
| `routes/global.ts` | Các endpoint toàn cục |
| `routes/pty.ts` | Quản lý PTY |
| `routes/mcp.ts` | Các hoạt động MCP |
| `routes/tui.ts` | Đồng bộ trạng thái TUI |

## 9. Hệ thống Plugin

### Giao diện Plugin

```typescript
export interface Interface {
  readonly trigger: <Name extends TriggerName, Input, Output>(
    name: Name,
    input: Input,
    output: Output,
  ) => Effect.Effect<Output>
  readonly list: () => Effect.Effect<Hooks[]>
  readonly init: () => Effect.Effect<void>
}
```

### Các Hook được Hỗ trợ

- `tool.definition` - Sửa đổi mô tả công cụ
- `experimental.chat.system.transform` - Chuyển đổi prompt hệ thống
- `experimental.text.complete` - Hook hoàn thành văn bản
- `shell.env` - Thêm biến môi trường
- `config` - Hook cấu hình
- `provider` - Hook nhà cung cấp
- `auth` - Bộ nạp xác thực
- `event` - Trình lắng nghe sự kiện

## 10. Hệ thống Skill

### Khám phá Skill

Skills là các tệp markdown với frontmatter:
- `name` - Định danh skill
- `description` - Skill này làm gì

### Vị trí Tải Skill

1. `~/.claude/skills/**/SKILL.md`
2. `~/.agents/skills/**/SKILL.md`
3. `{project}/.claude/skills/**/SKILL.md`
4. `{project}/.agents/skills/**/SKILL.md`
5. `{opencode_dirs}/{skill,skills}/**/SKILL.md`
6. Các đường dẫn được chỉ định trong cấu hình
7. URL từ xa (được kéo về)

## 11. Mô-đun Auth

### Các Loại Auth

- `oauth` - Xác thực OAuth với token làm mới/truy cập
- `api` - Xác thực khóa API
- `wellknown` - Nhà cung cấp auth đã biết

Lưu trữ: `~/.opencode/auth.json` với quyền `0o600`

## 12. Tích hợp Git

Giao diện dịch vụ git:
- `run` - Thực thi lệnh git
- `branch` - Lấy nhánh hiện tại
- `defaultBranch` - Lấy nhánh mặc định
- `status` - Lấy trạng thái cây làm việc
- `diff` - Lấy diff so với tham chiếu
- `stats` - Lấy thống kê diff

Cấu hình git luôn sử dụng các mặc định an toàn.

## 13. Mô-đun LSP

Giao diện dịch vụ LSP:
- `init` - Khởi tạo các client LSP
- `status` - Lấy trạng thái máy chủ LSP
- `hasClients` - Kiểm tra xem tệp có client LSP không
- `touchFile` - Kích hoạt chẩn đoán LSP
- `diagnostics` - Lấy tất cả chẩn đoán
- `hover`, `definition`, `references` - Các phương thức LSP

## 14. Mô-đun MCP

### Cấu hình MCP

**Máy chủ Cục bộ:**
- `type` - "local"
- `command` - Lệnh và đối số
- `environment` - Biến môi trường
- `timeout` - Thời gian chờ yêu cầu

**Máy chủ Từ xa:**
- `type` - "remote"
- `url` - URL máy chủ
- `headers` - Tiêu đề HTTP
- `oauth` - Cấu hình OAuth

## 15. Mô-đun PTY

Giao diện dịch vụ PTY:
- `list` - Liệt kê tất cả instance PTY
- `get` - Lấy PTY theo ID
- `create` - Tạo PTY mới
- `update` - Cập nhật cấu hình PTY
- `remove` - Hủy PTY
- `resize` - Thay đổi kích thước cửa sổ PTY
- `write` - Ghi vào PTY
- `connect` - Kết nối WebSocket

Giới hạn buffer: Tối đa 2MB, chunks 64KB

## 16. Mô-đun Config

### Vị trí Tệp Config

Ưu tiên (cao nhất đến thấp nhất):
1. Biến môi trường `OPENCODE_CONFIG_CONTENT`
2. Tùy chọn được quản lý (macOS MDM)
3. `~/.opencode/opencode.json` / `.opencode/opencode.jsonc`
4. Project `.opencode/config.json` / `config.json`

### Các Danh mục Lược đồ Config

| Danh mục | Mô tả |
|----------|-------|
| `server` | Cấu hình máy chủ |
| `agent` | Định nghĩa tác tử |
| `provider` | Cài đặt nhà cung cấp |
| `mcp` | Cấu hình máy chủ MCP |
| `lsp` | Cấu hình máy chủ LSP |
| `skills` | Đường dẫn skill |
| `permission` | Quyền mặc định |
| `compaction` | Cài đặt nén |
| `experimental` | Cờ tính năng |

## 17. Mô-đun Permission

### Đánh giá Permission

Ba hành động:
| Hành động | Hành vi |
|-----------|----------|
| `allow` | Cho phép ngay lập tức |
| `deny` | Từ chối ngay lập tức |
| `ask` | Yêu cầu người dùng phê duyệt |

### Các Loại Lỗi

| Lỗi | Nguyên nhân |
|------|-------------|
| `DeniedError` | Quy tắc từ chối rõ ràng hành động |
| `RejectedError` | Người dùng từ chối yêu cầu |
| `CorrectedError` | Người dùng từ chối với phản hồi |

## 18. Mô-đun Global

### Các Đường dẫn Toàn cục

- `home` - Thư mục chính của người dùng
- `data` - Thư mục dữ liệu (`~/.local/share/opencode`)
- `bin` - Thư mục cache nhị phân
- `log` - Các tệp log
- `cache` - Thư mục cache (`~/.cache/opencode`)
- `config` - Thư mục cấu hình (`~/.config/opencode`)
- `state` - Thư mục trạng thái (`~/.local/state/opencode`)

## 19. Mô-đun Bus

### Kiến trúc Event Bus

```typescript
export interface Interface {
  readonly publish: <D extends BusEvent.Definition>(
    def: D,
    properties: z.output<D["properties"]>,
  ) => Effect.Effect<void>
  readonly subscribe: <D extends BusEvent.Definition>(def: D) => Stream.Stream<Payload<D>>
  readonly subscribeAll: () => Stream.Stream<Payload>
  readonly subscribeCallback: <D extends BusEvent.Definition>(
    def: D,
    callback: (event: Payload<D>) => unknown,
  ) => Effect.Effect<() => void>
}
```

GlobalBus cung cấp phân phối sự kiện xuyên instance cho các kịch bản đa tiến trình.

## Đồ thị Phụ thuộc Mô-đun

```
index.ts
  ├── CLI Bootstrap
  │     ├── Agent Service ← Provider Service ← Config Service
  │     │         ↓
  │     │         Tool Registry ← Auth Service
  │     │         ↓
  │     │         MCP Service
  │     │
  │     └── Bus Service
  │
  └── Session Service
        │
        └── Storage (Drizzle)
```

Tài liệu tham khảo mô-đun toàn diện này cung cấp nền tảng để hiểu và mở rộng OpenCode Core Agent Engine.
