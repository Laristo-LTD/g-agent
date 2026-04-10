# Tài Liệu Tham Khảo Các Component UI

Tài liệu này cung cấp tài liệu chi tiết cho tất cả các component UI trong hệ thống thiết kế OpenCode.

## Tổng Quan Kiến Trúc Component

Thư viện component OpenCode được tổ chức thành hai gói chính:
- `packages/ui`: Các component hệ thống thiết kế không phụ thuộc nền tảng
- `packages/app`: Các component cụ thể cho ứng dụng, được xây dựng trên nền tảng `packages/ui`

## Component Hệ Thống Thiết Kế (packages/ui)

### Button

Component button đa năng với nhiều biến thể và kích thước.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `size` | `"small" \| "normal" \| "large"` | `"normal"` | Kích thước button |
| `variant` | `"primary" \| "secondary" \| "ghost"` | `"secondary"` | Style hiển thị |
| `icon` | `IconProps["name"]` | `undefined` | Icon dẫn đầu tùy chọn |
| `class` | `string` | `undefined` | Class CSS bổ sung |

### Dialog

Component hộp thoại modal với header, description và nội dung có thể tùy chỉnh.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `title` | `JSXElement` | `undefined` | Tiêu đề hộp thoại |
| `description` | `JSXElement` | `undefined` | Mô tả hộp thoại |
| `action` | `JSXElement` | `undefined` | Element action tùy chỉnh |
| `size` | `"normal" \| "large" \| "x-large"` | `"normal"` | Kích thước hộp thoại |
| `open` | `boolean` | `undefined` | Trạng thái open được kiểm soát |
| `onOpenChange` | `(open: boolean) => void` | `undefined` | Handler thay đổi trạng thái open |

### Tabs

Component điều hướng tab với nhiều biến thể style.

**Các component con:**
- `Tabs` - Container gốc
- `Tabs.List` - Wrapper danh sách tab
- `Tabs.Trigger` - Trigger tab riêng lẻ
- `Tabs.Content` - Panel nội dung tab

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `value` | `string` | `undefined` | Giá trị tab được chọn |
| `onChange` | `(value: string) => void` | `undefined` | Handler thay đổi lựa chọn |
| `variant` | `"normal" \| "alt" \| "pill" \| "settings"` | `"normal"` | Style hiển thị |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Hướng layout |

### Select

Component dropdown select với hỗ trợ nhóm và tìm kiếm.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `options` | `T[]` | `[]` | Các tùy chọn có sẵn |
| `current` | `T \| undefined` | `undefined` | Giá trị được chọn |
| `value` | `(item: T) => string` | `undefined` | Hàm trích xuất giá trị option |
| `label` | `(item: T) => string` | `undefined` | Hàm trích xuất nhãn option |
| `groupBy` | `(item: T) => string` | `undefined` | Hàm nhóm |

### Switch

Component toggle switch cho các cài đặt boolean.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `checked` | `boolean` | `undefined` | Trạng thái checked được kiểm soát |
| `onChange` | `(checked: boolean) => void` | `undefined` | Handler thay đổi |
| `hideLabel` | `boolean` | `false` | Ẩn nhãn hiển thị (vẫn accessible) |
| `description` | `string` | `undefined` | Text trợ giúp |

### Checkbox

Component checkbox với hỗ trợ nhãn và mô tả.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `checked` | `boolean` | `undefined` | Trạng thái checked được kiểm soát |
| `indeterminate` | `boolean` | `false` | Trạng thái indeterminate |
| `hideLabel` | `boolean` | `false` | Ẩn nhãn hiển thị |
| `icon` | `JSXElement` | `undefined` | Checkmark tùy chỉnh |

### DropdownMenu

Component menu ngữ cảnh với submenu, checkbox và các item radio.

**Các component con:**
- `DropdownMenu` - Container gốc
- `DropdownMenu.Trigger` - Trigger menu
- `DropdownMenu.Content` - Nội dung menu
- `DropdownMenu.Item` - Item menu
- `DropdownMenu.Separator` - Dấu phân cách
- `DropdownMenu.CheckboxItem` - Item checkbox
- `DropdownMenu.RadioItem` - Item radio
- `DropdownMenu.Sub` - Container submenu

### Icon

Hệ thống icon toàn diện với hơn 100 icon SVG.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `name` | `keyof typeof icons` | `required` | Tên icon |
| `size` | `"small" \| "normal" \| "medium" \| "large"` | `"normal"` | Kích thước icon |

### Markdown

Trình render markdown với highlight cú pháp, nút copy và hỗ trợ streaming.

| Prop | Type | Mặc Định | Mô Tả |
|------|------|---------|-------|
| `text` | `string` | `required` | Nội dung markdown |
| `cacheKey` | `string` | `undefined` | Khóa cache để cải thiện hiệu suất |
| `streaming` | `boolean` | `false` | Bật chế độ streaming |

