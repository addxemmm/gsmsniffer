# 故障排查与常见问题 — gsmsniffer 2.1

[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

先做只读取证；不要用删除数据卷或反复重建容器来“重置”故障。宿主与射频命令仅在
服务器上执行；射频实验需要自有设备与有效屏蔽。

## 1. 第一步检查

```bash
# 宿主机
docker compose -f deploy/docker/compose.yml ps
docker compose -f deploy/docker/compose.yml logs --tail=150
docker inspect --format '{{.State.Status}} {{.State.Health.Status}} {{.HostConfig.RestartPolicy.Name}}' \
  "$(docker compose -f deploy/docker/compose.yml ps -q gsmsniffer)"

# 容器内（将 CONTAINER 替换为实际容器名/ID）
docker exec CONTAINER /usr/local/bin/gsmsniffer version
docker exec CONTAINER /usr/local/bin/gsmsniffer healthcheck
docker exec CONTAINER cat /var/lib/gsmsniffer/state.json   # 含观察元数据，私下查看

# 监听器 / API 检查
curl -i -sS http://127.0.0.1:18083/healthz
curl -i -sS http://127.0.0.1:8083/healthz
curl -i -sS http://127.0.0.1:18083/api/v1/auth
curl -i -sS http://127.0.0.1:8083/api/v1/status
```

启用鉴权时，为管理调用添加 `-H "Authorization: Bearer TOKEN"`。健康检查只表示
HTTP 存活；不证明射频访问、屏蔽有效或成功接收。

## 2. 启动立即失败

| 现象 | 原因 | 处理 |
|---|---|---|
| 容器退出；日志提示令牌长度/字符 | `GSMSNIFFER_TOKEN` 或令牌文件少于 32 个非空白字符，或文件为空/缺失/不可读 | 提供有效的至少 32 个非空白字符的随机令牌；核对 UID 10001 的属主（`chown 10001:10001`、`0400`）。启动有意失败而不是匿名运行 |
| 容器退出；模式无效 | `GSMSNIFFER_MODE` 不是 `demo` 或 `shielded` | 修正 Compose/环境值 |
| 容器退出；时长错误 | `GSMSNIFFER_MAX_DURATION_SECONDS` 不是 `1..3600` 的整数 | 修正该值（默认 300） |
| 容器退出；接收器参数错误 | `GSMSNIFFER_RX_GAIN` 不是 `0..76` 的有限数，`GSMSNIFFER_PPM` 不是 `-200..200` 的整数，或 `GSMSNIFFER_DEVICE_ARGS` 超过 512 字节/含控制字符 | 修正接收器部署设置；它们不是 HTTP 参数 |
| 容器退出；地址已被占用 | 宿主端口冲突或容器地址错误 | 用 `ss -ltnp` 检查 `18083`/`8083`；覆盖 `GSMSNIFFER_PORT`/`GSMSNIFFER_API_PORT` 并设置为不同值 |
| Compose 中令牌文件挂载错误 | `compose.auth.yml` 要求 `GSMSNIFFER_TOKEN_PATH` 为绝对路径；文件必须存在 | 设置该变量并核对路径/权限；不要指向目录 |
| BlackSDR 覆盖文件拒绝启动 | 缺少 `GSMSNIFFER_DEVICE_ARGS`、`GSMSNIFFER_USB_BUS_PATH` 或 `GSMSNIFFER_UHD_IMAGES_PATH`，或路径不存在 | 所需宿主路径必须存在；固件必须包含 `usrp_b210_fpga.bin`、`usrp_b200_fw.hex`、`usrp_b200_bl.img` 且 UID 10001 可读 |
| Compose 创建了空固件目录 | 固件的 `bind.create_host_path` 已禁用；路径错误 | 修正路径；绝不能让 Compose 创建占位固件 |

## 3. 访问、鉴权与网络

| 现象 | 原因 | 处理 |
|---|---|---|
| `/api/v1/status` 返回 `401 unauthorized`、`WWW-Authenticate: Bearer realm="gsmsniffer"` | 已配置鉴权且请求头缺失/错误 | 在控制台输入相同令牌（`控制台连接` → `Bearer token`）或发送 `Authorization: Bearer TOKEN`；检查 `GET /api/v1/auth` 的 `required` |
| 控制台一直未连接 | 需要令牌或令牌错误；或服务器离线 | 检查鉴权对话框错误与服务端日志；更换令牌后重新加载 |
| `8083` 上的 `/` 返回 `404` | 仅 API 监听器不提供 HTML | 控制台使用 `http://HOST:18083`；两个源都提供 API |
| 重启后令牌缺失/异常 | 环境/Compose 值已变更或遗漏 `compose.auth.yml`；或 `.env` 中仍设置了 `GSMSNIFFER_TOKEN` | 检查 `docker compose ... config` 与容器环境（不要在共享日志中打印密钥）；通过 `compose.auth.yml` 使用文件令牌；空环境令牌不会禁用令牌文件 |
| `403 origin_forbidden` | 浏览器/API 请求带有非同源 `Origin` 头 | 通过控制台自己的源访问；不要向 API 发送跨源请求 |
| 无法通过 HTTP 用局域网主机名提交令牌 | 控制台仅允许通过 HTTP 向回环或 RFC1918 IPv4 字面量或 HTTPS 提交令牌 | 使用服务器的私有 IPv4，或 HTTPS/SSH 隧道 |
| 服务器本机可登录但局域网不可 | 宿主绑定仍为回环 | 显式设置 `GSMSNIFFER_BIND=0.0.0.0` 与 `GSMSNIFFER_API_BIND=0.0.0.0` 并重建；限制入口且绝不转发到 Internet |
| 远程无法访问 `18083`/`8083` | 按设计仅绑定回环 | 使用 `ssh -L 18083:127.0.0.1:18083 USER@HOST`，或经审阅的局域网绑定 + 防火墙限制 |

## 4. 任务、频点选择与采集

| 现象 | 原因 | 处理 |
|---|---|---|
| `POST /api/v1/jobs` 返回 `409 busy` | 已有任务运行 | 等待完成或 `DELETE /api/v1/jobs/{id}`；检查 `GET /api/v1/status` |
| `400 invalid_request` 缺少确认 | `shielded_ack` 不为 `true` | 显式确认归属 + 屏蔽；这是必填且不会自动推断 |
| `400 invalid_request` 频率或字段错误 | 频率超出 GSM900 925.2–959.8 或 DCS1800 1805.2–1879.8，未按 0.2 MHz 步进，时长越界，类型/模式无效，或字段混用 | 使用先扫描后采集流程；采集需要可选行的精确值；采集请求移除仅扫描字段，反之亦然 |
| `404 not_found` 任务 | 任务 ID 错误/未知/规范格式不符 | 使用列表或创建响应中的 32 位小写十六进制任务 ID |
| `404`/`400` 使用某频率采集 | 所选行来自运行中、失败或已清空的扫描，属于另一运行模式，或是旧版无关联观察 | 重新扫描，等待完成/取消，选择 `selectable:true` 的行 |
| 采集按钮禁用 /“选择已过期” | 有扫描正在运行、观察已被清空、选择不再可选，或缺少令牌/连接 | 完成/停止扫描；刷新频点；清空观察后重新扫描 |
| 任务以 `failed` 结束并报依赖错误 | 缺少所需二进制或进程在截止前退出 | 检查 `GET /api/v1/capabilities` 与 `docker compose logs`；只有随附的 `2.1` 镜像包含 gr-gsm/tshark |
| 扫描完成但频点为零 | 该时间段未观察到可解码信道（或屏蔽硬件未生效） | 这是真实结果；另行核对频段/天线/屏蔽/硬件。不要在 `shielded` 中期待合成行 |
| 任务持续到时长上限或未完成 | 达到时长上限，或任务跨越部署变更 | 先采用较短时长；轮询 `GET /api/v1/jobs/{id}`；显式取消 |
| 重启后旧运行任务为 `failed` | 管理器有意不恢复任务 | 预期行为；核对硬件后创建新的有界任务 |
| `DELETE /api/v1/jobs/{id}` 返回任务仍在短暂运行 | 取消先发送 TERM，等待，然后向进程组发送 KILL | 轮询直到状态变为 cancelled/failed；不要启动冲突任务 |

## 5. 观察、演示与硬件

| 现象 | 原因 | 处理 |
|---|---|---|
| 观察显示 `source=demo` / DEMO 横幅 | 服务处于默认 `demo` 模式 | 预期为合成数据。真实运行请使用经审阅的 `shielded` 部署；不要把 demo 数据当作测量结果 |
| 观察显示 `source=unknown` | 较旧/未验证的保留状态 | 重新扫描/采集；按每条记录的 source 判断，而不是当前模式 |
| IMSI 显示为已遮蔽 | 永久隐私设计；无解脱敏端点 | 仅使用已遮蔽身份；绝不尝试还原原始身份 |
| 短信正文缺失/已脱敏 | 短信仅事件设计；不保存/请求明文正文 | 仅记录计数/事件；不要期待消息内容 |
| 短信采集模式没有消息正文但有其他字段 | 同上述设计 | 预期行为；观察 kind/timestamp/identity/source |
| 采集频率范围与实际 SDR 覆盖 | 后端校验频段/范围步进；SDR/驱动覆盖是另一回事 | 确认硬件与天线支持；不要通过修改文档或手动调用绕过 |
| 能力列表中的二进制为 false | 镜像错误或缺少依赖 | 使用单一完整镜像 `addxemmm/gsmsniffer:2.1`；检查日志 |
| 未检测到 BlackSDR/USRP | USB 总线路径/序列号错误、固件集不匹配、设备被占用、供电/USB3 问题 | 核对显式 `GSMSNIFFER_DEVICE_ARGS` 序列号（`uhd,type=b200,serial=...`）、USB 总线路径、已验证的 UHD 4.1 固件目录，以及没有其他 LTE/GSM 进程占用设备。不要探测被占用的射频设备 |

## 6. 数据、清理与升级

| 现象 | 原因 | 处理 |
|---|---|---|
| `down -v` 后观察/任务消失 | 数据卷已被删除 | 除非确实要删除，否则绝不使用 `-v`；如有私下备份则恢复 |
| 启动时状态文件被拒绝 | 状态格式错误/过大（`>2 MiB`） | 停止服务，私下备份该文件，检查或有意使用全新数据目录启动；不要静默忽略错误 |
| 清空后所选频点失效 | 目录派生自保留的扫描观察 | 重新扫描；清空不可逆 |
| 更改模式后旧记录混杂 | 每条记录的 `source` 保留历史 | 不要假设所有记录都匹配当前模式；按 source 过滤 |
| 需要轮换令牌 | 令牌在启动时读取（文件优先） | 替换令牌文件内容，重启服务，更新浏览器/API 客户端；将属主归还给 10001 |
| 需要升级/回滚 | 当前标签为 `addxemmm/gsmsniffer:2.1` | 按 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)：记录摘要/备份，拉取确认的标签/摘要，停止旧容器，使用相同的经审阅覆盖文件重建，先做 demo 冒烟，失败时恢复先前的摘要 |

