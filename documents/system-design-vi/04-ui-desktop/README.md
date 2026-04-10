# Giao Diện Người Dùng và Ứng Dụng Desktop

Tài liệu này cung cấp tổng quan mức hệ thống về kiến trúc giao diện người dùng và ứng dụng desktop của agent mã hóa AI OpenCode.

## Tổng Quan

OpenCode cung cấp nhiều kênh phân phối giao diện người dùng cho agent AI của mình:

| Kênh | Công Nghệ | Mô Tả |
|------|------------|-------|
| Ứng Dụng Web | SolidJS + Vite | Ứng dụng dựa trên trình duyệt (`packages/app`) |
| Thư Viện UI | SolidJS + TailwindCSS | Thư viện component chia sẻ (`packages/ui`) |
| Desktop Tauri | Tauri v2 + Rust | Ứng dụng desktop gốc cho Windows/macOS/Linux (`packages/desktop`) |
| Desktop Electron | Electron + Node.js | Runtime desktop thay thế (`packages/desktop-electron`) |
| Tài Liệu | Astro + Starlight | Trang tài liệu dành cho nhà phát triển (`packages/web`) |
| Bộ Sưu Tập Component | Storybook | Tài liệu component tương tác (`packages/storybook`) |

## Sử Dụng SolidJS

SolidJS là framework giao diện người dùng nền tảng cho tất cả các ứng dụng OpenCode. Framework cung cấp phản ứng chi tiết mà không có overhead của virtual DOM.

### Tại Sao Chọn SolidJS?

- **Phản ứng chi tiết (Fine-grained reactivity)**: Cập nhật DOM trực tiếp mà không cần virtual DOM diffing
- **Kích thước bundle nhỏ**: Overhead tối thiểu so với các alternatives của React
- **TypeScript-first**: Hỗ trợ TypeScript xuất sắc
- **Composition component**: Các pattern quen thuộc cho các nhà phát triển từ background React/Vue

## Kiến Trúc Thư Viện Component Chia Sẻ

### `packages/ui` - Component Hệ Thống Thiết Kế

Gói `packages/ui` cung cấp các component hệ thống thiết kế nền tảng được sử dụng xuyên suốt OpenCode. Gói này không phụ thuộc nền tảng và chỉ phụ thuộc vào SolidJS.

### `packages/app` - Component Ứng Dụng

Gói `packages/app` cung cấp các component và layout trang cụ thể cho ứng dụng, được xây dựng trên nền tảng `packages/ui`.

### Luồng Phụ Thuộc

```
packages/app
├── phụ thuộc vào: packages/ui
├── phụ thuộc vào: @opencode-ai/sdk
├── phụ thuộc vào: @opencode-ai/util
└── cung cấp: Giao diện ứng dụng hoàn chỉnh

packages/ui
├── phụ thuộc vào: solid-js
├── phụ thuộc vào: @kobalte/core
├── phụ thuộc vào: @solid-primitives/*
└── cung cấp: Các primitive của hệ thống thiết kế
```

## Ứng Dụng Desktop Tauri

Gói `packages/desktop` cung cấp ứng dụng desktop gốc sử dụng Tauri v2.

### Tổng Quan Kiến Trúc

```
packages/desktop/
├── src/                    # Frontend SolidJS
│   ├── entry.tsx          # Điểm vào ứng dụng
│   ├── app.tsx           # Component gốc
│   ├── index.tsx         # Export công khai
│   ├── bindings.ts       # Các binding Tauri được tạo
│   └── i18n/            # Bản dịch
├── src-tauri/            # Backend Rust
│   ├── src/
│   │   ├── main.rs      # Điểm vào, phát hiện backend hiển thị
│   │   ├── lib.rs       # Thư viện chính, cấu hình Tauri
│   │   ├── server.rs    # Quản lý server cục bộ
│   │   ├── cli.rs       # Tích hợp CLI
│   │   ├── markdown.rs  # Xử lý Markdown
│   │   └── os/         # Code dành cho nền tảng cụ thể
│   ├── tauri.conf.json  # Cấu hình Tauri
│   └── Cargo.toml       # Các dependency của Rust
└── package.json          # Cấu hình Node.js
```

### Các Plugin Tauri Quan Trọng

- tauri-plugin-opener - Mở URL và file
- tauri-plugin-shell - Tích hợp shell
- tauri-plugin-dialog - Hộp thoại native
- tauri-plugin-store - Lưu trữ persistent
- tauri-plugin-clipboard-manager - Thao tác clipboard
- tauri-plugin-http - Yêu cầu HTTP
- tauri-plugin-notification - Thông báo hệ thống
- tauri-plugin-window-state - Lưu trạng thái cửa sổ
- tauri-plugin-single-instance - Thực thi single instance
- tauri-plugin-deep-link - Xử lý deep link

