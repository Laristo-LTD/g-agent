# Danh Sách Module

Tài liệu này cung cấp danh sách đầy đủ tất cả các module trong dự án OpenCode AI coding agent.

## Các Module Engine Cốt Lõi

### Module: opencode (Engine Chính)

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/opencode` |
| Vị trí | `packages/opencode/src/` |
| Mục đích | Engine AI coding agent trung tâm cung cấp năng lượng cho tất cả các chức năng của OpenCode |
| Tech Stack | TypeScript, Effect, Bun/Node.js, SQLite, node-pty, WebSocket |
| Entry Point | `packages/opencode/src/index.ts` |
| Dependencies | 70+ packages bao gồm AI SDKs, file utilities, git integration |

#### Các Sub-Modules

| Module | Vị trí | Mục đích | Các File Chính |
|--------|----------|---------|-----------|
| CLI | `src/cli/` | Giao diện dòng lệnh và terminal UI | `src/cli/cmd/run.ts`, `src/cli/ui.ts` |
| Session | `src/session/` | Quản lý phiên chat | `src/session/index.ts`, `src/session/processor.ts` |
| Provider | `src/provider/` | Trừu tượng hóa provider model AI | `src/provider/provider.ts`, `src/provider/models.ts` |
| Tool | `src/tool/` | Các công cụ của agent (bash, edit, search) | `src/tool/bash.ts`, `src/tool/ls.ts` |
| Agent | `src/agent/` | Điều phối agent cốt lõi | `src/agent/agent.ts` |
| MCP | `src/mcp/` | Model Context Protocol | `src/mcp/index.ts` |
| Plugin | `src/plugin/` | Hệ thống plugin | `src/plugin/index.ts`, `src/plugin/loader.ts` |
| Server | `src/server/` | HTTP server được nhúng | `src/server/router.ts` |
| Auth | `src/auth/` | Xác thực | `src/auth/index.ts` |
| Git | `src/git/` | Các thao tác Git | `src/git/index.ts` |
| Storage | `src/storage/` | Lưu trữ dữ liệu | `src/storage/db.ts` |
| LSP | `src/lsp/` | Language Server Protocol | `src/lsp/index.ts` |
| PTY | `src/pty/` | Terminal emulation | `src/pty/index.ts` |

### Module: @opencode-ai/plugin

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/plugin` |
| Vị trí | `packages/plugin/src/` |
| Mục đích | Hệ thống plugin để mở rộng chức năng của OpenCode |
| Tech Stack | TypeScript, Zod |
| Exports | `.`, `./tool`, `./tui` |
| Dependencies | `@opencode-ai/sdk`, Zod |

### Module: @opencode-ai/util

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/util` |
| Vị trí | `packages/util/src/` |
| Mục đích | Các hàm tiện ích chung |
| Tech Stack | TypeScript, Zod |

## Các Module Ứng Dụng Client

### Module: @opencode-ai/app (Web UI)

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/app` |
| Vị trí | `packages/app/src/` |
| Mục đích | Giao diện người dùng dựa trên web |
| Tech Stack | SolidJS, SolidStart, Vite, Tailwind CSS, TanStack Query |
| Dependencies | `@opencode-ai/ui`, `@opencode-ai/sdk`, `@opencode-ai/util` |

### Module: @opencode-ai/desktop (Tauri Desktop)

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/desktop` |
| Vị trí | `packages/desktop/` |
| Mục đích | Ứng dụng desktop native |
| Tech Stack | Tauri v2 (Rust), SolidJS, Vite |
| Dependencies | `@opencode-ai/app`, `@opencode-ai/ui` |

### Module: @opencode-ai/ui

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/ui` |
| Vị trí | `packages/ui/src/` |
| Mục đích | Thư viện component UI dùng chung |
| Tech Stack | SolidJS, Tailwind CSS, Kobalte, Motion |
| Dependencies | `@opencode-ai/sdk`, `@opencode-ai/util` |

## Các Module SDK

### Module: @opencode-ai/sdk (JavaScript SDK)

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/sdk/js` |
| Vị trí | `packages/sdk/js/` |
| Mục đích | JavaScript SDK cho OpenCode API |
| Tech Stack | TypeScript, OpenAPI code generation |

### Module: opencode (VS Code Extension)

| Thuộc tính | Mô Tả |
|----------|-------------|
| Vị trí | `sdks/vscode/` |
| Mục đích | VS Code extension tích hợp OpenCode |
| Tech Stack | TypeScript, VS Code API, esbuild |

## Các Module Hạ Tầng Console

### Module: @opencode-ai/console-core

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/console/core` |
| Vị trí | `packages/console/core/` |
| Mục đích | Logic backend cốt lõi cho console |
| Tech Stack | Hono, Drizzle ORM, PlanetScale MySQL, Stripe, AWS |

### Module: @opencode-ai/console-function

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/console/function` |
| Vị trí | `packages/console/function/` |
| Mục đích | Cloudflare Workers API functions |
| Tech Stack | Hono, Cloudflare Workers, AI SDK |

### Module: @opencode-ai/console-app

| Thuộc tính | Mô Tả |
|----------|-------------|
| Package | `packages/console/app` |
| Vị trí | `packages/console/app/` |
| Mục đích | Ứng dụng web console |
| Tech Stack | SolidStart, Nitro, Chart.js, Stripe |

## Tổng Hợp Tech Stack

### Ngôn Ngữ Lập Trình

| Ngôn ngữ | Sử Dụng |
|----------|-------|
| TypeScript | Ngôn ngữ chính cho tất cả các packages |
| Rust | Tauri desktop backend |

### Runtimes

| Runtime | Sử Dụng |
|---------|-------|
| Bun | Runtime chính cho phát triển và CLI |
| Node.js | Runtime dự phòng, triển khai server |
| Cloudflare Workers | Triển khai edge |
| Electron | Ứng dụng desktop |

### Frameworks

| Framework | Sử Dụng |
|-----------|-------|
| SolidJS | UI components |
| SolidStart | Full-stack SolidJS |
| Astro | Static site, tài liệu |
| Hono | API servers |
| Yargs | CLI argument parsing |

### Build Tools

| Tool | Sử Dụng |
|------|-------|
| Turbo | Điều phối build monorepo |
| Vite | Frontend bundling |
| esbuild | VS Code extension bundling |
| electron-vite | Electron app bundling |
| electron-builder | Electron app packaging |

### Databases

| Database | Sử Dụng |
|----------|-------|
| SQLite (Bun) | Lưu trữ cục bộ trong opencode |
| PlanetScale (MySQL) | Console backend |
| Drizzle ORM | Database abstraction |

### AI/ML

| Tool | Sử Dụng |
|------|-------|
| Vercel AI SDK | Unified AI API |
| Anthropic | Claude models |
| OpenAI | GPT models |
| Google Vertex | Gemini models |
| GitHub Copilot | Tích hợp Copilot |

## Tham Khảo Các Lệnh Phát Triển

### Cấp Root

```bash
bun install              # Cài đặt tất cả dependencies
bun dev                  # Chạy opencode engine
bun dev:desktop          # Chạy Tauri desktop
bun dev:web             # Chạy web UI
bun dev:console         # Chạy console app
bun dev:storybook       # Chạy Storybook
bun typecheck           # Kiểm tra kiểu tất cả packages
```

### Cấp Package

```bash
# opencode
cd packages/opencode && bun run dev

# app
cd packages/app && bun run dev

# desktop
cd packages/desktop && bun run tauri dev

# console
cd packages/console/app && bun run dev

# sdk
cd packages/sdk/js && bun run build
```
