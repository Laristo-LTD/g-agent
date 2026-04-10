# Chiến Lược Container

Tài liệu này mô tả cách tiếp cận container hóa cho dự án OpenCode, bao gồm các CI acceleration images, runtime containers và các pattern triển khai.

## Tổng Quan

Dự án sử dụng Docker containers trong nhiều ngữ cảnh:

| Ngữ Cảnh | Loại Image | Registry | Mục Đích |
|---------|-----------|----------|---------| 
| CI Jobs | Build images | GHCR | Tăng tốc GitHub Actions |
| Runtime | Alpine Linux | Multiple | Triển khai tự lưu trữ |
| Development | Multi-stage | Local | Phát triển cục bộ |

## CI Build Containers

**Vị trí:** `packages/containers/`

Các image được build sẵn chứa các dependencies lớn, chậm cài đặt để tăng tốc GitHub Actions jobs. Các image này được thiết kế cho các Linux jobs có thể sử dụng `job.container` trong workflows.

### Hệ Thống Phân Cấp Image

```
┌─────────────────────────┐
│        tauri-linux      │  ← Tauri + tất cả Linux build deps
├─────────────────────────┤
│           rust          │  ← Rust (stable, minimal profile)
├─────────────────────────┤
│        bun-node         │  ← Node.js 24 + Bun 1.3.11
├─────────────────────────┤
│          base           │  ← Ubuntu 24.04 + common tools
└─────────────────────────┘
```

### Thông Số Image

#### Base Image (`base`)

**Dockerfile:** `packages/containers/base/Dockerfile`

```dockerfile
FROM ubuntu:24.04

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    curl \
    git \
    jq \
    openssh-client \
    pkg-config \
    python3 \
    unzip \
    xz-utils \
    zip \
  && rm -rf /var/lib/apt/lists/*
```

**Nội dung:**
| Package | Phiên Bản | Mục Đích |
|---------|---------|---------| 
| build-essential | latest | C/C++ compilation |
| git | system | Version control |
| curl | system | HTTP requests |
| jq | system | JSON processing |
| openssh-client | system | SSH operations |
| python3 | system | Script execution |

#### Bun-Node Image (`bun-node`)

**Dockerfile:** `packages/containers/bun-node/Dockerfile`

```dockerfile
ARG REGISTRY=ghcr.io/anomalyco
FROM ${REGISTRY}/build/base:24.04

ARG NODE_VERSION=24.4.0
ARG BUN_VERSION=1.3.11

ENV BUN_INSTALL=/opt/bun
ENV PATH=/opt/bun/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

RUN set -euo pipefail; \
  arch=$(uname -m); \
  node_arch=x64; \
  if [ "$arch" = "aarch64" ]; then node_arch=arm64; fi; \
  curl -fsSL "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-${node_arch}.tar.xz" \
  | tar -xJf - -C /usr/local --strip-components=1; \
  corepack enable

RUN set -euo pipefail; \
  curl -fsSL https://bun.sh/install | bash -s -- "bun-v${BUN_VERSION}"; \
  bun --version; \
  node --version; \
  npm --version
```

**Nội dung:**
| Package | Phiên Bản | Mục Đích |
|---------|---------|---------| 
| Node.js | 24.4.0 | JavaScript runtime |
| Bun | 1.3.11 | Fast JS runtime |
| npm | bundled | Package manager |

#### Rust Image (`rust`)

**Dockerfile:** `packages/containers/rust/Dockerfile`

```dockerfile
ARG REGISTRY=ghcr.io/anomalyco
FROM ${REGISTRY}/build/bun-node:24.04

ARG RUST_TOOLCHAIN=stable

ENV CARGO_HOME=/opt/cargo
ENV RUSTUP_HOME=/opt/rustup
ENV PATH=/opt/cargo/bin:/opt/bun/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

RUN set -euo pipefail; \
  curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain "${RUST_TOOLCHAIN}"; \
  rustc --version; \
  cargo --version
```

**Nội dung:**
| Package | Phiên Bản | Mục Đích |
|---------|---------|---------| 
| Rust | stable | Rust toolchain |
| cargo | bundled | Package manager |

#### Tauri-Linux Image (`tauri-linux`)

