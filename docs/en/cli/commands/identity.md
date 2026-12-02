# me, access-keys, iam, users

Identity and access management from the terminal. Requires CLI **0.3.0+** / SDK **0.6.0+**.

Every command accepts `--profile` and `--output table|json|yaml|jsonl`. The CLI performs **no** permission checks of its own: when the API answers 403 the CLI prints
`Permission denied: your identity is missing permission 'iam.manage'.` (the permission named by the API), a hint to run `homecloud me permissions`, and exits non-zero. Destructive commands ask for confirmation unless you pass `--yes`.

## Auth matrix

| Command | Works with Access Key | Notes |
|---------|-----------------------|-------|
| `me whoami`, `me context`, `me permissions` | User-bound key or JWT | Service-account / role keys are rejected |
| `me` (show) | JWT; with only an Access Key it falls back to `whoami` data | The API does not accept SigV1 on `/auth/me` |
| `me update`, `me mfa`, `me devices …` | **JWT only** (`homecloud login`) | The API does not accept SigV1 on `/auth/*` |
| `access-keys …`, `iam …`, `users …` | User-bound key or JWT | Requires the matching IAM permission |

## me

```bash
homecloud me                              # profile (same as `me show`)
homecloud me whoami                       # signed-in identity (works with an Access Key)
homecloud me permissions                  # effective permissions, flattened
homecloud me permissions --user <id>      # another user (needs iam.manage)
homecloud me context
homecloud me mfa
homecloud me devices list
homecloud me devices revoke <device-id> --yes
homecloud me devices revoke --others --yes
homecloud me update --display-name "Ada" --theme midnight --no-task-email
```

`me update` flags: `--display-name`, `--username`, `--locale en|he`, `--theme`, `--timezone local|utc`, `--default-region`, `--task-email/--no-task-email`, `--security-email/--no-security-email`.

## access-keys

```bash
homecloud access-keys list [--user <id>]
homecloud access-keys create ci-deploy            # secret printed once
homecloud access-keys delete <HCAK… | row-uuid> --yes
homecloud access-keys rotate --name ci-deploy --yes   # create new, then delete the old one
```

!!! warning
    The secret is shown **once**. Store it immediately; it cannot be retrieved later.

## iam

```bash
homecloud iam registry                            # permission / action registry
homecloud iam permissions [--user <id>]
homecloud iam simulate so:GetObject --resource 'arn:…' [--user <id>]

homecloud iam policies list|get|create|new-version|delete
homecloud iam policies create my-policy --document-file policy.json --description "…"
homecloud iam policies new-version my-policy --document-file policy.json [--no-default]

homecloud iam roles list|get|create|delete|attach|detach|trust
homecloud iam roles create deployer --trust-file trust.json --managed-policy ReadOnly
homecloud iam roles attach deployer <policy-arn>

homecloud iam groups list|get|create|delete|add-member|remove-member
homecloud iam groups add-member Builders <user-id>

homecloud iam service-accounts list|get          # read-only

homecloud iam attachments list   --type user --id <id>
homecloud iam attachments attach <policy-arn> --type user --id <id>
homecloud iam attachments detach <policy-arn> --type user --id <id> --yes
```

Policy, role and group arguments accept a UUID **or** a name. Reads need `iam.read`; writes need `iam.manage`.

## users

```bash
homecloud users list
homecloud users create alice --email a@example.com --access-template builder [--create-access-key]
homecloud users update <user-id> --inactive
homecloud users delete <user-id> --yes

homecloud users members list
homecloud users members invite bob@example.com --access-template reader
homecloud users members update <user-id> --access-template admin
homecloud users members remove <user-id> --yes
```

`--access-template` is `owner|admin|builder|reader` (maps to the `AccountOwners|AccountAdmins|Builders|Readers` system groups, selectable with `--system-group`). `--role owner|admin|developer|viewer` is a deprecated alias; `--group-id` and `--policy-arn` are repeatable.

Users commands need `iam.manage`; members list/update/remove need `members.manage`, invite needs `members.invite`.

## operations, audit & quotas

```bash
homecloud operations get <operation-id>             # async op status/progress (resources.read)
homecloud audit list [--limit 50] [--action …]      # account audit log (audit.read)
homecloud audit list --resource-type bucket --user-id <uuid>
homecloud quotas list                               # quota limits & current usage
```

See also: [Authentication](../authentication.md), [IAM guide](../../guides/iam.md), [Access Keys](../../getting-started/access-keys.md).
