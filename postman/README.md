# Postman collection / Postman 使用说明 — gsmsniffer 2.1

The collection exercises the API-only backend (`8083`) by default and covers
read-only probes plus opt-in demo job examples. It never starts RF work by
itself and contains no token or host secrets.
集合默认访问独立后端 `8083`，包含只读检查与显式启用的 demo 流程；不会自动启动
射频任务，也不包含令牌或现场数据。

> **Safety / 安全：** A real `shielded` deployment reacts to job requests with
> actual laboratory RF operations. Read the collection prescripts before
> enabling mutations. Use only owned devices in effective shielding.
> `shielded` 部署中的任务请求会执行真实射频操作；启用写操作前先阅读前置脚本，
> 仅限自有设备与有效屏蔽环境。

## 1. Import and environment / 导入与变量

1. In Postman, **Import** → select
   [`gsmsniffer.postman_collection.json`](gsmsniffer.postman_collection.json).
2. Select the imported collection and inspect its **Variables** tab (the
   collection has no separate environment file):

| Variable / 变量 | Default / 默认 | Purpose / 用途 |
|---|---|---|
| `baseUrl` | `http://127.0.0.1:8083` | API-only backend origin, **without** `/api/v1` or trailing slash. Use the server's `HOST`/port as needed / 后端 origin，不含路径 |
| `token` | empty | Leave empty in anonymous mode; otherwise the exact server bearer token / 仅鉴权时填写 |
| `allowMutations` | `false` | Safety gate: mutating examples are skipped unless literally `true` / 写操作开关 |
| `serviceMode` | empty | Filled automatically by the status request; mutations require `demo` / 由状态请求写入 |
| `jobId` | empty | Filled by the create-scan request; used by inspect/cancel / 任务 ID |
| `scanJobId`, `scanFrequency`, `scanBand` | empty | Filled by **Selectable scanned frequencies** from the first selectable row / 可选频点变量 |

Real values stay in your local Postman workspace; never export/share them or
commit them to Git. `baseUrl` uses the API-only backend, but the console origin
`http://HOST:18083` also serves the same-origin `/api/v1` API with identical
auth. 真实令牌只保留本地，不提交或共享。

## 2. Authentication behavior / 鉴权行为

- Collection-level auth is **Bearer `{{token}}`**. `Authentication mode
  (public)`, `Health (public)` and `Check configured authentication mode`
  override to `noauth`.
- Leave `token` empty for an anonymous deployment. When the server requires a
  token, set `token` to the exact value (≥32 non-whitespace characters server
  side) and every inherited request sends `Authorization: Bearer ...`.
- `Authentication mode (public)` calls `GET /api/v1/auth` (always public) and
  stores `data.required` in the `authRequired` collection variable. Its
  assertion checks HTTP `200`.
- `Check configured authentication mode` calls `GET /api/v1/status` without
  auth and asserts that HTTP status matches `authRequired` (`401` when auth is
  required, `200` when anonymous). Run it first if a request unexpectedly
  returns `401`.
- `OpenAPI schema` requires the token when authentication is configured (only
  `/healthz`, `/readyz` and `/api/v1/auth` are public). 除健康与鉴权模式外，其余
  接口在启用鉴权时均需令牌。

## 3. Requests and folders / 请求清单

The collection is organized by named requests/folders:

