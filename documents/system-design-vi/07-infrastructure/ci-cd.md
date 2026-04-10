# Pipeline CI/CD

Tài liệu này cung cấp thông tin chi tiết về các GitHub Actions workflows và pipeline tích hợp/triển khai liên tục cho dự án OpenCode.

## Tổng Quan Workflow

| Workflow File | Trigger | Các Jobs Chính | Thời Gian (est.) |
|--------------|---------|----------|-----------------|
| `test.yml` | Push vào `dev`, PR, thủ công | unit, e2e | 15-20 phút |
| `typecheck.yml` | Push vào `dev`, PR, thủ công | typecheck | 2-5 phút |
| `storybook.yml` | Push vào `dev`, PR, thủ công | build | 5-10 phút |
| `deploy.yml` | Push vào `dev`/`production` | deploy | 5-10 phút |
| `publish.yml` | Push vào `ci`/`dev`/`beta`, thủ công | version, build-cli, build-tauri, build-electron, publish | 30-60 phút |
| `containers.yml` | Push vào `dev`, thủ công | build | 10-15 phút |

## Test Workflow (`test.yml`)

**Đường dẫn:** `.github/workflows/test.yml`

### Mục Đích
Chạy unit tests và end-to-end tests trên nhiều nền tảng (Linux, Windows).

### Triggers
- Push vào branch `dev`
- Pull request
- Manual workflow dispatch

### Concurrency Control
```yaml
group: ${{ case(github.ref == 'refs/heads/dev', 
  format('{0}-{1}', github.workflow, github.run_id), 
  format('{0}-{1}', github.workflow, github.event.pull_request.number || github.ref)) }}
cancel-in-progress: true
```

- Dev branch: Mỗi run là duy nhất (không hủy)
- PRs: Các runs cũ bị hủy khi có commit mới

### Các Jobs

#### Unit Tests (`unit`)

| Cài Đặt | Giá Trị |
|---------|---------| 
| Matrix | Linux (blacksmith-4vcpu-ubuntu-2404), Windows (blacksmith-4vcpu-windows-2025) |
| Timeout | Default |
| Permissions | contents: read, checks: write |

**Các Bước:**
1. Checkout repository
2. Setup Bun (qua custom action)
3. Configure git identity (`bot@opencode.ai`)
4. Cache Turbo build artifacts
5. Run `bun turbo test:ci`
6. Publish JUnit reports
7. Upload test artifacts (7 ngày retention)

**Xử Lý Đặc Biệt:**
- Windows: Vô hiệu hóa experimental file watcher
- Output: `packages/*/.artifacts/unit/junit.xml`

#### E2E Tests (`e2e`)

| Cài Đặt | Giá Trị |
|---------|---------| 
| Matrix | Linux, Windows |
| Timeout | 30 phút |
| Playwright | Chromium only |

**Các Bước:**
1. Checkout repository
2. Setup Bun
3. Read Playwright version từ `packages/app/package.json`
4. Cache Playwright browsers
5. Install Playwright system dependencies (Linux only)
6. Install Playwright browsers (nếu cache miss)
7. Run `bun --cwd packages/app test:e2e:local`
8. Upload Playwright artifacts

**Artifacts:**
- `packages/app/e2e/junit-*.xml`
- `packages/app/e2e/test-results`
- `packages/app/e2e/playwright-report`

## Typecheck Workflow (`typecheck.yml`)

**Đường dẫn:** `.github/workflows/typecheck.yml`

### Mục Đích
Xác thực TypeScript compilation trên toàn bộ monorepo.

### Triggers
- Push vào branch `dev`
- Pull request vào `dev`
- Manual workflow dispatch

### Cấu Hình Job

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Các Bước:**
1. Checkout repository
2. Setup Bun
3. Run `bun typecheck` (thực thi `turbo typecheck`)

## Storybook Workflow (`storybook.yml`)

**Đường dẫn:** `.github/workflows/storybook.yml`

### Mục Đích
Build Storybook documentation cho UI components.

### Triggers
- Push vào branch `dev`
- Pull request vào `dev`
- Manual workflow dispatch

### Path Filters
Chỉ chạy khi các file liên quan thay đổi:
- `.github/workflows/storybook.yml`
- `package.json`
- `bun.lock`
- `packages/storybook/**`
- `packages/ui/**`

### Cấu Hình Job

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Các Bước:**
1. Checkout repository
2. Setup Bun
3. Run `bun --cwd packages/storybook build`

## Deploy Workflow (`deploy.yml`)

**Đường dẫn:** `.github/workflows/deploy.yml`

### Mục Đích
Triển khai hạ tầng lên Cloudflare Workers sử dụng SST.

### Triggers
- Push vào branch `dev` hoặc `production`
- Manual workflow dispatch

### Các Stage Triển Khai

| Stage | Môi Trường | Secrets |
|-------|-------------|---------| 
| `dev` | Phát triển | STRIPE_SECRET_KEY_DEV |
| `production` | Production | STRIPE_SECRET_KEY_PROD |

### Cấu Hình Job

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | ubuntu-latest |
| Concurrency | Per-branch |

