# Configuration reference / 配置参考 — gsmsniffer 2.1

This page lists all runtime and Compose settings, token resolution, limits,
ports and storage behavior. Deployment procedures remain in
[DEPLOY.md](DEPLOY.md); API fields remain in [API.md](API.md).
本页汇总全部运行时与 Compose 配置、令牌规则、限制、端口与存储；部署步骤见
[DEPLOY.md](DEPLOY.md)，接口字段见 [API.md](API.md)。

## 1. Configuration sources / 配置来源

- Compose reads `.env` automatically if present (`--env-file .env` is
  equivalent); `.env.example` lists supported deployment variables. Never commit
  `.env` or token files. Compose 自动读取 `.env`，不要提交密钥。
- `deploy/docker/compose.yml` sets container environment defaults and maps host
  ports; overlays (`compose.auth.yml`, `compose.shielded.yml`,
  `compose.blacksdr.yml`) change only the listed fields.
- The Go server reads environment variables at startup only. Configuration is
  not hot-reloaded; recreate the container after changes.
  配置仅在启动时读取，修改后需重建容器。
- Container configuration is deliberately independent of HTTP job requests.
  `DEVICE_ARGS`, `RX_GAIN`, `PPM` and mode cannot be changed by API clients.
  接收器参数与模式仅由部署配置决定，不能通过 HTTP 修改。

## 2. Runtime environment variables / 运行时环境变量

| Variable / 变量 | Default / 默认 | Validation / 行为 |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | Container listen address for console + same-origin API. Compose sets it; host bind is `GSMSNIFFER_BIND` / 容器内前端与同源 API 地址 |
| `GSMSNIFFER_API_ADDR` | `:8083` | Container listen address for API-only backend (no HTML) / 仅 API 后端地址 |
| `GSMSNIFFER_MODE` | `demo` | `demo` = synthetic observations, no hardware; `shielded` = explicit laboratory RF runtime. Any other value fails startup / 模式；非法值启动失败 |
| `GSMSNIFFER_DATA_DIR` | `./data` outside container; `/var/lib/gsmsniffer` in the image/Compose | Persistent state directory; state file `state.json` / 状态目录 |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | Integer `1..3600`; caps every job's `duration_seconds`; invalid fails startup / 任务时长上限 |
| `GSMSNIFFER_DEVICE_ARGS` | empty | Receiver device arguments passed as one argv item (`--args=...`); max 512 bytes UTF-8, no control/format characters; e.g. `uhd,type=b200,serial=SERIAL` / 接收器设备参数 |
| `GSMSNIFFER_RX_GAIN` | `24` | Finite number `0..76` dB passed as `-g` to scanner/livemon / 接收增益 |
| `GSMSNIFFER_PPM` | `0` | Integer `-200..200` passed as `-p` / 频偏校正 |
| `GSMSNIFFER_TOKEN` | empty (unset) | Optional inline bearer token. If non-empty, must contain ≥32 non-whitespace characters. Empty/unset with no token file means anonymous / 可选内联令牌 |
| `GSMSNIFFER_TOKEN_FILE` | empty | Optional path to a token file; **takes precedence** over `GSMSNIFFER_TOKEN`. Read at startup; read/empty/invalid errors fail startup / 文件令牌优先 |
| `GSMSNIFFER_HEALTHCHECK_URL` | empty | Optional override URL for the `gsmsniffer healthcheck` subcommand; default probes both listeners / 健康检查 URL 覆盖 |

### Token resolution / 令牌判定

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
  文件优先于环境变量。
- A configured missing/unreadable/empty token file or a non-empty invalid token
  causes startup failure. 配置错误启动失败，不会降级为匿名。
- `/healthz`, `/readyz` and `GET /api/v1/auth` remain public; every other
  management route (including `/api/v1/openapi.json`) requires the bearer token
  when configured. 其余管理路由均受保护。
- To switch from token to anonymous intentionally: remove `compose.auth.yml`
  from the command, unset/empty `GSMSNIFFER_TOKEN`, and recreate the same
  Compose project while retaining the data volume. Rotating a token requires
  replacing the file and restarting the service.
  关闭鉴权或轮换令牌后需重建/重启，无热更新。

