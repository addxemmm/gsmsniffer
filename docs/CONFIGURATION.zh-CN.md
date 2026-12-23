# 配置参考 — gsmsniffer 2.1

[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

本页汇总全部运行时与 Compose 配置、令牌规则、限制、端口与存储。部署步骤见
[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)，接口字段见 [API.zh-CN.md](API.zh-CN.md)。

## 1. 配置来源

- 如存在 `.env`，Compose 会自动读取（等效于 `--env-file .env`）；
  `.env.example` 列出受支持的部署变量。绝不提交 `.env` 或令牌文件。
- `deploy/docker/compose.yml` 设置容器环境默认值并映射宿主端口；覆盖文件
  （`compose.auth.yml`、`compose.shielded.yml`、`compose.blacksdr.yml`）仅
  修改其中列出的字段。
- Go 服务仅在启动时读取环境变量。配置不会热加载；修改后需重建容器。
- 容器配置有意独立于 HTTP 任务请求。API 客户端无法修改 `DEVICE_ARGS`、
  `RX_GAIN`、`PPM` 与模式。

## 2. 运行时环境变量

| 变量 | 默认 | 校验 / 行为 |
|---|---|---|
| `GSMSNIFFER_ADDR` | `:18083` | 容器内控制台 + 同源 API 监听地址。由 Compose 设置；宿主绑定为 `GSMSNIFFER_BIND` |
| `GSMSNIFFER_API_ADDR` | `:8083` | 容器内仅 API 后端监听地址（不提供 HTML） |
| `GSMSNIFFER_MODE` | `demo` | `demo` = 合成观察，无硬件；`shielded` = 显式实验室射频运行时。任何其他值都会导致启动失败 |
| `GSMSNIFFER_DATA_DIR` | 容器外为 `./data`；镜像/Compose 中为 `/var/lib/gsmsniffer` | 持久状态目录；状态文件 `state.json` |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` | 整数 `1..3600`；限制每个任务的 `duration_seconds`；无效值导致启动失败 |
| `GSMSNIFFER_DEVICE_ARGS` | 空 | 接收器设备参数，作为单个 argv 项传入（`--args=...`）；最多 512 字节 UTF-8，不含控制/格式字符；例如 `uhd,type=b200,serial=SERIAL` |
| `GSMSNIFFER_RX_GAIN` | `24` | 有限数 `0..76` dB，作为 `-g` 传给 scanner/livemon |
| `GSMSNIFFER_PPM` | `0` | 整数 `-200..200`，作为 `-p` 传入 |
| `GSMSNIFFER_TOKEN` | 空（未设置） | 可选内联 Bearer 令牌。若非空，必须包含至少 32 个非空白字符。为空/未设置且无令牌文件时表示匿名 |
| `GSMSNIFFER_TOKEN_FILE` | 空 | 可选令牌文件路径；**优先级高于** `GSMSNIFFER_TOKEN`。启动时读取；读取失败/内容为空/无效都会导致启动失败 |
| `GSMSNIFFER_HEALTHCHECK_URL` | 空 | `gsmsniffer healthcheck` 子命令的可选覆盖 URL；默认探测两个监听器 |

### 令牌判定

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

- 即使同时设置了 `GSMSNIFFER_TOKEN`，令牌文件仍然优先。
- 配置了不存在、不可读或空的令牌文件，或者非空但无效的令牌，都会导致启动失败。
- `/healthz`、`/readyz` 与 `GET /api/v1/auth` 保持公开；其余所有管理路由
  （包括 `/api/v1/openapi.json`）在配置令牌后都需要 Bearer 令牌。
- 如需主动从令牌模式切换到匿名模式：从命令中移除 `compose.auth.yml`，取消设置
  或清空 `GSMSNIFFER_TOKEN`，并在保留数据卷的前提下重建同一个 Compose 项目。
  轮换令牌需要替换文件并重启服务。

## 3. Compose / 部署变量

这些变量由 Compose 或覆盖文件读取，而不是由 Go 服务直接读取。

| 变量 | 默认 | 含义 |
|---|---|---|
| `GSMSNIFFER_IMAGE` | `addxemmm/gsmsniffer:2.1` | 拉取/构建的镜像引用 |
| `GSMSNIFFER_BIND` | `127.0.0.1` | 控制台端口的宿主绑定地址 |
| `GSMSNIFFER_PORT` | `18083` | 宿主控制台端口 → 容器 `18083` |
| `GSMSNIFFER_API_BIND` | `127.0.0.1` | API 端口的宿主绑定地址 |
| `GSMSNIFFER_API_PORT` | `8083` | 宿主 API 端口 → 容器 `8083`；必须与 UI 端口不同 |
| `GSMSNIFFER_TOKEN_PATH` | `compose.auth.yml` 必需 | 挂载到 `/run/secrets/api_token` 的令牌文件的宿主绝对路径；未设置时 Compose 会失败 |
| `GSMSNIFFER_USB_BUS_PATH` | `compose.blacksdr.yml` 必需 | 宿主总线目录（例如 `/dev/bus/usb/001`），按相同路径绑定挂载；`create_host_path: false` |
| `GSMSNIFFER_UHD_IMAGES_PATH` | `compose.blacksdr.yml` 必需 | 已验证 UHD 4.1 固件的宿主目录，只读挂载到 `/opt/uhd-images`；必须包含 `usrp_b210_fpga.bin`、`usrp_b200_fw.hex`、`usrp_b200_bl.img` |
| `GSMSNIFFER_MODE` | `demo`（基础） | 基础默认为 `demo`；覆盖文件可设为 `shielded` |
| `GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_RX_GAIN`, `GSMSNIFFER_PPM` | 空 / `24` / `0` | 由基础 Compose 传入容器；经审阅的硬件部署应显式设置 |
| `GSMSNIFFER_TOKEN` | 空 | 由基础 Compose 传入容器；匿名使用时留空，除非有意使用环境令牌 |
| `UHD_IMAGES_DIR` | `/opt/uhd-images`（BlackSDR 覆盖） | UHD 读取的容器固件目录 |

覆盖文件改变的用户与权限：

- `compose.auth.yml`：将令牌文件密钥挂载到 `/run/secrets/api_token` 并设置
  `GSMSNIFFER_TOKEN_FILE`；每次重建均需保留该文件。
- `compose.shielded.yml`：rootful Linux 模板，设置 `user: "0:0"`、
  `HOME=/tmp`、`cap_drop: [ALL]`、`cap_add: [NET_RAW]`、USB 设备 cgroup 规则
  `c 189:* rwm`、`/dev/bus/usb` 卷与独立 `shielded_data` 卷。
- `compose.blacksdr.yml`：保持非 root UID `10001`，添加 `NET_RAW` 与相同的
  设备 cgroup 规则，仅挂载所选 USB 总线目录和只读固件，并使用独立
  `shielded_data` 卷。与 `compose.yml` 一起使用，**不要**与
  `compose.shielded.yml` 一起使用。
- `compose.api.yml`：兼容空覆盖；基础已启用 `8083`。

## 4. 限制

| 限制 | 值 | 说明 |
|---|---|---|
| 任务时长 | `1..GSMSNIFFER_MAX_DURATION_SECONDS` 且 ≤ `3600` | 服务端默认上限 `300`；HTTP `duration_seconds` 必须为正数 |
| 活动任务 | `1` | 并发创建/采集返回 `409` |
| 保留任务 | `100` | 重启将此前运行中的任务标记为失败；不恢复 |
| 保留观察 | `1,000` | 目录在保留数据范围内去重 |
| 状态文件 | ≤ `2 MiB` | 加载时拒绝超大/格式错误的状态；通过临时文件 + 重命名原子写入 |
| 任务 JSON 请求体 | `4 KiB` | 拒绝未知字段与尾部多余内容；要求 `application/json` |
| 观察分页 | `limit` `1..500`（默认 `100`），`offset` ≥ `0` | `/observations` 上未知/重复查询键返回 `400`；`/frequencies` 不接受查询参数 |
| 令牌长度 | ≥ `32` 个非空白字符 | 任何配置的无效凭据来源都会导致启动失败 |
| 接收器参数 | ≤ `512` 字节 UTF-8 | 无控制/格式字符 |
| 接收增益 | `0..76` 有限数 | 默认 `24` dB |
| PPM | `-200..200` 整数 | 默认 `0` |
| 采集频率 | GSM900 `925.2–959.8` MHz；DCS1800 `1805.2–1879.8` MHz，步进 0.2 MHz | 还必须匹配可选的扫描结果 |

## 5. 端口、网络与健康检查

| 端口 | 服务 | 默认宿主绑定 |
|---|---|---|
| `18083/tcp` | 内嵌控制台（`/`）+ 同源 `/api/v1` | 通过 `GSMSNIFFER_BIND` / `GSMSNIFFER_PORT` 绑定 `127.0.0.1:18083` |
| `8083/tcp` | 仅 API 后端（`/api/v1`、`/healthz`、`/readyz`；`/` → `404`） | 通过 `GSMSNIFFER_API_BIND` / `GSMSNIFFER_API_PORT` 绑定 `127.0.0.1:8083` |

- 若覆盖宿主端口，两者必须不同。Compose 使用桥接网络（非宿主网络）、只读根
  文件系统、`/tmp` tmpfs、`cap_drop: ALL`、`no-new-privileges`、`init: true`、
  `restart: "no"`，停止宽限期 15 秒。
- 除非设置了 `GSMSNIFFER_HEALTHCHECK_URL`，`gsmsniffer healthcheck` 会探测
  两个监听器（默认为 `http://127.0.0.1:18083/healthz` 与 `:8083/healthz`）。
  健康/就绪检查仅表示 HTTP 存活，不证明射频就绪。
- 可信局域网 HTTP：显式设置 `GSMSNIFFER_BIND=0.0.0.0` 与
  `GSMSNIFFER_API_BIND=0.0.0.0`；控制台仅允许通过 HTTP 向回环地址或 RFC1918
  私有 IPv4 字面量地址提交令牌。绑定所有接口不是访问控制规则。绝不从 Internet
  转发这些端口。局域网 HTTP 为明文传输，仅限可信网段。
- SSH 隧道示例：`ssh -L 18083:127.0.0.1:18083 USER@HOST`（独立验证主机密钥）。
  远程访问优先使用 SSH 隧道或 TLS 代理。

## 6. 存储布局

| 路径 | 说明 |
|---|---|
| `/var/lib/gsmsniffer/state.json`（容器） | 受管任务 + 观察，已脱敏，原子写入；上限 2 MiB |
| `app_data` Compose 卷 | 挂载在 `/var/lib/gsmsniffer` 的默认数据卷 |
| `shielded_data` Compose 卷 | shielded/BlackSDR 覆盖使用的独立硬件数据卷；使旧 demo 数据保持隔离 |

除非确实要删除数据，否则不要运行 `docker compose ... down -v`。容器状态不是
数据库；停止服务后请私下备份。

## 7. 相关参考

- [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) — 安全默认值、鉴权、局域网、BlackSDR/shielded、升级/回滚。
- [USAGE.zh-CN.md](USAGE.zh-CN.md) — 控制台与 API 工作流。
- [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md) — 监听器、管理器、状态与信任边界。
- [API.zh-CN.md](API.zh-CN.md) — 包络、字段、错误与限制。
- [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md) — 启动失败与常见问题。
- [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) — 威胁模型与密钥处理。
