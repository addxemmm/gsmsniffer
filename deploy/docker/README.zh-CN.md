# Docker 部署文件 — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

本目录包含单一镜像构建与显式部署覆盖文件。操作步骤与安全规则见
[../../docs/DEPLOY.zh-CN.md](../../docs/DEPLOY.zh-CN.md) 与
[../../SECURITY.zh-CN.md](../../SECURITY.zh-CN.md)；变量细节见
[../../docs/CONFIGURATION.zh-CN.md](../../docs/CONFIGURATION.zh-CN.md)。

## 文件

| 文件 | 用途 |
|---|---|
| `Dockerfile` | 多阶段构建：Go 1.26 二进制 → Ubuntu 22.04 射频依赖（由固定的 Debian 源码构建 gr-gsm、GNU Radio、UHD、tshark）→ 非 root 运行时镜像 |
| `compose.yml` | 基础服务 `gsmsniffer`：默认 demo、两个监听器发布到宿主回环、`app_data` 卷、只读根、`cap_drop: ALL`、`no-new-privileges`、`restart: "no"`、构建 `target: runtime` |
| `compose.auth.yml` | 可选文件密钥 Bearer 鉴权：将 `GSMSNIFFER_TOKEN_PATH` 挂载到 `/run/secrets/api_token` 并设置 `GSMSNIFFER_TOKEN_FILE` |
| `compose.shielded.yml` | 显式 rootful Linux 模板：`user 0:0`、`NET_RAW`、USB 设备 cgroup 规则与 `/dev/bus/usb` 挂载、独立 `shielded_data` 卷、`GSMSNIFFER_MODE=shielded` |
| `compose.blacksdr.yml` | 经审阅的 BlackSDR/B210 集成：`GSMSNIFFER_MODE=shielded`、显式 `GSMSNIFFER_DEVICE_ARGS`、选定 USB 总线绑定、只读已验证 UHD 固件绑定到 `/opt/uhd-images`、`NET_RAW`、独立 `shielded_data` 卷，保持 UID 10001 |
| `compose.api.yml` | 兼容空覆盖；基础已启用仅 API 的 `8083` 监听器 |

绝不叠加使用 `compose.shielded.yml` 与 `compose.blacksdr.yml`。绝不整树挂载
`/dev`、使用宿主网络或启用 `privileged`。`compose.yml` 从不创建或启动任务；
部署覆盖文件只改变模式/权限。

## 镜像阶段

1. `build`：`golang:1.26-bookworm`、`CGO_ENABLED=0`、版本/修订 ldflags，并
   验证 `VERSION` 与构建参数一致。
2. `radio-build`：Ubuntu 22.04，下载带 SHA-256 校验的固定 gr-gsm 源码压缩包并
   安装到暂存根目录（包括 `/usr/share/doc/gr-gsm` 下的 COPYING/源码归档）。
3. `base`：Ubuntu 22.04 运行时，UID/GID `10001`，二进制位于
   `/usr/local/bin/gsmsniffer`，默认 `18083/8083`，`HEALTHCHECK` 运行
   `gsmsniffer healthcheck`。
4. `shielded`：安装 GNU Radio、gr-osmosdr、UHD 4.1 宿主工具、tshark、
   libosmocore 与运行时 Python 库；验证 UHD 4.1 与 gr-gsm 导入。
5. `runtime`：唯一发布的阶段（默认最终目标）；包含全部依赖，以非 root 运行，
   自身不暴露任何射频能力。

`VERSION`（`2.1`）由构建嵌入；确切的源码修订记录在 OCI 标签与发布证据中。
已发布镜像：`addxemmm/gsmsniffer:2.1`。

## 常用命令

在仓库根目录、Linux 服务器上执行。

```bash
# 默认 demo，仅回环
docker compose -f deploy/docker/compose.yml up -d --build
curl --fail http://127.0.0.1:18083/healthz
curl --fail http://127.0.0.1:8083/healthz

# 可选文件令牌
export GSMSNIFFER_TOKEN_PATH=/absolute/path/to/secrets/api_token
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build

# 预构建镜像，不重新构建
GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1 \
  docker compose -f deploy/docker/compose.yml up -d --no-build

# 停止并保留数据卷
docker compose -f deploy/docker/compose.yml down
```

对于 `shielded` / BlackSDR 部署，所需路径与环境变量请先阅读
[DEPLOY.zh-CN.md](../../docs/DEPLOY.zh-CN.md)。固件目录绝不由本项目捆绑；请只读且私下挂载
已验证的厂商文件。

## 数据与环境

- 默认卷 `app_data` 与硬件卷 `shielded_data` 挂载到 `/var/lib/gsmsniffer`；
  状态为 `state.json`（原子、有界）。升级时保留它们；除非确实要删除数据，否则
  不要使用 `down -v`。
- 根文件系统为只读；`/tmp` 是 64 MiB 的 `noexec,nosuid` tmpfs。
- Compose 插值变量列在 [../../.env.example](../../.env.example) 与
  [../../docs/CONFIGURATION.zh-CN.md](../../docs/CONFIGURATION.zh-CN.md)。不要
  提交 `.env`、令牌或固件。
