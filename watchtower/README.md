# Watchtower

中央镜像使用 [nicholas-fedor/watchtower v1.25.1](https://github.com/nicholas-fedor/watchtower/tree/1293c2992939d07eb1ea4c14b5044da97784753e) 的固定源码。[Actions](https://github.com/naiba/Dockerfiles/actions/workflows/watchtower.yml) 向 `ghcr.io/naiba-forks/watchtower` 发布 linux/amd64 和 linux/arm64，标签为 `v1.25.1-1293c29`、`v1.25.1` 和 `latest`。

## 审查与构建

[审查报告](upstream-release-review.md)、[增量证据](incremental-review-evidence.json) 和 [批准记录](review-approval.json) 限于中央构建与 scratch 运行边界内的恶意行为审查。历史增量可从 Git 追溯。

中央工作流验证正式 tag 对应的完整 SHA，并校验批准记录中的 Dockerfile/工作流哈希。源码白名单为 `go.mod go.sum main.go cmd/ internal/`（v1.24.1 起上游已无 `pkg/`）。使用 Go 1.27.5（`golang:1.27.5-alpine3.25` linux/amd64 摘要 `sha256:bb0124fdd77229d64a02467c0767f5b4f5909e3a16698c50044e5c9c972eddc5`），在 amd64 runner 交叉编译；不运行上游生成、安装或发布脚本。最终 scratch 镜像仅包含程序及固定 builder 的 CA，时区数据内嵌。

发布使用环境 `ALL` 的 `NAIBA_PAT`；只允许 master 发布，构建过程不接收此凭据。发布前验证两个子镜像真实架构、源码与中央提交标签，按摘要组装清单，并回读核验。多标签更新非原子；失败后可重跑失败任务，架构暂存标签绑定 run ID，版本及 latest 按已校验清单恢复。

`naiba-forks/watchtower` 仅存说明；实际维护在本仓库。镜像 source 标签用于关联说明仓库，`ba.nai.watchtower.upstream.source` / `revision` 标注真实上游。旧 fork 特性（包括 `WATCHTOWER_DISABLE_IMAGES`）不作兼容承诺。scratch 不附带 shell、Docker CLI 或 credential helper；这些外部程序不属于本次批准的镜像输入。

只发布镜像，不自动修改部署或重启服务；已有自动更新服务若监听标签，可能自行拉取新版本。
