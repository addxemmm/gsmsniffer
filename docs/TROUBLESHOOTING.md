# Troubleshooting and FAQ / 故障排查与常见问题 — gsmsniffer 2.1

Start with read-only evidence. Never delete the data volume or repeatedly
recreate containers to "reset" a fault. Host and RF commands run only on the
server; RF experiments require owned devices and effective shielding.
先做只读取证；不要用删卷或反复重建掩盖故障。射频操作仅在授权服务器与屏蔽环境执行。

## 1. First-response checks / 第一步检查

```bash
# Host / 宿主机
docker compose -f deploy/docker/compose.yml ps
docker compose -f deploy/docker/compose.yml logs --tail=150
docker inspect --format '{{.State.Status}} {{.State.Health.Status}} {{.HostConfig.RestartPolicy.Name}}' \
  "$(docker compose -f deploy/docker/compose.yml ps -q gsmsniffer)"

# Container / 容器内（将 CONTAINER 替换为实际容器名/ID）
docker exec CONTAINER /usr/local/bin/gsmsniffer version
docker exec CONTAINER /usr/local/bin/gsmsniffer healthcheck
docker exec CONTAINER cat /var/lib/gsmsniffer/state.json   # 含观察元数据，私下查看 / private

# Listener / API checks
curl -i -sS http://127.0.0.1:18083/healthz
curl -i -sS http://127.0.0.1:8083/healthz
curl -i -sS http://127.0.0.1:18083/api/v1/auth
curl -i -sS http://127.0.0.1:8083/api/v1/status
```

Add `-H "Authorization: Bearer TOKEN"` to management calls when authentication
is configured. Health is liveness only; it does not prove RF access, shielding
or successful reception. 健康检查只代表 HTTP 存活。

## 2. Startup failures / 启动立即失败

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Container exits; log says token length/characters | `GSMSNIFFER_TOKEN` or token file has <32 non-whitespace chars, or file empty/missing/unreadable | Provide a valid ≥32 non-whitespace random token; check ownership for UID 10001 (`chown 10001:10001`, `0400`). Startup intentionally fails rather than anonymous / 令牌配置错误不会降级 |
| Container exits; invalid mode | `GSMSNIFFER_MODE` not `demo` or `shielded` | Fix Compose/env value / 修正模式 |
| Container exits; duration error | `GSMSNIFFER_MAX_DURATION_SECONDS` not integer `1..3600` | Fix value (default 300) / 修正时长 |
| Container exits; receiver parameter error | `GSMSNIFFER_RX_GAIN` not finite `0..76`, `GSMSNIFFER_PPM` not integer `-200..200`, or `GSMSNIFFER_DEVICE_ARGS` >512 bytes/control characters | Correct receiver deployment settings; these are not HTTP parameters / 修正接收参数 |
| Container exits; address in use | Host ports conflict or container addresses bad | Check `ss -ltnp` for `18083`/`8083`; override `GSMSNIFFER_PORT`/`GSMSNIFFER_API_PORT` and set distinct values / 检查端口占用 |
| Token file mount error in Compose | `compose.auth.yml` requires `GSMSNIFFER_TOKEN_PATH` absolute path; file must exist | Set the variable and verify path/permissions; do not point to a directory / 配置并核对令牌文件 |
| BlackSDR overlay refuses to start | Missing `GSMSNIFFER_DEVICE_ARGS`, `GSMSNIFFER_USB_BUS_PATH` or `GSMSNIFFER_UHD_IMAGES_PATH`, or paths absent | Required host paths must exist; firmware must contain `usrp_b210_fpga.bin`, `usrp_b200_fw.hex`, `usrp_b200_bl.img` and be readable by UID 10001 / 核对路径与权限 |
| Compose creates an empty firmware dir | `bind.create_host_path` disabled for firmware; wrong path | Fix the path; never let Compose create placeholder firmware / 修正路径 |

## 3. Access, auth and network / 访问、鉴权与网络

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| `/api/v1/status` returns `401 unauthorized`, `WWW-Authenticate: Bearer realm="gsmsniffer"` | Authentication is configured and header missing/wrong | Enter the same token in the console (`控制台连接` → `Bearer token`) or send `Authorization: Bearer TOKEN`; check `GET /api/v1/auth` for `required` / 输入或携带正确令牌 |
| Console stays disconnected | Token required or wrong; or server offline | Check auth dialog error and server logs; reload after token change / 核对令牌与服务状态 |
| `/` on `8083` returns `404` | API-only listener serves no HTML | Use `http://HOST:18083` for the console; APIs are on both origins / 后台不提供界面 |
| Token missing/unexpected after restart | Env/Compose values changed or `compose.auth.yml` omitted; or `GSMSNIFFER_TOKEN` still set in `.env` | Inspect `docker compose ... config` and container env (do not print secret in shared logs); use file token via `compose.auth.yml`; empty env token does not disable a token file / 核对 Compose 与文件令牌 |
| `403 origin_forbidden` | Browser/API request carried a non-same-origin `Origin` header | Access console via its own origin; do not send cross-origin requests to the API / 同源访问 |
| Cannot use token over HTTP to a LAN hostname | Console only allows HTTP token submission for loopback/literal RFC1918 IPv4 or HTTPS | Use the server's private IPv4, or HTTPS / SSH tunnel / 使用私有 IP 或 HTTPS |
| Login works from server but not LAN | Host bindings still loopback | Explicitly set `GSMSNIFFER_BIND=0.0.0.0` and `GSMSNIFFER_API_BIND=0.0.0.0`, recreate; restrict ingress and never forward to the Internet / 显式改绑定并限制来源 |
| `18083`/`8083` not reachable from remote | Loopback-only by design | Use `ssh -L 18083:127.0.0.1:18083 USER@HOST`, or reviewed LAN binding + firewall restrictions / 使用隧道或可信局域网 |

