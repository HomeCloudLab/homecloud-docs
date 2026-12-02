# CLI commands

Complete command map for the `homecloud` binary.

## Meta

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud version` | — | Version (`--check` for updates) |
| `homecloud update` | — | Install a newer standalone release |
| `homecloud install` / `uninstall` | — | Helper installers where applicable |

## Configuration & login

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud configure` | — | Interactive Access Key profile (`--set-default` to make it the default) |
| `homecloud configure import` | — | Import credentials JSON |
| `homecloud config show` | — | Show active config |
| `homecloud login` | — | Console JWT (`--browser` for passkeys) |

## Identity & access (CLI 0.3.0+)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud me whoami` / `me permissions` / `me context` | JWT or user-bound key | Identity, effective permissions, context |
| `homecloud me` | JWT (falls back to `whoami` with an Access Key) | Profile |
| `homecloud me mfa` / `me devices list\|revoke` / `me update` | JWT only | MFA status, signed-in devices, settings |
| `homecloud access-keys list\|create\|delete\|rotate` | JWT or user-bound key | Manage Access Keys (secret shown once) |
| `homecloud iam policies\|roles\|groups\|attachments …` | JWT or user-bound key | Manage IAM (`iam.read` / `iam.manage`) |
| `homecloud iam service-accounts list\|get` | JWT or user-bound key | Service accounts (read-only) |
| `homecloud iam simulate\|permissions\|registry` | JWT or user-bound key | Policy simulator, effective permissions, registry |
| `homecloud users list\|create\|update\|delete` | JWT or user-bound key | Account IAM users |
| `homecloud users members list\|invite\|update\|remove` | JWT or user-bound key | Members and invitations |

