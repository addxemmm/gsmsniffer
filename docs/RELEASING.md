# GitHub / Docker Hub publishing

[English](RELEASING.md) | [简体中文](RELEASING.zh-CN.md)

## Current policy

Publish only **`addxemmm/gsmsniffer:2.1`**. The complete image includes gr-gsm/tshark and defaults to demo. Do not publish separate dependency, commit-qualified or `latest` tags. Source revision labels, provenance and the image digest provide traceability without additional tags.

Keep only the single 2.1 image tag; demo and explicit shielded use the same image. Mode, hardware permissions and image version are independent configuration. Ports are frontend 18083 and backend 8083; the restart policy remains `no`.

## Clean public source

The public repository already exists. Use its clean history for normal updates; do not reinitialize it or push the legacy history. For an independent reviewed source export:

```bash
python scripts/release_export.py --output release-export
```

Export is deny-by-default and rejects symlinks, binary captures, secrets/private-address patterns and forbidden paths; it creates a SHA-256 manifest. Manually review every exported file and its license/provenance. Never include old `.git`, workspace, logs, captures, images/PDFs or screenshots. The scanner does not read excluded private legacy files.

Export is not an automatic license review. First confirm rights for newly added code, NOTICE and external package obligations; do not copy unverified upstream code or re-label it MIT. Routine updates should use the existing clean public repository.

## CI and publication

Registry authentication and build/push actions follow the [official Docker workflow](https://docs.docker.com/build/ci/github-actions/push-multi-registries/).

- `ci.yml`: vet, tests, race tests, build, allowlist/tracked-file validation and a non-publishing full runtime image build.
- `release.yml`: manual dispatch only; validate VERSION, test/build and run RF-free demo smoke before publishing the single `2.1` tag. Creating a GitHub release/tag does not implicitly publish another image.
- Configure `DOCKERHUB_USERNAME` and `DOCKERHUB_IMAGE` for the confirmed namespace and repository. Keep `DOCKERHUB_TOKEN` only in GitHub secrets with the required repository scope; never commit credentials or use an account password.
- Manual validation is non-publishing by default. Set `publish=true` explicitly when publishing. The old `revision_tag` option is retired.
- Use the `dockerhub` environment and restrict workflow edits and release access. Publication does not SSH into servers, deploy containers or start RF jobs.

```bash
gh workflow run release.yml --ref main -f publish=true
```

Triggering the workflow does not itself confirm publication. Verify its successful result, source commit and actual Docker Hub digest. A successful trigger does not mean the image was published; rely on the actual build, push and pull results.

## Release checklist

1. VERSION, changelog, API docs, Postman, image labels and current examples agree on `2.1`.
2. Review the clean export and public diff; exclude private data and credentials.
3. Pass tests, full image build and demo-only smoke checks on both ports; do not imply RF acceptance.
4. Record source commit and final image digest. Review SBOM, vulnerability results and installed package copyright/source obligations before distribution.
5. Publish the single `2.1` tag and verify it can be pulled. Use no devices for the initial container check.
6. Separately deploy with the existing data volume, deliberately selected authentication configuration (retain `compose.auth.yml` for file-based login), and reviewed network bindings: loopback by default, or the explicit trusted-LAN configuration from [Deployment](DEPLOY.md). Confirm `RestartPolicy.Name=no`, both health endpoints and no active startup jobs. For LAN deployment, verify access from a second trusted client and preserve ingress restrictions; do not expose HTTP management ports to the Internet.
7. Only after successful deployment, inventory old tags and remove the explicitly approved obsolete tags. Preserve `2.1`, verify its digest before cleanup and check the final tag list. Delete by tag, not by a shared manifest digest. Keep rollback artifacts locally before cleanup; do not remove other projects' images or data volumes.
8. Publish sanitized release evidence. Retain the [2.0.0 historical record](releases/2.0.0.md), without presenting old tags or ports as current deployment guidance.

After current publishing and server acceptance are complete, clean up historical tags. Each deletion is limited to this repository and verified old tags; keep `2.1` untouched. Old digests in historical documents are audit records and do not guarantee the corresponding remote tags remain pullable.

## Historical tag cleanup

`hub-cleanup.yml` is a separate manual workflow. Supply the verified `expected_digest` for `2.1`; `apply` defaults to `false` for inspection. After server acceptance, explicitly set `apply=true` to remove only the four known obsolete 2.0.0-series tags. The workflow checks the retained digest; it is not a wildcard repository purge. Its Docker Hub credential needs tag-deletion permission.

Historical cleanup runs separately from publishing and only inspects by default. Verify the 2.1 digest and server acceptance first, then explicitly enable deletion; new versions and other projects are outside deletion scope.
