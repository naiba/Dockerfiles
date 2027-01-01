# cpa-usage-keeper v2.3.1 静态源码审查

**通过**。在中央 `Dockerfile.keeper` 的构建和运行范围内，未发现恶意代码或恶意依赖证据。

中央提交 `0a2f5b252ef3ecb75b8f90b2f0166554db234f1a` 记录的基线是 v2.3.0（`a09ff4bd9c8b73226abcdfb35bd578eee12f0d88`）。[正式版 v2.3.1](https://github.com/Willxup/cpa-usage-keeper/releases/tag/v2.3.1) 的轻量标签指向 [`39806446347211c5f91bdacbba10cd603abbffa7`](https://github.com/Willxup/cpa-usage-keeper/commit/39806446347211c5f91bdacbba10cd603abbffa7)。重建两端 Git 树并核对[官方变更清单](https://github.com/Willxup/cpa-usage-keeper/compare/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88...39806446347211c5f91bdacbba10cd603abbffa7)。63 个提交涉及 213 项变更，其中一次测试文件改名计入新旧两个路径，合计 214 个路径。134 个非测试路径对应 255 个已核验的 Git blob。

## 数据流与依赖

- **状态轮询**　[用量页](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/pages/UsagePage.tsx#L1370-L1394)在页面可见时立即读取状态，随后每 60 秒刷新一次。[请求函数](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/lib/api.ts#L1185-L1187)沿用应用基路径下的 `/api/v1/status`。页面隐藏或卸载时清除计时器并取消请求。
- **通知和重试**　[通知队列](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/stores/useNotificationStore.ts#L23-L43)在内存中按键去重，最多保留三条。[通知组件](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/components/ui/ToastViewport.tsx#L74-L86)将消息作为文本渲染。用户点击后，[重试回调](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/hooks/useScopedToast.ts#L12-L33)调用页面提供的函数。[定价写入后的重试](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/components/usage/pricing/reportPricingWrite.ts#L8-L17)重新读取定价数据。
- **凭据和排行**　凭据、配额和请求列表区分缓存数据、刷新失败和费用重算状态。[排行榜同步](https://github.com/Willxup/cpa-usage-keeper/blob/39806446347211c5f91bdacbba10cd603abbffa7/web/src/components/usage/ranking/RankingParticipationCard.tsx#L304)仍由按钮触发，中央镜像保留 `RANKING_ENABLED=false`。未见新增外发地址。

中央构建输入的变动仅在 `web/src/`。Go 后端、入口脚本、模块清单、前端依赖、锁文件和构建配置均未变。上游三个工作流、测试和夹具不进入交付产物。本次仅做静态审查，未在本地安装、构建、运行上游代码或执行测试。

---

# cpa-usage-keeper v2.3.0 静态源码审查

**通过**。在中央 `Dockerfile.keeper` 的构建和运行范围内，未发现恶意代码或恶意依赖证据。

中央提交 `4ffc94dc9244c8dbe69f545f1bd5e35bcfccacc7` 已批准 v2.2.3（`fc2ebd7830c274bc030982461f1b43b8202353c7`）。[正式版 v2.3.0](https://github.com/Willxup/cpa-usage-keeper/releases/tag/v2.3.0) 的轻量标签指向 [`a09ff4bd9c8b73226abcdfb35bd578eee12f0d88`](https://github.com/Willxup/cpa-usage-keeper/commit/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88)。两端完整 Git 树与[官方变更清单](https://github.com/Willxup/cpa-usage-keeper/compare/fc2ebd7830c274bc030982461f1b43b8202353c7...a09ff4bd9c8b73226abcdfb35bd578eee12f0d88)一致。

86 个提交涉及 283 个路径，其中 189 个为非测试路径。已核验 442 个 Git blob，逐字节重建 215 份补丁。其余 44 个文本文件直接比对两端源码，24 个二进制资源按格式和引用核对。

## 数据流与依赖

- **凭据授权**　[路由](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/api/router.go#L165-L202)将管理员授权和活动 Key 的查看入口分开。[授权事务](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/repository/credential_access.go#L123-L167)核对原授权和新增账号快照，再更新本地 SQLite 关联。原生 Key 的[明细和刷新权限](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/entities/cpa_api_key.go#L22-L23)默认关闭，可分别授权。删除 Key、移除凭据或替换账号时清理关联。
- **查看范围**　[明细接口](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/api/key_credential_details.go#L23-L103)每次检查授权，返回凭据详情时清除文件路径、备注和最后聚合事件 ID。开启明细后可查看模型、错误、配额历史和请求记录。请求按所授权凭据的 OAuth `auth_index` 查询，可能包含其他 Key 使用同一凭据的记录。
- **配额刷新**　[缓存和刷新接口](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/api/key_credentials.go#L78-L191)核对授权目标，缓存一次最多读取 50 个，手动刷新一次一个。[刷新任务](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/quota/refresh.go#L395-L439)调用[已有供应商处理器](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/quota/service.go#L321-L360)，未发现新增外发地址。
- **年度回顾**　[管理员接口](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/api/wrapped.go#L17-L20)只读本地用量和配额数据。[客户端统计](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/internal/wrapped/highlights.go#L200-L217)将 User-Agent 归类为客户端 ID 和次数。[海报下载](https://github.com/Willxup/cpa-usage-keeper/blob/a09ff4bd9c8b73226abcdfb35bd578eee12f0d88/web/src/features/wrapped/player/player.ts#L527-L579)由用户点击触发，浏览器通过 Canvas 和本地对象 URL 保存 PNG。图表、品牌映射和定价复制在前端处理。
- **构建输入**　Go 模块、前端清单和锁文件、Vite 配置、容器构建及入口脚本未变。已核对 3 个静态 SVG 的元素与属性，以及 4 个 WOFF2、19 个 MP3 和 1 个仅改名的 WebP 的文件头与本地引用。未解码媒体。中央镜像继续设置 `RANKING_ENABLED=false`。

本地仅做静态核验，未安装、构建或运行上游代码和测试。

---

# cpa-usage-keeper v2.2.3 静态源码审查

**通过**。在中央 `Dockerfile.keeper` 的构建和运行范围内，未发现恶意代码或恶意依赖证据。

从已批准的 v2.2.2 `b835dc560e3229ae7718e45231f6a900cbb30e15` 到正式版 [v2.2.3](https://github.com/Willxup/cpa-usage-keeper/releases/tag/v2.2.3) 的标签所指提交 `fc2ebd7830c274bc030982461f1b43b8202353c7`，[官方差异](https://github.com/Willxup/cpa-usage-keeper/compare/b835dc560e3229ae7718e45231f6a900cbb30e15...fc2ebd7830c274bc030982461f1b43b8202353c7) 共 96 个提交、253 个路径。两端完整 Git 树与变更清单一致。对 167 个非测试路径核验了候选文件和逆向还原的基线文件，按业务链追踪增量。测试文件只核对清单和补丁统计。

## 数据流与依赖

- **插件额度**　[插件映射](https://github.com/Willxup/cpa-usage-keeper/blob/fc2ebd7830c274bc030982461f1b43b8202353c7/internal/cpa/dto/pluginquota/quota.go#L4) 只允许 doubaowork、qoder、trae、workbuddy、zcode。[查询](https://github.com/Willxup/cpa-usage-keeper/blob/fc2ebd7830c274bc030982461f1b43b8202353c7/internal/cpa/plugin_quota.go#L18-L19) 通过已有管理客户端向配置的 CPA 发送 `auth_index`，管理密钥随请求头发送。排障采集保留路径、状态和响应正文，未采集请求头。
- **会话与套餐**　[管理员路由](https://github.com/Willxup/cpa-usage-keeper/blob/fc2ebd7830c274bc030982461f1b43b8202353c7/internal/api/router.go#L160-L182) 下新增会话查询和周期套餐修改。会话在本地 SQLite 聚合，点击复制按钮才将根会话 ID 写入剪贴板。事件导出增加来源、显示名和父会话 ID。套餐覆盖按账户和周期写入本地数据库，可恢复自动值。
- **排行趋势**　[模型统计请求](https://github.com/Willxup/cpa-usage-keeper/blob/fc2ebd7830c274bc030982461f1b43b8202353c7/internal/ranking/client.go#L277-L283) 向已有的 `ranking.router-for.ai` 读取日或周汇总，不带请求体或 Bearer 密钥。中央镜像保留 `RANKING_ENABLED=false`，默认不创建排行服务、不注册对应路由。
- **构建输入**　Go 依赖、前端依赖版本及来源、构建脚本、Vite 配置和容器入口脚本未变。前端清单和锁文件仅在根包增加 Node.js 最低版本 24.23.0。20 个新增 SVG 仅含静态图形和内部引用。演示站的传输代码仅在 demo 模式加载。

审查通过后，用 Node 26.15.1 执行 `npm ci --ignore-scripts` 和 `npm run build`，再用 Go 1.27.5 在 linux/arm64（glibc）开启 CGO 编译。已核对二进制中的 `v2.2.3-fc2ebd7` 和嵌入的前端首页，未运行上游测试或服务。

---

# cpa-usage-keeper v2.2.2 静态源码审查

结论：**通过**。固定增量及中央交付边界内未发现恶意代码或恶意依赖证据。

- 基线：v2.2.1 `ee142df20b04b90d5acf7749e1eff02f932e1113`。
- 候选：[v2.2.2 / b835dc560e3229ae7718e45231f6a900cbb30e15](https://github.com/Willxup/cpa-usage-keeper/commit/b835dc560e3229ae7718e45231f6a900cbb30e15)，正式 release tag 直接指向该 commit。
- 约 120 个提交、281 个变更路径（229 个非测试）。**依赖未变：** go.mod/go.sum、web/package.json 依赖、package-lock.json、上游 Dockerfile 与 docker-entrypoint.sh 都没有改动。Go 与前端差异按网址、命令执行、环境变量、文件写入、网络连接、eval、HTML 注入、fetch 筛查；新导入接口、XLSX 解析、订阅计费接口、演示模式的引入条件逐段阅读。

## 语义结论

1. **事件导入（新）：** `POST /usage/events/import` 挂在 `adminProtected` 下，需管理员登录；请求上限 32MB，XLSX 用标准库 `archive/zip` + `encoding/xml` 解析，解压总量上限 128MB，另有行列上限。
2. **订阅计费与额度分析：** 凭据订阅到期、续费记录和额度价值分析，接口都在 `adminProtected` 下；数据库迁移新增列。
3. **分层缓存写入计价：** 沿用原有的 LiteLLM 价格来源。
4. **演示站：** `web/src/demo` 的内存传输只在 vite `mode=demo` 时动态引入；中央构建用默认模式，本地构建的 `dist` 中没有演示代码。
- 没有新的外部主机、命令执行或凭据流向。

本地 Node 26 下 `npm ci --ignore-scripts` 与 `npm run build` 通过，Go 1.27.5 以 CGO 编译 `cmd/server` 通过，service 与 api 测试通过（glibc 环境）。

---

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