## 7. 错误码与响应结构

所有 JSON 响应均使用：

```json
{"code":"ok","message":"...","data":{},"request_id":"32-hex"}
```

`X-Request-ID` 与 `request_id` 一致。以 HTTP 状态作为主要判断依据。报告问题时
保留 `request_id`；绝不发布令牌或原始抓包。

| HTTP | `code` 示例 | 含义 |
|---:|---|---|
| 200/202 | `ok`, `accepted` | 成功 / 已接受任务 |
| 400 | `invalid_request`, `invalid_json` | JSON 格式错误、未知字段、无效参数 |
| 401 | `unauthorized` | 缺少/无效 Bearer 令牌 |
| 403 | `origin_forbidden` | 跨源管理请求 |
| 404 | `not_found` | 未知路由/任务 |
| 405 | `method_not_allowed` | 方法错误，参见 `Allow` |
| 409 | `busy` | 另一个任务正在运行 |
| 413 | `payload_too_large` | JSON 请求体超过限制 |
| 415 | `unsupported_media_type` | `Content-Type` 不是 `application/json` |
| 500 | `internal_error` | 内部操作失败 |
| 503 | `unavailable` | 所需运行时或依赖不可用 |

## 8. 常见问题

**启动会自动扫描吗？**
不会。启动与容器重启均不创建任务。

