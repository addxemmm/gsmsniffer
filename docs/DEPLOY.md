# Deployment

[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

## 1. Safe defaults

Default Compose enables both listeners and binds UI/same-origin API to host loopback `127.0.0.1:18083` and the API-only backend to `127.0.0.1:8083`, uses bridge networking, UID/GID 10001, a read-only root filesystem, `/tmp` tmpfs, a named data volume, dropped capabilities and `no-new-privileges`. Restart policy is `no`. No host networking, privileged mode, USB mapping or automatic job creation is present.

Both host loopback frontend 18083 and backend 8083 are exposed by default, still deploying only the demo console, without automatically starting scan/capture. The frontend retains the same-origin API; the standalone backend does not provide an HTML interface. `docker compose down` preserves the data volume; `down -v` deletes data and requires an explicit decision before running.

| Variable | Default / behavior |
|---|---|
| `GSMSNIFFER_ADDR` | `:18083`, UI and same-origin API |
| `GSMSNIFFER_API_ADDR` | `:8083`, API-only backend; enabled by default |
| `GSMSNIFFER_TOKEN_FILE` | Optional token file; takes precedence. Configured missing/unreadable/empty file fails startup |
| `GSMSNIFFER_TOKEN` | Unset/empty with no token file: anonymous access. Valid nonempty token: login required. Invalid nonempty token: startup failure |
| `GSMSNIFFER_MODE` | `demo`; opt-in `shielded` |
| `GSMSNIFFER_DATA_DIR` | `/var/lib/gsmsniffer` |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` |
| `GSMSNIFFER_DEVICE_ARGS` | Optional gr-osmosdr device arguments; BlackSDR deployment sets an explicit UHD serial |
| `GSMSNIFFER_RX_GAIN` | `24` dB; finite value in `0..76` |
| `GSMSNIFFER_PPM` | `0`; integer correction in `-200..200` (scanner CLI requires integer ppm) |
| `GSMSNIFFER_HEALTHCHECK_URL` | Unset: check both listeners; nonempty: override probe URL. Both ports are checked by default; a nonempty value overrides the probe URL |

Compose-only variables: `GSMSNIFFER_IMAGE`, `GSMSNIFFER_BIND` (host UI bind, default `127.0.0.1`), `GSMSNIFFER_API_BIND` (host backend bind, default `127.0.0.1`), `GSMSNIFFER_PORT` (host UI, default `18083`), `GSMSNIFFER_API_PORT` (host backend, default `8083`), `GSMSNIFFER_TOKEN_PATH`. Host frontend/backend addresses and ports are configured separately; container listen addresses use the two ADDR variables in the table above; the two ports must differ. Use an absolute host token path only with the optional `compose.auth.yml` overlay; the base file requires no secret. `.env.example` contains placeholders only; pass `--env-file .env` explicitly if copying it.

## 2. Optional authentication

With `GSMSNIFFER_TOKEN_FILE` unset and `GSMSNIFFER_TOKEN` unset or empty, both ports allow anonymous access and the console connects automatically. **Every client able to reach either management port can read/delete observations and create/cancel jobs.** Use this only on a trusted restricted LAN. Public `GET /api/v1/auth` reports `data.required` without exposing any secret.

With no token configured, login is not required and no secret file needs to be generated or mounted. After a valid token is configured, both ports share Bearer authentication. Once a file path is configured, a missing, unreadable or empty file, or a nonempty token that does not meet the length requirement, causes startup failure rather than silently degrading to anonymous mode. The base Compose does not enforce secrets; setting only `GSMSNIFFER_TOKEN_PATH` does not enable file authentication; the overlay below must be loaded as well.

To require login, use at least 32 characters of random token. An environment `GSMSNIFFER_TOKEN` is supported, but a file-secret overlay is preferred:

```bash
mkdir -p secrets
chmod 0700 secrets
umask 077
openssl rand -hex 32 > secrets/api_token
# Save the token privately before restricting its ownership to container UID 10001.
sudo chown 10001:10001 secrets/api_token
sudo chmod 0400 secrets/api_token
export GSMSNIFFER_TOKEN_PATH="$(pwd)/secrets/api_token"
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml config --quiet
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build
```

Always retain `-f deploy/docker/compose.auth.yml` when recreating a file-authenticated service. To intentionally switch to anonymous access, omit that overlay, unset/empty `GSMSNIFFER_TOKEN`, and recreate the same project, retaining the data volume. Old token files can remain privately stored for rollback; their presence on disk alone does not enable authentication. Add the auth overlay alongside `compose.shielded.yml` if that explicitly reviewed deployment needs login.

[Docker Compose file secrets](https://docs.docker.com/compose/how-tos/use-secrets/) are host file mounts, not encrypted secret storage; do not assume its `uid`/`mode` options override host ownership. Rootless Docker/user namespaces may require adjusted host UID mapping. If permission denied occurs, check ownership, container mapping and paths; do not use `chmod 777`. Restart the service after rotating a token; hot reload is not promised. Do not write secrets into images, public files or logs.

## 3. Build and run

For the default no-token deployment (add the auth overlay above if login is required):

```bash
export GSMSNIFFER_TOKEN='' # Also overrides any token in a Compose .env file.
unset GSMSNIFFER_TOKEN_FILE
docker compose -f deploy/docker/compose.yml config --quiet
docker compose -f deploy/docker/compose.yml up -d --build
docker compose -f deploy/docker/compose.yml ps
docker compose -f deploy/docker/compose.yml logs --tail=100
```

Do not paste logs publicly before checking for sensitive data. `gsmsniffer healthcheck` probes both frontend and backend by default; set `GSMSNIFFER_HEALTHCHECK_URL` only for an intentional probe override. For dual-port health checks, failure of either health check is treated as failure; URL override changes the probe target, not the listening ports. It checks HTTP liveness only; `/readyz` and capabilities complement it (provide a token when authentication is enabled). None proves a connected SDR is usable.

The API listener is enabled by the base Compose file. `compose.api.yml` remains as an empty compatibility overlay for existing command lines; adding it no longer enables an otherwise-disabled port.

The base Compose already enables the standalone API; the following legacy command remains usable, and `compose.api.yml` is retained only as an empty compatibility overlay and does not change listening state:

```bash
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.api.yml up -d --build
```

Both listeners share the selected authentication mode; host UI 18083 and API 8083 stay loopback-only by default. The backend serves API/health only and returns 404 for `/`. Both ends share the optional authentication configuration; the backend root path does not serve the frontend page. An SSH tunnel remains an option: `ssh -L 18083:127.0.0.1:18083 USER@HOST`; verify the SSH host key independently. No private host or SSH password is stored in this project.

### Trusted LAN HTTP

When no domain or HTTPS certificate is needed, LAN access can be explicitly enabled. Keep the chosen authentication configuration, data volume, image `addxemmm/gsmsniffer:2.1` and `restart: "no"`, and change only the host bind addresses in the deployment environment file:

```dotenv
GSMSNIFFER_BIND=0.0.0.0
GSMSNIFFER_API_BIND=0.0.0.0
GSMSNIFFER_PORT=18083
GSMSNIFFER_API_PORT=8083
```

```bash
# Keep the existing project name and env file; do not create a second deployment.
# For file authentication, retain -f deploy/docker/compose.auth.yml in both commands.
docker compose --env-file /absolute/path/to/deployment.env -f deploy/docker/compose.yml config --quiet
docker compose --env-file /absolute/path/to/deployment.env -f deploy/docker/compose.yml up -d --no-build
# Run from another trusted LAN client; HOST is the server's RFC1918 private IPv4 address.
curl --fail http://HOST:18083/healthz
curl --fail http://HOST:8083/healthz
```

Browse to `http://HOST:18083`; the direct API base is `http://HOST:8083/api/v1`. The frontend logs in and operates through the 18083 same-origin API without cross-origin access to 8083. Use the existing Compose project name (if the original command had `-p`, keep passing it) and the same environment file to preserve the original data volume. Subsequent updates should also pass that environment file to avoid accidentally reverting to loopback.

The console permits HTTP token submission only on loopback or literal RFC1918 private IPv4 hosts; HTTPS is also supported. A LAN hostname is not automatically trusted: use the private IPv4 address, or configure HTTPS. **HTTP does not encrypt bearer tokens or data.** Only use this option on a trusted LAN; prevent Internet port forwarding and restrict ingress to intended clients using appropriate host/network firewall rules. Binding `0.0.0.0` listens on every IPv4 interface, not just the LAN interface; it is not an access-control rule. Verify access from a second LAN machine and verify that untrusted networks cannot reach either port. If authentication is enabled, the API requires its bearer token; otherwise any reachable client can manage jobs and data; the browser transport check is not a substitute for firewall protection.

**HTTP transmits tokens and data in plaintext.** `0.0.0.0` means all IPv4 interfaces and does not automatically restrict to the LAN; combine it with host and network boundary rules to restrict trusted sources, and forbid Internet port forwarding. Browser address checks are not a substitute for a firewall; when a token is configured, direct API calls must carry the token; when none is configured, any reachable client can anonymously manage jobs and data. Expanding network listening does not enable RF devices, create jobs, or change the no-boot-start policy.

## 4. Shielded hardware integration

### BlackSDR / B210 USB integration

Use the UHD 4.1 image build and `compose.blacksdr.yml` for the BlackSDR-compatible B210 board. Do not assume an Ettus stock FPGA is compatible with a clone board. Reuse the **already validated, matching** FPGA, FX3 firmware and bootloader from the operator's LTE/GSM installation; preserve their hashes in private deployment records. Vendor firmware is not redistributed in this repository or image.

```dotenv
GSMSNIFFER_MODE=shielded
GSMSNIFFER_DEVICE_ARGS=uhd,type=b200,serial=SERIAL
GSMSNIFFER_RX_GAIN=24
GSMSNIFFER_PPM=0
GSMSNIFFER_USB_BUS_PATH=/dev/bus/usb/BUS
GSMSNIFFER_UHD_IMAGES_PATH=/absolute/path/to/validated-uhd-images
```

Replace `SERIAL`, `BUS` and the firmware directory using actual device discovery. The host management IP is **not** a USB USRP `addr`. The firmware directory must contain `usrp_b210_fpga.bin`, `usrp_b200_fw.hex` and `usrp_b200_bl.img` validated for this exact board/UHD combination. The container reads it through `UHD_IMAGES_DIR=/opt/uhd-images`; no firmware is flashed to EEPROM by the application. UHD may load device RAM/FPGA during device initialization.

The service runs as UID 10001 and has no capabilities. Make the directory traversable and the non-secret firmware files readable before mounting; keep the parent deployment directory private.

```bash
chmod 0755 "$GSMSNIFFER_UHD_IMAGES_PATH"
chmod 0644 "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b210_fpga.bin \
  "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b200_fw.hex \
  "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b200_bl.img
```

```bash
# First verify no LTE/GSM transceiver, eNB or other receiver owns this device.
# Do not stop another service automatically or probe a busy radio.
docker compose --env-file /absolute/path/to/deployment.env \
  -f deploy/docker/compose.yml -f deploy/docker/compose.blacksdr.yml config --quiet
docker compose --env-file /absolute/path/to/deployment.env \
  -f deploy/docker/compose.yml -f deploy/docker/compose.blacksdr.yml up -d --no-build
```

Only the selected USB bus is mounted, rather than the complete USB tree; devices on that bus are accessible to the existing non-root application user. A bus mount tolerates device-number changes during firmware initialization. Recheck the path after replugging or moving a USB port. Both host paths must exist. Keep the base and BlackSDR overlay on every update; do **not** combine the generic shielded overlay with this one. This configuration uses isolated `shielded_data`, keeps the old demo volume untouched, and preserves `restart: "no"`, both management ports and the existing auth mode. No scan starts merely from deploying.

`GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_RX_GAIN` and `GSMSNIFFER_PPM` are deployment settings, not HTTP command parameters. Scan and subsequent selected-frequency capture receive the same settings as separate process arguments. Start with a bounded receive-only frequency scan; empty results mean no channels were decoded in that interval, never permission to invent demonstration results. A USB discovery or probe success alone does not prove reception. Record RF results separately from management health and build tests.

For real deployment choose `shielded`; both frequency scanning and subsequent capture come from the real runtime path and never fall back to generating `999` demo records. The real data volume is isolated from the original demo data. Only one program may use the same SDR at a time; running the LTE/GSM management container does not mean the radio process is occupied, but its cells must not be enabled until this tool's jobs are stopped. Receive only owned test systems inside a shielded room/enclosure; do not start transmission.

Only owned test SIMs and terminals inside a verified shielded room/enclosure qualify. Confirm shielding before connecting RF paths. The single `addxemmm/gsmsniffer:2.1` image already includes gr-gsm/tshark. Installing these dependencies grants **no device access** and does not activate RF jobs. The same image is used for demo and shielded integration; no separate image tag or build target is required.

2.1 uses one complete dependency image. Default demo has no USB mapping; enabling dependencies does not mean enabling hardware permissions or starting jobs.

An operator must separately review driver/device compatibility, exact USB device permissions, applicable group IDs and RF adapter support before selecting `GSMSNIFFER_MODE=shielded`. Prefer the narrowest device mapping practical for the device; never map all of `/dev` or enable privileged/host networking. Do not assume the demo Compose file is a finished hardware deployment recipe.

The BlackSDR image uses Ubuntu 22.04 with UHD 4.1, GNU Radio 3.10, and gr-gsm source build artifacts from pinned Debian sources, see [components and source notes](../THIRD_PARTY_NOTICES.md). The management backend is Go, which does not mean the full image lacks Python. Builds, dependency availability, SDR device compatibility and real RF capture are distinct acceptance levels.

### Explicit integration override

`deploy/docker/compose.shielded.yml` is an opt-in **rootful Linux** integration template. It sets `user=0:0`, drops all capabilities then adds only `NET_RAW`, exposes `/dev/bus/usb` with character-device major 189 cgroup rules, and uses `HOME=/tmp`. This grants access to the USB bus, not just one device; review and narrow the mount/rules for the actual hardware. The default Compose command never loads it. It changes runtime mode, device permissions and state isolation, not the image version. It uses a separate `shielded_data` volume so root-written state does not break the non-root demo volume.

`tshark -p` disables promiscuous mode. `NET_ADMIN` is intentionally not granted without evidence it is necessary; actual dumpcap/kernel/device permission behavior still needs laboratory acceptance. The override preserves bridge networking, read-only root, no-new-privileges and no automatic jobs. No `privileged` is used. Stop demo first if reusing the same Compose project.

```bash
# Only AFTER physical shielding and owned-device checks; this starts the service, not an RF job.
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.shielded.yml config --quiet
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.shielded.yml up -d --build
```

This template explicitly elevates the container to restricted root and exposes the USB bus; it is not a default deployment and is not proof that hardware permissions have been verified. Rootless or special user-namespace environments require separate adaptation. When switching back to demo, recreate with the base Compose to ensure no USB mapping or extra capabilities remain.

RF operation has not been validated merely by writing these files. Record the actual SDR model, driver versions, container digest, shielding checks, owned devices and bounded test results in private lab records; publish only sanitized summaries.

## 5. Upgrade, rollback and cleanup

Record the current image digest and private data backup before upgrading. Current deployments use `addxemmm/gsmsniffer:2.1`; preserve a local rollback image before old registry tags are removed. Pull a confirmed version tag or digest, stop the old container, recreate with the same reviewed configuration, and run demo smoke tests first. If acceptance fails, stop it and recreate with the previous digest. Do not run two instances against the same SDR.

Stop jobs before stopping the service. Clear observations via the management API when intended (authenticate if enabled), then stop the container. Container/volume removal and private backup deletion are separate actions. No deployment script publishes artifacts or starts jobs implicitly.
