# Console & Backend System Design

## Overview

The Console & Backend section encompasses the management interface, API services, database layer, and integrations that enable the OpenCode AI coding agent platform. This document provides a comprehensive overview of the architectural components, their interactions, and deployment strategies.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐        ┌─────────────────┐        ┌──────────────┐  │
│   │   Console App   │        │  Enterprise App │        │  Zen API      │  │
│   │  (SolidStart)   │        │  (SolidStart +  │        │  (OpenAI      │  │
│   │                 │        │   Nitro/CF)     │        │   Compatible) │  │
│   └────────┬────────┘        └────────┬─────────┘        └──────┬───────┘  │
│            │                         │                          │          │
│            ▼                         ▼                          ▼          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    SST Framework / Nitro Server                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              BACKEND LAYER                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐        ┌─────────────────┐        ┌──────────────┐  │
│   │    Core API     │        │  Cloudflare      │        │   Slack      │  │
│   │   (Hono/SST)    │        │  Functions       │        │   Bot        │  │
│   │                 │        │                 │        │              │  │
│   └────────┬──────��─┘        └────────┬─────────┘        └──────┬───────┘  │
│            │                         │                          │          │
│            ▼                         ▼                          ▼          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    Drizzle ORM Layer                                │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                               DATA LAYER                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐        ┌─────────────────┐        ┌──────────────┐  │
│   │   PlanetScale   │        │   Cloudflare     │        │   Stripe     │  │
│   │   (MySQL)       │        │   R2/KV         │        │   (Billing)  │  │
│   │                 │        │                 │        │              │  │
│   └─────────────────┘        └─────────────────┘        └──────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Management Console Architecture

### 1.1 Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Framework | **SolidStart** | Full-stack Solid.js framework for SSR and API routes |
| Server Adapter | **Nitro** | Universal server runtime for various platforms |
| CSS | **TailwindCSS** | Utility-first styling |
| State Management | **Solid.js Signals** | Reactive state management |
| Routing | **@solidjs/router** | File-based routing |
| Email Templates | **@jsx-email/all** | React-based email template rendering |

### 1.2 Directory Structure

```
packages/console/app/
├── src/
│   ├── routes/                    # File-based routing
│   │   ├── auth/                   # Authentication routes
│   │   │   ├── index.ts            # Auth entry point
│   │   │   ├── authorize.ts         # OAuth authorization
│   │   │   ├── status.ts           # Session status check
│   │   │   ├── logout.ts           # Logout handler
│   │   │   └── [...callback].ts    # OAuth callbacks
│   │   ├── workspace/
│   │   │   └── [id]/               # Workspace-specific routes
│   │   │       ├── index.tsx       # Workspace dashboard
│   │   │       ├── members/        # Member management
│   │   │       ├── keys/           # API key management
│   │   │       ├── billing/        # Billing section
│   │   │       └── settings/       # Workspace settings
│   │   ├── zen/                    # Zen API routes (OpenAI compatible)
│   │   │   └── v1/
│   │   │       ├── chat/           # Chat completions endpoint
│   │   │       ├── models.ts       # Models listing
│   │   │       └── models/[model].ts
│   │   ├── stripe/                 # Stripe webhook handling
│   │   └── docs/                   # Documentation routes
│   ├── component/                  # Reusable UI components
│   ├── context/                    # Solid.js context providers
│   ├── lib/                        # Utility libraries
│   ├── i18n/                      # Internationalization files
│   └── config.ts                   # Application configuration
├── package.json
└── sst.config.ts                   # SST deployment configuration
```

### 1.3 Key Features

#### Workspace Management
- Create and manage multiple workspaces
- Invite team members via email
- Role-based access control (admin/member)
- API key creation and management

#### Billing Integration
- Stripe checkout sessions for credit purchases
- Subscription management (Black/Lite plans)
- Automatic reload functionality
- Monthly usage limits

#### Usage Analytics
- Token consumption tracking per user/workspace
- Model usage breakdown
- Cost calculations with cache token discounts

---

## 2. Backend API Design

### 2.1 Framework: Hono

The backend API is built using **Hono**, a lightweight, ultrafast web framework designed for Cloudflare Workers and other edge runtimes.

**Key Files:**
- `packages/function/src/api.ts` - Main Hono application
- `packages/enterprise/src/routes/api/[...path].ts` - Enterprise API routes

### 2.2 API Endpoints

#### Share/Sync Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/share_create` | Create a share session |
| POST | `/share_delete` | Delete a share session |
| POST | `/share_sync` | Sync data to share session |
| GET | `/share_poll` | WebSocket endpoint for real-time updates |
| GET | `/share_data` | Retrieve shared data |

