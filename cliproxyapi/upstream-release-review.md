# CLIProxyAPI v8.1.20 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.19 `44c9b4e06f50259502dde8ff106c9614b35180b4`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/1b0028dbb8666a9ebcb4b17ddfc053d1f08dee72/cliproxyapi/review-result.json)。
- 候选：[v8.1.20 / 8aaf875c8dddf577d47f57b01206bdffa255ddbb](https://github.com/router-for-me/CLIProxyAPI/commit/8aaf875c8dddf577d47f57b01206bdffa255ddbb)，官方非 draft/prerelease release，3 个提交。
- 70 个变更路径（compare 未截断），52 个非测试文件、约 5.4k 行差异全量筛查，新增 URL 逐个列出核对；新的 Google AI Ultra 提供方、执行器请求构造、DPoP 密钥、文件写入和新 HTTP 路由逐段阅读。主模块 go.mod/go.sum 未变；pluginhost 与 cgo 专用文件未变。

## 语义结论

1. **Google AI Ultra 登录（新）：** PKCE + DPoP，P-256 密钥在本地生成并随凭据存进认证文件。请求只发往 `accounts.google.com`、`oauth2.googleapis.com`（token/revoke）和 `generativelanguage.googleapis.com`；base_url 只能由认证文件覆盖。client-id/secret/version 由运营方配置，三项配齐前不启用，本部署不受影响。
2. **新路由：** 未鉴权的 `GET /google-ultra/callback` 复用已有的 `WriteOAuthCallbackFileForPendingSession`，只给 state 匹配的待处理会话写回调文件，与其他提供方一致。
3. **文件：** 认证目录内的重新授权标记文件（0600）；命令行登录在认证目录里等回调文件。
4. **其他：** Antigravity 思考变体继承静态联网搜索；签名历史重放保护只作用于 Antigravity；interactions 转换器调整：状态和载荷逻辑。

本地用 Go 1.27.5 以 CGO 编译 `./cmd/server` 通过，googleultra、sdk/auth、internal/api、auth 调度测试通过。未做扫描。

## 构建边界：CGO + glibc，内置插件

2026-12-05 起去掉 Alpine 静态版，`:latest` 由 `cliproxyapi/Dockerfile` 以 `CGO_ENABLED=1` 在 `golang:1.27-trixie` 上构建，运行于 `debian:trixie-slim`（glibc），并内置从源码编译的插件（审查见 [plugins-review.md](plugins-review.md)）。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），所以运行时必须用 glibc。

## 其他上游

- CPA Usage Keeper（v2.2.1）、Watchtower（v1.24.3）：**无新版**。cpa-workbuddy 已更新到 v0.1.8、antigravity-priority 已更新到 v1.4.4、管理面板已更新到 v1.29.6（增量审查通过，见 plugins-review.md）。
