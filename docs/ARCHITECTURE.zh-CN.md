# 架构 — gsmsniffer 2.1

[English](ARCHITECTURE.md) | [简体中文](ARCHITECTURE.zh-CN.md)

本页说明管理后端、内嵌控制台、任务管理器与可选射频工具链的组成，以及数据与
信任边界。接口见 [API.zh-CN.md](API.zh-CN.md)，部署命令见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)。

## 1. 服务拓扑

```text
Browser (embedded console)            Postman / API client
        │ :18083  /                       │ :8083  /api/v1
        │ /api/v1 (same-origin)           │ (API-only; / → 404)
        └──────────────────┬───────────────┘
                           ▼
                  Go binary: gsmsniffer
        ┌──────────────────┴────────────────────┐
        │  auth (optional token / token file)   │
        │  public: /healthz /readyz /api/v1/auth│
        │  /api/v1 handlers + request_id audit  │
        │  lab.Manager: 1 active job, 100 jobs, │
        │  1,000 observations, atomic state.json│
        └──────────────────┬────────────────────┘
                           │ demo: synthetic generator
                           │ shielded: opt-in runtime adapter
                           ▼
      grgsm_scanner (scan)  |  grgsm_livemon_headless + tshark (capture)
                           ▼
                 owned SDR hardware (shielded lab only)
```

后端是 Go 1.26 标准库服务；控制台（`index.html`、`app.css`、`app.js`）通过
`go:embed` 内嵌，不需要 Node/Python Web 服务器。`gr-gsm`、GNU Radio、UHD 与
`tshark` 是独立的外部运行时组件；“管理后端是 Go”并不意味着完整镜像不包含
Python 运行时。

## 2. 监听与鉴权

- 两个监听器默认均启用，并共用同一个管理器与鉴权模式：
  - `GSMSNIFFER_ADDR=:18083` 在 `/` 提供内嵌控制台及同源 `/api/v1`；未知静态
    路径返回 `404`。
  - `GSMSNIFFER_API_ADDR=:8083` 仅提供 `/api/v1` 与健康检查；`/` 返回 `404`
    （不提供 HTML）。
- 公开且无需鉴权的端点：`GET /healthz`、`GET /readyz`、`GET /api/v1/auth`
  （仅返回 `data.required`）。配置令牌后，其余所有管理路由 — 包括
  `/api/v1/openapi.json` — 都需要 Bearer 令牌。
- 令牌判定（`cmd/server/main.go` 中的 `loadToken`）：
  1. 若设置了 `GSMSNIFFER_TOKEN_FILE`，读取该文件（优先级更高）；
  2. 否则使用非空的 `GSMSNIFFER_TOKEN`；
  3. 两者均未配置 → 匿名访问；
  4. 已配置的来源必须产生至少 32 个非空白字符；任何读取失败、内容为空或令牌
     无效都会导致启动失败，绝不降级为匿名访问。
- 令牌比较基于 SHA-256 哈希并以常量时间执行。Bearer 方案按 `Bearer ` 前缀
  匹配；令牌不会进入 URL、日志或静态资源。
- 跨源浏览器请求返回 `403`；不启用 CORS。控制台仅允许对回环地址、RFC1918
  IPv4 字面量主机或 HTTPS 通过 HTTP 提交令牌。

## 3. 请求与任务模型

- 每个 `/api/v1` 响应都使用
  `{"code":"ok|error","message","data","request_id"}` 并带有 `X-Request-ID`。
  任务创建返回 HTTP `202` 与 `Location` 头。JSON 请求体限制为 4 KiB，拒绝
  未知字段/尾部多余内容。
- 同时只运行一个任务（`ErrBusy` → `409`）。任务包含：
  - `kind=scan`：要求 `band`（`GSM900|DCS1800`）、`duration_seconds`、
    `shielded_ack=true`；省略 `mode`、`frequency_mhz`、`scan_job_id`。
  - `kind=capture`：要求 `mode`（`imsi|sms`）、`band`、`frequency_mhz`、
    `scan_job_id`、`duration_seconds`、`shielded_ack=true`。
  时长为 `1..min(GSMSNIFFER_MAX_DURATION_SECONDS, 3600)`；默认服务端上限为
  `300`。
- 状态为 `running`、`finished`、`cancelled`、`failed`。取消会向每个自有子进程
  组发送 SIGTERM，等待 2 秒后终止进程组；仅向管理器自有的进程组发送信号。
- 启动时不创建任何任务。恢复的状态会把此前运行中的任务标记为失败；它们绝不
  自动恢复运行。

## 4. 先扫描后采集的频点目录

`GET /api/v1/frequencies` 基于保留的观察构建有界目录：

