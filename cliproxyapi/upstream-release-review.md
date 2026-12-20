# CLIProxyAPI v8.1.32 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

[已批准的 v8.1.31](https://github.com/naiba/Dockerfiles/blob/c54d9bb4f6fa03f48b3eb3d57f75e94cbfc34133/cliproxyapi/review-result.json) 对应 `4bcc50d0f164888104a1b64a79bb95dd3a459965`。[正式版 v8.1.32](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.32) 的标签直接指向 [`bdfbde680ea9ab11d8d8565cf4dc451234caea05`](https://github.com/router-for-me/CLIProxyAPI/commit/bdfbde680ea9ab11d8d8565cf4dc451234caea05)。下文路径和行号均对应此提交。

两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/4bcc50d0f164888104a1b64a79bb95dd3a459965...bdfbde680ea9ab11d8d8565cf4dc451234caea05) 一致。26 个提交涉及 104 个路径，已核对所有补丁的行数及原始文件的 Git blob ID。排除 `*_test.go` 后剩余 68 个路径，新增 5,410 行、删除 1,232 行。

## 数据流与权限

- **Codex 重新授权**　`internal/api/handlers/management/oauth_siwc.go:167–184,299–325,455–474,507–544` 从本地凭据读取已签发的 `siwc.client_id`。回调若提供不一致的 ID，会在交换令牌前被拒绝。`internal/auth/codex/siwc_auth.go:28–29,110–137` 沿用 `auth.openai.com` 的授权与令牌端点。`sdk/cliproxy/auth/codex_siwc_bind.go:21–100` 在文件锁内核对账户和目标文件，写回 `siwc` 和 `use_siwc`。
- **会话和日志**　`internal/runtime/executor/helps/derived_session.go:42–67` 将调用方范围与显式会话标识组合为 UUID。`codex_executor_request.go:215–245,289,720–728` 用派生值填充缓存键和会话头，允许使用配置的 OAuth User-Agent。日志组装复用缓冲区和文件分片，`helps/logging_helpers.go:1067` 仍在输出前遮蔽敏感头。
- **图片请求**　`sdk/api/handlers/handlers_routing.go:74` 在未指定服务商时按模型能力筛选候选。`internal/runtime/executor/helps/gemini_openai_images.go:325–494,566–696,979` 将请求转换后交给已选服务商的执行器，处理普通与流式响应。上传文件通过 multipart 表单读取，解析后清理表单临时文件。
- **协议转换**　`internal/translator/common/interactions_tool_choice.go:87–153` 解析工具选择和允许名单。`internal/util/json_schema_refs.go:102,238,636` 用 URI 和 JSON Pointer 在当前文档中解析引用，不下载外部资源。多模态工具输出、用量、结束事件与模型能力的调整均在本地处理。Claude 的两处 TLS 配置更新了声明的签名算法列表。

## 依赖与交付范围

`go.mod` 和 `go.sum` 与基线逐字节一致。中央镜像仍使用 Debian trixie、CGO 和已批准的[内置插件](plugins-review.md)及[管理面板](management-center-review.md)。审查通过后，用 Go 1.27.5 在 linux/arm64 编译 `./cmd/server`，核对了版本字符串和嵌入的完整提交 SHA。未运行上游测试、服务或外部发布产物。完整摘要见[审查记录](review-result.json)。
