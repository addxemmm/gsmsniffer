# GSM-SNIFFER 2.1 · Go laboratory console

[English](README.md) | [简体中文](README.zh-CN.md)

A Go standard-library management backend with an embedded bilingual Web console
and a versioned REST API for a shielded GSM laboratory. Default `demo` mode
generates synthetic observations and never accesses RF hardware; `shielded`
mode is explicitly selected and drives `gr-gsm` / `tshark` against owned test
devices. Identities are permanently masked and SMS observations are event-only
(no plaintext bodies are retained or exported).

> **Safety and scope:** Use only owned test SIMs and terminals in an
> effectively RF-shielded room or enclosure. Do not connect to or collect public
> mobile networks or third-party communications. Confirm physical shielding,
> device ownership and site conditions before any RF job.

**Current release:** `2.1` · single Docker Hub tag
`addxemmm/gsmsniffer:2.1` (complete image with gr-gsm/tshark) · frontend and
same-origin API `18083` · API-only backend `8083` · `restart: "no"`, no boot
startup and no automatic jobs.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Modes and provenance](#modes-and-provenance)
- [Web console and workflow](#web-console-and-workflow)
- [API overview](#api-overview)
- [Data and retention](#data-and-retention)
- [Authentication and network exposure](#authentication-and-network-exposure)
- [Deployment overlays](#deployment-overlays)
- [Testing and verification](#testing-and-verification)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Publication and licensing](#publication-and-licensing)

## Features

- **Scan-first workflow.** Scan frequencies first, select a returned channel
  row, then explicitly start an IMSI or SMS capture on that channel. Running
  scans are visible but not selectable; cleared, failed or legacy unlinked
  frequencies cannot authorize a capture.
- **Bounded single-task execution.** One job runs at a time; duration is
  bounded by `GSMSNIFFER_MAX_DURATION_SECONDS` (default `300`, max `3600`).
  Cancellation stops only the job's own process group. Startup creates no job.
- **Privacy by construction.** IMSIs/identities are permanently masked; SMS
  observations contain redacted events only, never message bodies. There is no
  unmask or raw-export endpoint.
- **Embodied provenance.** Each observation carries `source=demo|shielded|unknown`
  independent of the current mode, so historical demo data is never mistaken
  for laboratory reception.
- **Two listeners, one manager.** Web console and same-origin `/api/v1` on
  `18083`; API-only backend on `8083` (no HTML). Both are enabled by default,
  share authentication and bind host loopback by default.
- **Optional bearer authentication.** No configured token means anonymous
  access and automatic console connection; a valid token (≥32 non-whitespace
  characters) requires login; malformed configured credentials fail startup.
- **Hardened container.** Non-root UID `10001`, read-only root filesystem,
  no capabilities, no privileged mode, no host networking and no USB mapping in
  the default Compose; `restart: "no"`.
- **Single complete image.** `addxemmm/gsmsniffer:2.1` includes gr-gsm/tshark;
  demo and shielded modes use the same image, selected by deployment overrides.
- **Clean publication.** Only project-owned Go code, embedded assets and docs
  are allowlist-exported; legacy logs, captures, images, PDFs and Git history
  are excluded.

## Architecture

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
tools and firmware retain their own licenses and safety obligations.

## Requirements

| Component | Requirement |
|---|---|
| Server | Linux host with Docker Engine + Compose v2 (`linux/amd64` image) |
| Ports | Host `18083` and `8083` free (both default to loopback) |
| Demo | No SDR, no USB mapping, no hardware access |
| Shielded | Owned SDR (e.g. BlackSDR/USRP B210 with validated UHD 4.1 firmware) + explicit reviewed USB/overlay config |
| Data | Persistent volume mounted at `/var/lib/gsmsniffer` |
| Development | Go 1.26; optional Python 3 and Node for script tests |

## Quick start

No token is required for a trusted local deployment. Every command that touches
Docker or RF runs on the Linux server; never commit `.env`, tokens, firmware or
private data.

### 1. Start the default demo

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

Prebuilt image:

```bash
export GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1
docker compose -f deploy/docker/compose.yml pull
docker compose -f deploy/docker/compose.yml up -d --no-build
```

### 2. Run the scan-first workflow

1. Open **Scan workspace**, select `GSM900` or `DCS1800`, set a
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
rejected by the backend.

### 3. Optional authentication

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
For detailed commands and boundaries see [docs/CONFIGURATION.md](docs/CONFIGURATION.md)
and [docs/DEPLOY.md](docs/DEPLOY.md).

### 4. Local development

```bash
# Go 1.26; no Node build step is required.
export GSMSNIFFER_ADDR=127.0.0.1:18083
export GSMSNIFFER_API_ADDR=127.0.0.1:8083
go test ./...
go run ./cmd/server
```

Stop and remove the deployment without deleting data:
`docker compose -f deploy/docker/compose.yml down` (never add `-v` unless data
deletion is intended).

## Configuration

Key deployment variables (full reference with defaults and validation:
[docs/CONFIGURATION.md](docs/CONFIGURATION.md)):

| Variable | Default | Meaning |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | Container UI + same-origin API address (`GSMSNIFFER_BIND` sets host bind, default `127.0.0.1`) |
| `GSMSNIFFER_API_ADDR` | `:8083` | Container API-only address (`GSMSNIFFER_API_BIND` host bind) |
| `GSMSNIFFER_PORT` / `GSMSNIFFER_API_PORT` | `18083` / `8083` | Host ports; must differ |
| `GSMSNIFFER_MODE` | `demo` | `demo` synthetic or explicit `shielded` |
| `GSMSNIFFER_TOKEN` | empty | Optional inline bearer token (≥32 non-whitespace chars); empty = anonymous |
| `GSMSNIFFER_TOKEN_FILE` | empty | Optional token file; takes precedence; loaded via `compose.auth.yml` |
| `GSMSNIFFER_DATA_DIR` | `/var/lib/gsmsniffer` | Persistent state directory |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | Job duration cap, `1..3600` |
| `GSMSNIFFER_DEVICE_ARGS` | empty | Shielded receiver args, e.g. `uhd,type=b200,serial=SERIAL` |
| `GSMSNIFFER_RX_GAIN` | `24` | Receive gain `0..76` dB |
| `GSMSNIFFER_PPM` | `0` | Integer PPM correction `-200..200` |
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | Image reference |
| `GSMSNIFFER_USB_BUS_PATH`, `GSMSNIFFER_UHD_IMAGES_PATH` | required for BlackSDR overlay | USB bus directory and validated read-only firmware directory |

## Modes and provenance

| Mode | Behavior | Hardware |
|---|---|---|
| `demo` (default) | Returns explicitly synthetic observations; every record has `source=demo`. UI shows a DEMO banner; no RF check is performed. | None required; no USB mapping |
| `shielded` (opt-in) | Runs `grgsm_scanner` for scans and `grgsm_livemon_headless` + `tshark` for captures; real empty results are allowed and returned as empty. | Only owned, shielded devices with reviewed deployment; dependency presence is not hardware validation |

`GET /api/v1/capabilities` reports installed binaries and `rf_validated:false`.
The manager retains at most **100 jobs** and **1,000 observations**; previously
running jobs are marked failed after restart and never restarted automatically.
A `source=unknown` record is legacy/unverified provenance, not current RF proof.

## Web console and workflow

| Panel | Contents |
|---|---|
| Overview | Runtime mode, active task, uptime, version, serialized job history with stop control for active jobs |
| Scan workspace | Step 1 band + duration + shielding ack scan; Step 2 live frequency results with band/frequency/ARFCN/cell/LAC/MCC/MNC/power, scan-batch filter and IMSI/SMS selection; Step 3 read-only capture parameters, mode, duration, ack, results and stop button |
| Observations | Paginated observations by kind (`frequencies`, `imsi`, `sms`) with `source` column; clear all observations with confirmation |
| API help | Endpoint summary and response envelope guidance |

Header controls: language (English/Chinese), theme, connection status, token input,
connect/disconnect and manual refresh. Polling runs every 5 s while visible,
aborts on hide, uses a 15 s request timeout and never triggers mutations.

Full walkthrough, observation interpretation and cleanup:
[docs/USAGE.md](docs/USAGE.md).

## API overview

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
| GET | `/api/v1/auth` | Public auth mode: `data.required` |
| GET | `/api/v1/status` | Mode, version, revision, uptime, active job |
| GET | `/api/v1/capabilities` | Bands, kinds, limits, binary presence, `rf_validated:false` |
| GET/POST | `/api/v1/jobs` | Latest 100 jobs; create one bounded job |
| GET/DELETE | `/api/v1/jobs/{id}` | Job detail; cancel/stop active job |
| GET | `/api/v1/frequencies` | Selectable scan result catalog (no query parameters) |
| GET/DELETE | `/api/v1/observations` | Paginated redacted observations (`kind`, `limit` 1–500, `offset`); clear all |
| GET | `/api/v1/openapi.json` | OpenAPI 3.0 schema |

Examples (add `-H "Authorization: Bearer $TOKEN"` when auth is enabled):

```bash
API=http://127.0.0.1:8083/api/v1

# 1. Scan one band
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'

# 2. Inspect selectable frequency results
curl --fail "$API/frequencies" | jq .

# 3. Capture on a selectable row (use its scan_job_id/band/frequency_mhz)
curl --fail-with-body -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex scan job id>","duration_seconds":60,"shielded_ack":true}'

# 4. Read observations and tasks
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

Complete contract: [docs/API.md](docs/API.md), [docs/api/openapi.json](docs/api/openapi.json)
and [postman/README.md](postman/README.md).

## Data and retention

| Item | Behavior |
|---|---|
| State file | `${GSMSNIFFER_DATA_DIR}/state.json`, written via temp file + rename; bounded size; malformed/oversized state rejected on load |
| Jobs | Latest **100**; after restart previously running jobs become failed, never restarted |
| Observations | Latest **1,000**; catalog deduplicated per scan/channel within retained observations; cleared observations invalidate selected frequencies |
| Identity | Permanently masked; no raw/unmask endpoint or export |
| SMS | Event metadata only; message body not requested/stored/exported |
| Retention | No database transactions or disaster recovery; back up privately after stopping jobs/service |
| Cleanup | Stop the job first; `DELETE /api/v1/observations` clears observations; removing the data volume is a separate deliberate action |

## Authentication and network exposure

- **Anonymous mode:** `GSMSNIFFER_TOKEN_FILE` unset and `GSMSNIFFER_TOKEN` unset
  or empty. The console auto-connects; every client able to reach either port
  can read/delete observations and create/cancel jobs. Use only on a trusted,
  restricted LAN.
- **Token source precedence:** a configured token file takes precedence over the
  environment token. A configured missing/unreadable/empty file or invalid
  non-empty token fails startup. Disable auth intentionally by removing
  `compose.auth.yml`, unsetting/emptying the env token and recreating while
  retaining the data volume.
- **Network binding:** default Compose publishes both ports to host loopback
  `127.0.0.1`. For trusted LAN usage, set `GSMSNIFFER_BIND=0.0.0.0` and
  `GSMSNIFFER_API_BIND=0.0.0.0` explicitly; the console permits HTTP token
  submission only on loopback or literal RFC1918 private IPv4 addresses or HTTPS.
  HTTP is cleartext for tokens and data — never forward these ports to the
  Internet. Prefer SSH tunnels or a TLS proxy for remote access.
- **Redaction:** masking and SMS event-only design are not optional modes.

See [SECURITY.md](SECURITY.md) and [docs/DEPLOY.md](docs/DEPLOY.md).

## Deployment overlays

| File | Purpose |
|---|---|
| `deploy/docker/compose.yml` | Base: demo default, loopback ports, non-root, read-only root, no USB, `restart: "no"` |
| `deploy/docker/compose.auth.yml` | Optional file-secret token mount (`GSMSNIFFER_TOKEN_PATH`) |
| `deploy/docker/compose.shielded.yml` | Opt-in rootful Linux template: `user 0:0`, `NET_RAW`, USB bus exposure, separate `shielded_data` volume; used with `compose.yml` |
| `deploy/docker/compose.blacksdr.yml` | Reviewed BlackSDR/B210 USB integration: `shielded` mode, explicit `GSMSNIFFER_DEVICE_ARGS`, selected USB bus bind, read-only validated UHD firmware bind, `shielded_data` volume; use with `compose.yml`, not `compose.shielded.yml` |
| `deploy/docker/compose.api.yml` | Compatibility no-op overlay (API listener is already enabled by base) |

Physical RF operation and firmware compatibility must be reviewed and accepted
separately; deploying these files does not prove shielding, hardware usability
or reception. See [docs/DEPLOY.md](docs/DEPLOY.md).

## Testing and verification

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

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401` on API/console | Token required: send Bearer token / enter token in console; verify `/api/v1/auth` |
| Startup exits immediately | Invalid configured token/file (<32 chars, missing/unreadable/empty), invalid mode or duration, or port bind failure |
| `8083` has no page (`404 /`) | Intended: API-only listener; use `:18083` for the console |
| Console loaded but shows disconnected | Token required or wrong; enter token and connect; check server logs |
| `POST /jobs` `409` | Another task is running; wait or cancel it first |
| Capture rejected / `scan_job_id` error | Selected frequency not selectable, different runtime mode, cleared/failed scan or legacy row; run a new scan and select again |
| Scan returns empty results | No control channel decoded in that interval (normal possibility in shielded lab); not proof of failure or permission to fabricate |
| `shielded` shows dependency errors | Missing binaries in image or broken runtime; check capabilities and logs |
| Health fails | Run `gsmsniffer healthcheck`, check listeners/ports; health is liveness only |
| Data gone after `down -v` | Volume was deleted; never use `-v` unless intended; restore private backup |

Full guide: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Shortest demo and authentication path |
| [docs/USAGE.md](docs/USAGE.md) | Console, scan-first workflow, API examples, observation interpretation, cleanup |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Environment variables, token rules, limits, Compose overlays |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, task flow, provenance, retention and trust boundaries |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Symptom matrix, logs, safe recovery, FAQ |
| [docs/DEPLOY.md](docs/DEPLOY.md) | Safe defaults, authentication, LAN HTTP, BlackSDR/shielded integration, upgrade and rollback |
| [docs/API.md](docs/API.md) · [OpenAPI](docs/api/openapi.json) · [Postman](postman/README.md) | API contract, schema and collection usage |
| [docs/WEB_UI.md](docs/WEB_UI.md) | Console workflow and LAN/transport rules |
| [docs/TESTING.md](docs/TESTING.md) | Automated, UI, container and physical acceptance scope |
| [docs/MIGRATION.md](docs/MIGRATION.md) | Breaking 2.x migration and clean-source policy |
| [docs/RELEASING.md](docs/RELEASING.md) · [CHANGELOG.md](CHANGELOG.md) | Publication workflow and history |
| [docs/releases/2.1.md](docs/releases/2.1.md) · [2.0.0](docs/releases/2.0.0.md) | Dated acceptance records (historical evidence) |
| [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [NOTICE.md](NOTICE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Contribution, security, provenance and third-party terms |
| [docs/README.md](docs/README.md) | Complete documentation index |

Live documentation already linked: [Quick start](docs/QUICKSTART.md) ·
[Usage](docs/USAGE.md) · [Deployment](docs/DEPLOY.md) · [API](docs/API.md) ·
[Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) ·
[Releasing](docs/RELEASING.md).

## Publication and licensing

Current release uses exactly one Docker Hub tag, **`addxemmm/gsmsniffer:2.1`**,
including gr-gsm/tshark. Exact source revisions and image digests are recorded
in release evidence rather than additional image tags. `2.0.0` is a historical
breaking modernization record, not current deployment guidance.

Project-owned management code, UI and docs are MIT ([LICENSE](LICENSE)) unless
noted; bundled gr-gsm/tshark/GNU Radio/UHD/system packages and firmware retain
their own licenses and source obligations. Never relabel unverified legacy code
as MIT. See [NOTICE.md](NOTICE.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and [docs/RELEASING.md](docs/RELEASING.md).
