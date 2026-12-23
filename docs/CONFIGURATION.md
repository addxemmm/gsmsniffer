# Configuration reference — gsmsniffer 2.1

[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

This page lists all runtime and Compose settings, token resolution, limits,
ports and storage behavior. Deployment procedures remain in
[DEPLOY.md](DEPLOY.md); API fields remain in [API.md](API.md).

## 1. Configuration sources

- Compose reads `.env` automatically if present (`--env-file .env` is
  equivalent); `.env.example` lists supported deployment variables. Never commit
  `.env` or token files.
- `deploy/docker/compose.yml` sets container environment defaults and maps host
  ports; overlays (`compose.auth.yml`, `compose.shielded.yml`,
  `compose.blacksdr.yml`) change only the listed fields.
- The Go server reads environment variables at startup only. Configuration is
  not hot-reloaded; recreate the container after changes.
- Container configuration is deliberately independent of HTTP job requests.
  `DEVICE_ARGS`, `RX_GAIN`, `PPM` and mode cannot be changed by API clients.

## 2. Runtime environment variables

| Variable | Default | Validation / behavior |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | Container listen address for console + same-origin API. Compose sets it; host bind is `GSMSNIFFER_BIND` |
| `GSMSNIFFER_API_ADDR` | `:8083` | Container listen address for API-only backend (no HTML) |
| `GSMSNIFFER_MODE` | `demo` | `demo` = synthetic observations, no hardware; `shielded` = explicit laboratory RF runtime. Any other value fails startup |
| `GSMSNIFFER_DATA_DIR` | `./data` outside container; `/var/lib/gsmsniffer` in the image/Compose | Persistent state directory; state file `state.json` |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | Integer `1..3600`; caps every job's `duration_seconds`; invalid fails startup |
| `GSMSNIFFER_DEVICE_ARGS` | empty | Receiver device arguments passed as one argv item (`--args=...`); max 512 bytes UTF-8, no control/format characters; e.g. `uhd,type=b200,serial=SERIAL` |
| `GSMSNIFFER_RX_GAIN` | `24` | Finite number `0..76` dB passed as `-g` to scanner/livemon |
| `GSMSNIFFER_PPM` | `0` | Integer `-200..200` passed as `-p` |
| `GSMSNIFFER_TOKEN` | empty (unset) | Optional inline bearer token. If non-empty, must contain ≥32 non-whitespace characters. Empty/unset with no token file means anonymous |
| `GSMSNIFFER_TOKEN_FILE` | empty | Optional path to a token file; **takes precedence** over `GSMSNIFFER_TOKEN`. Read at startup; read/empty/invalid errors fail startup |
| `GSMSNIFFER_HEALTHCHECK_URL` | empty | Optional override URL for the `gsmsniffer healthcheck` subcommand; default probes both listeners |

### Token resolution

```text
TOKEN_FILE set? ── yes ──► read file (errors fail startup); must be ≥32 non-whitespace chars
        │
        no
        ▼
TOKEN non-empty? ─ yes ──► must be ≥32 non-whitespace chars
        │
        no
        ▼
anonymous access (both listeners). Console connects without login.
Any configured but invalid credential source fails startup; never downgrades.
```

- The file takes precedence even when `GSMSNIFFER_TOKEN` is also set.
- A configured missing/unreadable/empty token file or a non-empty invalid token
  causes startup failure.
- `/healthz`, `/readyz` and `GET /api/v1/auth` remain public; every other
  management route (including `/api/v1/openapi.json`) requires the bearer token
  when configured.
- To switch from token to anonymous intentionally: remove `compose.auth.yml`
  from the command, unset/empty `GSMSNIFFER_TOKEN`, and recreate the same
  Compose project while retaining the data volume. Rotating a token requires
  replacing the file and restarting the service.

## 3. Compose / deployment variables

These are read by Compose or the overlays, not by the Go server directly.

| Variable | Default | Meaning |
|---|---|---|
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | Image reference for pull/build |
| `GSMSNIFFER_BIND` | `127.0.0.1` | Host bind address for console port |
| `GSMSNIFFER_PORT` | `18083` | Host console port → container `18083` |
| `GSMSNIFFER_API_BIND` | `127.0.0.1` | Host bind address for API port |
| `GSMSNIFFER_API_PORT` | `8083` | Host API port → container `8083`; must differ from UI port |
| `GSMSNIFFER_TOKEN_PATH` | required by `compose.auth.yml` | Absolute host path to the token file mounted at `/run/secrets/api_token`; Compose fails if unset |
| `GSMSNIFFER_USB_BUS_PATH` | required by `compose.blacksdr.yml` | Host bus directory (e.g. `/dev/bus/usb/001`) bind-mounted at the same path; `create_host_path: false` |
| `GSMSNIFFER_UHD_IMAGES_PATH` | required by `compose.blacksdr.yml` | Host directory of validated UHD 4.1 firmware, mounted read-only at `/opt/uhd-images`; must contain `usrp_b210_fpga.bin`, `usrp_b200_fw.hex`, `usrp_b200_bl.img` |
| `GSMSNIFFER_MODE` | `demo` (base) | Base default `demo`; overlays may set `shielded` |
| `GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_RX_GAIN`, `GSMSNIFFER_PPM` | empty / `24` / `0` | Passed into container by base Compose; set explicitly for reviewed hardware |
| `GSMSNIFFER_TOKEN` | empty | Passed into container by base Compose; leave empty for anonymous unless intentionally using env token |
| `UHD_IMAGES_DIR` | `/opt/uhd-images` (BlackSDR overlay) | Container firmware directory read by UHD |

Overlay-specific runtime settings and user/permission changes:

- `compose.auth.yml`: mounts the token file secret at `/run/secrets/api_token`
  and sets `GSMSNIFFER_TOKEN_FILE`; retain this file on every recreate.
- `compose.shielded.yml`: rootful Linux template setting `user: "0:0"`,
  `HOME=/tmp`, `cap_drop: [ALL]`, `cap_add: [NET_RAW]`, USB device cgroup rule
  `c 189:* rwm`, `/dev/bus/usb` volume and separate `shielded_data` volume.
- `compose.blacksdr.yml`: keeps non-root UID `10001`, adds `NET_RAW` and the
  same device cgroup rule, mounts only the selected USB bus directory and
  read-only firmware, and uses the separate `shielded_data` volume. Use it with
  `compose.yml`, **not** with `compose.shielded.yml`.
- `compose.api.yml`: empty compatibility overlay; the base already enables
  `8083`.

## 4. Limits and bounds

| Limit | Value | Notes |
|---|---|---|
| Job duration | `1..GSMSNIFFER_MAX_DURATION_SECONDS` and ≤ `3600` | Server cap default `300`; HTTP `duration_seconds` must be positive |
| Active jobs | `1` | Concurrent create/capture returns `409` |
| Retained jobs | `100` | Restart marks previously running jobs failed; no resume |
| Retained observations | `1,000` | Catalog deduplicated within retained data |
| State file | ≤ `2 MiB` | Larger/malformed state rejected on load; atomic temp+rename writes |
| Job JSON body | `4 KiB` | Unknown fields and trailing content rejected; requires `application/json` |
| Observation page | `limit` `1..500` (default `100`), `offset` ≥ `0` | Unknown/repeated `/observations` query keys return `400`; `/frequencies` accepts no query |
| Token length | ≥ `32` non-whitespace characters | Any configured invalid source fails startup |
| Receiver args | ≤ `512` bytes UTF-8 | No control/format characters |
| RX gain | `0..76` finite | Default `24` dB |
| PPM | `-200..200` integer | Default `0` |
| Capture frequencies | GSM900 `925.2–959.8` MHz; DCS1800 `1805.2–1879.8` MHz, 0.2 MHz step | Must also match a selectable scan result |

## 5. Ports, networking and health

| Port | Service | Default host binding |
|---|---|---|
| `18083/tcp` | Embedded console (`/`) + same-origin `/api/v1` | `127.0.0.1:18083` via `GSMSNIFFER_BIND` / `GSMSNIFFER_PORT` |
| `8083/tcp` | API-only backend (`/api/v1`, `/healthz`, `/readyz`; `/` → `404`) | `127.0.0.1:8083` via `GSMSNIFFER_API_BIND` / `GSMSNIFFER_API_PORT` |

- Host ports must differ if you override them. Compose uses bridge networking
  (not host network), read-only root filesystem, `/tmp` tmpfs, `cap_drop: ALL`,
  `no-new-privileges`, `init: true`, `restart: "no"` and stop grace 15 s.
- `gsmsniffer healthcheck` probes both listeners (`http://127.0.0.1:18083/healthz`
  and `:8083/healthz` by default) unless `GSMSNIFFER_HEALTHCHECK_URL` is set.
  Health/readiness are HTTP liveness only; they do not prove RF readiness.
- Trusted LAN HTTP: set both `GSMSNIFFER_BIND=0.0.0.0` and
  `GSMSNIFFER_API_BIND=0.0.0.0` explicitly; the console only submits tokens over
  HTTP to loopback or literal RFC1918 private IPv4 addresses. Binding all
  interfaces is not an access-control rule. Never forward these ports from the
  Internet. LAN HTTP is cleartext; limit it to trusted segments.
- SSH tunnel example: `ssh -L 18083:127.0.0.1:18083 USER@HOST` (verify host keys
  independently). Prefer SSH tunnels or a TLS proxy for remote access.

## 6. Storage layout

| Path | Notes |
|---|---|
| `/var/lib/gsmsniffer/state.json` (container) | Managed jobs + observations, redacted, atomic writes; bounded 2 MiB |
| `app_data` Compose volume | Default data volume mounted at `/var/lib/gsmsniffer` |
| `shielded_data` Compose volume | Separate hardware data volume used by shielded/BlackSDR overlays; keeps old demo data isolated |

Do not run `docker compose ... down -v` unless deleting data is intended.
Container state is not a database; back it up privately after stopping the
service.

## 7. Related references

- [DEPLOY.md](DEPLOY.md) — safe defaults, auth, LAN, BlackSDR/shielded, upgrade/rollback.
- [USAGE.md](USAGE.md) — console and API workflows.
- [ARCHITECTURE.md](ARCHITECTURE.md) — listeners, manager, state and trust boundaries.
- [API.md](API.md) — envelopes, fields, errors and limits.
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — startup failures and common issues.
- [../SECURITY.md](../SECURITY.md) — threat model and secret handling.
