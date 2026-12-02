# CLIProxyAPI v8.1.12 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.11 `52532d8f3d082d21360a192c6d76c8783847de97`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/75f3a25a16f6dbafb5e9771ddc0d852ec66822a0/cliproxyapi/review-result.json)。
- 候选：[v8.1.12 / 1c0d1cd5fea1cb2aeda5a06358bf74ae9277a3cd](https://github.com/router-for-me/CLIProxyAPI/commit/1c0d1cd5fea1cb2aeda5a06358bf74ae9277a3cd)，官方非 draft/prerelease release，tag 直接指向该 commit。
- 124 个变更路径，与 compare 一致；74 个非测试文件、5,839 行差异按 blob SHA 校验，去掉 10 个纯 import hunk 后全量筛查（没有新增或移除 URL，没有新 HTTP 请求、凭据头、环境变量、进程执行或 embed）；Claude 认证与套餐元数据、wsrelay、管理端认证文件改动逐段阅读。依赖未变。

## 语义结论

1. Claude OAuth 令牌响应额外记录组织类型和限额档位，写入既有凭据存储；刷新仍走既有 Anthropic 端点并使用凭据自身的代理。
2. wsrelay 在本地汇总非流式回复；Antigravity 请求 gzip 与封装调整只改变发往既有端点的载荷编码。
3. 冷却、自动刷新、请求级错误、选择器与会话缓存、LCP：本地状态逻辑；插件 API 类型扩充。

中央 Dockerfile 不变（构建器 `golang:1.27-alpine3.24`，运行时 `alpine:3.24`），仅更新 workflow 源码 SHA。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.12/`。

## 其他上游

- CPA Usage Keeper：**无新版**（v2.2.0）。Watchtower：**无新版**（v1.24.3）。
