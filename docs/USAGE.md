# Operator's guide / 使用说明 — gsmsniffer 2.1

This guide walks through the Web console and `/api/v1` API: access, the
scan-first workflow, observation interpretation, API call sequences, limits and
safe cleanup. Exact schemas live in [API.md](API.md); deployment in
[DEPLOY.md](DEPLOY.md).
本手册说明控制台与 `/api/v1` 的使用：访问、先扫描后采集流程、结果解读、API 调用
顺序、限制与安全清理。完整字段见 [API.md](API.md)，部署见 [DEPLOY.md](DEPLOY.md)。

> **Safety / 安全：** Use only owned test SIMs and terminals inside an
> effectively shielded room or enclosure. Never operate in an open environment
> and never collect public-network or third-party communications.
> 仅限自有测试 SIM 与终端，在有效屏蔽室或屏蔽箱内使用；禁止在开放环境采集公众或
> 第三方通信。

## 1. Access and modes / 访问与模式

| Item / 项目 | Default / 默认 | Notes / 说明 |
|---|---|---|
| Console + same-origin API | `http://HOST:18083` | Bilingual embedded UI; supports token entry and auto-connect in anonymous mode / 内嵌中英文界面 |
| API-only backend | `http://HOST:8083/api/v1` | No HTML (`/` → `404`); shares manager and auth / 不提供界面 |
| Health probes | `/healthz`, `/readyz` | Unauthenticated, HTTP liveness only; never proof of RF readiness / 仅存活检查 |
| Auth mode | `GET /api/v1/auth` | Public, returns only `data.required` / 公开只返回是否需要登录 |
| Mode | `GSMSNIFFER_MODE=demo` (default) | `demo` synthetic; `shielded` explicit laboratory integration / 默认合成数据 |

- **Anonymous mode** (no token file, token env unset/empty): console connects
  automatically. Any client able to reach either management port can read/clear
  observations, create/cancel jobs and change task state. Use only on a trusted,
  restricted LAN. 匿名模式无访问控制，仅限可信局域网。
- **Token mode:** enter the token in the console connection card
  (`控制台连接` → `Bearer token` → `连接`). API clients send
  `Authorization: Bearer TOKEN`. Tokens live only in page memory and are cleared
  on disconnect/refresh. A configured invalid token or missing/empty token file
  fails startup and never falls back to anonymous. 令牌仅保留当前页面内存。
- Browser HTTP token entry is allowed only on loopback, literal RFC1918 IPv4
  addresses, or HTTPS. A hostname resolving to a private address is not
  automatically trusted; use the private IP or HTTPS/SSH tunnel.
  普通主机名不自动视为内网地址。

```bash
API=http://HOST:8083/api/v1
AUTH=()                      # token mode / 启用令牌时：
# AUTH=(-H "Authorization: Bearer TOKEN")
```

## 2. Deploy and verify first / 先部署并检查

Follow [DEPLOY.md](DEPLOY.md). For the default demo:

```bash
docker compose -f deploy/docker/compose.yml up -d --build
curl --fail http://127.0.0.1:18083/healthz; echo
curl --fail http://127.0.0.1:8083/healthz; echo
curl --fail http://127.0.0.1:18083/api/v1/auth; echo
curl --fail -H 'Content-Type: application/json' -X POST \
  http://127.0.0.1:8083/api/v1/jobs \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'
```

Before any shielded job verify: container is running in `shielded` mode, the
selected SDR is owned and not used by another process, firmware/driver pairing
has been reviewed, physical shielding is effective and the duration is bounded.
No job starts automatically at deploy or restart. 屏蔽任务前确认模式、设备归属、
固件匹配、物理屏蔽与任务时长；部署和重启均不会自动创建任务。

## 3. Web console tour / 控制台导览

Header: language switch (中文/EN), theme toggle, connection status. Sidebar
panels: **概览 Overview**, **扫描工作台 Scan workspace**, **观测数据
Observations**, **API 帮助 API help**.
页头提供语言、主题与连接状态；侧栏为概览、扫描工作台、观测数据与 API 帮助。

| Panel / 面板 | What it shows / 内容 |
|---|---|
| 概览 Overview | Runtime mode (`DEMO`/`SHIELDED`), mode note, active task, uptime, version, capabilities and serialized job-history table with stop button for active jobs / 模式、活动任务、运行时间、能力与任务记录 |
| 扫描工作台 Scan workspace | The three-step workflow, active-task status/stop control, job forms and live results / 三步工作流、任务状态与结果 |
| 观测数据 Observations | Type selector (`频点`, `IMSI`, `SMS`), total count, paginated table (100 per page) with a `source` column, and **清空全部观测** / 分页观察与清空 |
| API 帮助 API help | Route summary, auth header example and envelope description / 接口目录与鉴权说明 |

