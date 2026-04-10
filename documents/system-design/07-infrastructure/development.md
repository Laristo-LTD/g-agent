# Development Guide

This document provides comprehensive instructions for setting up a local development environment, understanding the project structure, and following the contribution workflow.

## Prerequisites

### Required Tools

| Tool | Version | Purpose | Install |
|------|---------|---------|---------|
| Bun | 1.3.11 | Package manager and runtime | [bun.sh](https://bun.sh) |
| Node.js | 24+ | JavaScript runtime (for some tooling) | Bundled with Bun |
| Git | 2.40+ | Version control | System package |
| Rust | stable | Desktop app compilation | [rustup.rs](https://rustup.rs) |

### Optional Tools

| Tool | Purpose | Install |
|------|---------|---------|
| Docker | Container builds | [docker.com](https://docker.com) |
| Drizzle Kit | Database migrations | `bun add drizzle-kit` |
| Playwright | E2E testing | `bunx playwright install` |

## Initial Setup

### 1. Clone Repository

```bash
git clone https://github.com/anomalyco/opencode.git
cd opencode
```

### 2. Install Dependencies

```bash
bun install
```

This installs all workspace dependencies using Bun's fast installation.

### 3. Setup Git Hooks

```bash
bun run prepare
```

This installs Husky git hooks for pre-commit checks.

## Project Structure

```
opencode/
├── packages/
│   ├── opencode/           # Main CLI application
│   ├── app/                # Web application
│   ├── console/            # Backend services
│   │   ├── app/            # Console web UI
│   │   └── core/           # API and business logic
│   ├── desktop/            # Tauri desktop app
│   ├── desktop-electron/   # Electron desktop app
│   ├── ui/                 # Shared UI components
│   ├── storybook/          # Component documentation
│   └── containers/         # Docker image definitions
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   └── actions/            # Reusable actions
├── script/                 # Build and deployment scripts
└── documents/              # Documentation
```

## Running Development Servers

### OpenCode CLI

```bash
# Standard development
bun run dev

# With browser environment
bun run --cwd packages/opencode --conditions=browser src/index.ts
```

### Web Application

```bash
bun run dev:web
```

Runs the web app at `http://localhost:3000`.

### Console Backend

```bash
bun run dev:console
```

> **Note:** This command increases file descriptor limit (`ulimit -n 10240`) to handle concurrent connections.

### Desktop Application

```bash
bun run dev:desktop
```

Uses Tauri to run the desktop application with hot-reload.

### Storybook

```bash
bun run dev:storybook
```

Runs Storybook for UI component development and documentation.

## Package-Specific Development

### packages/opencode

The main CLI application.

```bash
# Type checking
bun --cwd packages/opencode typecheck

# Running tests
bun --cwd packages/opencode test

# Build CLI binaries
bun --cwd packages/opencode build

# Database operations
bun --cwd packages/opencode db
```

**Key Files:**
- `src/index.ts` - Entry point
- `src/storage/` - Database implementations
- `src/pty/` - Terminal emulation

### packages/app

Web application built with SolidStart.

```bash
# Development server
bun --cwd packages/app dev

# E2E tests
bun --cwd packages/app test:e2e:local

# Build for production
bun --cwd packages/app build
```

**Key Files:**
- `app/` - SolidStart application
- `e2e/` - Playwright tests
- `src/` - Source components

### packages/console

Backend services for the web console.

```bash
# Development server
bun --cwd packages/console/app dev

# Database reset
bun --cwd packages/console/core script/reset-db.ts

# Credit workspace
bun --cwd packages/console/core script/credit-workspace.ts
```

**Scripts Location:** `packages/console/core/script/`

## Database Setup

### Local Database

The project uses PlanetScale (MySQL) with Drizzle ORM.

### Configuration

Create environment files:

```bash
# packages/opencode/.env
DATABASE_URL="mysql://user:password@host:3306/opencode"

# packages/console/core/.env
DATABASE_URL="mysql://user:password@host:3306/opencode"
```

See `.env.example` files in respective packages for required variables.

### Migrations

```bash
# Generate migration from schema changes
bun drizzle-kit generate

# Push schema to database (development)
bun drizzle-kit push

# Open migration studio (GUI)
bun drizzle-kit studio

# Check migration status
bun --cwd packages/opencode script/check-migrations.ts
```

### Schema Files

Migration schemas are defined in package-specific directories. Pattern:
```
packages/<package>/drizzle/*.sql
```

## Testing

### Unit Tests

```bash
# Run all unit tests
bun turbo test

# Run specific package tests
bun --cwd packages/opencode test

# CI mode with JUnit output
bun turbo test:ci
```

Test results are output to `.artifacts/unit/junit.xml` in CI.

### E2E Tests

```bash
# Install Playwright browsers
bunx playwright install chromium

# Run E2E tests locally
bun --cwd packages/app test:e2e:local

# With JUnit output for CI
PLAYWRIGHT_JUNIT_OUTPUT=e2e/junit.xml bun --cwd packages/app test:e2e:local
```

### Test Configuration

| Setting | Value |
|---------|-------|
| Browser | Chromium |
| Timeout | 30 minutes |
| Artifacts | test-results/, playwright-report/ |

## Code Style and Linting

### Prettier Configuration

The project uses Prettier for code formatting.

**Configuration (package.json):**
```json
{
  "prettier": {
    "semi": false,
    "printWidth": 120
  }
}
```

### Running Linters

```bash
# Format all code
bun run --prettier --write src/**/*.ts

# Type checking
bun typecheck
```

### Git Hooks

Husky is configured to run pre-commit checks. To bypass (not recommended):

```bash
git commit --no-verify -m "message"
```

## Building

### Turbo Build

```bash
# Build all packages
bun turbo build

# Build specific package
bun --cwd packages/opencode build
```

### Build Outputs

| Package | Output Location |
|---------|-----------------|
| opencode | `packages/opencode/dist/` |
| app | `packages/app/.output/` |
| desktop | `packages/desktop/src-tauri/target/` |
| desktop-electron | `packages/desktop-electron/dist/` |

### Platform-Specific Builds

**CLI (packages/opencode):**
```bash
bun packages/opencode/script/build.ts
```

Output platforms:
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

## Container Development

### Building CI Containers

```bash
# Build locally
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts

# Build all architectures
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts --push
```

### Runtime Container

```bash
# Build runtime image
docker build -f packages/opencode/Dockerfile -t opencode:latest .

# Run container
docker run -it opencode:latest --version
```

## Deployment

### SST Deployment

Deploy infrastructure to Cloudflare Workers:

```bash
# Deploy to dev
bun sst deploy --stage=dev

# Deploy to production
bun sst deploy --stage=production
```

### Environment Variables

Required secrets for deployment (set in GitHub Actions or locally):
- `CLOUDFLARE_API_TOKEN`
- `PLANETSCALE_SERVICE_TOKEN_NAME`
- `PLANETSCALE_SERVICE_TOKEN`
- `STRIPE_SECRET_KEY_PROD` / `STRIPE_SECRET_KEY_DEV`

## Contribution Workflow

### 1. Create Feature Branch

```bash
git checkout dev
git pull origin dev
git checkout -b feat/my-feature
```

### 2. Make Changes

Follow commit conventions:
```
feat:<scope>: description
fix:<scope>: description
docs:<scope>: description
chore:<scope>: description
refactor:<scope>: description
test:<scope>: description
```

### 3. Run Checks

```bash
# Type check
bun typecheck

# Unit tests
bun turbo test

# E2E tests (if applicable)
bun --cwd packages/app test:e2e:local
```

### 4. Commit and Push

```bash
git add .
git commit -m "feat(opencode): add new feature"
git push origin feat/my-feature
```

### 5. Create Pull Request

1. Open PR against `dev` branch
2. Use PR template (auto-populated)
3. Ensure:
   - Title follows convention
   - Linked issue (unless docs/refactor/feat)
   - All template sections completed
   - Checklist items checked

### PR Standards

See `.github/workflows/pr-standards.yml` for automated checks:

| Requirement | Description |
|-------------|-------------|
| Title format | `type(scope): description` |
| Issue link | Closes/fixes issue reference |
| Template | All sections filled |
| Checklists | At least 2 items checked |

## Troubleshooting

### Common Issues

**Bun installation fails:**
```bash
curl -fsSL https://bun.sh/install | bash
```

**Native module compilation fails:**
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

### Development Tips

1. **Use file watchers:** Tauri provides hot-reload for desktop development
2. **Cache dependencies:** Bun's caching speeds up subsequent installs
3. **Parallel development:** Work on multiple packages simultaneously
4. **Use Storybook:** Develop UI components in isolation

## Related Documentation

- [Infrastructure Overview](./README.md)
- [CI/CD Pipeline](./ci-cd.md)
- [Container Strategy](./containers.md)