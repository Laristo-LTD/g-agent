# Kiến Trúc

Tài liệu này mô tả kiến trúc hệ thống của dự án OpenCode AI coding agent.

## Tổng Quan

OpenCode là một công cụ phát triển toàn diện được hỗ trợ bởi AI, được xây dựng dưới dạng monorepo sử dụng Bun workspaces và Turbo để điều phối việc build một cách hiệu quả. Dự án bao gồm 19 packages trải rộng trên nhiều tầng: engine cốt lõi, clients, SDKs, integrations, và hạ tầng doanh nghiệp.

## Cấu Trúc Monorepo

### Cấu Hình Workspace

File `package.json` ở root định nghĩa các Bun workspaces bao gồm:
- `packages/*` - Tất cả packages trong thư mục packages
- `packages/console/*` - Các packages riêng cho console
- `packages/sdk/js` - JavaScript SDK
- `packages/slack` - Tích hợp Slack

### Hệ Thống Build (Turbo)

Turbo được cấu hình với các giai đoạn pipeline sau:

| Task | Mô Tả |
|------|-------------|
| `typecheck` | Kiểm tra kiểu TypeScript cho tất cả các packages |
| `build` | Build production với đầu ra `dist/**` |
| `test` | Unit tests (chạy từ thư mục package) |
| `test:ci` | Test CI với đầu ra JUnit XML |

### Biến Môi Trường Toàn Cục

Turbo truyền qua các biến môi trường sau một cách toàn cục:
- `CI` - Phát hiện môi trường CI
- `OPENCODE_DISABLE_SHARE` - Vô hiệu hóa các tính năng chia sẻ

## Danh Sách Packages

### Các Packages Cốt Lõi

#### opencode (Engine Chính)

**Vị trí:** `packages/opencode/`

**Mục đích:** Engine AI coding agent trung tâm cung cấp năng lượng cho tất cả các chức năng của OpenCode.

**Tech Stack:**
- TypeScript với Effect framework
- Bun runtime (chính) / Node.js (dự phòng)
- SQLite (thông qua Drizzle ORM) cho lưu trữ cục bộ
- node-pty cho terminal emulation
- WebSocket cho giao tiếp thời gian thực

**Các Module Chính:**

| Module | Vị trí | Mục đích |
|--------|----------|---------|
| CLI | `src/cli/` | Giao diện dòng lệnh và TUI |
| Session | `src/session/` | Quản lý phiên chat và điều phối LLM |
| Provider | `src/provider/` | Trừu tượng hóa provider model AI (OpenAI, Anthropic, v.v.) |
| Tool | `src/tool/` | Các công cụ của agent (bash, edit, search, v.v.) |
| Agent | `src/agent/` | Logic agent cốt lõi |
| MCP | `src/mcp/` | Tích hợp Model Context Protocol |
| Plugin | `src/plugin/` | Hệ thống plugin |
| Server | `src/server/` | HTTP server được nhúng cho desktop/web clients |

#### @opencode-ai/plugin

**Vị trí:** `packages/plugin/`

**Mục đích:** Hệ thống plugin để mở rộng chức năng của OpenCode.

**Tech Stack:** TypeScript, Zod cho xác thực schema

**Exports:**
- `.` - Giao diện plugin chính
- `./tool` - API plugin công cụ
- `./tui` - API mở rộng TUI

#### @opencode-ai/script

**Vị trí:** `packages/script/`

**Mục đích:** Các script và tiện ích dùng chung cho các tác vụ build và deploy.

**Tech Stack:** TypeScript, Semver

#### @opencode-ai/util

**Vị trí:** `packages/util/`

**Mục đích:** Các hàm tiện ích chung được chia sẻ giữa các packages.

**Tech Stack:** TypeScript, Zod

### Các Ứng Dụng Client

#### @opencode-ai/app (Web UI)

**Vị trí:** `packages/app/`

**Mục đích:** Giao diện người dùng dựa trên web cho OpenCode, đóng vai trò là frontend chính cho cả trình duyệt và sử dụng nhúng.

