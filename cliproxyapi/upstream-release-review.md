# CLIProxyAPI v8.1.22 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.20 `8aaf875c8dddf577d47f57b01206bdffa255ddbb`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/445c07ccc2b060cd27b1879c9a0c7f6e95b1c6a1/cliproxyapi/review-result.json)。
- 候选：[v8.1.22 / f54522960e1330dbc1f7431bc9c68d0f2ad31972](https://github.com/router-for-me/CLIProxyAPI/commit/f54522960e1330dbc1f7431bc9c68d0f2ad31972)，官方非 draft/prerelease release，18 个提交；中间的 v8.1.21 包含在同一增量内。
- 107 个变更路径（compare 未截断），69 个非测试文件、约 7k 行 Go 差异全量筛查（模型目录 JSON 只含模型元数据和提示词模板，不参与模式筛查）：没有新增或移除 URL，没有新增命令执行、环境变量、文件写入、网络连接、embed、unsafe 或 cgo。主模块 go.mod/go.sum 未变；cgo 专用的 pluginhost 文件未变。

## 语义结论

1. **插件协议：** SchemaVersion 12 → 13，响应/流拦截器可选择不接收请求体，只对声明 13 及以上的插件生效；ABI 未变，内置插件照常加载。
2. **Meta：** 新增 HTTP/1.1 传输和提供方级连接池，基于已有的 httptransport/proxyutil，没有新的请求目标。
3. **其他：** Gemini Nano Banana 3 生图/改图、Claude cloak 选项、Antigravity 补全 Claude 工具调用 ID、转换器与用量修复：状态和载荷逻辑。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，pluginhost、handlers、executor/helps 测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- CPA Usage Keeper（v2.2.1）、Watchtower（v1.24.3）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.4、管理面板已更新到 v1.29.6（增量审查通过，见 plugins-review.md）。