**Dockerfile:** `packages/containers/tauri-linux/Dockerfile`

```dockerfile
ARG REGISTRY=ghcr.io/anomalyco
FROM ${REGISTRY}/build/rust:24.04

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    libappindicator3-dev \
    libwebkit2gtk-4.1-dev \
    librsvg2-dev \
    patchelf \
  && rm -rf /var/lib/apt/lists/*
```

**Nội dung:**
| Package | Mục Đích |
|---------|---------| 
| libwebkit2gtk-4.1-dev | WebView cho Tauri |
| libappindicator3-dev | System tray |
| librsvg2-dev | SVG rendering |
| patchelf | ELF patching |

#### Publish Image (`publish`)

**Dockerfile:** `packages/containers/publish/Dockerfile`

```dockerfile
ARG REGISTRY=ghcr.io/anomalyco
FROM ${REGISTRY}/build/bun-node:24.04

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    docker.io \
    pacman-package-manager \
  && rm -rf /var/lib/apt/lists/*
```

**Nội dung:**
| Package | Mục Đích |
|---------|---------| 
| docker.io | Docker CLI cho container builds |
| pacman-package-manager | AUR package publishing |

## Build Script

**File:** `packages/containers/script/build.ts`

Build script điều phối multi-arch image builds sử dụng Docker Buildx.

### Cách Sử Dụng

```bash
# Build cục bộ (amd64 only)
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts

# Build và push (amd64 + arm64)
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts --push

# Sử dụng biến môi trường
PUSH=1 REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts
```

### Quá Trình Build

1. **Setup Buildx:** Tạo hoặc chuyển sang builder `opencode`
2. **Platform Support:** `linux/amd64,linux/arm64`
3. **Image Order:** Build theo thứ tự phụ thuộc:
   - `base` → `bun-node` → `rust` → `tauri-linux`
   - `publish` (phụ thuộc `bun-node`)
4. **Multi-arch:** Sử dụng `--platform` cho cross-compilation

### Các Biến Môi Trường

| Biến | Mặc Định | Mô Tả |
|----------|---------|-------------|
| `REGISTRY` | `ghcr.io/anomalyco` | Container registry prefix |
| `TAG` | `24.04` | Image tag/version |
| `PUSH` / `--push` | false | Bật push lên registry |

## Runtime Container

**File:** `packages/opencode/Dockerfile`

Alpine-based runtime container cho triển khai tự lưu trữ.

```dockerfile
FROM alpine AS base

ARG BUN_RUNTIME_TRANSPILER_CACHE_PATH=0
ENV BUN_RUNTIME_TRANSPILER_CACHE_PATH=${BUN_RUNTIME_TRANSPILER_CACHE_PATH}
RUN apk add libgcc libstdc++ ripgrep

FROM base AS build-amd64
COPY dist/opencode-linux-x64-baseline-musl/bin/opencode /usr/local/bin/opencode

FROM base AS build-arm64
COPY dist/opencode-linux-arm64-musl/bin/opencode /usr/local/bin/opencode

ARG TARGETARCH
FROM build-${TARGETARCH}
RUN opencode --version
ENTRYPOINT ["opencode"]
```

### Multi-Stage Build

| Stage | Mục Đích |
|-------|---------| 
| `base` | Alpine + runtime dependencies |
| `build-amd64` | x86_64 binary |
| `build-arm64` | ARM64 binary |
| `final` | Runtime dựa trên TARGETARCH |

### Các Dependencies

| Package | Mục Đích |
|---------|---------| 
| libgcc | GCC runtime library |
| libstdc++ | C++ standard library |
| ripgrep | CLI search (required bởi opencode) |

## Triển Khai Container

### GitHub Container Registry

Images được publish lên GHCR với naming sau:

```
ghcr.io/anomalyco/build/<image>:24.04
```

Ví dụ:
- `ghcr.io/anomalyco/build/bun-node:24.04`
- `ghcr.io/anomalyco/build/rust:24.04`
- `ghcr.io/anomalyco/build/tauri-linux:24.04`

### Tích Hợp CI

