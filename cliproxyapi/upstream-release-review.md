# CLIProxyAPI v8.1.19 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.18 `4b6f627dd4bd86c76248fd5f3e1fbbc01545bdc2`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/aaf68fbd95793f3820cc8a7af4574f59d6bb94b5/cliproxyapi/review-result.json)。
- 候选：[v8.1.19 / 44c9b4e06f50259502dde8ff106c9614b35180b4](https://github.com/router-for-me/CLIProxyAPI/commit/44c9b4e06f50259502dde8ff106c9614b35180b4)，官方非 draft/prerelease release，9 个提交。
- 33 个变更路径（compare 未截断），22 个非测试文件、约 1.6k 行差异全量筛查：没有新增或移除 URL，没有新增命令执行、环境变量、文件写入、网络连接、embed、unsafe 或 cgo。主模块 go.mod/go.sum 未变，`examples/` 不进中央构建；pluginhost 与 cgo 专用文件未变。

## 语义结论

1. **Gemini/Vertex：** SSE 流里的错误帧按上游状态码返回。
2. **Antigravity：** 思考签名可清洗时允许请求中途切换凭据（`sdk/cliproxy/auth` 的请求归属跟踪）。
3. **其他：** 管理接口的模型定义包含已发现的 OAuth 插件候选；新增 Meta Muse Ember 1.1 模型条目；Claude tool_use 字段清理改为线性；Codex websocket 出错时保留当前轮次上下文：状态和载荷逻辑。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，auth、signature、executor 测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- CPA Usage Keeper（v2.2.1）、Watchtower（v1.24.3）、管理面板（v1.29.5）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.3（增量审查通过，见 plugins-review.md）。
