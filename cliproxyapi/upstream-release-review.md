# CLIProxyAPI v8.1.34 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

基线为中央提交 `42e928d106e3713e88609074361bc4a7a396e70c` 已批准的 v8.1.33（`eaa493953b0e41801e6db03d7deda2367e3f0bab`）。[正式版 v8.1.34](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.34) 的标签直接指向 [`d5188c8374c4d56b4981921ce016b9be9680dd3b`](https://github.com/router-for-me/CLIProxyAPI/commit/d5188c8374c4d56b4981921ce016b9be9680dd3b)。下文路径和行号均对应此提交。

两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/eaa493953b0e41801e6db03d7deda2367e3f0bab...d5188c8374c4d56b4981921ce016b9be9680dd3b) 一致。11 个提交涉及 136 个路径。核对 242 个 Git blob 后，135 个文本补丁的重建结果与目标逐字节一致。唯一的二进制变更是删除 README 宣传图 `assets/paidaxing.gif`。排除 `*_test.go` 后共 91 个路径，新增 3,891 行、删除 406 行。

## 数据流与权限

- **配置检查**　`cmd/server/main.go:219–232` 在显式指定 `-check-config` 时跳过插件引导，检查后直接退出。`internal/cmd/check_config.go:77–97,141–211,252–270,509–570` 读取配置快照和已配置的 TLS 证书与私钥，在本地解析代理和上游地址，向标准输出写入 JSON 摘要和诊断。`internal/config/config_file.go:46–56,243–250` 和 `internal/config/parse.go:14–24` 使用只读打开与内存解析。
- **OAuth 刷新**　`internal/auth/refresh_singleflight.go:83–184,210–265` 在内存中合并同一键的并发请求。`sdk/cliproxy/auth/conductor_refresh.go:1935–1939` 为强制刷新新增的标记仅跳过平台待机检查。`internal/auth/claude/anthropic_auth.go:29,552–599`、`internal/auth/codex/openai_auth.go:28,212–240` 和 `internal/auth/codex/siwc_auth.go:29,130–137,338–359` 仍向原有 Claude 和 OpenAI 端点提交令牌。两条 Codex 路径沿用 `internal/auth/codex/refresh_journal.go:165–249` 的刷新回执机制。
- **账号标识**　`internal/watcher/synthesizer/config.go:397–405` 将可选的 `account-id` 写入凭据属性，兼容接口优先采用单个密钥的设置。`internal/pluginhost/auth_callbacks.go:762–815` 允许插件查看配置来源的凭据元数据，其中 `api_key` 类型不填充 `Account` 字段。`internal/pluginhost/adapters_executors.go:1935–1944` 和 `sdk/cliproxy/credentials/dispatch.go:182–195` 从执行器属性和派发选项中过滤该标识。
- **事件接收方**　`internal/redisqueue/plugin.go:170–222`、`sdk/cliproxy/auth/error_events.go:51–96` 和 `internal/redisqueue/queue.go:65–94` 通过既有队列传递带标识的用量与错误事件。启用 Home 时，用量可进入发往 Home 的队列。`internal/pluginhost/adapters_usage_translation.go:680–747` 和 `sdk/api/handlers/handlers_interceptors.go:844–858` 也向用量插件和 WebSocket 观察器提供该标识。
- **插件回调**　`internal/pluginhost/model_catalog_callbacks.go:29–110` 的 `host.model.catalog` 只从 `internal/registry/model_registry.go:1838–1908` 的当前注册表读取模型和提供方元数据。`sdk/cliproxy/service_plugins.go:122–143` 按插件开关与宿主支持状态注册转换钩子。`sdk/cliproxy/service_lifecycle.go:25,405–434,459–499` 在关闭服务时默认最多等待 5 秒，让用量队列和插件回放完成。
- **流式请求**　`internal/runtime/executor/codex_executor_stream.go:49–55,152–209,263–299` 与 `internal/runtime/executor/helps/stream_request.go:13–89` 沿用所选上游和 HTTP 客户端，释放已消费的上传内容。`sdk/api/handlers/openai/openai_responses_websocket.go:1347–1357,1482–1495` 在双工流遇到配额或冷却错误且有备选目标时关闭连接，提示客户端重试。`sdk/cliproxy/auth/conductor_cooldown.go:2755–2856` 按执行序号过滤过期反馈。`internal/translator/openai/openai/responses/openai_openai-responses_response.go:891–931,1197–1220` 按候选项记录工具参数和完成状态，代理不执行工具。

## 依赖与交付范围

`go.mod` 和 `go.sum` 与基线逐字节一致。中央镜像仍使用 Debian trixie 和 CGO 构建 `./cmd/server/`，沿用已批准的[内置插件](plugins-review.md)及[管理面板](management-center-review.md)。Darwin、Windows 待机检测与 C、Rust SDK 绑定不参与此 Linux 服务构建。测试文件只核对身份和补丁，未在本地构建、运行上游代码或执行测试。完整摘要见[审查记录](review-result.json)。
