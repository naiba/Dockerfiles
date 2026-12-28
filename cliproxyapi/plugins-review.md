# 内置插件静态源码审查

镜像 `ghcr.io/naiba/cliproxyapiplus:latest` 在构建时用下列固定 SHA 的源码编译插件，放进 `/app/plugins/`。不从插件商店下载二进制：Release 里的 `.so` 由作者自行上传，无法证明与源码一致。

审查范围：每个插件第一次审查时，读完 c-shared 主包能到达的全部非测试源码；依赖核对来源，并复用已批准的基线。插件升级时，与 CLIProxyAPI 一样只审"已批准 SHA → 新正式版 SHA"的增量。审查没有执行上游代码、运行测试或扫描。结构化记录见 [`plugins-review-result.json`](plugins-review-result.json)。

## antigravity-priority v1.4.4（增量）

结论：**通过**。
- **来源：** 正式 release `v1.4.4`，tag 直接指向 commit `1492c375b6bf2480d5f70a3452636e64e2f9194f`。
- **范围：** 相对 v1.4.3 共 16 个文件、3 个提交，go.mod/go.sum 没变；非测试改动全部读完。
- **改动：** 额度剩余 100% 且没有 resetTime 的窗口也视为有效证据；请求历史页在可见时每 15 秒经原有的同源接口静默刷新。
- 没有新的请求目标、文件操作、命令执行或凭据流向。本地 c-shared 编译通过，internal 全部测试通过。

## antigravity-priority v1.4.3（增量）

结论：**通过**。
- **来源：** 正式 release `v1.4.3`，tag 直接指向 commit `2d61c9ca27bb20dbeffdef0dbd4284ebf555eacc`。
- **范围：** 相对 v1.4.2 共 41 个文件、7 个提交，go.mod/go.sum 没变。`internal/` 下非测试的 Go 改动全部读完，管理页面脚本和标记做了筛查；`cmd/devserver` 不进构建。
- **改动：**
  - 模型选择器和排除列表按思考后缀聚合：排除不带后缀的基础模型时，会一并排除它的各个后缀变体。
  - 校准间隔默认 30 分钟，最小 5 分钟。已存的更小值在运行时按 5 分钟算，但面板保存设置会校验失败，需先调大。
  - 开启 auto_apply 时，空闲账号不再兜底探测；空闲超过 max(30 分钟, 2×间隔) 后的第一次请求，会异步对该账号做一次额度探测，走原有的 host 回调探测路径。
  - 接受没有 resetTime 的额度桶。
- 没有新的请求目标、文件操作、命令执行或凭据流向。本地 c-shared 编译通过，internal 全部测试通过。

## antigravity-priority v1.4.2

结论：**通过**（附注意事项）。

