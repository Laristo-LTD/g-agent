# Thiết Kế Hệ Thống Console & Backend

## Tổng Quan

Phần Console & Backend bao gồm giao diện quản lý, dịch vụ API, lớp cơ sở dữ liệu và các tích hợp cho nền tảng agent mã hóa AI OpenCode.

## Tổng Quan Kiến Trúc

Kiến trúc bao gồm nhiều tầng:
- Tầng Frontend: Console App, Enterprise App, Zen API
- Tầng Backend: Core API, Cloudflare Functions, Slack Bot
- Tầng Dữ Liệu: Drizzle ORM, PlanetScale MySQL, Cloudflare R2/KV, Stripe

## 1. Kiến Trúc Console Quản Lý

### Ngăn Xếp Công Nghệ

| Thành Phần | Công Nghệ | Mục Đích |
|------------|-----------|----------|
| Framework | SolidStart | Framework Solid.js full-stack cho SSR và API routes |
| Server Adapter | Nitro | Runtime server đa nền tảng |
| CSS | TailwindCSS | Styling theo hướng utility |
| Quản Lý State | Solid.js Signals | Quản lý state phản ứng |
| Routing | @solidjs/router | Routing dựa trên file |
| Email Templates | @jsx-email/all | Render email template dựa trên React |

### Tính Năng Chính

#### Quản Lý Workspace
- Tạo và quản lý nhiều workspace
- Mời thành viên qua email
- Kiểm soát truy cập dựa trên vai trò (admin/member)
- Tạo và quản lý API key

#### Tích Hợp Thanh Toán
- Stripe checkout sessions để mua credit
- Quản lý đăng ký (gói Black/Lite)
- Chức năng nạp lại tự động
- Giới hạn sử dụng hàng tháng

#### Phân Tích Sử Dụng
- Theo dõi tiêu thụ token theo người dùng/workspace
- Phân tích chi tiết sử dụng model
- Tính toán chi phí với giảm giá cache token

## 2. Thiết Kế Backend API

### Framework: Hono

Backend API được xây dựng bằng Hono, một web framework nhẹ, cực nhanh được thiết kế cho Cloudflare Workers và các edge runtime khác.

### API Endpoints

#### Share/Sync Endpoints

| Method | Endpoint | Mô Tả |
|--------|----------|--------|
| POST | `/share_create` | Tạo một share session |
| POST | `/share_delete` | Xóa một share session |
| POST | `/share_sync` | Đồng bộ dữ liệu tới share session |
| GET | `/share_poll` | WebSocket endpoint cho cập nhật real-time |
| GET | `/share_data` | Lấy dữ liệu được chia sẻ |

#### Tích Hợp GitHub

| Method | Endpoint | Mô Tả |
|--------|----------|--------|
| POST | `/exchange_github_app_token` | Đổi OIDC token lấy GitHub App token |
| POST | `/exchange_github_app_token_with_pat` | Đổi PAT lấy GitHub App token |
| GET | `/get_github_app_installation` | Kiểm tra GitHub App đã được cài đặt chưa |

## 3. Lớp Cơ Sở Dữ Liệu

### Công Nghệ: Drizzle ORM + PlanetScale

| Thành Phần | Công Nghệ | Mục Đích |
|------------|-----------|----------|
| ORM | Drizzle ORM | Truy vấn database type-safe |
| Driver | @planetscale/database | PlanetScale MySQL driver |
| Migrations | Drizzle Kit | Migration schema database |
| Database | PlanetScale (MySQL) | MySQL được quản lý với branching |

### Các Thao Tác Cơ Sở Dữ Liệu Cốt Lõi

#### Quản Lý Kết Nối
- PlanetScale client singleton với connection pooling tự động
- Transaction context cho các thao tác lồng nhau
- Effect system cho các hành động trì hoãn

## 4. Hệ Thống Xác Thực

### Luồng Xác Thực

Hệ thống sử dụng OpenAuth.js cho OAuth authentication.

### Các Nhà Cung Cấp Xác Thực

| Nhà Cung Cấp | Mô Tả | Định Dạng Subject |
|--------------|-------|-------------------|
| `email` | Xác thực email/password | Địa chỉ email |
| `github` | GitHub OAuth | GitHub user ID |
| `google` | Google OAuth | Google user ID |

### Hệ Thống Actor

Hệ thống sử dụng mẫu Actor có type cho authorization:
- `account` - Xác thực cấp tài khoản
- `public` - Truy cập công khai
- `user` - Người dùng workspace với vai trò (admin/member)
- `system` - Thao tác cấp hệ thống

## 5. Mô Hình Triển Khai Enterprise

### Kiến Trúc

Gói enterprise hỗ trợ hai mục tiêu triển khai:
1. AWS (qua SST) - Triển khai cloud tiêu chuẩn
2. Cloudflare Workers (qua Nitro) - Triển khai edge

### Trừu Tượng Hóa Lưu Trữ

Hỗ trợ nhiều storage backend qua mẫu adapter:
- S3 Adapter
- Cloudflare R2 Adapter

## 6. Tích Hợp Cloudflare Functions

### Durable Objects

Gói function sử dụng Cloudflare Durable Objects cho đồng bộ real-time.

### Endpoints

| Endpoint | Method | Mô Tả |
|----------|--------|--------|
| `/` | GET | Health check |
| `/share_create` | POST | Tạo share session |
| `/share_delete` | POST | Xóa share session |
| `/share_sync` | POST | Đồng bộ dữ liệu |
| `/share_poll` | GET | WebSocket cho cập nhật real-time |

### Tích Hợp GitHub App

Hai cơ chế đổi token:
1. OIDC Token Exchange - Cho GitHub Actions workflow
2. PAT Exchange - Cho phát triển local

