# CLIProxyAPI v8.1.31 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

[已批准的 v8.1.29](https://github.com/naiba/Dockerfiles/blob/c4bb864eba61c2165f2a7469f666f9ec95a35329/cliproxyapi/review-result.json) 固定到 `be4991ff33d6b4b9ece4d0f0016dded894f1a551`。[正式版 v8.1.31](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.31) 的标签直接指向 [`4bcc50d0f164888104a1b64a79bb95dd3a459965`](https://github.com/router-for-me/CLIProxyAPI/commit/4bcc50d0f164888104a1b64a79bb95dd3a459965)。以下路径和行号均对应此提交。

两端完整 Git 树显示 18 个提交共变更 439 个路径。[GitHub compare](https://github.com/router-for-me/CLIProxyAPI/compare/be4991ff33d6b4b9ece4d0f0016dded894f1a551...4bcc50d0f164888104a1b64a79bb95dd3a459965) 仅列出前 300 个，且省略了 `session_binding_restore_test.go` 的补丁。逐项校验原始源码的 Git blob ID 后重建差异。排除 `*_test.go` 后剩余 372 个文件，含示例和生成工具，新增 19,824 行、删除 3,326 行。

## 数据流与权限

- **原生插件**。`internal/pluginhost/loader_unix.go:154,214,424` 在本地动态库中优先查找 `cliproxy_plugin_init_v2`，缺少该符号时沿用 v1。`loader_v2_native.go:13` 将回调绑定到插件实例。`sdk/pluginabi/v2/native/channel.go:53,119` 校验函数表并按方法分发消息。宿主的 `internal/pluginhost/callbacks_v2.go:14,60` 复用原有的 HTTP、模型和凭据处理函数。启用的插件仍能发起 HTTP 请求、按索引读取凭据原文、在认证目录保存 JSON（`host_callbacks.go:219,252` 和 `auth_callbacks.go:91,154,359–427`）。仅应启用可信插件。
- **会话恢复**。`internal/pluginhost/rpc_client.go:214` 要求插件声明恢复能力且 schema 至少为 16。`sdk/cliproxy/auth/session_binding_restore.go:24–58,132` 在原生调度下使用 SHA-256 派生绑定键和会话键。`selector.go:2651–2674,2800,2911` 隔离上下文值，候选仅包含 ID、提供方和优先级。宿主检查插件实例和配置代次、候选 ID、时间与有效期，选择器重新核对可用凭据（`internal/pluginhost/session_binding_restore.go:313,379,1201–1283`）。
- **视频**。`sdk/api/handlers/openai/openai_videos_handlers.go:46,388–476` 在启用 Home KV 时以视频 ID 的 SHA-256 为键的一部分，写入 xAI 凭据 ID 和模型名，默认有效期三小时。通过原有 Home 客户端读写，不写入令牌或视频内容。`internal/codexvideo/remote.go:30,66,231,304,365–399` 新增允许向 `https://chatgpt.com` 同源非根路径上传，拒绝用户信息、非 443 端口和同源 URL 片段，继续过滤认证头与 Cookie 并禁止重定向。
- `internal/runtime/executor/claude_executor_cloaking.go:419` 调整 Claude 计费头中的客户端版本、入口和来源。`helps/meta_tools.go:12` 仅展开本地工具定义引用。冷却响应码、请求错误分类、令牌到期调度和 Grok 图片尺寸映射未引入新外联目标。

## 依赖与交付范围

主模块仅升级 [MoeForge/moego v0.1.0-alpha.5 → v0.1.0-alpha.6](https://github.com/MoeForge/moego/compare/c15aaab407dc7a4e27b339256193416d2aa2dca7...3242c34380924b06c6add198f7d38a1aa7f4245e)。两个附注标签解引用后均与 Go 代理来源一致，候选校验和匹配 Go 校验数据库。`json/decnum.go`、`json/encode.go` 和 `ojson/doc.go` 改动限于数字解析、嵌套与长度计算。Go 1.27 选用的 `regexp/idle_go124.go` 与 `regexp/regexp.go` 通过弱引用和终结器管理内存中的匹配状态。新 ABI 使用已固定的 protobuf v1.34.1。

中央镜像继续使用 Debian trixie、CGO 和已批准的[内置插件](plugins-review.md)及[管理面板](management-center-review.md)。上游 dev 分支的议题标签工作流、示例插件、独立 C/Rust 绑定、生成工具、测试夹具和 Windows 桥接不进入中央构建。审查后以 Go 1.27.5 在 linux/arm64 编译 `./cmd/server` 并核对版本信息。未运行上游测试、服务或外部发布产物。完整摘要见[审查记录](review-result.json)。
