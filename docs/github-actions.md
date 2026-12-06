# GitHub Actions 自动发布

仓库使用 GitHub Actions 自动完成测试、静态检查、跨平台构建、多架构 Docker 镜像构建、GHCR 发布和 GitHub Release 发布，工作流文件位于 [.github/workflows/release.yml](../.github/workflows/release.yml)。

## GPT 监控单应用源发布

桌面扩展包由独立的 [Publish App Source 工作流](../.github/workflows/publish-app.yml) 发布，安装接入和公钥指纹见 [GitHub 单应用源](../README.md#github-单应用源)。服务二进制与 Docker 镜像使用下文的 `Release` 工作流。

1. 在 `apps/chatgpt-monitor/` 修改扩展包。安装包内容变化时，递增 `package/manifest.json` 中的版本并维护 `CHANGELOG.md`。
2. 使用 `publish-app.yml` 固定版本的 `appcheck` 做本地校验，推送到 `main`。变更涉及 `apps/chatgpt-monitor/**`、`store.config.json` 或该工作流文件时自动运行，也可在 Actions 手动运行。
3. `build` 作业校验应用并构建，读取上次发布目录以保留历史版本。`sign` 作业在受保护环境 `store-publish` 读取 `DESK_STORE_SIGNING_KEY`，完成签名与核验。
4. `release` 作业自动创建或更新 `desk-store-source` Release，上传 `store.json`、应用详情、图标和带版本号的 ZIP，更新时最后上传 `index.json`。该专用 Release 使用 `--latest=false`。
5. 等待三个作业成功后，在支持该来源的桌面系统添加仓库地址并核对指纹，或刷新现有来源确认更新。

```text
https://github.com/xyzphp/codexMeter
```

安装时从 `releases/download/desk-store-source/` 读取签名数据和安装包。支持该来源的桌面系统已适配这个地址及附件路径，可以独立于 Pages 完成安装和更新。已有来源保留原标识与公钥。当前发布脚本在专用 Release 尚未存在时，使用原 Pages 数据引导历史目录读取，维护工作流时需要保留这一首次迁移前提。

仅修改服务代码或文档时，路径过滤可能跳过扩展包发布。需要重新发布目录时，可手动运行 `Publish App Source`。签名失败时核对受保护环境的密钥与 `store.config.json` 中的公钥是否成对。出现版本内容冲突时，检查扩展包版本是否递增，以及历史迁移与安装包是否保持原内容。

## 创建发布版本

在 GitHub 仓库的 **Actions** 页面运行 `Release` 工作流，并填写版本号，例如 `v1.0.2`。版本号必须符合 `vMAJOR.MINOR.PATCH` 格式。

工作流会按以下顺序执行：

1. 从 `main` 分支更新 `docker-compose.yml` 为本次版本号；
2. 自动提交并推送更新到 `main`；
3. 基于更新后的提交创建版本标签；
4. 执行测试、跨平台构建并创建 GitHub Release；
5. 构建并发布 GHCR Docker 镜像。

创建 Release 时会自动读取上一个版本标签，生成简洁的版本摘要、版本对比链接、提交数量和文件变更统计，不展开逐条提交记录。

跨平台二进制与 Docker 镜像都会在构建时注入发布版本、完整 Git 提交和 UTC 构建时间。运行后可从页面顶部、`GET /healthz` 或 `X-Codex-Meter-*` 响应头核对实际部署版本；重新发布已有镜像时也会保留所选版本标签并写入本次构建时间。

## Release 变更说明

例如发布 `v1.0.4` 时，工作流会以 `v1.0.3..v1.0.4` 作为比较范围，并在 Release 正文中包含：

- `v1.0.3` 到 `v1.0.4` 的 GitHub 对比链接；
- 非合并提交数量和文件变更统计；
- 按提交前缀汇总的功能改进、问题修复、文档/测试/构建数量；
- “仅展示摘要”的说明，避免 Release 页面被大量提交记录占满。

因此新增功能或修复问题时，建议使用规范的提交前缀，例如 `feat:`、`fix:`、`docs:`、`build:` 和 `chore:`，发布摘要会据此自动汇总。已有版本的说明也可以在 GitHub Release 页面手动补充或调整。

## 流程内容

发布工作流包含以下阶段：

1. 更新并提交本次版本对应的 `docker-compose.yml`。
2. 使用 Go `1.22.x` 环境执行 `go test ./...`。
3. 执行 `go vet ./...` 进行静态检查。
4. 构建以下平台的无 CGO 可执行文件：
   - Windows amd64
   - Linux amd64
   - Linux arm64
5. 将各平台文件打包为 ZIP 或 tar.gz。
6. 构建 `codex-meter:ci` Docker 镜像，验证 Dockerfile 和容器构建流程。
7. 创建 GitHub Release 并上传全部构建包。
8. Release 创建成功后，构建并推送 `linux/amd64`、`linux/arm64` 多架构镜像到 `ghcr.io/xyzphp/codexmeter`，同时生成版本标签和 `latest` 标签。

如果需要修复或重新发布已有版本的镜像，可在 Actions 页面运行 `Publish Docker image` 工作流并填写已有版本标签。该流程只重新构建并推送 Docker 镜像，不会创建新的 Release。

## 发布包内容

每个平台的压缩包包含：

- 对应平台的 `codex-meter` 可执行文件；
- `config.example.json`；
- `openapi.yaml`；
- `README.md`；
- 与本次版本对应的 `docker-compose.yml`；
- `docker-compose.local.yml`；
- `docs/` 中文文档目录和效果演示素材，其中包含 Docker 运行说明。

HTML 页面通过 Go 的 `//go:embed` 嵌入可执行文件，因此发布包不需要额外携带 `web/` 目录。运行时配置不会进入发布包；Docker 部署会在后端首次启动时自动创建宿主机 `config/config.json`，该目录不应提交到 Git 仓库。

## 发布前检查

发布标签前建议在本地执行：

```bash
go test ./...
go vet ./...
docker build --pull --tag codex-meter:ci .
git diff --check
```

确认配置、OAuth 凭证和真实 `config.json` 没有被加入提交后，在 Actions 页面输入版本号启动发布。发布完成后可以拉取镜像：

```bash
docker pull ghcr.io/xyzphp/codexmeter:v1.0.2
```
