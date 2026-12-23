# Docker deployment files / Docker 部署文件 — gsmsniffer 2.1

This directory contains the single-image build and the explicit deployment
overlays. Procedures and security rules are in [../../docs/DEPLOY.md](../../docs/DEPLOY.md)
and [../../SECURITY.md](../../SECURITY.md); variable details are in
[../../docs/CONFIGURATION.md](../../docs/CONFIGURATION.md).
本目录包含唯一镜像构建与显式部署覆盖文件；操作步骤见部署指南，变量见配置参考。

## Files / 文件

| File | Purpose / 用途 |
|---|---|
| `Dockerfile` | Multi-stage build: Go 1.26 binary → Ubuntu 22.04 radio dependencies (gr-gsm built from pinned Debian source, GNU Radio, UHD, tshark) → non-root runtime image / 多阶段完整镜像 |
| `compose.yml` | Base service `gsmsniffer`: demo default, both listeners published to host loopback, `app_data` volume, read-only root, `cap_drop: ALL`, `no-new-privileges`, `restart: "no"`, builds `target: runtime` / 基础部署 |
| `compose.auth.yml` | Optional file-secret bearer auth: mounts `GSMSNIFFER_TOKEN_PATH` at `/run/secrets/api_token` and sets `GSMSNIFFER_TOKEN_FILE` / 可选文件令牌 |
| `compose.shielded.yml` | Explicit rootful Linux template: `user 0:0`, `NET_RAW`, USB device cgroup rule and `/dev/bus/usb` mount, separate `shielded_data` volume, `GSMSNIFFER_MODE=shielded` / 显式屏蔽模板 |
| `compose.blacksdr.yml` | Reviewed BlackSDR/B210 integration: `GSMSNIFFER_MODE=shielded`, explicit `GSMSNIFFER_DEVICE_ARGS`, selected USB bus bind, read-only validated UHD firmware bind into `/opt/uhd-images`, `NET_RAW`, separate `shielded_data` volume, keeps UID 10001 / BlackSDR 实机集成 |
| `compose.api.yml` | Empty compatibility overlay; base already enables the API-only `8083` listener / 兼容空覆盖 |

Never combine `compose.shielded.yml` and `compose.blacksdr.yml`. Never mount all
of `/dev`, use host networking or enable `privileged`. `compose.yml` never
creates or starts a job; deploying an overlay only changes mode/permissions.
两个实机覆盖文件不可叠加；禁止整树挂载 `/dev`、host 网络或 privileged。

## Image stages / 镜像阶段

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

## Common commands / 常用命令

Run on the Linux server from the repository root. 在仓库根目录、服务器上执行。

```bash
# Default demo, loopback ports / 默认 demo，仅回环
docker compose -f deploy/docker/compose.yml up -d --build
curl --fail http://127.0.0.1:18083/healthz
curl --fail http://127.0.0.1:8083/healthz

# Optional token-file auth / 可选文件令牌
export GSMSNIFFER_TOKEN_PATH=/absolute/path/to/secrets/api_token
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build

# Prebuilt image, no build / 预构建镜像不重新构建
GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1 \
  docker compose -f deploy/docker/compose.yml up -d --no-build

# Stop and keep data / 停止并保留数据卷
docker compose -f deploy/docker/compose.yml down
```

For `shielded` / BlackSDR deployment, required paths and environment variables,
review [DEPLOY.md](../../docs/DEPLOY.md) first. The firmware directory is never
bundled by this project; mount validated vendor files read-only and private.
实机部署前先阅读部署指南；固件由使用方私下挂载，不随仓库分发。

## Data and environment / 数据与环境

- Default volume `app_data` and hardware volume `shielded_data` mount at
  `/var/lib/gsmsniffer`; state is `state.json` (atomic, bounded). Keep them
  across upgrades; never use `down -v` unless deleting data intentionally.
- Root filesystem is read-only; `/tmp` is a 64 MiB `noexec,nosuid` tmpfs.
- Compose interpolation variables are listed in
  [../../.env.example](../../.env.example) and
  [../../docs/CONFIGURATION.md](../../docs/CONFIGURATION.md). Do not commit
  `.env`, tokens or firmware.