The console polls every 5 seconds while the tab is visible and stops when
hidden; requests time out after 15 seconds. Polling is read-only. Destructive
actions (stop task, clear observations) require confirmation.
轮询只读；停止任务与清空观测需确认。

## 4. Scan-first workflow (console) / 先扫描后采集（控制台）

### Step 1 — Scan frequencies / 扫描频点

In **扫描工作台 → 1 · 扫描频点**:

1. Choose `GSM900` or `DCS1800`.
2. Set duration (seconds). The server cap is `GSMSNIFFER_MAX_DURATION_SECONDS`
   (default `300`, maximum `3600`); the UI default is 60 seconds.
3. Check the shielding acknowledgment (owned/authorized devices inside a
   verified shielded room/enclosure). `shielded_ack:true` is mandatory.
4. Click **开始频点扫描 / Start frequency scan**. One task runs at a time;
   the active-task stop button stays available.

Scan results stream into the frequency table. In demo mode the banner states
`DEMO`; those rows are synthetic. In shielded mode real results appear as
frequencies are decoded; zero results simply mean no channel was decoded in that
interval. 先选频段、时长并确认屏蔽；结果实时显示，空结果如实表示未解码到。

### Step 2 — Select a returned frequency / 选择可选频点

The results table lists band, frequency (MHz), ARFCN, cell ID, LAC, MCC, MNC,
power (dBm), timestamp and source. Use **扫描批次 / Scan batch** to filter by
`scan_job_id`.

- While a scan is `running`, its frequencies are visible but their IMSI/SMS
  buttons are disabled (`selectable:false`).
- After the scan is `finished` or `cancelled`, click **IMSI** or **SMS** on a
  selectable row. Band, frequency and source scan job are filled in
  automatically and are read-only in Step 3.
- Failed, cleared, legacy-unlinked or mode-mismatched rows are not selectable.
  If observations are cleared or the selection becomes invalid, the UI reports
  the selection expired and asks you to scan/select again.
  扫描运行中不可选；完成或停止后可选；清空或失效后需重新扫描。

### Step 3 — Explicit capture / 显式采集

1. Confirm the selected band/frequency and choose scan type `IMSI` or `SMS`.
2. Set duration and re-check the shielding acknowledgment.
3. Click **开始 IMSI / SMS 扫描 / Start capture**. Results for the selected
   channel appear in **所选频点的扫描结果** under the same workspace; the stop
   control remains available.
4. Wait for completion or stop the task. Only then can you select the other mode
   from the same frequency row; nothing starts automatically.

采集参数来自所选扫描结果，后端再次校验来源与模式；同时仅一个任务。

## 5. Observations / 观测数据

### Field reference / 字段说明

| Kind / 类型 | Fields / 字段 | Meaning / 含义 |
|---|---|---|
| `frequencies` | `timestamp`, `arfcn`, `frequency_mhz`, `cell_id`, `lac`, `mcc`, `mnc`, `power_dbm`, `band`, `job_id`, `source` | Decoded frequency/cell observation from a scan / 扫描解码的频点小区 |
| `imsi` | `timestamp`, `identity` (masked), `arfcn`, `frequency_mhz` (when applicable), `job_id`, `source` | Masked identity observation from an IMSI capture / IMSI 采集的脱敏身份 |
| `sms` | `timestamp`, `identity` (masked), `text` (redacted event), `job_id`, `source` | Event-only SMS observation; original message bodies are not retained/exposed / 仅事件，不含原文 |

- `source` is fixed at creation: `demo` = synthetic, `shielded` = shielded
  runtime, `unknown` = unverified legacy state. Never treat old `demo` or
  `unknown` records as hardware results. 来源按创建时固定，不能作为真实接收证明。
- `band`/`job_id` may be absent on older unlinked history; such frequency rows
  cannot authorize captures until a new scan provides linkage.
- Observations are paginated (`limit` 1–500 default 100, `offset` ≥0). Storage
  retains the latest 1,000 observations and 100 jobs.
- `DELETE /api/v1/observations` (or **清空全部观测**) permanently deletes all
  observations; it does not delete job history, but clearing invalidates the
  current frequency selection. Ask/confirm before using it.
  清空观测不可撤销，且会使当前频点选择失效。

## 6. API call sequence / API 调用流程

All responses use the standard envelope
`{"code":"ok","message":"...","data":...,"request_id":"..."}`. Use HTTP status
as the primary signal; keep `request_id` when reporting problems.

