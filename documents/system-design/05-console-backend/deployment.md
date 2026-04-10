# Deployment Architecture

## Overview

This document describes the deployment architecture for the OpenCode Console & Backend system, covering both standard (SST/AWS) and enterprise (Cloudflare Workers) deployment models.

---

## Table of Contents

1. [Deployment Overview](#1-deployment-overview)
2. [Console Deployment (SST)](#2-console-deployment-sst)
3. [Enterprise Deployment (Nitro)](#3-enterprise-deployment-nitro)
4. [Environment Configuration](#4-environment-configuration)
5. [Database Migration](#5-database-migration)
6. [Scaling Considerations](#6-scaling-considerations)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Monitoring and Observability](#8-monitoring-and-observability)

---

## 1. Deployment Overview

### 1.1 Deployment Targets

| Environment | Framework | Platform | Purpose |
|-------------|-----------|----------|---------|
| Dev | SST | AWS | Development and testing |
| Production | SST | AWS | Standard production deployment |
| Enterprise | Nitro | Cloudflare Workers | Edge deployment for enterprise |

### 1.2 Architecture Diagram

```
┌──────────────────────────��──────────────────────────────────────────────────┐
│                              AWS ENVIRONMENT                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         SST Application                             │   │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│   │  │   Console    │  │   Zen API     │  │   Functions  │              │   │
│   │  │  (SolidStart)│  │  (OpenAI)     │  │   (Hono)      │              │   │
│   │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │   │
│   │         │                 │                 │                      │   │
│   │         └────────────┬────┴─────────────────┘                      │   │
│   │                      │                                               │   │
│   │              ┌──────┴──────┐                                        │   │
│   │              │   Aurora     │                                        │   │
│   │              │ (PlanetScale)│                                        │   │
│   │              └─────────────┘                                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                          CLOUDFLARE ENVIRONMENT                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    Cloudflare Workers                                │   │
│   │  ┌──────────────────────────────────────────────────────────────┐  │   │
│   │  │                    Enterprise App (Nitro)                     │  │   │
│   │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │  │   │
│   │  │  │   Console    │  │   Share API  │  │   Storage    │       │  │   │
│   │  │  │  (SolidStart)│  │   (Hono)     │  │   (R2/KV)    │       │  │   │
│   │  │  └──────────────┘  └──────────────┘  └──────────────┘       │  │   │
│   │  └──────────────────────────────────────────────────────────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Console Deployment (SST)

### 2.1 Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Framework | SST | Latest |
| Runtime | Node.js | >=22 |
| Frontend | SolidStart | Latest |
| Server | Nitro | 3.0.1-alpha.1 |
| Build Tool | Vite | Latest |

### 2.2 Build Process

**Development Build:**
```bash
bun run dev
# Starts Vite dev server with HMR
```

**Production Build:**
```bash
bun run build
# 1. Generate sitemap
# 2. Vite build
# 3. Generate config.json and tui.json schemas
```

**Build Scripts (`packages/console/app/package.json`):**
```json
{
  "scripts": {
    "dev": "vite dev --host 0.0.0.0",
    "dev:remote": "VITE_AUTH_URL=https://auth.dev.opencode.ai VITE_STRIPE_PUBLISHABLE_KEY=pk_test_... bun sst shell --stage=dev bun dev",
    "build": "bun ./script/generate-sitemap.ts && vite build && bun ../../opencode/script/schema.ts ./.output/public/config.json ./.output/public/tui.json",
    "start": "vite start"
  }
}
```

### 2.3 SST Configuration

The console uses SST for AWS deployment. Key configuration includes:

- **Api**: HTTP API gateway for the frontend
- **WebSite**: Static website hosting
- **Function**: Lambda functions for API routes

### 2.4 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_AUTH_URL` | OpenAuth server URL | `https://auth.dev.opencode.ai` |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | `pk_test_...` |
| `SST_STAGE` | Deployment stage | `dev`, `production` |

### 2.5 Deployment Commands

```bash
# Development environment
bun run shell-dev      # Open SST shell for dev
bun run db-dev         # Run migrations on dev DB

# Production environment
bun run shell-prod     # Open SST shell for production
bun run db-prod        # Run migrations on production DB

# Common commands
sst shell --stage=dev           # SSH to dev environment
sst shell --stage=production    # SSH to production environment
```

---

## 3. Enterprise Deployment (Nitro)

### 3.1 Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Framework | Nitro | 3.0.1-alpha.1 |
| Runtime | Cloudflare Workers | Latest |
| Frontend | SolidStart | Latest |
| Build Tool | Vite | Latest |
| Storage | Cloudflare R2 / AWS S3 | - |

### 3.2 Build Process

**Standard Build:**
```bash
bun run build
# Generates worker bundle for Cloudflare Workers
```

**Cloudflare Build:**
```bash
OPENCODE_DEPLOYMENT_TARGET=cloudflare bun run build:cloudflare
# Creates optimized bundle for edge deployment
```

### 3.3 Directory Structure

```
packages/enterprise/
├── src/
│   ├── routes/
│   │   ├── api/[...path].ts    # API routes (Hono)
│   │   ├── index.tsx           # Home page
│   │   ├── share.tsx           # Share page
│   │   └── share/[shareID].tsx # Individual share view
│   ├── core/
│   │   ├── share.ts            # Share business logic
│   │   └── storage.ts          # S3/R2 storage adapter
│   ├── app.tsx                 # SolidStart app entry
│   ├── entry-client.tsx        # Client entry
│   └── entry-server.tsx        # Server entry
├── public/                    # Static assets
├── vite.config.ts             # Vite configuration
├── sst.config.ts             # SST configuration
└── package.json
```

### 3.4 Storage Adapter Configuration

The enterprise deployment supports multiple storage backends:

**Cloudflare R2:**
```bash
OPENCODE_STORAGE_ADAPTER=r2
OPENCODE_STORAGE_ACCOUNT_ID=<account-id>
OPENCODE_STORAGE_ACCESS_KEY_ID=<access-key>
OPENCODE_STORAGE_SECRET_ACCESS_KEY=<secret-key>
OPENCODE_STORAGE_BUCKET=<bucket-name>
```

**AWS S3:**
```bash
OPENCODE_STORAGE_ADAPTER=s3
OPENCODE_STORAGE_REGION=us-east-1
OPENCODE_STORAGE_ACCESS_KEY_ID=<access-key>
OPENCODE_STORAGE_SECRET_ACCESS_KEY=<secret-key>
OPENCODE_STORAGE_BUCKET=<bucket-name>
```

### 3.5 Deployment Commands

```bash
# Development
bun run dev                    # Local dev server

# Production (SST on AWS)
bun run build                  # Build for AWS
bun run start                  # Start production server

# Production (Cloudflare Workers)
bun run build:cloudflare       # Build for Cloudflare
```

### 3.6 Cloudflare-Specific Features

#### Vite Configuration
```typescript
// vite.config.ts
import cloudflare from "@cloudflare/vite-plugin"

export default defineConfig({
  plugins: [cloudflare()],
  // ... other config
})
```

#### Worker Types
```typescript
// src/custom-elements.d.ts
declare module "cloudflare:workers" {
  // Durable Object bindings
}
```

---

## 4. Environment Configuration

### 4.1 Environment Variables

#### Console App
| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_AUTH_URL` | Yes | OpenAuth server URL |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Yes | Stripe publishable key |
| `NODE_ENV` | Yes | `development`, `production`, `test` |

#### Core
| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PlanetScale connection URL |
| `STRIPE_SECRET_KEY` | Yes | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Yes | Stripe webhook signature secret |

#### Enterprise
| Variable | Required | Description |
|----------|----------|-------------|
| `OPENCODE_STORAGE_ADAPTER` | Yes | `s3` or `r2` |
| `OPENCODE_STORAGE_BUCKET` | Yes | Storage bucket name |
| `OPENCODE_STORAGE_ACCESS_KEY_ID` | Yes | Storage access key |
| `OPENCODE_STORAGE_SECRET_ACCESS_KEY` | Yes | Storage secret key |
| `OPENCODE_STORAGE_REGION` | For S3 | AWS region |
| `OPENCODE_STORAGE_ACCOUNT_ID` | For R2 | Cloudflare account ID |

#### Functions
| Variable | Required | Description |
|----------|----------|-------------|
| `FEISHU_APP_ID` | For Feishu | Feishu app ID |
| `FEISHU_APP_SECRET` | For Feishu | Feishu app secret |
| `GITHUB_APP_ID` | For GitHub | GitHub App ID |
| `GITHUB_APP_PRIVATE_KEY` | For GitHub | GitHub App private key |
| `DISCORD_SUPPORT_CHANNEL_ID` | For Discord | Discord channel ID |
| `DISCORD_SUPPORT_BOT_TOKEN` | For Discord | Discord bot token |

### 4.2 SST Stage Configuration

| Stage | Command | Purpose |
|-------|---------|---------|
| `dev` | `sst shell --stage dev` | Development environment |
| `production` | `sst shell --stage production` | Production environment |

### 4.3 Secret Management

Secrets are managed via SST secrets:
```bash
# Set secret
sst secrets set STRIPE_SECRET_KEY --stage production

# Access in code
Resource.STRIPE_SECRET_KEY.value
```

### 4.4 Resource Bindings

Resources are defined in `packages/console/resource/` and accessed via:

```typescript
import { Resource } from "@opencode-ai/console-resource"

// Usage
Resource.Database.host
Resource.STRIPE_SECRET_KEY.value
```

---

## 5. Database Migration

### 5.1 Migration Tool: Drizzle Kit

The project uses **Drizzle Kit** for database migrations.

### 5.2 Migration Commands

```bash
# From console/core package
bun run db          # Run migrations (uses default stage)
bun run db-dev      # Run migrations on dev
bun run db-prod     # Run migrations on production

# Open SST shell
bun run shell        # Default stage
bun run shell-dev    # Dev stage
bun run shell-prod   # Production stage
```

### 5.3 Migration Workflow

```
1. Create migration files in migrations/ folder
   - migration.sql files for SQL migrations
   - snapshot.json files for schema snapshots

2. Apply migrations
   - Drizzle Kit reads migrations folder
   - Applies pending migrations to database
   - Records migration in __drizzle_migrations table

3. Verify migration
   - Check database schema matches expected state
   - Run application tests
```

### 5.4 Migration Files Location

```
packages/console/core/
├── migrations/
│   ├── 20250921042124_cloudy_revanche/
│   │   └── migration.sql
│   ├── 20251007024345_careful_cerise/
│   │   └── migration.sql
│   ├── 20250929181457_supreme_jack_power/
│   │   ├── migration.sql
│   ��   └── snapshot.json
│   └── ...
└── drizzle.config.ts          # Drizzle Kit configuration
```

### 5.5 Production Migration Safety

1. **Review migrations** before applying to production
2. **Test on dev** first with identical schema
3. **Backup database** before applying
4. **Monitor** application after migration
5. **Rollback plan** in case of issues

### 5.6 Schema Promotion

The project includes scripts for promoting models/limits between environments:

```bash
# Promote models from dev to production
bun run promote-models-to-prod

# Pull models from production to local
bun run pull-models-from-prod

# Same for limits
bun run promote-limits-to-prod
bun run pull-limits-from-prod
```

---

## 6. Scaling Considerations

### 6.1 Horizontal Scaling

#### Console App (SolidStart)
- Stateless design allows horizontal scaling
- Auto-scaling based on CPU/memory
- Session affinity not required (stateless)

#### Zen API
- Multiple instances for parallel request handling
- Rate limiting distributed across instances
- Sticky provider tracking via Redis/DB

### 6.2 Database Scaling (PlanetScale)

| Feature | Benefit |
|---------|---------|
| Branching | Zero-downtime schema changes |
| Read replicas | Horizontal read scaling |
| Vitess | Automatic sharding at scale |
| Connection pooling | Efficient resource usage |

### 6.3 Caching Strategy

| Layer | Technology | TTL | Purpose |
|-------|------------|-----|---------|
| CDN | Cloudflare | Static assets | Fast asset delivery |
| API | In-memory | Session | Sticky provider |
| Database | Query cache | Short | Frequent queries |

### 6.4 Rate Limiting

Rate limits are enforced at multiple levels:

1. **IP-based**: Per-IP request limits
2. **API Key-based**: Per-key usage limits
3. **Model-based**: Per-model rate limits

```typescript
const rateLimiter = createRateLimiter(
  modelInfo.rateLimit,  // Model-specific limit
  ip,                   // IP address
  input.request         // Request for geolocation
)
await rateLimiter.check()
```

### 6.5 Cost Management

| Strategy | Description |
|----------|-------------|
| Monthly limits | Cap user/workspace spending |
| Balance thresholds | Auto-reload or warn at low balance |
| Subscription quotas | Weekly/monthly/rolling limits |

---

## 7. CI/CD Pipeline

### 7.1 Build Pipeline

```yaml
# GitHub Actions example
jobs:
  build:
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Bun
        uses: oven-sh/setup-bun@v2
      
      - name: Install dependencies
        run: bun install --frozen-lockfile
      
      - name: Type check
        run: bun run typecheck
      
      - name: Build console
        run: cd packages/console/app && bun run build
      
      - name: Build enterprise
        run: cd packages/enterprise && bun run build

  test:
    needs: build
    steps:
      - name: Run tests
        run: bun test

  deploy:
    needs: test
    steps:
      - name: Deploy to staging
        run: sst deploy --stage staging
```

### 7.2 Deployment Stages

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    Build     │────▶│    Test      │────▶│   Staging    │
│              │     │              │     │              │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                │
                                                ▼
                                        ┌──────────────┐
                                        │ Production   │
                                        │              │
                                        └──────────────┘
```

### 7.3 Rollback Strategy

1. **SST Rollback**: Use `sst deploy --rollback` to revert to previous version
2. **Database**: Drizzle migrations are forward-only; use manual rollback for critical issues
3. **Configuration**: Environment variables can be updated without redeployment

### 7.4 Database Migration in CI

```yaml
- name: Run migrations
  run: |
    cd packages/console/core
    bun run db-${{ github.ref == 'refs/heads/main' && 'prod' || 'dev' }}
```

---

## 8. Monitoring and Observability

### 8.1 Logging

The system uses structured logging via custom logger:

```typescript
// packages/console/app/src/routes/zen/util/logger.ts
export const logger = {
  debug(...args) { ... },
  info(...args) { ... },
  metric({ ... }) { ... },
  error(...args) { ... },
}
```

### 8.2 Metrics Collection

| Metric | Type | Description |
|--------|------|-------------|
| `model` | tag | Model ID |
| `provider` | tag | Provider ID |
| `is_stream` | tag | Streaming flag |
| `tokens.input/output` | counter | Token counts |
| `cost.total` | counter | Total cost |
| `response_length` | histogram | Response size |
| `time_to_first_byte` | histogram | Latency |

### 8.3 Error Tracking

```typescript
catch (error: any) {
  logger.metric({
    "error.type": error.constructor.name,
    "error.message": error.message,
    "error.cause": error.cause?.toString(),
  })
}
```

### 8.4 Request Tracing

| Header | Purpose |
|--------|---------|
| `x-opencode-session` | Session for sticky provider |
| `x-opencode-request` | Request ID for log correlation |
| `x-opencode-project` | Project ID for analytics |
| `x-opencode-client` | Client identifier |

### 8.5 Health Checks

| Endpoint | Check |
|----------|-------|
| `/` (Functions) | Basic response |
| `/zen/v1/models` | API availability |
| `/auth/status` | Auth availability |

### 8.6 Alerting

| Condition | Action |
|-----------|--------|
| High error rate (>5%) | Alert on-call |
| Database connection issues | Alert on-call |
| Stripe webhook failures | Alert on-call |
| High latency (>2s p95) | Alert on-call |

---

## Appendix A: Cloudflare Workers Configuration

### A.1 wrangler.toml

```toml
name = "opencode-enterprise"
main = "dist/server.js"
compatibility_date = "2024-01-01"

[observability]
enabled = true

[[d1_databases]]
binding = "DB"
database_name = "opencode-enterprise"
database_id = "xxx"

[[r2_buckets]]
binding = "STORAGE"
bucket_name = "opencode-share"
```

### A.2 Durable Objects

The function package uses Durable Objects for real-time sync:

```typescript
export class SyncServer extends DurableObject<Env> {
  // WebSocket handling
  // Session state management
  // Share sync operations
}
```

---

## Appendix B: Environment Variable Reference

| Package | Variable | Description |
|---------|----------|-------------|
| console/app | `VITE_AUTH_URL` | OpenAuth URL |
| console/app | `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe PK |
| console/core | `DATABASE_URL` | PlanetScale URL |
| console/core | `STRIPE_SECRET_KEY` | Stripe SK |
| console/core | `STRIPE_WEBHOOK_SECRET` | Webhook secret |
| console/function | `FEISHU_*` | Feishu integration |
| console/function | `GITHUB_APP_*` | GitHub App |
| console/function | `DISCORD_*` | Discord integration |
| enterprise | `OPENCODE_STORAGE_*` | Storage config |
| enterprise | `AWS_*` | AWS credentials |

---

## Appendix C: Troubleshooting

### C.1 Common Issues

| Issue | Solution |
|-------|----------|
| Database connection timeout | Check `DATABASE_URL` and network |
| Stripe webhook 500 errors | Verify webhook secret and signature |
| Build failures | Clear `.output` and rebuild |
| Storage permission errors | Verify R2/S3 credentials |

### C.2 Debug Commands

```bash
# Check database migrations
bun run db status

# View SST stage info
sst inspect --stage production

# Test storage connection
bun run test:storage

# Verify webhook signature
stripe listen --forward-to localhost:3000/stripe/webhook
```

---

## Appendix D: Related Documentation

- [Console & Backend Overview](README.md)
- [API Reference](api-reference.md)
- [PlanetScale Documentation](https://planetscale.com/docs)
- [SST Framework](https://sst.dev/docs)
- [Cloudflare Workers](https://developers.cloudflare.com/workers)