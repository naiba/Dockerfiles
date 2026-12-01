# CLIProxyAPI v8.1.9 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.8 `dbe641f286a489ecb39e3c041c554371e6add864`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/a2d95bd2613e348e2668c15e555caaadde518354/cliproxyapi/review-result.json)。
- 候选：[v8.1.9 / bdf40d5214b32a449547cca11cd53a1361ede83d](https://github.com/router-for-me/CLIProxyAPI/commit/bdf40d5214b32a449547cca11cd53a1361ede83d)，官方非 draft/prerelease release，tag 直接指向该 commit。
- compare 截断在 300 个文件，以两端完整 tree 重算为 **354 个变更路径**（171 非测试、183 测试），非测试差异 54,154 行。去掉 51 个纯 import hunk 后，53,596 行全量筛查；所有新增 URL、HTTP 请求、凭据头、环境变量、监听/拨号、embed 和模板逐一追踪；执行器与翻译器的载荷逻辑只做筛查。依赖未变。

## 语义结论

1. **Antigravity AICode：** 新增访问 Google 官方端点（`aicode.googleapis.com`、`businessaicode.googleapis.com`、预发布 sandbox、`oauth2.googleapis.com`）；OAuth 客户端常量与基线相同。可选的运营方环境变量 `USE_AICODE`、`AICODE_ENDPOINT_URL`、`ANTIGRAVITY_MODEL_ENDPOINT_URL` 能覆盖端点，但只接受 https 或本机回环 http。
2. **Grounding 链接解析：** 通过同一 Antigravity 端点解析 `vertexaisearch.cloud.google.com` 重定向，结果必须是 https。
3. **Home：** 经既有 Home 通道申请 AICode 令牌，只携带已观察令牌的 SHA-256，有效期上限 24 小时。
4. **Copilot auto/fusion：** 只访问 `TrustedAPI` 白名单内的 githubcopilot 主机；fusion 用 `text/template` 渲染内嵌的固定提示模板，base64 只解码客户端提交的 data URL。
5. 其余：Antigravity 登录回调只监听 127.0.0.1；codex 刷新日志只给既有 transport 加连接追踪；`payload_query_eval` 是 JSON 谓词匹配，不执行代码；新增日志脱敏工具。没有新的进程执行或 linkname。

中央 Dockerfile 不变（构建器 `golang:1.27-alpine3.24`，运行时 `alpine:3.24`），仅更新 workflow 源码 SHA。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.9/`。

## 其他上游

- CPA Usage Keeper：**无新版**（v2.1.2）。
- Watchtower：**通过**，v1.24.3 `eefdc7a89a54d678e81ba472e92fd0796dfd3230`（见 `watchtower/upstream-release-review.md`）。