- **来源：** [ygq-future/antigravity-priority](https://github.com/ygq-future/antigravity-priority)，正式 release `v1.4.2`，tag 直接指向 commit `185a3ff860c8e4c524eef2cc3026e565a68ff66a`。
- **构建：** `go build -buildmode=c-shared -trimpath -ldflags="-s -w" .`，与上游 release.yml 相同。
- **规模：** 12 个包、97 个文件、约 2.7 万行，全部是标准库，没有第三方依赖；`cmd/devserver` 不进入构建。
- **网络：**
  - 访问 Antigravity 官方的 `daily-cloudcode-pa.googleapis.com`（限额汇总、loadCodeAssist、预热时调用 generateContent），全部经 CPA 的 `host.http` 回调发出。
  - 插件唯一直接发出的请求，是 GET `raw.githubusercontent.com/ygq-future/magpie-prompt-guard/main/phrases.json`。
- **凭据：** 通过 `host.auth.get` 读取 Antigravity 认证文件，取 access_token 和 project_id，只放进上面 Google 端点请求的 Authorization 头。
- **写入：**
  - 只改认证文件里的 `priority` 和 `disabled` 字段（原子替换）；`auto_apply` 默认关闭，只出计划，不改文件。
  - 状态文件写在 `data/antigravity-priority/`。
- **管理页面：** 只请求同源的 `/v0/management/plugins/antigravity-priority/*`，带管理密钥；没有外部脚本或资源，只有两个 GitHub 链接。

**注意事项：**
1. **Prompt Guard（默认关闭）：** 开启后会按"查找/替换"规则改写发往 Antigravity 的 system prompt。规则来自作者仓库 **main 分支**上的 `phrases.json`，开启状态下每次启动都会同步，远程新增的规则默认生效，等于作者可以远程改写你的提示词。建议保持关闭。
2. **启动时拉规则：** 即使 Prompt Guard 关闭，只要本地还没有规则，启动时也会拉取一次 `phrases.json`。这是纯 GET，不带业务数据，结果存下来但不生效；GitHub 能看到出口 IP 和 User-Agent。
3. **预热（默认关闭）：** 开启后会用随机提示词向 Antigravity 发真实的 generateContent 请求，消耗额度。

## cpa-workbuddy v0.2.3（增量）

**通过**。中央提交 `b5f235c91b270c54b3a0016d6ab01db61efe0539` 已批准 v0.2.2（`586028d4a4b7eb9bf9757e48bf9a41694b7e6b55`）。[正式版 v0.2.3](https://github.com/ygq-future/cpa-workbuddy/releases/tag/v0.2.3) 的轻量标签指向 [`c7386f8a34fb6d684c86908d658bb1f7db7495da`](https://github.com/ygq-future/cpa-workbuddy/commit/c7386f8a34fb6d684c86908d658bb1f7db7495da)。两端完整 Git 树与[官方变更清单](https://github.com/ygq-future/cpa-workbuddy/compare/586028d4a4b7eb9bf9757e48bf9a41694b7e6b55...c7386f8a34fb6d684c86908d658bb1f7db7495da)一致。3 个提交涉及 11 个文件，已核对 21 个 Git blob，逐字节重建全部补丁。10 个非测试文件共新增 261 行、删除 47 行。

以下路径均相对该提交的 `internal/workbuddy/`。

- **跨账号付费拦截**　`config.go:56` 的 `block_paid_after_free` 默认关闭。启用后，`free_model_guard.go:43–125,152–197` 可通过 `host_client.go:55–85,122–155` 的宿主回调列举 WorkBuddy 账号，跳过禁用项并读取凭据。跨账号缓存只保留账号 ID、站点和模型快照，不保存登录令牌。若同名模型从免费转为付费且未获放行，可返回 HTTP 429，避免故障转移时使用其他付费账号。无站点前缀且两个站点的前缀设置都关闭时，检查可跨站点。
- **管理面板**　`assets/panel.html:3795,4583–4590,4706–4716,6259–6289` 的顶栏刷新按钮复用同源管理接口，使用管理密钥请求账号概览，在用量页另取统计。设置页有未保存更改时先提示。概览刷新和放行操作同步更新内存快照（`panel.go:398,522,631`）。

`go.mod`、`go.sum` 和 c-shared 构建入口未变。未发现新增外发主机、文件写入目标或命令执行。测试文件仅核对身份和补丁，未在本地构建、加载插件或运行上游测试。

## cpa-workbuddy v0.2.2（增量）

**通过**。中央提交 `0168063088e1027b9cb0904da5f11daf0a412118` 已批准 v0.2.1（`ebd6b0c8255a894e5dd3bbaac695840fb3e16e43`）。[正式版 v0.2.2](https://github.com/ygq-future/cpa-workbuddy/releases/tag/v0.2.2) 的轻量标签指向 [`586028d4a4b7eb9bf9757e48bf9a41694b7e6b55`](https://github.com/ygq-future/cpa-workbuddy/commit/586028d4a4b7eb9bf9757e48bf9a41694b7e6b55)。两端完整 Git 树与[官方变更清单](https://github.com/ygq-future/cpa-workbuddy/compare/ebd6b0c8255a894e5dd3bbaac695840fb3e16e43...586028d4a4b7eb9bf9757e48bf9a41694b7e6b55)一致。5 个提交涉及 18 个文件，已核验 32 个 Git blob，逐字节重建全部补丁。13 个非测试文件共新增 938 行、删除 75 行。

除插件路由外，下列路径均相对该提交的 `internal/workbuddy/`。

- `config.go:33,56,87` 新增默认关闭的 `block_paid_after_free`。启用后，`chat_request.go:89` 和 `free_model_guard.go:16–41` 根据有效账号快照，在请求前对曾免费、现付费且未放行的模型返回 HTTP 429。账号快照保存原始与归一化的模型标识及放行记录。模型恢复免费时，`model_catalog.go:277–381` 和 `models.go:135–151,246–249` 清除对应放行记录。
- `internal/plugin/runtime.go:245` 注册同源管理接口 `POST /v0/management/plugins/cpa-workbuddy/models/allow-paid`。`panel.go:534–618` 支持指定 `auth_index`。概览和单账号弹窗中的“允许付费”按钮均只提交模型名（`assets/panel.html:6018–6110`），服务会逐个锁定账号，为所有当前拦截该模型的账号保存放行记录。保存失败时，宿主日志可含账号索引和错误。
- `host_client.go:227–256,276–327` 沿用宿主账号读取和保存接口。临期令牌可经 `refresh.go:201–213` 和 `service.go:53–60` 在所属站点 `copilot.tencent.com` 或 `www.workbuddy.ai` 刷新。管理密钥弹窗改为按需加载，沿用本地存储及同源请求（`assets/panel.html:4395–4459,5476–5489`）。
- `scheduler.go:219–224,327–344,363–460` 汇总签到进度和结果。汇总可含错误信息，沿用宿主日志和 `scheduler_state.go:24–31,52–110` 的 `data/cpa-workbuddy/scheduler.json`，路径可由 `CPA_WORKBUDDY_SCHEDULER_PATH` 指定。

`go.mod`、`go.sum` 和 c-shared 构建入口未变。未发现新增外发主机、文件写入目标或命令执行。测试文件仅核对身份和补丁，未在本地构建、加载插件或运行上游测试。

## cpa-workbuddy v0.2.1（增量）

**通过**。基线为中央提交 `a15cde96e30c5cc79ff1fcde48feda2be6ec1b3e` 已批准的 v0.2.0（`30d28ea89e8ac0fa1db196adb67e30525f1d3d6d`）。[正式版 v0.2.1](https://github.com/ygq-future/cpa-workbuddy/releases/tag/v0.2.1) 的轻量标签指向 [`ebd6b0c8255a894e5dd3bbaac695840fb3e16e43`](https://github.com/ygq-future/cpa-workbuddy/commit/ebd6b0c8255a894e5dd3bbaac695840fb3e16e43)。两端完整 Git 树与[官方变更清单](https://github.com/ygq-future/cpa-workbuddy/compare/30d28ea89e8ac0fa1db196adb67e30525f1d3d6d...ebd6b0c8255a894e5dd3bbaac695840fb3e16e43)一致。4 个提交涉及 22 个文件，39 个 Git blob 和 22 个补丁均已逐字节核对。15 个非测试文件共新增 477 行、删除 51 行。

下列路径均相对该提交的 `internal/workbuddy/`。

- `chat.go:143` 与 `quota_guard.go:42–152` 在付费请求前按账号检查积分，阈值默认为 0，保护关闭。启用时，缓存过期会通过宿主账号列表或当前凭据调用 `billing.go:325–356,409–445` 原有的额度查询与刷新流程。刷新失败时可向宿主日志写入账号 ID、模型和错误信息。
- `assets/panel.html:3651,5075–5125,5211` 将阈值和缓存时长提交到原有同源配置接口。插件显示名称改为 CPA WorkBuddy。
- `scheduler.go:217,323–344,369–387` 和 `scheduler_state.go:24–110` 新增本地签到记录。默认在 `data/cpa-workbuddy/scheduler.json` 保存版本、时间和汇总，汇总可含错误文本。可用 `CPA_WORKBUDDY_SCHEDULER_PATH` 指定路径。写入同目录的 0600 文件后重命名，启动时读取。

`go.mod`、`go.sum` 和 c-shared 构建入口未变。未发现新增外发主机或命令执行。未运行上游代码或测试。

## cpa-workbuddy v0.2.0（增量）

**通过**。[正式版 v0.2.0](https://github.com/ygq-future/cpa-workbuddy/releases/tag/v0.2.0) 的轻量标签指向 [`30d28ea89e8ac0fa1db196adb67e30525f1d3d6d`](https://github.com/ygq-future/cpa-workbuddy/commit/30d28ea89e8ac0fa1db196adb67e30525f1d3d6d)。基线为中央提交 `bc27e8342084076dfb3af85a58d5e6b7888e3c8a` 已批准的 v0.1.9。两端完整 Git 树与[官方变更清单](https://github.com/ygq-future/cpa-workbuddy/compare/2c159823a9c0687b9d59ca540b201cabc857f4f8...30d28ea89e8ac0fa1db196adb67e30525f1d3d6d) 一致。2 个提交涉及 15 个文件，核验了 29 个 Git blob，全部补丁重建结果与目标逐字节一致。已阅读 11 个非测试文件的增量，共新增 140 行、删除 318 行。

下文行号对应上述 v0.2.0 提交，除特别注明外，路径相对 `internal/workbuddy/`。

- **国际签到**　删除成长热力图查询和向 `/v2/report` 发送的模拟聊天事件。`billing.go:17–21,809–827,858–886,1034–1090` 通过 `host.http.do` 向账号所属站点提交空 JSON 对象，先查 `/v2/billing/meter/checkin-activity-status`，再按需调用 `/v2/billing/meter/daily-checkin`。`service.go:53–60` 将国内、国际站点分别固定为 `copilot.tencent.com`、`www.workbuddy.ai`。
- **请求头与凭据**　`credentials.go:432–490` 沿用账号令牌、用户标识和企业范围。国际签到使用桌面客户端的 User-Agent，国际版资源汇总及两项积分包查询增加 `Accept-Language: en`。`refresh.go:201–213` 仍将刷新令牌发往所属站点的 `/v2/plugin/auth/token/refresh`，`host_client.go:227–256,309–327` 通过 `host.auth.save` 保存到原凭据记录。
- **管理面板**　`internal/plugin/runtime.go:234–248` 移除 `/daily-bonus` 路由。`assets/panel.html:3619,4386–4393,5850–5876` 将账号索引或站点筛选条件提交给同源 `/checkin` 接口。`panel.go:210–231` 和 `billing.go:958–994` 在批量签到时先按站点筛选已启用账号，再按需刷新凭据。
- **定时任务**　`config.go:18–19,50–51` 保留插件启用后默认开启自动签到的设置，基准时间为本地 09:00，前后各 3 小时。`scheduler.go:267–310` 提交前复核账号和时间窗口，在内存记录已完成或结果不确定的提交。

`go.mod` 和 `go.sum` 与基线一致。中央镜像仍从 `./cmd/cpa-workbuddy` 编译共享库。未发现新增的第三方接收方、文件写入目标或命令执行。测试文件仅核对身份和补丁，未在本地构建、加载插件或运行上游测试。

## cpa-workbuddy v0.1.9（增量）

**通过**。[正式版 v0.1.9](https://github.com/ygq-future/cpa-workbuddy/releases/tag/v0.1.9) 的轻量标签指向 `2c159823a9c0687b9d59ca540b201cabc857f4f8`。对照[已批准的 v0.1.8](https://github.com/naiba/Dockerfiles/blob/6f59fa7bc606e837db65074401c7c8ed50bcc64d/cliproxyapi/plugins-review-result.json) 与候选版的完整 Git 树核对了[全部差异](https://github.com/ygq-future/cpa-workbuddy/compare/6e1aeb35cb8fc2bb3c8a9edff25da55d688045c3...2c159823a9c0687b9d59ca540b201cabc857f4f8)。共 8 个提交、24 个文件，已阅读 16 个非测试文件的增量。`go.mod` 和 `go.sum` 未变。

- `internal/workbuddy/models.go:124–126,203–209,229` 和 `panel.go:448–453,501–519` 保留完整模型快照，仍经 `AuthUpdate` 或 `host.auth.save` 保存到原账号。模型发现和面板列表默认隐藏 `auto`、`default-model` 和 `max-model`。
- `assets/panel.html:3619,5042,5147` 通过原有同源设置接口提交 `exclude_auto_models`。`panel.go:261–269` 和 `config.go:198–214,237–269` 复用现有配置文件写入流程。
- `effort_map.go:15,143,237,337,382` 根据账号模型目录在内存中调整推理强度。`chat_request.go:185` 和 `messages_request.go:55` 仍使用原站点和请求头。未发现新增外联目标、凭据外传或命令执行。

上游 CI 和发布脚本不进入中央镜像。审查后用 Go 1.27.5 在 linux/arm64 编译 `./cmd/cpa-workbuddy`，核对了动态库入口 `cliproxy_plugin_init`、嵌入的版本和面板。未运行上游测试或加载插件。

## cpa-workbuddy v0.1.8（增量）

结论：**通过**。
- **来源：** 正式 release `v0.1.8`；轻量 tag 解析到 commit `6e1aeb35cb8fc2bb3c8a9edff25da55d688045c3`。
- **范围：** 相对 v0.1.7 共 17 个文件、9 个提交。go.mod 与 go.sum 没有变化。非测试的 Go 改动全部读完，panel.html 只新增一个配置开关。`cmd/project` 是上游的发布工具，不进插件构建。
- **改动：**
  - 新增 `smart_model_aggregation`（默认开）：模型列表去掉 `-free` 和地区后缀，路由时优先免费版本，用量统计记录真实上游模型 ID。
  - 模型发现在 token 临期时主动续期，遇到 401 时续期后重试一次，仍走原有的 `/v2/plugin/auth/token/refresh`。
  - 国际站同样排除 `auto` 模型。
- 没有新的请求目标、文件操作、命令执行或凭据流向。
- 本地用 Go 1.27.4 以 c-shared 编译 `./cmd/cpa-workbuddy` 通过，internal/plugin 与 internal/workbuddy 测试通过。

## cpa-workbuddy v0.1.7（增量）

结论：**通过**。
- **来源：** 正式 release `v0.1.7`；annotated tag `f6c92ced…` 解析到 commit `7b46975726d9e7e67a84025ddcb664f9d1b2533e`。
- **范围：** 相对 v0.1.6 共 16 个文件、3 个提交。go.mod 与 go.sum 没有变化。非测试的 Go 改动全部读完，panel.html 的新增内容做了筛查。
- **改动：**
  - 上游错误码 6004（使用频率限制）和 14003（容量饱和）按"仅限该模型"的限流处理；6004 会用响应体里的 `resetAt` 作为恢复时间，最长 24 小时。14018（积分用尽）标记为整个账号不可用。
  - 新增按账号记录的模型冷却列表，只存在内存里，在面板和模型列表接口中显示。
  - 图片能力的判断改为只排除特定几个 GLM 模型。
- 没有新的请求目标、文件操作、命令执行或凭据流向。

## cpa-workbuddy v0.1.6

结论：**通过**（附注意事项）。

- **来源：** [ygq-future/cpa-workbuddy](https://github.com/ygq-future/cpa-workbuddy)，正式 release `v0.1.6`；annotated tag `7e7ee8c7…` 解析到 commit `c879bc0dd1ebd3a1ab6f8abf5aae1238c1c483ca`。
- **构建：** `go build -trimpath -buildmode=c-shared ./cmd/cpa-workbuddy`，与上游 `cmd/project package` 的参数相同。`cmd/project` 是开发工具，不进入构建。
- **规模：** 4 个包、32 个文件，全部读完。
- **依赖：**
  - CLIProxyAPI SDK `v8.0.69`：模块代理记录的 Origin 为 `f7ae8feeb3710319f524730849fbe32fde1751e4`，与本仓库提交 `b2acd65` 批准的 v8.0.69 是同一个提交。
  - 其余 24 个可达模块（含 `moego => router-for-me/moego v0.1.2`）的版本都出现在已批准的 CLIProxyAPI go.sum 中。
  - 全部 25 个模块的 go.sum h1 都与 sum.golang.org 一致。
- **网络：**
  - 所有请求经 CPA 的 `host.http.do` 或 `host.http.do_stream` 发出。
  - URL 只有两个固定站点：`https://copilot.tencent.com`（国内版）和 `https://www.workbuddy.ai`（国际版），后接固定路径（登录、刷新令牌、聊天、计费和签到）。
  - token 里的 `domain` 字段只用作 `X-Domain` 请求头，不改变请求目标。
  - 凭据里出现 `api_key`、`base_url`、`endpoint` 等字段时会被拒绝，无法借凭据改写请求目标。
- **凭据：** 只处理 provider 为 workbuddy 的认证记录。`host.auth.list` 另一处用途只是读文件名，避免新登录时重名。
- **写入：**
  - 认证记录经 `host.auth.save` 写入。
  - 插件配置和用量缓存写在 `data/cpa-workbuddy/`，可用 `CPA_WORKBUDDY_CONFIG_PATH`、`CPA_WORKBUDDY_USAGE_PATH` 覆盖。
- **管理页面：** 内嵌 `assets/panel.html`，只请求同源的 `/v0/management/plugins/cpa-workbuddy/*`，没有外部资源。导入导出只在管理面板内处理 WorkBuddy 自己的凭据。

**注意事项：**
1. **自动签到（默认开启）：** 每天 09:00 前后随机 ±3 小时，对已登录的 WorkBuddy 账号签到（国内版）或领每日活跃积分（国际版）。国际版的"活跃点亮"是伪造一条 `chat_request_send` 事件上报给 workbuddy.ai，只带随机 ID 和该账号的 uid。
2. **服务条款风险：** 插件模拟官方客户端，签到、刷积分和隐藏模型都违反腾讯的服务条款，账号有被封的风险。不会把数据发给第三方。

## 维护

每次"再来"检查上游时，同时检查两个插件的最新正式版：
1. tag 解析到完整 SHA，与 `.github/workflows/cliproxyapi.yml` 里的 `*_COMMIT` 比对。
2. 有新版就审增量；依赖变化时核对来源，并检查可达包的差异。
3. 审查通过后，更新 workflow 里的 tag 与 commit，以及本文件和 `plugins-review-result.json`。
