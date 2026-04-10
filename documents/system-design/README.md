# OpenCode System Design Documentation

This directory contains comprehensive system design documentation for the OpenCode AI coding agent project. All documents are written in English.

## Overview

OpenCode is an open-source AI coding agent designed for terminal, IDE, and desktop environments. It supports over 75 LLM providers and integrates with multiple editors including VS Code, Cursor, Windsurf, JetBrains, Zed, Neovim, and Emacs.

## Documentation Structure

```
documents/system-design/
├── 01-overview/           # Project introduction, features, deployment options
│   └── README.md
├── 02-architecture/        # Monorepo structure, package inventory
│   ├── README.md
│   └── module-inventory.md
├── 03-core-agent/          # Core engine architecture, modules
│   ├── README.md
│   └── modules.md
├── 04-ui-desktop/          # UI components, desktop apps, SDKs
│   ├── README.md
│   ├── components.md
│   └── sdks.md
├── 05-console-backend/     # Backend API, database, deployment
│   ├── README.md
│   ├── api-reference.md
│   └── deployment.md
├── 06-sdk-plugins/         # Plugin system, MCP, IDE integrations
│   ├── README.md
│   ├── mcp.md
│   ├── plugin-dev.md
│   └── ide-integrations.md
└── 07-infrastructure/       # CI/CD, containers, development
    ├── README.md
    ├── ci-cd.md
    ├── containers.md
    └── development.md
```

## Quick Navigation

### For Project Managers / Stakeholders
Start here: [01-overview/README.md](./01-overview/README.md)

### For Software Architects
- [02-architecture/README.md](./02-architecture/README.md) - System architecture
- [02-architecture/module-inventory.md](./02-architecture/module-inventory.md) - Complete module list

### For Backend / API Developers
- [05-console-backend/README.md](./05-console-backend/README.md) - Backend overview
- [05-console-backend/api-reference.md](./05-console-backend/api-reference.md) - API reference
- [05-console-backend/deployment.md](./05-console-backend/deployment.md) - Deployment guide

### For Frontend / Desktop Developers
- [04-ui-desktop/README.md](./04-ui-desktop/README.md) - UI architecture
- [04-ui-desktop/components.md](./04-ui-desktop/components.md) - Component library
- [04-ui-desktop/sdks.md](./04-ui-desktop/sdks.md) - SDK documentation

### For Plugin / Extension Developers
- [06-sdk-plugins/README.md](./06-sdk-plugins/README.md) - Plugin architecture
- [06-sdk-plugins/mcp.md](./06-sdk-plugins/mcp.md) - MCP protocol
- [06-sdk-plugins/plugin-dev.md](./06-sdk-plugins/plugin-dev.md) - Plugin development
- [06-sdk-plugins/ide-integrations.md](./06-sdk-plugins/ide-integrations.md) - IDE integrations

### For DevOps / Infrastructure
- [07-infrastructure/README.md](./07-infrastructure/README.md) - Infrastructure overview
- [07-infrastructure/ci-cd.md](./07-infrastructure/ci-cd.md) - CI/CD pipeline
- [07-infrastructure/containers.md](./07-infrastructure/containers.md) - Containerization
- [07-infrastructure/development.md](./07-infrastructure/development.md) - Development guide

### For Contributors
- [03-core-agent/README.md](./03-core-agent/README.md) - Core engine overview
- [03-core-agent/modules.md](./03-core-agent/modules.md) - Module reference
- [AGENTS.md](../../AGENTS.md) - AI agent development guidelines

## Technology Stack Summary

| Layer | Technology |
|-------|------------|
| Runtime | Bun 1.3+, Node.js 22+ |
| Language | TypeScript |
| Frontend | SolidJS, TailwindCSS, Kobalte, Motion |
| Backend | Hono, Nitro, Drizzle ORM |
| AI/ML | Vercel AI SDK, 75+ LLM providers |
| Desktop | Tauri 2, Electron |
| Build | Turbo, Vite |
| Database | PlanetScale, PostgreSQL, SQLite |

## Project Info

- **Repository**: [opencode-ai/opencode](https://github.com/opencode-ai/opencode)
- **Website**: [opencode.ai](https://opencode.ai/)
- **License**: MIT
- **Documentation Version**: 2026.04
