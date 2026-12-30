# CLIProxyAPI v8.1.40 静态源码审查

**通过**。中央 Linux 镜像的本次增量未发现恶意代码或恶意依赖的证据。

中央提交 `f835873432b58c513653007c3e9be8e1070f304f` 记录了 v8.1.39（`3fd0027da3ff6dd85e2f8d9e5d07a7c0e0908789`）的批准结果。[正式版 v8.1.40](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.40) 的轻量标签直接指向 [`d7cf8b619c3f817540e4b9ec5761bf1eec1cf7b2`](https://github.com/router-for-me/CLIProxyAPI/commit/d7cf8b619c3f817540e4b9ec5761bf1eec1cf7b2)。两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/3fd0027da3ff6dd85e2f8d9e5d07a7c0e0908789...d7cf8b619c3f817540e4b9ec5761bf1eec1cf7b2)一致。6 个提交涉及 66 个路径，其中 45 个非测试文件共新增 2,395 行、删除 324 行。已验证这批文件的 89 个 Git blob 并在本地比较。

## 数据流与权限

以下行号对应上述 v8.1.40 提交。

- **凭据文件**　`sdk/cliproxy/auth/codex_persist.go:71–190` 在文件锁内检查凭据类型及编辑基线，区分 API 密钥、外层 OAuth 与嵌套 SIWC 凭据。管理端显式修改字段遇到类型冲突时返回 HTTP 409（`internal/api/handlers/management/auth_files_fields.go:134–135,344–345`）。
- **刷新状态**　`sdk/cliproxy/auth/conductor_persistence.go:250` 根据落盘后采纳的凭据更新版本、拒绝状态和冷却记录。文件、Git、对象、PostgreSQL 存储和插件回调读取有效刷新时间。未注册凭据的克隆关系通过弱引用与数字标识记录，`types.go:2013` 按凭据是否变化合并时间戳。
- **限流响应**　`sdk/cliproxy/auth/conductor_selection.go:3879` 根据可用凭据和重试提示计算冷却期限。流式与 WebSocket 错误响应据此调整已有重置时间字段，`sdk/api/handlers/openai/openai_responses_websocket_forward.go:1477` 对齐不同层级的重试标头。
- **请求转换**　`internal/runtime/executor/codex_executor_request.go:151–152` 对已选中的 OpenAI 官方及区域主机启用音频格式转换。`gemini_vertex_executor.go:2152` 区分 Vertex 与其他目标，处理请求与回放中的推理签名。未发现新增外发地址或命令执行。

## 依赖与交付范围

主项目 `go.mod`、`go.sum`、中央 Dockerfile、原生加载器、[插件](plugins-review.md)和[管理面板](management-center-review.md)固定版本均未变。中央镜像仍在 Debian trixie 上以 CGO 编译 `./cmd/server/`，目标为 linux/amd64 和 linux/arm64。三份 README 引用的新增赞助图片不在运行时交付范围。测试文件仅核对路径及树条目，未在本地构建、执行上游代码或运行测试。详见[审查记录](review-result.json)。
