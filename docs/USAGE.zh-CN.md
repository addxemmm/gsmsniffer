# 使用说明 — gsmsniffer 2.1

[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

本手册说明 Web 控制台与 `/api/v1` API 的使用：访问、先扫描后采集流程、观察
解读、API 调用顺序、限制与安全清理。完整字段见 [API.zh-CN.md](API.zh-CN.md)，部署见
[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)。

> **安全：** 仅限自有测试 SIM 与终端，在有效屏蔽室或屏蔽箱内使用。禁止在开放
> 环境运行，禁止采集公众网络或第三方通信。

## 1. 访问与模式

| 项目 | 默认 | 说明 |
|---|---|---|
| 控制台 + 同源 API | `http://HOST:18083` | 内嵌中英文界面；支持令牌输入，匿名模式下自动连接 |
| 仅 API 后端 | `http://HOST:8083/api/v1` | 不提供 HTML（`/` → `404`）；共用管理器与鉴权 |
| 健康探针 | `/healthz`, `/readyz` | 无需鉴权，仅表示 HTTP 存活；绝不是射频就绪的证明 |
| 鉴权模式 | `GET /api/v1/auth` | 公开，仅返回 `data.required` |
| 模式 | `GSMSNIFFER_MODE=demo`（默认） | `demo` 合成数据；`shielded` 显式实验室集成 |

- **匿名模式**（无令牌文件，令牌环境变量未设置或为空）：控制台自动连接。任何能
  访问任一管理端口的客户端都可读取/清空观察、创建/取消任务并更改任务状态。仅限
  可信、受限的局域网使用。
- **令牌模式：** 在控制台连接卡片输入令牌
  （`控制台连接` → `Bearer token` → `连接`）。API 客户端发送
  `Authorization: Bearer TOKEN`。令牌仅保留在页面内存中，断开连接或刷新时清除。
  配置的令牌无效，或者令牌文件缺失/为空，都会导致启动失败，绝不回退到匿名模式。
- 浏览器 HTTP 令牌输入仅允许回环地址、RFC1918 私有 IPv4 字面量地址或 HTTPS。
  解析到私有地址的主机名不会自动被信任；请使用私有 IP 或 HTTPS/SSH 隧道。

```bash
API=http://HOST:8083/api/v1
AUTH=()                      # 启用令牌时：
# AUTH=(-H "Authorization: Bearer TOKEN")
```

## 2. 先部署并检查

按 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 操作。对于默认 demo：

```bash
docker compose -f deploy/docker/compose.yml up -d --build
curl --fail http://127.0.0.1:18083/healthz; echo
curl --fail http://127.0.0.1:8083/healthz; echo
curl --fail http://127.0.0.1:18083/api/v1/auth; echo
curl --fail -H 'Content-Type: application/json' -X POST \
  http://127.0.0.1:8083/api/v1/jobs \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'
```

执行任何屏蔽任务前须核对：容器以 `shielded` 模式运行，所选 SDR 为自有且未被
其他进程占用，固件/驱动配对已经过审阅，物理屏蔽有效，且时长有界。部署或重启时
不会自动创建任务。

## 3. 控制台导览

页头：语言切换（中文/EN）、主题切换、连接状态。侧栏面板：**概览**、
**扫描工作台**、**观测数据**、**API 帮助**。

| 面板 | 显示内容 |
|---|---|
| 概览 | 运行模式（`DEMO`/`SHIELDED`）、模式说明、活动任务、运行时长、版本、能力，以及带活动任务停止按钮的序列化任务历史表 |
| 扫描工作台 | 三步工作流、活动任务状态/停止控件、任务表单与实时结果 |
| 观测数据 | 类型选择器（`频点`、`IMSI`、`SMS`）、总数、带 `source` 列的分页表（每页 100 条），以及 **清空全部观测** |
| API 帮助 | 路由摘要、鉴权请求头示例与包络说明 |

标签页可见时控制台每 5 秒轮询一次，隐藏时停止；请求超时 15 秒。轮询为只读。
破坏性操作（停止任务、清空观察）需要确认。

## 4. 先扫描后采集（控制台）

### 第 1 步 — 扫描频点

在 **扫描工作台 → 1 · 扫描频点** 中：

1. 选择 `GSM900` 或 `DCS1800`。
2. 设置时长（秒）。服务端上限为 `GSMSNIFFER_MAX_DURATION_SECONDS`（默认
   `300`，最大 `3600`）；界面默认为 60 秒。
3. 勾选屏蔽声明（自有/经授权设备位于经过验证的屏蔽室/屏蔽箱内）。
   `shielded_ack:true` 为必填。
4. 点击 **开始频点扫描**。同时只运行一个任务；活动任务停止按钮始终可用。

扫描结果实时流入频点表。demo 模式下横幅显示 `DEMO`，这些行是合成数据。
shielded 模式下随着频点被解码，真实结果会逐步出现；结果为零仅表示在该时间区间
内未解码到任何信道。

### 第 2 步 — 选择返回的频点

结果表列出频段、频率（MHz）、ARFCN、小区 ID、LAC、MCC、MNC、功率（dBm）、
时间戳与来源。使用 **扫描批次** 按 `scan_job_id` 过滤。

- 扫描处于 `running` 时，其频点可见，但 IMSI/SMS 按钮禁用
  （`selectable:false`）。
- 扫描为 `finished` 或 `cancelled` 后，在可选行上点击 **IMSI** 或 **SMS**。
  频段、频率与来源扫描任务会自动填入，并在第 3 步中为只读。
- 失败、已清空、旧版无关联或模式不匹配的行不可选。如果观察被清空或选择失效，
  界面会报告选择已过期，并要求重新扫描/选择。

### 第 3 步 — 显式采集

1. 确认所选的频段/频率，并选择扫描类型 `IMSI` 或 `SMS`。
2. 设置时长，并再次勾选屏蔽声明。
3. 点击 **开始 IMSI / SMS 扫描**。所选信道的结果显示在同一工作台下方的
   **所选频点的扫描结果** 中；停止控件保持可用。
4. 等待任务完成或停止任务。只有到这时，才能从同一频点行选择另一种模式；不会
   自动启动任何任务。

## 5. 观测数据

### 字段说明

| 类型 | 字段 | 含义 |
|---|---|---|
| `frequencies` | `timestamp`, `arfcn`, `frequency_mhz`, `cell_id`, `lac`, `mcc`, `mnc`, `power_dbm`, `band`, `job_id`, `source` | 来自扫描的解码频点/小区观察 |
| `imsi` | `timestamp`, `identity`（已遮蔽）、`arfcn`、`frequency_mhz`（适用时）、`job_id`、`source` | 来自 IMSI 采集的脱敏身份观察 |
| `sms` | `timestamp`, `identity`（已遮蔽）、`text`（脱敏事件）、`job_id`、`source` | 仅事件的短信观察；不保存/暴露原始消息正文 |

- `source` 在创建时固定：`demo` = 合成，`shielded` = 屏蔽运行时，`unknown` =
  未验证的旧状态。切勿把旧的 `demo` 或 `unknown` 记录当作硬件结果。
- 较早的无关联历史中可能缺少 `band`/`job_id`；这类频点行在新的扫描提供关联前
  不能授权采集。
- 观察采用分页（`limit` 1–500，默认 100，`offset` ≥0）。存储保留最新 1,000 条
  观察与 100 个任务。
- `DELETE /api/v1/observations`（或 **清空全部观测**）会永久删除所有观察；它不
  删除任务历史，但清空会使当前频点选择失效。使用前请先询问/确认。

## 6. API 调用流程

所有响应都使用标准包络
`{"code":"ok","message":"...","data":...,"request_id":"..."}`。以 HTTP 状态
作为主要信号；报告问题时保留 `request_id`。

```bash
API=http://127.0.0.1:8083/api/v1
# 启用鉴权时：AUTH=(-H "Authorization: Bearer TOKEN")

# 1. 检查鉴权、状态与能力
curl -fsS "$API/auth" | jq .
curl -fsS "${AUTH[@]}" "$API/status" | jq .data
curl -fsS "${AUTH[@]}" "$API/capabilities" | jq .data

# 2. 开始一次扫描
JOB=$(curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}' \
  | jq -r .data.id)

# 3. 轮询直到完成或取消
curl -fsS "${AUTH[@]}" "$API/jobs/$JOB" | jq '{state:.data.state,error:.data.error}'

# 4. 读取可选频点目录并挑选一行
curl -fsS "${AUTH[@]}" "$API/frequencies" \
  | jq '.data.items[] | select(.selectable) | {scan_job_id,band,frequency_mhz,power_dbm,source}'

# 5. 使用该行启动采集（替换这三个值）
curl -fsS "${AUTH[@]}" -X POST "$API/jobs" \
  -H 'Content-Type: application/json' \
  -d '{"kind":"capture","mode":"imsi","band":"GSM900","frequency_mhz":935.2,
       "scan_job_id":"<32-hex>","duration_seconds":60,"shielded_ack":true}'

# 6. 查看观察结果
curl -fsS "${AUTH[@]}" "$API/observations?kind=imsi&limit=100&offset=0" | jq .data
curl -fsS "${AUTH[@]}" "$API/observations?kind=sms&limit=100&offset=0" | jq .data
```

注意：

- `GET /api/v1/frequencies` 不接受任何查询参数；`/observations` 上未知或重复的
  查询参数会返回 `400` 与错误包络。
- 采集的 `mode` 为 `imsi` 或 `sms`。已有活动任务时发起第二个任务返回 `409`。
  字段无效/缺失、频段/频率步进错误、扫描不匹配或缺少确认返回 `400`；未知任务
  ID 返回 `404`。
- `mode=sms` 的观察仅为事件；不要期待消息正文。没有解脱敏/原始导出接口；绝不
  尝试从截图或日志中还原身份。
- `DELETE /api/v1/jobs/{id}` 请求取消并返回任务快照；停止是有界的（先 TERM，
  2 秒后向进程组发送 KILL）。
- 客户端不应盲目重试 POST 任务；应先查询任务状态，因为重复请求可能与活动任务
  冲突。

## 7. 模式与部署检查

- `demo`：无 SDR 映射，仅可安全用于界面/API 评估。合成行绝不是测量结果。界面
  显示 DEMO 横幅；`capabilities.rf_validated` 始终为 `false`。
- `shielded`：需要 SDR 工具（`grgsm_scanner`、`grgsm_livemon_headless`、
  `tshark` — 已包含在 2.1 镜像中），以及经 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 审阅的硬件
  部署覆盖。`device_args`、`rx_gain` 与 `ppm` 来自部署环境，而不是 HTTP 任务。
- 通过 `GET /api/v1/capabilities` 检查能力二进制；它们的存在不证明设备访问或
  屏蔽有效。
- 切换模式后界面/数据仍按每条记录的 `source` 保持有效；得出结论前先核对每条
  记录的 `source`。

## 8. 停止、清理与数据

- 从工作台/概览的停止按钮或 `DELETE /api/v1/jobs/{id}` 停止运行中的任务。仅
  向管理器自有的进程组发送信号。
- 通过确认操作或 `DELETE /api/v1/observations` 清空观察。任务历史是分开的。
- 使用 `docker compose -f deploy/docker/compose.yml down` 停止服务（除非确实
  要删除数据，否则不加 `-v`）。数据卷包含 `state.json`；如有需要，在停止任务/
  服务后私下备份。
- 容器设置为 `restart: "no"`：宿主机/Docker 重启后需手动启动；不会自动创建
  任务。
- 绝不整树挂载 `/dev`、使用宿主网络，或将这些管理端口发布到 Internet。

## 9. 验收核对

1. 两个健康端点都返回 `200`；`:8083/` 返回 `404`；`/api/v1/auth` 报告预期的
   鉴权模式；配置无效令牌会导致启动失败，而不是启用匿名访问。
2. 令牌模式：未授权的管理请求返回 `401`，有效 Bearer 请求成功；浏览器令牌仅
   存在于内存；匿名模式仅限可信局域网。
3. Demo：任务仅在 `shielded_ack:true` 时启动；扫描完成；运行中的扫描行不可选；
   采集需要可选行；同时仅一个任务；冲突返回 `409`；取消有效。
4. 脱敏：IMSI 被遮蔽，短信输出仅包含事件；不存在原始正文或解脱敏接口。
5. 数据：保留上限、原子状态持久化，重启将旧的运行中任务标记为失败且不启动新
   任务；清空会使选择失效。
6. 屏蔽模式的物理验收是单独流程，需自有硬件、有记录的屏蔽与有界时长；绝不应
   根据 HTTP 检查声称完成验收。

参考：[API.zh-CN.md](API.zh-CN.md)、[WEB_UI.zh-CN.md](WEB_UI.zh-CN.md)、
[ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md)、[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)、
[TESTING.zh-CN.md](TESTING.zh-CN.md) 与
[TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md)。
