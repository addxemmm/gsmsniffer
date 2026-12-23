# Docker deployment files — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

This directory contains the single-image build and the explicit deployment
overlays. Procedures and security rules are in [../../docs/DEPLOY.md](../../docs/DEPLOY.md)
and [../../SECURITY.md](../../SECURITY.md); variable details are in
[../../docs/CONFIGURATION.md](../../docs/CONFIGURATION.md).

## Files

| File | Purpose |
|---|---|
| `Dockerfile` | Multi-stage build: Go 1.26 binary → Ubuntu 22.04 radio dependencies (gr-gsm built from pinned Debian source, GNU Radio, UHD, tshark) → non-root runtime image |
| `compose.yml` | Base service `gsmsniffer`: demo default, both listeners published to host loopback, `app_data` volume, read-only root, `cap_drop: ALL`, `no-new-privileges`, `restart: "no"`, builds `target: runtime` |
| `compose.auth.yml` | Optional file-secret bearer auth: mounts `GSMSNIFFER_TOKEN_PATH` at `/run/secrets/api_token` and sets `GSMSNIFFER_TOKEN_FILE` |
| `compose.shielded.yml` | Explicit rootful Linux template: `user 0:0`, `NET_RAW`, USB device cgroup rule and `/dev/bus/usb` mount, separate `shielded_data` volume, `GSMSNIFFER_MODE=shielded` |
| `compose.blacksdr.yml` | Reviewed BlackSDR/B210 integration: `GSMSNIFFER_MODE=shielded`, explicit `GSMSNIFFER_DEVICE_ARGS`, selected USB bus bind, read-only validated UHD firmware bind into `/opt/uhd-images`, `NET_RAW`, separate `shielded_data` volume, keeps UID 10001 |
| `compose.api.yml` | Empty compatibility overlay; base already enables the API-only `8083` listener |

Never combine `compose.shielded.yml` and `compose.blacksdr.yml`. Never mount all
of `/dev`, use host networking or enable `privileged`. `compose.yml` never
creates or starts a job; deploying an overlay only changes mode/permissions.

## Image stages

1. `build`: `golang:1.26-bookworm`, `CGO_ENABLED=0`, version/revision ldflags,
   verifies `VERSION` matches the build argument.
2. `radio-build`: Ubuntu 22.04, downloads the pinned gr-gsm source tarball with
   SHA-256 verification and installs it into a staging root (including its
   COPYING/source archive under `/usr/share/doc/gr-gsm`).
3. `base`: Ubuntu 22.04 runtime, UID/GID `10001`, binary at
   `/usr/local/bin/gsmsniffer`, defaults `18083/8083`, `HEALTHCHECK` runs
   `gsmsniffer healthcheck`.
4. `shielded`: installs GNU Radio, gr-osmosdr, UHD 4.1 host tools, tshark,
   libosmocore and runtime Python libraries; verifies UHD 4.1 and gr-gsm imports.
5. `runtime`: the single published stage (default final target); includes all
   dependencies, runs non-root, exposes no RF capability by itself.

`VERSION` (`2.1`) is embedded by the build; exact source revision is recorded in
OCI labels and release evidence. Published image:
`addxemmm/gsmsniffer:2.1`.

## Common commands

Run on the Linux server from the repository root.

```bash
# Default demo, loopback ports
docker compose -f deploy/docker/compose.yml up -d --build
curl --fail http://127.0.0.1:18083/healthz
curl --fail http://127.0.0.1:8083/healthz

# Optional token-file auth
export GSMSNIFFER_TOKEN_PATH=/absolute/path/to/secrets/api_token
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build

# Prebuilt image, no build
GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1 \
  docker compose -f deploy/docker/compose.yml up -d --no-build

# Stop and keep data
docker compose -f deploy/docker/compose.yml down
```

For `shielded` / BlackSDR deployment, required paths and environment variables,
review [DEPLOY.md](../../docs/DEPLOY.md) first. The firmware directory is never
bundled by this project; mount validated vendor files read-only and private.

## Data and environment

- Default volume `app_data` and hardware volume `shielded_data` mount at
  `/var/lib/gsmsniffer`; state is `state.json` (atomic, bounded). Keep them
  across upgrades; never use `down -v` unless deleting data intentionally.
- Root filesystem is read-only; `/tmp` is a 64 MiB `noexec,nosuid` tmpfs.
- Compose interpolation variables are listed in
  [../../.env.example](../../.env.example) and
  [../../docs/CONFIGURATION.md](../../docs/CONFIGURATION.md). Do not commit
  `.env`, tokens or firmware.