## 3. Compose / deployment variables / 部署变量

These are read by Compose or the overlays, not by the Go server directly.

| Variable / 变量 | Default / 默认 | Meaning / 含义 |
|---|---|---|
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | Image reference for pull/build / 镜像引用 |
| `GSMSNIFFER_BIND` | `127.0.0.1` | Host bind address for console port / 前端宿主绑定地址 |
| `GSMSNIFFER_PORT` | `18083` | Host console port → container `18083` / 前端宿主端口 |
| `GSMSNIFFER_API_BIND` | `127.0.0.1` | Host bind address for API port / 后端宿主绑定地址 |
| `GSMSNIFFER_API_PORT` | `8083` | Host API port → container `8083`; must differ from UI port / 后端宿主端口 |
| `GSMSNIFFER_TOKEN_PATH` | required by `compose.auth.yml` | Absolute host path to the token file mounted at `/run/secrets/api_token`; Compose fails if unset / 令牌文件路径 |
| `GSMSNIFFER_USB_BUS_PATH` | required by `compose.blacksdr.yml` | Host bus directory (e.g. `/dev/bus/usb/001`) bind-mounted at the same path; `create_host_path: false` / USB 总线目录 |
| `GSMSNIFFER_UHD_IMAGES_PATH` | required by `compose.blacksdr.yml` | Host directory of validated UHD 4.1 firmware, mounted read-only at `/opt/uhd-images`; must contain `usrp_b210_fpga.bin`, `usrp_b200_fw.hex`, `usrp_b200_bl.img` / 已核验固件目录 |
| `GSMSNIFFER_MODE` | `demo` (base) | Base default `demo`; overlays may set `shielded` / 模式 |
| `GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_RX_GAIN`, `GSMSNIFFER_PPM` | empty / `24` / `0` | Passed into container by base Compose; set explicitly for reviewed hardware / 接收参数 |
| `GSMSNIFFER_TOKEN` | empty | Passed into container by base Compose; leave empty for anonymous unless intentionally using env token / 环境令牌 |
| `UHD_IMAGES_DIR` | `/opt/uhd-images` (BlackSDR overlay) | Container firmware directory read by UHD / 容器固件目录 |

Overlay-specific runtime settings / 覆盖文件改变的用户与权限：

- `compose.auth.yml`: mounts the token file secret at `/run/secrets/api_token`
  and sets `GSMSNIFFER_TOKEN_FILE`; retain this file on every recreate.
  每次重建均需保留该覆盖文件。
- `compose.shielded.yml`: rootful Linux template setting `user: "0:0"`,
  `HOME=/tmp`, `cap_drop: [ALL]`, `cap_add: [NET_RAW]`, USB device cgroup rule
  `c 189:* rwm`, `/dev/bus/usb` volume and separate `shielded_data` volume.
  显式屏蔽模板暴露 USB 总线并提权；非默认部署。
- `compose.blacksdr.yml`: keeps non-root UID `10001`, adds `NET_RAW` and the
  same device cgroup rule, mounts only the selected USB bus directory and
  read-only firmware, and uses the separate `shielded_data` volume. Use it with
  `compose.yml`, **not** with `compose.shielded.yml`. 仅挂载单条 USB 总线与只读
  固件，保持非 root；不要与通用 shielded 覆盖叠加。
- `compose.api.yml`: empty compatibility overlay; the base already enables
  `8083`. 兼容空覆盖。

## 4. Limits and bounds / 限制

