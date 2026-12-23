# 架构 / Architecture — gsmsniffer 2.1

This page describes how the management backend, embedded console, task manager
and optional RF toolchain fit together, plus the data and trust boundaries.
API details live in [API.md](API.md); deployment commands live in
[DEPLOY.md](DEPLOY.md).
本页说明管理后端、内嵌控制台、任务管理器与可选射频工具链的组成及数据/信任边界；
接口见 [API.md](API.md)，部署命令见 [DEPLOY.md](DEPLOY.md)。

## 1. Serving topology / 服务拓扑

```text
Browser (embedded console)            Postman / API client
        │ :18083  /                       │ :8083  /api/v1
        │ /api/v1 (same-origin)           │ (API-only; / → 404)
        └──────────────────┬───────────────┘
                           ▼
                  Go binary: gsmsniffer
        ┌──────────────────┴────────────────────┐
        │  auth (optional token / token file)   │
        │  public: /healthz /readyz /api/v1/auth│
        │  /api/v1 handlers + request_id audit  │
        │  lab.Manager: 1 active job, 100 jobs, │
        │  1,000 observations, atomic state.json│
        └──────────────────┬────────────────────┘
                           │ demo: synthetic generator
                           │ shielded: opt-in runtime adapter
                           ▼
      grgsm_scanner (scan)  |  grgsm_livemon_headless + tshark (capture)
                           ▼
                 owned SDR hardware (shielded lab only)
```

The backend is a Go 1.26 standard-library server; the console (`index.html`,
`app.css`, `app.js`) is embedded via `go:embed` and needs no Node/Python web
server. `gr-gsm`, GNU Radio, UHD and `tshark` are external runtime components;
"management backend is Go" does not mean the complete image contains no Python.
管理后端与静态界面为 Go 内嵌；`gr-gsm`/GNU Radio/UHD/tshark 为独立外部组件，
完整镜像仍包含 Python 运行时。

## 2. Listeners and authentication / 监听与鉴权

- Both listeners are enabled by default and share the same manager and
  authentication mode:
  - `GSMSNIFFER_ADDR=:18083` serves the embedded console at `/` plus same-origin
    `/api/v1`; unknown static paths return `404`.
  - `GSMSNIFFER_API_ADDR=:8083` serves `/api/v1` and health only; `/` returns
    `404` (no HTML).
  两个监听器默认均启用，共用鉴权与任务管理器；后端不提供界面。
- Public unauthenticated endpoints: `GET /healthz`, `GET /readyz`,
  `GET /api/v1/auth` (returns only `data.required`). All other management routes
  — including `/api/v1/openapi.json` — require a bearer token when one is
  configured. 公开接口仅健康与鉴权模式。
- Token resolution (`loadToken` in `cmd/server/main.go`):
  1. if `GSMSNIFFER_TOKEN_FILE` is set, read that file (it takes precedence);
  2. otherwise use non-empty `GSMSNIFFER_TOKEN`;
  3. neither configured → anonymous access;
  4. configured source must yield ≥32 non-whitespace characters; any read
     failure, empty content or invalid token fails startup. It never downgrades
     to anonymous access. 文件令牌优先；配置错误启动失败，不降级匿名。
- Token comparison is constant-time over SHA-256 hashes. Bearer scheme is
  matched with `Bearer ` prefix; the token stays out of URLs, logs and assets.
- Cross-origin browser requests are rejected with `403`; no CORS is enabled.
  The console permits HTTP token submission only for loopback or literal
  RFC1918 IPv4 hosts, or HTTPS.
  不允许跨域；浏览器 HTTP 登录只允许回环、RFC1918 字面 IP 或 HTTPS。

## 3. Request and task model / 请求与任务模型

- Every `/api/v1` response uses `{"code":"ok|error","message","data","request_id"}`
  plus an `X-Request-ID`. Jobs are created with HTTP `202` and a `Location`
  header. JSON bodies are bounded to 4 KiB and reject unknown fields/trailing
  content. 统一包络与请求 ID；JSON 拒绝未知字段与多余内容。
- Only one job runs at a time (`ErrBusy` → `409`). A job has:
  - `kind=scan`: requires `band` (`GSM900|DCS1800`), `duration_seconds`,
    `shielded_ack=true`; omits `mode`, `frequency_mhz`, `scan_job_id`.
  - `kind=capture`: requires `mode` (`imsi|sms`), `band`, `frequency_mhz`,
    `scan_job_id`, `duration_seconds`, `shielded_ack=true`.
  Duration is `1..min(GSMSNIFFER_MAX_DURATION_SECONDS, 3600)`; default server cap
  is `300`.
- States are `running`, `finished`, `cancelled`, `failed`. Cancellation sends
  SIGTERM to each owned child process group, waits with a 2-second delay and
  kills the group; only Manager-owned process groups are signalled.
  任务状态为运行/完成/取消/失败；取消只终止自有进程组。
- No job is created at startup. Restored state marks previously running jobs as
  failed; they never resume automatically. 启动不创建任务，重启不恢复任务。

## 4. Scan-first frequency catalog / 先扫描后采集目录

`GET /api/v1/frequencies` builds a bounded catalog from retained observations:

1. Only `kind=frequencies` observations linked to a retained `scan` job whose
   `source` matches the current runtime mode and whose band matches the scan
   job's band are eligible.
