# Kiến Trúc Triển Khai

## Tổng Quan Triển Khai

### Các Mục Tiêu Triển Khai

| Môi Trường | Framework | Platform | Mục Đích |
|------------|-----------|----------|----------|
| Dev | SST | AWS | Phát triển và kiểm thử |
| Production | SST | AWS | Triển khai sản xuất tiêu chuẩn |
| Enterprise | Nitro | Cloudflare Workers | Triển khai edge cho enterprise |

## Triển Khai Console (SST)

### Ngăn Xếp Công Nghệ

| Thành Phần | Công Nghệ | Phiên Bản |
|------------|-----------|-----------|
| Framework | SST | Mới nhất |
| Runtime | Node.js | >=22 |
| Frontend | SolidStart | Mới nhất |
| Server | Nitro | 3.0.1-alpha.1 |
| Build Tool | Vite | Mới nhất |

### Biến Môi Trường

| Biến | Mô Tả | Ví Dụ |
|------|-------|-------|
| `VITE_AUTH_URL` | OpenAuth server URL | `https://auth.dev.opencode.ai` |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | `pk_test_...` |
| `SST_STAGE` | Deployment stage | `dev`, `production` |

### Các Lệnh Triển Khai

```bash
# Môi trường development
bun run shell-dev      # Mở SST shell cho dev
bun run db-dev         # Chạy migrations trên dev DB

# Môi trường production
bun run shell-prod     # Mở SST shell cho production
bun run db-prod        # Chạy migrations trên production DB
```

## Triển Khai Enterprise (Nitro)

### Ngăn Xếp Công Nghệ

| Thành Phần | Công Nghệ | Phiên Bản |
|------------|-----------|-----------|
| Framework | Nitro | 3.0.1-alpha.1 |
| Runtime | Cloudflare Workers | Mới nhất |
| Frontend | SolidStart | Mới nhất |
| Build Tool | Vite | Mới nhất |
| Storage | Cloudflare R2 / AWS S3 | - |

### Cấu Hình Storage Adapter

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

## Database Migration

### Tool Migration: Drizzle Kit

```bash
# Từ console/core package
bun run db          # Chạy migrations
bun run db-dev      # Chạy migrations trên dev
bun run db-prod     # Chạy migrations trên production
```

## Các Cân Nhắc Về Scale

### Scale Ngang

- Console App (SolidStart): Thiết kế stateless cho phép scale ngang
- Zen API: Nhiều instances để xử lý request song song

### Scale Database (PlanetScale)

| Tính Năng | Lợi Ích |
|-----------|---------|
| Branching | Thay đổi schema không downtime |
| Read replicas | Scale đọc ngang |
| Vitess | Tự động sharding ở quy mô lớn |
| Connection pooling | Sử dụng tài nguyên hiệu quả |

### Rate Limiting

Rate limits được thực thi ở nhiều cấp:
1. Theo IP: Giới hạn request theo IP
2. Theo API Key: Giới hạn usage theo key
3. Theo Model: Giới hạn rate theo model

## Pipeline CI/CD

### Các Giai Đoạn Triển Khai

1. **Build** - Biên dịch code
2. **Test** - Chạy tests
3. **Staging** - Triển khai lên staging
4. **Production** - Triển khai lên production

### Chiến Lược Rollback

1. **SST Rollback**: Sử dụng `sst deploy --rollback` để revert
2. **Database**: Drizzle migrations chỉ forward
3. **Configuration**: Environment variables có thể cập nhật không cần redeploy

## Giám Sát và Quan Sát

### Logging

Hệ thống sử dụng structured logging qua custom logger.

### Thu Thập Metrics

| Metric | Loại | Mô Tả |
|--------|------|--------|
| `model` | tag | Model ID |
| `provider` | tag | Provider ID |
| `tokens.input/output` | counter | Số lượng token |
| `cost.total` | counter | Tổng chi phí |
| `response_length` | histogram | Kích thước response |
| `time_to_first_byte` | histogram | Độ trễ |

### Health Checks

| Endpoint | Kiểm Tra |
|----------|----------|
| `/` (Functions) | Phản hồi cơ bản |
| `/zen/v1/models` | API availability |
| `/auth/status` | Auth availability |

## Xử Lý Sự Cố

### Các Vấn Đề Thường Gặp

| Vấn Đề | Giải Pháp |
|--------|-----------|
| Database connection timeout | Kiểm tra `DATABASE_URL` và network |
| Stripe webhook 500 errors | Xác minh webhook secret và signature |
| Build failures | Xóa `.output` và rebuild |
| Storage permission errors | Xác minh R2/S3 credentials |

### Các Lệnh Debug

```bash
# Kiểm tra database migrations
bun run db status

# Xem SST stage info
sst inspect --stage production

# Xác minh webhook signature
stripe listen --forward-to localhost:3000/stripe/webhook
```

## Tài Liệu Liên Quan

- [Console & Backend Overview](README.md)
- [API Reference](api-reference.md)
