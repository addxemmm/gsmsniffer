# Operator's guide — gsmsniffer 2.1

[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

This guide walks through the Web console and `/api/v1` API: access, the
scan-first workflow, observation interpretation, API call sequences, limits and
safe cleanup. Exact schemas live in [API.md](API.md); deployment in
[DEPLOY.md](DEPLOY.md).

> **Safety:** Use only owned test SIMs and terminals inside an effectively
> shielded room or enclosure. Never operate in an open environment and never
> collect public-network or third-party communications.

## 1. Access and modes

| Item | Default | Notes |
|---|---|---|
| Console + same-origin API | `http://HOST:18083` | Bilingual embedded UI; supports token entry and auto-connect in anonymous mode |
| API-only backend | `http://HOST:8083/api/v1` | No HTML (`/` → `404`); shares manager and auth |
| Health probes | `/healthz`, `/readyz` | Unauthenticated, HTTP liveness only; never proof of RF readiness |
| Auth mode | `GET /api/v1/auth` | Public, returns only `data.required` |
| Mode | `GSMSNIFFER_MODE=demo` (default) | `demo` synthetic; `shielded` explicit laboratory integration |

- **Anonymous mode** (no token file, token env unset/empty): console connects
  automatically. Any client able to reach either management port can read/clear
  observations, create/cancel jobs and change task state. Use only on a trusted,
  restricted LAN.
- **Token mode:** enter the token in the console connection card
  (`Console connection` → `Bearer token` → `Connect`). API clients send
  `Authorization: Bearer TOKEN`. Tokens live only in page memory and are cleared
  on disconnect/refresh. A configured invalid token or missing/empty token file
  fails startup and never falls back to anonymous.
- Browser HTTP token entry is allowed only on loopback, literal RFC1918 IPv4
  addresses, or HTTPS. A hostname resolving to a private address is not
  automatically trusted; use the private IP or HTTPS/SSH tunnel.

```bash
API=http://HOST:8083/api/v1
AUTH=()                      # in token mode:
# AUTH=(-H "Authorization: Bearer TOKEN")
```

## 2. Deploy and verify first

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
No job starts automatically at deploy or restart.

## 3. Web console tour

Header: language switch (English/Chinese), theme toggle, connection status.
Sidebar panels: **Overview**, **Scan workspace**, **Observations**, **API help**.

| Panel | What it shows |
|---|---|
| Overview | Runtime mode (`DEMO`/`SHIELDED`), mode note, active task, uptime, version, capabilities and serialized job-history table with stop button for active jobs |
| Scan workspace | The three-step workflow, active-task status/stop control, job forms and live results |
| Observations | Type selector (`Frequencies`, `IMSI`, `SMS`), total count, paginated table (100 per page) with a `source` column, and **Clear all observations** |
| API help | Route summary, auth header example and envelope description |

The console polls every 5 seconds while the tab is visible and stops when
hidden; requests time out after 15 seconds. Polling is read-only. Destructive
actions (stop task, clear observations) require confirmation.

## 4. Scan-first workflow (console)

### Step 1 — Scan frequencies

In **Scan workspace → 1 · Scan frequencies**:

1. Choose `GSM900` or `DCS1800`.
2. Set duration (seconds). The server cap is `GSMSNIFFER_MAX_DURATION_SECONDS`
   (default `300`, maximum `3600`); the UI default is 60 seconds.
3. Check the shielding acknowledgment (owned/authorized devices inside a
   verified shielded room/enclosure). `shielded_ack:true` is mandatory.
4. Click **Start frequency scan**. One task runs at a time; the active-task stop
   button stays available.

Scan results stream into the frequency table. In demo mode the banner states
`DEMO`; those rows are synthetic. In shielded mode real results appear as
frequencies are decoded; zero results simply mean no channel was decoded in that
interval.

### Step 2 — Select a returned frequency

The results table lists band, frequency (MHz), ARFCN, cell ID, LAC, MCC, MNC,
power (dBm), timestamp and source. Use **Scan batch** to filter by
`scan_job_id`.

- While a scan is `running`, its frequencies are visible but their IMSI/SMS
  buttons are disabled (`selectable:false`).
- After the scan is `finished` or `cancelled`, click **IMSI** or **SMS** on a
  selectable row. Band, frequency and source scan job are filled in
  automatically and are read-only in Step 3.
- Failed, cleared, legacy-unlinked or mode-mismatched rows are not selectable.
  If observations are cleared or the selection becomes invalid, the UI reports
  the selection expired and asks you to scan/select again.

### Step 3 — Explicit capture

1. Confirm the selected band/frequency and choose scan type `IMSI` or `SMS`.
2. Set duration and re-check the shielding acknowledgment.
3. Click **Start IMSI / SMS scan**. Results for the selected channel appear in
   **Scan results for the selected frequency** under the same workspace; the
   stop control remains available.
4. Wait for completion or stop the task. Only then can you select the other mode
   from the same frequency row; nothing starts automatically.

## 5. Observations

### Field reference

| Kind | Fields | Meaning |
|---|---|---|
| `frequencies` | `timestamp`, `arfcn`, `frequency_mhz`, `cell_id`, `lac`, `mcc`, `mnc`, `power_dbm`, `band`, `job_id`, `source` | Decoded frequency/cell observation from a scan |
| `imsi` | `timestamp`, `identity` (masked), `arfcn`, `frequency_mhz` (when applicable), `job_id`, `source` | Masked identity observation from an IMSI capture |
| `sms` | `timestamp`, `identity` (masked), `text` (redacted event), `job_id`, `source` | Event-only SMS observation; original message bodies are not retained/exposed |

- `source` is fixed at creation: `demo` = synthetic, `shielded` = shielded
  runtime, `unknown` = unverified legacy state. Never treat old `demo` or
  `unknown` records as hardware results.
- `band`/`job_id` may be absent on older unlinked history; such frequency rows
  cannot authorize captures until a new scan provides linkage.
- Observations are paginated (`limit` 1–500 default 100, `offset` ≥0). Storage
  retains the latest 1,000 observations and 100 jobs.
- `DELETE /api/v1/observations` (or **Clear all observations**) permanently
  deletes all observations; it does not delete job history, but clearing
  invalidates the current frequency selection. Ask/confirm before using it.

## 6. API call sequence

All responses use the standard envelope
`{"code":"ok","message":"...","data":...,"request_id":"..."}`. Use HTTP status
as the primary signal; keep `request_id` when reporting problems.

```bash
API=http://127.0.0.1:8083/api/v1
# AUTH=(-H "Authorization: Bearer TOKEN") when authentication is enabled

# 1. Check auth, status and capabilities
curl -fsS "$API/auth" | jq .
curl -fsS "${AUTH[@]}" "$API/status" | jq .data
curl -fsS "${AUTH[@]}" "$API/capabilities" | jq .data

# 2. Start one scan
JOB=$(curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}' \
  | jq -r .data.id)

# 3. Poll until finished or cancelled
curl -fsS "${AUTH[@]}" "$API/jobs/$JOB" | jq '{state:.data.state,error:.data.error}'

# 4. Read the selectable catalog and pick one row
curl -fsS "${AUTH[@]}" "$API/frequencies" \
  | jq '.data.items[] | select(.selectable) | {scan_job_id,band,frequency_mhz,power_dbm,source}'

# 5. Start a capture using that row (replace the three values)
curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex>","duration_seconds":60,"shielded_ack":true}'

# 6. Inspect observations
curl -fsS "${AUTH[@]}" "$API/observations?kind=imsi&limit=100&offset=0" | jq .data
curl -fsS "${AUTH[@]}" "$API/observations?kind=sms&limit=100&offset=0" | jq .data
```

Notes:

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

## 7. Mode and deployment checks

- `demo`: no SDR mapping, safe for UI/API evaluation only. Synthetic rows are
  never a measurement result. UI shows DEMO banner; `capabilities.rf_validated`
  is always `false`.
- `shielded`: requires SDR tools (`grgsm_scanner`,
  `grgsm_livemon_headless`, `tshark` — included in the 2.1 image) and hardware
  deployment overrides reviewed in [DEPLOY.md](DEPLOY.md). `device_args`,
  `rx_gain` and `ppm` come from deployment environment, not HTTP jobs.
- Check capability binaries with `GET /api/v1/capabilities`; their presence does
  not prove device access or shielding.
- The UI/data remain valid after switching modes only per-record `source`;
  verify each record's `source` before drawing conclusions.

## 8. Stop, cleanup and data

- Stop a running job from the workspace/overview stop button or
  `DELETE /api/v1/jobs/{id}`. Only Manager-owned process groups are signalled.
- Clear observations with the confirmation action or
  `DELETE /api/v1/observations`. Jobs history is separate.
- Stop the service with `docker compose -f deploy/docker/compose.yml down`
  (no `-v` unless deleting data is intended). The data volume holds
  `state.json`; backup privately after stopping jobs/service if needed.
- The container has `restart: "no"`: after a host/Docker reboot, start it
  manually; no jobs are created automatically.
- Never mount the whole `/dev` tree, use host networking or publish these
  management ports to the Internet.

## 9. Verification checklist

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