```yaml
# .github/workflows/containers.yml
jobs:
  build:
    runs-on: blacksmith-4vcpu-ubuntu-2404
    container:
      image: ghcr.io/anomalyco/build/bun-node:24.04
    steps:
      - uses: actions/checkout@v4
      # ... additional steps
```

### Docker Build Cục Bộ

```bash
# Clone repository
git clone https://github.com/anomalyco/opencode.git
cd opencode

# Build base image
docker build -f packages/containers/base/Dockerfile -t opencode-base:24.04 .

# Build tất cả images cục bộ
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts

# Build và push lên registry
docker login ghcr.io
REGISTRY=ghcr.io/your-org bun ./packages/containers/script/build.ts --push
```

## Các Biến Môi Trường

### Container Runtime

| Biến | Mặc Định | Mô Tả |
|----------|---------|-------------|
| `BUN_RUNTIME_TRANSPILER_CACHE_PATH` | 0 | Vô hiệu hóa cache trong ephemeral containers |

### Build Arguments

| Argument | Mặc Định | Mô Tả |
|----------|---------|-------------|
| `REGISTRY` | ghcr.io/anomalyco | Container registry |
| `TAG` | 24.04 | Image tag |
| `BUN_VERSION` | Từ package.json | Phiên bản Bun |
| `NODE_VERSION` | 24.4.0 | Phiên bản Node.js |
| `RUST_TOOLCHAIN` | stable | Rust channel |

## Quản Lý Volume

### Cho CI Containers

CI containers thường không cần persistent volumes:
- Source code được mount qua volume hoặc checkout
- Dependencies được cache qua Docker layers
- Build artifacts được upload như artifacts

### Cho Runtime Containers

```yaml
# docker-compose.yml example
services:
  opencode:
    image: ghcr.io/anomalyco/opencode:latest
    volumes:
      - ./data:/data  # Dữ liệu project
      - ./config:/config  # Cấu hình
    environment:
      - OPENCODE_API_KEY=${OPENCODE_API_KEY}
    restart: unless-stopped
```

## Các Cân Nhắc Bảo Mật

### Base Image Tối Giản

| Image | Base | Kích Thước (approx.) |
|-------|------|-----------------| 
| CI (base) | Ubuntu 24.04 | ~200MB |
| Runtime | Alpine Linux | ~50MB |

### Các Thực Hành Tốt Nhất

1. **Multi-stage builds:** Tách build khỏi runtime
2. **Minimal dependencies:** Chỉ cài đặt các packages cần thiết
3. **Non-root user:** Cân nhắc chạy như non-root trong production
4. **Health checks:** Triển khai startup verification
5. **Resource limits:** Đặt CPU/memory limits

### Ví Dụ: Secure Runtime Container

```dockerfile
FROM alpine:3.19

RUN addgroup -g 1000 opencode && \
    adduser -u 1000 -G opencode -s /bin/sh -D opencode

COPY --chown=opencode:opencode dist/opencode-linux-musl/bin/opencode /usr/local/bin/

USER opencode
ENTRYPOINT ["opencode"]
```

## Xử Lý Sự Cố

### Các Vấn Đề Thường Gặp

| Vấn Đề | Giải Pháp |
|-------|----------| 
| Buildx not available | Cài đặt Docker với buildx: `docker buildx install` |
| QEMU not configured | Setup QEMU: `docker run --rm --privileged multiarch/qemu-user-static --reset -p yes` |
| Permission denied (GHCR) | Đảm bảo `packages: write` permission trong workflow |
| Multi-arch build fails | Xác minh QEMU registration: `docker buildx inspect --bootstrap` |

### Các Lệnh Kiểm Tra

```bash
# Kiểm tra các builders khả dụng
docker buildx ls

# Xác minh QEMU support
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes

# Test multi-arch build
docker buildx build --platform linux/amd64,linux/arm64 -f packages/containers/base/Dockerfile -t test:base .

# Inspect image layers
docker history ghcr.io/anomalyco/build/bun-node:24.04
```

## Tài Liệu Liên Quan

- [Tổng Quan Hạ Tầng](./README.md)
- [Chi Tiết Pipeline CI/CD](./ci-cd.md)
- [Hướng Dẫn Phát Triển](./development.md)
