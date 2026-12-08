# CLIProxyAPI v8.1.18 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.17 `b2e9927fc1f8be7e4c801f1bec58a8fe6c2a3f00`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/5fe0bbe0bf60d7197316e6258e5cee07c9c159fd/cliproxyapi/review-result.json)。
- 候选：[v8.1.18 / 4b6f627dd4bd86c76248fd5f3e1fbbc01545bdc2](https://github.com/router-for-me/CLIProxyAPI/commit/4b6f627dd4bd86c76248fd5f3e1fbbc01545bdc2)，官方非 draft/prerelease release，12 个提交。
- 78 个变更路径（compare 未截断），49 个非测试文件、约 3.2k 行差异全量筛查：没有新增或移除 URL，没有新增命令执行、文件写入、网络连接、embed 或 cgo；新增一个环境变量 `OBJECTSTORE_ALLOW_UNCONDITIONAL`。go.mod/go.sum 未变。cgo 专用的 pluginhost 文件未变。

## 语义结论

1. **插件协议：** SchemaVersion 与 ABI 均未变；宿主为非 Responses 插件执行器新增 Responses compaction，走已有的执行路径，没有新网络访问。
2. **对象存储：** 可选的 `OBJECTSTORE_ALLOW_UNCONDITIONAL` 让刷新声明改用 spool/认证目录下的本地日志，默认关闭，本部署不用对象存储。
3. **其他：** Devin 流在思考签名完整后放行内容（只解析签名 protowire）、Claude sdk-cli cloak 补空 tools、Codex 按凭据关闭生图、转换器/schema/配额分类修复：状态和载荷逻辑。

本地用 Go 1.27.4 以 CGO 编译 `./cmd/server` 通过，pluginhost 与 store 测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- CPA Usage Keeper（v2.2.1）、Watchtower（v1.24.3）、管理面板（v1.29.5）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.3（增量审查通过，见 plugins-review.md）。