1. 仅 `kind=frequencies`、关联到保留的 `scan` 任务、`source` 与当前运行模式
   一致且频段与该扫描任务频段一致的观察有资格入选。
2. 每一行的频率必须通过该频段的合法采集频率校验。
3. 按 `(scan_job_id, frequency)` 去重，使用仅追加的观察顺序，最新优先；结果受
   保留观察数量限制。
4. 只有当来源扫描为 `finished` 或 `cancelled` 时 `selectable` 才为 true。运行
   中的扫描可见但不可选；旧版无关联观察永远不会进入目录。

`POST /api/v1/jobs`（`kind=capture`）在启动前会重新校验 `scan_job_id`、频段、
频率、模式以及来源观察的当前运行来源。伪造/手动、已清空、失败或模式不匹配的
选择会被拒绝。因此清空观察（`DELETE /api/v1/observations`）可能使现有选择失效；
界面在轮询时检测到这一点并要求重新扫描。

## 5. 模式与脱敏

- `demo`（默认）返回明确的合成观察；界面显示 DEMO 横幅，状态/能力端点标明
  模式。demo 数据绝不是现场测量结果。
- `shielded` 通过 `GSMSNIFFER_MODE=shielded` 与经审阅的硬件部署显式启用。
  二进制存在或 HTTP 健康不代表 SDR 访问、屏蔽或接收成功；`capabilities` 报告
  `rf_validated:false`。
- 每条观察在创建时记录 `source`（`demo`、`shielded`，或未验证旧状态的
  `unknown`）；过滤与来源判断绝不只依赖当前模式。
- 身份在创建时永久遮蔽；不保存或导出原始身份或短信正文。短信观察仅为事件。
  没有解脱敏 API。`tshark` 采集仅请求帧时间，以及（IMSI 模式下）`e212.imsi`；
  有意不请求短信正文字段。

## 6. 状态、保留与重启

- 配置了数据目录（`GSMSNIFFER_DATA_DIR`）时，状态通过同目录临时文件与重命名
  写入 `state.json`；管理器最多保留 **100 个任务** 与 **1,000 条观察**，状态
  文件有大小上限（最大 2 MiB；加载时拒绝格式错误或超大的状态）。
- 持久化内容保持脱敏。旧的运行中任务变为失败；没有任务恢复运行；加载或关闭
  期间不执行任何射频操作。
- 数据卷不是数据库：不提供事务、复制或灾难恢复保证。停止服务后请私下备份。
- 清空观察与删除历史任务、备份或数据卷是相互独立的操作。
  `docker compose down -v` 会故意删除数据卷。

## 7. 进程执行（屏蔽模式）

- 扫描：`grgsm_scanner`，使用共享接收器参数（`-g RX_GAIN`、`-p PPM`、可选
  `--args=DEVICE_ARGS`）以及 `-b BAND`。
- 采集：`tshark`（在 `lo` 上实时捕获，过滤器为 `e212.imsi` 或 `gsm_sms`，
  字段模式，不保留原始 pcap）以及调谐到所选频率的 `grgsm_livemon_headless`。
  子进程 stdout/stderr 不会作为原始抓包持久化；仅输出解析后的脱敏观察。
- 每个子进程运行在独立进程组中，采用 TERM→组 KILL 的终止方式，并带有 2 秒
  等待延迟。缺少二进制会在任务开始前以不可用失败。
- 部署设置（`GSMSNIFFER_DEVICE_ARGS`、`GSMSNIFFER_RX_GAIN`、
  `GSMSNIFFER_PPM`）由扫描与采集共享，且**不接受**作为 HTTP 任务参数。

## 8. 部署与信任边界

| 边界 | 说明 |
|---|---|
| 宿主端口 | Compose 默认将两个端口发布到回环 `127.0.0.1`；局域网暴露是显式的明文 HTTP，必须加以限制 |
| 鉴权 | 可选共享令牌；匿名模式向每个可达客户端授予管理/数据访问权限 |
| 容器 | 基础：非 root UID 10001、只读根、`cap_drop: [ALL]`、no-new-privileges、tmpfs `/tmp`、`restart: "no"`。屏蔽 BlackSDR 覆盖：特定 USB 总线与只读固件挂载、`NET_RAW`、独立 `shielded_data` 卷。绝不整树挂载 `/dev` |
| 固件 | 已验证的厂商固件私下挂载，绝不在仓库或镜像中再分发 |
| 网络 | 不使用宿主网络或特权模式；demo、令牌或端口配置都不会启用射频能力 |
| 射频合规 | 仅限有效屏蔽内的自有测试 SIM/终端；不采集公众网络 |

参见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)、[../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) 与
[../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。
