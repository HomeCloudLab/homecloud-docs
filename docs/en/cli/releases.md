# CLI releases

Binaries are published to the public `homecloud-cli` bucket on every git tag.

## Latest

```text
https://homecloud-cli.so.holab.abrdns.com/releases/latest/VERSION
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-linux-amd64
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-darwin-arm64
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-windows-amd64.exe
```

## Version history

| Version | Highlights |
|---------|------------|
| v0.3.0 | `me`, `access-keys`, `iam`, `users` commands; **credential precedence change** (constructor/flags > explicit `--profile` > env keys > default profile; env keys no longer override `--profile`; missing explicit profile is an error); `configure` only sets the default when none exists or with `--set-default`; needs SDK 0.6.0 |
| v0.2.53 | Full `tasks` CLI (search/assign/comment/labels/archive/share) + `diagrams` list/get/create/patch; needs SDK 0.5.21 |
| v0.2.52 | `containers scale` / `force-redeploy` / `rollback` / `deployments`; needs SDK 0.5.20 |
| v0.2.51 | `containers` (list/create/get/delete/tasks/revisions/logs) via JWT → `compute.{apex}`; needs SDK 0.5.19 |
| v0.2.50 | `secrets create` (Access Key; optional KEY=VALUE / `--file`); `so ls-buckets` via management SigV1 (fixes empty list for unprefixed buckets); needs SDK 0.5.18 |
| v0.2.49 | `secrets get` / `put` with `--format json\|env\|yaml`; needs SDK 0.5.17 (`get_value` / `put_value`) |
| v0.2.48 | Fix release MinIO upload (`mc` download URL 410 → AIStor client) |
| v0.2.47 | Public identity uses 12-digit `account_number` (IR help / whoami via SDK 0.5.16) |
| v0.2.46 | Smoke-test fix for Typer Click `Exit` (binary release) |
| v0.2.45 | `domains record-update` / `record-delete` / `detach` |
| v0.2.44 | `fn logs` cursor pagination (`--limit` / `--cursor` / filters); list is metadata-only |
| v0.2.43 | `fn logs --follow` / `fn watch` live SSE invocation logs |
| v0.2.40 | `so sync` bucket↔bucket (`so://` → `so://`); unified SDK `so.sync(source, dest)` |
| v0.2.31 | `usage list`, `billing summary/forecast/invoices`, `monitoring workspace/dashboards` |
| v0.2.30 | Managed errors (no traceback); `homecloud update` / `version --check` |
| v0.2.18 | Bidirectional `so cp` (download + upload); byte progress on single-file copy |
| v0.2.17 | Unified byte-based `so sync` progress (speed, ETA) for upload and download; fix exact single-file `so://` URI sync |
| v0.2.16 | Fix `so sync` download for keys with spaces (`Signature mismatch`) and large files (streaming) |
| v0.2.15 | `so sync` overwrites by default; `--skip` for same-size skip (breaking vs prior size-skip default) |
| v0.2.14 | Retry transient transfer errors, cache account resolution, clearer error messages |
| v0.2.13 | Parallel `so sync` / `so rm -r` (`-j` workers), HTTP connection reuse |
| v0.2.12 | Bidirectional `so sync` (upload + download), `client.so` API |
| v0.2.11 | Live progress for `so sync` / `cp` / `rm` |
| v0.2.10 | `so sync`, `so rm -r`, `so://` URIs, inline credentials |
| v0.2.8 | MQ body fix, login username, PowerShell JSON |
| v0.2.6 | First public binary release |

Full changelog: [homecloud-cli releases](https://github.com/HomeCloudLab/homecloud-cli/releases)

## Check installed version

```bash
homecloud version
# homecloud 0.2.30 (linux-x86_64, standalone)

homecloud version --check   # compare to latest release
homecloud update --check
homecloud update            # install latest (standalone only)
homecloud update --version 0.2.30
```
