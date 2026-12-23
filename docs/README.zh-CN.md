# 文档索引 — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

当前活跃指南均提供中英文对照版本，对应于 `2.1` 发布线。带日期的发布记录、归档的
遗留说明以及法律声明/许可文件保留原始格式。建议按“快速开始 → 使用说明 → 专题
参考”阅读。涉及 Docker 或射频的命令仅在实验室服务器、自有屏蔽设备上执行。

## 入门

| 文档 | 内容 |
|---|---|
| [../README.zh-CN.md](../README.zh-CN.md) | 项目总览、特性、架构、环境要求、快速开始、配置摘要与文档地图 |
| [QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md) | 最短 demo 启动、可选鉴权、首次扫描/采集流程 |
| [USAGE.zh-CN.md](USAGE.zh-CN.md) | 完整使用说明：控制台面板、先扫描后采集流程、观察字段、API 调用顺序、限制、清理与验收清单 |
| [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md) | 启动失败、鉴权/网络、任务/选择错误、数据/升级问题、错误码与常见问题 |

## 参考

| 文档 | 内容 |
|---|---|
| [CONFIGURATION.zh-CN.md](CONFIGURATION.zh-CN.md) | 全部运行时/Compose 变量、令牌判定、限制、端口、卷与覆盖文件 |
| [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md) | 监听器、管理器状态机、频点目录、来源/脱敏、进程执行与信任边界 |
| [API.zh-CN.md](API.zh-CN.md) | REST 契约、包络、端点、频点选择规则、错误 |
| [api/openapi.json](api/openapi.json) | 机器可读的 OpenAPI 3.0 schema |
| [../postman/README.zh-CN.md](../postman/README.zh-CN.md) | 集合导入、变量、鉴权脚本、显式启用的 demo 流程、结果解读 |
| [../postman/gsmsniffer.postman_collection.json](../postman/gsmsniffer.postman_collection.json) | 只读与显式启用的 demo 请求集合 |
| [WEB_UI.zh-CN.md](WEB_UI.zh-CN.md) | 控制台工作流、局域网访问与传输限制 |

## 部署与运维

| 文档 | 内容 |
|---|---|
| [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) | 安全默认值、可选鉴权、可信局域网 HTTP、shielded/BlackSDR USB 集成、升级与回滚 |
| [../deploy/docker/README.zh-CN.md](../deploy/docker/README.zh-CN.md) | Dockerfile 阶段、Compose 文件、覆盖文件、卷与常用命令 |
| [TESTING.zh-CN.md](TESTING.zh-CN.md) | 自动化、UI、容器冒烟与物理射频验收 |
| [RELEASING.zh-CN.md](RELEASING.zh-CN.md) | GitHub/Docker Hub 发布策略、单一标签与清理 |
| [MIGRATION.zh-CN.md](MIGRATION.zh-CN.md) | 破坏性 2.x 迁移、鉴权/端口变更与干净源码策略 |
| [releases/2.1.md](releases/2.1.md) | 当前 2.1 单一镜像策略与带日期的验证记录 |
| [releases/2.0.0.md](releases/2.0.0.md) | 历史 2.0.0 记录（非当前部署指南） |
| [../CHANGELOG.zh-CN.md](../CHANGELOG.zh-CN.md) · [../CONTRIBUTING.zh-CN.md](../CONTRIBUTING.zh-CN.md) · [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) | 变更历史、贡献规则与安全政策 |

## 项目与发布

| 文档 | 内容 |
|---|---|
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | 来源、第三方义务与许可 |
| [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) | 鉴权语义、局域网暴露、密钥与射频法律范围 |
| [../.env.example](../.env.example) | 仅含占位符的部署变量模板 |

## 文档约定

- 默认 `demo` 生成明确标注的合成数据；`shielded` 需显式启用，并要求在有效屏蔽下
  使用自有硬件。镜像与文档都不把 HTTP 健康检查当作射频验收。
- 身份永久脱敏，短信仅保留事件；不提供解脱敏或原始内容兼容。
- 带日期的记录与 2.0.0 发布说明属于历史证据，不是当前部署默认值。
- 绝不提交令牌、真实身份、原始抓包、私有数据截图或主机地址。
