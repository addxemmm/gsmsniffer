# Postman collection — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

The collection exercises the API-only backend (`8083`) by default and covers
read-only probes plus opt-in demo job examples. It never starts RF work by
itself and contains no token or host secrets.

> **Safety:** A real `shielded` deployment reacts to job requests with actual
> laboratory RF operations. Read the collection prescripts before enabling
> mutations. Use only owned devices in effective shielding.

## 1. Import and environment

1. In Postman, **Import** → select
   [`gsmsniffer.postman_collection.json`](gsmsniffer.postman_collection.json).
2. Select the imported collection and inspect its **Variables** tab (the
   collection has no separate environment file):

| Variable | Default | Purpose |
|---|---|---|
| `baseUrl` | `http://127.0.0.1:8083` | API-only backend origin, **without** `/api/v1` or trailing slash. Use the server's `HOST`/port as needed |
| `token` | empty | Leave empty in anonymous mode; otherwise the exact server bearer token |
| `allowMutations` | `false` | Safety gate: mutating examples are skipped unless literally `true` |
| `serviceMode` | empty | Filled automatically by the status request; mutations require `demo` |
| `jobId` | empty | Filled by the create-scan request; used by inspect/cancel |
| `scanJobId`, `scanFrequency`, `scanBand` | empty | Filled by **Selectable scanned frequencies** from the first selectable row |

Real values stay in your local Postman workspace; never export/share them or
commit them to Git. `baseUrl` uses the API-only backend, but the console origin
`http://HOST:18083` also serves the same-origin `/api/v1` API with identical
auth.

## 2. Authentication behavior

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
  `/healthz`, `/readyz` and `/api/v1/auth` are public). Except for health and
  auth mode, all other endpoints require a token when authentication is enabled.

## 3. Requests and folders

The collection is organized by named requests/folders:

| Folder / Request | Method & path | Notes |
|---|---|---|
| Authentication mode (public) | `GET /api/v1/auth` | Stores `authRequired`; always public |
| Service status | `GET /api/v1/status` | Mode, version, uptime, active job. Test sets `serviceMode` from `data.mode` |
| Capabilities | `GET /api/v1/capabilities` | Runtime limits, bands, kinds, binaries, `rf_validated:false` |
| Jobs (read only) | `GET /api/v1/jobs` | Latest 100 jobs |
| Selectable scanned frequencies | `GET /api/v1/frequencies` | Test sets `scanJobId`/`scanBand`/`scanFrequency` from the first `selectable:true` row (or empties them) |
| Frequency observations | `GET /api/v1/observations?kind=frequencies&limit=100&offset=0` | Redacted frequency history |
| IMSI observations (redacted) | `GET /api/v1/observations?kind=imsi&limit=100&offset=0` | Masked identities only |
| SMS observations (redacted) | `GET /api/v1/observations?kind=sms&limit=100&offset=0` | Event-only observations |
| Health (public) | `GET /healthz` | Unauthenticated liveness |
| Check configured authentication mode | `GET /api/v1/status` with `noauth` | Asserts expected 401/200 |
| OpenAPI schema | `GET /api/v1/openapi.json` | OpenAPI 3.0 schema |
| Create demo scan (opt-in) | `POST /api/v1/jobs` | Body: scan `GSM900`, 5 s, `shielded_ack:true`; stores `jobId` |
| Inspect demo job (opt-in) | `GET /api/v1/jobs/{{jobId}}` | Poll state |
| Cancel demo job (opt-in) | `DELETE /api/v1/jobs/{{jobId}}` | Request cancellation |
| Clear demo observations (opt-in) | `DELETE /api/v1/observations` | Clears all observations; irreversible |
| Capture IMSI from selected demo frequency (opt-in) | `POST /api/v1/jobs` | Uses `scanJobId`/`scanBand`/`scanFrequency`, mode `imsi`, 5 s |
| Capture SMS from selected demo frequency (opt-in) | `POST /api/v1/jobs` | Same with mode `sms` |

All assertions check HTTP 2xx, envelope keys (`code`, `message`, `data`,
`request_id`) and a non-empty `request_id`; job creation also asserts `202` and
stores `jobId`.

## 4. Safety gates for mutating examples

Every request in the opt-in group has a pre-request script that skips itself
unless **all** conditions hold:

1. `allowMutations` is exactly `"true"`.
2. `serviceMode` is `"demo"` (set by a successful `Service status` request).
3. For capture/inspect/cancel, the required variables are non-empty
   (`scanJobId`/`scanBand`/`scanFrequency` or `jobId`).

If skipped, Postman shows the request as skipped in the runner/console. This
guard is a convenience, not a security control — a `shielded` deployment with
manual `Send` will still accept a valid request from an authorized client.

Recommended demo sequence:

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
hardware; a real `shielded` job performs RF reception.

## 5. Interpreting responses

- Success is determined by HTTP status (`200`, `202`) and `code:"ok"`; error
  envelopes carry a meaningful `code` such as `invalid_request`, `busy`,
  `unauthorized`, `not_found`. Read `message` and `request_id` when reporting
  issues.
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

## 6. Related references

- [API contract](../docs/API.md) and [OpenAPI](../docs/api/openapi.json)
- [Usage manual](../docs/USAGE.md)
- [Configuration](../docs/CONFIGURATION.md)
- [Troubleshooting](../docs/TROUBLESHOOTING.md)
