# Hạ Tầng & DevOps

Tài liệu này cung cấp tổng quan về hạ tầng OpenCode AI và pipeline DevOps, bao gồm CI/CD, hệ thống build, container hóa, các mục tiêu triển khai và các thực hành vận hành.

## Tổng Quan

| Thành Phần | Công Nghệ | Mục Đích |
|-----------|------------|---------| 
| Điều Phối Build | Turbo | Lập lịch task và caching cho monorepo |
| Package Manager | Bun 1.3.11 | Runtime JavaScript/TypeScript nhanh |
| Build Frontend | Vite | Đóng gói ứng dụng web |
| Nền Tảng CI | GitHub Actions | Workflow tự động hóa |
| Container Registry | GHCR (GitHub Container Registry) | Lưu trữ Docker image |
| Nền Tảng Triển Khai | SST + Cloudflare Workers | Triển khai serverless edge |
| Build Desktop | Tauri + Electron | Ứng dụng desktop đa nền tảng |

## Kiến Trúc

```
┌─────────────────────────────────────────────────────────────────┐
│                      Kho Lưu Trữ GitHub                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │   Push/PR    │───▶│   Actions    │───▶│   Test/Build     │  │
│  │   Trigger    │    │   Workflow   │    │   Matrix         │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│                            │                      │               │
│         ┌──────────────────┼──────────────────────┤               │
│         ▼                  ▼                      ▼               │
│  ┌──────────────┐  ┌──────────────┐    ┌──────────────────┐  │
│  │   Deploy     │  │   Publish    │    │   Containers      │  │
│  │   (SST)      │  │   (Multi)    │    │   (Docker)        │  │
│  └──────────────┘  └──────────────┘    └──────────────────┘  │
│         │                  │                      │               │
│         ▼                  ▼                      ▼               │
│  ┌──────────────┐  ┌──────────────┐    ┌──────────────────┐  │
│  │ Cloudflare   │  │   NPM/AUR   │    │   GHCR Registry  │  │
│  │   Workers    │  │   Releases  │    │   (ghcr.io)      │  │
│  └──────────────┘  └──────────────┘    └──────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Pipeline CI/CD

Dự án sử dụng GitHub Actions cho tích hợp liên tục và triển khai liên tục. Tất cả các workflow được định nghĩa trong `.github/workflows/`.

### Ma Trận Workflow

| Workflow | Trigger | Mục Đích | Runners |
|----------|---------|---------|---------|
| `test.yml` | Push vào `dev`, PR, thủ công | Unit & E2E tests | Linux (blacksmith), Windows (blacksmith) |
| `typecheck.yml` | Push vào `dev`, PR, thủ công | Kiểm tra TypeScript | Linux (blacksmith) |
| `storybook.yml` | Push vào `dev`, PR, thủ công | Tài liệu UI component | Linux (blacksmith) |
| `deploy.yml` | Push vào `dev`/`production` | Triển khai hạ tầng | Ubuntu latest |
| `publish.yml` | Push vào `ci`/`dev`/`beta`, thủ công | Phát hành đa nền tảng | Multi-platform matrix |
| `containers.yml` | Push vào `dev`, thủ công | Build Docker image | Linux (blacksmith) |
| `beta.yml` | Scheduled, thủ công | Đồng bộ beta branch | Linux (blacksmith) |
| `opencode.yml` | Issue/PR comment | AI code review | Linux (blacksmith) |
| `pr-standards.yml` | PR open/edit/sync | Tuân thủ tiêu chuẩn | Ubuntu latest |
| `pr-management.yml` | PR opened | Phát hiện trùng lặp | Linux (blacksmith) |
| `generate.yml` | Push vào `dev` | Code generation | Linux (blacksmith) |
| `stats.yml` | Daily schedule | Thống kê sử dụng | Linux (blacksmith) |

### Các Giai Đoạn Pipeline

```
┌─────────┐    ┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│  Lint   │───▶│  Typecheck  │───▶│  Unit Tests   │───▶│  E2E Tests    │
│ (local) │    │             │    │  (Linux/Win) │    │  (Playwright) │
└─────────┘    └─────────────┘    └──────────────┘    └──────────────┘
                                                        │
                                                        ▼