**Tech Stack:**
- SolidJS với SolidStart
- Hệ thống build Vite
- Tailwind CSS
- TanStack Query cho data fetching
- Playwright cho E2E testing

#### @opencode-ai/desktop (Tauri Desktop)

**Vị trí:** `packages/desktop/`

**Mục đích:** Ứng dụng desktop native được xây dựng với Tauri v2.

**Tech Stack:**
- Tauri v2 (Rust backend)
- SolidJS frontend
- Hệ thống build Vite
- Tailwind CSS

#### @opencode-ai/desktop-electron (Electron Desktop)

**Vị trí:** `packages/desktop-electron/`

**Mục đích:** Ứng dụng desktop thay thế sử dụng Electron.

**Tech Stack:**
- Electron 40
- Electron-vite
- Electron-builder cho đóng gói

#### @opencode-ai/web (Marketing/Tài Liệu)

**Vị trí:** `packages/web/`

**Mục đích:** Website công khai với nội dung marketing và tài liệu.

**Tech Stack:**
- Astro 5 với Starlight
- SolidJS components
- Triển khai Cloudflare Pages
- Shiki cho code syntax highlighting

### UI Components

#### @opencode-ai/ui

**Vị trí:** `packages/ui/`

**Mục đích:** Thư viện component UI dùng chung cho tất cả các ứng dụng OpenCode.

**Tech Stack:**
- SolidJS
- Tailwind CSS
- Kobalte cho các component có khả năng truy cập
- Motion cho animations

**Exports:**
- Components (`./src/components/*.tsx`)
- Hệ thống theme (`./theme`)
- Hooks (`./hooks`)
- Context (`./context`)
- Icons (provider, file-type, app)

#### @opencode-ai/storybook

**Vị trí:** `packages/storybook/`

**Mục đích:** Môi trường Storybook để phát triển và tài liệu hóa UI components.

**Tech Stack:**
- Storybook 10
- Tích hợp SolidJS
- Vite builder

### SDKs

#### @opencode-ai/sdk (JavaScript SDK)

**Vị trí:** `packages/sdk/js/`

**Mục đích:** JavaScript SDK để tương tác với OpenCode API.

**Tech Stack:** TypeScript, OpenAPI code generation

**Exports:**
- `.` - SDK chính
- `./client` - Client SDK
- `./server` - Server SDK
- `./v2` - API phiên bản 2

#### opencode (VS Code Extension)

**Vị trí:** `sdks/vscode/`

**Mục đích:** Visual Studio Code extension tích hợp OpenCode vào IDE.

**Tech Stack:**
- TypeScript
- VS Code extension API
- esbuild cho bundling

### Tích Hợp

#### @opencode-ai/slack

**Vị trí:** `packages/slack/`

**Mục đích:** Slack bot để tạo OpenCode sessions từ các cuộc trò chuyện Slack.

**Tech Stack:**
- Slack Bolt framework
- Hono web framework

#### @opencode-ai/github

**Vị trí:** `packages/github/`

**Mục đích:** Tích hợp GitHub App

### Hạ Tầng Console

#### @opencode-ai/console-core

**Vị trí:** `packages/console/core/`

**Mục đích:** Logic backend cốt lõi cho ứng dụng web console của OpenCode.

**Tech Stack:**
- Hono framework
- Drizzle ORM
- PlanetScale MySQL
- Stripe cho thanh toán
- AWS SDK cho S3

#### @opencode-ai/console-function

**Vị trí:** `packages/console/function/`

**Mục đích:** Cloudflare Workers functions cho các API endpoints của console.

**Tech Stack:**
- Hono framework
- Cloudflare Workers runtime
- AI SDK (Anthropic, OpenAI)

#### @opencode-ai/console-mail

**Vị trí:** `packages/console/mail/`

**Mục đích:** Email templates cho các email giao dịch.

**Tech Stack:** JSX Email, React cho render template

#### @opencode-ai/console-app

