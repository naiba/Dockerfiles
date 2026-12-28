# CLIProxyAPI v8.1.39 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

中央提交 `b5f235c91b270c54b3a0016d6ab01db61efe0539` 已批准 v8.1.38（`41c5a700726273757b3b754fea054f6ebc31e68d`）。[正式版 v8.1.39](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.39) 的轻量标签指向 [`3fd0027da3ff6dd85e2f8d9e5d07a7c0e0908789`](https://github.com/router-for-me/CLIProxyAPI/commit/3fd0027da3ff6dd85e2f8d9e5d07a7c0e0908789)。两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/41c5a700726273757b3b754fea054f6ebc31e68d...3fd0027da3ff6dd85e2f8d9e5d07a7c0e0908789)一致。22 个提交涉及 126 个文件，已核对 223 个 Git blob，逐字节重建全部补丁。81 个非测试文件共新增 3,013 行、删除 1,849 行。

## 数据流与权限

以下路径与行号对应上述 v8.1.39 提交。

- **OAuth 状态**　`internal/api/handlers/management/auth_files_provider_oauth.go:630–710,1655–1690` 在凭据落盘后记录授权指纹、凭据 ID 和运行时采纳状态。管理端可从状态响应读取 `auth_id`、保存及采纳结果。按小写 ID 回查文件凭据的分支仅用于 Windows。
- **插件刷新凭据**　`sdk/cliproxy/auth/credential_refresh_policy.go:186–205,273–284` 对插件所属凭据检查续期能力。未使用 Home 或运行时判定器且缺少内置续期条件时，`conductor_refresh.go:211–226,2150,2335` 可调用插件。宿主在 `internal/pluginhost/auth_provider.go:994–1056` 匹配活动提供方并检查记录是否仍有效，向该插件传递凭据存储 JSON、元数据、属性和 HTTP 客户端。会话绑定建议回调另走 `sdk/cliproxy/auth/session_binding_advisor.go:52–164`，候选项只有 ID、提供方和优先级，回调上下文不传递原上下文的值。
- **Antigravity 请求**　`sdk/auth/antigravityhttp/account_track.go:20–104` 限定自动添加的账号类型标头和 `/v1internal` 路径。除 HTTPS Cloud Code 主机外，部分调用允许与管理员配置或引导流程给出的来源精确匹配。管理调用和执行器的重定向策略会清除发往非受信目标的标头（`internal/api/handlers/management/api_tools.go:216–217`、`internal/runtime/executor/antigravity_executor_request.go:1839`）。
- **模型与响应**　`sdk/cliproxy/modelcatalog/publication/` 集中处理模型能力、别名和排除规则。Claude 调整请求字段顺序，Antigravity 和 Gemini 按工具事件区分推理签名。Responses 的 SSE 和 WebSocket 处理器调整过滤事件后的序号，并在切换路由时关闭原上游会话（`sdk/api/handlers/openai/openai_responses_handlers.go:322`、`openai_responses_websocket_forward.go:65`、`openai_responses_websocket.go:1165`）。

## 依赖与交付范围

主项目 `go.mod`、`go.sum`、中央 Dockerfile、原生插件加载器、antigravity-priority 和[管理面板](management-center-review.md)的固定版本均未变。[cpa-workbuddy v0.2.3](plugins-review.md) 已单独审查。中央镜像仍在 Debian trixie 上以 CGO 编译 `./cmd/server/`，目标为 linux/amd64 和 linux/arm64。测试文件仅核对身份和补丁。未在本地构建、运行上游代码或执行测试。详见[审查记录](review-result.json)。
