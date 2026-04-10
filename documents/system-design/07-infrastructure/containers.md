# Container Strategy

This document describes the containerization approach for the OpenCode project, including CI acceleration images, runtime containers, and deployment patterns.

## Overview

The project uses Docker containers in multiple contexts:

| Context | Image Type | Registry | Purpose |
|---------|-----------|----------|---------|
| CI Jobs | Build images | GHCR | Accelerate GitHub Actions |
| Runtime | Alpine Linux | Multiple | Self-hosted deployment |
| Development | Multi-stage | Local | Local development |

## CI Build Containers

**Location:** `packages/containers/`

Pre-built images that bake in large, slow-to-install dependencies to accelerate GitHub Actions jobs. These images are designed for Linux jobs that can use `job.container` in workflows.

### Image Hierarchy

```
┌─────────────────────────┐
│        tauri-linux      │  ← Tauri + all Linux build deps
├─────────────────────────┤
│           rust          │  ← Rust (stable, minimal profile)
├─────────────────────────┤
│        bun-node         │  ← Node.js 24 + Bun 1.3.11
├─────────────────────────┤
│          base           │  ← Ubuntu 24.04 + common tools
└─────────────────────────┘
```

### Image Specifications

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

**Contents:**
| Package | Version | Purpose |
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

**Contents:**
| Package | Version | Purpose |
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

**Contents:**
| Package | Version | Purpose |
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

**Contents:**
| Package | Purpose |
|---------|---------|
| libwebkit2gtk-4.1-dev | WebView for Tauri |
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

**Contents:**
| Package | Purpose |
|---------|---------|
| docker.io | Docker CLI for container builds |
| pacman-package-manager | AUR package publishing |

## Build Script

**File:** `packages/containers/script/build.ts`

The build script orchestrates multi-arch image builds using Docker Buildx.

### Usage

```bash
# Build locally (amd64 only)
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts

# Build and push (amd64 + arm64)
REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts --push

# Using environment variable
PUSH=1 REGISTRY=ghcr.io/anomalyco TAG=24.04 bun ./packages/containers/script/build.ts
```

### Build Process

1. **Setup Buildx:** Creates or switches to `opencode` builder
2. **Platform Support:** `linux/amd64,linux/arm64`
3. **Image Order:** Builds in dependency order:
   - `base` → `bun-node` → `rust` → `tauri-linux`
   - `publish` (depends on `bun-node`)
4. **Multi-arch:** Uses `--platform` for cross-compilation

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `REGISTRY` | `ghcr.io/anomalyco` | Container registry prefix |
| `TAG` | `24.04` | Image tag/version |
| `PUSH` / `--push` | false | Enable pushing to registry |

## Runtime Container

**File:** `packages/opencode/Dockerfile`

Alpine-based runtime container for self-hosted deployment.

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

| Stage | Purpose |
|-------|---------|
| `base` | Alpine + runtime dependencies |
| `build-amd64` | x86_64 binary |
| `build-arm64` | ARM64 binary |
| `final` | Runtime based on TARGETARCH |

### Dependencies

| Package | Purpose |
|---------|---------|
| libgcc | GCC runtime library |
| libstdc++ | C++ standard library |
| ripgrep | CLI search (required by opencode) |

## Container Deployment

### GitHub Container Registry

Images are published to GHCR with the following naming:

```
ghcr.io/anomalyco/build/<image>:24.04
```

Examples:
- `ghcr.io/anomalyco/build/bun-node:24.04`
- `ghcr.io/anomalyco/build/rust:24.04`
- `ghcr.io/anomalyco/build/tauri-linux:24.04`

### CI Integration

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

### Local Docker Build

```bash
# Clone repository
git clone https://github.com/anomalyco/opencode.git
cd opencode

# Build base image
docker build -f packages/containers/base/Dockerfile -t opencode-base:24.04 .

# Build all images locally
REGISTRY=localhost:5000 bun ./packages/containers/script/build.ts

# Build and push to registry
docker login ghcr.io
REGISTRY=ghcr.io/your-org bun ./packages/containers/script/build.ts --push
```

## Environment Variables

### Container Runtime

| Variable | Default | Description |
|----------|---------|-------------|
| `BUN_RUNTIME_TRANSPILER_CACHE_PATH` | 0 | Disable cache in ephemeral containers |

### Build Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `REGISTRY` | ghcr.io/anomalyco | Container registry |
| `TAG` | 24.04 | Image tag |
| `BUN_VERSION` | From package.json | Bun version |
| `NODE_VERSION` | 24.4.0 | Node.js version |
| `RUST_TOOLCHAIN` | stable | Rust channel |

## Volume Management

### For CI Containers

CI containers typically don't require persistent volumes:
- Source code mounted via volume or checkout
- Dependencies cached via Docker layers
- Build artifacts uploaded as artifacts

### For Runtime Containers

```yaml
# docker-compose.yml example
services:
  opencode:
    image: ghcr.io/anomalyco/opencode:latest
    volumes:
      - ./data:/data  # Project data
      - ./config:/config  # Configuration
    environment:
      - OPENCODE_API_KEY=${OPENCODE_API_KEY}
    restart: unless-stopped
```

## Security Considerations

### Minimal Base Images

| Image | Base | Size (approx.) |
|-------|------|-----------------|
| CI (base) | Ubuntu 24.04 | ~200MB |
| Runtime | Alpine Linux | ~50MB |

### Best Practices

1. **Multi-stage builds:** Separate build from runtime
2. **Minimal dependencies:** Only install required packages
3. **Non-root user:** Consider running as non-root in production
4. **Health checks:** Implement startup verification
5. **Resource limits:** Set CPU/memory limits

### Example: Secure Runtime Container

```dockerfile
FROM alpine:3.19

RUN addgroup -g 1000 opencode && \
    adduser -u 1000 -G opencode -s /bin/sh -D opencode

COPY --chown=opencode:opencode dist/opencode-linux-musl/bin/opencode /usr/local/bin/

USER opencode
ENTRYPOINT ["opencode"]
```

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Buildx not available | Install Docker with buildx: `docker buildx install` |
| QEMU not configured | Setup QEMU: `docker run --rm --privileged multiarch/qemu-user-static --reset -p yes` |
| Permission denied (GHCR) | Ensure `packages: write` permission in workflow |
| Multi-arch build fails | Verify QEMU registration: `docker buildx inspect --bootstrap` |

### Verification Commands

```bash
# Check available builders
docker buildx ls

# Verify QEMU support
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes

# Test multi-arch build
docker buildx build --platform linux/amd64,linux/arm64 -f packages/containers/base/Dockerfile -t test:base .

# Inspect image layers
docker history ghcr.io/anomalyco/build/bun-node:24.04
```

## Related Documentation

- [Infrastructure Overview](./README.md)
- [CI/CD Pipeline](./ci-cd.md)
- [Development Guide](./development.md)