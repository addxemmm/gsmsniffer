# GSM-SNIFFER 2.1 · Go laboratory console

A Go standard-library management backend with an embedded bilingual Web console
and a versioned REST API for a shielded GSM laboratory. Default `demo` mode
generates synthetic observations and never accesses RF hardware; `shielded`
mode is explicitly selected and drives `gr-gsm` / `tshark` against owned test
devices. Identities are permanently masked and SMS observations are event-only
(no plaintext bodies are retained or exported).

Go 标准库管理后端，内嵌中英双语控制台与版本化 REST API，用于屏蔽环境下的 GSM
实验。默认 `demo` 仅生成合成观察、不访问射频硬件；`shielded` 需显式启用，通过
`gr-gsm` / `tshark` 操作自有测试设备。身份永久脱敏，短信只保留事件、不保存正文。

> **Safety and scope / 使用范围：** Use only owned test SIMs and terminals in an
> effectively RF-shielded room or enclosure. Do not connect to or collect public
> mobile networks or third-party communications. Confirm physical shielding,
> device ownership and site conditions before any RF job.
> 仅限自有测试 SIM、自有终端，在有效屏蔽室或屏蔽箱内使用；不得接入或采集公众
> 移动网络及第三方通信；射频任务前须确认屏蔽有效、设备归属与现场条件。

**Current release / 当前版本：** `2.1` · single Docker Hub tag
`addxemmm/gsmsniffer:2.1` (complete image with gr-gsm/tshark) · frontend and
same-origin API `18083` · API-only backend `8083` · `restart: "no"`, no boot
startup and no automatic jobs.
单一 2.1 镜像包含完整依赖；前端 18083、后端 8083，服务不开机自启，启动不创建任务。

## Contents / 目录

