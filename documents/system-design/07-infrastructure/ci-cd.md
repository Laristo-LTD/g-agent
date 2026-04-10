# CI/CD Pipeline

This document provides detailed information about GitHub Actions workflows and the continuous integration/deployment pipeline for the OpenCode project.

## Workflow Overview

| Workflow File | Trigger | Key Jobs | Duration (est.) |
|--------------|---------|----------|-----------------|
| `test.yml` | Push to `dev`, PR, manual | unit, e2e | 15-20 min |
| `typecheck.yml` | Push to `dev`, PR, manual | typecheck | 2-5 min |
| `storybook.yml` | Push to `dev`, PR, manual | build | 5-10 min |
| `deploy.yml` | Push to `dev`/`production` | deploy | 5-10 min |
| `publish.yml` | Push to `ci`/`dev`/`beta`, manual | version, build-cli, build-tauri, build-electron, publish | 30-60 min |
| `containers.yml` | Push to `dev`, manual | build | 10-15 min |

## Test Workflow (`test.yml`)

**Path:** `.github/workflows/test.yml`

### Purpose
Runs unit tests and end-to-end tests across multiple platforms (Linux, Windows).

### Triggers
- Push to `dev` branch
- Pull request
- Manual workflow dispatch

### Concurrency Control
```yaml
group: ${{ case(github.ref == 'refs/heads/dev', 
  format('{0}-{1}', github.workflow, github.run_id), 
  format('{0}-{1}', github.workflow, github.event.pull_request.number || github.ref)) }}
cancel-in-progress: true
```

- Dev branch: Every run is unique (no cancellation)
- PRs: Stale runs cancelled when new commits arrive

### Jobs

#### Unit Tests (`unit`)

| Setting | Value |
|---------|-------|
| Matrix | Linux (blacksmith-4vcpu-ubuntu-2404), Windows (blacksmith-4vcpu-windows-2025) |
| Timeout | Default |
| Permissions | contents: read, checks: write |

**Steps:**
1. Checkout repository
2. Setup Bun (via custom action)
3. Configure git identity (`bot@opencode.ai`)
4. Cache Turbo build artifacts
5. Run `bun turbo test:ci`
6. Publish JUnit reports
7. Upload test artifacts (7-day retention)

**Special Handling:**
- Windows: Disables experimental file watcher
- Output: `packages/*/.artifacts/unit/junit.xml`

#### E2E Tests (`e2e`)

| Setting | Value |
|---------|-------|
| Matrix | Linux, Windows |
| Timeout | 30 minutes |
| Playwright | Chromium only |

**Steps:**
1. Checkout repository
2. Setup Bun
3. Read Playwright version from `packages/app/package.json`
4. Cache Playwright browsers
5. Install Playwright system dependencies (Linux only)
6. Install Playwright browsers (if cache miss)
7. Run `bun --cwd packages/app test:e2e:local`
8. Upload Playwright artifacts

**Artifacts:**
- `packages/app/e2e/junit-*.xml`
- `packages/app/e2e/test-results`
- `packages/app/e2e/playwright-report`

## Typecheck Workflow (`typecheck.yml`)

**Path:** `.github/workflows/typecheck.yml`

### Purpose
Validates TypeScript compilation across the monorepo.

### Triggers
- Push to `dev` branch
- Pull request to `dev`
- Manual workflow dispatch

### Job Configuration

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Steps:**
1. Checkout repository
2. Setup Bun
3. Run `bun typecheck` (executes `turbo typecheck`)

## Storybook Workflow (`storybook.yml`)

**Path:** `.github/workflows/storybook.yml`

### Purpose
Builds Storybook documentation for UI components.

### Triggers
- Push to `dev` branch
- Pull request to `dev`
- Manual workflow dispatch

### Path Filters
Only runs when relevant files change:
- `.github/workflows/storybook.yml`
- `package.json`
- `bun.lock`
- `packages/storybook/**`
- `packages/ui/**`

### Job Configuration

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Steps:**
1. Checkout repository
2. Setup Bun
3. Run `bun --cwd packages/storybook build`

## Deploy Workflow (`deploy.yml`)

**Path:** `.github/workflows/deploy.yml`

### Purpose
Deploys infrastructure to Cloudflare Workers using SST.

### Triggers
- Push to `dev` or `production` branches
- Manual workflow dispatch

### Deployment Stages

| Stage | Environment | Secrets |
|-------|-------------|---------|
| `dev` | Development | STRIPE_SECRET_KEY_DEV |
| `production` | Production | STRIPE_SECRET_KEY_PROD |

### Job Configuration

| Setting | Value |
|---------|-------|
| Runner | ubuntu-latest |
| Concurrency | Per-branch |

