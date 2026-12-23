# Postman 使用说明 — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

集合默认访问仅 API 后端（`8083`），包含只读检查与显式启用的 demo 任务示例。
它不会自动启动射频任务，也不包含令牌或现场密钥。

> **安全：** 在真实的 `shielded` 部署中，任务请求会触发实际的实验室射频操作。
> 启用写操作前请阅读集合前置脚本。仅限在有效屏蔽环境中的自有设备上使用。

## 1. 导入与变量

1. 在 Postman 中点击 **Import** → 选择
   [`gsmsniffer.postman_collection.json`](gsmsniffer.postman_collection.json)。
2. 选择导入的集合并检查其 **Variables** 标签页（集合没有单独的环境文件）：

| 变量 | 默认 | 用途 |
|---|---|---|
| `baseUrl` | `http://127.0.0.1:8083` | 仅 API 后端的 origin，**不含** `/api/v1` 或尾随斜杠。按需使用服务器的 `HOST`/端口 |
| `token` | 空 | 匿名模式下留空；否则填写服务器上的精确 Bearer 令牌 |
| `allowMutations` | `false` | 安全开关：除非字面值为 `true`，否则跳过写操作示例 |
| `serviceMode` | 空 | 由状态请求自动写入；写操作要求为 `demo` |
| `jobId` | 空 | 由创建扫描请求写入；供查看/取消使用 |
| `scanJobId`, `scanFrequency`, `scanBand` | 空 | 由 **Selectable scanned frequencies** 从第一个可选行写入 |

真实值只保留在本地 Postman 工作区；绝不导出/共享，也不提交到 Git。
`baseUrl` 使用仅 API 后端，但控制台源 `http://HOST:18083` 也以相同鉴权提供
同源 `/api/v1` API。

## 2. 鉴权行为

- 集合级鉴权为 **Bearer `{{token}}`**。`Authentication mode (public)`、
  `Health (public)` 与 `Check configured authentication mode` 覆盖为 `noauth`。
- 匿名部署时保持 `token` 为空。服务器要求令牌时，将 `token` 设为精确值（服务
  端至少 32 个非空白字符），所有继承请求都会发送 `Authorization: Bearer ...`。
- `Authentication mode (public)` 调用 `GET /api/v1/auth`（始终公开），并将
  `data.required` 存入集合变量 `authRequired`。其断言检查 HTTP `200`。
- `Check configured authentication mode` 在无鉴权下调用
  `GET /api/v1/status`，并断言 HTTP 状态与 `authRequired` 一致（需要鉴权时为
  `401`，匿名时为 `200`）。如果某个请求意外返回 `401`，先运行它。
- 启用鉴权时，`OpenAPI schema` 需要令牌（只有 `/healthz`、`/readyz` 与
  `/api/v1/auth` 公开）。除健康检查与鉴权模式外，其余所有端点在启用鉴权时均需
  令牌。

## 3. 请求清单

集合按命名的请求/文件夹组织：

| 文件夹 / 请求 | 方法与路径 | 说明 |
|---|---|---|
| Authentication mode (public) | `GET /api/v1/auth` | 保存 `authRequired`；始终公开 |
| Service status | `GET /api/v1/status` | 模式、版本、运行时长、活动任务。测试从 `data.mode` 设置 `serviceMode` |
| Capabilities | `GET /api/v1/capabilities` | 运行时限制、频段、类型、二进制、`rf_validated:false` |
| Jobs (read only) | `GET /api/v1/jobs` | 最新 100 个任务 |
| Selectable scanned frequencies | `GET /api/v1/frequencies` | 测试从第一个 `selectable:true` 行设置 `scanJobId`/`scanBand`/`scanFrequency`（或清空） |
| Frequency observations | `GET /api/v1/observations?kind=frequencies&limit=100&offset=0` | 脱敏频点历史 |
| IMSI observations (redacted) | `GET /api/v1/observations?kind=imsi&limit=100&offset=0` | 仅脱敏身份 |
| SMS observations (redacted) | `GET /api/v1/observations?kind=sms&limit=100&offset=0` | 仅事件观察 |
| Health (public) | `GET /healthz` | 无需鉴权的存活检查 |
| Check configured authentication mode | `GET /api/v1/status`（使用 `noauth`） | 断言预期的 401/200 |
| OpenAPI schema | `GET /api/v1/openapi.json` | OpenAPI 3.0 schema |
| Create demo scan (opt-in) | `POST /api/v1/jobs` | 请求体：扫描 `GSM900`，5 秒，`shielded_ack:true`；保存 `jobId` |
| Inspect demo job (opt-in) | `GET /api/v1/jobs/{{jobId}}` | 轮询状态 |
| Cancel demo job (opt-in) | `DELETE /api/v1/jobs/{{jobId}}` | 请求取消 |
| Clear demo observations (opt-in) | `DELETE /api/v1/observations` | 清空全部观察；不可逆 |
| Capture IMSI from selected demo frequency (opt-in) | `POST /api/v1/jobs` | 使用 `scanJobId`/`scanBand`/`scanFrequency`，模式 `imsi`，5 秒 |
| Capture SMS from selected demo frequency (opt-in) | `POST /api/v1/jobs` | 相同，模式 `sms` |

