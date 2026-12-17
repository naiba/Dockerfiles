# CLIProxyAPI v8.1.29 静态源码审查

**通过**。在中央镜像构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

[已批准的 v8.1.28](https://github.com/naiba/Dockerfiles/blob/569f3819a75c33bde02cd22ed2905f99b051c869/cliproxyapi/review-result.json) 固定到 `d5c7cba2180ac9229ddaea93450df8fa7dd7f159`。[正式版 v8.1.29](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.29) 的标签直接指向 [`be4991ff33d6b4b9ece4d0f0016dded894f1a551`](https://github.com/router-for-me/CLIProxyAPI/commit/be4991ff33d6b4b9ece4d0f0016dded894f1a551)。以下路径和行号均对应此提交。

两端完整 Git 树与 [GitHub compare](https://github.com/router-for-me/CLIProxyAPI/compare/d5c7cba2180ac9229ddaea93450df8fa7dd7f159...be4991ff33d6b4b9ece4d0f0016dded894f1a551) 的 110 个路径一致，共 18 个提交。74 个非测试文件新增 5,184 行、删除 424 行。已核对非测试补丁行数，阅读 Go 和配置增量并检查文档及 SVG 结构。compare 省略的 `session_binding_advisor_test.go` 已通过 Git 树核对，未纳入生产代码审查。主模块 `go.mod`、`go.sum` 未变，新增第三方导入沿用现有包。

## 数据流与权限

- **视频处理默认关闭**（`config.example.yaml:1452`）。启用后，`internal/api/server_routes.go:70–79` 在鉴权组注册文件接口。`internal/codexvideo/files.go:130,448,468` 按调用者和提供方隔离内存中的 MP4，默认保留 15 分钟。删除本地文件不会删除已经发送到上游的数据。
- `sdk/api/handlers/openai/codex_video.go:36` 和 `sdk/cliproxy/auth/types.go:1198` 限定本地 Codex OAuth，不接受自定义地址、API Key 或 Home 路由。`internal/runtime/executor/codex_executor_execute.go:286–316` 在上传前核对主机、令牌和账号。`internal/codexvideo/remote.go:30,87,155,304,365` 将文件创建、确认及取帧请求发至 `chatgpt.com`，仅向 `.blob.core.windows.net` 或 `.oaiusercontent.com` 子域的 HTTPS 签名地址 PUT 视频，过滤认证头和 Cookie，禁止跟随重定向。`turn.go:141` 限制最多四次取帧，不执行模型提供的命令。
- **管理接口**沿用 `internal/api/server_management_v8.go:20–27,84` 的管理鉴权。`internal/api/handlers/management/config_v8.go:47` 的 `raw=true` 可返回含敏感值的原始 YAML，并设置 `no-store`。`internal/pluginhost/management.go:488` 校验路由归属、保留路径、插件状态、实例代次及可选摘要。指定插件收到查询参数、正文和去除代次与摘要后的请求头，仍需信任已启用插件。
- **插件与会话**。`internal/pluginhost/loader_unix.go:335` 和 `shadow.go:65` 传递本地加载副本的 SHA-256，沿用原有加载及回退路径。`sdk/pluginabi/types.go:60` 将 schema 从 13 升至 15。`internal/pluginhost/scheduler.go:536,641` 与 `sdk/cliproxy/auth/selector.go:2550` 仅向主动声明能力的插件提供候选 ID、提供方和优先级，隔离请求上下文值，对推荐结果做候选校验。绑定结果只通知原插件实例。
- `internal/config/sdk_config.go:193` 的额外客户端标识参与 Codex 凭据选择和工具适配。`internal/home/client.go:2156` 附近调整已有 Redis 连接的心跳和恢复。模型描述、搜索能力标记及赞助商文档未增加运行时外联地址。

中央镜像继续以 CGO 在 Debian trixie 构建并运行，沿用已批准的[内置插件](plugins-review.md)与[管理面板](management-center-review.md)。静态审查后使用 Go 1.27.5 本地编译 linux/arm64 的 `./cmd/server` 并核对产物版本信息。未运行上游测试、服务或视频请求，未核验外部发布二进制。完整版本与摘要见[审查记录](review-result.json)。