| Folder / Request | Method & path | Notes / 说明 |
|---|---|---|
| Authentication mode (public) | `GET /api/v1/auth` | Stores `authRequired`; always public / 公开鉴权模式 |
| Service status | `GET /api/v1/status` | Mode, version, uptime, active job. Test sets `serviceMode` from `data.mode` / 状态与模式 |
| Capabilities | `GET /api/v1/capabilities` | Runtime limits, bands, kinds, binaries, `rf_validated:false` / 能力 |
| Jobs (read only) | `GET /api/v1/jobs` | Latest 100 jobs / 任务历史 |
| Selectable scanned frequencies | `GET /api/v1/frequencies` | Test sets `scanJobId`/`scanBand`/`scanFrequency` from the first `selectable:true` row (or empties them) / 保存可选频点 |
| Frequency observations | `GET /api/v1/observations?kind=frequencies&limit=100&offset=0` | Redacted frequency history / 频点观察 |
| IMSI observations (redacted) | `GET /api/v1/observations?kind=imsi&limit=100&offset=0` | Masked identities only / 脱敏身份 |
| SMS observations (redacted) | `GET /api/v1/observations?kind=sms&limit=100&offset=0` | Event-only observations / 短信事件 |
| Health (public) | `GET /healthz` | Unauthenticated liveness / 公开健康 |
| Check configured authentication mode | `GET /api/v1/status` with `noauth` | Asserts expected 401/200 / 核对鉴权 |
| OpenAPI schema | `GET /api/v1/openapi.json` | OpenAPI 3.0 schema / 机器契约 |
| Create demo scan (opt-in) | `POST /api/v1/jobs` | Body: scan `GSM900`, 5 s, `shielded_ack:true`; stores `jobId` / 创建扫描 |
| Inspect demo job (opt-in) | `GET /api/v1/jobs/{{jobId}}` | Poll state / 轮询任务 |
| Cancel demo job (opt-in) | `DELETE /api/v1/jobs/{{jobId}}` | Request cancellation / 取消任务 |
| Clear demo observations (opt-in) | `DELETE /api/v1/observations` | Clears all observations; irreversible / 清空观察 |
| Capture IMSI from selected demo frequency (opt-in) | `POST /api/v1/jobs` | Uses `scanJobId`/`scanBand`/`scanFrequency`, mode `imsi`, 5 s / 采集 IMSI |
| Capture SMS from selected demo frequency (opt-in) | `POST /api/v1/jobs` | Same with mode `sms` / 采集 SMS |

All assertions check HTTP 2xx, envelope keys (`code`, `message`, `data`,
`request_id`) and a non-empty `request_id`; job creation also asserts `202` and
stores `jobId`. 所有响应断言检查状态码、包络与请求 ID。

## 4. Safety gates for mutating examples / 写操作保护

Every request in the opt-in group has a pre-request script that skips itself
unless **all** conditions hold:

1. `allowMutations` is exactly `"true"`.
2. `serviceMode` is `"demo"` (set by a successful `Service status` request).
3. For capture/inspect/cancel, the required variables are non-empty
   (`scanJobId`/`scanBand`/`scanFrequency` or `jobId`).

If skipped, Postman shows the request as skipped in the runner/console. This
guard is a convenience, not a security control — a `shielded` deployment with
manual `Send` will still accept a valid request from an authorized client.
这些开关只保护示例运行；`shielded` 部署中的手动发送仍会真实执行任务。

Recommended demo sequence / 推荐 demo 顺序：

1. `Authentication mode (public)` → `Service status` (confirm `mode=demo`).
2. Read-only requests as needed (`Capabilities`, `Jobs`, observations).
3. Set `allowMutations=true`; send `Create demo scan (opt-in)` (202, stores `jobId`).
4. `Inspect demo job (opt-in)` until `state` is `finished` or `cancelled`.
5. `Selectable scanned frequencies` to populate `scanJobId`/`scanBand`/`scanFrequency`.
6. Send **one** of the capture requests (`imsi` or `sms`) with the same demo
   acknowledgment; inspect the new `jobId`; then read the matching observations.
7. `Cancel demo job (opt-in)` while a job is active; `Clear demo observations
   (opt-in)` only when deletion is intended.

Do not enable mutations with `allowMutations=true` automatically against real
hardware; a real `shielded` job performs RF reception. 不要对真实硬件自动全量运行。

## 5. Interpreting responses / 结果解读

- Success is determined by HTTP status (`200`, `202`) and `code:"ok"`; error
  envelopes carry a meaningful `code` such as `invalid_request`, `busy`,
  `unauthorized`, `not_found`. Read `message` and `request_id` when reporting
  issues. 以 HTTP 状态与 `code` 判断，报告问题时保留请求 ID。
- `409 busy` means another job is active; wait or cancel it first.
- Capture requires a finished/cancelled scan's selectable row; if the catalog
  has no selectable row, run a scan, wait for completion, refresh **Selectable
  scanned frequencies** and check for 2xx. Running scans return rows with
  `selectable:false` and the capture pre-request script skips if variables are
  empty.
- Observations are always redacted: masked identities, SMS event-only. Do not
  attempt to derive raw identities or message bodies from responses.
- `rf_validated:false` in capabilities means binary availability, not hardware
  acceptance. Ports `18083`/`8083` and `mode` in `status` tell you which
  deployment you are talking to.
- Never run the collection against a production/public-network environment;
  this is a shielded laboratory tool.

## 6. Related references / 相关参考

- [API contract](../docs/API.md) and [OpenAPI](../docs/api/openapi.json)
- [Usage manual](../docs/USAGE.md)
- [Configuration](../docs/CONFIGURATION.md)
- [Troubleshooting](../docs/TROUBLESHOOTING.md)
