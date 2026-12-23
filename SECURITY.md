# Security

[English](SECURITY.md) | [简体中文](SECURITY.zh-CN.md)

Use only owned test SIMs/terminals within an RF-shielded room or enclosure. Default demo mode, explicit job acknowledgment and duration limits complement physical isolation; none replaces it.

Defaults: without a configured token access is anonymous; with a valid token configured, Bearer authentication is enabled and a token file takes precedence. Identities are permanently masked, SMS is event-only, startup creates no jobs, the container is non-root/read-only/unprivileged, and the base Compose management ports bind to loopback. Do not upload tokens, SSH passwords, IMSIs, SMS content, RF captures or old Git history to public repositories.

Report suspected vulnerabilities privately to the repository owner using GitHub private vulnerability reporting when enabled. If it is unavailable, request a private contact without posting the exploit data or secrets publicly. Include affected version, environment, minimal synthetic reproduction, impact and request IDs. Never attach actual subscriber traffic.

If a secret is exposed, revoke/rotate it first, stop affected sessions, preserve a private incident record, then remove it from current content and history. A clean commit does not invalidate an exposed secret. Rebuild affected images and inspect image layers/artifacts where appropriate.

Before remote deployment: use an SSH tunnel/TLS management proxy, or explicitly enable HTTP only for trusted LAN clients as described in [Deployment](docs/DEPLOY.md). LAN HTTP transmits bearer tokens and data without encryption: restrict ingress, prevent Internet port forwarding, and use the server's literal RFC1918 private IPv4 address in the console. Binding all interfaces is not a LAN access-control rule. Verify SSH host keys when using SSH, and keep credentials out of shell history, source, Compose files and images. When authentication is enabled, rotate the bearer token by replacing its file and restarting the service; do not assume hot reload.

No security certification or completed RF hardware validation is claimed by these documents. Automated tests cover software behavior, not shielding performance or spectrum compliance.

## Optional authentication

If `GSMSNIFFER_TOKEN_FILE` is unset and `GSMSNIFFER_TOKEN` is unset or empty, both management listeners allow anonymous access. Every reachable client can read and delete observations, create and cancel jobs, and query operational state. This mode is for a trusted, restricted LAN only. Shielding requirements, redaction, explicit task acknowledgment and bounds still apply; they are not substitutes for access control.

Once a token file path is configured, a missing, unreadable or empty file causes startup to fail; a non-empty invalid token likewise fails startup and never downgrades to anonymous access. When authentication is enabled, use a random token of at least 32 characters; prefer the `compose.auth.yml` file mount and retain that overlay on every recreate. Using only the base Compose without an environment token disables authentication. The public `/api/v1/auth` endpoint reports only whether login is required and never returns the secret.