#### GitHub Integration

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/exchange_github_app_token` | Exchange OIDC token for GitHub App token |
| POST | `/exchange_github_app_token_with_pat` | Exchange PAT for GitHub App token |
| GET | `/get_github_app_installation` | Check if GitHub App is installed |

#### Feishu Integration

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/feishu` | Handle Feishu messages, forward to Discord |

### 2.3 Enterprise API (OpenAPI 3.1.1)

The enterprise package exposes OpenAPI-documented endpoints using `hono-openapi`:

```
/api/doc - OpenAPI documentation
/api/share - Create share
/api/share/:shareID/sync - Sync share data
/api/share/:shareID/data - Get share data
/api/share/:shareID - Remove share
```

---

## 3. Database Layer

### 3.1 Technology: Drizzle ORM + PlanetScale

| Component | Technology | Purpose |
|-----------|------------|---------|
| ORM | **Drizzle ORM** | Type-safe database queries |
| Driver | **@planetscale/database** | PlanetScale MySQL driver |
| Migrations | **Drizzle Kit** | Database schema migrations |
| Database | **PlanetScale** (MySQL) | Managed MySQL with branching |

### 3.2 Key Database Files

```
packages/console/core/src/schema/
├── auth.sql.ts        # Authentication providers (email, github, google)
├── user.sql.ts        # User accounts
├── workspace.sql.ts   # Workspace definitions
├── key.sql.ts         # API keys
├── billing.sql.ts     # Billing, subscriptions, usage
├── model.sql.ts       # Model configurations
├── provider.sql.ts    # Provider configurations (BYOK)
├── account.sql.ts     # Account management
├── ip.sql.ts          # IP tracking for rate limiting
├── benchmark.sql.ts   # Benchmark submissions
└── drizzle/
    ├── index.ts       # Database connection and utilities
    └── types.ts       # Type definitions
```

### 3.3 Core Database Operations

#### Connection Management
- Singleton PlanetScale client with automatic connection pooling
- Transaction context for nested operations
- Effect system for deferred actions

#### Key Operations

```typescript
// Database transaction
await Database.transaction(async (tx) => {
  // Multiple operations in a single transaction
})

// Database use (auto transaction handling)
await Database.use(async (tx) => {
  // Query operations
})
```

---

## 4. Authentication System

### 4.1 Authentication Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Browser    │────▶│  OpenAuth    │────▶│   Provider   │
│              │     │   Server     │     │ (GitHub/OAuth)│
└──────────────┘     └──────────────┘     └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │   Database   │
                    │  (Auth Table)│
                    └──────────────┘
```

### 4.2 Authentication Providers

| Provider | Description | Subject Format |
|----------|-------------|----------------|
| `email` | Email/password authentication | Email address |
| `github` | GitHub OAuth | GitHub user ID |
| `google` | Google OAuth | Google user ID |

### 4.3 Actor System

The system uses a typed **Actor** pattern for authorization:

```typescript
// Actor types
type Actor = 
  | { type: "account", properties: { accountID, email } }
  | { type: "public", properties: {} }
  | { type: "user", properties: { userID, workspaceID, accountID, role } }
  | { type: "system", properties: { workspaceID } }
```

**Role-Based Access:**
- `admin` - Full workspace access, can manage members and billing
- `member` - Can only view and use their own API keys

### 4.4 API Key Authentication

```typescript
// API key validation in handler.ts
const apiKey = headers.get("authorization")?.split(" ")[1]
// Query key table with workspace and user info
```

---

## 5. Enterprise Deployment Model

### 5.1 Architecture

The enterprise package supports dual deployment targets:

1. **AWS (via SST)** - Standard cloud deployment
2. **Cloudflare Workers (via Nitro)** - Edge deployment

### 5.2 Key Files

| File | Purpose |
|------|---------|
| `src/app.tsx` | Main SolidStart application |
| `src/routes/api/[...path].ts` | API routes with Hono |
| `src/core/share.ts` | Share session management |
| `src/core/storage.ts` | S3/R2 storage abstraction |
| `vite.config.ts` | Build configuration |
| `sst.config.ts` | SST deployment configuration |

### 5.3 Storage Abstraction

Supports multiple storage backends via adapter pattern:

```typescript
// S3 Adapter
function s3(): Adapter {
  const client = new AwsClient({ region, accessKeyId, secretAccessKey })
  return createAdapter(client, `https://s3.${region}.amazonaws.com`, bucket)
}

