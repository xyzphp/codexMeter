# ChatGPT & Codex 使用额度面板

这是一个使用 Go 编写的模块化单体服务，内嵌 HTML 前端页面，使用 SQLite 保存额度采样，适用于 LX04 Android WebView 额度面板。

默认显示 ChatGPT 的只读额度和统计数据。

数据查询不会提交模型提示词，也不会发起模型探测请求，因此额度查询不会通过发送对话请求来获取数据。

## GitHub 单应用源

在桌面系统的「应用管理 → 管理 → 商店源」添加 `https://github.com/xyzphp/codexMeter`，核对下面的 Ed25519 公钥指纹：

```text
9f2f 03ca 6c71 e4b8 6de8 7517 64a5 730c 90a9 9711 185d d899 9669 4c14 8786 1eb9
```

首次安装可以选择「添加并安装」。以前从综合商店安装过「GPT 监控」的用户，添加来源后在新来源的应用详情里选择「更换来源并安装」，确认原服务地址及配置后完成更新。应用标识仍为 `chatgpt-monitor`，已有安装可直接更换来源。

单应用源发布的是桌面扩展包。额度数据仍由自行部署的 codexMeter 服务提供，连接凭据在安装时填写。扩展包在 [`apps/chatgpt-monitor`](apps/chatgpt-monitor) 维护，安装包有变动时递增 `package/manifest.json` 的版本。推送到 `main` 后，`Publish App Source` 工作流将签名目录和安装包发布到专用的 [`desk-store-source` Release](https://github.com/xyzphp/codexMeter/releases/tag/desk-store-source)。支持该来源的新版本桌面系统从 Release 安装和检查更新。GitHub 的 `store-publish` 环境保存签名私钥，仅允许 `main` 使用。

工作流在扩展包目录、来源配置或发布工作流发生变更时自动触发，也可手动运行。发布步骤、路径过滤和失败排查见[单应用源发布流程](docs/github-actions.md#gpt-监控单应用源发布)。

## 效果演示

### 设备实机效果

![LX04 设备实机效果](docs/media/codex-meter-device.png)

### 操作演示动画

![操作演示动画](docs/media/codex-meter-demo.gif)

## 项目关系与协同使用

本项目需要配合 [xyzAiMeter](https://github.com/xyzphp/xyzAiMeter) 使用，才能在 LX04 Android 设备上达到完整的额度监控效果。

- [codexMeter](https://github.com/xyzphp/codexMeter)：Go 后端和 Web 监控页面，负责请求 ChatGPT/Codex 相关接口、整理额度与使用统计，并提供可访问的页面地址。
- [xyzAiMeter](https://github.com/xyzphp/xyzAiMeter)：Android WebView 壳应用，负责在 LX04 设备上加载 codexMeter 页面，并提供 URL、Basic Auth 等配置入口。

两个项目的配合顺序如下：

1. 先部署并启动 `codexMeter`，获得可访问的页面地址。
2. 如果服务启用了 Basic Auth，在 `xyzAiMeter` 设置页填写对应用户名和密码。
3. 安装并启动 `xyzAiMeter`，填写 `codexMeter` 页面 URL。
4. Android WebView 加载页面，在设备上显示额度、统计和预测信息。

![codexMeter 与 xyzAiMeter 项目关系图](docs/media/project-relationship.svg)

### 项目架构与交互逻辑

下图展示 Android WebView、codexMeter 后端、认证与缓存层，以及 ChatGPT Wham 和公共预测接口之间的请求与返回关系：

![codexMeter 项目架构与交互逻辑](docs/media/project-architecture.svg)

## 主要功能

- 监控最多 32 个 ChatGPT OAuth 账号的额度、Token 使用量和重置时间；每个账号拥有独立缓存与历史
- 在浏览器或 LX04 页面切换展示账号，并在设置页新增账号、更新凭证、改名或删除
- 显示 5 小时和本周剩余额度，以及对应的重置时间
- 可选号池聚合视图，按所选账号等权汇总剩余 / 已用额度；单账号视图和旧接口保持不变
- 浏览器端使用分析中的每日 Token 日历固定显示最近 365 个完整日期；日期范围支持 7 / 30 / 60 / 90 天快捷查询和自定义范围，且只影响额度使用、总对话轮次和总计使用量，点击日历日期可查看当天 Token 数、模型占比和对话轮次
- LX04 设备页保留紧凑的最近 7 个完整日期统计，并显示 Token、对话轮次和模型使用情况
- 对接公开的 Codex Reset 预测接口
- 支持自动刷新、额度区间提示音、HTTP Basic Auth、API Key，以及每个账号独立的代理（支持用户名和密码认证）
- LX04 设备页面和浏览器工作台均内嵌到 Go 二进制文件中，并按 User-Agent 自动分流
- 使用 SQLite `quota_history` 表保留完整定时采样，周额度按自身使用值去重后返回最近最多 48 个点

多账号配置与接口使用见 [多账号监控说明](docs/multi-account.md)。已有单账号 `openai` 配置会自动作为 `default` 账号读取，保存后使用新的多账号结构。

## 运行

复制配置模板：

```bash
cp config.example.json config.json
```

在 `accounts[].openai` 中填写 OAuth Access Token 和 ChatGPT Account ID 后，启动服务：

```bash
go run .
```

当前部署页面地址：

```text
额度页面：http://127.0.0.1:8123/
配置页面：http://127.0.0.1:8123/settings
```

默认只监听本机地址。启用管理密钥或 Basic Auth 后，请按照[配置接入文档](docs/openai-config.md)完成配置。

### Docker 运行

Docker 构建、Compose 启停、配置挂载和反向代理说明见 [Docker 运行文档](docs/docker.md)。快速启动：

```bash
docker compose pull
```

```bash
docker compose up -d
```

首次启动不需要手动创建配置文件。Compose 会自动创建宿主机 `config/` 目录，后端启动时立即生成不含凭证的 `config/config.json`；访问首页后进入后台配置页面，依次保存网络与账号凭证即可。

默认访问端口为 `8123`。创建新发布版本时，GitHub Actions 会先将 Compose 文件更新为对应版本号，再执行构建和发布；手动使用时也可以拉取 `ghcr.io/xyzphp/codexmeter:latest`。配置目录通过卷挂载到容器中，设置页面保存的配置会保留在宿主机的 `config/config.json`。

`docker-compose.yml` 用于部署已发布的 GHCR 镜像；`docker-compose.local.yml` 用于从当前源码构建和启动本地镜像。

### 本地源码构建

如果需要使用当前目录的源码构建镜像，请使用本地 Compose 文件：

```bash
docker compose -f docker-compose.local.yml up -d --build
```

查看本地容器日志：

```bash
docker compose -f docker-compose.local.yml logs -f
```

停止本地容器：

```bash
docker compose -f docker-compose.local.yml down
```

本地构建使用 `Dockerfile` 生成 `codex-meter:local` 镜像，不会推送到 GHCR；部署已发布版本时，请使用上面的 `docker-compose.yml`。

额度采样数据库、JSONL 迁移和 Go 文件职责划分见 [存储与工程结构文档](docs/storage.md)。

所有页面顶部都会显示当前版本和短 Git 提交；完整构建标识也可以通过 `GET /healthz` 或 `X-Codex-Meter-*` 响应头核对。本地注入版本、提交和构建时间的 PowerShell 示例见 [Docker 运行文档](docs/docker.md)。

## 前端与 UI 文档

前端页面结构、Go 内嵌构建方式、Android WebView 设置和 UI 适配验收规范见 [docs/frontend-ui.md](docs/frontend-ui.md)。

## 发布文档

GitHub Actions 自动发布、触发方式、构建平台和发布包内容见 [docs/github-actions.md](docs/github-actions.md)。

## 配置文档

配置文件、环境变量、认证、代理和 OpenAI/ChatGPT 凭证的完整说明见 [OpenAI 配置接入说明](docs/openai-config.md)。

## 接口文档

接口路径、OpenAPI 3.0 定义、认证、反向代理、调用示例和错误处理见：

- [openapi.yaml](openapi.yaml)：可导入 Swagger UI、Postman、Apifox；
- [docs/openapi.md](docs/openapi.md)：中文接口接入和部署说明。

旧应用 API 默认固定读取主账号（优先 `id=default`）；浏览器和 LX04 的账号切换只改变页面展示。旧客户端无需新增参数，原响应格式、认证与缓存行为保持兼容。
