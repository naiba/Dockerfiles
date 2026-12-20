# CLIProxyAPI v8.1.33 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

[已批准的 v8.1.32](https://github.com/naiba/Dockerfiles/blob/627f805f526ccf345a02181c6e91a89564b605c6/cliproxyapi/review-result.json) 对应 `bdfbde680ea9ab11d8d8565cf4dc451234caea05`。[正式版 v8.1.33](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.33) 的标签直接指向 [`eaa493953b0e41801e6db03d7deda2367e3f0bab`](https://github.com/router-for-me/CLIProxyAPI/commit/eaa493953b0e41801e6db03d7deda2367e3f0bab)。下文路径和行号均对应此提交。

两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/bdfbde680ea9ab11d8d8565cf4dc451234caea05...eaa493953b0e41801e6db03d7deda2367e3f0bab) 一致。7 个提交涉及 52 个路径。核对 96 个 Git blob 后，逐个应用补丁得到的内容与目标文件逐字节一致。排除 `*_test.go` 后共 39 个路径，新增 2,327 行、删除 364 行。

## 数据流与权限

- **Persistent 模式**　`internal/runtime/executor/helps/codex_persistent_request.go:36–66,186–192,226–247` 检查 Codex 后端、Responses SDK 的 24 小时设置、托管时钟工具和模型能力。`codex_persistent.go:54–102,199–231` 将模式说明、截止时间和 UTC 提醒写入请求。HTTP 和 WebSocket 沿用已选上游，不在代理内启动后台任务。
- **模板来源**　`sdk/cliproxy/modelcatalog/codex.go:130–159` 从当前模型目录读取模板。已核对内置模板。`internal/registry/codex_client_models_updater.go:11–46` 沿用原有远程刷新地址，刷新后的模板也可能进入请求。未来远程内容不在本次固定提交的核验范围内。
- **计时缓存**　`internal/runtime/executor/helps/codex_session_instructions.go:124–157` 和 `codex_persistent_turn.go:18–59,80–93,107–168` 用调用方、会话和输入摘要，或调用方、模型和工具调用 ID 的摘要构造键。缓存只保存计时信息，有效期 48 小时。`internal/kvstore/controller.go:134–156` 按配置选择 Home 或本地存储，未启用时使用有容量上限的内存表。`internal/runtime/executor/codex_executor_tokens.go:42–57` 计数时只读缓存。
- **请求转换和插件**　`sdk/translator/registry.go:250–344` 根据已注册的转换器和插件能力复用解析后的 JSON。`internal/pluginhost/adapters_usage_translation.go:765–781` 仅查询已激活插件。`internal/client/codex/optimize-multi-agent-v2/optimize_multi_agent_v2.go:261–301,943–1020` 调整协作工具声明和命名空间，不执行工具。
- **补丁参数**　`internal/translator/openai/openai/responses/openai_openai-responses_response.go:912–936,1340–1376` 核对工具调用标识和完成状态。`internal/runtime/executor/helps/devin_apply_patch_diagnostic.go:307–432` 校验补丁格式，再由 `internal/client/codex/apply-patch/tool.go:60–65` 封装为 JSON 交给客户端。代理不应用补丁。`internal/runtime/executor/helps/apply_patch.go:33–45` 的诊断仅记录原因类别及可选的长度和格式。

## 依赖与交付范围

`go.mod` 和 `go.sum` 与基线逐字节一致。中央镜像仍使用 Debian trixie 和 CGO 构建 `./cmd/server/`，沿用已批准的[内置插件](plugins-review.md)及[管理面板](management-center-review.md)。本次仅做静态审查，未在本地构建、运行上游代码或执行测试。完整摘要见[审查记录](review-result.json)。