## 4. Jobs, selection and capture / 任务、频点选择与采集

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| `POST /api/v1/jobs` returns `409 busy` | A job is already running | Wait for finish or `DELETE /api/v1/jobs/{id}`; check `GET /api/v1/status` / 先停止当前任务 |
| `400 invalid_request` missing acknowledgment | `shielded_ack` is not `true` | Explicitly confirm ownership + shielding; it is mandatory and not inferred / 必须显式确认屏蔽 |
| `400 invalid_request` frequency or field error | Frequency outside GSM900 925.2–959.8 or DCS1800 1805.2–1879.8, not on 0.2 MHz step, duration out of range, kind/mode invalid, or fields mixed | Use the scan-first flow; capture needs a selectable row's exact values; remove scan-only fields from capture and vice versa / 使用扫描结果并遵守字段与范围 |
| `404 not_found` job | Wrong/unknown/canonical job ID | Use the 32-hex lowercase job ID from a listing or create response / 核对任务 ID |
| `404`/`400` capture using a frequency | Selected row is from a running, failed or cleared scan, belongs to another runtime mode, or is a legacy unlinked observation | Run a new scan, wait until finished/cancelled, select a `selectable:true` row / 重新扫描并选择可用频点 |
| Capture button disabled / "selection expired" | A scan is running, observations were cleared, selection no longer selectable, or token/connection missing | Finish/stop the scan; refresh frequencies; after clearing observations run a new scan / 刷新并重新扫描 |
| Job ends `failed` with dependency error | Required binary missing or process exited before deadline | Check `GET /api/v1/capabilities` and `docker compose logs`; only the shipped `2.1` image includes gr-gsm/tshark / 检查镜像与依赖 |
| Scan finishes with zero frequencies | No decodable channel was observed in that interval (or shielded hardware not effective) | This is a real result; verify band/antenna/shielding/hardware separately. Do not expect synthetic rows in `shielded` / 空结果如实返回，不代表可伪造数据 |
| Job duration or no finish | Duration limit reached or task crosses deployment changes | Enforce small durations first; poll `GET /api/v1/jobs/{id}`; cancel explicitly / 控制时长并轮询状态 |
| After restart old running job is `failed` | Manager deliberately does not resume jobs | Expected; create a new bounded job after verifying hardware / 重启不恢复任务 |
| `DELETE /api/v1/jobs/{id}` returns job still running briefly | Cancellation sends TERM, waits, then group KILL | Poll until state becomes cancelled/failed; do not start conflicting jobs / 轮询等待结束 |

## 5. Observations, demo and hardware / 观察、演示与硬件

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Observations show `source=demo` / DEMO banner | Service is in default `demo` mode | Expected synthetic data. For real operation use reviewed `shielded` deployment; do not present demo data as measurements / 演示数据不可当实测 |
| Observations show `source=unknown` | Older/unverified retained state | Run a new scan/capture; use source per record, not the current mode / 按记录来源判断 |
| IMSI appears masked | Permanent privacy design; no unmask endpoint | Use the masked identity only; never attempt to reconstruct raw identities / 永久脱敏 |
| SMS text missing/redacted | Event-only SMS design; plaintext bodies are not stored/requested | Record counts/events only; do not expect message content / 不保存正文 |
| SMS capture mode shows no message text but other fields | Same as above | Intended; observe kind/timestamp/identity/source / 属设计行为 |
| Capture frequency range vs actual SDR coverage | Backend validates band/range steps; SDR/driver coverage is separate | Confirm hardware and antenna support; don't bypass by editing docs/manual calls / 后端仅校验范围，硬件覆盖另验 |
| Capabilities lists binaries false | Wrong image or missing dependencies | Use the single complete `addxemmm/gsmsniffer:2.1` image; check logs / 使用完整镜像 |
| BlackSDR/USRP not detected | USB bus path/serial wrong, firmware set mismatch, device busy, power/USB3 | Verify explicit `GSMSNIFFER_DEVICE_ARGS` serial (`uhd,type=b200,serial=...`), USB bus path, validated UHD 4.1 firmware dir and that no other LTE/GSM process owns the device. Do not probe a busy radio / 核对序列号、总线、固件与占用 |

## 6. Data, cleanup and upgrades / 数据、清理与升级

