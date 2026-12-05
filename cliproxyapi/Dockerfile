# syntax=docker/dockerfile:1
# CLIProxyAPIPlus Dockerfile（唯一构建，发布为 :latest）
# 构建 context 由 workflow 准备：根目录是固定 SHA 的 CLIProxyAPI 源码，
# central-plugins/ 下是固定 SHA 的内置插件源码（均已通过静态审查）。
#
# 必须 CGO_ENABLED=1：只有 CGO 构建才包含 internal/pluginhost 的 dlopen 加载器。
# 必须 glibc（Debian）：插件是 Go c-shared 库，链接 libc.so.6，Alpine（musl）加载不了。
# 宿主与插件用同一个 builder 编译，glibc 版本与运行时 trixie 一致。

# ===========================
# Stage 1: 编译 CLIProxyAPIPlus（CGO）
# ===========================
FROM golang:1.27-trixie AS api-builder

WORKDIR /build

COPY . .

RUN go mod download

ARG VERSION=dev
ARG BUILD_DATE
ARG COMMIT_SHA

RUN CGO_ENABLED=1 GOOS=linux go build \
    -ldflags="-s -w \
    -X 'main.Version=${VERSION}-plus' \
    -X 'main.BuildDate=${BUILD_DATE}' \
    -X 'main.Commit=${COMMIT_SHA}'" \
    -o /build/CLIProxyAPIPlus \
    ./cmd/server/

# ===========================
# Stage 2: 从审查过的源码编译内置插件
# ===========================
FROM golang:1.27-trixie AS plugin-builder

ENV CGO_ENABLED=1 GOOS=linux GOTOOLCHAIN=local GOFLAGS=-mod=readonly

# 插件 ID 取自文件名，必须与插件管理页面使用的 /v0/management/plugins/<id> 一致
COPY central-plugins/antigravity-priority /src/antigravity-priority
RUN cd /src/antigravity-priority \
    && go build -buildmode=c-shared -trimpath -ldflags="-s -w" \
       -o /out/antigravity-priority.so .

COPY central-plugins/cpa-workbuddy /src/cpa-workbuddy
RUN cd /src/cpa-workbuddy \
    && go mod download \
    && go build -buildmode=c-shared -trimpath -ldflags="-s -w" \
       -o /out/cpa-workbuddy.so ./cmd/cpa-workbuddy

# ===========================
# Stage 3: 从审查过的源码构建管理面板 management.html
# ===========================
# CPA 默认每 3 小时从 GitHub 下载最新面板；镜像改为内置固定 SHA 的审查版本，
# 配合 config.yaml 的 management.disable-auto-update-panel: true 使用。
FROM oven/bun:1.4-debian AS bun-binary

# 上游 release 用 Node + bun：bun 只负责安装依赖，vite 跑在 Node 上。
# 若在没有 Node 的 oven/bun 镜像里构建，vite 会改由 bun 运行，产物与官方 release 不一致；
# 用 Node 镜像 + bun 二进制即可逐字节复现官方 management.html。
FROM node:26-trixie-slim AS panel-builder

COPY --from=bun-binary /usr/local/bin/bun /usr/local/bin/bun
COPY central-panel/ /src/panel/
WORKDIR /src/panel
# --ignore-scripts：不执行任何依赖的安装脚本（只有 sass 的可选依赖 @parcel/watcher 与仅 macOS 的 fsevents 带脚本）
RUN bun install --frozen-lockfile --ignore-scripts
ARG PANEL_VERSION=dev
# 审查时确认的官方 release 附件 sha256；构建结果必须逐字节一致，否则构建失败
ARG PANEL_SHA256
# vite.config.ts 优先读取 VERSION 环境变量作为面板版本号（构建上下文里没有 .git）
RUN test -n "${PANEL_SHA256}" \
    && VERSION="${PANEL_VERSION}" bun run build \
    && echo "${PANEL_SHA256}  dist/index.html" | sha256sum -c - \
    && cp dist/index.html /management.html

# ===========================
# Stage 4: 最终 Runner 镜像（glibc）
# ===========================
FROM debian:trixie-slim AS runner

# wget 供健康检查使用（slim 镜像默认没有）
RUN apt-get update \
    && apt-get install -y --no-install-recommends tzdata ca-certificates wget \
    && rm -rf /var/lib/apt/lists/*

ENV TZ=Asia/Shanghai
RUN ln -sf /usr/share/zoneinfo/${TZ} /etc/localtime && \
    echo "${TZ}" > /etc/timezone

WORKDIR /app

COPY --from=api-builder /build/CLIProxyAPIPlus /app/CLIProxyAPIPlus
COPY --from=api-builder /build/config.example.yaml /app/config.example.yaml

# 内置插件放在默认插件目录 /app/plugins（config.yaml 的 plugins.dir 默认 "plugins"，相对工作目录）。
# 不要把宿主机目录挂载到 /app/plugins，否则会遮住内置插件。
# 插件默认不加载：需要 plugins.enabled: true，且每个插件在 plugins.configs.<id>.enabled 中单独开启。
# 只复制 .so（c-shared 构建同时生成的 .h 头文件运行时不需要）
COPY --from=plugin-builder /out/*.so /app/plugins/

# 管理面板：config 在 /app/config.yaml 时静态目录为 /app/static。文件存在且关闭自动更新时，CPA 不会再下载。
COPY --from=panel-builder /management.html /app/static/management.html

# 插件状态写在相对工作目录的 data/<插件 ID>/ 下，需要持久化时挂载 /app/data
RUN mkdir -p /app/logs /app/data

EXPOSE 8317

# /v1/models 需要 API Key，会被判为不健康；改为检查根路径返回的服务标识
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -q -T 3 -O - http://127.0.0.1:8317/ | grep -q 'CLI Proxy API' || exit 1

ENTRYPOINT ["./CLIProxyAPIPlus"]
