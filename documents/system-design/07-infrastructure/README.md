# Infrastructure & DevOps

This document provides an overview of the OpenCode AI infrastructure and DevOps pipeline, covering CI/CD, build systems, containerization, deployment targets, and operational practices.

## Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| Build Orchestration | Turbo | Monorepo task scheduling and caching |
| Package Manager | Bun 1.3.11 | Fast JavaScript/TypeScript runtime |
| Frontend Build | Vite | Web application bundling |
| CI Platform | GitHub Actions | Automated workflows |
| Container Registry | GHCR (GitHub Container Registry) | Docker image storage |
| Deployment Platform | SST + Cloudflare Workers | Serverless edge deployment |
| Desktop Builds | Tauri + Electron | Cross-platform desktop apps |

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      GitHub Repository                          │
├─────────────────────────────────���───────────────────────────────┤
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

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment. All workflows are defined in `.github/workflows/`.

### Workflow Matrix

| Workflow | Trigger | Purpose | Runners |
|----------|---------|---------|---------|
| `test.yml` | Push to `dev`, PR, manual | Unit & E2E tests | Linux (blacksmith), Windows (blacksmith) |
| `typecheck.yml` | Push to `dev`, PR, manual | TypeScript validation | Linux (blacksmith) |
| `storybook.yml` | Push to `dev`, PR, manual | UI component documentation | Linux (blacksmith) |
| `deploy.yml` | Push to `dev`/`production` | Infrastructure deployment | Ubuntu latest |
| `publish.yml` | Push to `ci`/`dev`/`beta`, manual | Multi-platform release | Multi-platform matrix |
| `containers.yml` | Push to `dev`, manual | Docker image builds | Linux (blacksmith) |
| `beta.yml` | Scheduled, manual | Beta branch sync | Linux (blacksmith) |
| `opencode.yml` | Issue/PR comment | AI code review | Linux (blacksmith) |
| `pr-standards.yml` | PR open/edit/sync | Standards compliance | Ubuntu latest |
| `pr-management.yml` | PR opened | Duplicate detection | Linux (blacksmith) |
| `generate.yml` | Push to `dev` | Code generation | Linux (blacksmith) |
| `stats.yml` | Daily schedule | Usage statistics | Linux (blacksmith) |

### Pipeline Stages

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

## Build System

### Turbo Configuration

The project uses Turbo for monorepo orchestration. Configuration is in `turbo.json`:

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

### Available Commands

| Command | Description |
|---------|-------------|
| `bun run dev` | Run OpenCode CLI in development |
| `bun run dev:desktop` | Run Tauri desktop app |
| `bun run dev:web` | Run web app |
| `bun run dev:console` | Run console server |
| `bun run dev:storybook` | Run Storybook |
| `bun typecheck` | Run TypeScript type checking |
| `bun turbo test:ci` | Run tests in CI mode |

## Containerization

### Container Images

Pre-built container images are maintained in `packages/containers/` for CI acceleration:

| Image | Base | Additional Contents |
|-------|------|---------------------|
| `base` | Ubuntu 24.04 | build-essential, git, curl, jq, etc. |
| `bun-node` | base | Node.js 24, Bun 1.3.11 |
| `rust` | bun-node | Rust (stable, minimal profile) |
| `tauri-linux` | rust | Tauri Linux build dependencies |
| `publish` | bun-node | Docker CLI, pacman (AUR) |

### Build Process

```bash
# Build locally
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts

# Build and push to registry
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

## Deployment Targets

### Cloudflare Workers (Web/Console)

Deployed via SST to Cloudflare Workers:

```yaml
# .github/workflows/deploy.yml
- run: bun sst deploy --stage=${{ github.ref_name }}
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

**Stages:**
- `dev` - Development deployment
- `production` - Production deployment

### Desktop Applications

Built for multiple platforms:

| Platform | Architecture | Build Tool | Signing |
|----------|-------------|------------|---------|
| macOS | x64, ARM64 | Electron/Tauri | Apple Developer ID |
| Windows | x64, ARM64 | Electron/Tauri | Azure Trusted Signing |
| Linux | x64, ARM64 | Electron/Tauri | AUR (Arch) |

