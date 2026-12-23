# GSM-SNIFFER 2.1 · Go 实验室控制台

[English](README.md) | [简体中文](README.zh-CN.md)

用于屏蔽环境下的 GSM 实验的 Go 标准库管理后端，内嵌中英双语控制台和版本化
REST API。默认 `demo` 模式仅生成合成观察、不访问射频硬件；`shielded` 模式需
显式选择，并通过 `gr-gsm` / `tshark` 操作自有测试设备。身份永久脱敏，短信观察
仅保留事件（不保存或导出正文）。

> **安全与使用范围：** 仅限自有测试 SIM 与终端，在有效屏蔽室或屏蔽箱内使用。
> 不得接入或采集公众移动网络及第三方通信。执行任何射频任务前须确认物理屏蔽、
> 设备归属与现场条件。

**当前版本：** `2.1` · 唯一 Docker Hub 标签 `addxemmm/gsmsniffer:2.1`（包含
gr-gsm/tshark 的完整镜像）· 前端与同源 API `18083` · 仅 API 后端 `8083` ·
`restart: "no"`，不开机自启，不自动创建任务。

## 目录

- [主要特性](#主要特性)
- [架构](#架构)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [配置](#配置)
- [模式与数据来源](#模式与数据来源)
- [控制台与工作流](#控制台与工作流)
- [API 概览](#api-概览)
- [数据与保留](#数据与保留)
- [鉴权与网络暴露](#鉴权与网络暴露)
- [部署覆盖](#部署覆盖)
- [测试与验收](#测试与验收)
- [故障排查](#故障排查)
- [文档索引](#文档索引)
- [发布与许可](#发布与许可)

## 主要特性

- **先扫描后采集流程。** 先扫描频点，从返回的信道行中选择，再显式在该信道上
  启动 IMSI 或 SMS 采集。运行中的扫描可见但不可选；已清空、失败或无来源关联的
  旧频点不能授权启动采集。
- **有界的单任务执行。** 同时只运行一个任务；时长受
  `GSMSNIFFER_MAX_DURATION_SECONDS` 限制（默认 `300`，最大 `3600`）。取消只
  停止任务自己的进程组。启动时不创建任务。
- **结构化的隐私保护。** IMSI/身份永久脱敏；短信观察只包含脱敏事件，绝不包含
  消息正文。没有解脱敏或原始导出接口。
- **随记录保留的来源。** 每条观察都带有 `source=demo|shielded|unknown`，与
  当前模式无关，因此历史 demo 数据不会被误认为实验室接收结果。
- **两个监听器，一个管理器。** Web 控制台与同源 `/api/v1` 使用 `18083`；仅
  API 后端使用 `8083`（不提供 HTML）。两者默认均启用，共用鉴权，宿主默认只绑定
  回环地址。
- **可选 Bearer 鉴权。** 未配置令牌时允许匿名访问并自动连接控制台；配置有效
  令牌（至少 32 个非空白字符）时要求登录；配置格式错误的凭据会导致启动失败。
- **加固的容器。** 默认 Compose 使用非 root UID `10001`、只读根文件系统、
  无能力、无特权模式、无宿主网络与 USB 映射；`restart: "no"`。
- **单一完整镜像。** `addxemmm/gsmsniffer:2.1` 包含 gr-gsm/tshark；demo 与
  shielded 模式使用同一镜像，由部署覆盖文件选择。
- **干净的发布流程。** 仅通过白名单导出项目自有的 Go 代码、内嵌资源与文档；
  历史日志、抓包、镜像、PDF 与 Git 历史均不包含在内。

## 架构

```text
Browser (embedded console)            Postman / API client
        │ :18083  UI + same-origin /api/v1      │ :8083 API-only
        └──────────────────┬─────────────────────┘
                           ▼
┌───────────────── container gsmsniffer (Go 1.26 stdlib) ─────────────────┐
│ auth (optional token/file) → /api/v1 → lab Manager (one task, bounds)   │
│   demo: synthetic observations        shielded: opt-in RF adapter       │
│   observations/jobs state in /var/lib/gsmsniffer/state.json (atomic)    │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼ (shielded only)
              grgsm_scanner · grgsm_livemon_headless · tshark
                                    │
                owned SDR device (BlackSDR/USRP B210, USB3)
```

Go 进程从不向采集流水线请求短信正文（`tshark` 过滤器仅请求帧时间和 IMSI 模式
下的 IMSI）。外部工具与固件保留各自的许可与安全义务。

## 环境要求

| 组件 | 要求 |
|---|---|
| 服务器 | 带 Docker Engine + Compose v2 的 Linux 主机（`linux/amd64` 镜像） |
| 端口 | 宿主 `18083` 与 `8083` 空闲（两者默认仅回环） |
| 演示 | 无需 SDR、无需 USB 映射、无需硬件访问 |
| 屏蔽模式 | 自有 SDR（例如通过 UHD 4.1 固件验证的 BlackSDR/USRP B210）+ 经审阅的显式 USB/覆盖配置 |
| 数据 | 挂载在 `/var/lib/gsmsniffer` 的持久卷 |
| 开发 | Go 1.26；脚本测试可选使用 Python 3 与 Node |

## 快速开始

可信本地部署无需令牌。所有涉及 Docker 或射频的命令都在 Linux 服务器上执行；
切勿提交 `.env`、令牌、固件或私有数据。

### 1. 启动默认 demo

```bash
export GSMSNIFFER_TOKEN=''          # 同时覆盖 Compose .env 中的任何令牌
unset GSMSNIFFER_TOKEN_FILE
docker compose -f deploy/docker/compose.yml up -d --build
docker compose -f deploy/docker/compose.yml ps

curl --fail http://127.0.0.1:18083/healthz; echo
curl --fail http://127.0.0.1:8083/healthz; echo
curl --fail http://127.0.0.1:18083/api/v1/auth; echo   # {"data":{"required":false}}
```

打开 `http://127.0.0.1:18083`。匿名模式下控制台自动连接，不显示登录表单。
`:8083` 后端仅提供 API 与健康检查端点 — `/` 返回 `404`。默认 Compose 使用
`restart: "no"` 与持久 `app_data` 卷，不创建任何任务。

预构建镜像：

```bash
export GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1
docker compose -f deploy/docker/compose.yml pull
docker compose -f deploy/docker/compose.yml up -d --no-build
```

### 2. 执行先扫描后采集流程

1. 打开 **扫描工作台**，选择 `GSM900` 或 `DCS1800`，设置有时长上限的时长，
   确认屏蔽声明并开始扫描。
2. 在结果表中查看实时频点；如有需要，按扫描批次筛选。
3. 扫描完成（或停止）后，在可选行上选择 **IMSI** 或 **SMS**。频段、频率与
   来源 `scan_job_id` 会从该行自动填入并设为只读。
4. 设置采集时长，再次确认屏蔽，并显式开始。所选信道的结果显示在同一页面；
   停止按钮保留在工作台中。
5. 同时只能运行一个任务。IMSI 完成或停止后，可从同一信道选择 SMS（或反之）；
   不会自动启动任何任务。

没有频点就不能采集。运行中的扫描可见但 `selectable:false`；已清空、失败、
伪造、手动输入或旧版无关联的结果会被后端拒绝。

### 3. 可选鉴权

如需强制登录，生成随机令牌（至少 32 个非空白字符）并使用令牌文件覆盖文件；
每次重建或升级时都保留 `-f deploy/docker/compose.auth.yml`：

```bash
mkdir -p secrets && chmod 700 secrets
umask 077 && openssl rand -hex 32 > secrets/api_token
sudo chown 10001:10001 secrets/api_token && sudo chmod 0400 secrets/api_token
export GSMSNIFFER_TOKEN_PATH="$(pwd)/secrets/api_token"
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build
curl --fail http://127.0.0.1:18083/api/v1/auth; echo   # {"data":{"required":true}}
```

在控制台输入令牌以连接；API 客户端发送 `Authorization: Bearer TOKEN`。
配置了不存在、不可读或空的令牌文件，或者非空但无效的令牌，都会导致启动失败，
而不会降级为匿名访问。详细命令与边界见
[docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md) 与
[docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

### 4. 本地开发

```bash
# Go 1.26；不需要 Node 构建步骤。
export GSMSNIFFER_ADDR=127.0.0.1:18083
export GSMSNIFFER_API_ADDR=127.0.0.1:8083
go test ./...
go run ./cmd/server
```

停止并移除部署但保留数据：
`docker compose -f deploy/docker/compose.yml down`（除非确实要删除数据，否则
不要加 `-v`）。

## 配置

关键部署变量（包含默认值与校验的完整参考：
[docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)）：

| 变量 | 默认 | 含义 |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | 容器内前端与同源 API 地址（`GSMSNIFFER_BIND` 设置宿主绑定，默认 `127.0.0.1`） |
| `GSMSNIFFER_API_ADDR` | `:8083` | 容器内仅 API 地址（`GSMSNIFFER_API_BIND` 为宿主绑定） |
| `GSMSNIFFER_PORT` / `GSMSNIFFER_API_PORT` | `18083` / `8083` | 宿主端口；两者必须不同 |
| `GSMSNIFFER_MODE` | `demo` | `demo` 合成数据，或显式 `shielded` |
| `GSMSNIFFER_TOKEN` | 空 | 可选内联 Bearer 令牌（至少 32 个非空白字符）；空 = 匿名 |
| `GSMSNIFFER_TOKEN_FILE` | 空 | 可选令牌文件；优先级更高；通过 `compose.auth.yml` 加载 |
| `GSMSNIFFER_DATA_DIR` | `/var/lib/gsmsniffer` | 持久状态目录 |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | 任务时长上限，`1..3600` |
| `GSMSNIFFER_DEVICE_ARGS` | 空 | 屏蔽模式接收器参数，例如 `uhd,type=b200,serial=SERIAL` |
| `GSMSNIFFER_RX_GAIN` | `24` | 接收增益 `0..76` dB |
| `GSMSNIFFER_PPM` | `0` | 整数频偏校正 `-200..200` |
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | 镜像引用 |
| `GSMSNIFFER_USB_BUS_PATH`, `GSMSNIFFER_UHD_IMAGES_PATH` | BlackSDR 覆盖文件必需 | USB 总线目录与已验证的只读固件目录 |

## 模式与数据来源

| 模式 | 行为 | 硬件 |
|---|---|---|
| `demo`（默认） | 返回明确的合成观察；每条记录都有 `source=demo`。界面显示 DEMO 横幅；不执行射频检查。 | 无需硬件；无 USB 映射 |
| `shielded`（显式启用） | 扫描时运行 `grgsm_scanner`，采集时运行 `grgsm_livemon_headless` + `tshark`；允许真实的空结果并如实返回为空。 | 仅限经审阅部署的自有屏蔽设备；依赖存在不等于硬件验证 |

`GET /api/v1/capabilities` 报告已安装的二进制与 `rf_validated:false`。
管理器最多保留 **100 个任务** 与 **1,000 条观察**；重启后此前运行中的任务会
标记为失败，且绝不会自动重启。`source=unknown` 记录属于旧版/未验证来源，不是
当前射频证明。

## 控制台与工作流

| 面板 | 内容 |
|---|---|
| 概览 | 运行模式、活动任务、运行时长、版本、带活动任务停止控件的序列化任务历史 |
| 扫描工作台 | 第 1 步频段 + 时长 + 屏蔽确认扫描；第 2 步实时频点结果，含频段/频率/ARFCN/小区/LAC/MCC/MNC/功率、扫描批次筛选与 IMSI/SMS 选择；第 3 步只读采集参数、模式、时长、确认、结果与停止按钮 |
| 观测数据 | 按类型（`frequencies`、`imsi`、`sms`）分页的观察，含 `source` 列；经确认后清空全部观察 |
| API 帮助 | 端点摘要与响应包络说明 |

页头控件：语言（中文/EN）、主题、连接状态、令牌输入、连接/断开与手动刷新。
页面可见时每 5 秒轮询，隐藏时中止，请求超时 15 秒，且绝不触发写操作。

完整操作说明、观察解读与清理：
[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)。

## API 概览

基础 URL：`http://HOST:18083/api/v1`（控制台同源）与
`http://HOST:8083/api/v1`（仅 API 后端）。每个监听器上的健康探针为 `/healthz`
与 `/readyz`。标准包络：

```json
{"code":"ok","message":"ok","data":{},"request_id":"..."}
```

以 HTTP 状态作为主要成功信号；`code` 是诸如 `ok` 或错误标识符的字符串。
启用鉴权时，所有管理路由（包括 OpenAPI）都要求
`Authorization: Bearer TOKEN`；只有 `/healthz`、`/readyz` 与
`GET /api/v1/auth` 是公开的。

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/api/v1/auth` | 公开鉴权模式：`data.required` |
| GET | `/api/v1/status` | 模式、版本、修订、运行时长、活动任务 |
| GET | `/api/v1/capabilities` | 频段、类型、限制、二进制是否存在、`rf_validated:false` |
| GET/POST | `/api/v1/jobs` | 最近 100 个任务；创建一个有界任务 |
| GET/DELETE | `/api/v1/jobs/{id}` | 任务详情；取消/停止活动任务 |
| GET | `/api/v1/frequencies` | 可选扫描结果目录（无查询参数） |
| GET/DELETE | `/api/v1/observations` | 分页的脱敏观察（`kind`、`limit` 1–500、`offset`）；清空全部 |
| GET | `/api/v1/openapi.json` | OpenAPI 3.0 schema |

示例（启用鉴权时加上 `-H "Authorization: Bearer $TOKEN"`）：

```bash
API=http://127.0.0.1:8083/api/v1

# 1. 扫描一个频段
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'

# 2. 查看可选频点结果
curl --fail "$API/frequencies" | jq .

# 3. 在可选行上采集（使用其 scan_job_id/band/frequency_mhz）
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex scan job id>","duration_seconds":60,"shielded_ack":true}'

# 4. 查看观察与任务
curl --fail "$API/observations?kind=imsi&limit=100&offset=0" | jq .
curl --fail "$API/jobs" | jq .
```

扫描请求省略 `mode`、`frequency_mhz` 与 `scan_job_id`。采集要求
`mode=imsi|sms`，来自可选行（已完成或已取消扫描、相同运行来源）的
`scan_job_id`/`band`/`frequency_mhz`，限制范围内的 `duration_seconds`，以及
`shielded_ack:true`。频率必须位于 GSM900 925.2–959.8 MHz 或 DCS1800
1805.2–1879.8 MHz，步进 0.2 MHz。存在活动任务时返回 `409`；校验错误返回
`400` 及包络。响应均已脱敏：身份被遮蔽，短信 `text` 仅脱敏为事件。

完整契约：[docs/API.zh-CN.md](docs/API.zh-CN.md)、[docs/api/openapi.json](docs/api/openapi.json)
与 [postman/README.zh-CN.md](postman/README.zh-CN.md)。

## 数据与保留

| 项目 | 行为 |
|---|---|
| 状态文件 | `${GSMSNIFFER_DATA_DIR}/state.json`，通过临时文件 + 重命名写入；大小有界；加载时拒绝格式错误或超大状态 |
| 任务 | 最新 **100** 个；重启后此前运行中的任务变为失败，绝不重启 |
| 观察 | 最新 **1,000** 条；目录在保留的观察内按扫描/信道去重；清空观察会使已选频点失效 |
| 身份 | 永久脱敏；没有原始/解脱敏接口或导出 |
| 短信 | 仅事件元数据；不请求/保存/导出消息正文 |
| 保留 | 不提供数据库事务或灾难恢复；停止任务/服务后私下备份 |
| 清理 | 先停止任务；`DELETE /api/v1/observations` 清空观察；移除数据卷是单独的显式操作 |

## 鉴权与网络暴露

- **匿名模式：** `GSMSNIFFER_TOKEN_FILE` 未设置，且 `GSMSNIFFER_TOKEN` 未设置
  或为空。控制台自动连接；任何能访问任一端口客户端都可读取/删除观察并创建/
  取消任务。仅限可信、受限的局域网使用。
- **令牌来源优先级：** 配置的令牌文件优先于环境令牌。配置了不存在、不可读或
  空的文件，或者非空但无效的令牌，都会导致启动失败。如需显式关闭鉴权，移除
  `compose.auth.yml`，取消设置或清空环境令牌，并在保留数据卷的前提下重建。
- **网络绑定：** 默认 Compose 将两个端口发布到宿主回环 `127.0.0.1`。可信
  局域网使用时，显式设置 `GSMSNIFFER_BIND=0.0.0.0` 与
  `GSMSNIFFER_API_BIND=0.0.0.0`；控制台仅允许在回环、RFC1918 私有 IPv4
  字面量或 HTTPS 上通过 HTTP 提交令牌。HTTP 明文传输令牌与数据 — 切勿将这些
  端口转发到 Internet。远程访问优先使用 SSH 隧道或 TLS 代理。
- **脱敏：** 遮蔽与短信仅事件的设计不是可选模式。

参见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md) 与 [docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

## 部署覆盖

| 文件 | 用途 |
|---|---|
| `deploy/docker/compose.yml` | 基础：默认 demo、回环端口、非 root、只读根、无 USB、`restart: "no"` |
| `deploy/docker/compose.auth.yml` | 可选文件密钥令牌挂载（`GSMSNIFFER_TOKEN_PATH`） |
| `deploy/docker/compose.shielded.yml` | 显式 rootful Linux 模板：`user 0:0`、`NET_RAW`、USB 总线暴露、独立 `shielded_data` 卷；与 `compose.yml` 一起使用 |
| `deploy/docker/compose.blacksdr.yml` | 经审阅的 BlackSDR/B210 USB 集成：`shielded` 模式、显式 `GSMSNIFFER_DEVICE_ARGS`、选定 USB 总线绑定、只读已验证 UHD 固件绑定、`shielded_data` 卷；与 `compose.yml` 一起使用，不要与 `compose.shielded.yml` 一起使用 |
| `deploy/docker/compose.api.yml` | 兼容空操作覆盖（基础已启用 API 监听器） |

物理射频操作与固件兼容性必须单独审阅和验收；部署这些文件不证明屏蔽有效、
硬件可用或能够接收。参见 [docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

## 测试与验收

```bash
go vet ./...
go test ./...
go test -race ./...
go build ./cmd/server
python scripts/test_release_export.py
python scripts/release_export.py --check-only

# 容器冒烟（两个监听器，不触碰射频）。启用鉴权时设置 AUTH_REQUIRED=true 与 TOKEN：
AUTH_REQUIRED=false bash scripts/smoke.sh
```

`scripts/smoke.sh` 验证两个健康端点、仅 API 的 `/` 404 行为、鉴权门控与
包络/请求 ID 检查；它不启动任务也不触碰射频。UI 测试
（`scripts/test_web_*.js`）与 Go 测试覆盖工作流、鉴权与脱敏，无需射频硬件。
物理射频验收是单独的、有时长上限的实验室流程，这些命令不声称完成验收。

## 故障排查

| 现象 | 可能原因 |
|---|---|
| API/控制台返回 `401` | 需要令牌：发送 Bearer 令牌 / 在控制台输入令牌；验证 `/api/v1/auth` |
| 启动后立即退出 | 配置的令牌/文件无效（少于 32 字符、缺失/不可读/为空）、模式或时长无效，或端口绑定失败 |
| `8083` 没有页面（`404 /`） | 预期行为：仅 API 监听器；控制台使用 `:18083` |
| 控制台已加载但显示未连接 | 需要令牌或令牌错误；输入令牌并连接；检查服务器日志 |
| `POST /jobs` 返回 `409` | 另一个任务正在运行；先等待或取消 |
| 采集被拒绝 / `scan_job_id` 错误 | 所选频点不可选、运行模式不同、扫描已清空/失败，或为旧记录；重新扫描并选择 |
| 扫描返回空结果 | 该时段未解码到控制信道（屏蔽实验室中的正常可能）；不是失败证明，也不是伪造数据的许可 |
| `shielded` 显示依赖错误 | 镜像缺少二进制或运行时损坏；检查能力与日志 |
| 健康检查失败 | 运行 `gsmsniffer healthcheck`，检查监听器/端口；健康仅表示存活 |
| `down -v` 后数据丢失 | 数据卷已被删除；除非确实要删除，否则绝不使用 `-v`；从私下备份恢复 |

完整指南：[docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md)。

## 文档索引

| 文档 | 内容 |
|---|---|
| [docs/QUICKSTART.zh-CN.md](docs/QUICKSTART.zh-CN.md) | 最短 demo 与鉴权流程 |
| [docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md) | 控制台、先扫描后采集流程、API 示例、观察解读、清理 |
| [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md) | 环境变量、令牌规则、限制、Compose 覆盖 |
| [docs/ARCHITECTURE.zh-CN.md](docs/ARCHITECTURE.zh-CN.md) | 组件、任务流、来源、保留与信任边界 |
| [docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md) | 现象矩阵、日志、安全恢复、FAQ |
| [docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md) | 安全默认值、鉴权、局域网 HTTP、BlackSDR/shielded 集成、升级与回滚 |
| [docs/API.zh-CN.md](docs/API.zh-CN.md) · [OpenAPI](docs/api/openapi.json) · [Postman](postman/README.zh-CN.md) | API 契约、schema 与集合用法 |
| [docs/WEB_UI.zh-CN.md](docs/WEB_UI.zh-CN.md) | 控制台工作流与局域网/传输规则 |
| [docs/TESTING.zh-CN.md](docs/TESTING.zh-CN.md) | 自动化、UI、容器与物理验收范围 |
| [docs/MIGRATION.zh-CN.md](docs/MIGRATION.zh-CN.md) | 破坏性 2.x 迁移与干净源码策略 |
| [docs/RELEASING.zh-CN.md](docs/RELEASING.zh-CN.md) · [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md) | 发布流程与变更历史 |
| [docs/releases/2.1.md](docs/releases/2.1.md) · [2.0.0](docs/releases/2.0.0.md) | 带日期的验收记录（历史证据） |
| [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) · [SECURITY.zh-CN.md](SECURITY.zh-CN.md) · [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 贡献、安全、来源与第三方条款 |
| [docs/README.zh-CN.md](docs/README.zh-CN.md) | 完整文档索引 |

已链接的在线文档：[快速开始](docs/QUICKSTART.zh-CN.md) ·
[使用说明](docs/USAGE.zh-CN.md) · [部署](docs/DEPLOY.zh-CN.md) · [API](docs/API.zh-CN.md) ·
[架构](docs/ARCHITECTURE.zh-CN.md) · [测试](docs/TESTING.zh-CN.md) ·
[发布](docs/RELEASING.zh-CN.md)。

## 发布与许可

当前发布恰好使用一个 Docker Hub 标签 **`addxemmm/gsmsniffer:2.1`**，包含
gr-gsm/tshark。确切的源码修订与镜像摘要记录在发布证据中，而不是额外的镜像
标签。`2.0.0` 是历史上的破坏性现代化记录，不是当前部署指南。

项目自有的管理代码、界面与文档除非另有说明均为 MIT（[LICENSE](LICENSE)）；
捆绑的 gr-gsm/tshark/GNU Radio/UHD/系统软件包与固件保留各自的许可与源码义务。
切勿将未经核实的旧代码重新标记为 MIT。参见 [NOTICE.md](NOTICE.md)、
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与
[docs/RELEASING.zh-CN.md](docs/RELEASING.zh-CN.md)。
