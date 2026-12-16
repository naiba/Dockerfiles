# CLIProxyAPI v8.1.28 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.27 `466d4c96b57575601b078317a09e5ee12a142f54`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/01d7a50b3c64457c973177a5954dd943ed11555d/cliproxyapi/review-result.json)。
- 候选：[v8.1.28 / d5c7cba2180ac9229ddaea93450df8fa7dd7f159](https://github.com/router-for-me/CLIProxyAPI/commit/d5c7cba2180ac9229ddaea93450df8fa7dd7f159)，官方非 draft/prerelease release，11 个提交。
- 57 个变更路径（compare 未截断），34 个非测试文件、约 2.3k 行差异。**核验方法：** 两端完整源码树的非测试 Go 代码 URL 字符串没有增减，命令执行、环境变量、文件写入、网络连接、监听、embed、linkname、unsafe、syscall 的调用次数前后一致；`service_plugins` 与 Google Ultra 额度改动逐段阅读。主模块 go.mod/go.sum、pluginhost 与插件 ABI 未变。
- 改动：Google Ultra 月度额度用尽时整个凭据冷却；Codex 推理强度改从客户端模型目录读取（新增 `sdk/cliproxy/modelcatalog`），目录刷新加锁串行；活跃流量期间的备用 OAuth 刷新、工具结果图片转给用户消息、Gemini 用量元数据等修复。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，相关 5 个包测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- Watchtower（v1.24.3）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.4、管理面板已更新到 v1.29.8（增量审查通过，见 plugins-review.md）。

- CPA Usage Keeper 已更新到 v2.2.2（见 [cliproxyapiplus/upstream-release-review.md](../cliproxyapiplus/upstream-release-review.md)）。