### Self-Hosted

Docker images available for self-hosted deployment:

```dockerfile
# packages/opencode/Dockerfile
FROM alpine
COPY dist/opencode-linux-*/bin/opencode /usr/local/bin/opencode
ENTRYPOINT ["opencode"]
```

## Environment Configuration

### Required Secrets

| Secret | Purpose | Used In |
|--------|---------|---------|
| `OPENCODE_API_KEY` | AI API authentication | Test, publish, review |
| `CLOUDFLARE_API_TOKEN` | Cloudflare deployment | deploy.yml |
| `PLANETSCALE_SERVICE_TOKEN_*` | Database access | deploy.yml |
| `STRIPE_SECRET_KEY_*` | Payment processing | deploy.yml |
| `AZURE_*` | Windows code signing | publish.yml |
| `APPLE_*` | macOS code signing | publish.yml |
| `AUR_KEY` | Arch Linux AUR publishing | publish.yml |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `CI` | Indicates CI environment |
| `OPENCODE_DISABLE_SHARE` | Disable sharing features |
| `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` | Disable file watching on Windows |

## Database Migration Workflow

Database migrations use Drizzle ORM:

```bash
# Generate migration
bun drizzle-kit generate

# Push schema (development)
bun drizzle-kit push

# Studio (optional UI)
bun drizzle-kit studio
```

Migration files are located in package-specific directories using the pattern:
- `packages/*/drizzle/*.sql`

## Release Process

### Version Management

Versioning is automated via `script/version.ts`:

```yaml
# Trigger release
- uses: ./script/version.ts
  env:
    GH_TOKEN: ${{ steps.committer.outputs.token }}
    OPENCODE_BUMP: ${{ inputs.bump }}  # major|minor|patch
    OPENCODE_VERSION: ${{ inputs.version }}  # override
```

### Release Stages

1. **Version Bump** - Calculate and apply version
2. **Build CLI** - Compile for Linux, macOS, Windows
3. **Sign Windows** - Azure Trusted Signing
4. **Build Tauri** - Desktop applications (6 targets)
5. **Build Electron** - Alternative desktop (6 targets)
6. **Publish** - NPM, AUR, GitHub Releases

### Release Branches

| Branch | Purpose | Artifacts |
|--------|---------|-----------|
| `dev` | Development | Test builds |
| `beta` | Beta testing | Beta releases |
| `ci` | Release candidates | Pre-release builds |
| `snapshot-*` | Snapshot builds | Development snapshots |

## Security Scanning

### Code Signing

**Windows:**
- Azure Trusted Signing service
- Authenticode signatures verified in CI

**macOS:**
- Apple Developer ID certificates
- Notarization with Apple API keys

### Security Practices

| Practice | Implementation |
|----------|----------------|
| Dependency scanning | `bun install` with lock file validation |
| Secret management | GitHub Actions secrets with restricted access |
| Container security | Minimal base images (Alpine, Ubuntu slim) |
| Permission model | Least-privilege OAuth tokens |

## Testing Strategy

### Test Types

| Type | Tool | Coverage | Parallel |
|------|------|----------|----------|
| Unit | Bun test | Package-level | Yes (Turbo) |
| Integration | Custom | API/DB | Sequential |
| E2E | Playwright | App functionality | Matrix |
| Storybook | Storybook | UI components | Per-commit |

### Test Execution Matrix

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

### Quality Gates

| Gate | Requirement | Blocking |
|------|-------------|----------|
| TypeScript | Zero errors | Yes |
| Unit tests | All pass | Yes |
| E2E tests | Critical paths pass | PR |
| PR standards | Compliance labels cleared | Merge |

## Monitoring & Observability

### Metrics Collection

`stats.yml` runs daily to collect:
- Download statistics
- Usage metrics (via PostHog)
- GitHub engagement stats

### CI Monitoring

GitHub Actions provides:
- Build duration tracking
- Artifact retention (7 days)
- Concurrency groups for PR deduplication

## Related Documentation

- [CI/CD Pipeline Details](./ci-cd.md)
- [Container Strategy](./containers.md)
- [Development Guide](./development.md)