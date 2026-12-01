# CLIProxyAPI v8.1.11 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.10 `5a7bc06238d87b834ea1ff7b9e54e725daafd409`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/a611ce7f33bfbb7578de400c685e719ef714dc42/cliproxyapi/review-result.json)。
- 候选：[v8.1.11 / 52532d8f3d082d21360a192c6d76c8783847de97](https://github.com/router-for-me/CLIProxyAPI/commit/52532d8f3d082d21360a192c6d76c8783847de97)，官方非 draft/prerelease release，tag 直接指向该 commit。
- 83 个变更路径，与 compare 一致；58 个非测试文件、4,792 行差异按 blob SHA 校验，去掉 12 个纯 import hunk 后全量筛查（没有新 URL、HTTP 请求、凭据头、环境变量、进程执行或 embed）；新路由、文件读取和日志改动逐段阅读。依赖未变。

## 语义结论

1. 新增 `POST /v1/decisions`，挂在既有客户端 API Key 认证的路由组下，走正常的认证管理器执行。
2. Claude cloak 的系统提示前缀可以从运营方配置的文件读取（上限 1 MiB）。
3. Copilot Auto/Fusion 选路新增 debug 日志，记录路由评分，不记录状态令牌。
4. Antigravity 推理重放与签名清理、选择器与会话缓存、配置规范化：均为本地状态与载荷逻辑。

中央 Dockerfile 不变（构建器 `golang:1.27-alpine3.24`，运行时 `alpine:3.24`），仅更新 workflow 源码 SHA。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.11/`。

## 其他上游

- CPA Usage Keeper：**无新版**（v2.2.0）。Watchtower：**无新版**（v1.24.3）。