2. Each row's frequency must validate as a legal capture frequency for that band.
3. Rows are deduplicated per `(scan_job_id, frequency)` newest-first using the
   append-only observation order; the result is bounded by retained observations.
4. `selectable` is true only when the originating scan is `finished` or
   `cancelled`. Running scans are visible but not selectable; legacy unlinked
   observations are never part of the catalog.

`POST /api/v1/jobs` with `kind=capture` re-validates `scan_job_id`, band,
frequency, mode and the originating observation's current-runtime source before
starting. A forged/manual, cleared, failed or mode-mismatched selection is
rejected. Clearing observations (`DELETE /api/v1/observations`) can therefore
invalidate an existing selection; the UI detects this on polling and asks for a
new scan. 采集请求由后端重新校验来源任务、频段、频率、模式与来源；清空观测会
使旧选择失效。

## 5. Modes and redaction / 模式与脱敏

- `demo` (default) returns explicitly synthetic observations; the UI shows a
  DEMO banner and the status/capabilities endpoints identify the mode. Demo data
  is never a field measurement. `demo` 仅生成合成数据，不代表实测。
- `shielded` is explicit via `GSMSNIFFER_MODE=shielded` and a reviewed hardware
  deployment. Presence of binaries or healthy HTTP does not prove SDR access,
  shielding or reception; `capabilities` reports `rf_validated:false`.
  `shielded` 需显式启用；依赖存在或 HTTP 健康不代表射频或屏蔽验收。
- Every observation stores `source` at creation time (`demo`, `shielded`, or
  `unknown` for unverified legacy state); filtering/provenance never depends on
  the current mode alone. 每条记录保留创建时来源，不随当前模式回写。
- Identities are permanently masked at creation; no raw identity or SMS body is
  stored or exported. SMS observations are event-only. There is no unmask API.
  `tshark` capture requests only frame time and (for IMSI mode) `e212.imsi`;
  SMS text fields are deliberately not requested.
  身份永久脱敏，不保存或导出短信正文；SMS 采集不请求正文字段。

## 6. State, retention and restart / 状态、保留与重启

- When a data directory is configured (`GSMSNIFFER_DATA_DIR`), state is written
  to `state.json` via same-directory temporary file and rename; the manager
  keeps at most **100 jobs** and **1,000 observations**, and the state file is
  bounded (2 MiB max; malformed/oversized state is rejected on load).
  状态文件原子写入，容量与条目均有上限；损坏或超大内容加载时拒绝。
- Persisted content remains redacted. Old running jobs become failed; no task
  resumes; no radio operation occurs during load or shutdown.
- The volume is not a database: there are no transactions, replication or
  disaster recovery guarantees. Back up privately after stopping the service.
  数据卷不是数据库，备份须先停止服务并私下保存。
- Clearing observations is separate from deleting history jobs, backups or the
  data volume. `docker compose down -v` deletes the volume intentionally.

## 7. Process execution (shielded) / 屏蔽模式进程执行

- Scan: `grgsm_scanner` with shared receiver args (`-g RX_GAIN`, `-p PPM`,
  optional `--args=DEVICE_ARGS`) plus `-b BAND`.
- Capture: `tshark` (live on `lo`, filter `e212.imsi` or `gsm_sms`, fields
  mode, no raw pcap retained) plus `grgsm_livemon_headless` tuned to the selected
  frequency. Child stdout/stderr is not persisted as raw captures; only parsed,
  redacted observations are emitted. 不保存原始抓包，只输出解析后的脱敏观察。
- Each child runs in its own process group with TERM→group KILL teardown and a
  2-second wait delay. Missing binaries fail as unavailable before job start.
  缺少依赖会在任务开始前失败，不伪造结果。
- Deployment settings (`GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_RX_GAIN`,
  `GSMSNIFFER_PPM`) are shared by scan and capture and are **not** accepted as
  HTTP job parameters. 接收参数来自部署配置，不接受 HTTP 覆盖。

## 8. Deployment and trust boundaries / 部署与信任边界

| Boundary / 边界 | Reality / 说明 |
|---|---|
| Host ports / 宿主端口 | Compose publishes both ports to loopback `127.0.0.1` by default; LAN exposure is explicit, cleartext HTTP and must be restricted / 默认仅回环 |
| Auth / 鉴权 | Optional shared token; anonymous mode grants management/data access to every reachable client / 匿名模式无访问控制 |
| Container / 容器 | Base: non-root UID 10001, read-only root, `cap_drop: [ALL]`, no-new-privileges, tmpfs `/tmp`, `restart: "no"`. Shielded BlackSDR overlay: specific USB bus and read-only firmware mounts, `NET_RAW`, separate `shielded_data` volume. `/dev` is never wholly mounted / 基础容器最小权限；实机覆盖仅挂载所需总线与只读固件 |
| Firmware / 固件 | Validated vendor firmware is mounted privately, never redistributed in the repository or image / 固件由使用方私下挂载 |
| Network / 网络 | No host networking or privileged mode; no RF capability is enabled by demo, token or port configuration / 不启用宿主网络与特权 |
| RF legal / 射频合规 | Only owned test SIMs/terminals inside effective shielding; no public-network collection / 仅自有设备与有效屏蔽 |

See [DEPLOY.md](DEPLOY.md), [../SECURITY.md](../SECURITY.md) and
[../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
