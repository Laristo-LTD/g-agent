# API Reference and Database Schema

## Overview

This document provides comprehensive reference documentation for the OpenCode Console & Backend APIs and database schemas.

---

## Table of Contents

1. [API Endpoints](#1-api-endpoints)
2. [Database Schemas](#2-database-schemas)
3. [Request/Response Formats](#3-requestresponse-formats)
4. [Authentication Flows](#4-authentication-flows)
5. [Middleware and Interceptors](#5-middleware-and-interceptors)

---

## 1. API Endpoints

### 1.1 Zen API (OpenAI-Compatible)

The Zen API provides OpenAI-compatible endpoints for AI model interactions.

#### Chat Completions

```
POST /zen/v1/chat/completions
```

**Request Headers:**
| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | `Bearer sk-...` API key |
| `Content-Type` | Yes | `application/json` |

**Request Body:**
```json
{
  "model": "gpt-4o",
  "messages": [
    { "role": "system", "content": "You are helpful." },
    { "role": "user", "content": "Hello!" }
  ],
  "stream": false,
  "temperature": 0.7,
  "max_tokens": 1000
}
```

**Response (non-streaming):**
```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-4o",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I help you?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "completion_tokens": 15,
    "total_tokens": 35
  },
  "cost": "0.00025000"
}
```

**Response (streaming):**
```json
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant","content":""}}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"Hello"}}]}

data: {...}

data: [DONE]
```

#### Models List

```
GET /zen/v1/models
```

**Response:**
```json
{
  "object": "list",
  "data": [
    {
      "id": "gpt-4o",
      "object": "model",
      "created": 1234567890,
      "owned_by": "opencode"
    }
  ]
}
```

#### Model Specific Endpoint

```
GET /zen/v1/models/:model
```

### 1.2 Share/Sync API (Cloudflare Functions)

#### Create Share Session

```
POST /share_create
```

**Request Body:**
```json
{
  "sessionID": "sess_abc123..."
}
```

**Response:**
```json
{
  "secret": "uuid-secret",
  "url": "https://opencode.ai/s/abc12345"
}
```

#### Sync Share Data

```
POST /share_sync
```

**Request Body:**
```json
{
  "sessionID": "sess_abc123...",
  "secret": "uuid-secret",
  "key": "session/info/sess_abc123",
  "content": { ... }
}
```

#### Get Share Data

```
GET /share_data?id=abc12345
```

**Response:**
```json
{
  "info": { ... },
  "messages": { ... }
}
```

#### Delete Share

```
POST /share_delete
```

**Request Body:**
```json
{
  "sessionID": "sess_abc123...",
  "secret": "uuid-secret"
}
```

### 1.3 GitHub Integration API

#### Exchange OIDC Token for GitHub App Token

```
POST /exchange_github_app_token
```

**Headers:**
```
Authorization: Bearer <oidc_token>
```

**Response:**
```json
{
  "token": "ghs_xxx..."
}
```

#### Exchange PAT for GitHub App Token

```
POST /exchange_github_app_token_with_pat
```

**Headers:**
```
Authorization: Bearer <pat_token>
```

**Request Body:**
```json
{
  "owner": "my-org",
  "repo": "my-repo"
}
```

#### Check GitHub App Installation

```
GET /get_github_app_installation?owner=my-org&repo=my-repo
```

**Response:**
```json
{
  "installation": {
    "id": 123456,
    "account": { ... }
  }
}
```

### 1.4 Feishu Integration

```
POST /feishu
```

Handles Feishu webhook events, verifies challenge, and forwards messages to Discord.

### 1.5 Enterprise API

Base path: `/api`

#### Get OpenAPI Documentation

```
GET /api/doc
```

Returns OpenAPI 3.1.1 specification.

#### Create Share

```
POST /api/share
```

**Request Body:**
```json
{
  "sessionID": "sess_abc123..."
}
```

**Response:**
```json
{
  "id": "abc12345",
  "url": "https://enterprise.opencode.ai/share/abc12345",
  "secret": "uuid-secret"
}
```

#### Sync Share Data

```
POST /api/share/:shareID/sync
```

**Request Body:**
```json
{
  "secret": "uuid-secret",
  "data": [
    { "type": "session", "data": { ... } },
    { "type": "message", "data": { ... } }
  ]
}
```

#### Get Share Data

```
GET /api/share/:shareID/data
```

#### Delete Share

```
DELETE /api/share/:shareID
```

**Request Body:**
```json
{
  "secret": "uuid-secret"
}
```

### 1.6 Authentication Routes

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/auth` | GET | Redirect to workspace or authorize |
| `/auth/authorize` | GET | OAuth authorization page |
| `/auth/status` | GET | Get current session status |
| `/auth/logout` | POST | Logout current session |
| `/auth/[...callback]` | GET | OAuth callback handler |

### 1.7 Stripe Webhook

```
POST /stripe/webhook
```

Handles Stripe webhook events for:
- `customer.updated`
- `checkout.session.completed`
- `customer.subscription.created/updated/deleted`
- `invoice.payment_succeeded/payment_failed`
- `charge.refunded`

---

## 2. Database Schemas

### 2.1 Workspace Table

**File:** `packages/console/core/src/schema/workspace.sql.ts`

```typescript
export const WorkspaceTable = mysqlTable(
  "workspace",
  {
    id: ulid("id").notNull().primaryKey(),
    slug: varchar("slug", { length: 255 }),
    name: varchar("name", { length: 255 }).notNull(),
    ...timestamps,
  },
  (table) => [uniqueIndex("slug").on(table.slug)],
)
```

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | ULID | Primary Key | Unique workspace identifier |
| `slug` | VARCHAR(255) | Unique | URL-friendly slug |
| `name` | VARCHAR(255) | NOT NULL | Workspace display name |
| `timeCreated` | TIMESTAMP | | Creation timestamp |
| `timeDeleted` | TIMESTAMP | | Soft delete timestamp |

### 2.2 User Table

**File:** `packages/console/core/src/schema/user.sql.ts`

```typescript
export const UserRole = ["admin", "member"] as const

export const UserTable = mysqlTable(
  "user",
  {
    ...workspaceColumns,
    ...timestamps,
    accountID: ulid("account_id"),
    email: varchar("email", { length: 255 }),
    name: varchar("name", { length: 255 }).notNull(),
    timeSeen: utc("time_seen"),
    color: int("color"),
    role: mysqlEnum("role", UserRole).notNull(),
    monthlyLimit: int("monthly_limit"),
    monthlyUsage: bigint("monthly_usage", { mode: "number" }),
    timeMonthlyUsageUpdated: utc("time_monthly_usage_updated"),
  },
  (table) => [
    ...workspaceIndexes(table),
    uniqueIndex("user_account_id").on(table.workspaceID, table.accountID),
    uniqueIndex("user_email").on(table.workspaceID, table.email),
    index("global_account_id").on(table.accountID),
    index("global_email").on(table.email),
  ],
)
```

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `workspaceID` | ULID | Primary Key Part | Workspace reference |
| `id` | ULID | Primary Key Part | Unique user identifier |
| `accountID` | ULID | | Account reference |
| `email` | VARCHAR(255) | | Pending invite email |
| `name` | VARCHAR(255) | NOT NULL | Display name |
| `role` | ENUM('admin', 'member') | NOT NULL | User role |
| `monthlyLimit` | INT | | Monthly spending limit |
| `monthlyUsage` | BIGINT | | Current month usage |
| `timeMonthlyUsageUpdated` | TIMESTAMP | | Last usage update |

### 2.3 Auth Table

**File:** `packages/console/core/src/schema/auth.sql.ts`

```typescript
export const AuthProvider = ["email", "github", "google"] as const

export const AuthTable = mysqlTable(
  "auth",
  {
    id: id(),
    ...timestamps,
    provider: mysqlEnum("provider", AuthProvider).notNull(),
    subject: varchar("subject", { length: 255 }).notNull(),
    accountID: ulid("account_id").notNull(),
  },
  (table) => [
    primaryKey({ columns: [table.id] }),
    uniqueIndex("provider").on(table.provider, table.subject),
    index("account_id").on(table.accountID),
  ],
)
```

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | Primary Key | Auto-increment ID |
| `provider` | ENUM('email', 'github', 'google') | NOT NULL | Auth provider |
| `subject` | VARCHAR(255) | NOT NULL | Provider-specific identifier |
| `accountID` | ULID | NOT NULL | Account reference |

### 2.4 Billing Table

**File:** `packages/console/core/src/schema/billing.sql.ts`

```typescript
export const BlackPlans = ["20", "100", "200"] as const

export const BillingTable = mysqlTable(
  "billing",
  {
    ...workspaceColumns,
    ...timestamps,
    customerID: varchar("customer_id", { length: 255 }),
    paymentMethodID: varchar("payment_method_id", { length: 255 }),
    paymentMethodType: varchar("payment_method_type", { length: 32 }),
    paymentMethodLast4: varchar("payment_method_last4", { length: 4 }),
    balance: bigint("balance", { mode: "number" }).notNull(),
    monthlyLimit: int("monthly_limit"),
    monthlyUsage: bigint("monthly_usage", { mode: "number" }),
    timeMonthlyUsageUpdated: utc("time_monthly_usage_updated"),
    reload: boolean("reload"),
    reloadTrigger: int("reload_trigger"),
    reloadAmount: int("reload_amount"),
    reloadError: varchar("reload_error", { length: 255 }),
    timeReloadError: utc("time_reload_error"),
    timeReloadLockedTill: utc("time_reload_locked_till"),
    subscription: json("subscription").$type<{
      status: "subscribed"
      seats: number
      plan: (typeof BlackPlans)[number]
      useBalance?: boolean
      coupon?: string
    }>(),
    subscriptionID: varchar("subscription_id", { length: 28 }),
    subscriptionPlan: mysqlEnum("subscription_plan", BlackPlans),
    timeSubscriptionBooked: utc("time_subscription_booked"),
    timeSubscriptionSelected: utc("time_subscription_selected"),
    liteSubscriptionID: varchar("lite_subscription_id", { length: 28 }),
    lite: json("lite").$type<{ useBalance?: boolean }>(),
  },
  (table) => [
    ...workspaceIndexes(table),
    uniqueIndex("global_customer_id").on(table.customerID),
    uniqueIndex("global_subscription_id").on(table.subscriptionID),
  ],
)
```

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `balance` | BIGINT | NOT NULL | Credit balance (in micro-cents) |
| `customerID` | VARCHAR(255) | | Stripe customer ID |
| `paymentMethodID` | VARCHAR(255) | | Stripe payment method |
| `paymentMethodLast4` | VARCHAR(4) | | Card last 4 digits |
| `subscription` | JSON | | Subscription details |
| `subscriptionID` | VARCHAR(28) | | Stripe subscription ID |
| `reload` | BOOLEAN | | Auto-reload enabled |
| `reloadTrigger` | INT | | Balance threshold for reload |
| `reloadAmount` | INT | | Amount to reload |

### 2.5 Subscription Table

```typescript
export const SubscriptionTable = mysqlTable(
  "subscription",
  {
    ...workspaceColumns,
    ...timestamps,
    userID: ulid("user_id").notNull(),
    rollingUsage: bigint("rolling_usage", { mode: "number" }),
    fixedUsage: bigint("fixed_usage", { mode: "number" }),
    timeRollingUpdated: utc("time_rolling_updated"),
    timeFixedUpdated: utc("time_fixed_updated"),
  },
  (table) => [
    ...workspaceIndexes(table),
    uniqueIndex("workspace_user_id").on(table.workspaceID, table.userID),
  ],
)
```

| Column | Type | Description |
|--------|------|-------------|
| `userID` | ULID | User reference |
| `rollingUsage` | BIGINT | Usage in rolling window |
| `fixedUsage` | BIGINT | Usage in fixed period (week) |

### 2.6 Lite Table

```typescript
export const LiteTable = mysqlTable(
  "lite",
  {
    ...workspaceColumns,
    ...timestamps,
    userID: ulid("user_id").notNull(),
    rollingUsage: bigint("rolling_usage", { mode: "number" }),
    weeklyUsage: bigint("weekly_usage", { mode: "number" }),
    monthlyUsage: bigint("monthly_usage", { mode: "number" }),
    timeRollingUpdated: utc("time_rolling_updated"),
    timeWeeklyUpdated: utc("time_weekly_updated"),
    timeMonthlyUpdated: utc("time_monthly_updated"),
  },
  (table) => [
    ...workspaceIndexes(table),
    uniqueIndex("workspace_user_id").on(table.workspaceID, table.userID),
  ],
)
```

### 2.7 Usage Table

```typescript
export const UsageTable = mysqlTable(
  "usage",
  {
    ...workspaceColumns,
    ...timestamps,
    model: varchar("model", { length: 255 }).notNull(),
    provider: varchar("provider", { length: 255 }).notNull(),
    inputTokens: int("input_tokens").notNull(),
    outputTokens: int("output_tokens").notNull(),
    reasoningTokens: int("reasoning_tokens"),
    cacheReadTokens: int("cache_read_tokens"),
    cacheWrite5mTokens: int("cache_write_5m_tokens"),
    cacheWrite1hTokens: int("cache_write_1h_tokens"),
    cost: bigint("cost", { mode: "number" }).notNull(),
    keyID: ulid("key_id"),
    sessionID: varchar("session_id", { length: 30 }),
    enrichment: json("enrichment").$type<{
      plan: "sub" | "byok" | "lite"
    }>(),
  },
  (table) => [
    ...workspaceIndexes(table),
    index("usage_time_created").on(table.workspaceID, table.timeCreated),
  ],
)
```

| Column | Type | Description |
|--------|------|-------------|
| `model` | VARCHAR(255) | Model identifier |
| `provider` | VARCHAR(255) | Provider identifier |
| `inputTokens` | INT | Input token count |
| `outputTokens` | INT | Output token count |
| `reasoningTokens` | INT | Reasoning token count |
| `cacheReadTokens` | INT | Cache read tokens |
| `cacheWrite5mTokens` | INT | 5-minute cache write tokens |
| `cacheWrite1hTokens` | INT | 1-hour cache write tokens |
| `cost` | BIGINT | Cost in micro-cents |
| `keyID` | ULID | API key used |
| `sessionID` | VARCHAR(30) | Session identifier |

### 2.8 API Key Table

**File:** `packages/console/core/src/schema/key.sql.ts`

```typescript
export const KeyTable = mysqlTable(
  "key",
  {
    ...workspaceColumns,
    ...timestamps,
    name: varchar("name", { length: 255 }).notNull(),
    key: varchar("key", { length: 255 }).notNull(),
    userID: ulid("user_id").notNull(),
    timeUsed: utc("time_used"),
  },
  (table) => [
    ...workspaceIndexes(table),
    uniqueIndex("global_key").on(table.key),
  ],
)
```

| Column | Type | Description |
|--------|------|-------------|
| `name` | VARCHAR(255) | Key display name |
| `key` | VARCHAR(255) | Full API key (sk-...) |
| `userID` | ULID | Owner user |
| `timeUsed` | TIMESTAMP | Last usage timestamp |

### 2.9 Payment Table

```typescript
export const PaymentTable = mysqlTable(
  "payment",
  {
    ...workspaceColumns,
    ...timestamps,
    customerID: varchar("customer_id", { length: 255 }),
    invoiceID: varchar("invoice_id", { length: 255 }),
    paymentID: varchar("payment_id", { length: 255 }),
    amount: bigint("amount", { mode: "number" }).notNull(),
    timeRefunded: utc("time_refunded"),
    enrichment: json("enrichment").$type<
      | { type: "subscription" | "lite"; currency?: "inr"; couponID?: string }
      | { type: "credit" }
    >(),
  },
  (table) => [...workspaceIndexes(table)],
)
```

### 2.10 Provider Table

**File:** `packages/console/core/src/schema/provider.sql.ts`

Stores BYOK (Bring Your Own Key) provider credentials.

| Column | Type | Description |
|--------|------|-------------|
| `provider` | VARCHAR(255) | Provider name (openai, anthropic, etc.) |
| `credentials` | TEXT | Encrypted API key |

### 2.11 Model Table

**File:** `packages/console/core/src/schema/model.sql.ts`

Per-workspace model configuration.

| Column | Type | Description |
|--------|------|-------------|
| `model` | VARCHAR(255) | Model identifier |
| `disabled` | BOOLEAN | Whether model is disabled |

---

## 3. Request/Response Formats

### 3.1 API Key Authentication Request

```
GET /zen/v1/chat/completions
Authorization: Bearer sk-ABC123...
Content-Type: application/json

{
  "model": "gpt-4o",
  "messages": [...]
}
```

### 3.2 Error Response Format

All API errors follow a consistent format:

```json
{
  "type": "error",
  "error": {
    "type": "ErrorClassName",
    "message": "Human-readable error message"
  }
}
```

**Error Status Codes:**
| HTTP Status | Error Type | Description |
|--------------|-------------|-------------|
| 401 | AuthError | Missing or invalid API key |
| 401 | CreditsError | No payment method or insufficient balance |
| 401 | MonthlyLimitError | Workspace monthly limit reached |
| 401 | UserLimitError | User monthly limit reached |
| 401 | ModelError | Model not supported or disabled |
| 429 | FreeUsageLimitError | Anonymous/free usage exhausted |
| 429 | SubscriptionUsageLimitError | Subscription quota exceeded |
| 500 | InternalError | Server error |

### 3.3 Share Data Format

```typescript
const Data = z.discriminatedUnion("type", [
  z.object({
    type: z.literal("session"),
    data: z.custom<Session>(),
  }),
  z.object({
    type: z.literal("message"),
    data: z.custom<Message>(),
  }),
  z.object({
    type: z.literal("part"),
    data: z.custom<Part>(),
  }),
  z.object({
    type: z.literal("session_diff"),
    data: z.custom<SnapshotFileDiff[]>(),
  }),
  z.object({
    type: z.literal("model"),
    data: z.custom<Model[]>(),
  }),
])
```

---

## 4. Authentication Flows

### 4.1 API Key Authentication Flow

```
1. Client sends request with API key in Authorization header
   Authorization: Bearer sk-ABC123...

2. Handler extracts API key from header
   const apiKey = headers.get("authorization")?.split(" ")[1]

3. Query database for API key with workspace and user info
   SELECT * FROM key
   INNER JOIN workspace ON ...
   INNER JOIN billing ON ...
   WHERE key = 'sk-ABC123...'

4. Validate billing status (payment method, balance, limits)

5. If valid, proceed with request and track usage

6. If invalid, return appropriate error
```

### 4.2 OAuth Authentication Flow

```
1. User visits /auth/authorize
2. Redirect to OpenAuth with provider (github/google)
3. User authorizes at OAuth provider
4. OAuth provider redirects to /auth/[...callback]
5. Callback creates/updates auth record
6. Create session and redirect to workspace
```

### 4.3 Invite Flow

```
1. Admin invites user via email
2. Create user record with email (no accountID)
3. Send invitation email with workspace link
4. User clicks link and signs up/logs in
5. System links user record to account
6. Create default API key for user
7. User can now access workspace
```

### 4.4 GitHub App Token Exchange Flow

```
1. GitHub Actions requests exchange with OIDC token
   POST /exchange_github_app_token
   Authorization: Bearer <oidc_token>

2. Verify JWT against GitHub's JWKS
   createRemoteJWKSet(new URL("https://token.actions.githubusercontent.com/.well-known/jwks"))

3. Extract owner/repo from token subject

4. Create GitHub App JWT
   createAppAuth({ appId, privateKey })

5. Get installation for repository
   octokit.apps.getRepoInstallation({ owner, repo })

6. Create installation token
   auth({ type: "installation", installationId })

7. Return token to caller
```

### 4.5 Stripe Webhook Flow

```
1. Stripe sends webhook to /stripe/webhook
2. Verify signature using webhook secret
   stripe.webhooks.constructEventAsync(body, signature, secret)

3. Handle event based on type:
   - checkout.session.completed: Add credits to balance
   - customer.subscription.created: Create Lite subscription
   - invoice.payment_succeeded: Record payment
   - charge.refunded: Deduct refunded amount

4. Return 200 status on success
5. Return 500 on error (Stripe will retry)
```

---

## 5. Middleware and Interceptors

### 5.1 Zen API Handler

The main handler in `packages/console/app/src/routes/zen/util/handler.ts` implements several middleware layers:

```typescript
export async function handler(input: APIEvent, opts: {...}) {
  // 1. Parse request
  const url = input.request.url
  const body = await input.request.json()
  const model = opts.parseModel(url, body)
  const isStream = opts.parseIsStream(url, body)

  // 2. Rate limiting
  const rateLimiter = createRateLimiter(modelInfo.rateLimit, ip, request)
  await rateLimiter.check()

  // 3. Trial limiting (free tier)
  const trialLimiter = createTrialLimiter(modelInfo.trialProviders, ip)
  await trialLimiter.check()

  // 4. Authentication
  const authInfo = await authenticate(modelInfo)

  // 5. Billing validation
  const billingSource = validateBilling(authInfo, modelInfo)

  // 6. Provider selection
  const providerInfo = selectProvider(...)

  // 7. Request forwarding
  const res = await fetch(providerInfo.api, {...})

  // 8. Response processing
  if (!isStream) {
    const json = await res.json()
    // normalize usage, calculate cost, track usage
  } else {
    // streaming response with usage tracking at end
  }

  // 9. Error handling with appropriate HTTP status
}
```

### 5.2 Request Headers

| Header | Description |
|--------|-------------|
| `x-real-ip` | Client IP address |
| `x-opencode-session` | Session ID for sticky provider |
| `x-opencode-request` | Request ID for logging |
| `x-opencode-project` | Project ID |
| `x-opencode-client` | Client identifier |

### 5.3 Response Headers

| Header | Description |
|--------|-------------|
| `content-type` | Response content type |
| `cache-control` | Caching directives |
| `retry-after` | Retry delay for rate limit errors (429) |

### 5.4 Sticky Provider Tracking

The system maintains provider consistency within a session:

```typescript
const stickyTracker = createStickyTracker(modelInfo.stickyProvider, sessionId)
const stickyProvider = await stickyTracker.get()

// When selecting provider:
if (stickyProvider) {
  const provider = modelInfo.providers.find(p => p.id === stickyProvider)
  if (provider) return provider
}
```

### 5.5 Trial Provider Rotation

For free tier models, providers are rotated:

```typescript
if (trialProviders) {
  const trialProvider = trialProviders[Math.floor(Math.random() * trialProviders.length)]
  const provider = modelInfo.providers.find(p => p.id === trialProvider)
  if (provider) return provider
}
```

### 5.6 Automatic Failover

When a provider fails, the system retries with a different provider:

```typescript
if (res.status !== 200 && providerInfo.id !== modelInfo.fallbackProvider) {
  return retriableRequest({
    excludeProviders: [...retry.excludeProviders, providerInfo.id],
    retryCount: retry.retryCount + 1
  })
}
```

---

## Appendix A: Type Definitions

### A.1 Actor Types

```typescript
interface Account {
  type: "account"
  properties: { accountID: string; email: string }
}

interface Public {
  type: "public"
  properties: {}
}

interface User {
  type: "user"
  properties: { userID: string; workspaceID: string; accountID: string; role: "admin" | "member" }
}

interface System {
  type: "system"
  properties: { workspaceID: string }
}

type Actor = Account | Public | User | System
```

### A.2 Billing Source Types

```typescript
type BillingSource = "anonymous" | "free" | "byok" | "subscription" | "lite" | "balance"
```

### A.3 Share Types

```typescript
interface ShareInfo {
  id: string
  secret: string
  sessionID: string
}

type ShareData = 
  | { type: "session"; data: Session }
  | { type: "message"; data: Message }
  | { type: "part"; data: Part }
  | { type: "session_diff"; data: SnapshotFileDiff[] }
  | { type: "model"; data: Model[] }
```

---

## Appendix B: Database Type Helpers

### B.1 ULID Generation

```typescript
// packages/console/core/src/identifier.ts
export function Identifier.create(prefix: string): string {
  return `${prefix}_${ulid()}`
}
```

### B.2 Transaction Context

```typescript
// packages/console/core/src/drizzle/index.ts
export namespace Database {
  export async function use<T>(callback: (trx: TxOrDb) => Promise<T>) {
    // Automatic transaction handling
  }
  
  export async function transaction<T>(callback: (tx: TxOrDb) => Promise<T>) {
    // Explicit transaction
  }
}
```

### B.3 Cost Calculation

```typescript
// Convert cents to micro-cents
const cost = centsToMicroCents(totalCostInCent)
```

---

## Appendix C: Related Files

| File | Purpose |
|------|---------|
| `packages/console/app/src/routes/zen/util/handler.ts` | Main API handler |
| `packages/console/app/src/routes/zen/v1/chat/completions.ts` | Chat completions endpoint |
| `packages/function/src/api.ts` | Cloudflare Functions API |
| `packages/enterprise/src/routes/api/[...path].ts` | Enterprise API |
| `packages/console/core/src/schema/*.sql.ts` | Database schemas |
| `packages/console/core/src/drizzle/index.ts` | Database utilities |
| `packages/console/core/src/actor.ts` | Authentication/authorization |
| `packages/console/core/src/billing.ts` | Billing operations |