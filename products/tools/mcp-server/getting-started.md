---
nav:
  title: Getting Started
  position: 20
meta:
  description: Connect Claude Desktop, Claude Code, Cursor, or Codex to the Shopware MCP server using integration credentials or OAuth, MCP allowlists, and tool discovery.
---

# Getting Started

This guide shows you how to connect an AI client to a Shopware shop through the built-in MCP server. It uses integration credentials, which the client sends as HTTP headers.

:::info Sign in with OAuth instead
Since Shopware 6.7.17.0, MCP clients can also sign in with an Administration user through OAuth. Use this for custom connectors in claude.ai. See [OAuth login](./oauth.md).
:::

## Prerequisites

- Shopware 6.7.14.0 or later. On 6.7.11.0 to 6.7.13.x, first set `MCP_SERVER=1` in your `.env` file, and skip the discovery section below. See [Configuration](./configuration.md). To select toolsets in the connection URL, you need 6.7.15.0 or later.
- `symfony/mcp-bundle` installed. Check this with `composer show symfony/mcp-bundle`. If it is missing, make sure it is listed as a dependency in `composer.json` and run `composer install`.

## Step 1: Create an integration

Create a Shopware integration for the MCP client. The integration gives the client the credentials to authenticate.

```bash
bin/console integration:create "My MCP Client" --admin
```

This outputs an access key and secret:

```bash
SHOPWARE_ACCESS_KEY_ID=SWIA...
SHOPWARE_SECRET_ACCESS_KEY=...
```

:::info Restrict access
The `--admin` flag grants full Admin API access. For production use:

1. Leave out `--admin`.
2. Create a dedicated ACL role with only the required permissions.
3. Assign the role to the integration.

