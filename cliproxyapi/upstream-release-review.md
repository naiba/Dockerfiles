# CLIProxyAPI v8.1.10 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.9 `bdf40d5214b32a449547cca11cd53a1361ede83d`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/1a515304b6074e7d44c7b96f13c175e29653023a/cliproxyapi/review-result.json)。
- 候选：[v8.1.10 / 5a7bc06238d87b834ea1ff7b9e54e725daafd409](https://github.com/router-for-me/CLIProxyAPI/commit/5a7bc06238d87b834ea1ff7b9e54e725daafd409)，官方非 draft/prerelease release，tag 直接指向该 commit。
- 143 个变更路径，与 compare 一致；64 个非测试文件、8,487 行差异按 blob SHA 校验，去掉 4 个纯 import hunk 后全量筛查（没有新 URL、HTTP 请求、环境变量、进程执行或 embed）；新增管理接口和 Home 改动逐段阅读。依赖未变。

## 语义结论

1. 新增 `DELETE /v8/management/routing/session-affinity`，用于释放本地会话绑定，挂在既有的 v8 管理认证中间件之下。
2. Home 的 AICode 令牌解析和策略拒绝映射，走既有 Home 通道。
3. Antigravity 签名归属、压缩校验、Google 错误信息解析，选择器、会话缓存和 LCP：均为本地状态与载荷逻辑。
4. Codex 刷新日志只新增错误码分类（比较 syscall 常量，不发起系统调用）。

中央 Dockerfile 不变（构建器 `golang:1.27-alpine3.24`，运行时 `alpine:3.24`），仅更新 workflow 源码 SHA。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.10/`。

## 其他上游

- CPA Usage Keeper：**通过**，v2.2.0 `fdbce58d2701905ec6f79f56b305137f2c6c9b17`（见 `cliproxyapiplus/upstream-release-review.md`）。
- Watchtower：**无新版**（v1.24.3）。
