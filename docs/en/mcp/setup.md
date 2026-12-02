# Setup & authentication

Connect your IDE or agent to HomeCloud Remote MCP at **`https://mcp.holab.abrdns.com/mcp/`** (`https://mcp.{apex}/mcp/`).

## Option 1: Cursor plugin / OAuth PKCE (recommended)

The Cursor plugin uses OAuth 2.0 Authorization Code + PKCE (`CLIENT_ID=homecloud-mcp-public`, Protected Resource Metadata at `https://mcp.{apex}/.well-known/oauth-protected-resource`). You do not need to manage or rotate tokens manually.

1. Install the **HomeCloud** plugin from the Cursor Marketplace, or open the one-click Cursor deeplink:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=homecloud&config=eyJ1cmwiOiJodHRwczovL21jcC5ob2xhYi5hYnJkbnMuY29tL21jcC8iLCJhdXRoIjp7IkNMSUVOVF9JRCI6ImhvbWVjbG91ZC1tY3AtcHVibGljIn19
```

2. When Cursor prompts, click **Connect** and sign in on the HomeCloud Console (supports password, TOTP, and passkeys).
3. All authorized MCP tools and inline MCP Apps cards appear immediately.

Plugin source: [HomeCloudLab/homecloud-cursor-plugin](https://github.com/HomeCloudLab/homecloud-cursor-plugin).

## Option 2: Console JWT via CLI (`homecloud mcp env`)

Use this for Claude Code or manual `~/.cursor/mcp.json` configuration.

1. Sign in with your Console session:

```bash
homecloud login            # or: homecloud login --browser
```

2. Export `HC_ACCESS_TOKEN` (**never commit this value**):

=== "bash / zsh"

    ```bash
    # Current shell only
    eval "$(homecloud mcp env)"

    # Or persist to ~/.config/homecloud/mcp.env
    homecloud mcp env --persist
    ```

=== "PowerShell"

    ```powershell
    # Current process + persist into Windows User environment for Cursor
    Invoke-Expression (homecloud mcp env --shell powershell --persist)
    ```

To print only the raw JWT string: `homecloud mcp print-token`.

3. Configure your MCP client:

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "homecloud": {
      "url": "https://mcp.holab.abrdns.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:HC_ACCESS_TOKEN}"
      }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http --scope user homecloud https://mcp.holab.abrdns.com/mcp/ \
  --header "Authorization: Bearer $HC_ACCESS_TOKEN"
```

!!! tip "IDE restart required after persisting env vars"
    Cursor reads user environment variables when the desktop application starts. After `--persist`, **fully restart Cursor** so `${env:HC_ACCESS_TOKEN}` picks up the new token.

## Option 3: Agents & headless automation (`homecloud mcp token`)

Autonomous agents and CI runners that cannot complete interactive `homecloud login` can exchange a **user-bound Access Key** (`SigV1`) for a short-lived (~1 hour) MCP Bearer JWT via `POST /api/v1/mcp/token`:

```bash
# Requires `homecloud configure` with a user-bound Access Key
homecloud mcp token --shell bash
# Or PowerShell / raw JWT:
homecloud mcp token --shell powershell
homecloud mcp token
```

!!! warning "User-bound Access Keys only"
    Service-account and assumed-role keys are **rejected** by `/api/v1/mcp/token`. Every MCP call is audited against a specific user principal and enforces their IAM policies.

## Security & token lifecycle

- **Token revocation:** MCP validates the JWT through the same Identity chain as the web console (`session_version`, user active flag, device revocation). Revoking a device (`homecloud me devices revoke …`) invalidates active MCP tokens immediately.
- **Account context:** Tools operate on the active account encoded in the token / session. Switch accounts in the CLI (`homecloud accounts switch`) or re-connect via OAuth to change context.
- **Host / origin protection:** Remote MCP enforces strict DNS-rebinding protection against `mcp.{apex}` and `console.{apex}` — connect over `https://mcp.{apex}/mcp/`.
