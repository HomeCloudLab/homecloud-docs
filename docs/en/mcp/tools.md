# MCP tool reference

Every tool below is registered on Remote MCP (`https://mcp.{apex}/mcp/`). All tools verify your IAM policy through Identity (`/internal/identity/v1/access`) before touching any resource.

**Conventions:**

- Tools marked **`confirm=true`** fail unless you explicitly pass `confirm: true`.
- Prefer compact list tools first (`*_list`, `tasks_search`), then fetch detail (`*_get`) only for the specific ID or key you need.
- Hosts supporting **MCP Apps** (`io.modelcontextprotocol/ui`) render interactive HTML widgets (`ui://homecloud/tasks-board.html` for Tasks items, `ui://homecloud/catalog-board.html` for catalog tables/actions). All clients always receive Markdown text as well.

---

## Tasks (19 tools)

HomeCloud Tasks exposes a consolidated Jira-style MCP surface. Task keys accept either a number (`"12"`) or the full key (`"TASK-12"`).

### Workflow & search tips

- **Call `tasks_schema` first** before `tasks_create` or `tasks_transition` whenever you need valid statuses, workflow transitions, types, or description formats.
- **Search query grammar (`q`):** supports `@username` (`@me`), `&label`, `type:task|bug|…`, `status:open|…`, `due:overdue|today|week`, `area:<uuid>|none`, `priority:p1..p5`, and `#service/path` resource references.
- **Priority inputs:** accepted in `p1..p5`, `1..5`, English (`critical`, `urgent`, `high`, `medium`, `normal`, `low`, `lowest`), or Hebrew (`קריטי`, `גבוה`, `בינוני`, `נמוך`, `נמוך מאוד`).
- **Areas (`area_id`):** product name for task swimlanes/projects (`area_id` is accepted as an alias for `project_id`).

### Schema, directory & reads

| Tool | Purpose & when to use | Key parameters | Permission |
|------|-----------------------|----------------|------------|
| `tasks_schema` | Fetch live task types, statuses, allowed transitions, priorities, and description formats. **Call before creating or transitioning.** | — | `tasks.read` |
| `tasks_search` | **Primary task finder.** Filter by smart query string or structured fields; returns board cards + cursor pagination. | `q`, `type`, `status`, `assignee`, `label`, `area_id`, `priority`, `due`, `archived`, `external_id`, `limit`, `cursor`, `sort`, `compact`, `fields` | `tasks.read` |
| `tasks_get` | Fetch full detail for one task (full description, creator, area name, due date, labels). | `key` (required), `mark_seen` (`false` default), `compact`, `fields` | `tasks.read` |
| `tasks_activity` | Read chronological task history + full comments, quotes, reactions, and attachment `so_uri` pointers. | `key` (required), `limit` (default 50, max 500) | `tasks.read` |
| `tasks_people_list` | List account users (usernames/emails) to resolve `@username` queries or assignees. | — | `tasks.read` |
| `tasks_labels_list` | List the account-wide task label catalog. | `include_archived` (`false` default) | `tasks.read` |

### Create, edit, transition & bulk

| Tool | Purpose & when to use | Key parameters | Permission |
|------|-----------------------|----------------|------------|
| `tasks_create` | Create a new task, bug, or sub-task (`parent_key`). | `title` (required), `type`, `description`, `description_format`, `status`, `assignees`, `due_at`, `area_id`, `priority`, `label_names`, `parent_key`, `external_id`, `compact`, `fields` | `tasks.create` |
| `tasks_update` | Patch fields on an existing task (title, description, assignees, due date, labels, priority, area, parent). | `key` (required), `title`, `description`, `description_format`, `type`, `status`, `priority`, `assignees`, `due_at`, `area_id`, `parent_key`, `label_names`, `clear_assignee` | `tasks.update` |
| `tasks_transition` | Move a task to another workflow status only (validates against `tasks_schema` transitions). | `key` (required), `status` (required) | `tasks.update` |
| `tasks_bulk` | Batch create/upsert up to 100 tasks (`action="upsert"`), upsert one by `external_id`, or batch delete (`action="delete"` with **`confirm=true`**). | `action` (`upsert` \| `delete`), `items[]`, `keys[]`, `external_id`, `confirm` | `tasks.create` + `tasks.update` (`upsert`) · `tasks.delete` (`delete`) |

