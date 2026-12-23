# REST API v1

[English](API.md) | [简体中文](API.zh-CN.md)

Direct backend base URL: `http://127.0.0.1:8083/api/v1`. The frontend retains the same-origin API at `http://127.0.0.1:18083/api/v1`; it does not make cross-origin browser requests to port 8083. Both listeners are enabled by default. The backend is API-only: `/` returns 404, not the Web console. When a token is configured, management API routes (including OpenAPI) require `Authorization: Bearer TOKEN`. Without configured credentials, they allow anonymous access. `GET /api/v1/auth` is always public and returns `data.required` (boolean), not the token. Health routes `/healthz` and `/readyz` are unauthenticated and expose only liveness/readiness.

For explicitly enabled trusted-LAN deployment, replace the host with `HOST` (the server's RFC1918 private IPv4 address): `http://HOST:8083/api/v1`. HTTP sends tokens and data without encryption; restrict access to trusted clients and do not forward ports to the Internet. See [Deployment](DEPLOY.md) for both bind variables. The frontend still uses the `http://HOST:18083` same-origin API and requires no cross-origin configuration.

Authentication is determined by server configuration: with no token configured, access is anonymous; when a valid token is configured, management APIs require Bearer authentication except the public `/auth`. Anonymous clients can likewise create/cancel jobs and read/delete results; use only on a trusted LAN. Tokens must not be placed in URLs, logs or screenshots. The backend listener defaults to `GSMSNIFFER_API_ADDR=:8083` and provides API only; the frontend defaults to `GSMSNIFFER_ADDR=:18083` and retains the same-origin API, avoiding cross-origin access. Both listeners are enabled by default and share the authentication mode and configured token.

Standard JSON envelope (OpenAPI alone returns its native schema representation):

```json
{"code":"ok","message":"ok","data":{},"request_id":"request identifier"}
```

Use HTTP status as the primary success/error signal. Clients should preserve `request_id` when reporting problems; do not depend on human-readable message wording. Determine results by HTTP status; keep request_id when reporting errors.

| Method | Path | Purpose |
|---|---|---|
| GET | `/auth` | Public authentication mode: `data.required` |
| GET | `/status` | Service mode/status |
| GET | `/capabilities` | Available adapters/dependencies |
| GET | `/jobs` | List jobs |
| POST | `/jobs` | Create bounded job |
| GET | `/jobs/{id}` | Job detail |
| DELETE | `/jobs/{id}` | Cancel/stop job |
| GET | `/observations?kind=frequencies&limit=100&offset=0` | Paginated observations |
| DELETE | `/observations` | Clear observations |
| GET | `/openapi.json` | Machine-readable schema |

Identities are permanently masked; SMS observations are redacted events, not plaintext message bodies. There is no unmask/export-raw API. Identities are permanently masked; SMS records events only and no plaintext content is retained; this is a breaking change relative to the legacy tool.

Each observation carries `source=demo|shielded|unknown`; distinguish per-record provenance when state survives a mode change. Do not treat old demo observations as hardware results. Each record's source is independent of the current service mode; `unknown` must not be treated as confirmed RF data.

Observation `kind`: `frequencies`, `imsi`, `sms`. Job `kind`: `scan`, `capture`. Band: `GSM900`, `DCS1800`. Capture mode: `imsi`, `sms`. Duration is positive and capped by `GSMSNIFFER_MAX_DURATION_SECONDS` (default 300). A scan accepts band only: omit frequency_mhz and mode. A new capture requires mode plus scan_job_id, band and frequency_mhz from a selectable GET /api/v1/frequencies row. The referenced scan must have finished or been cancelled, and its retained observation must match the current runtime mode. Manual frequencies without a matching scan are rejected. Pagination limit is 1–500 and offset is nonnegative. Job states are running, finished, cancelled and failed. Read the OpenAPI schema for exact field requirements and response shapes.

Example request for the default **demo** service (synthetic output only):

```bash
# Token-free deployment; when authentication is enabled, add -H "Authorization: Bearer $TOKEN".
curl --fail-with-body http://127.0.0.1:8083/api/v1/jobs \
  -H 'Content-Type: application/json' \
  -d '{"kind":"scan","band":"GSM900","duration_seconds":60,"shielded_ack":true}'
```

The acknowledgment is an explicit operator assertion; it is not a measurement of shielding. The same request sent to a shielded service may request a real laboratory operation. Do not run it before completing the deployment checklist. Checking the acknowledgment does not mean physical shielding has been verified.

## Errors and client behavior

Expect 401 for missing/invalid authentication only when authentication is enabled. Expect other 4xx for malformed JSON, invalid fields, missing job or conflicting state. Dependency failures should be treated as actionable errors, not empty successful captures. Handle non-JSON proxy errors, bounded request timeouts and retries carefully; do not blindly retry POST jobs because duplicate operations may result. Always query state before retrying.

Import `postman/gsmsniffer.postman_collection.json`; configure `baseUrl` (default `http://127.0.0.1:8083`, without `/api/v1`) and optional `token` locally (leave it empty for anonymous mode). Postman defaults to a direct connection to backend 8083; `baseUrl` does not append a path prefix. Collection defaults to read-only probes; authentication assertions must follow the server-reported mode. Mutating demo examples are skipped unless allowMutations=true and the prior status request confirms demo mode. No real token is exported.

## Frequency selection contract

`GET /api/v1/frequencies` returns the standard envelope with `data.items` and `data.total`. Each item contains `scan_job_id`, `band`, `frequency_mhz`, `arfcn`, `cell_id`, `lac`, `mcc`, `mnc`, `power_dbm`, `source`, `timestamp`, and `selectable`. No query parameters are accepted. Newest observations win per scan/channel. Running scans remain visible with `selectable=false`.

`POST /api/v1/jobs` with `kind=capture` must use the selected item's `scan_job_id`, `band`, and `frequency_mhz`, together with `mode=imsi|sms`, duration and `shielded_ack=true`. Requests with no matched selectable result return400; an active job returns409. Scan requests omit scan_job_id/mode/frequency. Observation records now include `job_id` and `band` for provenance; older history may omit these fields.