**Các Bước:**
1. Checkout repository
2. Setup Bun
3. Setup Node.js 24
4. Fix Pulumi version conflict (workaround cho SST/Pulumi SDK mismatch)
5. Run `bun sst deploy --stage=${{ github.ref_name }}`

**Secrets Bắt Buộc:**
- `CLOUDFLARE_API_TOKEN`
- `PLANETSCALE_SERVICE_TOKEN_NAME`
- `PLANETSCALE_SERVICE_TOKEN`
- `STRIPE_SECRET_KEY_PROD` / `STRIPE_SECRET_KEY_DEV`

## Publish Workflow (`publish.yml`)

**Đường dẫn:** `.github/workflows/publish.yml`

### Mục Đích
Quy trình phát hành toàn diện bao gồm build và publish:
- OpenCode CLI (3 nền tảng)
- Ứng dụng Tauri desktop (6 targets)
- Ứng dụng Electron desktop (6 targets)
- NPM packages
- AUR packages

### Triggers
- Push vào branch `ci`, `dev`, `beta`, hoặc `snapshot-*`
- Manual workflow dispatch với inputs:
  - `bump`: major | minor | patch (tùy chọn)
  - `version`: Override version string (tùy chọn)

### Permissions
```yaml
permissions:
  id-token: write
  contents: write
  packages: write
```

### Các Jobs

#### Version (`version`)

**Điều Kiện:** Chỉ chạy cho repository `anomalyco/opencode`

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |

**Các Bước:**
1. Checkout với full history
2. Setup Bun
3. Setup git committer (GitHub App authentication)
4. Install OpenCode (nếu bumping)
5. Run `./script/version.ts`

**Environment Variables:**
- `GH_TOKEN`: GitHub App token
- `OPENCODE_BUMP`: Loại version bump
- `OPENCODE_VERSION`: Version override
- `OPENCODE_API_KEY`: OpenCode API access
- `GH_REPO`: Target repository (hỗ trợ `opencode-beta`)

**Outputs:**
- `version`: Calculated version string
- `release`: GitHub release ID
- `tag`: Tag name
- `repo`: Target repository

#### Build CLI (`build-cli`)

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Condition | Chỉ cho `anomalyco/opencode` |

**Các Bước:**
1. Checkout với fetch-tags
2. Setup Bun
3. Setup git committer
4. Run `./packages/opencode/script/build.ts`

**Environment:**
- `OPENCODE_VERSION`: Version từ version job
- `OPENCODE_RELEASE`: Release ID từ version job
- `GH_REPO`: Target repo
- `GH_TOKEN`: GitHub App token

**Artifacts:**
- `opencode-cli`: Linux/macOS binaries
- `opencode-cli-windows`: Windows binaries (unsigned)

#### Sign CLI Windows (`sign-cli-windows`)

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-windows-2025 |
| Condition | Không phải beta branch |

**Các Bước:**
1. Download Windows CLI artifact
2. Setup git committer
3. Azure login (Trusted Signing)
4. Sign executables sử dụng Azure Artifact Signing
5. Verify Authenticode signatures
6. Repack ZIP archives
7. Upload signed assets lên GitHub release

**Azure Configuration:**
```yaml
AZURE_TRUSTED_SIGNING_ACCOUNT_NAME: ${{ secrets.AZURE_TRUSTED_SIGNING_ACCOUNT_NAME }}
AZURE_TRUSTED_SIGNING_CERTIFICATE_PROFILE: ${{ secrets.AZURE_TRUSTED_SIGNING_CERTIFICATE_PROFILE }}
AZURE_TRUSTED_SIGNING_ENDPOINT: ${{ secrets.AZURE_TRUSTED_SIGNING_ENDPOINT }}
```

**Các Files Được Sign:**
- `opencode-windows-arm64/bin/opencode.exe`
- `opencode-windows-x64/bin/opencode.exe`
- `opencode-windows-x64-baseline/bin/opencode.exe`

#### Build Tauri (`build-tauri`)

Multi-platform Tauri desktop application build.

| Nền Tảng | Runner | Target |
|----------|--------|--------| 
| macOS | macos-latest | x86_64-apple-darwin, aarch64-apple-darwin |
| Windows ARM64 | windows-2025 | aarch64-pc-windows-msvc |
| Windows x64 | blacksmith-4vcpu-windows-2025 | x86_64-pc-windows-msvc |
| Linux x64 | blacksmith-4vcpu-ubuntu-2404 | x86_64-unknown-linux-gnu |
| Linux ARM64 | blacksmith-8vcpu-ubuntu-2404-arm | aarch64-unknown-linux-gnu |

**Cấu Hình Đặc Biệt:**
- macOS: Import code signing certificates, setup Apple API key
- Windows: Azure login cho Trusted Signing
- Linux: Install Tauri dependencies (webkit2gtk, librsvg, v.v.)

**Build Configurations:**
- Beta: `src-tauri/tauri.beta.conf.json`
- Production: `src-tauri/tauri.prod.conf.json`

**Artifact Name Pattern:** `opencode-desktop-[platform]-[arch][ext]`

#### Build Electron (`build-electron`)

