# REST API v1

[English](API.md) | [简体中文](API.zh-CN.md)

直接后端基址：`http://127.0.0.1:8083/api/v1`。前端保留同源 API `http://127.0.0.1:18083/api/v1`；不会向 8083 端口发起跨域浏览器请求。两个监听器默认均启用。后端仅提供 API：`/` 返回 404，而不是 Web 控制台。配置令牌后，管理 API 路由（包括 OpenAPI）要求 `Authorization: Bearer TOKEN`。未配置凭据时允许匿名访问。`GET /api/v1/auth` 始终公开，返回 `data.required`（布尔值），而不是令牌。健康路由 `/healthz` 与 `/readyz` 无需鉴权，仅暴露存活/就绪状态。

显式启用的受信任局域网部署中，将主机替换为 `HOST`（服务器的 RFC1918 私有 IPv4 地址）：`http://HOST:8083/api/v1`。HTTP 明文传输令牌与数据；限制为可信客户端访问，不要将端口转发到 Internet。两个绑定变量的说明见 [部署](DEPLOY.zh-CN.md)。前端仍使用 `http://HOST:18083` 同源 API，无需跨域配置。

鉴权由服务端配置决定：未配置 Token 则匿名访问；配置有效 Token 后管理 API 均须 Bearer 鉴权，公开 `/auth` 除外。匿名客户端同样可以创建/取消任务及读取/删除结果，仅用于可信局域网。Token 不应放入 URL、日志或截图。后端监听器默认 `GSMSNIFFER_API_ADDR=:8083`，只提供 API；前端默认 `GSMSNIFFER_ADDR=:18083` 并保留同源 API，避免跨域访问。两个监听器默认均启用，共用鉴权模式及已配置的 Token。

标准 JSON 包络（OpenAPI 端点本身返回其原生 schema 表示）：

```json
{"code":"ok","message":"ok","data":{},"request_id":"request identifier"}
```

以 HTTP 状态作为主要成功/错误信号。客户端报告问题时保留 `request_id`；不要依赖人类可读的消息措辞。以 HTTP 状态判断结果，错误报告保留 request_id。

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/auth` | 公开鉴权模式：`data.required` |
| GET | `/status` | 服务模式/状态 |
| GET | `/capabilities` | 可用适配器/依赖 |
| GET | `/jobs` | 任务列表 |
| POST | `/jobs` | 创建有界任务 |
| GET | `/jobs/{id}` | 任务详情 |
| DELETE | `/jobs/{id}` | 取消/停止任务 |
| GET | `/observations?kind=frequencies&limit=100&offset=0` | 分页观察 |
| DELETE | `/observations` | 清空观察 |
| GET | `/openapi.json` | 机器可读 schema |

身份永久脱敏；短信观察是脱敏事件，不是明文消息正文。没有解脱敏或导出原始内容的 API。身份永久脱敏，短信只记录事件、不保留明文内容；这是相对旧工具的破坏性变更。

每条观察都带有 `source=demo|shielded|unknown`；当状态跨越模式变更保留时，需区分每条记录的来源。不要将旧 demo 观察当作硬件结果。每条记录来源独立于当前服务模式，`unknown` 不可当作已确认 RF 数据。

观察 `kind`：`frequencies`、`imsi`、`sms`。任务 `kind`：`scan`、`capture`。频段：`GSM900`、`DCS1800`。采集模式：`imsi`、`sms`。时长必须为正，并受 `GSMSNIFFER_MAX_DURATION_SECONDS` 限制（默认 300）。扫描只接受频段：省略 frequency_mhz 与 mode。新采集需要 mode，以及来自可选 `GET /api/v1/frequencies` 行的 scan_job_id、band 与 frequency_mhz。引用的扫描必须已完成或被取消，且其保留观察必须与当前运行时模式匹配。没有匹配扫描的手动频率会被拒绝。分页 limit 为 1–500，offset 非负。任务状态为 running、finished、cancelled 与 failed。确切字段要求与响应结构请阅读 OpenAPI schema。

默认 **demo** 服务的示例请求（仅合成输出）：

```bash
# 无令牌部署；启用鉴权时添加 -H "Authorization: Bearer $TOKEN"。
curl --fail-with-body http://127.0.0.1:8083/api/v1/jobs \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'
```

确认是操作员的显式断言，不是屏蔽测量。同一请求发送到 shielded 服务可能请求真实实验室操作。在完成部署清单之前不要运行。勾选确认不代表物理屏蔽已验证。

## 错误与客户端行为

仅当启用鉴权时，缺失/无效鉴权才返回 401。格式错误的 JSON、无效字段、缺失任务或冲突状态返回其他 4xx。依赖失败应作为可处理的错误，而不是空的成功采集。谨慎处理非 JSON 代理错误、有界请求超时与重试；不要盲目重试 POST 任务，因为可能产生重复操作。重试前始终先查询状态。

导入 `postman/gsmsniffer.postman_collection.json`；本地配置 `baseUrl`（默认 `http://127.0.0.1:8083`，不含 `/api/v1`）与可选 `token`（匿名模式留空）。Postman 默认直连后端 8083，`baseUrl` 不附加路径前缀。集合默认执行只读探测；鉴权断言必须遵循服务端报告的模式。仅当 allowMutations=true 且先前的状态请求确认 demo 模式时，才执行写操作 demo 示例。不会导出真实令牌。

## 频点选择契约

`GET /api/v1/frequencies` 返回带 `data.items` 与 `data.total` 的标准包络。每个条目包含 `scan_job_id`、`band`、`frequency_mhz`、`arfcn`、`cell_id`、`lac`、`mcc`、`mnc`、`power_dbm`、`source`、`timestamp` 与 `selectable`。不接受任何查询参数。每个扫描/信道以最新观察为准。运行中的扫描仍可见，但 `selectable=false`。

`POST /api/v1/jobs` 且 `kind=capture` 时，必须使用所选条目的 `scan_job_id`、`band` 与 `frequency_mhz`，同时提供 `mode=imsi|sms`、时长与 `shielded_ack=true`。没有匹配可选结果的请求返回 400；存在活动任务返回 409。扫描请求省略 scan_job_id/mode/frequency。观察记录现包含 `job_id` 与 `band` 以表示来源；旧历史可能缺少这些字段。
