# Contributing

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

Use synthetic fixtures only. Keep every RF experiment within owned test SIM/device scope and a shielded room/enclosure. Never commit credentials, raw captures, identity records or message content.

1. Use Go 1.26; run `gofmt`, `go vet ./...`, `go test ./...` and `go test -race ./...` on a supported host.
2. Update OpenAPI, Postman checks and bilingual docs when changing an endpoint.
3. Add tests for validation, authentication, cancellation, redaction and error paths.
4. Preserve default demo mode, explicit optional-authentication semantics and no startup job. Missing configuration permits anonymous access; malformed configured credentials must fail startup, never downgrade to anonymous access. Shell command interpolation must not be introduced for request parameters.
5. Run `python scripts/release_export.py --output release-export` and review the resulting manifest before publication.
6. Describe what was actually tested, separately from tests needing RF hardware.

Record the provenance and license of new dependencies first; do not copy old workspace code with unverified licensing. Keep the version and CHANGELOG in sync; breaking changes must be documented in the migration guide. Do not include private server addresses or real account details in pull requests.