Alternative desktop build sử dụng Electron.

| Nền Tảng | Runner | Flags |
|----------|--------|-------| 
| macOS x64 | macos-latest | `--mac --x64` |
| macOS ARM64 | macos-latest | `--mac --arm64` |
| Windows ARM64 | windows-2025 | `--win --arm64` |
| Windows x64 | blacksmith-4vcpu-windows-2025 | `--win` |
| Linux x64 | blacksmith-4vcpu-ubuntu-2404 | `--linux` |
| Linux ARM64 | blacksmith-4vcpu-ubuntu-2404 | `--linux` |

**Các Bước:**
1. Import Apple certificates (macOS)
2. Setup Apple API key
3. Setup Bun và Node.js 24
4. Install Linux dependencies (rpm cho packaging)
5. Setup git committer
6. Prepare (download CLI artifact)
7. Build: `npx electron-builder`
8. Verify Windows signatures
9. Upload artifacts

#### Publish (`publish`)

Final distribution tới nhiều channels.

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Condition | Luôn chạy nếu các jobs trước thành công |

**Các Bước:**
1. Checkout repository
2. Setup Bun
3. Login to GitHub Container Registry
4. Setup QEMU (cho multi-arch)
5. Setup Docker Buildx
6. Setup Node.js 24
7. Setup git committer
8. Download tất cả artifacts
9. Setup SSH cho AUR
10. Run `./script/publish.ts`

**Distribution Channels:**
- GitHub Container Registry (ghcr.io)
- NPM Registry (npmjs.org)
- AUR (Arch Linux User Repository)

## Containers Workflow (`containers.yml`)

**Đường dẫn:** `.github/workflows/containers.yml`

### Mục Đích
Build và publish các Docker images được build sẵn cho CI acceleration.

### Triggers
- Push vào branch `dev` (với path filters)
- Manual workflow dispatch

### Path Filters
Chỉ chạy khi các file liên quan thay đổi:
- `packages/containers/**`
- `.github/workflows/containers.yml`
- `package.json`

### Cấu Hình Job

| Cài Đặt | Giá Trị |
|---------|---------| 
| Runner | blacksmith-4vcpu-ubuntu-2404 |
| Registry | ghcr.io/${{ github.repository_owner }} |
| Tag | 24.04 |

### Các Bước

1. Checkout repository
2. Setup Bun
3. Setup QEMU cho multi-arch
4. Setup Docker Buildx
5. Login to GHCR
6. Run `bun ./packages/containers/script/build.ts --push`

### Container Images

| Image | Mục Đích |
|-------|---------| 
| `base` | Ubuntu 24.04 + common tools |
| `bun-node` | Base + Node.js 24 + Bun 1.3.11 |
| `rust` | bun-node + Rust stable |
| `tauri-linux` | rust + Tauri dependencies |
| `publish` | bun-node + Docker + AUR tools |

## Các Quality Gates

### Định Nghĩa Gates

| Gate | Yêu Cầu | Blocking |
|------|-------------|----------| 
| Typecheck | Zero TypeScript errors | Có |
| Unit Tests | 100% pass rate | Có |
| E2E Tests | Critical paths only | PR merge |
| PR Standards | Compliance labels cleared | Merge |
| Code Signing | Valid signatures verified | Release |

### Tiêu Chuẩn PR

`pr-standards.yml` thực thi:
1. **Title format:** `feat:` / `fix:` / `docs:` / `chore:` / `refactor:` / `test:` với optional scope
2. **Issue link:** Bắt buộc cho non-docs/refactor/feat PRs
3. **Template sections:** What, Type, Verification, Checklist, Issue
4. **Compliance:** Tất cả checkboxes và content requirements

### Các Nhãn Compliance

| Nhãn | Ý Nghĩa |
|-------|---------| 
| `needs:title` | PR title không tuân theo convention |
| `needs:issue` | Không có linked issue |
| `needs:compliance` | PR description không đầy đủ |

## Chiến Lược Caching

### Các Layers Cache

| Cache | Key Pattern | Scope |
|-------|-------------|-------| 
| Turbo | `turbo-${{ runner.os }}-{{ hashFiles(...) }}` | Per commit |
| Bun deps | `${{ runner.os }}-bun-{{ hashFiles('**/bun.lock') }}` | Per lock file |
| Playwright | `${{ runner.os }}-${{ runner.arch }}-playwright-{{ version }}` | Per version |
| Rust | Swatinem/rust-cache | Per target |
| APT | `${{ runner.os }}-${{ matrix.settings.target }}-apt-{{ hash }}` | Per workflow |

### Cache Invalidation

| Loại Cache | Trigger Invalidation |
|------------|---------------------| 
| Turbo | Thay đổi `turbo.json`, bất kỳ `package.json` |
| Bun | Thay đổi `**/bun.lock` |
| Playwright | Thay đổi version trong `package.json` |
| APT | Workflow file hash |

## Tài Liệu Liên Quan

- [Tổng Quan Hạ Tầng](./README.md)
- [Chiến Lược Container](./containers.md)
- [Hướng Dẫn Phát Triển](./development.md)