| Limit / 限制 | Value / 值 | Notes / 说明 |
|---|---|---|
| Job duration / 任务时长 | `1..GSMSNIFFER_MAX_DURATION_SECONDS` and ≤ `3600` | Server cap default `300`; HTTP `duration_seconds` must be positive / 服务端上限 |
| Active jobs / 并行任务 | `1` | Concurrent create/capture returns `409` / 同时仅一个 |
| Retained jobs / 任务保留 | `100` | Restart marks previously running jobs failed; no resume / 重启不恢复 |
| Retained observations / 观察保留 | `1,000` | Catalog deduplicated within retained data / 保留上限 |
| State file / 状态文件 | ≤ `2 MiB` | Larger/malformed state rejected on load; atomic temp+rename writes / 加载时拒绝非法状态 |
| Job JSON body / 任务请求体 | `4 KiB` | Unknown fields and trailing content rejected; requires `application/json` / 拒绝未知字段 |
| Observation page / 分页 | `limit` `1..500` (default `100`), `offset` ≥ `0` | Unknown/repeated `/observations` query keys return `400`; `/frequencies` accepts no query / 分页限制 |
| Token length / 令牌长度 | ≥ `32` non-whitespace characters | Any configured invalid source fails startup / 配置非法即失败 |
| Receiver args / 设备参数 | ≤ `512` bytes UTF-8 | No control/format characters / 无控制字符 |
| RX gain / 增益 | `0..76` finite | Default `24` dB / 默认 24 |
| PPM | `-200..200` integer | Default `0` / 默认 0 |
| Capture frequencies / 采集频率 | GSM900 `925.2–959.8` MHz; DCS1800 `1805.2–1879.8` MHz, 0.2 MHz step | Must also match a selectable scan result / 须匹配可选扫描结果 |

## 5. Ports, networking and health / 端口、网络与健康检查

| Port | Service / 服务 | Default host binding / 默认宿主绑定 |
|---|---|---|
| `18083/tcp` | Embedded console (`/`) + same-origin `/api/v1` | `127.0.0.1:18083` via `GSMSNIFFER_BIND` / `GSMSNIFFER_PORT` |
| `8083/tcp` | API-only backend (`/api/v1`, `/healthz`, `/readyz`; `/` → `404`) | `127.0.0.1:8083` via `GSMSNIFFER_API_BIND` / `GSMSNIFFER_API_PORT` |

- Host ports must differ if you override them. Compose uses bridge networking
  (not host network), read-only root filesystem, `/tmp` tmpfs, `cap_drop: ALL`,
  `no-new-privileges`, `init: true`, `restart: "no"` and stop grace 15 s.
  两宿主端口须不同；默认最小权限、不开机自启。
- `gsmsniffer healthcheck` probes both listeners (`http://127.0.0.1:18083/healthz`
  and `:8083/healthz` by default) unless `GSMSNIFFER_HEALTHCHECK_URL` is set.
  Health/readiness are HTTP liveness only; they do not prove RF readiness.
  健康检查只证明 HTTP 存活，不证明射频可用。
- Trusted LAN HTTP: set both `GSMSNIFFER_BIND=0.0.0.0` and
  `GSMSNIFFER_API_BIND=0.0.0.0` explicitly; the console only submits tokens over
  HTTP to loopback or literal RFC1918 private IPv4 addresses. Binding all
  interfaces is not an access-control rule. Never forward these ports from the
  Internet. LAN HTTP 明文传输，仅限可信网段。
- SSH tunnel example: `ssh -L 18083:127.0.0.1:18083 USER@HOST` (verify host keys
  independently). 远程访问优先 SSH 隧道或 TLS 代理。

## 6. Storage layout / 存储布局

| Path / 路径 | Notes / 说明 |
|---|---|
| `/var/lib/gsmsniffer/state.json` (container) | Managed jobs + observations, redacted, atomic writes; bounded 2 MiB / 任务与观察状态 |
| `app_data` Compose volume | Default data volume mounted at `/var/lib/gsmsniffer` / 默认数据卷 |
| `shielded_data` Compose volume | Separate hardware data volume used by shielded/BlackSDR overlays; keeps old demo data isolated / 实机独立数据卷 |

Do not run `docker compose ... down -v` unless deleting data is intended.
Container state is not a database; back it up privately after stopping the
service. 不要随意 `down -v`；数据卷不是数据库。

## 7. Related references / 相关参考

- [DEPLOY.md](DEPLOY.md) — safe defaults, auth, LAN, BlackSDR/shielded, upgrade/rollback.
- [USAGE.md](USAGE.md) — console and API workflows.
- [ARCHITECTURE.md](ARCHITECTURE.md) — listeners, manager, state and trust boundaries.
- [API.md](API.md) — envelopes, fields, errors and limits.
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — startup failures and common issues.
- [../SECURITY.md](../SECURITY.md) — threat model and secret handling.