所有断言检查 HTTP 2xx、包络键（`code`、`message`、`data`、`request_id`）以及
非空 `request_id`；任务创建还断言 `202` 并保存 `jobId`。

## 4. 写操作示例的安全开关

显式启用组中的每个请求都有前置脚本，只有**同时满足**以下条件时才会执行：

1. `allowMutations` 精确等于 `"true"`。
2. `serviceMode` 为 `"demo"`（由成功的 `Service status` 请求设置）。
3. 对于采集/查看/取消，所需变量非空（`scanJobId`/`scanBand`/`scanFrequency`
   或 `jobId`）。

如果被跳过，Postman 会在运行器/控制台显示该请求已跳过。该保护只是便利措施，
不是安全控制 — 在 `shielded` 部署中手动点击 `Send` 仍会接受已授权客户端的有效
请求。

推荐的 demo 顺序：

1. `Authentication mode (public)` → `Service status`（确认 `mode=demo`）。
2. 按需运行只读请求（`Capabilities`、`Jobs`、观察）。
3. 设置 `allowMutations=true`；发送 `Create demo scan (opt-in)`（202，保存
   `jobId`）。
4. 运行 `Inspect demo job (opt-in)` 直到 `state` 为 `finished` 或 `cancelled`。
5. 运行 `Selectable scanned frequencies` 以填充
   `scanJobId`/`scanBand`/`scanFrequency`。
6. 使用相同的 demo 确认发送**一个**采集请求（`imsi` 或 `sms`）；查看新的
   `jobId`；然后读取对应的观察。
7. 任务活动时运行 `Cancel demo job (opt-in)`；仅在确实要删除时运行
   `Clear demo observations (opt-in)`。

不要对真实硬件自动启用 `allowMutations=true`；真实的 `shielded` 任务会执行
射频接收。

## 5. 结果解读

- 成功与否由 HTTP 状态（`200`、`202`）与 `code:"ok"` 判定；错误包络带有有意义
  的 `code`，例如 `invalid_request`、`busy`、`unauthorized`、`not_found`。报告
  问题时读取 `message` 与 `request_id`。
- `409 busy` 表示另一个任务正在运行；先等待或取消它。
- 采集需要已完成/已取消扫描的可选行；如果目录中没有可选行，请运行扫描，等待
  完成，刷新 **Selectable scanned frequencies** 并检查是否返回 2xx。运行中的
  扫描返回 `selectable:false` 的行，且变量为空时采集前置脚本会跳过。
- 观察始终已脱敏：身份遮蔽，短信仅事件。不要尝试从响应中推导原始身份或消息
  正文。
- capabilities 中的 `rf_validated:false` 表示二进制可用性，不代表硬件验收。
  `status` 中的端口 `18083`/`8083` 与 `mode` 可说明你连接的是哪种部署。
- 绝不要在 production/公众网络环境中运行该集合；这是屏蔽实验室工具。

## 6. 相关参考

- [API 契约](../docs/API.zh-CN.md) 与 [OpenAPI](../docs/api/openapi.json)
- [使用说明](../docs/USAGE.zh-CN.md)
- [配置参考](../docs/CONFIGURATION.zh-CN.md)
- [故障排查](../docs/TROUBLESHOOTING.zh-CN.md)
