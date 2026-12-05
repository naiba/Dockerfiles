# CLIProxyAPI v8.1.15 静态源码审查

结论：**通过**。已批准中央构建与运行边界内，本轮静态增量未发现恶意代码或恶意依赖证据。

- 基线：v8.1.14 `c5e4a6d61331dc9f5fde088a11f76b75a49db96b`；[已提交批准报告](https://github.com/naiba/Dockerfiles/blob/adb6272f1acb2916e881ce4eb0e19a0d720d1d99/cliproxyapi/review-result.json)。
- 候选：[v8.1.15 / 720de54a1f26acd9dc50b08ae7132ba5ba2fbc80](https://github.com/router-for-me/CLIProxyAPI/commit/720de54a1f26acd9dc50b08ae7132ba5ba2fbc80)，官方非 draft/prerelease release，tag 直接指向该 commit。
- 149 个变更路径，与 compare 一致；85 个非测试文件、8,948 行差异按 blob SHA 校验，去掉 14 个纯 import hunk 后全量筛查（没有新增或移除 URL）；每处新增的 HTTP 请求和文件读写都追踪了来源。依赖未变。

## 语义结论

1. **模型目录刷新：** 改为自建 HTTP 客户端，支持运营方配置的代理；拉取地址不变（未改动的 `model_updater.go` 中 router-for-me 的默认 models.json 地址，或运营方自定义）。
2. Claude 执行器请求构建重构，目标仍是配置的 base URL；Copilot Grok 工具与响应转换、插件流结束处理只是载荷逻辑。
3. 管理端修改认证文件字段时，先解析符号链接再读取该凭据文件；原子写入的临时文件命名调整。
4. Antigravity 认证、额度、请求归属，选择器、冷却和流式改动：既有端点上的状态逻辑。

**中央边界变更：** 运行时基础镜像由 `alpine:3.24` 升到当日发布的 `alpine:3.25`（二进制为 `CGO_ENABLED=0` 静态编译；已确认 3.25 的 amd64/arm64 仓库中有 tzdata、ca-certificates、busybox wget）。构建器 `golang:1.27-alpine3.24` 暂不变，官方尚未发布 alpine3.25 版本。审查未执行上游代码、未运行测试或扫描；不部署或重启服务。本地证据：`/root/upstream-release-review/cliproxyapi-v8.1.15/`。

## 插件版（`:cgo`）

新增 `cliproxyapi/Dockerfile.cgo`：同一个已审源码，以 `CGO_ENABLED=1` 编译，构建与运行时为 `golang:1.27-trixie` / `debian:trixie-slim`（glibc），发布为 `:cgo`。插件商店的 Linux 产物都链接 glibc（抽查 2 个，均要求 GLIBC_2.34），Alpine 加载不了。

- **边界变化：** 对比开启与关闭 CGO 时可达的源码，只多出 `internal/pluginhost` 的 5 个文件（去掉 2 个 nocgo 替身），依赖包集合不变。
- **审查：** 5 个文件全部读完，结论**通过**。内容是：dlopen 加载运营方安装的插件；加载前用子进程重新执行自身做预检；C 回调桥接到已有的主机 API；插件影子副本放在临时目录或 `<plugins>/.shadow`，清理只删自身前缀的文件。没有网络访问、外部命令或隐藏下载。
- 本地用 Go 1.27.4 以 CGO 构建通过，二进制链接 glibc，最高要求 GLIBC_2.34。插件本身是第三方进程内代码，不在审查范围内，默认关闭。

## 其他上游

- CPA Usage Keeper：**无新版**（v2.2.0）。Watchtower：**无新版**（v1.24.3）。