**Steps:**
1. Checkout repository
2. Setup Bun
3. Setup Node.js 24
4. Fix Pulumi version conflict (workaround for SST/Pulumi SDK mismatch)
5. Run `bun sst deploy --stage=${{ github.ref_name }}`

**Required Secrets:**
- `CLOUDFLARE_API_TOKEN`
- `PLANETSCALE_SERVICE_TOKEN_NAME`
- `PLANETSCALE_SERVICE_TOKEN`
- `STRIPE_SECRET_KEY_PROD` / `STRIPE_SECRET_KEY_DEV`

## Publish Workflow (`publish.yml`)

**Path:** `.github/workflows/publish.yml`

### Purpose
Comprehensive release process building and publishing:
- OpenCode CLI (3 platforms)
- Tauri desktop applications (6 targets)
- Electron desktop applications (6 targets)
- NPM packages
- AUR packages

### Triggers
- Push to `ci`, `dev`, `beta`, or `snapshot-*` branches
- Manual workflow dispatch with inputs:
  - `bump`: major | minor | patch (optional)
  - `version`: Override version string (optional)

### Permissions
```yaml
permissions:
  id-token: write
  contents: write
  packages: write
```

### Jobs

#### Version (`version`)

**Condition:** Only runs for `anomalyco/opencode` repository

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Steps:**
1. Checkout with full history
2. Setup Bun
3. Setup git committer (GitHub App authentication)
4. Install OpenCode (if bumping)
5. Run `./script/version.ts`

**Environment Variables:**
- `GH_TOKEN`: GitHub App token
- `OPENCODE_BUMP`: Version bump type
- `OPENCODE_VERSION`: Version override
- `OPENCODE_API_KEY`: OpenCode API access
- `GH_REPO`: Target repository (supports `opencode-beta`)

**Outputs:**
- `version`: Calculated version string
- `release`: GitHub release ID
- `tag`: Tag name
- `repo`: Target repository

#### Build CLI (`build-cli`)

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Condition | Only for `anomalyco/opencode` |

**Steps:**
1. Checkout with fetch-tags
2. Setup Bun
3. Setup git committer
4. Run `./packages/opencode/script/build.ts`

**Environment:**
- `OPENCODE_VERSION`: Version from version job
- `OPENCODE_RELEASE`: Release ID from version job
- `GH_REPO`: Target repo
- `GH_TOKEN`: GitHub App token

**Artifacts:**
- `opencode-cli`: Linux/macOS binaries
- `opencode-cli-windows`: Windows binaries (unsigned)

#### Sign CLI Windows (`sign-cli-windows`)

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-windows-2025 |
| Condition | Not beta branch |

**Steps:**
1. Download Windows CLI artifact
2. Setup git committer
3. Azure login (Trusted Signing)
4. Sign executables using Azure Artifact Signing
5. Verify Authenticode signatures
6. Repack ZIP archives
7. Upload signed assets to GitHub release

**Azure Configuration:**
```yaml
AZURE_TRUSTED_SIGNING_ACCOUNT_NAME: ${{ secrets.AZURE_TRUSTED_SIGNING_ACCOUNT_NAME }}
AZURE_TRUSTED_SIGNING_CERTIFICATE_PROFILE: ${{ secrets.AZURE_TRUSTED_SIGNING_CERTIFICATE_PROFILE }}
AZURE_TRUSTED_SIGNING_ENDPOINT: ${{ secrets.AZURE_TRUSTED_SIGNING_ENDPOINT }}
```

**Files Signed:**
- `opencode-windows-arm64/bin/opencode.exe`
- `opencode-windows-x64/bin/opencode.exe`
- `opencode-windows-x64-baseline/bin/opencode.exe`

#### Build Tauri (`build-tauri`)

Multi-platform Tauri desktop application build.

| Platform | Runner | Target |
|----------|--------|--------|
| macOS | macos-latest | x86_64-apple-darwin, aarch64-apple-darwin |
| Windows ARM64 | windows-2025 | aarch64-pc-windows-msvc |
| Windows x64 | blacksmith-4vcpu-windows-2025 | x86_64-pc-windows-msvc |
| Linux x64 | blacksmith-4vcpu-ubuntu-2404 | x86_64-unknown-linux-gnu |
| Linux ARM64 | blacksmith-8vcpu-ubuntu-2404-arm | aarch64-unknown-linux-gnu |

**Special Configuration:**
- macOS: Import code signing certificates, setup Apple API key
- Windows: Azure login for Trusted Signing
- Linux: Install Tauri dependencies (webkit2gtk, librsvg, etc.)

**Build Configurations:**
- Beta: `src-tauri/tauri.beta.conf.json`
- Production: `src-tauri/tauri.prod.conf.json`

