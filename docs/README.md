# 文档索引 / Documentation — gsmsniffer 2.1

All guides are bilingual (English + Chinese) and describe release line `2.1`.
Start with QUICKSTART and USAGE, then the topic references. Commands that touch
Docker or RF run only on the laboratory server with owned, shielded devices.
全部文档采用中英双语，对应 2.1 发布线；建议按“快速开始 → 使用说明 → 专题参考”阅读。
涉及 Docker 或射频的命令仅在实验室服务器、自有屏蔽设备上执行。

## Start here / 入门

| Guide / 文档 | Scope / 内容 |
|---|---|
| [../README.md](../README.md) | Overview, features, architecture, requirements, quick start, configuration summary, docs map / 项目总览与入口 |
| [QUICKSTART.md](QUICKSTART.md) | Shortest demo startup, optional auth, first scan/capture path / 最短启动与首次扫描流程 |
| [USAGE.md](USAGE.md) | Complete operator manual: console panels, scan-first workflow, observation fields, API sequences, limits, cleanup, acceptance checklist / 完整使用说明 |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Startup failures, auth/network, job/selection errors, data/upgrade issues, error codes, FAQ / 故障排查与常见问题 |

## Reference / 参考

| Guide / 文档 | Scope / 内容 |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Every runtime/Compose variable, token resolution, limits, ports, volumes and overlays / 配置与限制总表 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Listeners, manager state machine, frequency catalog, provenance/redaction, process execution and trust boundaries / 架构与数据流 |
| [API.md](API.md) | REST contract, envelopes, endpoints, frequency-selection rules, errors / 接口契约 |
| [api/openapi.json](api/openapi.json) | Machine-readable OpenAPI 3.0 schema / 机器可读 OpenAPI |
| [../postman/README.md](../postman/README.md) | Collection import, variables, auth scripts, opt-in demo workflow, result interpretation / Postman 使用说明 |
| [../postman/gsmsniffer.postman_collection.json](../postman/gsmsniffer.postman_collection.json) | Read-only and opt-in demo request collection / Postman 集合 |
| [WEB_UI.md](WEB_UI.md) | Console workflow, LAN access, transport restrictions / 控制台与局域网访问 |

## Deployment and operations / 部署与运维

| Guide / 文档 | Scope / 内容 |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Safe defaults, optional authentication, trusted-LAN HTTP, shielded/BlackSDR USB integration, upgrade/rollback / 部署与升级 |
| [../deploy/docker/README.md](../deploy/docker/README.md) | Dockerfile stages, Compose files, overlays, volumes and common commands / Docker 文件与命令说明 |
| [TESTING.md](TESTING.md) | Automated, UI, container smoke and physical RF acceptance / 测试与验收 |
| [RELEASING.md](RELEASING.md) | GitHub/Docker Hub release policy, single tag and cleanup / 发布管理 |
| [MIGRATION.md](MIGRATION.md) | Breaking 2.x migration, authentication/port changes and clean-source policy / 迁移说明 |
| [releases/2.1.md](releases/2.1.md) | Current 2.1 single-image policy and dated verification records / 2.1 说明与验证记录 |
| [releases/2.0.0.md](releases/2.0.0.md) | Historical 2.0.0 record (not current deployment guidance) / 历史记录 |
| [../CHANGELOG.md](../CHANGELOG.md) · [../CONTRIBUTING.md](../CONTRIBUTING.md) · [../SECURITY.md](../SECURITY.md) | Change history, contribution rules and security policy / 变更、贡献与安全 |

## Project and publication / 项目与发布

| Document / 文档 | Contents / 内容 |
|---|---|
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | Provenance, third-party obligations and license / 来源、许可与第三方说明 |
| [../SECURITY.md](../SECURITY.md) | Authentication semantics, LAN exposure, secrets and RF legal scope / 安全政策 |
| [../.env.example](../.env.example) | Deployment variable template with placeholders only / 部署变量示例 |

## Conventions / 文档约定

- Default `demo` produces synthetic, explicitly labeled data; `shielded` is
  opt-in and requires owned hardware in effective shielding. Neither images nor
  docs claim RF acceptance from HTTP health checks. 默认合成数据，屏蔽模式需显式部署；
  文档不把健康检查当作射频验收。
- Identities are permanently masked and SMS is event-only; there is no unmask or
  raw-content compatibility. 身份永久脱敏，短信仅事件。
- Dated records and the 2.0.0 release notes are historical evidence, not current
  deployment defaults. 带日期记录与 2.0.0 说明为历史记录。
- Never commit tokens, real identities, raw captures, screenshots of private
  data or host addresses. 不提交令牌、真实身份、原始抓包或私有地址。