### Comments, labels, links, lifecycle & sharing

| Tool | Purpose & when to use | Key parameters & actions | Permission |
|------|-----------------------|--------------------------|------------|
| `tasks_comment` | Read and manage task discussion and attachment download URLs. | `key` (required), `action`: `add` (default, needs `body`, optional `quote_comment_id`), `list`, `get` (`comment_id`), `update` (`comment_id` + `body`), `delete` (`comment_id` + **`confirm=true`**), `react` (`comment_id` + `reaction_id`), `file_url` (`comment_id` + `so_uri` → presigned URL) | `tasks.read` (`list`/`get`/`file_url`) · `tasks.update` (`add`/`update`/`react`) · `tasks.delete` (`delete`) |
| `tasks_label` | Attach or detach a label on a task. | `key` (required), `action` (`add` \| `remove`), `name`, `color`, `label_id` | `tasks.update` |
| `tasks_link` | Link tasks to each other or to HomeCloud platform resources (`resource_type` + `resource_id`), list links, or unlink. | `key` (required), `action`: `link` (`to_key` + `relation_type` **or** `resource_type` + `resource_id`), `list`, `unlink` (`relation_id` or `link_id` + **`confirm=true`**) | `tasks.read` (`list`) · `tasks.update` (`link`/`unlink`) |
| `tasks_watch` | Subscribe or unsubscribe a user from task notifications. | `key` (required), `action` (`watch` \| `unwatch`), `user` (`"me"` default) | `tasks.update` |
| `tasks_archive` | Soft-archive (optionally mark cancelled) or restore an archived task. | `key` (required), `action` (`archive` \| `restore`), `cancel` | `tasks.update` |
| `tasks_share` | List, create (returns public token URL once), or revoke public read-only task share links. | `key` (required), `action`: `list`, `create` (`expires_in`, `label`, `include_discussion`), `revoke` (`share_id` + **`confirm=true`**) | `tasks.update` |
| `tasks_areas` | List existing task areas (swimlanes) or create a new area. | `action` (`list` \| `create`), `name`, `slug`, `description` | `tasks.read` (`list`) · `tasks.create` (`create`) |
| `tasks_projects` | **Deprecated alias** of `tasks_areas` — use `tasks_areas` instead. | Same as `tasks_areas` | `tasks.read` / `tasks.create` |
| `tasks_delete` | Permanently delete a task. Prefer `tasks_archive` for soft removal. | `key` (required), **`confirm=true`** | `tasks.delete` |

---

## Object Storage & Queues (4 tools)

Read-only control-plane and listing inspection for SO and MQ.

| Tool | Purpose & when to use | Key parameters | Permission |
|------|-----------------------|----------------|------------|
| `so_list_buckets` | List Object Storage buckets in the account (shows managed flags). | — | `resources.read` |
| `so_list_objects` | Browse objects in a bucket by prefix or recursively. | `bucket` (required), `prefix`, `recursive` (`false` default), `page_size` (1–1000, default 100) | `resources.read` |
| `mq_list_queues` | List Message Queue definitions; pass `live=true` to include live queue depths and DLQ counts. | `live` (`false` default) | `resources.read` |
| `mq_get_queue` | Fetch full definition and limits for a single queue. | `queue_name` (required) | `resources.read` |

---

## Platform Services & Billing (17 tools)

Account inventory, serverless invocation, architecture diagrams, DNS record management, metadata-safe secrets/mail views, and cost visibility.