**Artifact Name Pattern:** `opencode-desktop-[platform]-[arch][ext]`

#### Build Electron (`build-electron`)

Alternative desktop build using Electron.

| Platform | Runner | Flags |
|----------|--------|-------|
| macOS x64 | macos-latest | `--mac --x64` |
| macOS ARM64 | macos-latest | `--mac --arm64` |
| Windows ARM64 | windows-2025 | `--win --arm64` |
| Windows x64 | blacksmith-4vcpu-windows-2025 | `--win` |
| Linux x64 | blacksmith-4vcpu-ubuntu-2404 | `--linux` |
| Linux ARM64 | blacksmith-4vcpu-ubuntu-2404 | `--linux` |

**Steps:**
1. Import Apple certificates (macOS)
2. Setup Apple API key
3. Setup Bun and Node.js 24
4. Install Linux dependencies (rpm for packaging)
5. Setup git committer
6. Prepare (download CLI artifact)
7. Build: `npx electron-builder`
8. Verify Windows signatures
9. Upload artifacts

#### Publish (`publish`)

Final distribution to multiple channels.

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Condition | Always runs if previous jobs succeed |

**Steps:**
1. Checkout repository
2. Setup Bun
3. Login to GitHub Container Registry
4. Setup QEMU (for multi-arch)
5. Setup Docker Buildx
6. Setup Node.js 24
7. Setup git committer
8. Download all artifacts
9. Setup SSH for AUR
10. Run `./script/publish.ts`

**Distribution Channels:**
- GitHub Container Registry (ghcr.io)
- NPM Registry (npmjs.org)
- AUR (Arch Linux User Repository)

## Containers Workflow (`containers.yml`)

**Path:** `.github/workflows/containers.yml`

### Purpose
Build and publish pre-built Docker images for CI acceleration.

### Triggers
- Push to `dev` branch (with path filters)
- Manual workflow dispatch

### Path Filters
Only runs when relevant files change:
- `packages/containers/**`
- `.github/workflows/containers.yml`
- `package.json`

### Job Configuration

| Setting | Value |
|---------|-------|
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Registry | ghcr.io/${{ github.repository_owner }} |
| Tag | 24.04 |

### Steps

1. Checkout repository
2. Setup Bun
3. Setup QEMU for multi-arch
4. Setup Docker Buildx
5. Login to GHCR
6. Run `bun ./packages/containers/script/build.ts --push`

### Container Images

| Image | Purpose |
|-------|---------|
| `base` | Ubuntu 24.04 + common tools |
| `bun-node` | Base + Node.js 24 + Bun 1.3.11 |
| `rust` | bun-node + Rust stable |
| `tauri-linux` | rust + Tauri dependencies |
| `publish` | bun-node + Docker + AUR tools |

## Quality Gates

### Gate Definitions

| Gate | Requirement | Blocking |
|------|-------------|----------|
| Typecheck | Zero TypeScript errors | Yes |
| Unit Tests | 100% pass rate | Yes |
| E2E Tests | Critical paths only | PR merge |
| PR Standards | Compliance labels cleared | Merge |
| Code Signing | Valid signatures verified | Release |

### PR Standards

`pr-standards.yml` enforces:
1. **Title format:** `feat:` / `fix:` / `docs:` / `chore:` / `refactor:` / `test:` with optional scope
2. **Issue link:** Required for non-docs/refactor/feat PRs
3. **Template sections:** What, Type, Verification, Checklist, Issue
4. **Compliance:** All checkboxes and content requirements

### Compliance Labels

| Label | Meaning |
|-------|---------|
| `needs:title` | PR title doesn't follow convention |
| `needs:issue` | No linked issue |
| `needs:compliance` | PR description incomplete |

## Caching Strategy

### Cache Layers

| Cache | Key Pattern | Scope |
|-------|-------------|-------|
| Turbo | `turbo-${{ runner.os }}-{{ hashFiles(...) }}` | Per commit |
| Bun deps | `${{ runner.os }}-bun-{{ hashFiles('**/bun.lock') }}` | Per lock file |
| Playwright | `${{ runner.os }}-${{ runner.arch }}-playwright-{{ version }}` | Per version |
| Rust | Swatinem/rust-cache | Per target |
| APT | `${{ runner.os }}-${{ matrix.settings.target }}-apt-{{ hash }}` | Per workflow |

### Cache Invalidation

| Cache Type | Invalidation Trigger |
|------------|---------------------|
| Turbo | Changes to `turbo.json`, any `package.json` |
| Bun | Changes to `**/bun.lock` |
| Playwright | Version change in `package.json` |
| APT | Workflow file hash |

## Related Documentation

- [Infrastructure Overview](./README.md)
- [Container Strategy](./containers.md)
- [Development Guide](./development.md)