# CLIProxyAPI v8.1.37 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

中央提交 `a15cde96e30c5cc79ff1fcde48feda2be6ec1b3e` 已批准 v8.1.36（`49290bdec9e0eb8fb5b0f7c37300e1de2c404daa`）。[正式版 v8.1.37](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.37) 的轻量标签指向 [`8dbe34fb595ef135f4b025807eb35d9c857e0dba`](https://github.com/router-for-me/CLIProxyAPI/commit/8dbe34fb595ef135f4b025807eb35d9c857e0dba)。两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/49290bdec9e0eb8fb5b0f7c37300e1de2c404daa...8dbe34fb595ef135f4b025807eb35d9c857e0dba)一致。13 个提交涉及 68 个路径，130 个 Git blob 已核验，全部 68 个补丁均可逐字节重建。除 Go 测试外的 56 个文件含一份测试数据，共新增 1,245 行、删除 565 行。

## 数据流与权限

以下路径和行号对应上述 v8.1.37 提交。

- **Claude 提示标识**　`internal/runtime/executor/claude_executor_cloaking.go:670–676,745–751,787–790,1021` 在需要派生标识时纳入凭据范围、会话 ID 和消息文本。`helps/claude_credential_identity.go:236–258` 优先使用账号或设备等标识，回退到 API Key 时先取其摘要。`helps/claude_diagnostics.go:297–306` 在本地生成 UUID，沿用原有计费字段。
- **凭据与日志**　`internal/auth/metadata.go:5–9` 与 `sdk/cliproxy/auth/classification.go:44–45,138–139` 让凭据分类与 Claude 设备元数据共用读写锁。`internal/util/requestid.go:13–35` 和 `internal/thinking/apply.go:17` 将请求 ID 带入推理、签名处理与回放日志。`internal/runtime/executor/antigravity_executor_stream.go:1478–1481` 新增首块前取消的调试日志，包含请求阶段、状态、耗时、模型、账号索引、尝试次数和取消原因。
- **模型与工具**　`internal/translator/gemini/openai/chat-completions/gemini_openai_request.go:624` 及 Antigravity 对应转换器调整并行工具调用的思考签名字段。模型目录和 Copilot 兼容参数更新。`cmd/fetch_devin_models` 新增读取环境变量的路径，该工具不进入中央服务端。

## 依赖与交付范围

`go.mod`、`go.sum` 和中央 Dockerfile 未变。在 Debian trixie 上以 CGO 编译 `./cmd/server/`，目标为 linux/amd64 和 linux/arm64。[内置插件](plugins-review.md) 中 cpa-workbuddy v0.2.2 已单独审查，antigravity-priority 和[管理面板](management-center-review.md) 不变。Go 测试仅核对身份和补丁。未在本地构建、运行上游代码或执行测试。详见[审查记录](review-result.json)。
