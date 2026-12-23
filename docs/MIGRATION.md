# 2.1 Migration

[English](MIGRATION.md) | [简体中文](MIGRATION.zh-CN.md)

This is a breaking modernization release, not an in-place patch of the historical tool. Raw IMSI/SMS functionality is intentionally not preserved: identities are permanently masked and SMS output contains events only, not message bodies. Identities are permanently masked and SMS is event-only; legacy plaintext display/export is incompatible, and no unmasking switch is provided.

| Legacy | 2.x |
|---|---|
| Python management scripts | Go management server with embedded UI |
| Ad-hoc endpoints | Versioned `/api/v1`, optional authentication, envelope and OpenAPI |
| Implicit local state | Explicit runtime data directory and bounded jobs |
| Raw identity/SMS handling | Permanently masked identities; SMS events only, no plaintext body storage/export |
| Hardware-oriented startup | Default demo; no startup job |
| Workspace logs/images/history | Excluded from public source and image context |

1. Stop legacy jobs, retain a private rollback copy, and inventory secrets/data without exporting their contents.
2. Do not reuse the legacy `.git` history for the new public project; deletion in a later commit does not erase prior secrets. Do not push the old Git history directly.
3. Run the allowlist export and security scan in `scripts/release_export.py`. Review every exported filename and content before initializing a clean Git repository.
4. Choose anonymous access for a trusted restricted LAN, or configure a new random token to require login. Do not import old logs, raw SMS, subscriber identities or arbitrary scripts into the new runtime.
5. Run tests and a demo-only container smoke test. Rewrite integrations to the v1 schema; old endpoint compatibility is not promised.
6. Complete separate shielded hardware acceptance before any real laboratory job.
7. Rollback by stopping the new container and restoring the private legacy deployment, only within the same isolated test conditions. Do not start both against the same SDR device.

New license declarations do not retroactively relicense upstream code. Review NOTICE and third-party obligations before publication. The new management code is separated from the original workspace's licensing boundary.

## 2.1 single image and ports

Current defaults enable UI/same-origin API `:18083` and an API-only backend `:8083`. Configure host mappings through `GSMSNIFFER_PORT` (18083) and `GSMSNIFFER_API_PORT` (8083), update tunnels/client URLs, and rerun dual-listener smoke checks. `compose.api.yml` is a no-op compatibility overlay, not an opt-in switch. File authentication now requires the optional `compose.auth.yml` overlay; loading the base file alone with no environment token enables anonymous access.

The current source enables frontend 18083 and backend 8083 by default; the frontend retains the same-origin API and the backend root path returns 404. During migration, update host mappings, SSH tunnels, Postman and liveness-probe configuration; to keep using a token file, you must load `compose.auth.yml`. After upgrade, use `addxemmm/gsmsniffer:2.1`; full dependencies are included in the single image, so no separate dependency or commit tags are selected. `compose.shielded.yml` only overrides explicit mode and device permissions. Preserve the token and data volume, confirm `restart: "no"`, and do not enable boot startup. 2.0.0 documentation remains historical fact and is not a basis for current configuration.
