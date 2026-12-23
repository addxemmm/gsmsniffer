# Documentation — gsmsniffer 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

Active guides are available in English and Chinese pairs and describe release
line `2.1`. Dated release records, archived legacy notes and legal notice/license
files retain their original format. Start with QUICKSTART and USAGE, then the
topic references. Commands that touch Docker or RF run only on the laboratory
server with owned, shielded devices.

## Start here

| Guide | Scope |
|---|---|
| [../README.md](../README.md) | Overview, features, architecture, requirements, quick start, configuration summary, docs map |
| [QUICKSTART.md](QUICKSTART.md) | Shortest demo startup, optional auth, first scan/capture path |
| [USAGE.md](USAGE.md) | Complete operator manual: console panels, scan-first workflow, observation fields, API sequences, limits, cleanup, acceptance checklist |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Startup failures, auth/network, job/selection errors, data/upgrade issues, error codes, FAQ |

## Reference

| Guide | Scope |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Every runtime/Compose variable, token resolution, limits, ports, volumes and overlays |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Listeners, manager state machine, frequency catalog, provenance/redaction, process execution and trust boundaries |
| [API.md](API.md) | REST contract, envelopes, endpoints, frequency-selection rules, errors |
| [api/openapi.json](api/openapi.json) | Machine-readable OpenAPI 3.0 schema |
| [../postman/README.md](../postman/README.md) | Collection import, variables, auth scripts, opt-in demo workflow, result interpretation |
| [../postman/gsmsniffer.postman_collection.json](../postman/gsmsniffer.postman_collection.json) | Read-only and opt-in demo request collection |
| [WEB_UI.md](WEB_UI.md) | Console workflow, LAN access, transport restrictions |

## Deployment and operations

| Guide | Scope |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Safe defaults, optional authentication, trusted-LAN HTTP, shielded/BlackSDR USB integration, upgrade/rollback |
| [../deploy/docker/README.md](../deploy/docker/README.md) | Dockerfile stages, Compose files, overlays, volumes and common commands |
| [TESTING.md](TESTING.md) | Automated, UI, container smoke and physical RF acceptance |
| [RELEASING.md](RELEASING.md) | GitHub/Docker Hub release policy, single tag and cleanup |
| [MIGRATION.md](MIGRATION.md) | Breaking 2.x migration, authentication/port changes and clean-source policy |
| [releases/2.1.md](releases/2.1.md) | Current 2.1 single-image policy and dated verification records |
| [releases/2.0.0.md](releases/2.0.0.md) | Historical 2.0.0 record (not current deployment guidance) |
| [../CHANGELOG.md](../CHANGELOG.md) · [../CONTRIBUTING.md](../CONTRIBUTING.md) · [../SECURITY.md](../SECURITY.md) | Change history, contribution rules and security policy |

## Project and publication

| Document | Contents |
|---|---|
| [../NOTICE.md](../NOTICE.md) · [../THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) · [../LICENSE](../LICENSE) | Provenance, third-party obligations and license |
| [../SECURITY.md](../SECURITY.md) | Authentication semantics, LAN exposure, secrets and RF legal scope |
| [../.env.example](../.env.example) | Deployment variable template with placeholders only |

## Conventions

- Default `demo` produces synthetic, explicitly labeled data; `shielded` is
  opt-in and requires owned hardware in effective shielding. Neither images nor
  docs claim RF acceptance from HTTP health checks.
- Identities are permanently masked and SMS is event-only; there is no unmask or
  raw-content compatibility.
- Dated records and the 2.0.0 release notes are historical evidence, not current
  deployment defaults.
- Never commit tokens, real identities, raw captures, screenshots of private
  data or host addresses.
