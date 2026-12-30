# Watchtower v1.27.0 中央交付增量审查

**通过**。在中央源码白名单、固定 Go 构建镜像与 scratch 运行环境内，未发现本次增量引入恶意代码或恶意依赖的证据。[已批准的 v1.26.0](https://github.com/naiba/Dockerfiles/blob/986055528046cbcb9d9d641c93d5830015c1f2e9/watchtower/incremental-review-evidence.json) 对应 `8debbc3270fad46386fa5e432906f13f4ef1e88e`。[正式版 v1.27.0](https://github.com/nicholas-fedor/watchtower/releases/tag/v1.27.0) 的附注标签对象 `ff96ecbdfda2011ffef8bec546be0dfb84cc7899` 解引用到 [`bf607e4be3550fbf85976b51df3853efd12737bf`](https://github.com/nicholas-fedor/watchtower/commit/bf607e4be3550fbf85976b51df3853efd12737bf)。

[官方比较](https://github.com/nicholas-fedor/watchtower/compare/8debbc3270fad46386fa5e432906f13f4ef1e88e...bf607e4be3550fbf85976b51df3853efd12737bf) 含 103 个提交、284 项变更。重建两端 Git 树后按改名两端分别统计，共 285 个变更路径。中央构建白名单内的 74 个非测试路径共核对 145 个 Git blob，包含两份模块清单和 72 个 Go 文件。Go 增删合计 6,159 行，其中 9 个文件属于主程序未导入的模拟实现。

- **认证与重定向**　`internal/api/auth/auth.go:118–178` 核验令牌并按凭据来源处理跨站请求。`internal/registry/auth/trust.go:300` 可通过 `REPO_REGISTRY` 限定环境凭据适用的仓库。`client.go:171` 在同主机、同协议、同有效端口或同主机 HTTP 80 升级至 HTTPS 443 时允许转发凭据。
- **Git 构建**　`internal/update/rebuild/build.go:118` 从 `internal/git/auth.go:48–63` 获取 HTTPS 仓库凭据。`internal/container/image/build.go:100–152,208–244,290–324` 通过 Docker 守护进程的会话为 BuildKit 拉取源码，密钥按目标主机命名，后续构建另开不带密钥的会话。传统构建器仍接收含凭据的远程地址。BuildKit v0.35.2 从间接依赖转为直接依赖，版本未变。
- **容器替换**　`internal/compose/apply/client.go:426,548` 按名称、标签和原容器状态移除或改名中断的替代实例，并处理需重新加入命名空间的服务。`internal/update/update.go:1211` 记录接受的镜像 ID。`internal/container/recreate/recreate.go:197–204,228` 检查新容器的镜像，必要时强制删除新容器及匿名卷，按镜像 ID 重建。
- **自更新恢复**　`internal/update/selfupdate/ephemeral.go:232,450` 协调新旧实例。`rename.go:213,256` 可将旧实例的重启策略从 `unless-stopped` 暂改为 `always`，交接失败时尝试恢复原名、启动实例和还原策略。`orphan_recovery.go:168,247,301` 按替换链与镜像标记处理遗留实例。部分恢复步骤在调用取消后仍可限时执行。
- **通知与依赖**　`internal/observability/notify/notifier.go:331` 和 `send.go:156,190` 使用配置的通知服务。Shoutrrr v0.29.0 的 `pkg/services/push/mqtt/mqtt_service.go:377–431` 与 `mqtt_connection.go:143–155` 按配置连接代理服务器并向指定主题发送报告。MQTT 传输改用 mqtt-client 及其 WebSocket 适配器和 coder/websocket。核对 3 项新增和 25 项升级依赖的来源、选定版本与校验和，静态导入范围涉及其中 26 项。

Go 1.27.5、构建镜像摘要和源码白名单未变。静态导入按 Linux 双架构的文件与构建条件估算，未在本地构建、执行或测试上游。详见[增量证据](incremental-review-evidence.json)与[批准记录](review-approval.json)。

---

# Watchtower v1.26.0 中央交付增量审查

**通过**。仅限中央源码白名单、固定 Go 构建镜像与 scratch 运行环境。[已批准的 v1.25.1](https://github.com/naiba/Dockerfiles/blob/39a849a8526946f5a0697352594375e7a41ebb7c/watchtower/incremental-review-evidence.json) 为 `1293c2992939d07eb1ea4c14b5044da97784753e`。[正式版 v1.26.0](https://github.com/nicholas-fedor/watchtower/releases/tag/v1.26.0) 的附注标签对象 `999432526974bab58b87befe8c27479d40a308c5` 解引用到 [`8debbc3270fad46386fa5e432906f13f4ef1e88e`](https://github.com/nicholas-fedor/watchtower/commit/8debbc3270fad46386fa5e432906f13f4ef1e88e)。

[官方比较](https://github.com/nicholas-fedor/watchtower/compare/1293c2992939d07eb1ea4c14b5044da97784753e...8debbc3270fad46386fa5e432906f13f4ef1e88e) 共 115 个提交，文件列表在 300 项处截断。对比两端完整文件树的对象和模式，得到 455 个变更路径，改名两端分别计数。核对构建输入的 Git blob，按调用链阅读 94 个 Go 文件的 11,078 行增删，另核对移除的 Swagger 生成文件与指令。

- `cmd/root.go:403–404` 仅在配置签名策略且非健康检查时加载策略。`internal/container/image/trust/policy.go:232` 和 `sigstore.go:174,868,1023–1033` 读取指定的策略、公钥和信任根。需要公共根时从 Sigstore 默认 TUF 源 `https://tuf-repo-cdn.sigstore.dev` 获取元数据及信任根，HTTP 超时 30 秒，关闭本地缓存，内存缓存 24 小时。
- `internal/container/image/signature.go:75` 按镜像或指定签名仓库获取拉取凭据。`internal/registry/digest/repository.go:117–223,275–401` 沿用认证挑战、重定向目标和原主机重试，读取清单、引用及内容。`created.go:872–916` 显式处理 302/307 时只在协议和主机一致时转发授权头。未发现执行签名载荷的路径。
- `internal/api/routes/openapi.go:53–55,94,208` 和 `update.go:41` 在 Fiber 上注册 Huma 操作，保留受保护接口的鉴权和超时。事件流单独校验令牌。接口描述在本地生成，关闭 Huma 默认文档路由。
- `internal/container/client/client.go:849` 和 `internal/update/schedule/start_trigger.go:170` 通过 Docker 事件、配置和过滤器选择启动时更新的容器。容器标签可影响调度、已停止容器的处理、清理、通知及签名要求。`internal/update/restart/replacement.go:100,225,309,357` 和 `selfupdate/orphan_recovery.go:159` 在替换中断后可继续恢复，涉及移除未启用的替代实例、恢复旧名、修改重启策略或启动替代实例。
- `internal/observability/notify/notifier.go:331` 和 `send.go:156,190` 把通知发送给已配置的服务，内容可含镜像、容器名及错误。Shoutrrr 新增的 Fluxer、Healthchecks 使用配置主机，选择 Watchgoose 时向 `https://watchgoose.com/ping/` 下的检查地址发送消息。
- 核对 30 项新增和 25 项升级依赖的来源、版本与校验和。静态导入范围涉及其中 53 项，按敏感调用追踪了信任根下载、Rekor 解析、通知、网络路由与文件操作。未发现恶意代码或恶意依赖的证据。

Go 1.27.5、构建镜像摘要与源码白名单未变。仅做静态核验，导入范围按文件和构建条件估算，未在本地构建、执行或测试上游。详见[增量证据](incremental-review-evidence.json)与[批准记录](review-approval.json)。

---

# Watchtower v1.25.1 构建镜像更新

**通过**。沿用[已批准的 v1.25.1 源码与依赖审查](https://github.com/naiba/Dockerfiles/blob/569f3819a75c33bde02cd22ed2905f99b051c869/watchtower/incremental-review-evidence.json)，上游仍为 `1293c2992939d07eb1ea4c14b5044da97784753e`。

核验 Docker Hub 官方 `golang:1.27.5-alpine3.25` 的 linux/amd64 清单及配置摘要。根文件系统从 Alpine 3.25.0 更新至 3.25.1，固定清单改为 `sha256:bb0124fdd77229d64a02467c0767f5b4f5909e3a16698c50044e5c9c972eddc5`。[构建配方](https://github.com/docker-library/golang/tree/6a281cfd65917e30ce60ab1398cf98e1e661c124/1.27/alpine3.25) 和 Go SDK 层未变。最终 scratch 镜像仍只复制程序与 CA 证书。

本地使用 Go 1.27.5 按中央参数交叉编译 linux/amd64、linux/arm64 均通过。未执行产物，未逐层审查基础系统源码。新旧摘要和批准记录见[增量证据](incremental-review-evidence.json)与[构建门禁](review-approval.json)。

---

# Watchtower v1.25.1 中央交付增量审查

**结论：通过，仅限中央构建白名单、固定 Go builder 与 scratch 运行边界。**

基线 v1.25.0 `5dedd4170f98e98ca0a0ecd08af9a721aa83a4e3` → 候选 v1.25.1 `1293c2992939d07eb1ea4c14b5044da97784753e`。正式 release 非 draft/prerelease，annotated tag 对象 `92df85284dc8452db087bf983ea6348cd10a749d` 解引用到候选完整 SHA。

- 127 个提交、128 个变更路径。`go list -deps` 从 `main` 重算可达性（linux amd64/arm64、CGO=0、`timetzdata`）：98 个包全部在 `cmd/ internal/` 内，COPY 白名单不变；可达变更文件 39 个、约 2.5k 行差异全量筛查。
- **Registry 认证与重定向（逐段阅读并与 v1.25.0 对比）：** 挑战请求的重定向改为记录协议加主机；挑战离开 registry 主机或从 HTTPS 降级为 HTTP 时仍拒绝 Basic 认证；Bearer 凭据处理与旧版逐行一致；manifest 请求和旧版一样发往挑战重定向后的主机，现在保留其协议，镜像源被重定向回 registry 时继续使用镜像源。没有新的凭据流向。
- **其他：** 每次扫描使用独立的 registry 会话；拉取被拒时报告错误而不是当作已是最新；识别本地构建的镜像；生命周期钩子只设 GID 时保留容器用户；Compose 重建后重新绑定依赖容器。没有新 URL、进程执行、文件写入、Docker 权限或挂载变化。
- **依赖：** 中央构建可达的模块中 39 个升级，新增 go-openapi 官方的 `core/json` 与 `go-yaml`（proxy Origin 指向 go-openapi 的 GitHub tag），无移除；`go mod verify` 全部通过。逐模块对比可达包的非测试源码差异：命中只有 compress 解码器与 gofiber/schema 反射中的 unsafe、moby/sys 的 Windows 专用文件，以及 fsutil 为避免跟随符号链接加上的 `O_EXCL`。两个新模块全量筛查：`os.WriteFile` 只在不可达的代码生成工具里，`init()` 只填关键字表。
- `go 1.27.5` 未变，builder 摘要与 COPY 白名单不变，仅更新版本与源码 pin；批准门禁已重算散列。本地用 go1.27.5 按中央参数交叉编译 amd64/arm64 通过，`internal/registry/...` 测试通过。

[增量证据](incremental-review-evidence.json)；[批准门禁](review-approval.json)。依赖差异只做模式筛查；未做扫描。不部署或重启服务。以下为历史记录。

---

# Watchtower v1.25.0 中央交付增量审查

**结论：通过，仅限中央构建白名单、固定 Go builder 与 scratch 运行边界。**

基线 v1.24.3 `eefdc7a89a54d678e81ba472e92fd0796dfd3230` → 候选 v1.25.0 `5dedd4170f98e98ca0a0ecd08af9a721aa83a4e3`。正式 release 非 draft/prerelease，annotated tag 对象 `a483c5f3d16a2bdfd3f4432f0a51baa76aa0b7b3` 解引用到候选完整 SHA。

- 173 个提交、170 个变更路径。用 `go list -deps` 从 `main` 做可达性分析（linux amd64/arm64、CGO=0、`timetzdata`）：98 个包全部在 `cmd/ internal/` 内，COPY 白名单不变；可达变更文件 43 个、约 6,057 行差异全量筛查，自更新编排容器、卷清理、Compose 环境导出、重启替换流程逐段阅读。
- **自更新编排容器：** 挂载改为只取 Watchtower 自身容器上提供 Docker socket 和 `DOCKER_CERT_PATH` 下 ca/cert/key.pem 的那几个挂载；照搬自身的网络模式、所连网络、DNS、ExtraHosts、SecurityOpt、UsernsMode、日志配置。没有 Privileged、CapAdd 或新的宿主机路径。传入的环境变量只多了卷清理、CPU 拷贝模式、日志级别/格式等非敏感设置，不含通知 URL 或凭据。
- **卷清理：** 新增 `VolumeRemove`（非强制），只在开启 `--remove-volumes` 时，删除 Watchtower 自己用标签记录、且挂在被删容器上的匿名卷。
- **其他：** 重启替换流程重写（新 `restart/replacement.go` 只用已有的容器操作）；新增 `--notification-report-skip-unchanged`；Compose 重建的服务强制 `pull_policy: build`。没有新 URL、进程执行、文件写入或网络目标。
- **依赖：** 中央构建可达的模块中 37 个升级、新增 `go.opentelemetry.io/proto/slim/otlp`、去掉 `cenkalti/backoff/v5`。`go mod verify` 全部与 go.sum 一致；逐模块对比可达包的非测试源码差异并做敏感筛查。go-brrr 改用 pseudo-version `7f3bd1ff320b`（proxy Origin 与 GitHub 提交一致，即默认分支最新提交）：命中全是 brotli 解码热路径的 unsafe 指针读写，没有 I/O。otel 只新增 `OTEL_GO_X_*` 实验开关读取；shoutrrr 约 4.9k 行无新 URL，目标仍由运营方通知 URL 决定。
- **中央边界变更：** 上游 `go.mod` 要求 `go 1.27.5`，builder 换成官方 `golang:1.27.5-alpine3.25` 的 linux/amd64 manifest `sha256:8880bf9b77fb0f31eaf36b526f5a11eeaa808318e3d54468af6ec8771f2229fb`（index `sha256:373193bc…`，config `sha256:6285793f…`，`GOLANG_VERSION=1.27.5`）。其余白名单、CGO=0、readonly、timetzdata、scratch 运行时不变；批准门禁已重算散列。本地用 go1.27.5 按中央参数交叉编译 amd64/arm64 通过。

[增量证据](incremental-review-evidence.json)；[批准门禁](review-approval.json)。依赖差异只做模式筛查；没有运行测试或扫描。不部署或重启服务。以下为历史记录。

---

# Watchtower v1.24.3 中央交付增量审查

**结论：通过，仅限中央构建白名单、固定 Go builder 与 scratch 运行边界。**

基线 v1.24.2 `c1b68f690828b7cb0270d74a51db4eefd483d3c9` → 候选 v1.24.3 `eefdc7a89a54d678e81ba472e92fd0796dfd3230`。正式 release 非 draft/prerelease，annotated tag 对象 `9a6091d4b030544beb593fecb6254d2b5408d82f` 解引用到候选完整 SHA。

- 40 个变更路径，与 compare 一致；从 `main` 静态可达的实质差异 1,145 行全量筛查，重建/清理/重启相关改动逐段阅读。
- **代码：** 新增 `IsWatchtowerInstance`，把自更新用的临时编排容器排除在清理和作用域匹配之外；重启分组、排序和进度状态调整；去掉启动时 1 秒等待。没有新 URL、进程执行、环境变量、文件写入或 Docker 权限/挂载变化。
- **依赖：** 8 个 require 变化，6 个在构建中可达（compose v5.8.1、fasthttp v1.81.0 等），新旧 zip 的 h1 与 go.sum、sum.golang.org 一致，可达包差异筛查无敏感新增。
- `go 1.27.4` 未变，builder 摘要与 COPY 白名单不变，仅更新版本与源码 pin；批准门禁已重算散列。审查后按中央参数本地编译 amd64/arm64 验证通过。

[增量证据](incremental-review-evidence.json)；[批准门禁](review-approval.json)；本地证据 `/root/upstream-release-review/watchtower-v1.24.3/`。不部署或重启服务。以下为历史记录。

---

# Watchtower v1.24.2 中央交付增量审查

**结论：通过，仅限中央构建白名单、固定 Go builder 与 scratch 运行边界。**

基线 v1.24.1 `f45081047d683daceb9d3196dc8569bb6b534879` → 候选 v1.24.2 `c1b68f690828b7cb0270d74a51db4eefd483d3c9`。正式 release 非 draft/prerelease，annotated tag 对象 `25684c0ede7468fb7393aa6a84e8635fa68a958f` 解引用到候选完整 SHA。

- 159 个变更路径，与 compare 一致；从 `main` 静态可达的变更 Go 文件 53 个，实质差异 9,322 行全量筛查，容器重建、自更新、git 凭据链逐段阅读。
- **容器重建：** 重新绑定的容器只会把它自己已有的匿名卷重新挂回（nocopy），不新增宿主机路径。
- **自更新：** 既有的 orchestrator 机制，常量改为导出，新增由 Watchtower 自己写入辅助容器的 `WT_ORCHESTRATOR_NETWORK_CONTAINER`。
- **Git：** 认证和 tag/API 请求只发往仓库的克隆主机或运营方配置的 API 源。
- **依赖：** 21 个 require 变化，17 个在构建中可达，新旧 zip 的 h1 均与 go.sum、sum.golang.org 一致。`docker/secrets-engine` 客户端 v0.2.2 → v1.0.0 用自研 protobuf-over-HTTP 替换了 connectrpc，传输层只拨本机 unix socket；shoutrrr v0.25.1 的请求目标仍由运营方通知 URL 决定。
- `go 1.27.4` 未变，builder 摘要与 COPY 白名单不变，仅更新版本与源码 pin；批准门禁已重算散列。审查后按中央参数本地编译 amd64/arm64 验证。

[增量证据](incremental-review-evidence.json)；[批准门禁](review-approval.json)；本地证据 `/root/upstream-release-review/watchtower-v1.24.2/`。不部署或重启服务。以下为历史记录。

---

# Watchtower v1.24.1 中央交付增量审查

**结论：通过，仅限中央构建白名单、固定 Go builder 与 scratch 运行边界。**

基线 v1.24.0 `147aa6a534428e68eb1ba4f71918f6f35404624d` → 候选 v1.24.1 `f45081047d683daceb9d3196dc8569bb6b534879`。正式 release 非 draft/prerelease，annotated tag 对象 `c82f7a246b0434b0b966992e2ec63724ec7991bf` 已解引用核对到候选完整 SHA。

- compare 文件列表截断在 300，因此以两端完整 tree 重算：487 个变更路径，非测试 blob 均按 Git blob SHA 拉取并重算校验。
- 从 `main` 出发做静态 import 可达性分析（linux amd64/arm64、CGO=0、`timetzdata`）：98 个包可达，全部位于 `cmd/ internal/` 内（v1.24.1 已删除上游 `pkg/` 目录，中央 Dockerfile 同步去掉 `COPY pkg/`）；新增的 mocks、testutil 包不可达。可达的变更文件 150 个，27,728 行差异。
- 审查方法：纯 import hunk 机械分离；可达实质差异全量筛查新主机/URL、HTTP client、exec/syscall、环境变量读写、文件写入、embed、linkname、插件加载和编码载荷；网络、凭据、进程、文件、通知链逐段阅读。纯重构行（`types.Container`→`container.Container` 等类型迁移、改名、注释）只做了筛查，没有逐行阅读。

主要结论：除普通设置结构体 `internal/update/params` 外没有新的功能包；模块内硬编码 URL 只剩 swagger 元数据和旧版 Slack webhook 前缀。registry token 只发往 registry/mirror，跨 origin 重定向前清除；hook exec 输出截尾为 2KiB 并在写入日志/通知前脱敏 URL userinfo；配置加载从 viper 改为 pflag+env，只读取运营方的 env 与 secret 文件；Compose apply 会把运营方的 `DOCKER_*` 连接设置导出到进程环境，供 Compose 启动的构建工具使用；通知目标仍由运营方配置的 Shoutrrr URL 决定。

依赖：go.sum 共 93 个模块变化，其中 38 个在中央构建中可达。每个可达模块的新旧版本 zip 都从 proxy.golang.org 下载，重算 h1 后与 go.sum 和 sum.golang.org 一致，并对可达包的非测试源码差异做了敏感筛查。compose v5.8.0 的 buildx bake 调用只是从 `pkg/compose/build_bake.go` 移到了 `internal/build/bake.go`，行为相同；新依赖 `moby/extensions` 是 moby 组织仓库（proxy Origin 与 GitHub commit 一致），只通过 Docker engine 连接走 gRPC，不启动进程；shoutrrr v0.25.0 新增的 `api.atlassian.com` 只在运营方把 Opsgenie host 设为它时才会使用。

**中央边界变更：** 上游 `go.mod` 要求 `go 1.27.4`，而 Dockerfile 保持 `GOTOOLCHAIN=local`，原 1.27.3 builder 无法构建。builder 换成官方 `golang:1.27.4-alpine3.24` 的 linux/amd64 manifest `sha256:ea30e25680a5470bac02b08bb0e0a735fb75bd0ab7d431b9b95ee0abef362586`（index `sha256:70bd7dde…`，config `sha256:3f9f7b68…`，`GOLANG_VERSION=1.27.4`）。其余白名单、CGO=0、readonly、timetzdata、scratch 运行时不变。

[增量证据](incremental-review-evidence.json) 记录方法、依赖逐项 h1 与证据散列；[批准门禁](review-approval.json) 绑定新的 Dockerfile 与工作流散列。本地原始证据在 `/root/upstream-release-review/watchtower-v1.24.1/`。审查中没有运行上游代码、安装、构建、测试或扫描；不部署或重启服务。以下为历史记录。

---

# Watchtower v1.24.0 中央交付增量审查

**结论：通过，仅限既有中央构建与 scratch 运行边界。**

基线 `cd5946be205ea0a60dd31235a11f04ac9851ebf6` → 候选 `147aa6a534428e68eb1ba4f71918f6f35404624d`。正式 release v1.24.0 非 draft/prerelease，annotated tag 对象 `8ff4fafcdee91684e1db0f6e6e05ab3bb28386e7` 已解析并再次核对到候选完整 SHA。

主项目 928 个变化路径按 636 个对齐单元完成有效回执核销。复用有来源证明的未变基线及已经完成的敏感增量审查；此前暂缓的三条链现已补齐：

- Compose：从项目加载选项到 `ModelToProject` 的环境、标签文件解析调用，接入已审 `pre_start` 增量；输入来自项目显式配置。
- Prometheus：默认注册器 → 空参数 process collector → 当前 PID → 已审 Stat/Limits/Netstat 增量，输出到现有 metrics handler。
- RPC：核对 Compose/BuildKit 父包及 gRPC/gateway 同模块导入边界，独立补读 31 份适用生产增量。请求 metadata、路径解析、既有连接及传输控制未引入隐藏目的地或执行链。xDS、Google 专用凭据、autosharding 不在核对的核心闭包内；CBOR/msgpack 沿用 utils 测试与 Fiber 独立 client 的已批准边界。

上述导入元数据核验不等于未改源码的完整语义阅读，也不是整个传递图的全量排除证明。撤销的 40 文件 RPC 聚合声明没有恢复；截断内容经独立完整展示后才记录。限定中央范围内剩余实质证据缺口为 0，未确认恶意行为。

构建白名单仍为 `go.mod go.sum main.go cmd/ internal/ pkg/`，使用固定 Go 1.27.3 amd64 builder `sha256:8aa2821993207ae840ce09e4223217efcd14e01f71525db734faf4232bd59999`，CGO=0、readonly 模块、内嵌时区，交叉编译 amd64/arm64；scratch 仅接收程序和同源 CA。本次只更新版本与源码 pin。Dockerfile SHA256 `f3f63afbf0a758fb7745d42d2adf5b291018ab31400a330043f38917730d3d23`；工作流 SHA256 `fd01f897045bc1c876f0ade952ba0d48c84c9dbfac450bba9a04a229b7b15184`。

上游不受限 CI/dev/test/release、可选工具/插件及范围外二进制没有获批。操作者配置的 hooks、Docker CLI、凭据助手、buildx/provider/model、daemon、镜像及 Git/Compose 项目继续作为外部信任边界。固定编译器和系统层复用基线来源信任，不作全库、全工具链语义保证。

[增量证据](incremental-review-evidence.json) 记录结论、缺口关闭依据、精确 SHA 与证据散列；[批准门禁](review-approval.json) 绑定构建文件和增量证据。[上一版增量记录](https://github.com/naiba/Dockerfiles/blob/ea0883262b2c558f0e7c3307830e69ddef30d091/watchtower/incremental-review-evidence.json) 作为历史基线保留。原始本地证据在 `/root/upstream-release-review/watchtower-v1.24.0/`，不是公共下载地址。

本地只进行静态来源、JSON/YAML、散列与 pin 一致性核验，没有运行上游代码、安装、构建、测试或扫描。用户已授权 commit/push 与中央 CI 镜像发布；发布终态以该提交的 [Actions](https://github.com/naiba/Dockerfiles/actions/workflows/watchtower.yml) 为准。不部署或重启服务。下方首次基线报告保持历史原文。

---

# Watchtower v1.23.1 基线最终证据对账

**结论：通过。** 仅限固定源码首次基线的静态恶意行为审查，以及已经记录的中央根模块构建与 scratch 运行边界。不是漏洞、功能、测试、发布产物或任意部署输入的批准。

固定提交：520f95dea6e3c99b3e0e656e4a2950af11d6397b。正式 tag 对象 5f139bc8c87ffb18f70d3c11dfc95106fbf02486 已解析到该唯一完整 commit。

原七份报告的52项gap全部逐项处置，另补齐actions原无最终报告的49个文件；六类运行时边界及四项传递调用闭环均已合并。限定范围内剩余材料缺口为0，findings为空。原报告的历史暂缓保持原样，由本报告给出当前结论。

可复核的完整映射、旧gap原文、逐文件覆盖记录、不可变源码链接、依赖来源、散列清单及边界细节见 [JSON报告](baseline-final-reconciliation.json)。

## 覆盖与证据终态

- 711个blob、7,872,203字节与固定树/清单相符；本轮再次核对每个本地文件的Git blob SHA-1、SHA-256和长度。
- 200个有界分段的实际输入、源字节、执行日志中的完整输入及结果文件散列再次匹配。174个文件的连续分段覆盖由完整覆盖审计验收；190段初始通过，10段由58条上下文闭环转为通过。
- 另655条原通过段上下文保留在覆盖审计中，不冒称已由58条闭环逐一处理，也不把覆盖统计当作敏感实现批准。
- 两个API golden可见性遗漏已由原审计13次实际有界读取修复；actions早期退出1的缺报告不再作为覆盖依据。
- PDF的21页、29份CMap与空映射字形、4个嵌入字体的137个hint程序（107种）、203个Type3字形与所有流已静态解释；本轮核对6个实际阅读的解码证据散列。
- 通知、Compose、Git、容器辅助四份报告分别有288、111、95、39条不可变证据，当前本地字节散列全部匹配；四个完成退出码均为0，报告各自无剩余gap。退出码与语义通过分别核验。

## 原始缺口逐项处置

| 原报告 / 缺口 | 当前处置及具体证据 |
| --- | --- |
| actions / 缺最终报告 | 49文件由实际分段输入/日志及十段上下文闭环替代原失败进程；见full-coverage-audit与source-segment-context-closure。 |
| api-git / G1 | registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。；challenge/Basic/Bearer、manifest/blob、mirror、age、release resolver、ratelimit 和上层 pull 调用已接通；保留 realm/重定向/重试可能跨主机携带认证的真实语义，不虚构全局同源保证。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper, sensitive-boundary-closure.json:boundaries/registry-challenge-redirect-mirror, source-segment-context-closure.json:flows/registry_credentials；JSON保留全部源码引用。 |
| api-git / G2 | 依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks, source-segment-context-closure.json:flows/update_selection, source-segment-context-closure.json:flows/dependency_restart；JSON保留全部源码引用。 |
| api-git / G3 | 依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks, source-segment-context-closure.json:flows/update_selection, source-segment-context-closure.json:flows/dependency_restart；JSON保留全部源码引用。 |
| api-git / G4 | secret flag 文件、legacy URL、日志/模板/报告、队列到全部30个 provider/33个scheme及相关 HTTP/MQTT/XMPP 传输已连接。目标由显式配置或 provider 协议选择；保留代理/重定向、Matrix默认房间集合和非全面脱敏语义。 证据：sensitive-boundary-closure.json:boundaries/notification-url-secret-payload, source-segment-context-closure.json:flows/notifications, source-segment-context-closure.json:flows/runtime_logging；JSON保留全部源码引用。 |
| build-dependencies / G1 | 闭合：生产排除浮动开发/发布工具；仅限固定官方工具链、根模块 go build 与 scratch 白名单方案；没有把被排除实现升级为已审。 证据：build-provenance-closure.json:gap_disposition/G1, build-provenance-closure.json:scope/checked_in_execution_files/module_provenance/builder_runtime/proposed_central_build, central-production.Dockerfile；JSON保留全部源码引用。 |
| build-dependencies / G2 | 闭合：不构建/运行文档，不安装 Python 依赖；仅限固定官方工具链、根模块 go build 与 scratch 白名单方案；没有把被排除实现升级为已审。 证据：build-provenance-closure.json:gap_disposition/G2, build-provenance-closure.json:scope/checked_in_execution_files/module_provenance/builder_runtime/proposed_central_build, central-production.Dockerfile；JSON保留全部源码引用。 |
| build-dependencies / G3 | 版本来源闭合，选定敏感依赖实现已补审；第三方 Action 和发布工具不执行；仅限固定官方工具链、根模块 go build 与 scratch 白名单方案；没有把被排除实现升级为已审。 证据：build-provenance-closure.json:gap_disposition/G3, build-provenance-closure.json:scope/checked_in_execution_files/module_provenance/builder_runtime/proposed_central_build, central-production.Dockerfile；JSON保留全部源码引用。 |
| build-dependencies / G4 | 闭合：固定官方 Go builder 平台 manifest/config，scratch、同源证书与嵌入 tzdata；不再执行 APK/测试镜像/Action 容器安装链；仅限固定官方工具链、根模块 go build 与 scratch 白名单方案；没有把被排除实现升级为已审。 证据：build-provenance-closure.json:gap_disposition/G4, build-provenance-closure.json:scope/checked_in_execution_files/module_provenance/builder_runtime/proposed_central_build, central-production.Dockerfile；JSON保留全部源码引用。 |
| build-dependencies / G5 | registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。；challenge/Basic/Bearer、manifest/blob、mirror、age、release resolver、ratelimit 和上层 pull 调用已接通；保留 realm/重定向/重试可能跨主机携带认证的真实语义，不虚构全局同源保证。；API origin/分页/认证、Git HTTP/SSH、checkout/diff/tree/index/storage/Billy、agent/knownhosts/ssh_config 及 Compose Build/Up/create/context/plugin/memorystore/daemon 终端调用均有对应不可变源码证据。；secret flag 文件、legacy URL、日志/模板/报告、队列到全部30个 provider/33个scheme及相关 HTTP/MQTT/XMPP 传输已连接。目标由显式配置或 provider 协议选择；保留代理/重定向、Matrix默认房间集合和非全面脱敏语义。；配置加载到监听/路由、主 token 与独立 events token、config/update/events handlers、实际更新回调与 broadcaster 已接通；config 输出白名单，错误/事件文本不承诺全面脱敏。；依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。；分组外文档主题/生成的已签入静态资产由711文件覆盖与PDF闭环验收；未签入的 tplprev.wasm/wasm_exec.js 与 MkDocs 安装链仍排除。由此关闭 build-provenance-closure.json 的唯一 material 项 BASELINE-G5。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper, sensitive-boundary-closure.json:boundaries/registry-challenge-redirect-mirror, sensitive-boundary-closure.json:boundaries/git-api-checkout-compose-build；JSON保留全部源码引用。 |
| configuration-runtime / assigned-visible-content | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| configuration-runtime / required-sensitive-call-chains | registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。；challenge/Basic/Bearer、manifest/blob、mirror、age、release resolver、ratelimit 和上层 pull 调用已接通；保留 realm/重定向/重试可能跨主机携带认证的真实语义，不虚构全局同源保证。；API origin/分页/认证、Git HTTP/SSH、checkout/diff/tree/index/storage/Billy、agent/knownhosts/ssh_config 及 Compose Build/Up/create/context/plugin/memorystore/daemon 终端调用均有对应不可变源码证据。；secret flag 文件、legacy URL、日志/模板/报告、队列到全部30个 provider/33个scheme及相关 HTTP/MQTT/XMPP 传输已连接。目标由显式配置或 provider 协议选择；保留代理/重定向、Matrix默认房间集合和非全面脱敏语义。；配置加载到监听/路由、主 token 与独立 events token、config/update/events handlers、实际更新回调与 broadcaster 已接通；config 输出白名单，错误/事件文本不承诺全面脱敏。；依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper, sensitive-boundary-closure.json:boundaries/registry-challenge-redirect-mirror, sensitive-boundary-closure.json:boundaries/git-api-checkout-compose-build；JSON保留全部源码引用。 |
| containers / assigned_visibility | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| containers / sensitive_context | registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。；challenge/Basic/Bearer、manifest/blob、mirror、age、release resolver、ratelimit 和上层 pull 调用已接通；保留 realm/重定向/重试可能跨主机携带认证的真实语义，不虚构全局同源保证。；API origin/分页/认证、Git HTTP/SSH、checkout/diff/tree/index/storage/Billy、agent/knownhosts/ssh_config 及 Compose Build/Up/create/context/plugin/memorystore/daemon 终端调用均有对应不可变源码证据。；secret flag 文件、legacy URL、日志/模板/报告、队列到全部30个 provider/33个scheme及相关 HTTP/MQTT/XMPP 传输已连接。目标由显式配置或 provider 协议选择；保留代理/重定向、Matrix默认房间集合和非全面脱敏语义。；依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper, sensitive-boundary-closure.json:boundaries/registry-challenge-redirect-mirror, sensitive-boundary-closure.json:boundaries/git-api-checkout-compose-build；JSON保留全部源码引用。 |
| docs-assets / G1 | PDF 21页、29份CMap、39处ActualText替换与空映射字形均已解释；4个TrueType字体137个hint程序（107个不同程序）及203个Type3字形已静态检查；294个流均分类，无未解释尾部或额外可执行动作。未执行PDF/字体。 证据：asset-container-closure.json:container/text/fonts/images/visibility, full-coverage-audit.json:binary_asset_validation；JSON保留全部源码引用。 |
| docs-assets / G2 | 闭合：生成的 WASM、wasm_exec.js、MkDocs/Action/Python 链不进入 COPY 白名单，不由 go build 生成或运行；仅限固定官方工具链、根模块 go build 与 scratch 白名单方案；没有把被排除实现升级为已审。 证据：build-provenance-closure.json:gap_disposition/G2, build-provenance-closure.json:scope/checked_in_execution_files/module_provenance/builder_runtime/proposed_central_build, central-production.Dockerfile；JSON保留全部源码引用。 |
| docs-assets / G3 | API origin/分页/认证、Git HTTP/SSH、checkout/diff/tree/index/storage/Billy、agent/knownhosts/ssh_config 及 Compose Build/Up/create/context/plugin/memorystore/daemon 终端调用均有对应不可变源码证据。 证据：sensitive-boundary-closure.json:boundaries/git-api-checkout-compose-build, source-segment-context-closure.json:flows/git_authorization, source-segment-context-closure.json:flows/git_compose_checkout；JSON保留全部源码引用。 |
| docs-assets / G4 | secret flag 文件、legacy URL、日志/模板/报告、队列到全部30个 provider/33个scheme及相关 HTTP/MQTT/XMPP 传输已连接。目标由显式配置或 provider 协议选择；保留代理/重定向、Matrix默认房间集合和非全面脱敏语义。 证据：sensitive-boundary-closure.json:boundaries/notification-url-secret-payload, source-segment-context-closure.json:flows/notifications, source-segment-context-closure.json:flows/runtime_logging；JSON保留全部源码引用。 |
| docs-assets / G5 | 依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks, source-segment-context-closure.json:flows/update_selection, source-segment-context-closure.json:flows/dependency_restart；JSON保留全部源码引用。 |
| docs-assets / G6 | 配置加载到监听/路由、主 token 与独立 events token、config/update/events handlers、实际更新回调与 broadcaster 已接通；config 输出白名单，错误/事件文本不承诺全面脱敏。 证据：sensitive-boundary-closure.json:boundaries/api-config-update-events, source-segment-context-closure.json:flows/events_metrics, source-segment-context-closure.json:flows/runtime_logging；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/session/container_status_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/session/progress_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/session/report_benchmark_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/session/report_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/dependency_benchmark_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/dependency_fuzz_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/dependency_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/deployment_helpers_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/graph_benchmark_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/graph_fuzz_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/graph_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/mocks/Sorter.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/mocks/container.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/sorter_suite_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/sorter_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/test_helpers_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/time_benchmark_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/sorter/time_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/git_fuzz_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/git_test.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/Container.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/ContainerReport.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/ConvertibleNotifier.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/DelayNotifier.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/Filter.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/FilterableContainer.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/ImageInspector.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/Notifier.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / unread:pkg/types/mocks/Report.go | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| notifications-types / sorter-consumer-chain | 依赖图输入/排序到 eligible 隐式重启、过滤/停止/重建/镜像删除、copy-file、自更新与临时 orchestrator、启动清理及 lifecycle exec 已接到具体 Docker ID 与配置来源；补齐 changelog/OCI/semver 辅助。保留显式 chain 跨 scope、orchestrator env 信任及 hook 输出边界。 证据：sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks, source-segment-context-closure.json:flows/update_selection, source-segment-context-closure.json:flows/dependency_restart；JSON保留全部源码引用。 |
| registry / assigned-content-visibility | 原未读字节/文件由实际输入与日志支持的完整覆盖补齐；含测试、mock、golden 文件，只审静态行为，没有运行或评价其断言正确性。 证据：full-coverage-audit.json:integrity/coverage/initial_visibility_corrections, consolidated-file-review.json:files；JSON保留全部源码引用。 |
| registry / sensitive-call-chain-closure | challenge/Basic/Bearer、manifest/blob、mirror、age、release resolver、ratelimit 和上层 pull 调用已接通；保留 realm/重定向/重试可能跨主机携带认证的真实语义，不虚构全局同源保证。；registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。 证据：sensitive-boundary-closure.json:boundaries/registry-challenge-redirect-mirror, sensitive-boundary-closure.json:boundaries/docker-credential-helper, source-segment-context-closure.json:flows/registry_http；JSON保留全部源码引用。 |
| registry / external-credential-store-boundary | registry 选择、file/native/memory store、helper get/list 的实际参数和继承环境已追到终端；Compose 全凭据交 daemon 与单镜像认证明确区分。helper 不捆绑在 scratch 中，不把其任意实现当已审。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper, source-segment-context-closure.json:flows/registry_credentials, source-segment-context-closure.json:flows/docker_connection；JSON保留全部源码引用。 |

## 后续残余与运行时 G5

| 旧残余 | 实际闭合 |
| --- | --- |
| notification-providers-transitive | 全30 provider/33 scheme及共有format/schema/redact、HTTP、MQTT/Paho/SOCKS、XMPP/Mellium/SASL/XML/JID到发送终点；closure-notification-providers-transitive.json。 |
| compose-sdk-transitive | Build/Up/create重建终端、prepareShellOut/endpoint、plugin discovery、context归档/下载、memory/native凭据、hook/provider/model/relay及独立DockerCli传输；closure-compose-sdk-transitive.json。 |
| git-checkout-transitive | checkout/status/diff/tree/index/storage/Billy/path、Git配置/传输与agent/knownhosts/ssh_config身份及目的地；closure-git-checkout-transitive.json。 |
| container-supporting-calls | changelog/OCI Read/semver SelectTag及其直接支持调用，接到已审报告、版本选择和Docker写操作；closure-container-supporting-calls.json。 |
| deployment-artifacts | 保留显式外部信任边界；scratch不包含helper/Git/buildx/daemon等程序，操作员配置输入不是未知内置工件。实际产物尚未构建，未伪造产物证明。 |
| build BASELINE-G5 | 原build G5的全部运行时及文档资产义务由上述闭环、六类边界、全覆盖和PDF证据合并验收；中央来源通过后唯一遗留材料项现已关闭。 |

## 配置行为与信任边界

- **Docker 更新与依赖重启：** 按配置选择容器、依赖关系及策略，检查镜像并停止、重建、启动、复制文件或清理选定对象；普通重建继承已有 Config/HostConfig。 证据：source-segment-context-closure.json:flows/update_selection/dependency_restart/docker_operations/copy_files, sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks。
- **自更新和清理权限：** ephemeral 使用显式旧ID等内部环境、socket/证书挂载和所选镜像；入口不额外证明旧ID等于当前实例。chain 可跨scope，孤立orchestrator按标签与年龄清理；不能宣称所有删除都受同一scope或cleanup开关约束。 证据：sensitive-boundary-closure.json:boundaries/update-self-orchestrator-cleanup-hooks。
- **生命周期命令：** 显式hook在目标容器中执行sh -c，可配置UID/GID、环境、超时；输出/错误可进入日志和通知。scratch无shell不意味着远端容器hook不可执行。 证据：source-segment-context-closure.json:flows/lifecycle_hooks, closure-compose-sdk-transitive.json:sensitive_flows/hooks。
- **registry认证与目的地：** 认证可能随registry realm、redirect、mirror/manifest重试到协议或配置选出的目标；不作全局同源或全面秘密不泄露保证。helper直接exec并继承环境，没有隐藏下载helper。 证据：sensitive-boundary-closure.json:boundaries/docker-credential-helper/registry-challenge-redirect-mirror。
- **Git工作树与身份：** 选择提交后的checkout/reset可创建、覆盖、删除项目文件和元数据；nil SSH auth可能用agent，ssh_config Hostname/Port、代理和insteadOf可改变实际目标。file后端有外部Git调用，scratch未捆绑Git。 证据：closure-git-checkout-transitive.json:sensitive_flows。
- **Compose服务与资源：** 服务筛选包括配置依赖/additional_contexts；可创建或启动依赖服务。AlwaysOkPrompt自动同意卷重建。挂载、seccomp、本地/URL/Git context和Dockerfile路径依配置，非Git根沙箱承诺。 证据：closure-compose-sdk-transitive.json:sensitive_flows/service-selection/container-configuration/classic-context。
- **Compose凭据与端点：** classic build向daemon交付全部收集凭据；显式use_api_socket可将socket与全凭据配置交服务。独立DockerCli按context/DOCKER_HOST选择端点，不能套用主client全部保护。 证据：closure-compose-sdk-transitive.json:sensitive_flows/credential-stores/secrets-config-socket/daemon-transport。
- **插件、provider与relay：** 可选buildx/provider/model程序发现与metadata请求本身会执行程序并继承环境；metadata不是签名。provider协议可请求导出镜像；成功发布端点后可条件拉取docker/compose-relay:v1或配置覆盖。无外部provider时不能完成该链；relay非scratch内置产物，镜像内容未获批准。 证据：closure-compose-sdk-transitive.json:sensitive_flows/bake-plugin/provider-model-relay。
- **通知与秘密：** 全部30个provider/33个scheme按配置或其协议服务发送日志、报告、模板；不保证全面脱敏或统一redirect allowlist。Matrix无rooms时发给全部已加入房间，日志可含token前3字符；附件/链接/远端动作按各provider实际实现处理。 证据：closure-notification-providers-transitive.json:provider_coverage/sensitive_flows/observations。
- **API与遥测：** config/update用主token，events用独立token并检查Origin，配置响应白名单；更新沿原策略和过滤器。SSE/日志可含错误文本。Compose/BuildKit tracing出口取显式OTEL环境或Docker context OTLP配置，无据此认定默认隐蔽遥测。 证据：sensitive-boundary-closure.json:boundaries/api-config-update-events, build-provenance-closure.json:sensitive_implementation_inspection。

关键源码锚点（均为不可变SHA；完整调用证据见JSON）：

- docker-credential-helper：[pkg/registry/trust.go:154](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/registry/trust.go#L154-L397)。
- registry-challenge-redirect-mirror：[pkg/registry/auth/auth.go:212](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/registry/auth/auth.go#L212-L266), [pkg/registry/auth/bearer.go:466](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/registry/auth/bearer.go#L466-L496)。
- git-api-checkout-compose-build：[pkg/container/git/association.go:1](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/container/git/association.go#L1), [internal/git/auth.go:96](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/internal/git/auth.go#L96-L146)。
- notification-url-secret-payload：[internal/flags/flags.go:246](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/internal/flags/flags.go#L246-L449), [internal/config/load.go:484](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/internal/config/load.go#L484-L627)。
- api-config-update-events：[internal/config/run_config.go:40](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/internal/config/run_config.go#L40-L100), [internal/api/config/endpoints.go:214](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/internal/api/config/endpoints.go#L214-L276)。
- update-self-orchestrator-cleanup-hooks：[pkg/filters/filters.go:767](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/filters/filters.go#L767-L950), [pkg/container/container_source.go:44](https://github.com/nicholas-fedor/watchtower/blob/520f95dea6e3c99b3e0e656e4a2950af11d6397b/pkg/container/container_source.go#L44-L156)。

## 来源与未获批准的范围

中央方案固定官方Go 1.27.2 builder的amd64 manifest sha256:3b15ba438c60ab8fabe5fee3b11025c0049e358b31feff384648f11fc8e335f8；跨编译linux/amd64、linux/arm64，不安装QEMU。根模块以CGO_ENABLED=0、GOTOOLCHAIN=local、-mod=readonly、-tags=timetzdata构建，只复制go.mod/go.sum/main.go/cmd/internal/pkg。最终scratch仅接收新构建Watchtower与同源证书，tzdata内嵌。Dockerfile证据散列为 2596940c69ef2fbf594baa9cae984c96a8a77981495cba4621a976af1e12b3e7。

328个基线模块版本、611条校验记录的来源已闭合；旧缺失Origin的73项已补齐。Fiber与Moby缺失/浮动Origin.Ref使用正式tag解析到固定SHA，没有用分支作为目标。元数据证明来源对应，不等于328版本全代码审查。敏感依赖实现按上述不可变代码闭环。

**原上游不受限工作流/文档构建与产物范围仍为暂缓。** build G1的浮动脚本/工具、G2的Python安装链、G3被排除Action/发布工具实现、G4测试/Action容器与被排除安装链，以及docs G2未生成WASM/支持脚本没有被虚构为已审。它们因明确不进入中央构建/运行输入而不阻塞本次限定基线；一旦引入需重新审查。

central-publication-workflow.yml仍是另行验证的未提交提案，不是上游信任证据。本轮未修改或使用它来证明上游通过。

## 局限与本轮操作

- 这是首次固定源码基线的静态恶意行为结论，不是版本差异审查、漏洞保证、功能/正确性/性能验证、测试结果或密码学/编译器形式化证明。
- 711个上游blob全量覆盖；不声称328个模块版本全部源码逐行审完。版本来源/校验记录与实际敏感实现阅读分别列示。未独立验证sumdb Merkle/signature，未下载模块zip。
- 固定官方Go工具链/系统层按既有来源闭环中的明确边界处理；只核验manifest/config来源和散列，不声称镜像层或整个OS/编译器逐字节语义检查。
- 通过仅适用于记录的中央根模块构建与scratch运行输入。原上游浮动release/dev/docs/security/test链、Python安装链、未生成WASM、第三方Action及发布工具实现、上游发布二进制/镜像没有因排除而获得批准。
- 操作员外部输入和配置不是未知内置产物；本审查核验其选择、参数、身份和副作用边界，不批准任意用户程序、daemon、镜像或Git/Compose项目。
- 实际构建尚未发生：没有输出镜像摘要、运行文件散列、SBOM或位级可复现性证实。后续构建须保留受审输入边界并记录产物证据；这不重新打开已闭合的源码材料缺口。
- central-publication-workflow.yml是另行验证的未提交提案，不是上游信任证据，也不用于支持本次恶意行为通过。
- 本轮做证据整合、内容读取及散列/结构核验，复用已完成的语义审查与实际可见性审计；没有声称在本轮重新逐行阅读全部711文件。部分早期探索输出超出边界或被截断，未作为完整可见性证据；所需结论使用后续有界字段读取和既存实际输入/日志核验。

本轮仅写本JSON、Markdown与baseline-review-status.md；没有仓库编辑、上游执行/安装/构建/测试/扫描、秘密访问、委派、commit/push、发布、部署或重启。源码基线通过与后续发布操作分开记录。
