# Troubleshooting and FAQ — gsmsniffer 2.1

[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

Start with read-only evidence. Never delete the data volume or repeatedly
recreate containers to "reset" a fault. Host and RF commands run only on the
server; RF experiments require owned devices and effective shielding.

## 1. First-response checks

```bash
# Host
docker compose -f deploy/docker/compose.yml ps
docker compose -f deploy/docker/compose.yml logs --tail=150
docker inspect --format '{{.State.Status}} {{.State.Health.Status}} {{.HostConfig.RestartPolicy.Name}}' \
  "$(docker compose -f deploy/docker/compose.yml ps -q gsmsniffer)"

# Container (replace CONTAINER with the actual container name/ID)
docker exec CONTAINER /usr/local/bin/gsmsniffer version
docker exec CONTAINER /usr/local/bin/gsmsniffer healthcheck
docker exec CONTAINER cat /var/lib/gsmsniffer/state.json   # contains observation metadata; inspect privately

# Listener / API checks
curl -i -sS http://127.0.0.1:18083/healthz
curl -i -sS http://127.0.0.1:8083/healthz
curl -i -sS http://127.0.0.1:18083/api/v1/auth
curl -i -sS http://127.0.0.1:8083/api/v1/status
```

Add `-H "Authorization: Bearer TOKEN"` to management calls when authentication
is configured. Health is liveness only; it does not prove RF access, shielding
or successful reception.

## 2. Startup failures

| Symptom | Cause | Action |
|---|---|---|
| Container exits; log says token length/characters | `GSMSNIFFER_TOKEN` or token file has <32 non-whitespace chars, or file empty/missing/unreadable | Provide a valid ≥32 non-whitespace random token; check ownership for UID 10001 (`chown 10001:10001`, `0400`). Startup intentionally fails rather than anonymous |
| Container exits; invalid mode | `GSMSNIFFER_MODE` not `demo` or `shielded` | Fix Compose/env value |
| Container exits; duration error | `GSMSNIFFER_MAX_DURATION_SECONDS` not integer `1..3600` | Fix value (default 300) |
| Container exits; receiver parameter error | `GSMSNIFFER_RX_GAIN` not finite `0..76`, `GSMSNIFFER_PPM` not integer `-200..200`, or `GSMSNIFFER_DEVICE_ARGS` >512 bytes/control characters | Correct receiver deployment settings; these are not HTTP parameters |
| Container exits; address in use | Host ports conflict or container addresses bad | Check `ss -ltnp` for `18083`/`8083`; override `GSMSNIFFER_PORT`/`GSMSNIFFER_API_PORT` and set distinct values |
| Token file mount error in Compose | `compose.auth.yml` requires `GSMSNIFFER_TOKEN_PATH` absolute path; file must exist | Set the variable and verify path/permissions; do not point to a directory |
| BlackSDR overlay refuses to start | Missing `GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_USB_BUS_PATH` or `GSMSNIFFER_UHD_IMAGES_PATH`, or paths absent | Required host paths must exist; firmware must contain `usrp_b210_fpga.bin`, `usrp_b200_fw.hex`, `usrp_b200_bl.img` and be readable by UID 10001 |
| Compose creates an empty firmware dir | `bind.create_host_path` disabled for firmware; wrong path | Fix the path; never let Compose create placeholder firmware |

## 3. Access, auth and network

| Symptom | Cause | Action |
|---|---|---|
| `/api/v1/status` returns `401 unauthorized`, `WWW-Authenticate: Bearer realm="gsmsniffer"` | Authentication is configured and header missing/wrong | Enter the same token in the console (`Console connection` → `Bearer token`) or send `Authorization: Bearer TOKEN`; check `GET /api/v1/auth` for `required` |
| Console stays disconnected | Token required or wrong; or server offline | Check auth dialog error and server logs; reload after token change |
| `/` on `8083` returns `404` | API-only listener serves no HTML | Use `http://HOST:18083` for the console; APIs are on both origins |
| Token missing/unexpected after restart | Env/Compose values changed or `compose.auth.yml` omitted; or `GSMSNIFFER_TOKEN` still set in `.env` | Inspect `docker compose ... config` and container env (do not print secret in shared logs); use file token via `compose.auth.yml`; empty env token does not disable a token file |
| `403 origin_forbidden` | Browser/API request carried a non-same-origin `Origin` header | Access console via its own origin; do not send cross-origin requests to the API |
| Cannot use token over HTTP to a LAN hostname | Console only allows HTTP token submission for loopback/literal RFC1918 IPv4 or HTTPS | Use the server's private IPv4, or HTTPS / SSH tunnel |
| Login works from server but not LAN | Host bindings still loopback | Explicitly set `GSMSNIFFER_BIND=0.0.0.0` and `GSMSNIFFER_API_BIND=0.0.0.0`, recreate; restrict ingress and never forward to the Internet |
| `18083`/`8083` not reachable from remote | Loopback-only by design | Use `ssh -L 18083:127.0.0.1:18083 USER@HOST`, or reviewed LAN binding + firewall restrictions |

## 4. Jobs, selection and capture

| Symptom | Cause | Action |
|---|---|---|
| `POST /api/v1/jobs` returns `409 busy` | A job is already running | Wait for finish or `DELETE /api/v1/jobs/{id}`; check `GET /api/v1/status` |
| `400 invalid_request` missing acknowledgment | `shielded_ack` is not `true` | Explicitly confirm ownership + shielding; it is mandatory and not inferred |
| `400 invalid_request` frequency or field error | Frequency outside GSM900 925.2–959.8 or DCS1800 1805.2–1879.8, not on 0.2 MHz step, duration out of range, kind/mode invalid, or fields mixed | Use the scan-first flow; capture needs a selectable row's exact values; remove scan-only fields from capture and vice versa |
| `404 not_found` job | Wrong/unknown/canonical job ID | Use the 32-hex lowercase job ID from a listing or create response |
| `404`/`400` capture using a frequency | Selected row is from a running, failed or cleared scan, belongs to another runtime mode, or is a legacy unlinked observation | Run a new scan, wait until finished/cancelled, select a `selectable:true` row |
| Capture button disabled / "selection expired" | A scan is running, observations were cleared, selection no longer selectable, or token/connection missing | Finish/stop the scan; refresh frequencies; after clearing observations run a new scan |
| Job ends `failed` with dependency error | Required binary missing or process exited before deadline | Check `GET /api/v1/capabilities` and `docker compose logs`; only the shipped `2.1` image includes gr-gsm/tshark |
| Scan finishes with zero frequencies | No decodable channel was observed in that interval (or shielded hardware not effective) | This is a real result; verify band/antenna/shielding/hardware separately. Do not expect synthetic rows in `shielded` |
| Job duration or no finish | Duration limit reached or task crosses deployment changes | Enforce small durations first; poll `GET /api/v1/jobs/{id}`; cancel explicitly |
| After restart old running job is `failed` | Manager deliberately does not resume jobs | Expected; create a new bounded job after verifying hardware |
| `DELETE /api/v1/jobs/{id}` returns job still running briefly | Cancellation sends TERM, waits, then group KILL | Poll until state becomes cancelled/failed; do not start conflicting jobs |

## 5. Observations, demo and hardware

| Symptom | Cause | Action |
|---|---|---|
| Observations show `source=demo` / DEMO banner | Service is in default `demo` mode | Expected synthetic data. For real operation use reviewed `shielded` deployment; do not present demo data as measurements |
| Observations show `source=unknown` | Older/unverified retained state | Run a new scan/capture; use source per record, not the current mode |
| IMSI appears masked | Permanent privacy design; no unmask endpoint | Use the masked identity only; never attempt to reconstruct raw identities |
| SMS text missing/redacted | Event-only SMS design; plaintext bodies are not stored/requested | Record counts/events only; do not expect message content |
| SMS capture mode shows no message text but other fields | Same as above | Intended; observe kind/timestamp/identity/source |
| Capture frequency range vs actual SDR coverage | Backend validates band/range steps; SDR/driver coverage is separate | Confirm hardware and antenna support; don't bypass by editing docs/manual calls |
| Capabilities lists binaries false | Wrong image or missing dependencies | Use the single complete `addxemmm/gsmsniffer:2.1` image; check logs |
| BlackSDR/USRP not detected | USB bus path/serial wrong, firmware set mismatch, device busy, power/USB3 | Verify explicit `GSMSNIFFER_DEVICE_ARGS` serial (`uhd,type=b200,serial=...`), USB bus path, validated UHD 4.1 firmware dir and that no other LTE/GSM process owns the device. Do not probe a busy radio |

## 6. Data, cleanup and upgrades

| Symptom | Cause | Action |
|---|---|---|
| Observations/jobs disappeared after `down -v` | Volume was deleted | Never use `-v` unless deletion is intended; restore private backup if available |
| State file rejected at startup | Malformed/oversized (`>2 MiB`) state | Stop service, back up the file privately, inspect or start with a fresh data directory intentionally; do not silently ignore errors |
| Selected frequency invalid after clearing | Catalog is derived from retained scan observations | Run a new scan; clearing is irreversible |
| Mode changed and old records appear mixed | Per-record `source` preserves history | Do not assume all records match the current mode; filter by source |
| Token rotation required | Token is read at startup (file preferred) | Replace token file content, restart service, update browser/API clients; release ownership back to 10001 |
| Upgrade/rollback needed | Current tag is `addxemmm/gsmsniffer:2.1` | Follow [DEPLOY.md](DEPLOY.md): record digest/backup, pull confirmed tag/digest, stop old container, recreate with the same reviewed overlays, smoke demo first, restore previous digest on failure |

## 7. Error codes and envelope

All JSON responses use:

```json
{"code":"ok","message":"...","data":{},"request_id":"32-hex"}
```

`X-Request-ID` matches `request_id`. Use HTTP status as the primary signal.
Keep `request_id` when reporting issues; never publish tokens or raw captures.

| HTTP | `code` examples | Meaning |
|---:|---|---|
| 200/202 | `ok`, `accepted` | Success / accepted job |
| 400 | `invalid_request`, `invalid_json` | Malformed JSON, unknown field, invalid parameters |
| 401 | `unauthorized` | Missing/invalid bearer token |
| 403 | `origin_forbidden` | Cross-origin management request |
| 404 | `not_found` | Unknown route/job |
| 405 | `method_not_allowed` | Wrong method, see `Allow` |
| 409 | `busy` | Another job is active |
| 413 | `payload_too_large` | JSON body exceeds limit |
| 415 | `unsupported_media_type` | `Content-Type` not `application/json` |
| 500 | `internal_error` | Internal operation failed |
| 503 | `unavailable` | Required runtime or dependency unavailable |

## 8. FAQ

**Does the service start a scan on boot?**
No. Startup and container restart create no jobs.

**Can I enter a frequency manually for capture?**
No. Capture must reference a `selectable:true` row from a finished or cancelled
scan in the current runtime mode via `scan_job_id`, `band` and `frequency_mhz`.

**Why can't I select a frequency while scanning?**
Running scans remain visible with `selectable:false`; wait until finished or
cancelled.

**What happens to the selection after I clear observations?**
The selection becomes invalid; the UI notifies and requires a new scan.

**Where is the SMS content?**
It is not collected, stored or exported. Only redacted event observations with
timestamp/source/kind are kept.

**Is `demo` safe? Does it touch my SDR?**
Default Compose has no USB mapping, no capabilities and no host network; demo
generates synthetic observations and never opens RF hardware.

**Can I run a real scan in the same container?**
Only after an explicitly reviewed shielded deployment with appropriate device
access and owned, shielded hardware. Do not combine generic and BlackSDR
overlays.

**How many observations/jobs are kept?**
At most 1,000 observations and 100 jobs in `state.json`; older entries are
evicted.

**Why is the console rejecting my HTTP token over a hostname?**
Browser token submission over HTTP is only permitted for loopback or literal
RFC1918 IPv4 hosts, or HTTPS. Use the private IP address or HTTPS/SSH tunnel.

**Is an empty scan a failure?**
No. In shielded mode an empty result means no channel was decoded in the
bounded interval. Verify shielding, band, antenna, gain and hardware separately.
