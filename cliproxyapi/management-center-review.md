# CLIProxyAPI 管理面板静态源码审查

CPA 默认每 3 小时从 GitHub 下载最新的 `management.html`。本仓库改为在镜像构建时，从固定 SHA 的源码构建面板，放到 `/app/static/management.html`。部署时必须设置 `management.disable-auto-update-panel: true`：面板文件已存在、又关闭了自动更新时，CPA 不会再从网络下载。

## Cli-Proxy-API-Management-Center v1.29.9（增量）

**通过**。[正式版 v1.29.9](https://github.com/router-for-me/Cli-Proxy-API-Management-Center/releases/tag/v1.29.9) 的标签直接指向 [`98adea3111c90721ad458d7c9b547376e2829b9e`](https://github.com/router-for-me/Cli-Proxy-API-Management-Center/commit/98adea3111c90721ad458d7c9b547376e2829b9e)。以下路径和行号均对应此提交。

[相对 v1.29.8 的增量](https://github.com/router-for-me/Cli-Proxy-API-Management-Center/compare/dab02725b6e834b3a4a7235e40255c24fffc3550...98adea3111c90721ad458d7c9b547376e2829b9e)包含 1 个提交、9 个文件。已比对两端完整 Git 树，核对 18 个 Git blob 并逐字节重建全部补丁。已阅读服务商预设和七份翻译的改动。另有一份测试文件。`package.json` 和 `bun.lock` 均未变。

- **线路选择**　`src/features/providers/sponsor.ts:8–33,45–78,145–191` 将 APIKEY.FUN 的全球和大陆线路分别改为 `https://ai.api.tm` 和 `https://slb.api.tm`。表单 `sheets/forms/SponsorProviderForm.tsx:473–493` 显示可选地址。已有配置按协议地址匹配，未新增自动迁移旧地址的逻辑。
- **密钥去向**　用户打开模型发现或点击用量查询后，表单通过 `sheets/forms/useModelDiscovery.ts:84–165` 或 `sheets/forms/useSponsorUsageCheck.ts:66–125` 调用 `src/services/api/apiCall.ts:79–85`。CPA 经 `/requests/api-call` 代理请求。用量查询将该服务商密钥作为 Bearer 令牌发往所选线路的 `/v1/usage`。若大陆线路请求抛出异常，会用同一密钥尝试全球线路。收到非 2xx 状态码则直接返回错误。未发现新增的后台传输，未独立核验第三方域名归属或服务端行为。
- **附件核验**　下载的官方 `management.html` 共 4,101,385 字节，SHA-256 为 `63930daf9177d0796772922d5192db6db75cada7b6415b529a4a21c0fb5e675a`，与发布记录一致。未在本地运行或构建上游代码。镜像构建时，Dockerfile 要求从固定源码生成的 HTML 与该摘要一致。

## Cli-Proxy-API-Management-Center v1.29.8（增量）

结论：**通过**。

- **来源：** 正式 release `v1.29.8`，tag 直接指向 commit `dab02725b6e834b3a4a7235e40255c24fffc3550`。
- **范围：** 相对 v1.29.7 共 3 个提交、27 个文件；`package.json` 与 `bun.lock` 未变。源码差异全部筛查。
- **改动：** 新增赞助商快捷配置 ModelGo（`api.modelgo.ai`，带推广链接），写法与已有赞助商预设相同，只在用户自己添加该服务商时填入地址，不做用量检查；Google Ultra 额度查询改用账号级的 `v1alpha:getUsagePerUserQuota`，仍经 CPA 的 api-call 代理。没有新的直接网络调用。
- **可复现：** 本地 Node 26.15.0 + bun 1.4.5 构建结果 sha256 `23a5c358055c0b9b7b1e80111d9e41c12de9aaa6017de4d0ecbccfb5c8ba8a56`，与 release 附件 digest 逐字节一致，已写入 `MANAGEMENT_CENTER_SHA256`。

## Cli-Proxy-API-Management-Center v1.29.7（增量）

结论：**通过**。

- **来源：** 正式 release `v1.29.7`，tag 直接指向 commit `2f5ab0eda009a91b7658c065f18a9c310cd5c192`。
- **范围：** 相对 v1.29.6 共 2 个提交、12 个文件；`package.json` 与 `bun.lock` 未变。源码差异全部筛查：系统页改版并加入模型搜索和复制，新增一个内联 SVG；新增的 URL 只是 GitHub 两个仓库与 `help.router-for.me` 的静态链接，原本就有，只是位置变了。没有新的网络调用。
- **可复现：** 本地 Node 26.15.0 + bun 1.4.5 构建结果 sha256 `e10a731639f1beca6c85d5bca84fe3f97f9b239a386218c48583f20d729113ed`，与 release 附件 digest 逐字节一致，已写入 `MANAGEMENT_CENTER_SHA256`。

## Cli-Proxy-API-Management-Center v1.29.6（增量）

结论：**通过**。

- **来源：** 正式 release `v1.29.6`，tag 直接指向 commit `34951f816c2f55b736616b24c2e8e5e14c7af3d4`。
- **范围：** 相对 v1.29.5 共 3 个提交、67 个文件；`package.json` 与 `bun.lock` 未变，依赖不需重审。非测试改动按外部 URL、fetch/XHR、eval/Function、HTML 注入、postMessage、存储、动态 import 筛查；Google AI Ultra 的 OAuth 与额度查询逐段阅读。
- **改动：** 新增 Google AI Ultra 登录与额度查询，额度请求经 CPA 的 `/v0/management/api-call` 发往 `generativelanguage.googleapis.com`，token 用 `$TOKEN$` 占位由后端替换，与 Antigravity 相同；日志页过滤与解析重构；其余为界面调整。没有新的直接网络调用。
- **可复现：** 本地 Node 26.15.0 + bun 1.4.5 构建结果 sha256 `d3fdd62f5d33c3fd78fd0d40d14661671789381e67be424bb6280f6b1cc9521f`，与 release 附件 digest 逐字节一致，已写入 `MANAGEMENT_CENTER_SHA256`。

## Cli-Proxy-API-Management-Center v1.29.5

结论：**通过**（附说明）。

- **来源：** [router-for-me/Cli-Proxy-API-Management-Center](https://github.com/router-for-me/Cli-Proxy-API-Management-Center)，正式 release `v1.29.5`，tag 直接指向 commit `d4c948e95278cd73f8b9f9a1d949bb43f90cdd3d`。
- **构建：** 在 `node:26-trixie-slim` 里放入 `oven/bun:1.4-debian` 的 bun 二进制，先 `bun install --frozen-lockfile --ignore-scripts`，再 `bun run build`（`tsc && vite build`，用 vite-plugin-singlefile 打成单个 HTML）。
  - 这和上游 release.yml 一致：bun 只安装依赖，vite 跑在 Node 上。
  - 如果在没有 Node 的 oven/bun 镜像里构建，vite 会改由 bun 运行，产物（模块预加载辅助代码）就会和官方不同。第一次 CI 就是这样，已改正。
- **可复现，并作为构建关卡：** 本地用 Node 26 + bun 1.4.5 从该 SHA 构建出的文件，sha256 为 `d072c8de222dae4e3d4d0469d91e432e51574ee292e6e128df23f196d39da94a`，与官方 release 附件 `management.html` 的 digest 逐字节一致。这个值写在 workflow 的 `MANAGEMENT_CENTER_SHA256` 里，Dockerfile 构建后用 `sha256sum -c` 校验，不一致就构建失败。

**审查范围（如实说明）：** `src/` 约 7.8 万行 TS/TSX，**没有逐行通读**。做法是：
- 全部源码做模式筛查：外部 URL、`fetch`/axios/XHR、`eval`/`Function`、HTML 注入、`iframe`、`postMessage`、WebSocket/`sendBeacon`、存储读写。
- 逐行读完的敏感链：API 客户端（`services/api/client.ts`）、密钥存储（`stores/useAuthStore.ts`）、所有直接网络调用点、插件页 iframe 与资源地址解析、赞助商服务商模板与额度检查。

**结论要点：**
- **管理请求：** 只发往用户填写的 CPA 地址，带 `Authorization: Bearer <管理密钥>`。管理密钥经混淆后存在浏览器 localStorage。
- **第三方额度查询：** Anthropic、OpenAI/ChatGPT、Google、xAI/Grok、Kimi、GitHub Copilot、Devin、Meta 等，全部经 CPA 的 `/v0/management/api-call` 由服务端代发，目标都是各服务商的官方接口。
- **浏览器直连：** 只有两处。
  - 系统页从 CPA 自己的 `/v1/models` 拉取模型列表；
  - 旧版后端探测，请求的也是 CPA 地址。
- **动态代码：** 没有 eval、`new Function` 或 HTML 注入，构建产物没有外部 script/link。
- **插件页：** 用 iframe 加载插件声明的页面（不带 sandbox）。本镜像只内置已审查的插件，它们的页面都是同源的 `/v0/management/plugins/<id>/*`。
- **不会自动写配置：** 写配置都来自用户在界面上的操作。
- **说明（非恶意）：** 面板内置了赞助商服务商模板，带邀请码的注册链接和广告 logo（apikey.fan、fenno.ai、aicodemirror、七牛、bestproxy 等）。只有用户主动添加该服务商并填写 Key 后，才会向它们发请求。

## 依赖

`bun.lock` 共 279 个条目：
- 207 个带 sha512，与 npm registry 的 `dist.integrity` 一致；
- 72 个在 lock 里的 integrity 为空（bun 安装时无法用哈希校验，只能依赖 npm"已发布版本不可覆盖"的规则）。已逐个确认这些版本都在 npm registry 上，并记录了 registry 的 integrity。
- **安装脚本：** 带安装脚本的只有 `@parcel/watcher`（sass 的可选依赖）和 `fsevents`（仅 macOS）。构建用 `--ignore-scripts`，一律不执行。
- **局限：** 依赖包本身没有做代码审查。浏览器端运行时依赖只有 13 个直接依赖（react、codemirror、axios、i18next、motion、zustand、yaml、@noble/hashes、react-router 等），都是主流包。

证据目录：`/root/upstream-release-review/management-center/`（依赖核对结果：`deps_v1.29.5.json`、`deps_v1.29.5_empty_integrity_registry.json`）。

## 维护

核对最新正式版的标签、完整提交和附件摘要。按已批准的提交审查源码增量，依赖有变化时核对来源、选中版本和安装脚本。通过后同步工作流中的标签、提交和 `MANAGEMENT_CENTER_SHA256`，跟踪双架构构建的摘要校验结果。
