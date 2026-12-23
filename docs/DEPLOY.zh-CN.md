# 部署

[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

## 1. 默认配置

默认 Compose 启用两个监听器，并将 UI/同源 API 绑定到宿主回环 `127.0.0.1:18083`，仅 API 后端绑定到 `127.0.0.1:8083`；使用桥接网络、UID/GID 10001、只读根文件系统、`/tmp` tmpfs、命名数据卷、丢弃全部能力与 `no-new-privileges`。重启策略为 `no`。不存在宿主网络、特权模式、USB 映射或自动创建任务。

默认同时开放宿主回环前端 18083 与后端 8083，仍只部署 demo 控制台，不自动开始扫描/采集。前端保留同源 API，独立后端不提供 HTML 界面。`docker compose down` 保留数据卷；`down -v` 会删除数据，须明确决定后操作。

| 变量 | 默认值 / 行为 |
|---|---|
| `GSMSNIFFER_ADDR` | `:18083`，UI 与同源 API |
| `GSMSNIFFER_API_ADDR` | `:8083`，仅 API 后端；默认启用 |
| `GSMSNIFFER_TOKEN_FILE` | 可选令牌文件；优先。配置的缺失/不可读/空文件导致启动失败 |
| `GSMSNIFFER_TOKEN` | 未设置/为空且无令牌文件：匿名访问。有效非空令牌：要求登录。无效非空令牌：启动失败 |
| `GSMSNIFFER_MODE` | `demo`；可选显式 `shielded` |
| `GSMSNIFFER_DATA_DIR` | `/var/lib/gsmsniffer` |
| `GSMSNIFFER_MAX_DURATION_SECONDS` | `300` |
| `GSMSNIFFER_DEVICE_ARGS` | 可选 gr-osmosdr 设备参数；BlackSDR 部署设置显式 UHD 序列号 |
| `GSMSNIFFER_RX_GAIN` | `24` dB；`0..76` 内的有限值 |
| `GSMSNIFFER_PPM` | `0`；`-200..200` 内的整数校正（scanner CLI 要求整数 ppm） |
| `GSMSNIFFER_HEALTHCHECK_URL` | 未设置：检查两个监听器；非空：覆盖探测 URL。默认检查双端口，非空值覆盖探测 URL |

仅 Compose 变量：`GSMSNIFFER_IMAGE`、`GSMSNIFFER_BIND`（宿主 UI 绑定，默认 `127.0.0.1`）、`GSMSNIFFER_API_BIND`（宿主后端绑定，默认 `127.0.0.1`）、`GSMSNIFFER_PORT`（宿主 UI，默认 `18083`）、`GSMSNIFFER_API_PORT`（宿主后端，默认 `8083`）、`GSMSNIFFER_TOKEN_PATH`。宿主前后端地址和端口分别配置，容器监听地址用上表两个 ADDR；两端口须不同。仅在使用可选 `compose.auth.yml` 覆盖文件时使用绝对宿主令牌路径；基础文件不需要密钥。`.env.example` 仅含占位符；若复制它，显式传入 `--env-file .env`。

## 2. 可选鉴权

当 `GSMSNIFFER_TOKEN_FILE` 未设置且 `GSMSNIFFER_TOKEN` 未设置或为空时，两个端口允许匿名访问，控制台自动连接。**任何能访问任一管理端口的客户端都可以读取/删除观察并创建/取消任务。** 仅用于受信任的受限局域网。公开的 `GET /api/v1/auth` 报告 `data.required`，不暴露任何密钥。

未配置 Token 即免登录，不需要生成或挂载密钥文件。配置有效 Token 后两端口共用 Bearer 鉴权。文件路径一旦配置，文件缺失、不可读、内容为空，或 Token 非空但不满足长度要求，均导致启动失败，不会静默降级为匿名模式。基础 Compose 不强制 secret；只设置 `GSMSNIFFER_TOKEN_PATH` 不会启用文件鉴权，必须同时加载下述覆盖文件。

若要求登录，使用至少 32 个字符的随机令牌。支持环境变量 `GSMSNIFFER_TOKEN`，但优先使用文件密钥覆盖：

```bash
mkdir -p secrets
chmod 0700 secrets
umask 077
openssl rand -hex 32 > secrets/api_token
# 在限制所有权为容器 UID 10001 之前，私下保存令牌。
sudo chown 10001:10001 secrets/api_token
sudo chmod 0400 secrets/api_token
export GSMSNIFFER_TOKEN_PATH="$(pwd)/secrets/api_token"
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml config --quiet
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.auth.yml up -d --build
```

重建文件鉴权服务时始终保留 `-f deploy/docker/compose.auth.yml`。若有意切换回匿名访问，移除该覆盖文件，取消设置或清空 `GSMSNIFFER_TOKEN`，并在保留数据卷的前提下重建同一项目。旧令牌文件可私下留作回滚；磁盘上存在旧文件本身不会启用鉴权。若经审阅的部署需要登录，将鉴权覆盖文件与 `compose.shielded.yml` 一起加载。

[Docker Compose 文件密钥](https://docs.docker.com/compose/how-tos/use-secrets/) 是宿主文件挂载，不是加密密钥存储；不要假设其 `uid`/`mode` 选项会覆盖宿主所有权。Rootless Docker/用户命名空间可能需要调整宿主 UID 映射。若出现 permission denied，检查所有者、容器映射和路径，不要使用 `chmod 777`。轮换 Token 后重启服务，未承诺热更新。不要将密钥写入镜像、公开文件或日志。

## 3. 构建运行

对于默认无令牌部署（若需要求登录，添加上述鉴权覆盖）：

```bash
export GSMSNIFFER_TOKEN='' # 同时覆盖 Compose .env 文件中的任何令牌。
unset GSMSNIFFER_TOKEN_FILE
docker compose -f deploy/docker/compose.yml config --quiet
docker compose -f deploy/docker/compose.yml up -d --build
docker compose -f deploy/docker/compose.yml ps
docker compose -f deploy/docker/compose.yml logs --tail=100
```

公开粘贴日志前先检查是否包含敏感数据。`gsmsniffer healthcheck` 默认探测前端与后端；仅在有意覆盖探测目标时设置 `GSMSNIFFER_HEALTHCHECK_URL`。双端口任一健康检查失败即视为失败；URL 覆盖改变探测目标，不改变监听端口。它只检查 HTTP 存活；`/readyz` 与能力接口提供补充信息（启用鉴权时需提供令牌）。这些都不证明已连接的 SDR 可用。

基础 Compose 文件已启用 API 监听器。`compose.api.yml` 保留为现有命令行的空兼容覆盖；添加它不再启用原本未启用的端口。

基础 Compose 已启用独立 API；以下旧命令仍可用，`compose.api.yml` 仅保留空兼容覆盖，不改变监听状态：

```bash
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.api.yml up -d --build
```

两个监听器共用所选鉴权模式；宿主 UI 18083 与 API 8083 默认仅绑定回环。后端仅提供 API/健康路由，`/` 返回 404。两端共用可选鉴权配置；后端根路径不提供前端页面。SSH 隧道仍是可选项：`ssh -L 18083:127.0.0.1:18083 USER@HOST`；请独立验证 SSH 主机密钥。本项目不存储私有主机或 SSH 密码。

### 受信任局域网 HTTP

无需域名或 HTTPS 证书时，可显式允许局域网访问。保留已选择的鉴权配置、数据卷、镜像 `addxemmm/gsmsniffer:2.1` 和 `restart: "no"`，仅修改部署环境文件中的宿主绑定地址：

```dotenv
GSMSNIFFER_BIND=0.0.0.0
GSMSNIFFER_API_BIND=0.0.0.0
GSMSNIFFER_PORT=18083
GSMSNIFFER_API_PORT=8083
```

```bash
# 保留现有项目名与环境文件；不要创建第二个部署。
# 文件鉴权时，两个命令都保留 -f deploy/docker/compose.auth.yml。
docker compose --env-file /absolute/path/to/deployment.env -f deploy/docker/compose.yml config --quiet
docker compose --env-file /absolute/path/to/deployment.env -f deploy/docker/compose.yml up -d --no-build
# 从另一台受信任局域网客户端执行；HOST 为服务器的 RFC1918 私有 IPv4 地址。
curl --fail http://HOST:18083/healthz
curl --fail http://HOST:8083/healthz
```

浏览器访问 `http://HOST:18083`；直接 API 基址为 `http://HOST:8083/api/v1`。前端通过 18083 同源接口登录和操作，不需要跨域访问 8083。使用既有 Compose 项目名（如原命令有 `-p`，继续带上）和同一个环境文件，以保留原数据卷。后续更新仍应传入该环境文件，避免意外恢复 loopback。

控制台仅在回环地址或字面量 RFC1918 私有 IPv4 主机上允许 HTTP 提交令牌；也支持 HTTPS。局域网主机名不会自动受信任：请使用私有 IPv4 地址或配置 HTTPS。**HTTP 不加密 Bearer 令牌与数据。** 仅在受信任局域网使用此选项；阻止 Internet 端口转发，并使用适当的宿主/网络防火墙规则将入口限制为预期客户端。绑定 `0.0.0.0` 监听每个 IPv4 接口，而不仅是局域网接口；它不是访问控制规则。从第二台局域网机器验证访问，并确认不受信任网络无法到达任一端口。启用鉴权时 API 需要 Bearer 令牌；否则任何可达客户端都能管理任务与数据；浏览器传输检查不能替代防火墙保护。

**HTTP 明文传输 Token 与数据。** `0.0.0.0` 表示所有 IPv4 网卡，不会自动限制为局域网；须结合宿主及网络边界规则限制可信来源，禁止公网端口转发。浏览器的地址检查不代替防火墙，配置 Token 时直接 API 调用须携带 Token；未配置时所有可达客户端均可匿名管理任务与数据。扩大网络监听不会启用 RF 设备、创建任务或改变不开机自启策略。

## 4. 屏蔽实验集成

### BlackSDR / B210 USB 集成

对于兼容 BlackSDR 的 B210 板卡，使用 UHD 4.1 镜像构建与 `compose.blacksdr.yml`。不要假设 Ettus 原厂 FPGA 与克隆板卡兼容。复用操作员 LTE/GSM 安装中**已经验证且匹配**的 FPGA、FX3 固件与引导加载程序；将其哈希保存在私有部署记录中。厂商固件不在本仓库或镜像中再分发。

```dotenv
GSMSNIFFER_MODE=shielded
GSMSNIFFER_DEVICE_ARGS=uhd,type=b200,serial=SERIAL
GSMSNIFFER_RX_GAIN=24
GSMSNIFFER_PPM=0
GSMSNIFFER_USB_BUS_PATH=/dev/bus/usb/BUS
GSMSNIFFER_UHD_IMAGES_PATH=/absolute/path/to/validated-uhd-images
```

使用实际设备发现结果替换 `SERIAL`、`BUS` 与固件目录。宿主管理 IP **不是** USB USRP 的 `addr`。固件目录必须包含针对该确切板卡/UHD 组合验证过的 `usrp_b210_fpga.bin`、`usrp_b200_fw.hex` 与 `usrp_b200_bl.img`。容器通过 `UHD_IMAGES_DIR=/opt/uhd-images` 读取它；应用不会向 EEPROM 烧写任何固件。UHD 可能在设备初始化期间加载设备 RAM/FPGA。

服务以 UID 10001 运行且无任何能力。挂载前确保目录可遍历、非密钥固件文件可读；保持父部署目录私有。

```bash
chmod 0755 "$GSMSNIFFER_UHD_IMAGES_PATH"
chmod 0644 "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b210_fpga.bin \
  "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b200_fw.hex \
  "$GSMSNIFFER_UHD_IMAGES_PATH"/usrp_b200_bl.img
```

```bash
# 首先确认没有任何 LTE/GSM 收发信机、eNB 或其他接收程序占用此设备。
# 不要自动停止其他服务或探测忙碌的射频设备。
docker compose --env-file /absolute/path/to/deployment.env \
  -f deploy/docker/compose.yml -f deploy/docker/compose.blacksdr.yml config --quiet
docker compose --env-file /absolute/path/to/deployment.env \
  -f deploy/docker/compose.yml -f deploy/docker/compose.blacksdr.yml up -d --no-build
```

仅挂载选定的 USB 总线，而不是完整 USB 树；该总线上的设备对现有非 root 应用用户可访问。总线挂载可容忍固件初始化期间设备编号变化。重新插拔或移动 USB 端口后应重新检查路径。两个宿主路径都必须存在。每次更新都保留基础与 BlackSDR 覆盖文件；**不要**将通用 shielded 覆盖与此覆盖合并使用。此配置使用隔离的 `shielded_data`，保持原 demo 卷不动，并保留 `restart: "no"`、两个管理端口与现有鉴权模式。仅部署不会启动扫描。

`GSMSNIFFER_DEVICE_ARGS`、`GSMSNIFFER_RX_GAIN` 与 `GSMSNIFFER_PPM` 是部署设置，不是 HTTP 命令参数。扫描及后续选定频点采集以独立进程参数接收相同设置。从有界的仅接收频点扫描开始；空结果表示该时段未解码到信道，绝不代表可以编造演示结果。仅 USB 发现或探测成功不能证明接收正常。将 RF 结果与管理健康和构建测试分开记录。

实际部署请选择 `shielded`，频点与后续采集均来自真实运行路径，绝不回退生成 `999` 演示记录。真实数据卷与原演示数据隔离。一次只允许一个程序使用同一 SDR；LTE/GSM 管理容器运行不等于无线进程占用，但开启其小区前必须先停止本工具任务。仅对屏蔽室/箱内自有测试系统接收；不启动发射。

仅屏蔽室/屏蔽箱内已验证的自有测试 SIM 与终端符合要求。连接 RF 路径前确认屏蔽。单一 `addxemmm/gsmsniffer:2.1` 镜像已包含 gr-gsm/tshark。安装这些依赖**不授予设备访问权限**，也不会激活 RF 任务。demo 与 shielded 集成使用同一镜像；不需要单独的镜像标签或构建目标。

2.1 使用一个完整依赖镜像。默认 demo、无 USB 映射，启用依赖不等于启用硬件权限或开始任务。

在选择 `GSMSNIFFER_MODE=shielded` 之前，操作员必须单独审阅驱动/设备兼容性、确切 USB 设备权限、适用组 ID 与 RF 适配器支持。对于实际设备，尽量使用最窄可用的设备映射；绝不映射整个 `/dev` 或启用特权/宿主网络。不要假设 demo Compose 文件就是完整的硬件部署方案。

BlackSDR 镜像使用 Ubuntu 22.04 的 UHD 4.1、GNU Radio 3.10，以及固定 Debian gr-gsm 源码编译产物，见 [组件与源码说明](../THIRD_PARTY_NOTICES.md)。管理后端为 Go，不代表完整镜像无 Python。构建、依赖可用性、SDR 设备兼容和真实 RF 采集是不同验收层级。

### 显式集成覆盖

`deploy/docker/compose.shielded.yml` 是显式启用的 **rootful Linux** 集成模板。它设置 `user=0:0`，丢弃所有能力后仅添加 `NET_RAW`，通过字符设备主设备号 189 的 cgroup 规则暴露 `/dev/bus/usb`，并使用 `HOME=/tmp`。这会授予 USB 总线访问权限，而不仅是单个设备；请针对实际硬件审阅并缩小挂载/规则。默认 Compose 命令从不加载它。它改变运行时模式、设备权限与状态隔离，而不改变镜像版本。它使用独立的 `shielded_data` 卷，避免 root 写入的状态破坏非 root demo 卷。

`tshark -p` 禁用混杂模式。除非有证据表明必要，否则有意不授予 `NET_ADMIN`；实际 dumpcap/内核/设备权限行为仍需实验室验收。该覆盖保留桥接网络、只读根文件系统、no-new-privileges 且不自动创建任务。不使用 `privileged`。若复用同一 Compose 项目，先停止 demo。

```bash
# 仅在物理屏蔽与自有设备检查完成后执行；这会启动服务，而非启动 RF 任务。
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.shielded.yml config --quiet
docker compose -f deploy/docker/compose.yml -f deploy/docker/compose.shielded.yml up -d --build
```

该模板明确提升容器到受限 root 并暴露 USB 总线；不是默认部署，不是硬件权限已验证的证明。rootless 或特殊用户命名空间环境需单独适配。切换回 demo 时用基础 Compose 重建，确保无 USB 映射和额外能力残留。

仅编写这些文件并未验证 RF 操作。将实际 SDR 型号、驱动版本、容器摘要、屏蔽检查、自有设备与有界测试结果记录在私有实验室记录中；仅发布脱敏摘要。

## 5. 升级、回滚与清理

升级前记录当前镜像摘要并私下备份数据。当前部署使用 `addxemmm/gsmsniffer:2.1`；在删除旧 registry 标签前保存本地回滚镜像。拉取已确认的版本标签或摘要，停止旧容器，使用相同的经审阅配置重建，并先运行 demo 冒烟测试。若验收失败，停止它并恢复先前的摘要重建。不要对同一 SDR 运行两个实例。

停止服务前先停止任务。需要时通过管理 API 清空观察（启用鉴权时先鉴权），然后停止容器。移除容器/卷与删除私有备份是分开的动作。没有部署脚本会发布产物或隐式启动任务。
