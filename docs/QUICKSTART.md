# Quick start

[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

## Scan-first workflow

1. Open the default **Scan workspace**, select GSM900 or DCS1800, confirm shielding conditions, and start the frequency scan.
2. Scan results are displayed live on the same page and can be filtered by scan batch. Only after the scan finishes or **Stop task** is clicked do the IMSI / SMS buttons on frequency rows become selectable.
3. Click IMSI or SMS on a frequency row; the band, frequency and source scan job are filled in automatically and are no longer entered manually.
4. Set the duration, reconfirm shielding conditions, and explicitly start capture. The selected frequency's results and stop button remain in the workspace; view full history in **Observations**.
5. Only one job runs at a time. After completing/stopping IMSI, you can select SMS from the same frequency, and vice versa; the next job never starts automatically.

No frequencies means no capture. Scan first, then choose a selectable result. The backend verifies `scan_job_id`, band, frequency and the current runtime source; a forged/manual, cleared, failed-scan or unavailable historical selection is rejected. Running scan results are visible but not selectable until finished or cancelled. Unlinked legacy observations remain readable but require a new scan before reuse. The catalog is deduplicated per scan/channel and bounded by retained observations.

Without frequencies capture is not allowed; clearing observations invalidates selected frequencies. Frequencies from older versions without a scan source association need to be rescanned. DEMO is always synthetic data and does not represent real reception; IMSI remains redacted, and SMS retains only events without bodies. Hardware mode and shielding conditions do not change automatically by clicking a frequency.


1. Read the restriction in the root README. Keep the first run in `demo`; no RF device mapping is required. First use demo; no hardware mapping is required.
2. Choose authentication: for a trusted isolated LAN, set `GSMSNIFFER_TOKEN` empty (including any Compose environment file) and do not configure a token file. The console then connects automatically. To require login, follow the optional file-secret overlay in [Deployment](DEPLOY.md#2-optional-authentication). Without login, anyone who can access the management ports can manage jobs and data; restrict the source.
3. For the no-token deployment, run `docker compose -f deploy/docker/compose.yml up -d --build` from the repository root. `.env` is optional; explicitly pass `--env-file .env` if used.
4. Check `docker compose -f deploy/docker/compose.yml ps` and both probes: `curl --fail http://127.0.0.1:18083/healthz` and `curl --fail http://127.0.0.1:8083/healthz`. A green health check proves HTTP liveness, not RF readiness. Health checks only prove that the HTTP service is alive.
5. Open `http://127.0.0.1:18083` and allow automatic connection (or enter the token when authentication is configured); the API-only backend is `http://127.0.0.1:8083/api/v1`. Frontend 18083 and backend 8083 are enabled simultaneously by default, and the frontend still calls the same-origin API. Query capabilities/status before creating a demo job. Status must clearly indicate `demo`. Mock data cannot be used as field measurement results.
6. Finish with `docker compose -f deploy/docker/compose.yml down`. Do not add `-v` unless data deletion is intended. Stopping the service preserves the data volume by default.

Use the single prebuilt image:

```bash
export GSMSNIFFER_IMAGE=addxemmm/gsmsniffer:2.1
docker compose -f deploy/docker/compose.yml pull
docker compose -f deploy/docker/compose.yml up -d --no-build
```

The image includes gr-gsm/tshark but defaults to demo without USB mapping. Compose uses `restart: "no"`; starting it here does not enable boot startup. One tag serves both modes; hardware integration requires the separately reviewed override in [DEPLOY](DEPLOY.md).

The same 2.1 image contains full dependencies and defaults to demo only; no additional image tags are needed. The service does not auto-start on boot, and image presence does not mean real RF acceptance is complete.

For trusted LAN HTTP without a domain or certificate, follow [Deployment](DEPLOY.md#trusted-lan-http): explicitly set both `GSMSNIFFER_BIND=0.0.0.0` and `GSMSNIFFER_API_BIND=0.0.0.0` in the existing deployment environment file, then recreate the same Compose project. Visit `http://HOST:18083`, with `HOST` replaced by the server's RFC1918 private IPv4 address. HTTP transmits tokens and data in plaintext; limit it to a trusted LAN and restrict sources; never forward ports to the Internet; default Compose still binds loopback.

For local development use Go 1.26, `go test ./...`, and `go run ./cmd/server`, with an optional readable token file and both `GSMSNIFFER_ADDR=127.0.0.1:18083` and `GSMSNIFFER_API_ADDR=127.0.0.1:8083` for loopback-only local listeners. For local development, specifying loopback for both ADDR values is recommended; the application defaults are `:18083` and `:8083` respectively. Windows PowerShell uses `$env:GSMSNIFFER_TOKEN_FILE='C:\absolute\path\api_token'`.