**Vị trí:** `packages/console/app/`

**Mục đích:** Ứng dụng web console để quản lý nền tảng OpenCode.

**Tech Stack:**
- SolidStart
- Nitro server
- Chart.js cho analytics
- Tích hợp Stripe

### Doanh Nghiệp

#### @opencode-ai/enterprise

**Vị trí:** `packages/enterprise/`

**Mục đích:** Triển khai server doanh nghiệp với bảo mật và kiểm soát nâng cao.

**Tech Stack:**
- SolidStart
- Hono framework
- Nitro server
- Hỗ trợ Cloudflare Workers
- AWS Signature v4

## Lựa Chọn Công Nghệ Theo Tầng

### Tầng Frontend

| Component | Công Nghệ | Lý Do |
|-----------|------------|------------|
| UI Framework | SolidJS | Fine-grained reactivity, hiệu suất tuyệt vời |
| Styling | Tailwind CSS | Utility-first, hệ thống thiết kế nhất quán |
| Animation | Motion | Animations mượt mà, hiệu năng cao |
| Data Fetching | TanStack Query | Caching, optimistic updates |

### Tầng Backend

| Component | Công Nghệ | Lý Do |
|-----------|------------|------------|
| Web Framework | Hono | Edge-ready, nhanh, TypeScript-first |
| API Framework | Zod + OpenAPI | Xác thực type-safe và tài liệu |
| Database | MySQL (PlanetScale) | Serverless, phân tán toàn cầu |
| ORM | Drizzle | Type-safe, nhẹ |
| Auth | OpenAuth.js | OAuth 2.0 / OpenID Connect |

### Tầng AI/ML

| Component | Công Nghệ | Lý Do |
|-----------|------------|------------|
| AI SDK | Vercel AI SDK | Unified API cho nhiều providers |
| Providers | OpenAI, Anthropic, Google, v.v. | Hỗ trợ các LLM providers chính |

### Tầng Native/Desktop

| Component | Công Nghệ | Lý Do |
|-----------|------------|------------|
| Desktop Framework | Tauri v2 | Rust-based, bảo mật, nhẹ |
| Terminal | node-pty + ghostty-web | Terminal emulation đa nền tảng |
| Auto-update | Tauri's updater | Code signing và updates bảo mật |

### Tầng Build/DevOps

| Component | Công Nghệ | Lý Do |
|-----------|------------|------------|
| Runtime | Bun | Cài đặt nhanh, TypeScript native |
| Monorepo | Bun workspaces | Hỗ trợ workspace native |
| Build | Turbo | Incremental builds, caching |
| Hosting | Cloudflare Pages/Workers | Triển khai edge |
| Database | PlanetScale (MySQL) | Serverless, khả dụng cao |

## Môi Trường và Mục Tiêu Triển Khai

### Ma Trận Triển Khai Package

| Package | Mục Tiêu Triển Khai | Môi Trường |
|---------|-------------------|-------------|
| opencode | Local CLI / Server | Node.js / Bun |
| @opencode-ai/app | Vite dev server / Static | Browser |
| @opencode-ai/desktop | Native executable | Windows/macOS/Linux |
| @opencode-ai/web | Cloudflare Pages | Edge |
| @opencode-ai/sdk | npm registry | Browser / Node.js |
| @opencode-ai/console-app | Cloudflare Workers | Edge |
| @opencode-ai/console-core | SST (AWS) | Cloud |
| @opencode-ai/enterprise | Cloudflare Workers / Node | Cloud / Self-hosted |
| @opencode-ai/slack | Node.js | Server |

### Các Workflow Phát Triển

```bash
# Thiết lập phát triển đầy đủ
bun install

# Chạy web UI development
bun dev:web

# Chạy desktop app (Tauri)
bun dev:desktop

# Chạy console app
bun dev:console

# Chạy Storybook
bun dev:storybook

# Chạy opencode engine trực tiếp
bun dev

# Kiểm tra kiểu trên tất cả packages
bun typecheck
```