**Tính năng:**
- Sanitization DOMPurify
- Highlight cú pháp qua Shiki
- Copy-to-clipboard cho các code block
- Hỗ trợ animation streaming
- Cache LRU (200 entries)

### Các Component UI Khác

| Component | File | Mục Đích |
|-----------|------|---------|
| `Avatar` | `avatar.tsx` | Avatar người dùng/provider |
| `Badge` | `tag.tsx` | Nhãn nhỏ |
| `Collapsible` | `collapsible.tsx` | Các phần có thể mở rộng |
| `FileIcon` | `file-icon.tsx` | Icon loại file |
| `FileMedia` | `file-media.tsx` | Xem trước ảnh/video |
| `HoverCard` | `hover-card.tsx` | Popover kích hoạt bằng hover |
| `ImagePreview` | `image-preview.tsx` | Trình xem ảnh |
| `InlineInput` | `inline-input.tsx` | Chỉnh sửa inline |
| `LineComment` | `line-comment.tsx` | Annotation dòng |
| `List` | `list.tsx` | Danh sách ảo |
| `Logo` | `logo.tsx` | Logo ứng dụng |
| `Progress` | `progress.tsx` | Thanh tiến trình |
| `RadioGroup` | `radio-group.tsx` | Nhóm nút radio |
| `Spinner` | `spinner.tsx` | Indicator loading |
| `TextField` | `text-field.tsx` | Input text với nhãn |

## Component Ứng Dụng (packages/app)

### PromptInput

Component input chính của người dùng để tương tác với AI.

**Tính năng:**
- Input text đa dòng với highlight cú ph��p
- Đính kèm file qua kéo-thả
- Đính kèm ảnh qua clipboard
- Chọn item ngữ cảnh (@ mentions)
- Hỗ trợ lệnh slash

### FileTree

Trình duyệt file phân cấp với mở rộng/thu gọn.

**Tính năng:**
- Các node thư mục có thể mở rộng
- Icon loại file
- Trạng thái lựa chọn
- Hỗ trợ kéo-thả

### Terminal

Trình giả lập terminal nhúng sử dụng ghostty-web.

**Tính năng:**
- Tích hợp trình giả lập terminal
- Quản lý tab terminal
- Đồng bộ trạng thái phiên

### Các Component Dialog

| Component | Mục Đích |
|---------|---------|
| `dialog-settings.tsx` | Hộp thoại cài đặt |
| `dialog-select-model.tsx` | Chọn model |
| `dialog-select-provider.tsx` | Chọn provider |
| `dialog-select-server.tsx` | Chọn server |
| `dialog-select-directory.tsx` | Chọn thư mục |
| `dialog-select-mcp.tsx` | Chọn server MCP |
| `dialog-release-notes.tsx` | Hiển thị release notes |

### Các Context Provider

| Provider | File | Mục Đích |
|---------|------|---------|
| `SettingsProvider` | `context/settings.tsx` | Cài đặt người dùng |
| `ModelsProvider` | `context/models.tsx` | Cấu hình model AI |
| `CommandProvider` | `context/command.tsx` | Command palette |
| `FileProvider` | `context/file.tsx` | Trạng thái hệ thống file |
| `PromptProvider` | `context/prompt.tsx` | Trạng thái input prompt |
| `TerminalProvider` | `context/terminal.tsx` | Phiên terminal |
| `SyncProvider` | `context/sync.tsx` | Đồng bộ hóa dữ liệu |
| `ServerProvider` | `context/server.tsx` | Kết nối server |
| `PermissionProvider` | `context/permission.tsx` | Trạng thái quyền |

## Component Desktop Tauri

### Các Binding Được Tạo

Frontend Tauri sử dụng các binding TypeScript được tạo từ code Rust.

### Các Plugin Tauri

| Plugin | Mục Đích |
|--------|---------|
| `@tauri-apps/plugin-dialog` | Hộp thoại file/thư mục native |
| `@tauri-apps/plugin-shell` | Thực thi lệnh shell |
| `@tauri-apps/plugin-clipboard-manager` | Thao tác clipboard |
| `@tauri-apps/plugin-notification` | Thông báo hệ thống |
| `@tauri-apps/plugin-store` | Lưu trữ key-value persistent |
| `@tauri-apps/plugin-window-state` | Lưu vị trí cửa sổ |
| `@tauri-apps/plugin-deep-link` | Xử lý deep link |
| `@tauri-apps/plugin-opener` | Mở URL/file bên ngoài |
| `@tauri-apps/plugin-http` | Yêu cầu HTTP |
| `@tauri-apps/plugin-process` | Quản lý process |

## Component Desktop Electron

### API Preload

Preload script expose một API an toàn cho renderer.

## Các Story Storybook

Mỗi component UI có file `.stories.tsx` tương ứng để tài liệu và kiểm thử.