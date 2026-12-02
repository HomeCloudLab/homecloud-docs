# HomeCloud MCP (Model Context Protocol)

HomeCloud exposes a production **Remote MCP** server using Streamable HTTP so AI assistants (Cursor, Claude Code, and MCP-compatible agents) can query and manage your account safely through your existing **IAM policies**.

**Live endpoint:** `https://mcp.holab.abrdns.com/mcp/` (pattern: `https://mcp.{apex}/mcp/`)

## Why Remote MCP is a first-class surface

| Capability | Details |
|------------|---------|
| **Transport** | Streamable HTTP at `https://mcp.{apex}/mcp/` (no local Python runtime or package install required) |
| **Authentication** | OAuth 2.0 Authorization Code + PKCE (`homecloud-mcp-public`), Console JWT (`homecloud login`), or Access Key → JWT exchange (`homecloud mcp token`) |
| **Authorization** | Every tool call checks Identity (`/internal/identity/v1/access`) and mints an `X-Homecloud-AuthZ-Attestation` header; if Identity is unreachable or denies, the call **fails closed** |
| **Interactive MCP Apps (`ui://`)** | Hosts supporting MCP Apps render inline Tasks board (`ui://homecloud/tasks-board.html`) and catalog (`ui://homecloud/catalog-board.html`) widgets; all hosts receive formatted Markdown cards/tables |
| **Safety boundaries** | Destructive or state-changing actions require `confirm=true`; secret values, full email bodies, and raw queue payloads are never exposed to Remote MCP |

## Authentication modes

1. **Interactive humans (Cursor Marketplace / OAuth PKCE):** Click **Connect** in Cursor and sign in via the HomeCloud Console (including passkeys / MFA). No local token management required.
2. **CLI-backed IDE / Terminal (`homecloud login` + `homecloud mcp env`):** Export `HC_ACCESS_TOKEN` from your active console session into Cursor or Claude Code.
3. **Autonomous agents & CI (`homecloud mcp token`):** Exchange a **user-bound** Access Key (`SigV1` via `POST /api/v1/mcp/token`) for a ~1 hour Bearer JWT. Service-account keys are rejected because MCP actions are audited per human principal.

## Tool families at a glance

- **[Tasks](tools.md#tasks-19-tools)** — Jira-style consolidated surface: search (`@user`, `&label`, `due:overdue`), schema inspection, create/update/transition, comments & attachments, labels, links, watchers, archive/restore, shares, areas, and bulk operations.
- **[Object Storage & Queues (read-only)](tools.md#object-storage-queues-4-tools)** — List buckets, browse objects, inspect queues and live depths.
- **[Platform Services & Billing](tools.md#platform-services-billing-17-tools)** — Accounts, applications, domains & DNS record upsert, functions list & invoke, diagrams list/get/create, secret metadata (never values), usage/billing summaries, mail mailboxes & subject snippets, and image registry repos.
- **[Containers on Compute](tools.md#containers-on-compute-5-tools)** — List container services, inspect tasks, read capped logs, scale desired count (`confirm=true`), and force redeploy (`confirm=true`).

## Next steps

- [Connect Cursor, Claude Code, or an agent](setup.md)
- [Browse every MCP tool and permission](tools.md)