## Ứng Dụng Desktop Electron

Gói `packages/desktop-electron` cung cấp runtime desktop thay thế sử dụng Electron.

### Tổng Quan Kiến Trúc

```
packages/desktop-electron/
├── src/
│   ├── main/           # Process chính (Node.js)
│   │   ├── index.ts    # Khởi tạo ứng dụng
│   │   ├── ipc.ts      # Đăng ký handler IPC
│   │   ├── windows.ts  # Quản lý cửa sổ
│   │   ├── server.ts   # Khởi tạo server cục bộ
│   │   ├── store.ts    # Lưu trữ persistent
│   │   ├── menu.ts     # Menu ứng dụng
│   │   └── logging.ts   # Thiết lập logging
│   ├── preload/        # Preload scripts
│   │   ├── index.ts    # Context bridge
│   │   └── types.ts    # Định nghĩa type
│   └── renderer/       # Process renderer (SolidJS)
│       ├── index.tsx   # Điểm vào ứng dụng
│       └── i18n/      # Bản dịch
├── electron-builder.config.ts
└── package.json
```

### Giao Tiếp IPC

Electron sử dụng model IPC truyền thống cho giao tiếp main/renderer.

**Các Handler Process Chính:**
- `await-initialization` - Chờ khởi tạo server
- `store-get/set/delete` - Lưu trữ key-value persistent
- `open-directory-picker` - Hộp thoại thư mục native
- `open-file-picker` - Hộp thoại file native
- `open-path` - Mở file/thư mục bên ngoài
- `parse-markdown` - Render markdown phía server

## Trang Tài Liệu Web

Gói `packages/web` cung cấp tài liệu dành cho nhà phát triển sử dụng Astro và Starlight.

### Các Ngôn Ngữ Được Hỗ Trợ

- Tiếng Anh, Tiếng Trung (Giản thể/Phồn thể), Tiếng Nhật, Tiếng Hàn
- Tiếng Đức, Tiếng Pháp, Tiếng Tây Ban Nha, Tiếng Bồ Đào Nha, Tiếng Ý
- Tiếng Nga, Tiếng Ba Lan, Tiếng Hà Lan, Tiếng Đan Mạch, Tiếng Na Uy
- Tiếng Ả Rập, Tiếng Thái, Tiếng Thổ Nhĩ Kỳ, Tiếng Bosnia

## Quản Lý Trạng Thái

### TanStack Query

Trạng thái server được quản lý bằng TanStack Query (solid-query).

### Context Ứng Dụng

Trạng thái phía client được quản lý thông qua các context provider của SolidJS:

| Provider | Mục Đích |
|---------|---------|
| `SettingsProvider` | Tùy chọn người dùng |
| `ModelsProvider` | Cấu hình model AI |
| `CommandProvider` | Trạng thái command palette |
| `FileProvider` | Trạng thái hệ thống file |
| `TerminalProvider` | Trạng thái phiên terminal |
| `SyncProvider` | Đồng bộ hóa dữ liệu |

## Các Thư Viện Frontend Chính

| Thư Viện | Mục Đích |
|---------|---------|
| `@kobalte/core` | Các primitive UI có khả năng truy cập (dialog, select, tabs, v.v.) |
| `motion` | Thư viện animation cho các chuyển đổi mượt mà |
| `remeda` | Các utility lập trình hàm |
| `@tanstack/solid-query` | Quản lý trạng thái server |
| `@solidjs/router` | Định tuyến phía client |
| `shiki` | Highlight cú pháp |
| `marked` | Parse markdown |
| `virtua` | Danh sách ảo cho các tập dữ liệu lớn |

## Xây Dựng và Phát Triển

### Các Lệnh Phát Triển

```bash
# Ứng dụng web
cd packages/app && bun run dev

# Desktop Tauri
cd packages/desktop && bun run tauri dev

# Desktop Electron
cd packages/desktop-electron && bun run dev

# Storybook
cd packages/storybook && bun run storybook

# Tài liệu
cd packages/web && bun run dev
```

### Các Bản Build Production

```bash
# Ứng dụng web
cd packages/app && bun run build

# Desktop Tauri
cd packages/desktop && bun run tauri build

# Desktop Electron
cd packages/desktop-electron && bun run build
```

## Tài Liệu Liên Quan

- [Chi Tiết Thư Viện Component](./components.md)
- [Tài Liệu SDK](./sdks.md)
- [Kiến Trúc Backend](../05-console-backend/README.md)