## 7. Tích Hợp Slack

### Framework: Slack Bolt

Slack bot được xây dựng bằng framework @slack/bolt với socket mode cho các sự kiện real-time.

### Tính Năng

| Tính Năng | Mô Tả |
|-----------|--------|
| Xử Lý Tin Nhắn | Xử lý tin nhắn người dùng và tạo OpenCode sessions |
| Quản Lý Session | Duy trì ánh xạ Slack threads tới OpenCode sessions |
| Cập Nhật Real-time | Nhận cập nhật tool qua SDK và đăng lên Slack |
| Hỗ Trợ Command | Lệnh `/test` để xác minh bot |

## 8. Hệ Thống Email

### Công Nghệ: @jsx-email

Email templates được xây dựng bằng @jsx-email/all, một thư viện tạo email template dựa trên React.

### Gửi Email

Hệ thống sử dụng AWS SES (qua aws4fetch) để gửi email.

## 9. Quản Lý Tài Nguyên

### Công Nghệ: SST Resources

Tài nguyên được quản lý qua SST Resource bindings.

### Tài Nguyên Chính

| Tài Nguyên | Loại | Mục Đích |
|------------|------|----------|
| `Database` | PlanetScale | Kết nối database MySQL |
| `App` | SST App | Cấu hình ứng dụng |
| `FEISHU_APP_ID` | Secret | Tích hợp Feishu |
| `GITHUB_APP_ID` | Secret | GitHub App credentials |
| `STRIPE_SECRET_KEY` | Secret | Stripe API key |

## 10. Tích Hợp Model Provider

### Các Nhà Cung Cấp Được Hỗ Trợ

| Nhà Cung Cấp | Định Dạng | Models |
|--------------|-----------|--------|
| OpenAI | oa-compat | GPT-4, GPT-4o, v.v. |
| Anthropic | anthropic | Claude 3.5, Claude 3.7 |
| Google | google | Gemini 1.5, Gemini 2.0 |
| OpenAI Compatible | oa-compat | Custom endpoints |

### Tính Năng Chính

- Tự động failover - Thử lại với nhà cung cấp khác khi thất bại
- Sticky provider - Duy trì tính nhất quán của provider trong session
- Rate limiting - Giới hạn rate theo model
- Trial providers - Xoay vòng nhà cung cấp gói miễn phí

## 11. Hệ Thống Thanh Toán

### Tích Hợp Stripe

Hệ thống thanh toán tích hợp với Stripe để xử lý thanh toán.

### Gói Đăng Ký

| Gói | Giá | Giới Hạn |
|------|-----|----------|
| Black 20 | $20/tháng | Giới hạn theo tuần/tháng/rolling |
| Black 100 | $100/tháng | Giới hạn cao hơn |
| Black 200 | $200/tháng | Giới hạn cao nhất |
| Lite | Biến đổi | Hỗ trợ INR/UPI |

## 12. Xử Lý Lỗi

### Các Loại Lỗi

| Lỗi | HTTP Status | Mô Tả |
|-----|-------------|--------|
| `AuthError` | 401 | Lỗi xác thực |
| `CreditsError` | 401 | Không có phương thức thanh toán hoặc số dư không đủ |
| `MonthlyLimitError` | 401 | Đã đạt giới hạn hàng tháng của workspace |
| `UserLimitError` | 401 | Đã đạt giới hạn hàng tháng của người dùng |
| `FreeUsageLimitError` | 429 | Giới hạn sử dụng miễn phí/ẩn danh |
| `SubscriptionUsageLimitError` | 429 | Vượt quota đăng ký |

## 13. Tóm Tắt Cấu Trúc Thư Mục

```
packages/
├── console/
│   ├── core/           # Logic nghiệp vụ cốt lõi
│   │   ├── schema/     # Drizzle database schemas
│   │   ├── actor.ts   # Xác thực/ủy quyền
│   │   ├── billing.ts  # Thao tác thanh toán
│   │   └── drizzle/    # Tiện ích database
│   ├── app/            # Console frontend
│   ├── mail/           # Email templates
│   └── resource/       # SST resource bindings
├── function/           # Cloudflare Functions
├── slack/              # Slack bot
└── enterprise/         # Triển khai enterprise
```

## 14. Quản Lý Cấu Hình

### Biến Môi Trường

| Biến | Mô Tả |
|------|-------|
| `VITE_AUTH_URL` | Authentication server URL |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

### Cấu Hình SST Stage

| Stage | Command | Mục Đích |
|-------|---------|----------|
| `dev` | `bun sst shell --stage=dev` | Môi trường phát triển |
| `production` | `bun sst shell --stage=production` | Môi trường sản xuất |

## 15. Các Cân Nhắc Bảo Mật

### Bảo Mật API Key
- API keys có prefix `sk-` theo sau bởi 64 ký tự ngẫu nhiên
- Keys được lưu hashed trong database
- Rate limiting theo IP và theo API key

### Bảo Mật Webhook
- Xác minh signature Stripe webhook
- Validation challenge Feishu
- Xác minh JWT GitHub token qua JWKS

## 16. Giám Sát & Logging

### Thu Thập Metrics

| Metric | Mô Tả |
|--------|-------|
| `is_stream` | Cờ streaming response |
| `model` | Model ID |
| `provider` | Provider ID |
| `tokens.input/output` | Số lượng token |
| `cost.total` | Tổng chi phí tính bằng cents |
| `response_length` | Kích thước response |
| `time_to_first_byte` | Độ trễ response |

## Tài Liệu Liên Quan

- [API Reference](api-reference.md)
- [Deployment Guide](deployment.md)
