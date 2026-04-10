# API Reference và Database Schema

## API Endpoints

### Zen API (OpenAI-Compatible)

#### Chat Completions

```
POST /zen/v1/chat/completions
```

**Request Headers:**
| Header | Bắt Buộc | Mô Tả |
|--------|----------|--------|
| `Authorization` | Có | `Bearer sk-...` API key |
| `Content-Type` | Có | `application/json` |

### Share/Sync API (Cloudflare Functions)

| Method | Endpoint | Mô Tả |
|--------|----------|--------|
| POST | `/share_create` | Tạo một share session |
| POST | `/share_sync` | Đồng bộ dữ liệu tới share session |
| GET | `/share_data` | Lấy dữ liệu được chia sẻ |
| POST | `/share_delete` | Xóa một share session |

### GitHub Integration API

| Method | Endpoint | Mô Tả |
|--------|----------|--------|
| POST | `/exchange_github_app_token` | Đổi OIDC token lấy GitHub App token |
| POST | `/exchange_github_app_token_with_pat` | Đổi PAT lấy GitHub App token |
| GET | `/get_github_app_installation` | Kiểm tra GitHub App đã được cài đặt chưa |

## Database Schemas

### Workspace Table

```typescript
export const WorkspaceTable = mysqlTable(
  "workspace",
  {
    id: ulid("id").notNull().primaryKey(),
    slug: varchar("slug", { length: 255 }),
    name: varchar("name", { length: 255 }).notNull(),
    timeCreated: utc("time_created"),
    timeDeleted: utc("time_deleted"),
  }
)
```

| Column | Type | Ràng Buộc | Mô Tả |
|--------|------|-----------|--------|
| `id` | ULID | Primary Key | Workspace identifier duy nhất |
| `slug` | VARCHAR(255) | Unique | Slug thân thiện với URL |
| `name` | VARCHAR(255) | NOT NULL | Tên hiển thị của workspace |
| `timeCreated` | TIMESTAMP | | Dấu thời gian tạo |
| `timeDeleted` | TIMESTAMP | | Dấu thời gian xóa mềm |

### User Table

| Column | Type | Ràng Buộc | Mô Tả |
|--------|------|-----------|--------|
| `workspaceID` | ULID | Primary Key Part | Workspace reference |
| `id` | ULID | Primary Key Part | User identifier duy nhất |
| `accountID` | ULID | | Account reference |
| `email` | VARCHAR(255) | | Email mời đang chờ |
| `name` | VARCHAR(255) | NOT NULL | Tên hiển thị |
| `role` | ENUM('admin', 'member') | NOT NULL | Vai trò người dùng |
| `monthlyLimit` | INT | | Giới hạn chi tiêu hàng tháng |
| `monthlyUsage` | BIGINT | | Sử dụng tháng hiện tại |

### Billing Table

| Column | Type | Ràng Buộc | Mô Tả |
|--------|------|-----------|--------|
| `balance` | BIGINT | NOT NULL | Số dư credit |
| `customerID` | VARCHAR(255) | | Stripe customer ID |
| `paymentMethodID` | VARCHAR(255) | | Stripe payment method |
| `subscription` | JSON | | Chi tiết subscription |
| `subscriptionID` | VARCHAR(28) | | Stripe subscription ID |
| `reload` | BOOLEAN | | Bật tự động nạp lại |
| `reloadTrigger` | INT | | Ngưỡng số dư để nạp lại |

### Usage Table

| Column | Type | Mô Tả |
|--------|------|--------|
| `model` | VARCHAR(255) | Model identifier |
| `provider` | VARCHAR(255) | Provider identifier |
| `inputTokens` | INT | Số lượng input token |
| `outputTokens` | INT | Số lượng output token |
| `cost` | BIGINT | Chi phí tính bằng micro-cents |
| `keyID` | ULID | API key đã sử dụng |
| `sessionID` | VARCHAR(30) | Session identifier |

## Luồng Xác Thực

### Luồng Xác Thực API Key

1. Client gửi request với API key trong Authorization header
2. Handler trích xuất API key từ header
3. Query database cho API key với workspace và user info
4. Validate billing status
5. Nếu hợp lệ, tiến hành request và theo dõi usage

### Luồng OAuth Authentication

1. Người dùng truy cập /auth/authorize
2. Redirect tới OpenAuth với provider (github/google)
3. Người dùng authorize tại OAuth provider
4. OAuth provider redirect tới /auth/[...callback]
5. Callback tạo/cập nhật auth record
6. Tạo session và redirect tới workspace

## Middleware và Interceptors

### Zen API Handler

Handler chính triển khai nhiều lớp middleware:
1. Parse request
2. Rate limiting
3. Trial limiting (gói miễn phí)
4. Xác thực
5. Billing validation
6. Provider selection
7. Request forwarding
8. Response processing
9. Error handling

### Sticky Provider Tracking

Hệ thống duy trì tính nhất quán của provider trong một session.

### Tự Động Failover

Khi một provider thất bại, hệ thống thử lại với một provider khác.
