# OpenCode System Design - Overview

This document provides a comprehensive overview of the OpenCode AI coding agent project. It is intended for system architects, engineers, and stakeholders who need to understand the project's vision, architecture, and capabilities at a high level.

---

## Table of Contents

1. [Project Introduction](#1-project-introduction)
2. [High-Level Features](#2-high-level-features)
3. [Supported Environments](#3-supported-environments)
4. [Supported AI Providers](#4-supported-ai-providers)
5. [Core Workflow Modes](#5-core-workflow-modes)
6. [Key Architectural Principles](#6-key-architectural-principles)
7. [Deployment Options](#7-deployment-options)
8. [Project Metadata](#8-project-metadata)

---

## 1. Project Introduction

### 1.1 What is OpenCode?

OpenCode is an **open source AI coding agent** designed to assist developers with software development tasks. It leverages large language models (LLMs) to understand user intent, analyze codebases, plan implementations, and execute changes—all while maintaining full transparency and user control.

The project positions itself as a **provider-agnostic, privacy-first alternative** to proprietary AI coding tools. Unlike solutions that lock users into a single AI provider, OpenCode supports **75+ LLM providers** and can even run with local models, giving users the freedom to choose the best model for their needs and budget.

### 1.2 Mission and Vision

OpenCode's core mission is to:

- **Empower developers** with AI assistance that respects their autonomy and privacy
- **Democratize AI coding tools** through an open, extensible platform
- **Push the boundaries of terminal-based AI** interfaces, built by developers who live in the terminal
- **Enable enterprise adoption** through self-hosted deployment and SSO integration

The project is built by developers who created [terminal.shop](https://terminal.shop) and are passionate about what is possible in the terminal environment. The vision is to create a powerful AI coding assistant that is as comfortable in a terminal as traditional GUI-based IDEs.

### 1.3 Target Users

OpenCode serves a diverse range of users:

| User Category | Use Case |
|---------------|----------|
| Individual Developers | Daily coding assistance, code exploration, refactoring |
| Development Teams | Collaborative AI-assisted development workflows |
| Enterprises | Self-hosted AI coding with SSO and centralized configuration |
| Open Source Maintainers | Efficient code review and contribution management |
| DevOps Engineers | Infrastructure-as-code assistance and script writing |
| Students/Learners | Code exploration and learning assistance |

---

## 2. High-Level Features

OpenCode provides a comprehensive set of features for AI-assisted software development:

### 2.1 Core Development Features

- **Multi-file editing**: Read, write, modify, and organize files across entire projects
- **Shell command execution**: Run bash/terminal commands with configurable permissions
- **Git integration**: Native Git operations for version control workflows
- **Project initialization**: Automatic project analysis and `AGENTS.md` generation
- **Search and navigation**: Codebase search with grep, glob, and fuzzy file finding
- **Code diffing and rollback**: View changes and undo/redo operations
- **Session sharing**: Share AI conversations with teammates for collaboration

### 2.2 AI and Intelligence Features

- **Multi-model support**: Use any of 75+ LLM providers or local models
- **Built-in agents**: Pre-configured agents for different tasks (Build, Plan, General, Explore)
- **Custom agents**: Define specialized agents with custom prompts and permissions
- **Context management**: Intelligent context compaction for long conversations
- **Permission system**: Granular control over AI actions (ask/allow/deny)
- **MCP (Model Context Protocol)**: Support for extending AI capabilities with custom tools

### 2.3 Developer Experience Features

- **LSP support**: Language Server Protocol integration for code intelligence
- **Code formatters**: Automatic code formatting with configurable formatters
- **Custom commands**: Define reusable command templates for repetitive tasks
- **Themes**: Customizable TUI appearance with multiple theme options
- **Keybind customization**: Full keyboard shortcut configuration
- **Multi-language documentation**: Available in 20+ languages

### 2.4 Collaboration Features

- **Conversation sharing**: Share AI sessions via public links
- **Team workspaces**: Collaborative model management (via OpenCode Zen)
- **Enterprise deployment**: Centralized configuration for organizations

---

## 3. Supported Environments

OpenCode is designed to be accessible across multiple platforms and interfaces:

### 3.1 CLI (Terminal/TUI)

The primary interface is a **Terminal User Interface (TUI)** built with SolidJS and opentui. It provides a rich, interactive experience directly in the terminal.

**Supported Platforms:**
- macOS (Intel and Apple Silicon)
- Linux (various distributions)
- Windows (via WSL recommended, native support in progress)
- BSD variants

**Installation Methods:**
```bash
# Quick install
curl -fsSL https://opencode.ai/install | bash

# Package managers
npm install -g opencode-ai
brew install anomalyco/tap/opencode
scoop install opencode
choco install opencode
sudo pacman -S opencode
mise use -g opencode

# Docker
docker run -it --rm ghcr.io/anomalyco/opencode
```

### 3.2 Desktop Application (Beta)

A native desktop application built with **Tauri** that wraps the web interface for a native experience.

**Supported Platforms:**
| Platform | Download Format |
|----------|-----------------|
| macOS (Apple Silicon) | `opencode-desktop-darwin-aarch64.dmg` |
| macOS (Intel) | `opencode-desktop-darwin-x64.dmg` |
| Windows | `opencode-desktop-windows-x64.exe` |
| Linux | `.deb`, `.rpm`, or AppImage |

### 3.3 Web Interface

A browser-based interface accessible via `opencode web` command. This starts a local web server that serves the OpenCode UI.

### 3.4 IDE Integrations

OpenCode can integrate with various development environments:

- **VS Code**: Via the OpenCode VSCode extension
- **GitHub Actions**: Use OpenCode in CI/CD pipelines
- **GitLab Duo Agent Platform**: Native GitLab integration for Duo subscribers

### 3.5 Client-Server Architecture

OpenCode uses a **client-server architecture** where:

- The **server** handles business logic, LLM communication, and file operations
- The **client** (TUI, web, or desktop) handles user interaction and rendering

This architecture enables interesting deployment scenarios:
- Run OpenCode on a remote machine and control it from a mobile device
- Share a single OpenCode instance across a team
- Deploy OpenCode server-side in enterprise environments

---

## 4. Supported AI Providers

OpenCode is built on the [AI SDK](https://ai-sdk.dev/) and [Models.dev](https://models.dev), providing support for **75+ LLM providers** and local models.

### 4.1 Major Cloud Providers

| Provider | Key Models |
|----------|------------|
| **Anthropic** | Claude Opus 4.x, Sonnet 4.x, Haiku 4.x |
| **OpenAI** | GPT-5 series, GPT-4o, o-series reasoning models |
| **Google** | Gemini 3.x series |
| **Amazon Bedrock** | Claude via AWS, Titan, Llama via Bedrock |
| **Microsoft Azure** | Azure OpenAI models |

### 4.2 AI Aggregators and Gateways

| Provider | Description |
|----------|-------------|
| **OpenCode Zen** | Curated, tested models with verified performance |
| **OpenCode Go** | Low-cost subscription for popular open models |
| **OpenRouter** | Unified access to multiple providers |
| **Vercel AI Gateway** | Multi-provider routing with unified billing |
| **Cloudflare AI Gateway** | Edge-based AI access |
| **Helicone** | LLM observability and logging |

### 4.3 Specialized and Regional Providers

OpenCode supports numerous specialized providers including:

- **Groq**: Fast inference
- **Cerebras**: High-speed AI processing
- **DeepSeek**: Cost-effective coding models
- **Moonshot AI (Kimi)**: Kimi K2 and variants
- **Hugging Face**: Open model access
- **Fireworks AI**: Custom model serving
- **Together AI**: Open model aggregation
- **xAI (Grok)**: Elon Musk's AI initiative
- **GitHub Copilot**: Microsoft's coding assistant
- **GitLab Duo**: GitLab's AI integration
- **Venice AI**: Privacy-focused AI
- **Nebius, Scaleway, STACKIT, OVHcloud**: European/cloud-specific providers

### 4.4 Local and Self-Hosted Models

OpenCode supports running models locally for maximum privacy and control:

| Solution | Description |
|----------|-------------|
| **Ollama** | Popular local model runner with auto-configuration |
| **LM Studio** | Desktop application for local model serving |
| **llama.cpp** | Efficient GGML/GGUF model inference |
| **Custom OpenAI-compatible APIs** | Any server implementing OpenAI API spec |

### 4.5 OpenCode Zen

OpenCode Zen is a **curated model marketplace** maintained by the OpenCode team. Models are:

- **Tested and verified** for coding agent compatibility
- **Benchmarked** against provider/configuration combinations
- **Priced at cost** with minimal processing fees (4.4% + $0.30)

Available Zen models include:
- GPT-5.4 series (OpenAI)
- Claude Opus/Sonnet/Haiku 4.x (Anthropic)
- Gemini 3.x series (Google)
- Kimi K2.5 (Moonshot)
- GLM-5.x series
- MiniMax M2.5 series
- Free tier models (Big Pickle, Qwen3.6 Plus, Nemotron 3 Super)

---

## 5. Core Workflow Modes

OpenCode provides two primary workflow modes, selectable via the **Tab** key:

### 5.1 Build Mode (Default)

**Purpose**: Full-access development work

Build mode is the default mode with all tools enabled. It is designed for:

- Implementing new features
- Writing and modifying code
- Running development commands
- File operations (read, write, edit)

**Characteristics:**
- All tools enabled by default
- Full bash command execution
- File creation and modification
- Ideal for active development tasks

### 5.2 Plan Mode (Read-Only)

**Purpose**: Analysis and planning without making changes

Plan mode is a restricted mode designed for:

- Exploring unfamiliar codebases
- Creating implementation plans
- Code review and analysis
- Understanding existing architecture

**Characteristics:**
- File edits disabled by default
- Bash commands require approval
- Creates plan files in `.opencode/plans/*.md`
- Ideal for understanding before implementing

**Default Restrictions:**
```json
{
  "write": "ask",
  "edit": "ask", 
  "bash": "ask"
}
```

### 5.3 Agent System

Beyond the two primary modes, OpenCode implements a sophisticated **agent system**:

#### Primary Agents
- **Build**: Default development agent with full access
- **Plan**: Restricted agent for analysis and planning

#### Subagents
- **General**: Multi-step task execution (internal use)
- **Explore**: Fast codebase exploration (read-only)
- **Compaction**: Context summarization (hidden, automatic)
- **Title**: Session title generation (hidden, automatic)
- **Summary**: Conversation summarization (hidden, automatic)

#### Custom Agents
Users can create custom agents with:
- Custom system prompts
- Per-agent model selection
- Granular permission controls
- Temperature and top_p tuning
- Maximum step limits

---

## 6. Key Architectural Principles

OpenCode is built on several core architectural principles that guide its design:

### 6.1 Privacy-First Design

**Core Philosophy**: Your code never leaves your infrastructure unless you explicitly choose to share it.

**Privacy Guarantees:**
- No mandatory data collection or storage
- Local processing by default
- Optional conversation sharing with explicit consent
- Enterprise deployment keeps all data on-premises
- Share feature can be disabled entirely

**Data Handling:**
```
┌─────────────────────────────────────────────────────────┐
│                    Your Code                            │
│                                                         │
│   ┌─────────────┐     ┌─────────────┐                 │
│   │   Local     │────▶│   OpenCode   │                 │
│   │   Machine   │     │   Server    │                 │
│   └─────────────┘     └─────────────┘                 │
│                              │                          │
│                    ┌─────────▼─────────┐               │
│                    │  Your AI Provider │               │
│                    │  (API call only)  │               │
│                    └───────────────────┘               │
│                                                         │
│   Optional: /share sends to opencode.ai CDN            │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Modularity and Extensibility

OpenCode is designed as a modular system:

**Plugin System:**
- Custom tools and commands via npm packages
- Plugin hooks for extending functionality
- Community-contributed plugins supported

**MCP (Model Context Protocol):**
- Native MCP server support
- Custom MCP server configuration
- Remote MCP endpoint support
- Integration with enterprise tools (Jira, etc.)

**Configuration Layers:**
```
┌────────────────────────────────────────┐
│  Managed Settings (Enterprise/Admin)    │  ← Highest priority
├────────────────────────────────────────┤
│  Project Config (opencode.json)        │
├────────────────────────────────────────┤
│  Global Config (~/.config/opencode/)   │
├────────────────────────────────────────┤
│  Remote Config (.well-known/opencode)  │  ← Lowest priority
└────────────────────────────────────────┘
```

### 6.3 Provider Agnosticism

OpenCode is not tied to any specific AI provider:

**Benefits:**
- Freedom to choose the best model for each task
- Easy migration between providers as technology evolves
- No vendor lock-in
- Competition drives better pricing and performance

**Implementation:**
- Abstracted provider interface via AI SDK
- Standardized model configuration format
- Automatic fallback between providers
- Unified tool calling across providers

### 6.4 Client-Server Architecture

The architecture separates concerns between clients and servers:

**Server Responsibilities:**
- LLM communication and streaming
- File system operations
- Git operations
- Tool execution
- Session management
- Context compaction

**Client Responsibilities:**
- User interaction
- Message rendering
- Terminal display (TUI)
- Web interface (Desktop/Web)

**Benefits:**
- Remote execution possible
- Multiple client types supported
- Resource-intensive operations isolated
- Team sharing and collaboration

### 6.5 Configuration as Code

OpenCode embraces configuration-as-code principles:

**Configuration Options:**
- JSON/JSONC format with schema validation
- Environment variable support
- File-based prompt templates
- Markdown-based agent definitions
- `.opencode` directory conventions

**Schema Validation:**
```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "agent": { ... },
  "mcp": { ... },
  "formatter": { ... }
}
```

---

## 7. Deployment Options

OpenCode supports various deployment scenarios from individual use to enterprise-scale installations:

### 7.1 Individual Deployment

**Use Case**: Personal development on local machine

**Components:**
- Local TUI installation
- Direct API access to chosen LLM provider
- Local file system access

**Setup:**
```bash
curl -fsSL https://opencode.ai/install | bash
opencode /connect  # Select provider
opencode /init     # Initialize project
```

### 7.2 Self-Hosted (Self-Managed)

**Use Case**: Teams or individuals wanting full control

**Components:**
- Self-hosted OpenCode server
- Internal LLM gateway or API access
- Local or network file system

**Options:**
- Run `opencode serve` for headless server
- Configure `opencode.json` with internal endpoints
- Disable share feature for data isolation

### 7.3 Enterprise Deployment

**Use Case**: Organizations with security and compliance requirements

**Enterprise Features:**

| Feature | Description |
|---------|-------------|
| **Central Config** | Single configuration for entire organization |
| **SSO Integration** | Authentication via enterprise identity provider |
| **Internal AI Gateway** | Route all requests through corporate AI infrastructure |
| **Provider Lockdown** | Disable external providers, enforce internal only |
| **Managed Settings** | Admin-controlled settings users cannot override |
| **MDM Support** | macOS managed preferences via .mobileconfig |
| **Audit Logging** | Track AI usage and operations (via providers) |

**Enterprise Pricing:**
- Per-seat licensing model
- No charge for tokens when using own LLM gateway
- Custom enterprise agreements available

### 7.4 Cloud Services

**OpenCode Zen (SaaS):**
- Fully managed model marketplace
- Team workspace management
- Unified billing
- Automatic model optimization

**Deployment Models:**

```
┌─────────────────────────────────────────────────────────┐
│                    Deployment Options                    │
├──────────────┬──────────────┬──────────────┬───────────┤
│   Personal   │  Self-Host   │  Enterprise  │    Zen    │
├──────────────┼──────────────┼──────────────┼───────────┤
│ Local install│ Own server   │ Central mgmt  │ SaaS      │
│ Your API key │ Your gateway │ SSO + MDM    │ Team mgmt │
│ Local files  │ Local/cloud  │ On-premise    │ Managed   │
│ No sharing   │ Configurable │ Full control  │ Pay-as-go │
└──────────────┴──────────────┴──────────────┴───────────┘
```

---

## 8. Project Metadata

### 8.1 Project Information

| Attribute | Value |
|-----------|-------|
| **Project Name** | OpenCode |
| **Type** | Open Source AI Coding Agent |
| **License** | MIT |
| **Repository** | github.com/anomalyco/opencode |
| **Website** | opencode.ai |
| **Documentation** | opencode.ai/docs |
| **Discord** | discord.gg/opencode |

### 8.2 Technical Stack

**Core Runtime:**
- **Bun**: Primary JavaScript/TypeScript runtime
- **TypeScript**: Primary programming language
- **Effect**: Functional error handling and dependency injection

**Key Dependencies:**
- **AI SDK (Vercel)**: Provider abstraction and LLM communication
- **Hono**: HTTP server framework
- **SolidJS**: UI framework for TUI and web
- **opentui**: Terminal UI components
- **Tauri**: Desktop application framework
- **Drizzle ORM**: Database access
- **node-pty**: Terminal emulation
- **Tree-sitter**: Code parsing and analysis

**Monorepo Structure:**
```
opencode/
├── packages/
│   ├── opencode/          # Core agent and CLI
│   ├── app/               # Web UI components
│   ├── desktop/            # Desktop app (Tauri)
│   ├── desktop-electron/   # Electron fallback
│   ├── ui/                 # Shared UI components
│   ├── web/                # Documentation site
│   ├── docs/               # Documentation content
│   ├── console/            # Zen backend services
│   ├── sdk/                # SDK packages
│   ├── plugin/             # Plugin system
│   ├── slack/              # Slack integration
│   └── ...                 # Other packages
├── sdks/
│   └── vscode/            # VSCode extension
└── documents/             # System design docs
```

### 8.3 Version and Release

- **Current Version**: 1.4.x (per package.json)
- **Release Cycle**: Active development with regular releases
- **Default Branch**: `dev`
- **Build System**: Turbo + Bun

### 8.4 Community and Support

**Community Channels:**
- Discord: Community discussion and support
- GitHub Issues: Bug reports and feature requests
- GitHub Discussions: Q&A and ideas

**Contributing:**
- Vouch system for trusted contributors
- Issue-first policy (all PRs must reference issues)
- Conventional commit format required
- Design review for UI/core features

**Documentation:**
- 20+ language translations
- Comprehensive documentation site
- System design documentation (this project)

### 8.5 Comparison with Alternatives

| Feature | OpenCode | Claude Code | GitHub Copilot |
|---------|----------|-------------|----------------|
| **License** | MIT (Open Source) | Proprietary | Proprietary |
| **Provider Lock-in** | None (75+ providers) | Anthropic only | OpenAI/Microsoft |
| **Local Models** | Yes | No | No |
| **TUI Focus** | Yes (primary) | Secondary | No |
| **Enterprise Self-host** | Yes | Limited | Yes |
| **Client-Server** | Yes | No | No |

---

## Summary

OpenCode represents a new generation of AI coding agents built on principles of openness, privacy, and extensibility. With support for 75+ AI providers, multiple deployment options from personal use to enterprise scale, and a modular architecture designed for customization, OpenCode provides developers with unprecedented flexibility in how they leverage AI assistance for software development.

The project's commitment to open source, combined with its sophisticated agent system, permission controls, and configuration-as-code approach, positions it as a compelling choice for developers and organizations seeking a truly open and controllable AI coding assistant.

---

*This document is part of the OpenCode System Design Documentation series.*
