# Web console

[English](WEB_UI.md) | [简体中文](WEB_UI.zh-CN.md)

## Scan-first workflow

1. Open the default **Scan workspace**, select GSM900 or DCS1800, confirm shielding conditions, and start a frequency scan.
2. Scan results are displayed live on the same page and can be filtered by scan batch. Only after the scan finishes or **Stop task** is clicked do the IMSI / SMS buttons on frequency rows become selectable.
3. Click IMSI or SMS on a frequency row; the band, frequency and source scan job are filled in automatically and are no longer entered manually.
4. Set the duration, reconfirm shielding conditions, and explicitly start capture. The selected frequency's results and stop button remain in the workspace; view full history in **Observations**.
5. Only one job runs at a time. After completing/stopping IMSI, you can select SMS from the same frequency, and vice versa; the next job never starts automatically.

No frequencies means no capture. Scan first, then choose a selectable result. The backend verifies `scan_job_id`, band, frequency and the current runtime source; a forged/manual, cleared, failed-scan or unavailable historical selection is rejected. Running scan results are visible but not selectable until finished or cancelled. Unlinked legacy observations remain readable but require a new scan before reuse. The catalog is deduplicated per scan/channel and bounded by retained observations.

Without frequencies capture is not allowed; clearing observations invalidates selected frequencies. Frequencies from older versions without a scan source association need to be rescanned. DEMO is always synthetic data and does not represent real reception; IMSI remains redacted, and SMS retains only events without bodies. Hardware mode and shielding conditions do not change automatically by clicking a frequency.


The embedded console is served at `/` on port 18083. The independent API-only backend defaults to port 8083 and does not serve the console (`/` returns 404). It shares its origin with `/api/v1`, avoiding a separate web-server or cross-origin token configuration. Select Chinese or English and inspect status and capabilities first. The console queries public `/api/v1/auth`: no configured token means automatic connection without a login form; configured authentication requires a bearer token.

The console defaults to 18083 and uses the same-origin `/api/v1` API; the standalone backend defaults to 8083 and provides API only; both listeners are enabled by default. First confirm the service mode, dependency status and whether authentication is enabled before operating jobs. When no token is configured, the console connects automatically without login; anyone who can access a management port can manage jobs and data. Initial acceptance runs demo only; demo frequencies and redacted identities are not real measurements.

Recommended operator sequence:

1. Confirm the displayed mode. Check the shielded-room/enclosure restriction and owned test SIM/device scope.
2. Review available capabilities; dependency presence alone is not hardware acceptance.
3. Choose a supported band, job type, frequency and bounded duration. Acknowledge physical isolation only after checking it.
4. Start once, monitor the returned job ID, and use cancel to stop a running job.
5. Inspect redacted observations, then clear them when no longer needed. Avoid sharing screenshots containing tokens or unredacted data.
6. When using authentication, end the session and remove token access from a shared browser. In anonymous mode, disconnecting the page does not revoke API access. Do not paste tokens into issue reports.

If the UI reports an error, first check the HTTP status and request_id, the token file, container logs and `/healthz`, then check the capabilities endpoint. The standalone API listener defaults to 8083 and is enabled; the UI still uses the 18083 same-origin API and does not depend on browser cross-origin access to 8083.

## LAN access

Only on a trusted LAN, you may follow the [Deployment guide](DEPLOY.md) to explicitly set both frontend and backend host binding addresses to `0.0.0.0`, then visit `http://HOST:18083`, where `HOST` must be replaced with the server's RFC1918 private IPv4 address; no domain or certificate is required. The token is kept only in current page memory and is not written to browser persistent storage.

The console allows HTTP token submission on loopback and literal RFC1918 private IPv4 addresses, and allows HTTPS. Public HTTP addresses and ordinary hostnames are rejected for token submission; a hostname resolving to a private address is not automatically treated as private. Use the server's private IPv4 address for LAN HTTP, or use HTTPS/an SSH tunnel for other access patterns.

**HTTP transmits tokens and data in plaintext; use it only on a trusted LAN.** Restrict port sources and forbid Internet port forwarding; browser address checks are not network isolation. Expanding the listening scope does not change the server's optional authentication configuration and does not start RF jobs; when no token is configured, both ports allow anonymous management. HTTP transmits tokens and data without encryption; restrict access to trusted clients. Browser checks do not replace firewall controls or authenticate the network.

A responsive layout and bilingual labels are UI features, not a certification of accessibility or RF operation; record browser and viewport in manual acceptance reports.
