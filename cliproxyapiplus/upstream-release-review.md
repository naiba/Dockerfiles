# cpa-usage-keeper v2.2.0 静态源码审查

结论：**通过**。固定增量及中央交付边界内未发现恶意代码或恶意依赖证据；新增一个默认可见、需管理员主动加入才上报的公开排行榜功能，见下文说明。

- 基线：v2.1.2 `047ae17d6df33e643af054a47433ac7aec4179aa`。
- 候选：[v2.2.0 / fdbce58d2701905ec6f79f56b305137f2c6c9b17](https://github.com/Willxup/cpa-usage-keeper/commit/fdbce58d2701905ec6f79f56b305137f2c6c9b17)，正式 release tag 直接指向该 commit。
- compare 截断在 300，以两端完整 tree 重算为 358 个变更路径：230 个非测试文件、33,168 行差异按 blob SHA 校验；所有新增对外 HTTP、管理接口调用、SQL 执行和前端网络/动态代码模式逐一追踪，新增的 `internal/ranking` 包全部读完；128 个测试只核对路径。
- **依赖：** 只新增 `golang.org/x/sync v0.9.0`（go.sum 的 h1 与 sum.golang.org 一致，用于 singleflight）；`package.json`/`package-lock.json`、`docker-entrypoint.sh` 未变。上游 Dockerfile 改为 `node:24-alpine3.24`/`golang:1.26-alpine3.24`，中央 Dockerfile.keeper（Node 26、Go 1.27）不变，发布前已在本地用 Node 26 + Go 1.27.4 构建验证。

## 语义结论

1. **新增公开排行榜（需注意）：** 访问 `https://ranking.router-for.ai`，该服务由 CLIProxyAPI 同一组织开源维护（`router-for-me/cpa-usage-ranking`）。
   - `RANKING_ENABLED` 默认 `true`，但只是显示页面；**管理员主动发起注册并完成 GitHub OAuth 之前不会上报任何数据**。
   - 加入后每天上报按模型聚合的统计（token 数、请求/成功次数、TTFT/延迟均值）以及 CPA 的 server-id 或随机 UUID；不含提示词、API Key 或凭据。
   - 打开排行榜页面（管理员或 API Key 查看者）时，会经 Keeper 转发 GET 请求到该地址读取榜单和头像；注册、同步、退出都只有管理员能操作。
   - 如果不想要这个功能，在 Keeper 容器上设置 `RANKING_ENABLED=false` 即可隐藏页面并关闭所有排行榜网络访问。
2. **数据迁移：** 概览表迁移的暂存表 SQL 由固定的内部标识拼接，其余查询都是参数化的。
3. **Web：** 排行榜与用量界面，只调用同源 API，另用 `window.open` 打开 GitHub OAuth 授权页；没有 eval 或动态脚本。

中央 Dockerfile.keeper 不变，仅更新 workflow 的 tag 与 commit。审查中未执行上游代码、未运行测试或扫描；不部署或重启。本地证据：`/root/upstream-release-review/keeper-v2.2.0/`。

## 历史

- v2.1.2（`047ae17`）：通过。
- v2.1.1（`5c97bee`）：通过。
- v2.1.0（`41b34f1`）：通过；记录于提交 `b2acd65`，路由名与 WebGL 描述在 `1d2fee8` 中更正。
