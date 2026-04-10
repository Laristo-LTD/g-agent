# Tài Liệu Thiết Kế Hệ Thống OpenCode

Thư mục này chứa tài liệu thiết kế hệ thống toàn diện cho dự án tác tử lập trình AI OpenCode. Tất cả các tài liệu được viết bằng tiếng Việt.

## Tổng Quan

OpenCode là một tác tử lập trình AI mã nguồn mở được thiết kế cho môi trường terminal, IDE và desktop. Nó hỗ trợ hơn 75 nhà cung cấp LLM và tích hợp với nhiều trình soạn thảo bao gồm VS Code, Cursor, Windsurf, JetBrains, Zed, Neovim và Emacs.

## Cấu Trúc Tài Liệu

```
documents/system-design-vi/
├── 01-overview/           # Giới thiệu dự án, tính năng, tùy chọn triển khai
│   └── README.md
├── 02-architecture/       # Cấu trúc monorepo, danh sách package
│   ├── README.md
│   └── module-inventory.md
├── 03-core-agent/         # Kiến trúc engine cốt lõi, các module
│   ├── README.md
│   └── modules.md
├── 04-ui-desktop/         # UI components, ứng dụng desktop, SDKs
│   ├── README.md
│   ├── components.md
│   └── sdks.md
├── 05-console-backend/    # Backend API, database, triển khai
│   ├── README.md
│   ├── api-reference.md
│   └── deployment.md
├── 06-sdk-plugins/        # Plugin system, MCP, tích hợp IDE
│   ├── README.md
│   ├── mcp.md
│   ├── plugin-dev.md
│   └── ide-integrations.md
└── 07-infrastructure/      # CI/CD, containers, phát triển
     ├── README.md
     ├── ci-cd.md
     ├── containers.md
     └── development.md
```

## Điều Hướng Nhanh

### Dành Cho Quản Lý Dự Án / Các Bên Liên Quan
Bắt đầu tại đây: [01-overview/README.md](./01-overview/README.md)

### Dành Cho Kiến Trúc Sư Phần Mềm
- [02-architecture/README.md](./02-architecture/README.md) - Kiến trúc hệ thống
- [02-architecture/module-inventory.md](./02-architecture/module-inventory.md) - Danh sách module đầy đủ

### Dành Cho Nhà Phát Triển Backend / API
- [05-console-backend/README.md](./05-console-backend/README.md) - Tổng quan backend
- [05-console-backend/api-reference.md](./05-console-backend/api-reference.md) - Tài liệu API
- [05-console-backend/deployment.md](./05-console-backend/deployment.md) - Hướng dẫn triển khai

### Dành Cho Nhà Phát Triển Frontend / Desktop
- [04-ui-desktop/README.md](./04-ui-desktop/README.md) - Kiến trúc UI
- [04-ui-desktop/components.md](./04-ui-desktop/components.md) - Thư viện component
- [04-ui-desktop/sdks.md](./04-ui-desktop/sdks.md) - Tài liệu SDK

### Dành Cho Nhà Phát Triển Plugin / Extension
- [06-sdk-plugins/README.md](./06-sdk-plugins/README.md) - Kiến trúc plugin
- [06-sdk-plugins/mcp.md](./06-sdk-plugins/mcp.md) - Giao thức MCP
- [06-sdk-plugins/plugin-dev.md](./06-sdk-plugins/plugin-dev.md) - Phát triển plugin
- [06-sdk-plugins/ide-integrations.md](./06-sdk-plugins/ide-integrations.md) - Tích hợp IDE

### Dành Cho DevOps / Hạ Tầng
- [07-infrastructure/README.md](./07-infrastructure/README.md) - Tổng quan hạ tầng
- [07-infrastructure/ci-cd.md](./07-infrastructure/ci-cd.md) - Pipeline CI/CD
- [07-infrastructure/containers.md](./07-infrastructure/containers.md) - Container hóa
- [07-infrastructure/development.md](./07-infrastructure/development.md) - Hướng dẫn phát triển

### Dành Cho Người Đóng Góp
- [03-core-agent/README.md](./03-core-agent/README.md) - Tổng quan engine cốt lõi
- [03-core-agent/modules.md](./03-core-agent/modules.md) - Tài liệu module
- [AGENTS.md](../../AGENTS.md) - Hướng dẫn phát triển AI agent

## Tóm Tắt Ngăn Xếp Công Nghệ

| Tầng | Công Nghệ |
|-------|------------| 
| Runtime | Bun 1.3+, Node.js 22+ |
| Ngôn Ngữ | TypeScript |
| Frontend | SolidJS, TailwindCSS, Kobalte, Motion |
| Backend | Hono, Nitro, Drizzle ORM |
| AI/ML | Vercel AI SDK, 75+ nhà cung cấp LLM |
| Desktop | Tauri 2, Electron |
| Build | Turbo, Vite |
| Database | PlanetScale, PostgreSQL, SQLite |

## Thông Tin Dự Án

- **Kho Lưu Trữ**: [opencode-ai/opencode](https://github.com/opencode-ai/opencode)
- **Website**: [opencode.ai](https://opencode.ai/)
- **Giấy Phép**: MIT
- **Phiên Bản Tài Liệu**: 2026.04