| Symptom / 现象 | Cause / 原因 | Action / 处理 |
|---|---|---|
| Observations/jobs disappeared after `down -v` | Volume was deleted | Never use `-v` unless deletion is intended; restore private backup if available / 禁止随意 `down -v` |
| State file rejected at startup | Malformed/oversized (`>2 MiB`) state | Stop service, back up the file privately, inspect or start with a fresh data directory intentionally; do not silently ignore errors / 私下检查或显式更换数据目录 |
| Selected frequency invalid after clearing | Catalog is derived from retained scan observations | Run a new scan; clearing is irreversible / 清空后需重新扫描 |
| Mode changed and old records appear mixed | Per-record `source` preserves history | Do not assume all records match the current mode; filter by source / 按 source 区分 |
| Token rotation required | Token is read at startup (file preferred) | Replace token file content, restart service, update browser/API clients; release ownership back to 10001 / 替换文件并重启 |
| Upgrade/rollback needed | Current tag is `addxemmm/gsmsniffer:2.1` | Follow [DEPLOY.md](DEPLOY.md): record digest/backup, pull confirmed tag/digest, stop old container, recreate with the same reviewed overlays, smoke demo first, restore previous digest on failure / 按部署文档升级回滚 |

## 7. Error codes and envelope / 错误码与响应结构

All JSON responses use:

```json
{"code":"ok","message":"...","data":{},"request_id":"32-hex"}
```

`X-Request-ID` matches `request_id`. Use HTTP status as the primary signal.
Keep `request_id` when reporting issues; never publish tokens or raw captures.
HTTP 状态是主要判断依据；报告问题时保留 `request_id`。

| HTTP | `code` examples | Meaning / 含义 |
|---:|---|---|
| 200/202 | `ok`, `accepted` | Success / accepted job / 成功或已接受任务 |
| 400 | `invalid_request`, `invalid_json` | Malformed JSON, unknown field, invalid parameters / 参数错误 |
| 401 | `unauthorized` | Missing/invalid bearer token / 令牌错误 |
| 403 | `origin_forbidden` | Cross-origin management request / 跨源被拒绝 |
| 404 | `not_found` | Unknown route/job / 不存在 |
| 405 | `method_not_allowed` | Wrong method, see `Allow` / 方法错误 |
| 409 | `busy` | Another job is active / 已有任务运行 |
| 413 | `payload_too_large` | JSON body exceeds limit / 请求体过大 |
| 415 | `unsupported_media_type` | `Content-Type` not `application/json` / 媒体类型错误 |
| 500 | `internal_error` | Internal operation failed / 内部错误 |
| 503 | `unavailable` | Required runtime or dependency unavailable / 运行依赖不可用 |

## 8. FAQ / 常见问题

**Does the service start a scan on boot? / 启动会自动扫描吗？**
No. Startup and container restart create no jobs. 不会，启动和重启均不创建任务。

**Can I enter a frequency manually for capture? / 可以手动输入频率采集吗？**
No. Capture must reference a `selectable:true` row from a finished or cancelled
scan in the current runtime mode via `scan_job_id`, `band` and `frequency_mhz`.
不可以，必须先扫描完成/停止后选择可用频点。

**Why can't I select a frequency while scanning? / 扫描运行中为何不能选择？**
Running scans remain visible with `selectable:false`; wait until finished or
cancelled. 运行中只可见不可选。

**What happens to the selection after I clear observations? / 清空观察后已选频点？**
The selection becomes invalid; the UI notifies and requires a new scan.
已选频点失效，需重新扫描。

**Where is the SMS content? / 短信正文在哪里？**
It is not collected, stored or exported. Only redacted event observations with
timestamp/source/kind are kept. 正文不采集、不保存、不导出。

**Is `demo` safe? Does it touch my SDR? / demo 会访问 SDR 吗？**
Default Compose has no USB mapping, no capabilities and no host network; demo
generates synthetic observations and never opens RF hardware. 默认 demo 不映射
USB，不访问射频硬件。

**Can I run a real scan in the same container? / 同一容器能直接实机扫描吗？**
Only after an explicitly reviewed shielded deployment with appropriate device
access and owned, shielded hardware. Do not combine generic and BlackSDR
overlays. 必须经显式屏蔽部署与已核验硬件。

**How many observations/jobs are kept? / 保留多少数据？**
At most 1,000 observations and 100 jobs in `state.json`; older entries are
evicted. 最多 1000 条观察与 100 条任务。

**Why is the console rejecting my HTTP token over a hostname? / 为何主机名 HTTP 登录被拒？**
Browser token submission over HTTP is only permitted for loopback or literal
RFC1918 IPv4 hosts, or HTTPS. Use the private IP address or HTTPS/SSH tunnel.
只允许回环、私有 IPv4 字面量或 HTTPS。

**Is an empty scan a failure? / 空扫描是失败吗？**
No. In shielded mode an empty result means no channel was decoded in the
bounded interval. Verify shielding, band, antenna, gain and hardware separately.
空结果只是该时段未解码到信道，不是自动失败或伪造数据的理由。