- [Features / 主要特性](#features--主要特性)
- [Architecture / 架构](#architecture--架构)
- [Requirements / 环境要求](#requirements--环境要求)
- [Quick start / 快速开始](#quick-start--快速开始)
- [Configuration / 配置](#configuration--配置)
- [Modes and provenance / 模式与数据来源](#modes-and-provenance--模式与数据来源)
- [Web console and workflow / 控制台与工作流](#web-console-and-workflow--控制台与工作流)
- [API overview / API 概览](#api-overview--api-概览)
- [Data and retention / 数据与保留](#data-and-retention--数据与保留)
- [Authentication and network exposure / 鉴权与网络暴露](#authentication-and-network-exposure--鉴权与网络暴露)
- [Deployment overlays / 部署覆盖](#deployment-overlays--部署覆盖)
- [Testing and verification / 测试与验收](#testing-and-verification--测试与验收)
- [Troubleshooting / 故障排查](#troubleshooting--故障排查)
- [Documentation / 文档索引](#documentation--文档索引)
- [Publication and licensing / 发布与许可](#publication-and-licensing--发布与许可)

## Features / 主要特性

- **Scan-first workflow.** Scan frequencies first, select a returned channel
  row, then explicitly start an IMSI or SMS capture on that channel. Running
  scans are visible but not selectable; cleared, failed or legacy unlinked
  frequencies cannot authorize a capture.
  先扫频、再从可选结果中选择频点并显式开始 IMSI/SMS 采集；运行中扫描不可选，
  清空、失败或无来源关联的旧频点不能启动采集。
- **Bounded single-task execution.** One job runs at a time; duration is
  bounded by `GSMSNIFFER_MAX_DURATION_SECONDS` (default `300`, max `3600`).
  Cancellation stops only the job's own process group. Startup creates no job.
  同时只允许一个任务，有时长上限，可取消，启动不自动创建任务。
- **Privacy by construction.** IMSIs/identities are permanently masked; SMS
  observations contain redacted events only, never message bodies. There is no
  unmask or raw-export endpoint. 身份永久脱敏，短信不含正文，无解脱敏接口。
- **Embodied provenance.** Each observation carries `source=demo|shielded|unknown`
  independent of the current mode, so historical demo data is never mistaken
  for laboratory reception. 每条记录自带来源标签，不按当前模式回写历史。
- **Two listeners, one manager.** Web console and same-origin `/api/v1` on
  `18083`; API-only backend on `8083` (no HTML). Both are enabled by default,
  share authentication and bind host loopback by default.
  前端同源 API 与独立后端默认启用并共用鉴权，宿主默认只绑定回环地址。
- **Optional bearer authentication.** No configured token means anonymous
  access and automatic console connection; a valid token (≥32 non-whitespace
  characters) requires login; malformed configured credentials fail startup.
  可选鉴权：未配置即匿名；配置有效令牌需登录；非法配置启动失败而非降级。
- **Hardened container.** Non-root UID `10001`, read-only root filesystem,
  no capabilities, no privileged mode, no host networking and no USB mapping in
  the default Compose; `restart: "no"`.
  默认容器非 root、只读根文件系统、无特权、无宿主网络与 USB 映射，不开机自启。
- **Single complete image.** `addxemmm/gsmsniffer:2.1` includes gr-gsm/tshark;
  demo and shielded modes use the same image, selected by deployment overrides.
  唯一 2.1 镜像同时用于 demo 与显式 shielded 模式。
- **Clean publication.** Only project-owned Go code, embedded assets and docs
  are allowlist-exported; legacy logs, captures, images, PDFs and Git history
  are excluded. 发布采用白名单导出，历史资产不进入公开源码或镜像。

## Architecture / 架构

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

The Go process never requests SMS bodies from the capture pipeline
(`tshark` filters request only frame time and IMSI for IMSI mode). External
tools and firmware retain their own licenses and safety obligations. 管理后端
只请求时间与脱敏身份，不采集短信正文。

## Requirements / 环境要求

| Component / 组件 | Requirement / 要求 |
|---|---|
| Server / 服务器 | Linux host with Docker Engine + Compose v2 (`linux/amd64` image) / Linux 与 Docker/Compose |
| Ports / 端口 | Host `18083` and `8083` free (both default to loopback) / 两端口默认仅回环 |
| Demo / 演示 | No SDR, no USB mapping, no hardware access / 无需硬件 |
| Shielded / 屏蔽模式 | Owned SDR (e.g. BlackSDR/USRP B210 with validated UHD 4.1 firmware) + explicit reviewed USB/overlay config / 自有 SDR 与已核验固件 |
| Data / 数据 | Persistent volume mounted at `/var/lib/gsmsniffer` / 持久数据卷 |
| Development / 开发 | Go 1.26; optional Python 3 and Node for script tests / Go 1.26 与可选测试工具 |

## Quick start / 快速开始

No token is required for a trusted local deployment. Every command that touches
Docker or RF runs on the Linux server; never commit `.env`, tokens, firmware or
private data. 可信本地部署无需令牌；Docker 与射频命令只在服务器执行。

### 1. Start the default demo / 启动默认 demo

```bash
export GSMSNIFFER_TOKEN=''          # also overrides any token in a Compose .env
unset GSMSNIFFER_TOKEN_FILE
docker compose -f deploy/docker/compose.yml up -d --build
docker compose -f deploy/docker/compose.yml ps

curl --fail http://127.0.0.1:18083/healthz; echo
curl --fail http://127.0.0.1:8083/healthz; echo
curl --fail http://127.0.0.1:18083/api/v1/auth; echo   # {"data":{"required":false}}
```

Open `http://127.0.0.1:18083`. In anonymous mode the console connects
automatically with no login form. The backend on `:8083` serves only the API
and health endpoints — `/` returns `404`. The default Compose uses `restart:
"no"` and a persistent `app_data` volume; it creates no jobs.
浏览器打开 `http://127.0.0.1:18083`，匿名模式自动连接；`:8083` 仅提供 API 与健康
检查，根路径返回 404；服务不自动重启也不创建任务。

Prebuilt image / 预构建镜像：

```bash
export GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1
docker compose -f deploy/docker/compose.yml pull
docker compose -f deploy/docker/compose.yml up -d --no-build
```

### 2. Run the scan-first workflow / 执行先扫描后采集流程

1. Open **扫描工作台 / Scan workspace**, select `GSM900` or `DCS1800`, set a
   bounded duration, confirm the shielding acknowledgment and start the scan.
2. Watch live frequencies in the results table; filter by scan batch if needed.
3. When the scan finishes (or is stopped), choose **IMSI** or **SMS** on a
   selectable row. Band, frequency, and source `scan_job_id` are filled from
   that row and made read-only.
4. Set the capture duration, confirm shielding again, and explicitly start.
   Results for the selected channel appear on the same page; the stop button
   stays in the workspace.
5. Only one task may run. After IMSI completes or stops, choose SMS from the
   same channel (or vice versa); nothing starts automatically.

No frequencies means no capture. Running scans are visible but `selectable:false`;
cleared, failed, forged, manually entered or legacy-unlinked results are
rejected by the backend. 无可用频点不能采集；运行中扫描需完成后可选；后端会拒绝
伪造、手动、清空、失败或旧版无关联的频点。

### 3. Optional authentication / 可选鉴权

To require login, create a random token (≥32 non-whitespace characters) and
use the token-file overlay; retain `-f deploy/docker/compose.auth.yml` on every
recreate/upgrade:

```bash
mkdir -p secrets && chmod 700 secrets
umask 077 && openssl rand -hex 32 > secrets/api_token
sudo chown 10001:10001 secrets/api_token && sudo chmod 0400 secrets/api_token
export GSMSNIFFER_TOKEN_PATH="$(pwd)/secrets/api_token"
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build
curl --fail http://127.0.0.1:18083/api/v1/auth; echo   # {"data":{"required":true}}
```

Enter the token in the console to connect; API clients send
`Authorization: Bearer TOKEN`. A configured missing/unreadable/empty token file
or invalid non-empty token fails startup instead of enabling anonymous access.
详细命令与边界见 [docs/CONFIGURATION.md](docs/CONFIGURATION.md) 与
[docs/DEPLOY.md](docs/DEPLOY.md)。

### 4. Local development / 本地开发

```bash
# Go 1.26; no Node build step is required.
export GSMSNIFFER_ADDR=127.0.0.1:18083
export GSMSNIFFER_API_ADDR=127.0.0.1:8083
go test ./...
go run ./cmd/server
```

Stop and remove the deployment without deleting data:
`docker compose -f deploy/docker/compose.yml down` (never add `-v` unless data
deletion is intended). 停止服务默认保留数据卷，不要随意加 `-v`。

## Configuration / 配置

Key deployment variables (full reference with defaults and validation:
[docs/CONFIGURATION.md](docs/CONFIGURATION.md)):

| Variable / 变量 | Default / 默认 | Meaning / 含义 |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | Container UI + same-origin API address (`GSMSNIFFER_BIND` sets host bind, default `127.0.0.1`) / 前端与同源 API |
| `GSMSNIFFER_API_ADDR` | `:8083` | Container API-only address (`GSMSNIFFER_API_BIND` host bind) / 独立 API |
| `GSMSNIFFER_PORT` / `GSMSNIFFER_API_PORT` | `18083` / `8083` | Host ports; must differ / 宿主端口 |
| `GSMSNIFFER_MODE` | `demo` | `demo` synthetic or explicit `shielded` / 模式 |
| `GSMSNIFFER_TOKEN` | empty | Optional inline bearer token (≥32 non-whitespace chars); empty = anonymous / 可选令牌 |
| `GSMSNIFFER_TOKEN_FILE` | empty | Optional token file; takes precedence; loaded via `compose.auth.yml` / 文件令牌优先 |
| `GSMSNIFFER_DATA_DIR` | `/var/lib/gsmsniffer` | Persistent state directory / 数据目录 |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | Job duration cap, `1..3600` / 时长上限 |
| `GSMSNIFFER_DEVICE_ARGS` | empty | Shielded receiver args, e.g. `uhd,type=b200,serial=SERIAL` / 接收器参数 |
| `GSMSNIFFER_RX_GAIN` | `24` | Receive gain `0..76` dB / 接收增益 |
| `GSMSNIFFER_PPM` | `0` | Integer PPM correction `-200..200` / 频偏校正 |
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | Image reference / 镜像引用 |
| `GSMSNIFFER_USB_BUS_PATH`, `GSMSNIFFER_UHD_IMAGES_PATH` | required for BlackSDR overlay | USB bus directory and validated read-only firmware directory / BlackSDR 所需路径 |

## Modes and provenance / 模式与数据来源

| Mode / 模式 | Behavior / 行为 | Hardware / 硬件 |
|---|---|---|
| `demo` (default) | Returns explicitly synthetic observations; every record has `source=demo`. UI shows a DEMO banner; no RF check is performed. / 合成数据，记录来源为 demo | None required; no USB mapping / 无需硬件 |
| `shielded` (opt-in) | Runs `grgsm_scanner` for scans and `grgsm_livemon_headless` + `tshark` for captures; real empty results are allowed and returned as empty. / 实际执行扫频与采集，空结果如实返回 | Only owned, shielded devices with reviewed deployment; dependency presence is not hardware validation / 仅自有屏蔽设备 |

`GET /api/v1/capabilities` reports installed binaries and `rf_validated:false`.
The manager retains at most **100 jobs** and **1,000 observations**; previously
running jobs are marked failed after restart and never restarted automatically.
A `source=unknown` record is legacy/unverified provenance, not current RF proof.
能力接口只报告依赖与 `rf_validated:false`；任务最多保留 100 条、观察 1000 条；
重启不会恢复运行中任务。

## Web console and workflow / 控制台与工作流

| Panel / 面板 | Contents / 内容 |
|---|---|
| 概览 Overview | Runtime mode, active task, uptime, version, serialized job history with stop control for active jobs / 模式、活动任务、运行时长、版本与任务记录 |
| 扫描工作台 Scan workspace | Step 1 band + duration + shielding ack scan; Step 2 live frequency results with band/frequency/ARFCN/cell/LAC/MCC/MNC/power, scan-batch filter and IMSI/SMS selection; Step 3 read-only capture parameters, mode, duration, ack, results and stop button / 三步工作台与结果 |
| 观测数据 Observations | Paginated observations by kind (`frequencies`, `imsi`, `sms`) with `source` column; clear all observations with confirmation / 分页观察与清空 |
| API 帮助 API help | Endpoint summary and response envelope guidance / 接口目录与响应说明 |

Header controls: language (中文/EN), theme, connection status, token input,
connect/disconnect and manual refresh. Polling runs every 5 s while visible,
aborts on hide, uses a 15 s request timeout and never triggers mutations.
页头支持中英文、主题、连接与刷新；可见时每 5 秒轮询，隐藏时停止，超时 15 秒，
轮询不会触发写操作。

Full walkthrough, observation interpretation and cleanup:
[docs/USAGE.md](docs/USAGE.md).

## API overview / API 概览

Base URLs: `http://HOST:18083/api/v1` (same-origin from the console) and
`http://HOST:8083/api/v1` (API-only backend). Health probes are `/healthz` and
`/readyz` on each listener. Standard envelope:

```json
{"code":"ok","message":"ok","data":{},"request_id":"..."}
```

Use HTTP status as the primary success signal; `code` is a string such as `ok`
or an error identifier. When authentication is configured, all management
routes (including OpenAPI) require `Authorization: Bearer TOKEN`; only
`/healthz`, `/readyz` and `GET /api/v1/auth` are public.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/auth` | Public auth mode: `data.required` / 是否需要登录 |
| GET | `/api/v1/status` | Mode, version, revision, uptime, active job / 状态 |
| GET | `/api/v1/capabilities` | Bands, kinds, limits, binary presence, `rf_validated:false` / 能力 |
| GET/POST | `/api/v1/jobs` | Latest 100 jobs; create one bounded job / 任务列表与创建 |
| GET/DELETE | `/api/v1/jobs/{id}` | Job detail; cancel/stop active job / 任务详情与取消 |
| GET | `/api/v1/frequencies` | Selectable scan result catalog (no query parameters) / 可选频点目录 |
| GET/DELETE | `/api/v1/observations` | Paginated redacted observations (`kind`, `limit` 1–500, `offset`); clear all / 观察查询与清空 |
| GET | `/api/v1/openapi.json` | OpenAPI 3.0 schema / OpenAPI |

Examples / 示例 (add `-H "Authorization: Bearer $TOKEN"` when auth is enabled):

```bash
API=http://127.0.0.1:8083/api/v1

# 1. Scan one band / 扫频
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'

# 2. Inspect selectable frequency results / 查看可选频点
curl --fail "$API/frequencies" | jq .

# 3. Capture on a selectable row (use its scan_job_id/band/frequency_mhz) / 采集
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex scan job id>","duration_seconds":60,"shielded_ack":true}'

# 4. Read observations and tasks / 查看观察与任务
curl --fail "$API/observations?kind=imsi&limit=100&offset=0" | jq .
curl --fail "$API/jobs" | jq .
```

Scan requests omit `mode`, `frequency_mhz` and `scan_job_id`. Capture requires
`mode=imsi|sms`, a `scan_job_id`/`band`/`frequency_mhz` from a selectable row
(finished or cancelled scan, same runtime source), `duration_seconds` within
limits and `shielded_ack:true`. Frequencies must be within GSM900 925.2–959.8
MHz or DCS1800 1805.2–1879.8 MHz on the 0.2 MHz step. An active task returns
`409`; validation errors return `400` with an envelope. Responses are
redacted: identities masked, SMS `text` redacted to event only.
扫频不需要频率/模式；采集必须引用已完成或已取消扫描的可选频点。任务并发运行返回
409；所有响应脱敏。

Complete contract: [docs/API.md](docs/API.md), [docs/api/openapi.json](docs/api/openapi.json)
and [postman/README.md](postman/README.md).

## Data and retention / 数据与保留

| Item / 项目 | Behavior / 行为 |
|---|---|
| State file | `${GSMSNIFFER_DATA_DIR}/state.json`, written via temp file + rename; bounded size; malformed/oversized state rejected on load / 原子写入的状态文件 |
| Jobs / 任务 | Latest **100**; after restart previously running jobs become failed, never restarted / 最多 100 条，重启不恢复任务 |
| Observations / 观察 | Latest **1,000**; catalog deduplicated per scan/channel within retained observations; cleared observations invalidate selected frequencies / 最多 1000 条，清空会使已选频点失效 |
| Identity / 身份 | Permanently masked; no raw/unmask endpoint or export / 永久脱敏 |
| SMS / 短信 | Event metadata only; message body not requested/stored/exported / 仅事件，不保存正文 |
| Retention / 保留 | No database transactions or disaster recovery; back up privately after stopping jobs/service / 非数据库，备份须私下进行 |
| Cleanup / 清理 | Stop the job first; `DELETE /api/v1/observations` clears observations; removing the data volume is a separate deliberate action / 先停任务再清理 |

## Authentication and network exposure / 鉴权与网络暴露

- **Anonymous mode:** `GSMSNIFFER_TOKEN_FILE` unset and `GSMSNIFFER_TOKEN` unset
  or empty. The console auto-connects; every client able to reach either port
  can read/delete observations and create/cancel jobs. Use only on a trusted,
  restricted LAN. 免登录模式下任何可达客户端均可管理任务与数据。
- **Token source precedence:** a configured token file takes precedence over the
  environment token. A configured missing/unreadable/empty file or invalid
  non-empty token fails startup. Disable auth intentionally by removing
  `compose.auth.yml`, unsetting/emptying the env token and recreating while
  retaining the data volume. 文件令牌优先；配置错误启动失败。
- **Network binding:** default Compose publishes both ports to host loopback
  `127.0.0.1`. For trusted LAN usage, set `GSMSNIFFER_BIND=0.0.0.0` and
  `GSMSNIFFER_API_BIND=0.0.0.0` explicitly; the console permits HTTP token
  submission only on loopback or literal RFC1918 private IPv4 addresses or HTTPS.
  HTTP is cleartext for tokens and data — never forward these ports to the
  Internet. Prefer SSH tunnels or a TLS proxy for remote access.
  默认仅回环；可信局域网访问须显式改绑定，HTTP 明文且禁止公网端口转发。
- **Redaction:** masking and SMS event-only design are not optional modes.
  脱敏不可关闭。

See [SECURITY.md](SECURITY.md) and [docs/DEPLOY.md](docs/DEPLOY.md).

## Deployment overlays / 部署覆盖

| File | Purpose |
|---|---|
| `deploy/docker/compose.yml` | Base: demo default, loopback ports, non-root, read-only root, no USB, `restart: "no"` / 基础部署 |
| `deploy/docker/compose.auth.yml` | Optional file-secret token mount (`GSMSNIFFER_TOKEN_PATH`) / 可选令牌文件 |
| `deploy/docker/compose.shielded.yml` | Opt-in rootful Linux template: `user 0:0`, `NET_RAW`, USB bus exposure, separate `shielded_data` volume; used with `compose.yml` / 显式屏蔽模板 |
| `deploy/docker/compose.blacksdr.yml` | Reviewed BlackSDR/B210 USB integration: `shielded` mode, explicit `GSMSNIFFER_DEVICE_ARGS`, selected USB bus bind, read-only validated UHD firmware bind, `shielded_data` volume; use with `compose.yml`, not `compose.shielded.yml` / BlackSDR 实机集成 |
| `deploy/docker/compose.api.yml` | Compatibility no-op overlay (API listener is already enabled by base) / 兼容空覆盖 |

Physical RF operation and firmware compatibility must be reviewed and accepted
separately; deploying these files does not prove shielding, hardware usability
or reception. See [docs/DEPLOY.md](docs/DEPLOY.md). 实机验收与屏蔽确认独立于部署。

## Testing and verification / 测试与验收

```bash
go vet ./...
go test ./...
go test -race ./...
go build ./cmd/server
python scripts/test_release_export.py
python scripts/release_export.py --check-only

# Container smoke (both listeners, no RF). With auth enabled set AUTH_REQUIRED=true and TOKEN:
AUTH_REQUIRED=false bash scripts/smoke.sh
```

`scripts/smoke.sh` verifies both health endpoints, the API-only `/` 404 behavior,
auth gating and envelope/request-ID checks; it does not start jobs or touch RF.
UI tests (`scripts/test_web_*.js`) and Go tests cover workflow, auth and
redaction without radio hardware. Physical RF acceptance is a separate bounded
laboratory procedure and is not claimed by these commands.
测试与冒烟不触碰射频；真机接收验收须单独记录。

## Troubleshooting / 故障排查

| Symptom / 现象 | Likely cause / 检查 |
|---|---|
| `401` on API/console | Token required: send Bearer token / enter token in console; verify `/api/v1/auth` / 核对令牌 |
| Startup exits immediately | Invalid configured token/file (<32 chars, missing/unreadable/empty), invalid mode or duration, or port bind failure / 查看容器日志与配置 |
| `8083` has no page (`404 /`) | Intended: API-only listener; use `:18083` for the console / 后端不提供界面 |
| Console loaded but shows disconnected | Token required or wrong; enter token and connect; check server logs / 输入令牌或查看日志 |
| `POST /jobs` `409` | Another task is running; wait or cancel it first / 先等待或停止 |
| Capture rejected / `scan_job_id` error | Selected frequency not selectable, different runtime mode, cleared/failed scan or legacy row; run a new scan and select again / 重新扫描并选择 |
| Scan returns empty results | No control channel decoded in that interval (normal possibility in shielded lab); not proof of failure or permission to fabricate / 空结果是真实结果 |
| `shielded` shows dependency errors | Missing binaries in image or broken runtime; check capabilities and logs / 检查能力与日志 |
| Health fails | Run `gsmsniffer healthcheck`, check listeners/ports; health is liveness only / 健康仅表示存活 |
| Data gone after `down -v` | Volume was deleted; never use `-v` unless intended; restore private backup / 不要使用 -v |

Full guide: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation / 文档索引

| Document / 文档 | Contents / 内容 |
|---|---|
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Shortest demo and authentication path / 最短启动流程 |
| [docs/USAGE.md](docs/USAGE.md) | Console, scan-first workflow, API examples, observation interpretation, cleanup / 完整使用说明 |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Environment variables, token rules, limits, Compose overlays / 配置总表 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, task flow, provenance, retention and trust boundaries / 架构说明 |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Symptom matrix, logs, safe recovery, FAQ / 排障与常见问题 |
| [docs/DEPLOY.md](docs/DEPLOY.md) | Safe defaults, authentication, LAN HTTP, BlackSDR/shielded integration, upgrade and rollback / 部署指南 |
| [docs/API.md](docs/API.md) · [OpenAPI](docs/api/openapi.json) · [Postman](postman/README.md) | API contract, schema and collection usage / 接口与 Postman |
| [docs/WEB_UI.md](docs/WEB_UI.md) | Console workflow and LAN/transport rules / 控制台说明 |
| [docs/TESTING.md](docs/TESTING.md) | Automated, UI, container and physical acceptance scope / 测试与验收 |
| [docs/MIGRATION.md](docs/MIGRATION.md) | Breaking 2.x migration and clean-source policy / 迁移说明 |
| [docs/RELEASING.md](docs/RELEASING.md) · [CHANGELOG.md](CHANGELOG.md) | Publication workflow and history / 发布与变更 |
| [docs/releases/2.1.md](docs/releases/2.1.md) · [2.0.0](docs/releases/2.0.0.md) | Dated acceptance records (historical evidence) / 历史验收记录 |
| [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Contribution, security, provenance and third-party terms / 贡献、安全与许可 |
| [docs/README.md](docs/README.md) | Complete documentation index / 完整文档索引 |

Live documentation already linked: [Quick start](docs/QUICKSTART.md) ·
[Usage](docs/USAGE.md) · [Deployment](docs/DEPLOY.md) · [API](docs/API.md) ·
[Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) ·
[Releasing](docs/RELEASING.md).

## Publication and licensing / 发布与许可

Current release uses exactly one Docker Hub tag, **`addxemmm/gsmsniffer:2.1`**,
including gr-gsm/tshark. Exact source revisions and image digests are recorded
in release evidence rather than additional image tags. `2.0.0` is a historical
breaking modernization record, not current deployment guidance.
当前只使用唯一标签 `addxemmm/gsmsniffer:2.1`，版本与来源记录在发布证据中，
历史标签不可作为当前部署依据。

Project-owned management code, UI and docs are MIT ([LICENSE](LICENSE)) unless
noted; bundled gr-gsm/tshark/GNU Radio/UHD/system packages and firmware retain
their own licenses and source obligations. Never relabel unverified legacy code
as MIT. See [NOTICE.md](NOTICE.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and [docs/RELEASING.md](docs/RELEASING.md). 第三方组件与固件保留各自许可。
