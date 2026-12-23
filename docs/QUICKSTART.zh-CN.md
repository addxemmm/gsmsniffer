# 快速开始

[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

## 先扫频点再扫描 IMSI、SMS

1. 打开默认的“扫描工作台”，选择 GSM900 或 DCS1800，确认屏蔽条件后开始频点扫描。
2. 扫描结果实时显示在同一页，可按扫描批次筛选。扫描完成或点击“停止任务”后，频点行的 IMSI / SMS 按钮才可选择。
3. 点击频点行的 IMSI 或 SMS，自动带入频段、频率和来源扫描任务；这些参数不再手动填写。
4. 设置时长，重新确认屏蔽条件，显式开始采集。所选频点的结果和停止按钮仍在工作台内；可在“观测数据”查看完整历史。
5. 一次只运行一个任务。完成/停止 IMSI 后，可从同一频点选择 SMS，反之亦然；不自动启动下一任务。

无频点不允许采集。先扫描，再选择一个可选结果。后端校验 `scan_job_id`、频段、频率和当前运行时来源；伪造/手动输入、已清空、失败扫描或不可用的历史选择都会被拒绝。运行中的扫描结果可见但不可选，直到完成或被取消。无关联的旧版观察仍可读取，但复用前需要重新扫描。频点目录按扫描/信道去重，并受保留观察数限制。

无频点时不允许进入采集；清空观测会使已选频点失效。旧版本没有扫描来源关联的频点需重新扫描。DEMO 始终是合成数据，不代表真实接收；IMSI 保持脱敏，SMS 仅保留事件、不保存正文。硬件模式与屏蔽条件不会因为点击频点而自动改变。


1. 阅读根 README 中的使用限制。首次运行使用 `demo`；不需要映射 RF 设备。首次使用 demo，不映射硬件。
2. 选择鉴权方式：对于受信任的隔离局域网，将 `GSMSNIFFER_TOKEN` 设为空（包括任何 Compose 环境文件）且不配置令牌文件。控制台随后自动连接。若需要求登录，按 [部署指南](DEPLOY.zh-CN.md#2-可选鉴权) 中的可选文件密钥覆盖操作。免登录时所有能访问管理端口的人均可管理任务及数据；请限制来源。
3. 对于无令牌部署，在仓库根目录运行 `docker compose -f deploy/docker/compose.yml up -d --build`。`.env` 可选；若使用则显式传入 `--env-file .env`。
4. 检查 `docker compose -f deploy/docker/compose.yml ps` 与两个探针：`curl --fail http://127.0.0.1:18083/healthz` 与 `curl --fail http://127.0.0.1:8083/healthz`。绿色健康检查证明 HTTP 存活，而非射频就绪。健康检查只证明 HTTP 服务存活。
5. 打开 `http://127.0.0.1:18083` 并允许自动连接（或在配置鉴权时输入令牌）；仅 API 后端为 `http://127.0.0.1:8083/api/v1`。前端 18083 与后端 8083 默认同时启用，前端仍调用同源 API。创建 demo 任务前先查询能力/状态。状态必须明确显示 `demo`。模拟数据不可作为现场测量结果。
6. 使用 `docker compose -f deploy/docker/compose.yml down` 结束。除非确实要删除数据，否则不要加 `-v`。停止服务默认保留数据卷。

使用唯一预构建镜像：

```bash
export GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1
docker compose -f deploy/docker/compose.yml pull
docker compose -f deploy/docker/compose.yml up -d --no-build
```

镜像包含 gr-gsm/tshark，但默认使用 demo 且无 USB 映射。Compose 使用 `restart: "no"`；在此启动不会启用开机自启。一个标签同时服务两种模式；硬件集成需要 [DEPLOY](DEPLOY.zh-CN.md) 中单独审阅的覆盖文件。

同一 2.1 镜像包含完整依赖，默认仅 demo；不需要额外镜像标签。服务不开机自启，镜像存在不代表真实射频验收完成。

受信任局域网 HTTP 且无域名或证书时，按 [部署指南](DEPLOY.zh-CN.md#受信任局域网-http)：在现有部署环境文件中显式设置 `GSMSNIFFER_BIND=0.0.0.0` 与 `GSMSNIFFER_API_BIND=0.0.0.0`，然后重建同一个 Compose 项目。访问 `http://HOST:18083`，其中 `HOST` 替换为服务器的 RFC1918 私有 IPv4 地址。HTTP 明文传输 Token 与数据，仅限可信局域网并限制来源，禁止公网端口转发；默认 Compose 仍绑定 loopback。

本地开发使用 Go 1.26、`go test ./...` 与 `go run ./cmd/server`，可配合可读令牌文件，并设置 `GSMSNIFFER_ADDR=127.0.0.1:18083` 与 `GSMSNIFFER_API_ADDR=127.0.0.1:8083` 使本地监听仅限回环。本地开发建议两个 ADDR 都指定 loopback；应用默认分别为 `:18083` 和 `:8083`。Windows PowerShell 使用 `$env:GSMSNIFFER_TOKEN_FILE='C:\absolute\path\api_token'`。