┌─────────┐    ┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│ Build   │◀───│   Deploy    │◀───│   Sign       │◀───│  Multi-arch  │
│ (Turbo) │    │  (SST)      │    │ (Windows)    │    │  (Containers)│
└─────────┘    └─────────────┘    └──────────────┘    └──────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Publish Artifacts                            │
├─────────────────────────────────────────────────────────────────┤
│  CLI Binaries  │  Desktop Apps  │  NPM Packages  │  Docker   │
│  (3 platforms) │  (6 targets)   │  (npm registry) │  (GHCR)   │
└─────────────────────────────────────────────────────────────────┘
```

## Hệ Thống Build

### Cấu Hình Turbo

Dự án sử dụng Turbo để điều phối monorepo. Cấu hình nằm trong `turbo.json`:

```json
{
  "globalEnv": ["CI", "OPENCODE_DISABLE_SHARE"],
  "tasks": {
    "typecheck": {},
    "build": {
      "dependsOn": [],
      "outputs": ["dist/**"]
    },
    "opencode#test": {
      "dependsOn": ["^build"],
      "outputs": [],
      "passThroughEnv": ["*"]
    },
    "@opencode-ai/app#test": {
      "dependsOn": ["^build"],
      "outputs": []
    }
  }
}
```

### Các Lệnh Khả Dụng

| Lệnh | Mô Tả |
|---------|-------------|
| `bun run dev` | Chạy OpenCode CLI ở chế độ phát triển |
| `bun run dev:desktop` | Chạy ứng dụng Tauri desktop |
| `bun run dev:web` | Chạy ứng dụng web |
| `bun run dev:console` | Chạy console server |
| `bun run dev:storybook` | Chạy Storybook |
| `bun typecheck` | Chạy kiểm tra kiểu TypeScript |
| `bun turbo test:ci` | Chạy tests ở chế độ CI |

## Container Hóa

### Container Images

Các Docker image được build sẵn được duy trì trong `packages/containers/` để tăng tốc CI:

| Image | Base | Nội Dung Bổ Sung |
|-------|------|---------------------|
| `base` | Ubuntu 24.04 | build-essential, git, curl, jq, v.v. |
| `bun-node` | base | Node.js 24, Bun 1.3.11 |
| `rust` | bun-node | Rust (stable, minimal profile) |
| `tauri-linux` | rust | Tauri Linux build dependencies |
| `publish` | bun-node | Docker CLI, pacman (AUR) |

### Quá Trình Build

```bash
# Build cục bộ
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts

# Build và push lên registry
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts --push
```

### Container Usage in CI

```yaml
jobs:
  build-cli:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/anomalyco/build/bun-node:24.04
```

## Các Mục Tiêu Triển Khai

### Cloudflare Workers (Web/Console)

Triển khai qua SST lên Cloudflare Workers:

```yaml
# .github/workflows/deploy.yml
- run: bun sst deploy --stage=${{ github.ref_name }}
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

**Các Stage:**
- `dev` - Triển khai môi trường phát triển
- `production` - Triển khai production

### Ứng Dụng Desktop

Build cho nhiều nền tảng:

| Nền Tảng | Kiến Trúc | Công Cụ Build | Signing |
|----------|------------|------------|---------| 
| macOS | x64, ARM64 | Electron/Tauri | Apple Developer ID |
| Windows | x64, ARM64 | Electron/Tauri | Azure Trusted Signing |
| Linux | x64, ARM64 | Electron/Tauri | AUR (Arch) |

### Self-Hosted

Docker images khả dụng cho triển khai tự lưu trữ:

```dockerfile
# packages/opencode/Dockerfile
FROM alpine
COPY dist/opencode-linux-*/bin/opencode /usr/local/bin/opencode
ENTRYPOINT ["opencode"]
```

## Cấu Hình Môi Trường

### Các Secrets Bắt Buộc

| Secret | Mục Đích | Được Sử Dụng Trong |
|--------|---------|---------| 
| `OPENCODE_API_KEY` | Xác thực AI API | Test, publish, review |
| `CLOUDFLARE_API_TOKEN` | Triển khai Cloudflare | deploy.yml |
| `PLANETSCALE_SERVICE_TOKEN_*` | Truy cập database | deploy.yml |
| `STRIPE_SECRET_KEY_*` | Xử lý thanh toán | deploy.yml |
| `AZURE_*` | Windows code signing | publish.yml |
| `APPLE_*` | macOS code signing | publish.yml |
| `AUR_KEY` | Arch Linux AUR publishing | publish.yml |

