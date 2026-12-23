# CLIProxyAPI v8.1.36 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

中央提交 `dca1ed8765dcccc8fc5dc402fc33d904e9296036` 已批准 v8.1.35（`fb3ba1e15de80ffc2465c635ce82f8e4fe70fe0d`）。[正式版 v8.1.36](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.36) 的标签直接指向 [`49290bdec9e0eb8fb5b0f7c37300e1de2c404daa`](https://github.com/router-for-me/CLIProxyAPI/commit/49290bdec9e0eb8fb5b0f7c37300e1de2c404daa)。下文路径和行号均对应此提交。

两端 Git 树的差异与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/fb3ba1e15de80ffc2465c635ce82f8e4fe70fe0d...49290bdec9e0eb8fb5b0f7c37300e1de2c404daa)一致。13 个提交涉及 79 个路径。已核对 149 个 Git blob，全部 79 个补丁均能逐字节重建目标文件。已阅读 51 个非测试文件的增量（含一份测试数据），共新增 2,256 行、删除 330 行。

## 数据流与权限

- **Antigravity 登录**　`internal/auth/antigravity/constants.go:14–113,132–143` 和 `auth.go:1165–1185,1208–1276` 使用 Google 统一 OAuth 客户端、PKCE S256 和本机回调。首次请求的范围为 `flexible-api`。若返回了刷新令牌且缺少 `cloud-platform` 或 `userinfo.email`，客户端会向同一 `oauth2.googleapis.com/token` 再发起一次未指定范围的刷新。交换请求不跟随重定向。
- **凭据保存与刷新**　`internal/api/handlers/management/auth_files_provider_oauth.go:784–813,902–933,1007–1032` 和 `sdk/auth/antigravity.go:415–421,480–526` 在验证账号和项目后沿用原凭据存储流程，记录客户端类型。`sdk/auth/antigravity_grant.go:60–72,156–197` 按元数据选择刷新客户端，AICode 的专用请求仍限定到单一范围。
- **账号标记**　`internal/runtime/executor/antigravity_executor_request.go:385–393` 等已有请求为统一凭据添加 `X-Aicode-Account-Track: consumer`。管理代理 `internal/api/handlers/management/api_tools.go:209–235,290–307` 在自动添加该头之前检查 HTTPS、Google Cloud Code 主机、可选的 Host 覆盖值和 `/v1internal` 前缀。转向范围外目标时移除自动添加的头。
- **Codex 请求与重试**　`internal/runtime/executor/helps/payload_helpers.go:220–356` 按命中的载荷规则决定是否保留原始请求。`helps/ojson_stream_scan.go:232–563` 在本地读取会话标记、推理强度和工具类型。`codex_executor_request.go:311–377,483–523` 将定稿后的 JSON 发送到选定的上游。若压缩请求收到 HTTP 400 或 415，客户端用原地址和方法重发一次未压缩的正文。
- **请求日志**　`internal/runtime/executor/codex_executor_execute.go:316–347` 和 `codex_executor_stream.go:191–207` 在普通 Responses 路径中继续排除托管会话指令的正文。`helps/logging_helpers.go:71–162,263–272,1148–1186` 保留敏感请求头掩码。`internal/logging/request_capture.go:21–31,252–327,360–406` 限制每次请求延迟捕获的上游正文合计为 32 MiB。完整日志可包含正文，沿用 `request_logger_body_source.go:147–185,296–324` 的本地分片和清理流程。启用完整请求日志和 Home 时，`request_logger_writer.go:97–112` 与 `request_logger_home.go:52–72` 仍可将复制的原始请求头、请求 ID 与日志正文交给已配置的 Home 客户端。
- **模型与工具**　`internal/registry/models/models.json:190–217,272–299,1176–1206,1240–1270` 增加 Claude Opus 和 Sonnet 5.6 的能力描述。`internal/runtime/executor/helps/claude_tool_choice.go:24–37` 和 `claude_executor_cloaking.go:3806–3815` 调整工具选择与可选回退。未新增本地工具执行入口。

## 依赖与交付范围

`go.mod`、`go.sum`、中央 Dockerfile 和[内置插件](plugins-review.md)固定版本均未变。中央镜像继续在 Debian trixie 上用 CGO 编译 `./cmd/server/`，面向 linux/amd64 和 linux/arm64。[管理面板 v1.29.9](management-center-review.md) 单独审查。`cmd/fetch_antigravity_models` 和测试数据不进入运行镜像。测试文件只核对身份和补丁，未在本地构建、运行上游代码或执行测试。完整摘要见[审查记录](review-result.json)。
