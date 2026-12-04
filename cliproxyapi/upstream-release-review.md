# CLIProxyAPI v8.1.14 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.13 `2609fdf2c93df26c4178528166f14f9248c4f1b2`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/b39e461a98193ef2154a5834e20f1aa90c1ac29d/cliproxyapi/review-result.json)。
- 候选：[v8.1.14 / c5e4a6d61331dc9f5fde088a11f76b75a49db96b](https://github.com/router-for-me/CLIProxyAPI/commit/c5e4a6d61331dc9f5fde088a11f76b75a49db96b)，官方非 draft/prerelease release，tag 直接指向该 commit。
- 47 个变更路径，与 compare 一致；25 个非测试文件、2,432 行差异按 blob SHA 校验并全量筛查（没有新 URL、请求构造、环境变量、进程执行或 embed）；凭据存储中新增的每一处文件读取/删除都追踪到了路径来源。依赖未变。

## 语义结论

1. **凭据文件迁移（涉及删除，已重点核对）：** 文件、git、对象存储、Postgres 四种后端会把旧的无扩展名凭据文件迁移为 `.json`。只有在 `.json` 副本保存成功后，才删除旧文件；而且旧文件必须是认证目录内（或该凭据自己的绝对路径）的普通文件、能解析为 JSON、`type` 与凭据的提供方一致。对象存储会先删远端的旧对象。
2. Postgres 后端删除凭据时会解析精确路径或其 `.json` 回退路径；删除本身在基线中就存在。
3. 插件凭据文件名解析只扫描配置的认证目录下的 `.json` 文件，并按提供方和身份匹配。
4. Claude uTLS 传输、Codex service tier 转换、Home 会话别名、插件执行器用量：既有端点上的请求与状态逻辑。

中央 Dockerfile 不变（构建器 `golang:1.27-alpine3.24`，运行时 `alpine:3.24`），仅更新 workflow 源码 SHA。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.14/`。

## 其他上游

- CPA Usage Keeper：**无新版**（v2.2.0）。Watchtower：**无新版**（v1.24.3）。