### Các Biến Môi Trường

| Biến | Mô Tả |
|----------|-------------|
| `CI` | Chỉ định môi trường CI |
| `OPENCODE_DISABLE_SHARE` | Vô hiệu hóa tính năng chia sẻ |
| `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` | Vô hiệu hóa file watching trên Windows |

## Workflow Di Chuyển Database

Database migrations sử dụng Drizzle ORM:

```bash
# Tạo migration
bun drizzle-kit generate

# Push schema (phát triển)
bun drizzle-kit push

# Studio (giao diện tùy chọn)
bun drizzle-kit studio
```

Các file migration nằm trong thư mục theo pattern:
- `packages/*/drizzle/*.sql`

## Quy Trình Phát Hành

### Quản Lý Phiên Bản

Phiên bản được tự động hóa qua `script/version.ts`:

```yaml
# Trigger release
- uses: ./script/version.ts
  env:
    GH_TOKEN: ${{ steps.committer.outputs.token }}
    OPENCODE_BUMP: ${{ inputs.bump }}  # major|minor|patch
    OPENCODE_VERSION: ${{ inputs.version }}  # override
```

### Các Giai Đoạn Phát Hành

1. **Version Bump** - Tính toán và áp dụng phiên bản
2. **Build CLI** - Compile cho Linux, macOS, Windows
3. **Sign Windows** - Azure Trusted Signing
4. **Build Tauri** - Ứng dụng desktop (6 targets)
5. **Build Electron** - Desktop thay thế (6 targets)
6. **Publish** - NPM, AUR, GitHub Releases

### Các Branch Phát Hành

| Branch | Mục Đích | Artifacts |
|--------|---------|-----------| 
| `dev` | Phát triển | Test builds |
| `beta` | Beta testing | Beta releases |
| `ci` | Release candidates | Pre-release builds |
| `snapshot-*` | Snapshot builds | Development snapshots |

## Bảo Mật

### Code Signing

**Windows:**
- Dịch vụ Azure Trusted Signing
- Chữ ký Authenticode được xác minh trong CI

**macOS:**
- Chứng chỉ Apple Developer ID
- Notarization với Apple API keys

### Các Thực Hành Bảo Mật

| Thực Hành | Triển Khai |
|----------|----------------|
| Dependency scanning | `bun install` với xác thực lock file |
| Secret management | GitHub Actions secrets với quyền truy cập hạn chế |
| Container security | Base image tối giản (Alpine, Ubuntu slim) |
| Permission model | OAuth tokens ít quyền nhất |

## Chiến Lược Testing

### Các Loại Test

| Loại | Công Cụ | Coverage | Song Song |
|------|------|----------|----------| 
| Unit | Bun test | Package-level | Có (Turbo) |
| Integration | Custom | API/DB | Tuần tự |
| E2E | Playwright | App functionality | Matrix |
| Storybook | Storybook | UI components | Per-commit |

### Ma Trận Thực Thi Test

```yaml
# test.yml - Unit tests
- bun turbo test:ci
  # Matrix: Linux, Windows
  # Artifacts: .artifacts/unit/junit.xml

# test.yml - E2E tests
- bun --cwd packages/app test:e2e:local
  # Matrix: Linux, Windows
  # Artifacts: playwright-report, test-results
```

### Các Quality Gates

| Gate | Yêu Cầu | Blocking |
|------|-------------|----------| 
| TypeScript | Zero errors | Có |
| Unit tests | Tất cả pass | Có |
| E2E tests | Critical paths pass | PR |
| PR standards | Compliance labels cleared | Merge |

## Monitoring & Quan Sát

### Thu Thập Metrics

`stats.yml` chạy hàng ngày để thu thập:
- Thống kê download
- Metrics sử dụng (qua PostHog)
- GitHub engagement stats

### CI Monitoring

GitHub Actions cung cấp:
- Theo dõi thời gian build
- Giữ artifact (7 ngày)
- Concurrency groups cho PR deduplication

## Tài Liệu Liên Quan

- [Chi Tiết Pipeline CI/CD](./ci-cd.md)
- [Chiến Lược Container](./containers.md)
- [Hướng Dẫn Phát Triển](./development.md)
