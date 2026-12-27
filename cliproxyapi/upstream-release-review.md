# CLIProxyAPI v8.1.38 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

中央提交 `2978c35c1aa0f31ea3867b294d9b02bb193d4980` 记录的已批准版本为 v8.1.37（`8dbe34fb595ef135f4b025807eb35d9c857e0dba`）。[正式版 v8.1.38](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.38) 的轻量标签指向 [`41c5a700726273757b3b754fea054f6ebc31e68d`](https://github.com/router-for-me/CLIProxyAPI/commit/41c5a700726273757b3b754fea054f6ebc31e68d)。两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/8dbe34fb595ef135f4b025807eb35d9c857e0dba...41c5a700726273757b3b754fea054f6ebc31e68d)一致。13 个提交涉及 112 个文件，已核对 206 个 Git blob，逐字节重建全部补丁。63 个非测试文件共新增 2,949 行、删除 511 行。

## 数据流与权限

以下路径与行号对应上述 v8.1.38 提交。

- **上游地址与用量**　`sdk/cliproxy/usage/upstream.go:47–135` 记录最近一次 HTTP、WebSocket 或中继请求的来源、路径和传输方式，HTTP 和中继还包括方法。新增字段排除 URL 用户信息、查询串、片段、请求头和正文，并过滤疑似含密钥的路径。`internal/pluginhost/http_bridge.go:24–39,183–194` 对插件的 HTTP 请求也做记录。`internal/redisqueue/plugin.go:22–33,170–223` 将这些字段写入原有用量队列。队列订阅方及已配置的 Home 服务可收到这些信息（`internal/redisqueue/queue.go:65–84`、`sdk/cliproxy/service_home.go:351–362`）。
- **Antigravity 授权**　`internal/auth/antigravity/auth.go:1222–1258,1277–1296`、`sdk/auth/antigravity_grant.go:69–94` 与 `internal/api/handlers/management/api_tools.go:616–683` 在统一授权刷新时声明权限范围。遇到指定的权限拒绝响应可去掉 `auth/aicode` 后向同一 `https://oauth2.googleapis.com/token` 端点重试。执行器根据账号元数据选择消费或企业标识，仅向匹配的 HTTPS Cloud Code `/v1internal` 请求自动添加该标头（`internal/auth/antigravity/constants.go:67–121`、`internal/runtime/executor/antigravity_executor.go:1232–1237`）。
- **账号和会话**　Codex 和 MuseCode 选取账号时使用调用方标识的 SHA-256 摘要（`sdk/api/handlers/handlers.go:519–528`、`sdk/cliproxy/session/identity.go:237–244`）。`sdk/cliproxy/session/antigravity_identity.go:20–288` 从系统指令中的目录文本及会话标识提取 UUID，不读取这些目录。`sdk/cliproxy/auth/conductor_home.go:539–566,1386` 可用解析出的会话标识替换发往 Home 的通用会话头。
- **Claude 与 Gemini**　`internal/runtime/executor/helps/claude_credential_identity.go:85–140` 可结合调用方摘要、会话 UUID 和代理标识派生日期缓存键，沿用 `helps/claude_diagnostics.go:395–446` 的存储路径。`helps/claude_request_summary.go` 在内存中提取请求特征供标头选择。兼容模式下，`internal/translator/claude/gemini/claude_gemini_request.go:254–361` 和 `claude_gemini_response.go:164–238,767–822` 在客户端与已配置的上游之间传递思考文本和签名。

## 依赖与交付范围

`go.mod`、`go.sum`、中央 Dockerfile、原生插件加载器、[内置插件](plugins-review.md)和[管理面板](management-center-review.md)的固定版本均未变。中央镜像仍在 Debian trixie 上以 CGO 编译 `./cmd/server/`，目标为 linux/amd64 和 linux/arm64。测试文件仅核对身份和补丁。未在本地构建、运行上游代码或执行测试。详见[审查记录](review-result.json)。
