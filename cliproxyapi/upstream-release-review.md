# CLIProxyAPI v8.1.35 静态源码审查

**通过**。在中央 Linux 镜像的构建与运行范围内，未发现本次增量引入恶意代码或恶意依赖的证据。

基线为中央提交 `947c5106b68e856d5bcd0436ea9ef2b2930c8eac` 已批准的 v8.1.34（`d5188c8374c4d56b4981921ce016b9be9680dd3b`）。[正式版 v8.1.35](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.35) 的标签直接指向 [`fb3ba1e15de80ffc2465c635ce82f8e4fe70fe0d`](https://github.com/router-for-me/CLIProxyAPI/commit/fb3ba1e15de80ffc2465c635ce82f8e4fe70fe0d)。下文路径和行号均对应此提交。

两端完整 Git 树与[官方变更清单](https://github.com/router-for-me/CLIProxyAPI/compare/d5188c8374c4d56b4981921ce016b9be9680dd3b...fb3ba1e15de80ffc2465c635ce82f8e4fe70fe0d) 一致。6 个提交涉及 24 个路径，已核对 42 个 Git blob。23 个补丁的重建结果与目标逐字节一致。`sdk/cliproxy/session/identity_issue9231_test.go:701` 中的 `\u0000` 和 `\u001f` 在比较结果中显示为 `\^@` 和 `\^_`。按原始 blob 还原这两处转义后，文件完全一致。已阅读全部 19 个非测试路径的增量，共新增 2,038 行、删除 436 行。

## 数据流与权限

- **错误日志**　`internal/api/middleware/response_writer.go:405–415,504–554,789–828` 在仅记录错误且发生有效错误或 panic 时强制记日志。`internal/api/middleware/request_logging.go:25–28,184–266,368–411,443–456` 从内存或临时文件分片写出已捕获的请求体及截断标记，随后清理分片。下游请求体延迟捕获上限为 32 MiB。`internal/logging/request_capture.go:20–30,294–333,406–430` 为同一请求保留至多 16 次上游尝试，上游请求体合计上限为 32 MiB。
- **日志接收方**　`internal/logging/request_logger_format.go:163–194` 和 `internal/runtime/executor/helps/logging_helpers.go:167–204,355–371,1109–1157` 在日志文本中掩码处理敏感请求头，正文可包含请求内容。`internal/logging/request_logger_writer.go:94–167` 将关闭完整日志时强制记录的错误写到本地日志目录。完整请求日志和 Home 同时开启时，`internal/logging/request_logger_home.go:29–72` 将单独复制的原始请求头、请求 ID 和日志文本交给心跳正常的 Home 客户端。`internal/home/client.go:40,1769–1777` 沿用已有的 Redis `request-log` 队列。
- **会话标识**　`sdk/cliproxy/session/identity.go:354–369,519–565,990–1260,1314–1498,1671–1726,1821–1826` 在需要派生标识时按格式读取调用方范围、前置指令、首轮用户输入和可选资源标识，将规范化结果分段写入 SHA-256。媒体地址作为文本参与计算，不触发下载。`unsafe.String` 用于只读访问字节切片。派生标识写入请求和执行选项的元数据。
- **凭据选择**　`sdk/cliproxy/auth/conductor_execution.go:482–490,685–693,782–791,1496–1545` 先确定可用提供方，再跟踪凭据尝试。`sdk/cliproxy/auth/antigravity_request_ownership.go:313–420` 仅在独立模式且路由不含 Antigravity 时跳过相关内容分类。Home 或可达 Antigravity 的路由会检查请求和原始载荷，复用上下文时保留先前的尝试记录。识别到绑定内容后限制凭据切换。
- **WebSocket 重试**　`internal/runtime/executor/codex_websockets_connection.go:208–219` 复用已有的 `response.create` 帧。`internal/runtime/executor/codex_websockets_execute.go:331–365` 和 `internal/runtime/executor/codex_websockets_stream.go:272–310` 使用原上游地址和凭据重连，重试发送首次构造的帧。

## 依赖与交付范围

`go.mod` 和 `go.sum` 与基线逐字节一致。中央镜像仍使用 Debian trixie 和 CGO 构建 `./cmd/server/`，沿用已批准的[内置插件](plugins-review.md)和[管理面板](management-center-review.md)。三个 README 新增的赞助链接及两张静态 SVG 不进入运行镜像。测试文件只核对身份和补丁，未在本地构建、运行上游代码或执行测试。完整摘要见[审查记录](review-result.json)。
