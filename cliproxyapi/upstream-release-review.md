# CLIProxyAPI v8.1.25 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.23 `60c4f9a7395c20c140d244740a766158137efbae`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/863ca1c755bb91287214684b75d372aa0070caa6/cliproxyapi/review-result.json)。
- 候选：[v8.1.25 / 4481f79016da72643d06e06989b570cef92de95e](https://github.com/router-for-me/CLIProxyAPI/commit/4481f79016da72643d06e06989b570cef92de95e)，官方非 draft/prerelease release，42 个提交；中间的 v8.1.24 包含在同一增量内。
- 245 个变更路径（compare 未截断），159 个非测试文件、约 1.7 万行差异，主体是把凭据校验、路由、OAuth 授权和刷新调度搬进 `sdk/auth` 与 `sdk/cliproxy/auth`。
- **核验方法：** 对两端完整源码树比较非测试 Go 代码里的 URL 字符串，只新增两个，即原有 xAI 与 Devin 浏览器登录的本机回调地址（`127.0.0.1:56121/57121`）改成了常量，没有删除项；命令执行、环境变量、文件写入、网络连接、embed、linkname、unsafe、syscall、监听端口的调用次数前后完全一致。插件宿主的 `auth_callbacks`/`auth_provider` 改动和新增的 gzip 辅助代码逐段阅读。主模块 go.mod/go.sum、插件 ABI 与 cgo 专用文件未变。

## 语义结论

1. **凭据重构：** 请求目标不变，没有新的监听端口或路由。
2. **Claude gzip（可选，默认关闭）：** 只压缩发往原有 `api.anthropic.com` 的请求体。
3. **其他：** 可选的 Codex HTTP 转 WebSocket；插件宿主保留显式的 `auth_kind`；新增 Devin 模型、Antigravity Hub 映射 2.40.0、转换器修复。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，pluginhost、sdk/auth、凭据调度、管理接口和 executor/helps 测试通过。重构部分没有逐行阅读；未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- Watchtower（v1.24.3）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.4、管理面板已更新到 v1.29.7（增量审查通过，见 plugins-review.md）。

- CPA Usage Keeper 已更新到 v2.2.2（见 [cliproxyapiplus/upstream-release-review.md](../cliproxyapiplus/upstream-release-review.md)）。