See [Configuration](./configuration.md#acl-and-permissions) for details.

The `--admin` flag does not bypass the MCP allowlist.
:::

## Step 2: Select capabilities for the integration

Since Shopware 6.7.16.0, a new integration may call nothing. Its client connects, but the discovery tools find no tools until you select capabilities. Before 6.7.16.0, an integration without an allowlist may call all registered tools, resources, and prompts. On those versions, you can skip this step.

1. Go to **Settings → Integrations**, open the context menu for your integration, and select **Edit MCP Allowlist**:

   <img src="../../../assets/mcp-integrations-edit-mcp-allowlist.png" alt="Edit MCP Allowlist action in the Integrations list" width="700">

2. Select the tools, resources, and prompts this integration should use, and save. On versions before 6.7.16.0, first turn off the **All** toggle of a capability type:

   <img src="../../../assets/mcp-allowlist-clean.png" alt="Capability selection modal" width="500">

When you enable a tool, Shopware automatically includes its declared dependencies. For example, enabling `shopware-entity-delete` also enables `shopware-entity-search` and `shopware-entity-schema`, because the tool needs them to work.

Users have their own allowlist. Go to **Settings → Users & Permissions** and open the user detail page. Manage the **MCP tool allowlist** card at the bottom of the page. It applies when the user authenticates with a user access key, a bearer token, or [OAuth](./oauth.md). Admin users skip the allowlist entirely.

See [Configuration](./configuration.md) for the global `allowed_tools` safety switch and the full reference of [allowlists per user or integration](./configuration.md#per-principal-allowlist).

## Step 3: Configure your AI client

### Claude Desktop and Cursor

Both clients use `"type": "streamable-http"`. Add the following config to the matching file:

| Client                   | Config file                                                       |
| ------------------------ | ----------------------------------------------------------------- |
| Claude Desktop (macOS)   | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json`                     |
| Cursor (project)         | `.cursor/mcp.json` in your project root                           |
| Cursor (user)            | `~/.cursor/mcp.json`                                              |

```json
{
    "mcpServers": {
        "shopware": {
            "type": "streamable-http",
            "url": "https://your-shop.example.com/api/_mcp",
            "headers": {
                "sw-access-key": "SWIA...",
                "sw-secret-access-key": "..."
            }
        }
    }
}
```

### Claude Code

Claude Code uses `"type": "http"`. The MCP spec calls the transport `"streamable-http"`, but Claude Code only accepts the shorter form. Create `.mcp.json` in your project root:

```json
{
    "mcpServers": {
        "shopware": {
            "type": "http",
            "url": "http://localhost:8000/api/_mcp?toolsets=entity",
            "headers": {
                "sw-access-key": "SWIA...",
                "sw-secret-access-key": "..."
            }
        }
    }
}
```

Or register it with the CLI:

```bash
claude mcp add --transport http shopware 'http://localhost:8000/api/_mcp?toolsets=entity' \
  --header "sw-access-key: SWIA..." \
  --header "sw-secret-access-key: ..."
```

Since Shopware 6.7.18.0, the endpoint also serves the stateless 2026-07-28 revision, and a client that speaks it uses it. That revision has no `shopware-toolset-enable`. Some clients only call tools advertised in `tools/list`. Such a client can reach a tool that `shopware-tool-search` finds only if the tool's toolset is in the URL.

Replace `entity` with the toolsets you need. See [Select toolsets when connecting](#select-toolsets-when-connecting) and the [list of toolsets](./tools-reference.md#toolsets). To keep the session-based discovery flow instead, set the endpoint to `legacy`. See [Protocol revisions](./configuration.md#protocol-revisions).

:::warning Keep credentials out of version control
Never commit `.mcp.json`, `.cursor/mcp.json`, or other files containing integration credentials. These files are already listed in the Shopware project template's `.gitignore`.
:::

### Codex

Codex stores MCP servers in `config.toml`, not in a JSON file. Add the server to `~/.codex/config.toml` (global) or `.codex/config.toml` in a trusted project:

```toml
[mcp_servers.shopware]
url = "https://your-shop.example.com/api/_mcp"
env_http_headers = { "sw-access-key" = "SHOPWARE_MCP_ACCESS_KEY", "sw-secret-access-key" = "SHOPWARE_MCP_SECRET_KEY" }
enabled = true
```

The `url` field tells Codex that this is an HTTP MCP server. You don't need a `type` field. The `env_http_headers` values are names of environment variables, not the credentials themselves. Export the actual values in your shell:

```bash
export SHOPWARE_MCP_ACCESS_KEY='SWIA...'
export SHOPWARE_MCP_SECRET_KEY='...'
```

:::info Why not `codex mcp add --url`?
The CLI shortcut supports bearer-token auth but not custom HTTP headers. For Shopware's `sw-access-key` / `sw-secret-access-key` auth, you must edit `config.toml` directly.
:::

## Step 4: First connection

After you add the configuration, open or restart your AI client. Look for the Shopware MCP server in the tools panel. The first connection may take a few seconds while Shopware boots its kernel and warms up caches. If the client briefly shows "No tools", wait a moment and refresh.

Check with the CLI that the server works:

```bash
bin/console debug:mcp
```

This lists every registered tool of both MCP servers. Use `bin/console debug:mcp --native` to list prompts and resources. A new AI client session first gets only the discovery tools described in the next section.

## Discover tools on demand

Shopware starts with a small set of tools, no matter how many tools an integration may call. A new connection advertises these discovery tools:

- `shopware-tool-search`: Find relevant allowed tools from a free-text query.
- `shopware-toolsets-list`: List the toolsets of allowed tools that can be enabled. Not on the stateless 2026-07-28 revision.
- `shopware-toolset-enable`: Enable one toolset for the current MCP session. Not on the stateless 2026-07-28 revision.

The discovery tools only return capabilities from the allowlist you selected in [Step 2](#step-2-select-capabilities-for-the-integration). Since Shopware 6.7.18.0, `/api/_mcp` also lists [`shopware-mcp-feedback`](./tools-reference.md#shopware-mcp-feedback) if the allowlist contains it. An agent calls it to report a problem with the MCP server.

Both endpoints serve the session-based handshake revisions. By default since Shopware 6.7.18.0, they also serve the stateless 2026-07-28 revision. The client picks one, and the discovery flow depends on it. See [Protocol revisions](./configuration.md#protocol-revisions).

On the handshake revisions, if no advertised tool matches the task:

1. Call `shopware-tool-search` with a description of the required capability.
2. If the client cannot call a returned tool definition directly, call `shopware-toolsets-list` to find its toolset.
3. Enable the toolset with `shopware-toolset-enable`.
4. Refresh `tools/list`. Clients that support `notifications/tools/list_changed` do this automatically. Other clients must refresh manually.

Enabled toolsets stay active only for the current MCP session. The `Mcp-Session-Id` header tracks them.

On the stateless 2026-07-28 revision, there is no session to enable a toolset in:

1. Call `shopware-tool-search` with a description of the required capability. Each match names its toolset.
2. Call the matched tool by name. A tool that is not advertised can still be called.
3. If the client only calls advertised tools, reconnect with the toolset of the match in the URL, for example `?toolsets=state`. See [Select toolsets when connecting](#select-toolsets-when-connecting).

The same discovery flow applies to the Admin API endpoint (`/api/_mcp`) and the [Store API endpoint](./store-api.md) (`/store-api/_mcp`).

The toolset names shipped by core are listed in the [Tools Reference](./tools-reference.md#toolsets).

### Select toolsets when connecting

Some clients read `tools/list` only once per connection and ignore `notifications/tools/list_changed`. claude.ai is one of them. In these clients, a toolset enabled during the conversation never becomes visible.

Since Shopware 6.7.15.0, you can name toolsets in the URL the client connects to. Their tools are then part of the first `tools/list`:

```text
https://your-shop.example.com/api/_mcp?toolsets=state,media
https://your-shop.example.com/api/_mcp?toolsets=all
```

- Separate toolset names with commas. `all` selects every toolset the user or integration may see.
- Unknown names are ignored. A malformed parameter never makes `tools/list` fail.
- Shopware reads the selection from every request and doesn't store it. No session is required, and nothing expires.
- The parameter only changes which tools are advertised. The MCP allowlist and the ACL role still decide what may be called. So a toolset outside the allowlist stays hidden.
- Without the parameter, the endpoint behaves as before.

The Store API endpoint accepts the same parameter, for example `/store-api/_mcp?toolsets=store-api`.

Prefer a short list of focused toolsets over `all`. Every advertised tool uses space in the agent's context window. Also, `tools/list` is paginated with 50 entries per page. A client that ignores `nextCursor` sees only the first page.

Since 6.7.17.0, the endpoints can also serve the stateless 2026-07-28 protocol revision. Since 6.7.18.0, they do so by default. On that revision, `?toolsets=` is the only way to add toolsets to `tools/list`. See [Protocol revisions](./configuration.md#protocol-revisions).

## Authentication methods

### Integration credentials (recommended)

Pass `sw-access-key` and `sw-secret-access-key` as HTTP headers. The credentials are valid as long as the integration exists. No token expires, and you don't need to refresh anything manually.

### OAuth login

Since 6.7.17.0, MCP clients can also sign in to `/api/_mcp` with OAuth. See [OAuth login](./oauth.md).

### Bearer token

Standard Admin API OAuth bearer tokens also work. Get one from the `/api/oauth/token` endpoint. Tokens expire (default: 10 minutes). So integration credentials are the better choice for persistent MCP clients. With a bearer token, the user's per-user allowlist applies. You configure it under **Settings → Users & Permissions → [user] → MCP tool allowlist**.

Shopware answers a missing, invalid, or expired token with HTTP 401 and the JSON-RPC error code `-32001`. The message includes the reason, such as `Access token is expired`, so the client can refresh the token. Before Shopware 6.7.15.0, `/api/_mcp` answered these cases with HTTP 500 and `-32000`.

## Try your first prompts

Your AI client is now connected to Shopware. Try a few prompts to check that the MCP server works correctly.

For example:

- Show all products in my store.
- Find products with stock below five units.
- Find all active products without descriptions.
- Generate SEO-friendly meta titles for your products (for example, guitars)
- Increase prices of products in a specific category by 5%. Show a preview before applying the changes.

If the AI can fetch data and answer these requests, your integration is ready to use.

## Next steps

- [Tools Reference](./tools-reference.md): explore all built-in tools and resources
- [Examples](./examples.md): try common workflows end-to-end
- [Troubleshooting](./troubleshooting.md): fix connection and permission issues
