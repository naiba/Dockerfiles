# CLIProxyAPI v8.1.17 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.15 `720de54a1f26acd9dc50b08ae7132ba5ba2fbc80`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/2017217adbe29fc48071d53e33a6731e0f142d15/cliproxyapi/review-result.json)。
- 候选：[v8.1.17 / b2e9927fc1f8be7e4c801f1bec58a8fe6c2a3f00](https://github.com/router-for-me/CLIProxyAPI/commit/b2e9927fc1f8be7e4c801f1bec58a8fe6c2a3f00)，官方非 draft/prerelease release，tag 直接指向该 commit；中间的 v8.1.16 包含在同一增量内。
- 270 个变更路径，与 compare 一致；146 个非测试文件、21,301 行差异按 blob SHA 校验，去掉 29 个纯 import hunk 后全量筛查：没有新增或移除 URL，没有新增命令执行、环境变量读取、文件写入、网络连接、embed 或 cgo。新增和存储相关的文件逐个核对了文件与网络操作。依赖未变。**说明：** 2.1 万行是筛查，不是逐行通读。

## 语义结论

1. **插件协议：** SchemaVersion 11 → 12，新增 compaction 接管方法；ABI 版本仍为 1，宿主按插件声明的 schema 版本做兼容，内置插件可以继续加载。只在 cgo 构建里出现的 pluginhost 文件这次没有改动。
2. **Antigravity：** grounding 链接解析增加缓存，AICode 主机跳过 rewriteUri；请求的仍是原来的 Google 端点。
3. **本地存储：** bbolt KV 打开配置的本地路径（权限 0600）；Antigravity 登录存储只在认证目录内读写凭据文件。
4. **其他：** Copilot 自动选择的续接状态、凭据冷却/刷新/选择重构、WebSocket 转发：状态和载荷逻辑。

审查未执行上游代码、未运行测试或扫描。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.17/`。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- CPA Usage Keeper（v2.2.1）、Watchtower（v1.24.3）、antigravity-priority（v1.4.2）、cpa-workbuddy（v0.1.7，增量审查通过，见 plugins-review.md）、管理面板（v1.29.5）：**无新版**。