| Tool | Purpose & when to use | Key parameters & limits | Permission |
|------|-----------------------|-------------------------|------------|
| `accounts_list` | List HomeCloud accounts accessible to your signed-in user. | `limit` | `resources.read` |
| `apps_list` | List deployed applications (compact summaries), optionally filtered by project or status. | `project_id`, `status`, `limit` | `resources.read` |
| `apps_get` | Get compact metadata for one application by ID. | `application_id` (required) | `resources.read` |
| `domains_list` | List domains registered/attached to the account. | `limit` | `resources.read` |
| `domains_get` | Get detailed configuration and verification state for one domain. | `domain_id` (required) | `resources.read` |
| `domains_record_upsert` | Create (`POST`) or update (`PATCH` when `record_id` is passed) a DNS record on a hosted domain. **Requires `confirm=true`.** | `domain_id`, `type`, `record`, `host`, `ttl` (60–86400, default 300), `priority`, `record_id`, `mode`, **`confirm=true`** | `domain.attach` |
| `functions_list` | List serverless functions (`id`, `name`, `runtime`, `status`). | `limit` | `resources.read` |
| `fn_invoke` | Invoke a function using your Console JWT and return compact execution metadata (`id`, `status`, `duration_ms`, `has_response`, `error`). | `function_name` (required), `event` (JSON object ≤ 32 KiB), `version_id`, `async_mode` | `function.invoke` |
| `diagrams_list` | List architecture diagrams (`id`, `name`, `updated_at`). | `limit` | `diagrams.read` |
| `diagrams_get` | Fetch summary metadata for one diagram (omits raw graph JSON to protect context size). | `diagram_id` (required) | `diagrams.read` |
| `diagrams_create` | Create a new architecture diagram, optionally seeded with a JSON document. | `name` (required), `description`, `document` (JSON object ≤ 256 KiB) | `diagrams.create` |
| `secrets_list` | List secret names, IDs, and ARNs. **Metadata only — never returns secret values.** | `limit` | `secrets.read` |
| `usage_summary` | Fetch current metered resource usage summary (quantities). | — | `billing.read` |
| `billing_summary` | Fetch month-to-date account billing overview and estimates. | — | `billing.read` |
| `mail_list_mailboxes` | List account mailboxes (`id`, `address`, `display_name`, `unread_count`). | `limit` | `resources.read` |
| `mail_list_messages` | List email metadata (`from`, `to`, `status`, flags, and `subject_snippet` capped at 160 chars). **Never returns `body_text` or `body_html`.** | `mailbox_id`, `folder`, `direction`, `status`, `search`, `cursor`, `limit` (hard cap 50) | `resources.read` |
| `ir_list_repos` | List private Image Registry repositories and registry host. | `limit` | `resources.read` |

---

## Containers on Compute (5 tools)

Inspect and control managed container services running on HomeCloud Compute.

| Tool | Purpose & when to use | Key parameters & limits | Permission |
|------|-----------------------|-------------------------|------------|
| `containers_list` | List managed container services (`id`, `name`, `status`, `region_code`, `desired_count`, `generation`). | `limit` | `containers.read` |
| `containers_get` | Fetch one container service plus up to 20 recent task IDs (use a `task_id` with `containers_logs`). | `service_id` (required), `limit` | `containers.read` |
| `containers_logs` | Read container task log lines incrementally using `after_sequence`. | `task_id` (required), `after_sequence`, `limit` (default 50, max 200 lines; each line capped at 500 chars) | `containers.read` |
| `containers_scale` | Change `desired_count` on a container service without creating a new revision. **Requires `confirm=true`.** | `service_id` (required), `desired_count` (0–100), **`confirm=true`** | `containers.update` |
| `containers_force_redeploy` | Trigger a fresh rollout of the current revision. **Requires `confirm=true`.** | `service_id` (required), **`confirm=true`** | `containers.update` |

---

## Intentionally excluded capabilities

Some data-plane or sensitive operations are deliberately **not** exposed over Remote MCP:

- **Secret values (`secrets get`):** Remote MCP exposes `secrets_list` metadata only so secret plaintext never enters LLM context windows. Read values via the Console or `homecloud secrets get` (Access Key).
- **Mail bodies:** `mail_list_messages` strips HTML/text bodies to reduce prompt-injection and PII leakage risk.
- **Object uploads/downloads & Queue send/receive (`mq send`, `so cp`/`sync`):** Binary transfers and high-throughput Access Key data-plane messaging belong in the [CLI](../cli/index.md) and [SDK](../sdk/index.md).
- **Function URL HMAC invocation:** Use `fn_invoke` (JWT) inside MCP, or `homecloud fn invoke` / SDK for Access Key Function URL calls.
