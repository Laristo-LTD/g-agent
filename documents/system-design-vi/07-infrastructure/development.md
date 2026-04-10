# Hướng Dẫn Phát Triển

Tài liệu này cung cấp hướng dẫn toàn diện để thiết lập môi trường phát triển cục bộ, hiểu cấu trúc dự án và tuân theo workflow đóng góp.

## Điều Kiện Tiên Quyết

### Các Công Cụ Bắt Buộc

| Công Cụ | Phiên Bản | Mục Đích | Cài Đặt |
|---------|---------|---------|---------|
| Bun | 1.3.11 | Package manager và runtime | [bun.sh](https://bun.sh) |
| Node.js | 24+ | JavaScript runtime (cho một số tooling) | Bundled với Bun |
| Git | 2.40+ | Version control | System package |
| Rust | stable | Compile ứng dụng desktop | [rustup.rs](https://rustup.rs) |

### Các Công Cụ Tùy Chọn

| Công Cụ | Mục Đích | Cài Đặt |
|---------|---------|---------|
| Docker | Container builds | [docker.com](https://docker.com) |
| Drizzle Kit | Database migrations | `bun add drizzle-kit` |
| Playwright | E2E testing | `bunx playwright install` |

## Thiết Lập Ban Đầu

### 1. Clone Repository

```bash
git clone https://github.com/anomalyco/opencode.git
cd opencode
```

### 2. Cài Đặt Dependencies

```bash
bun install
```

Lệnh này cài đặt tất cả workspace dependencies sử dụng cài đặt nhanh của Bun.

### 3. Thiết Lập Git Hooks

```bash
bun run prepare
```

Lệnh này cài đặt Husky git hooks cho pre-commit checks.

## Cấu Trúc Dự Án

```
opencode/
├── packages/
│   ├── opencode/           # Ứng dụng CLI chính
│   ├── app/                # Ứng dụng web
│   ├── console/            # Backend services
│   │   ├── app/            # Console web UI
│   │   └── core/           # API và business logic
│   ├── desktop/            # Ứng dụng Tauri desktop
│   ├── desktop-electron/   # Ứng dụng Electron desktop
│   ├── ui/                 # UI components dùng chung
│   ├── storybook/          # Component documentation
│   └── containers/         # Docker image definitions
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   └── actions/           # Các actions có thể tái sử dụng
├── script/                 # Build và deployment scripts
└── documents/              # Tài liệu
```

## Chạy Các Server Phát Triển

### OpenCode CLI

```bash
# Phát triển tiêu chuẩn
bun run dev

# Với môi trường browser
bun run --cwd packages/opencode --conditions=browser src/index.ts
```

### Ứng Dụng Web

```bash
bun run dev:web
```

Chạy ứng dụng web tại `http://localhost:3000`.

### Console Backend

```bash
bun run dev:console
```

> **Lưu ý:** Lệnh này tăng giới hạn file descriptor (`ulimit -n 10240`) để xử lý các kết nối đồng thời.

### Ứng Dụng Desktop

```bash
bun run dev:desktop
```

Sử dụng Tauri để chạy ứng dụng desktop với hot-reload.

### Storybook

```bash
bun run dev:storybook
```

Chạy Storybook để phát triển và tài liệu hóa UI components.

## Phát Triển Theo Package

### packages/opencode

Ứng dụng CLI chính.

```bash
# Kiểm tra kiểu
bun --cwd packages/opencode typecheck

# Chạy tests
bun --cwd packages/opencode test

# Build CLI binaries
bun --cwd packages/opencode build

# Các thao tác database
bun --cwd packages/opencode db
```

**Các File Quan Trọng:**
- `src/index.ts` - Entry point
- `src/storage/` - Các implementation database
- `src/pty/` - Terminal emulation

### packages/app

Ứng dụng web được xây dựng với SolidStart.

```bash
# Development server
bun --cwd packages/app dev

# E2E tests
bun --cwd packages/app test:e2e:local

# Build cho production
bun --cwd packages/app build
```

**Các File Quan Trọng:**
- `app/` - Ứng dụng SolidStart
- `e2e/` - Playwright tests
- `src/` - Source components

### packages/console

Backend services cho web console.

```bash
# Development server
bun --cwd packages/console/app dev

# Reset database
bun --cwd packages/console/core script/reset-db.ts

# Cấp credit cho workspace
bun --cwd packages/console/core script/credit-workspace.ts
```

**Vị Trí Scripts:** `packages/console/core/script/`

## Thiết Lập Database

### Database Cục Bộ

Dự án sử dụng PlanetScale (MySQL) với Drizzle ORM.

### Cấu Hình

Tạo các file môi trường:

```bash
# packages/opencode/.env
DATABASE_URL="mysql://user:password@host:3306/opencode"

# packages/console/core/.env
DATABASE_URL="mysql://user:password@host:3306/opencode"
```

Xem các file `.env.example` trong các package tương ứng cho các biến bắt buộc.

### Migrations

```bash
# Tạo migration từ thay đổi schema
bun drizzle-kit generate

# Push schema lên database (phát triển)
bun drizzle-kit push

# Mở migration studio (GUI)
bun drizzle-kit studio

# Kiểm tra trạng thái migration
bun --cwd packages/opencode script/check-migrations.ts
```

### Các File Schema

Schema migration được định nghĩa trong các thư mục package-specific. Pattern:
```
packages/<package>/drizzle/*.sql
```

## Testing

### Unit Tests

```bash
# Chạy tất cả unit tests
bun turbo test

# Chạy tests của package cụ thể
bun --cwd packages/opencode test

# Chế độ CI với output JUnit
bun turbo test:ci
```

Kết quả test được xuất ra `.artifacts/unit/junit.xml` trong CI.

### E2E Tests

```bash
# Cài đặt Playwright browsers
bunx playwright install chromium

# Chạy E2E tests cục bộ
bun --cwd packages/app test:e2e:local

# Với output JUnit cho CI
PLAYWRIGHT_JUNIT_OUTPUT=e2e/junit.xml bun --cwd packages/app test:e2e:local
```

### Cấu Hình Test

| Cài Đặt | Giá Trị |
|---------|---------|
| Browser | Chromium |
| Timeout | 30 phút |
| Artifacts | test-results/, playwright-report/ |

## Phong Cách Code và Linting

### Cấu Hình Prettier

Dự án sử dụng Prettier để format code.

**Cấu Hình (package.json):**
```json
{
  "prettier": {
    "semi": false,
    "printWidth": 120
  }
}
```

### Chạy Linters

```bash
# Format tất cả code
bun run --prettier --write src/**/*.ts

# Kiểm tra kiểu
bun typecheck
```

### Git Hooks

Husky được cấu hình để chạy pre-commit checks. Để bypass (không khuyến khích):

```bash
git commit --no-verify -m "message"
```

## Building

### Turbo Build

```bash
# Build tất cả packages
bun turbo build

# Build package cụ thể
bun --cwd packages/opencode build
```

### Các Build Outputs

| Package | Vị Trí Output |
|---------|-----------------|
| opencode | `packages/opencode/dist/` |
| app | `packages/app/.output/` |
| desktop | `packages/desktop/src-tauri/target/` |
| desktop-electron | `packages/desktop-electron/dist/` |

### Build Theo Nền Tảng

**CLI (packages/opencode):**
```bash
bun packages/opencode/script/build.ts
```

Các nền tảng output:
- `opencode-darwin-x64`
- `opencode-darwin-arm64`
- `opencode-linux-x64`
- `opencode-linux-arm64`
- `opencode-windows-x64`
- `opencode-windows-arm64`

**Desktop (Tauri):**
```bash
bun --cwd packages/desktop script/prepare.ts
cargo tauri build
```

**Desktop (Electron):**
```bash
bun --cwd packages/desktop-electron build
npx electron-builder --mac --win --linux
```

## Phát Triển Container

### Build CI Containers

```bash
# Build cục bộ
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts

# Build tất cả architectures
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts --push
```

### Runtime Container

```bash
# Build runtime image
docker build -f packages/opencode/Dockerfile -t opencode:latest .

# Chạy container
docker run -it opencode:latest --version
```

## Triển Khai

### SST Deployment

Triển khai hạ tầng lên Cloudflare Workers:

```bash
# Triển khai lên dev
bun sst deploy --stage=dev

# Triển khai lên production
bun sst deploy --stage=production
```

### Các Biến Môi Trường

Các secrets bắt buộc cho triển khai (set trong GitHub Actions hoặc cục bộ):
- `CLOUDFLARE_API_TOKEN`
- `PLANETSCALE_SERVICE_TOKEN_NAME`
- `PLANETSCALE_SERVICE_TOKEN`
- `STRIPE_SECRET_KEY_PROD` / `STRIPE_SECRET_KEY_DEV`

## Workflow Đóng Góp

### 1. Tạo Feature Branch

```bash
git checkout dev
git pull origin dev
git checkout -b feat/my-feature
```

### 2. Thực Hiện Thay Đổi

Tuân theo commit conventions:
```
feat:<scope>: description
fix:<scope>: description
docs:<scope>: description
chore:<scope>: description
refactor:<scope>: description
test:<scope>: description
```

### 3. Chạy Checks

```bash
# Kiểm tra kiểu
bun typecheck

# Unit tests
bun turbo test

# E2E tests (nếu áp dụng)
bun --cwd packages/app test:e2e:local
```

### 4. Commit và Push

```bash
git add .
git commit -m "feat(opencode): add new feature"
git push origin feat/my-feature
```

### 5. Tạo Pull Request

1. Mở PR vào branch `dev`
2. Sử dụng PR template (tự động điền)
3. Đảm bảo:
   - Title tuân theo convention
   - Issue được liên kết (trừ docs/refactor/feat)
   - Tất cả các section của template được điền
   - Checklist items được check

### Tiêu Chuẩn PR

Xem `.github/workflows/pr-standards.yml` cho các checks tự động:

| Yêu Cầu | Mô Tả |
|-------------|-------------|
| Title format | `type(scope): description` |
| Issue link | Tham chiếu Closes/fixes issue |
| Template | Tất cả các section được điền |
| Checklists | Ít nhất 2 items được check |

## Xử Lý Sự Cố

### Các Vấn Đề Thường Gặp

**Cài đặt Bun thất bại:**
```bash
curl -fsSL https://bun.sh/install | bash
```

**Native module compilation thất bại:**
```bash
bun run postinstall
bun --cwd packages/opencode fix-node-pty
```

**Playwright tests timeout:**
```bash
PLAYWRIGHT_BROWSERS_PATH=~/.playwright-browsers bunx playwright install chromium
```

**Turbo cache corruption:**
```bash
rm -rf node_modules/.cache/turbo
bun turbo build
```

### Các Mẹo Phát Triển

1. **Sử dụng file watchers:** Tauri cung cấp hot-reload cho phát triển desktop
2. **Cache dependencies:** Caching của Bun tăng tốc cài đặt tiếp theo
3. **Phát triển song song:** Làm việc trên nhiều packages cùng lúc
4. **Sử dụng Storybook:** Phát triển UI components trong môi trường cô lập

## Tài Liệu Liên Quan

- [Tổng Quan Hạ Tầng](./README.md)
- [Pipeline CI/CD](./ci-cd.md)
- [Chiến Lược Container](./containers.md)