// Cloudflare R2 Adapter  
function r2() {
  const client = new AwsClient({ accessKeyId, secretAccessKey })
  return createAdapter(client, `https://${accountId}.r2.cloudflarestorage.com`, bucket)
}
```

---

## 6. Cloudflare Functions Integration

### 6.1 Durable Objects

The function package uses **Cloudflare Durable Objects** for real-time sync:

```typescript
export class SyncServer extends DurableObject<Env> {
  // WebSocket handling for real-time updates
  // Persistent storage for session data
  // Share session management
}
```

### 6.2 Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Health check |
| `/share_create` | POST | Create share session |
| `/share_delete` | POST | Delete share session |
| `/share_sync` | POST | Sync data |
| `/share_poll` | GET | WebSocket for real-time updates |
| `/share_data` | GET | Get share data |
| `/feishu` | POST | Feishu webhook handler |
| `/exchange_github_app_token` | POST | GitHub token exchange |
| `/get_github_app_installation` | GET | Check GitHub App installation |

### 6.3 GitHub App Integration

Two token exchange mechanisms:

1. **OIDC Token Exchange** - For GitHub Actions workflow
2. **PAT Exchange** - For local development

---

## 7. Slack Integration

### 7.1 Framework: Slack Bolt

The Slack bot is built using the **@slack/bolt** framework with socket mode for real-time events.

**Key Files:**
- `packages/slack/src/index.ts` - Main bot implementation

### 7.2 Features

| Feature | Description |
|---------|-------------|
| Message Handling | Process user messages and create OpenCode sessions |
| Session Management | Maintain mapping of Slack threads to OpenCode sessions |
| Real-time Updates | Receive tool updates via SDK and post to Slack |
| Command Support | `/test` command for bot verification |

### 7.3 Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Slack     │────▶│  Slack Bot  │────▶│  OpenCode   │
│   Users     │     │  (Bolt)     │     │   SDK       │
└─────────────┘     └─────────────┘     └─────────────┘
                          │
                          ▼
                   ┌─────────────┐
                   │  WebSocket  │
                   │  Events     │
                   └─────────────┘
```

### 7.4 Session Flow

1. User sends message to Slack channel
2. Bot creates OpenCode session via SDK
3. Bot posts session URL back to Slack
4. User messages become prompts to session
5. Tool completion updates posted to thread

---

## 8. Email System

### 8.1 Technology: @jsx-email

Email templates are built using **@jsx-email/all**, a React-based email template library.

**Key Files:**
- `packages/console/mail/emails/templates/InviteEmail.tsx` - Workspace invitation email

### 8.2 Email Sending

The system uses **AWS SES** (via aws4fetch) for email delivery:

```typescript
await AWS.sendEmail({
  to: email,
  subject: "You've been invited...",
  body: render(InviteEmail({ inviter, workspaceID, workspaceName })),
})
```

### 8.3 Template Components

| Component | Description |
|-----------|-------------|
| `Container` | Email wrapper |
| `Section` | Content sections |
| `Button` | CTA buttons |
| `Text` | Text paragraphs |
| `Link` | Hyperlinks |

---

## 9. Resource Management

### 9.1 Technology: SST Resources

Resources are managed via **SST** (Serverless Stack) Resource bindings.

**Key Files:**
- `packages/console/resource/package.json` - Resource package configuration
- `packages/console/function/sst-env.d.ts` - Type definitions

### 9.2 Resource Exports

The resource package provides conditional exports for different runtimes:

```json
{
  "exports": {
    ".": {
      "production": { "import": "./resource.cloudflare.ts" },
      "import": "./resource.node.ts"
    }
  }
}
```

### 9.3 Key Resources

| Resource | Type | Purpose |
|----------|------|---------|
| `Database` | PlanetScale | MySQL database connection |
| `App` | SST App | Application configuration |
| `FEISHU_APP_ID` | Secret | Feishu integration |
| `GITHUB_APP_ID` | Secret | GitHub App credentials |
| `STRIPE_SECRET_KEY` | Secret | Stripe API key |

---

## 10. Model Provider Integration

### 10.1 Supported Providers

| Provider | Format | Models |
|----------|--------|--------|
| OpenAI | oa-compat | GPT-4, GPT-4o, etc. |
| Anthropic | anthropic | Claude 3.5, Claude 3.7 |
| Google | google | Gemini 1.5, Gemini 2.0 |
| OpenAI Compatible | oa-compat | Custom endpoints |

### 10.2 Provider Abstraction

Each provider has a helper module in `packages/console/app/src/routes/zen/util/provider/`:

- `anthropic.ts` - Anthropic-specific transformations
- `google.ts` - Google-specific transformations
- `openai.ts` - OpenAI-specific transformations
- `openai-compatible.ts` - OpenAI-compatible endpoint transformations

### 10.3 Key Features

- **Automatic failover** - Retry with different provider on failure
- **Sticky provider** - Maintain provider consistency within sessions
- **Rate limiting** - Per-model rate limits
- **Trial providers** - Free tier provider rotation

---

## 11. Billing System

### 11.1 Stripe Integration

The billing system integrates with **Stripe** for payment processing.

**Key Files:**
- `packages/console/core/src/billing.ts` - Billing operations
- `packages/console/app/src/routes/stripe/webhook.ts` - Webhook handler

### 11.2 Billing Operations

