# cpa-usage-keeper v2.2.1 静态源码审查

结论：**通过**。固定增量及中央交付边界内未发现恶意代码或恶意依赖证据。

- 基线：v2.2.0 `fdbce58d2701905ec6f79f56b305137f2c6c9b17`。
- 候选：[v2.2.1 / ee142df20b04b90d5acf7749e1eff02f932e1113](https://github.com/Willxup/cpa-usage-keeper/commit/ee142df20b04b90d5acf7749e1eff02f932e1113)，正式 release tag 直接指向该 commit。
- 101 个变更路径，与 compare 一致；68 个非测试文件、7,094 行差异按 blob SHA 校验。Go 源码改动全部读完，前端差异做了网络和动态代码模式筛查，新组件逐个核对导入与网络调用；33 个测试只核对路径。新增二进制 `ecpa-mark.webp` 是 64×64 的 WebP 图标（EasyCLIProxyAPI 图标，附 MIT 声明）。

## 依赖

- **Go：** go-sqlite3 v1.14.48→v1.14.53，x/crypto、x/net、x/sync、x/sys、x/text 升级；go.sum 的 h1 均与 sum.golang.org 一致。按 CGO 构建标签计算可达包并筛查差异，没有命令执行、环境变量读取、文件写入、网络连接或新增网址。go-sqlite3 的 C 代码与 sqlite.org 官方 SQLite 3.54.1 amalgamation 逐字一致（官方 SHA3 `92281c86…`），只多了惯常的 `USE_LIBSQLITE3` 包装。
- **npm：** lock 中 66 个包变化（4 个新增：`@humanfs/types`、`@isaacs/nonrecursive-glob-match`、`@vitest/mocker`、`obug`，均为开发依赖），75 个移除；所有变化项都来自 registry.npmjs.org，integrity 和 tarball 与注册表元数据一致；没有新增安装脚本。`@isaacs/nonrecursive-glob-match` 是新创建的包，已检查其 tarball：纯 glob 匹配，无 Node 内置模块、环境变量或 eval。运行时依赖只有 i18next 升到 26.3.4。

## 语义结论

1. 新增 `HIDE_API_KEY_PLAINTEXT`（默认 false），开启后管理端 API Key 设置接口不再返回明文。
2. 限额探测请求的 User-Agent 字符串更新，端点不变。
3. 前端新增的 `RANKING_SERVICE_URL` 只是指向已审排行榜站点的链接；排行榜行为与 v2.2.0 相同。

**中央边界变更：** 前端构建阶段 `node:26-alpine3.24` → `node:26-alpine3.25`（只产出静态资源）；Go 构建与运行时保持 alpine3.24，等官方 golang alpine3.25 镜像发布后一起升，保持 CGO 的 musl 一致。发布前已在本地用 Node 26.14 + Go 1.27.4（CGO）构建固定源码验证。审查中未执行上游代码、未运行测试或扫描；不部署或重启。本地证据：`/root/upstream-release-review/keeper-v2.2.1/`。

## 历史

- v2.2.0（`fdbce58`）：通过；新增需管理员主动加入才上报的公开排行榜，可用 `RANKING_ENABLED=false` 关闭。

- v2.1.2（`047ae17`）：通过。
- v2.1.1（`5c97bee`）：通过。
- v2.1.0（`41b34f1`）：通过；记录于提交 `b2acd65`，路由名与 WebGL 描述在 `1d2fee8` 中更正。