```bash
API=http://127.0.0.1:8083/api/v1
# AUTH=(-H "Authorization: Bearer TOKEN") when authentication is enabled

# 1. Check auth, status and capabilities / 检查状态
curl -fsS "$API/auth" | jq .
curl -fsS "${AUTH[@]}" "$API/status" | jq .data
curl -fsS "${AUTH[@]}" "$API/capabilities" | jq .data

# 2. Start one scan / 开始一次扫描
JOB=$(curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}' \
  | jq -r .data.id)

# 3. Poll until finished or cancelled / 轮询直到完成或取消
curl -fsS "${AUTH[@]}" "$API/jobs/$JOB" | jq '{state:.data.state,error:.data.error}'

# 4. Read the selectable catalog and pick one row / 获取可选频点
curl -fsS "${AUTH[@]}" "$API/frequencies" \
  | jq '.data.items[] | select(.selectable) | {scan_job_id,band,frequency_mhz,power_dbm,source}'

# 5. Start a capture using that row (replace the three values) / 用所选值采集
curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex>","duration_seconds":60,"shielded_ack":true}'

# 6. Inspect observations / 查看结果
curl -fsS "${AUTH[@]}" "$API/observations?kind=imsi&limit=100&offset=0" | jq .data
curl -fsS "${AUTH[@]}" "$API/observations?kind=sms&limit=100&offset=0" | jq .data
```

Notes / 注意：

- `GET /api/v1/frequencies` takes no query parameters; unknown or repeated
  query parameters on `/observations` return `400` with an error envelope.
- Capture `mode` is `imsi` or `sms`. A second job while one is active returns
  `409`. Invalid/missing fields, wrong band/frequency step, unmatched scan or
  missing acknowledgment return `400`; unknown job IDs return `404`.
- `mode=sms` observations are events only; do not expect message text. There is
  no unmask/raw-export endpoint; never attempt to reconstruct identities from
  screenshots or logs.
- `DELETE /api/v1/jobs/{id}` requests cancellation and returns the job snapshot;
  stopping is bounded (TERM then process-group KILL after 2 seconds).
- Clients should not blindly retry POST jobs; query job state first because a
  duplicate request may conflict with an active task.

## 7. Mode and deployment checks / 模式与部署检查

- `demo`: no SDR mapping, safe for UI/API evaluation only. Synthetic rows are
  never a measurement result. UI shows DEMO banner; `capabilities.rf_validated`
  is always `false`.
- `shielded`: requires SDR tools (`grgsm_scanner`,
  `grgsm_livemon_headless`, `tshark` — included in the 2.1 image) and hardware
  deployment overrides reviewed in [DEPLOY.md](DEPLOY.md). `device_args`,
  `rx_gain` and `ppm` come from deployment environment, not HTTP jobs.
  屏蔽模式需要显式硬件部署与已核验固件；接收参数来自部署配置。
- Check capability binaries with `GET /api/v1/capabilities`; their presence does
  not prove device access or shielding. 仅依赖存在不证明硬件可用。
- The UI/data remain valid after switching modes only per-record `source`;
  verify each record's `source` before drawing conclusions.

## 8. Stop, cleanup and data / 停止、清理与数据

- Stop a running job from the workspace/overview stop button or
  `DELETE /api/v1/jobs/{id}`. Only Manager-owned process groups are signalled.
- Clear observations with the confirmation action or
  `DELETE /api/v1/observations`. Jobs history is separate.
- Stop the service with `docker compose -f deploy/docker/compose.yml down`
  (no `-v` unless deleting data is intended). The data volume holds
  `state.json`; backup privately after stopping jobs/service if needed.
  默认 `down` 保留数据卷；备份须先停止服务并私下进行。
- The container has `restart: "no"`: after a host/Docker reboot, start it
  manually; no jobs are created automatically. 容器不开机自启。
- Never mount the whole `/dev` tree, use host networking or publish these
  management ports to the Internet. 禁止整树挂载 `/dev`、宿主网络或公网暴露。

## 9. Verification checklist / 验收核对

1. Both health endpoints return `200`; `:8083/` returns `404`;
   `/api/v1/auth` reports the intended auth mode; invalid configured token
   fails startup instead of enabling anonymous access.
2. Token mode: unauthorized management requests return `401`, valid bearer
   requests succeed; browser token is memory-only; anonymous mode is limited to
   a trusted LAN.
3. Demo: job starts only with `shielded_ack:true`; scan completes; running scan
   rows are not selectable; capture requires a selectable row; one task at a
   time; `409` on conflict; cancellation works.
4. Redaction: IMSI is masked, SMS output contains events only; no raw body or
   unmask endpoint exists.
5. Data: retention bounds, atomic state persistence, restart marks old running
   jobs failed without starting new work; clearing invalidates selection.
6. Shielded physical acceptance is a separate procedure with owned hardware,
   documented shielding and bounded duration; never claim it from HTTP checks.

References: [API.md](API.md), [WEB_UI.md](WEB_UI.md), [ARCHITECTURE.md](ARCHITECTURE.md),
[DEPLOY.md](DEPLOY.md), [TESTING.md](TESTING.md) and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).