| Operation | Description |
|-----------|-------------|
| `generateCheckoutUrl` | Create Stripe checkout session for credit purchase |
| `generateLiteCheckoutUrl` | Create Stripe checkout session for Lite subscription |
| `subscribeBlack` | Create Black plan subscription |
| `unsubscribeBlack` | Cancel Black subscription |
| `reload` | Automatic credit reload when balance is low |

### 11.3 Subscription Plans

| Plan | Pricing | Limits |
|------|---------|--------|
| Black 20 | $20/month | Weekly/monthly/rolling limits |
| Black 100 | $100/month | Higher limits |
| Black 200 | $200/month | Highest limits |
| Lite | Variable | INR/UPI support |

### 11.4 Automatic Reload

```typescript
// Trigger reload when balance falls below threshold
if (balance - cost >= reloadTrigger) return
await Billing.reload()
```

---

## 12. Error Handling

### 12.1 Error Types

| Error | HTTP Status | Description |
|-------|-------------|-------------|
| `AuthError` | 401 | Authentication failures |
| `CreditsError` | 401 | No payment method or insufficient balance |
| `MonthlyLimitError` | 401 | Workspace monthly limit reached |
| `UserLimitError` | 401 | User monthly limit reached |
| `ModelError` | 401 | Model not supported or disabled |
| `FreeUsageLimitError` | 429 | Anonymous/free usage limit |
| `SubscriptionUsageLimitError` | 429 | Subscription quota exceeded |

### 12.2 Error Response Format

```json
{
  "type": "error",
  "error": {
    "type": "ErrorClassName",
    "message": "Human-readable error message"
  }
}
```

---

## 13. Directory Structure Summary

```
packages/
├── console/
│   ├── core/                  # Core business logic
│   │   ├── src/
│   │   │   ├── schema/        # Drizzle database schemas
│   │   │   ├── actor.ts       # Authentication/authorization
│   │   │   ├── billing.ts      # Billing operations
│   │   │   ├── workspace.ts    # Workspace management
│   │   │   ├── key.ts          # API key operations
│   │   │   ├── user.ts         # User management
│   │   │   └── drizzle/        # Database utilities
│   │   └── migrations/         # Database migrations
│   ├── app/                   # Console frontend
│   │   └── src/
│   │       ├── routes/        # Route handlers
│   │       ├── component/     # UI components
│   │       └── context/       # State providers
│   ├── mail/                  # Email templates
│   │   └── emails/
│   │       └── templates/     # Email JSX components
│   └── resource/              # SST resource bindings
├── function/                 # Cloudflare Functions
│   └── src/
│       └── api.ts            # Hono API application
├── slack/                    # Slack bot
│   └── src/
│       └── index.ts          # Bolt application
└── enterprise/               # Enterprise deployment
    └── src/
        ├── routes/          # API routes
        └── core/            # Share & storage logic
```

---

## 14. Configuration Management

### 14.1 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_AUTH_URL` | Authentication server URL | `https://auth.dev.opencode.ai` |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | `pk_test_...` |

### 14.2 SST Stage Configuration

| Stage | Command | Purpose |
|-------|---------|---------|
| `dev` | `bun sst shell --stage=dev` | Development environment |
| `production` | `bun sst shell --stage=production` | Production environment |

### 14.3 Database Migrations

| Command | Description |
|---------|-------------|
| `bun run db-dev` | Run migrations against dev database |
| `bun run db-prod` | Run migrations against production database |
| `bun run shell-dev` | Open SST shell for dev environment |

---

## 15. Security Considerations

### 15.1 API Key Security

- API keys prefixed with `sk-` followed by 64 random characters
- Keys stored hashed in database
- Rate limiting per IP and per API key

### 15.2 Webhook Security

- Stripe webhook signature verification
- Feishu challenge validation
- GitHub token JWT verification via JWKS

### 15.3 CORS Configuration

Enterprise API enables CORS for all origins:
```typescript
app.use(cors())
```

---

## 16. Monitoring & Logging

### 16.1 Request Logging

```typescript
logger.debug("REQUEST URL: " + reqUrl)
logger.debug("REQUEST: " + reqBody.substring(0, 300) + "...")
logger.debug("STATUS: " + res.status + " " + res.statusText)
```

### 16.2 Metrics Collection

| Metric | Description |
|--------|-------------|
| `is_stream` | Streaming response flag |
| `model` | Model ID |
| `provider` | Provider ID |
| `tokens.input/output` | Token counts |
| `cost.total` | Total cost in cents |
| `response_length` | Response size |
| `time_to_first_byte` | Response latency |

---

## 17. Related Documentation

- [API Reference](api-reference.md) - Detailed endpoint documentation
- [Deployment Guide](deployment.md) - Deployment and infrastructure details
- [Database Schema](api-reference.md#database-schemas) - Complete schema documentation