**可以手动输入频率采集吗？**
不可以。采集必须通过 `scan_job_id`、`band` 与 `frequency_mhz` 引用当前运行模式
下已完成或已取消扫描的 `selectable:true` 行。

**扫描运行中为何不能选择？**
运行中的扫描保持可见但 `selectable:false`；等待完成或取消。

**清空观察后已选频点会怎样？**
选择失效；界面会提示并要求重新扫描。

**短信正文在哪里？**
正文不采集、不保存、不导出。仅保留带 timestamp/source/kind 的脱敏事件观察。

**`demo` 安全吗？会访问我的 SDR 吗？**
默认 Compose 无 USB 映射、无能力、无宿主网络；demo 生成合成观察，从不打开射频
硬件。

**同一容器能直接实机扫描吗？**
只有在显式审阅的屏蔽部署具备适当设备访问权限且使用自有屏蔽硬件后才可进行。
不要叠加通用屏蔽覆盖与 BlackSDR 覆盖。

**保留多少观察/任务？**
`state.json` 中最多 1,000 条观察与 100 个任务；更旧的条目会被淘汰。

**为何主机名 HTTP 登录被拒？**
通过 HTTP 提交浏览器令牌仅允许回环或 RFC1918 IPv4 字面量主机，或 HTTPS。请
使用私有 IP 地址或 HTTPS/SSH 隧道。

**空扫描是失败吗？**
不是。屏蔽模式下空结果表示在有界时间区间内未解码到任何信道。另行核对屏蔽、
频段、天线、增益与硬件。
