# CLIProxyAPI v8.1.27 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.25 `4481f79016da72643d06e06989b570cef92de95e`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/0ff357ace1c39d9e8c1e4b0aed38c6b6bd6c8999/cliproxyapi/review-result.json)。
- 候选：[v8.1.27 / 466d4c96b57575601b078317a09e5ee12a142f54](https://github.com/router-for-me/CLIProxyAPI/commit/466d4c96b57575601b078317a09e5ee12a142f54)，官方非 draft/prerelease release，11 个提交；中间的 v8.1.26 包含在同一增量内。
- 108 个变更路径（compare 未截断），65 个非测试文件、约 3.6k 行差异。**核验方法：** 两端完整源码树的非测试 Go 代码 URL 字符串没有增减；敏感调用次数中 `os.Getenv` 由 24 降到 21，`syscall` 由 62 增到 64（Codex 刷新日志的 `Stat` 与 `Syncfs`），其余类别不变。Codex 刷新日志同步、新的 Cloud Code 探测辅助、`server_routes` 新增部分和管理密钥配置处理逐段阅读。主模块 go.mod/go.sum、pluginhost 与插件 ABI 未变。

## 语义结论

1. **Codex 刷新日志：** 上级目录只有执行权限时，改用同一文件系统上的 `syncfs` 落盘。
2. **SDK 探测辅助：** 默认仍发往原有的 Antigravity daily 端点，其他 base URL 只能由 SDK 调用方传入。
3. **配置：** 明文管理密钥的检查重写，长得像 YAML 键或注释的密钥不再被误拒；`server_routes` 只加了模型能力判断函数，没有新路由。
4. **其他：** Gemini 裸模型 ID 按 thinkingLevel 路由、Claude 提示缓存与 Devin 错误映射修复：状态和载荷逻辑。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，相关 7 个包测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- Watchtower（v1.24.3）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.4、管理面板已更新到 v1.29.7（增量审查通过，见 plugins-review.md）。

- CPA Usage Keeper 已更新到 v2.2.2（见 [cliproxyapiplus/upstream-release-review.md](../cliproxyapiplus/upstream-release-review.md)）。