Details: [me, access-keys, iam, users](identity.md). Credential precedence: [Authentication](../authentication.md#credential-precedence).

## Operations, audit & quotas (CLI 0.3.0+)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud operations get <id>` | JWT or user-bound key | Check async operation status, progress, and errors (`resources.read`) |
| `homecloud audit list` | JWT or user-bound key | Account audit log with `--limit`, `--action`, `--resource-type`, `--user-id` (`audit.read`) |
| `homecloud quotas list` | JWT or user-bound key | Account quota limits and current usage |

## MCP helpers

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud mcp env` | Console session | Export `HC_ACCESS_TOKEN` for Cursor / Claude Code (`--shell`, `--persist`) |
| `homecloud mcp token` | User-bound Access Key | Exchange SigV1 key for a short-lived (~1h) Remote MCP JWT |
| `homecloud mcp print-token` | Console session | Print current Console JWT to stdout |

Setup guide: [MCP setup](../../mcp/setup.md).

## Accounts & apps

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud accounts list` | JWT | List accounts |
| `homecloud accounts switch` | JWT | Switch active account |
| `homecloud apps list` | JWT | List applications |

## Queues (management) & MQ (data plane)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud queues list` | Access Key (SigV1) or JWT | List queues (`--live` for depths) |
| `homecloud queues get` | Access Key (SigV1) or JWT | Queue details |
| `homecloud queues create` | Access Key (SigV1) or JWT | Create queue (`resources.create`) |
| `homecloud queues update` | Access Key (SigV1) or JWT | Update visibility, retention, DLQ retries (`resources.update`) |
| `homecloud queues delete` | Access Key (SigV1) or JWT | Delete queue (`resources.delete`, `--yes`) |
| `homecloud mq send` | Access Key | Publish message(s) |
| `homecloud mq receive` | Access Key | Receive messages |
| `homecloud mq delete` | Access Key | Delete by sequence |
| `homecloud mq purge` | Access Key | Purge queue |
| `homecloud mq receive-dlq` | Access Key | Read DLQ |
| `homecloud mq delete-dlq` | Access Key | Delete DLQ message |
| `homecloud mq purge-dlq` | Access Key | Purge DLQ |

## Secrets

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud secrets list` | Access Key (SigV1) or JWT | List secret metadata (no values; `secrets.read`) |
| `homecloud secrets describe` | Access Key (SigV1) or JWT | Secret metadata, version, key names (`secrets.read`) |
| `homecloud secrets create` | Access Key (SigV1) or JWT | Create secret (optional initial values) |
| `homecloud secrets delete` | Access Key (SigV1) or JWT | Delete secret and all versions (`secrets.delete`, `--yes`) |
| `homecloud secrets get` | Access Key | Get values (`--format json\|env\|yaml`) |
| `homecloud secrets put` | Access Key | Replace entire value map (`--merge` to upsert) |
| `homecloud secrets set` | Access Key | Upsert `KEY=VALUE` pairs |

Details: [secrets](secrets.md), [mq](mq.md).

## Object storage (`so`)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud so ls-buckets` | JWT | List buckets |
| `homecloud so ls` | Access Key | List objects |
| `homecloud so cp` | Access Key | Copy one file local ↔ SO |
| `homecloud so sync` | Access Key | Sync directory ↔ prefix |
| `homecloud so rm` | Access Key | Delete object / prefix |

Details: [so](so.md).

## Functions (`fn`)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud fn list` | session / key as configured | List functions |
| `homecloud fn get` | JWT or Access Key | Function details (runtime, handler, limits, latest version) |
| `homecloud fn versions list` | JWT or Access Key | List deployed versions (`function.read`) |
| `homecloud fn invoke` | Access Key (HMAC) | Invoke with JSON payload via Function URL |
| `homecloud fn url` | JWT | Show / manage function URL info |
| `homecloud fn logs` | JWT | Fetch logs (`--follow` for live SSE) |
| `homecloud fn watch` | JWT | Wait for next invocation and stream live SSE logs |

Details: [fn](fn.md).

## Containers

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud containers list` | JWT | List container services |
| `homecloud containers create` | JWT | Create a service (`--image`, `--region`, …) |
| `homecloud containers get` | JWT | Service detail |
| `homecloud containers tasks` | JWT | List tasks for a service |
| `homecloud containers revisions` | JWT | List revisions |
| `homecloud containers logs` | JWT | Retained task logs |
| `homecloud containers delete` | JWT | Delete a service |

Details: [containers](containers.md). Guide: [Containers](../../guides/containers.md).

## Domains

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud domains list` | JWT | List domains |
| `homecloud domains create` | JWT | Add a domain (`--dns-mode external` or `homecloud`) |
| `homecloud domains get` | JWT | Domain detail |
| `homecloud domains verify` | JWT | Verify TXT or nameservers |
| `homecloud domains attach` | JWT | Connect a hostname (`--host test` relative; empty = root) |
| `homecloud domains detach` | JWT | Detach a hostname attachment |
| `homecloud domains records` | JWT | List HomeCloud DNS records |
| `homecloud domains record-create` | JWT | Create a hosted DNS record |
| `homecloud domains record-update` | JWT | Update a hosted DNS record |
| `homecloud domains record-delete` | JWT | Delete a hosted DNS record |
| `homecloud domains delete` | JWT | Delete a domain (detach services first) |

Details: [domains](domains.md). Guide: [Domains](../../guides/domains.md).

## Tasks

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud tasks search` / `list` / `mine` | JWT or user-bound key | Smart search (`@user`, `&label`, `due:overdue`, …) |
| `homecloud tasks get` / `activity` | JWT or user-bound key | Item detail / discussion timeline |
| `homecloud tasks create` / `update` / `patch` | JWT or user-bound key | Create / update (usernames, smart `--due`) |
| `homecloud tasks assign` / `assign-me` / `unassign` | JWT or user-bound key | Assignees |
| `homecloud tasks comment*` / `watch*` / `label*` | JWT or user-bound key | Discussion, watchers, labels |
| `homecloud tasks archive` / `restore` / `delete` | JWT or user-bound key | Lifecycle |
| `homecloud tasks link` / `share*` / `people` | JWT or user-bound key | Resources, public shares, members |

Details: [tasks](tasks.md). Guide: [Tasks](../../guides/tasks.md).

## Diagrams

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud diagrams list` | JWT or user-bound key | List diagrams |
| `homecloud diagrams get` | JWT or user-bound key | Diagram + document |
| `homecloud diagrams create` | JWT or user-bound key | Create diagram |
| `homecloud diagrams patch` | JWT or user-bound key | Update name/description/document |
| `homecloud diagrams delete` | JWT or user-bound key | Delete diagram (`diagrams.delete`, `--yes`) |
| `homecloud diagrams shares list\|create\|revoke` | JWT or user-bound key | Public share links for a diagram |

Details: [diagrams](diagrams.md). Guide: [Diagrams](../../guides/diagrams.md).

## Image registry (`ir`)

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud ir login` | Access Key | `docker login` helper |
| `homecloud ir get-login-password` | Access Key | Print secret for `--password-stdin` |
| `homecloud ir repo list\|create\|get\|delete` | Access Key or JWT | Manage IR repositories (`--yes` on delete) |
| `homecloud ir tags list` | Access Key or JWT | List pushed tags & digests |
| `homecloud ir lifecycle get\|put` | Access Key or JWT | Manage `keep_last` / `protected_tags` retention policy |
| `homecloud ir usage` | Access Key or JWT | Storage usage |

Details: [ir](ir.md).

## Mail

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud mail mailboxes` | | List mailboxes |
| `homecloud mail messages` | | List messages |
| `homecloud mail get` | | Message detail |
| `homecloud mail attachment` | | Download attachment |

Details: [mail](mail.md).

## Billing, usage, monitoring

| Command | Auth | Description |
|---------|------|-------------|
| `homecloud usage list` | JWT | Metered quantities (no prices) |
| `homecloud billing summary` | JWT | Month-to-date estimate |
| `homecloud billing forecast` | JWT | Period forecast (Estimate) |
| `homecloud billing invoices` | JWT | List invoices |
| `homecloud monitoring workspace` | JWT | Monitoring workspace |
| `homecloud monitoring dashboards` | JWT | Default charts |

Details: [billing](billing.md).

## URI scheme

```bash
homecloud so cp ./file.txt so://media/path/file.txt
homecloud so sync ./dist so://my-website/ --delete
homecloud so sync so://docs/ ./site --delete
homecloud so rm so://media/old/ --recursive
```

## Output formats

```bash
homecloud queues list --output table
homecloud mq send q --body '{}' --output json
homecloud so sync ./dist so://b/ --output json
```
