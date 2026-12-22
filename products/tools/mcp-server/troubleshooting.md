---
nav:
  title: Troubleshooting
  position: 60
meta:
  description: Troubleshoot Shopware 6 MCP server connection, authentication, tool discovery, registration, session, allowlist, and ACL issues with targeted fixes.
---

# Troubleshooting

## Quick reference

### Connection and authentication

| Symptom                                                                             | Likely cause                                                                              | Fix                                                                                                                                                                               |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Authentication failed. Configure your MCP client...`                               | Wrong or missing credentials                                                              | Check `sw-access-key` / `sw-secret-access-key` in your client config                                                                                                              |
| HTTP 401 with JSON-RPC code `-32001`                                                | Bearer token missing, invalid, or expired                                                 | Send a bearer token if it is missing, or get a new one. The message names the reason                                                                                              |
| `ECONNREFUSED` or "fetch failed"                                                    | Server not running or wrong URL                                                           | Start Shopware and verify the URL in your client config                                                                                                                           |
| Client shows "Needs authentication" after failed connect                            | Client fell back to `/register` OAuth endpoint                                            | Verify the credentials and ensure the URL ends with `/api/_mcp`                                                                                                                   |
| HTTP 429 `MCP endpoint throttled for N seconds.`                                    | Rate limit `mcp_admin_api` or `mcp_store_api` exceeded                                    | Wait the given time, or raise the limit, see [Rate limiting](./configuration.md#rate-limiting)                                                                                    |
| HTTP 403 `Forbidden: Invalid Origin header.`                                        | Browser client on an origin the shop does not accept (6.7.17.0 and later)                 | Add the origin to `shopware.mcp.allowed_origins`, see [Allowed origins](./configuration.md#allowed-origins)                                                                       |
| HTTP 404 with `error.data.errorCode` `MCP__STORE_API_DISABLED` on `/store-api/_mcp` | The endpoint is switched off for the sales channel of the access key (6.7.18.0 and later) | Switch on "AI agent access (MCP)" in the Status card of the sales channel, or set `core.mcp.storeApiEnabled`, see [Switching the endpoint on](./store-api.md#enable-the-endpoint) |

### OAuth

| Symptom                                               | Likely cause                                                                       | Fix                                                     |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `401` with `invalid_client` instead of the login page | Client ID not registered, or cache not cleared after adding it                     | See [OAuth troubleshooting](./oauth.md#troubleshooting) |
| `400` with `FRAMEWORK__OAUTH_INVALID_REDIRECT_URI`    | Redirect URI doesn't match a registered one exactly                                | See [OAuth troubleshooting](./oauth.md#troubleshooting) |
| `400` with `FRAMEWORK__OAUTH_INSECURE_REDIRECT_URI`   | Redirect URI uses `http` on a host other than `localhost`, `127.0.0.1`, or `[::1]` | See [OAuth troubleshooting](./oauth.md#troubleshooting) |
| Token request fails with `invalid_target`             | Administration built before 6.7.17.0, or `resource` names another URL              | See [OAuth troubleshooting](./oauth.md#troubleshooting) |

### Allowlist and permissions

| Symptom                                              | Likely cause                                                                                                | Fix                                                                                                                                                  |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Tool "X" is not enabled in your MCP allowlist.`     | Tool not in the effective allowlist of the integration, the user, or both                                   | Enable it under Settings → Integrations → Edit MCP Allowlist, or on the user detail page                                                             |
| `Resource "X" is not enabled in your MCP allowlist.` | Resource not in the effective allowlist                                                                     | Enable it under Settings → Integrations → Edit MCP Allowlist, or on the user detail page                                                             |
| `Prompt "X" is not enabled in your MCP allowlist.`   | Prompt not in the effective allowlist                                                                       | Enable it under Settings → Integrations → Edit MCP Allowlist, or on the user detail page                                                             |
| `missing_privilege`, `Missing privilege: …`          | The role lacks a privilege the call needs. Since 6.7.18.0, checked before the tool runs, also for app tools | Grant the privileges listed in `details.privileges` to the role, or use `--admin`. See [ACL and permissions](./configuration.md#acl-and-permissions) |
| Admin integration but tool still blocked             | Tool is not in the integration allowlist, and an unset allowlist allows nothing since 6.7.16.0              | Admin only bypasses ACL. Select the tool in the integration allowlist                                                                                |
| Tool search returns every tool for an admin user     | Admin user login bypasses the per-user allowlist                                                            | Use a non-admin user when the per-user allowlist must apply                                                                                          |

### Discovery and toolsets

| Symptom                                            | Likely cause                                                                                                                                                                    | Fix                                                                                                      |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Only the discovery tools appear in a fresh session | Expected progressive discovery behavior                                                                                                                                         | Use `shopware-tool-search`, enable a toolset, or connect with `?toolsets=<name>`                         |
| Allowed tool missing from `tools/list`             | Its toolset is not enabled                                                                                                                                                      | Search for the tool, enable its toolset, then refresh `tools/list`                                       |
| Enabled toolset does not appear                    | Client ignored `notifications/tools/list_changed`                                                                                                                               | Refresh `tools/list` manually, or connect with `?toolsets=<name>`                                        |
| Enabled toolset never appears in claude.ai         | Client reads `tools/list` once per connection                                                                                                                                   | Add `?toolsets=<name>` to the connection URL (6.7.15.0 and later)                                        |
| No tools appear in `tools/list`                    | Discovery tools were removed by global `allowed_tools`                                                                                                                          | Add all three discovery tools to `shopware.mcp.allowed_tools`                                            |
| `shopware-tool-search` returns nothing             | Query too vague; low-scoring matches are dropped, and since 6.7.18.0 a tool must match more than half of the words of a query of up to five words, or two words of a longer one | Search with a few concrete words, such as `count orders`, or list toolsets with `shopware-toolsets-list` |
| `Invalid value for pagination parameter "cursor"`  | Cursor is stale, malformed, or from another user or integration                                                                                                                 | Restart the list from the first page without a `cursor`                                                  |
| Tool missing entirely                              | Extension inactive or capability registration missing                                                                                                                           | Check `bin/console debug:mcp`                                                                            |

### Sessions

| Symptom                                                                      | Likely cause                                                                         | Fix                                                                                                |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `Cannot enable an MCP toolset without an active MCP session.`                | Client did not send the `Mcp-Session-Id` header                                      | Complete the `initialize` handshake and send the returned session ID with every request            |
| `shopware-toolset-enable is not available on protocol revision 2026-07-28 …` | No `Mcp-Session-Id` header (6.7.17.0 and later), or client on the stateless revision | Send the session ID of `initialize` with every request, or select toolsets with `?toolsets=<name>` |
| Toolsets are forgotten between requests                                      | Session store is not shared across workers                                           | Use a Redis session store in multi-server setups                                                   |

### Tool calls and results

| Symptom                                                                                                               | Likely cause                                                                                                                  | Fix                                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `Invalid criteria: /aggregations/0/...`                                                                               | Malformed criteria, filter, or aggregation definition                                                                         | Fix the element named by the JSON pointer and retry                                                                          |
| A tool returns `shopware://tool-result/...` instead of data                                                           | Result exceeded 100 KB and was offloaded                                                                                      | Read the URI with `resources/read` within one hour, with the same credentials or `sw-context-token`, or narrow the request   |
| `Tool result "X" not found. It may have expired or been stored by another caller.`                                    | Link older than one hour, read by another caller, or removed by the cleanup task                                              | Call the tool again                                                                                                          |
| `unknown_field`, `Unknown field "x" on "<entity>". Did you mean "y"?`                                                 | The payload has a key the entity does not have (6.7.18.0 and later)                                                           | Use the field name in `details.suggestion`, or check the fields with `shopware-entity-schema`. The `pointer` names the field |
| `read_only_field`                                                                                                     | The payload sets a field that cannot be written. `details.reason` is `write_protected`, `computed`, `runtime`, or `timestamp` | Remove the field named by `pointer` from the payload                                                                         |
| `write_failed`, `<n> errors while writing: …`                                                                         | Several records or fields failed at once                                                                                      | Fix each entry of `details.violations`, which carries its own `code`, `pointer`, and `recordIndex`                           |
| `internal_error`, `The tool failed unexpectedly. The cause is in the server log, not in this message.`                | The tool threw an exception it does not handle (6.7.18.0 and later; before, a JSON-RPC `-32603` error)                        | Look for the exception in the shop log, on the `mcp` log channel                                                             |
| `app_error`, `App capability "X" failed with HTTP status N.`, `could not be reached`, or `returned an empty response` | The app endpoint or app script failed, was unreachable, or answered with an empty body (6.7.18.0 and later)                   | Check the app's logs. When the app could not be reached, the cause is in the shop log on the `mcp` log channel               |

### Upgrades

| Symptom                                                                                     | Likely cause                                                                                                                           | Fix                                                                                                                                              |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| All tool calls rejected after updating to 6.7.16.0                                          | Integration or non-admin user has no allowlist                                                                                         | Select capabilities, see [allowlist per user or integration](./configuration.md#per-principal-allowlist)                                         |
| Resources or prompts gone after updating to 6.7.16.0                                        | Allowlist stores `null` for that type                                                                                                  | Switch **All** on again for that type, or select the capabilities, and save                                                                      |
| Session rejected after updating to 6.7.15.0                                                 | Each server now has its own session store                                                                                              | Send `initialize` again to get a new session                                                                                                     |
| HTTP 404 `Session not found or has expired.` after updating to 6.7.17.0                     | Session opened before the update, or by another user or integration                                                                    | Send `initialize` again to get a new session                                                                                                     |
| Prompts and resources missing from `debug:mcp`                                              | Since 6.7.15.0, the command lists tools only                                                                                           | Run `bin/console debug:mcp --native`                                                                                                             |
| Plugin tool no longer advertised in a fresh session after updating to 6.7.16.0              | Tool declared the reserved `discovery` group and was moved to `other`                                                                  | Give the tool its own group, and connect with `?toolsets=<group>` or enable it with `shopware-toolset-enable`                                    |
| Tool not in `tools/list` after updating to 6.7.18.0, and the client does not call it        | The endpoint serves the stateless revision by default (`protocol_era: auto`). The client uses it and gets no `shopware-toolset-enable` | Connect with `?toolsets=<name>`, or set `shopware.mcp.protocol_era` to `legacy`, see [Protocol revisions](./configuration.md#protocol-revisions) |
| Calls fail with `missing_privilege` after updating to 6.7.18.0                              | Declared privileges are enforced before the tool runs                                                                                  | Grant the privileges in `details.privileges` to the role of the integration or user                                                              |
| `shopware-order-state` no longer found by `shopware-tool-search` after updating to 6.7.18.0 | The tool is deprecated                                                                                                                 | Use [`shopware-state-transition`](./tools-reference.md#shopware-state-transition) from the `state` toolset                                       |

## Connection issues

### ECONNREFUSED or "fetch failed"

Your MCP client cannot reach the Shopware server.

1. Start the Shopware server (Docker, ddev, or your usual local setup).
2. Check that the URL in your MCP client config matches how you open the shop (host and port).
3. For local development, open the same URL in a browser first. Retry the MCP client once the shop loads there.

### Client shows "Needs authentication" or falls back to `/register`

Some MCP clients (for example, Cursor) switch to the OAuth 2.0 dynamic client registration flow when the first connection fails. They send a POST to `{server-origin}/register` and expect a JSON error response. Shopware answers with a structured error. The client can then show "Needs authentication" instead of an unclear connection failure.

If you see this state, the cause is in your credentials or URL, not in the fallback itself:

1. Confirm your `sw-access-key` starts with `SWIA` (integration access key, not a user or sales channel key).
2. Confirm your `sw-secret-access-key` matches the secret shown when the integration was created.
3. Confirm the URL in your client config ends with `/api/_mcp` (not `/api/_action/mcp/tools` or the shop root).

Since Shopware 6.7.17.0, clients can sign in with OAuth instead of integration credentials. See [OAuth login](./oauth.md).

## Client-specific issues

### Claude Code: "Does not adhere to MCP server configuration schema"

Claude Code needs `"type": "http"` in `.mcp.json`. The MCP spec names the transport `"streamable-http"`, and other clients accept that. Claude Code only accepts the shorter `"http"`. Change your config:

```json
{
    "mcpServers": {
        "shopware": {
            "type": "http",
            "url": "http://localhost:8000/api/_mcp",
            "headers": {
                "sw-access-key": "SWIA...",
                "sw-secret-access-key": "..."
            }
        }
    }
}
```

## Tool registration issues

### Tool missing from `bin/console debug:mcp`

If a tool is missing from the `debug:mcp` output, it is also missing from the live endpoint.

**For plugin tools:**

- Confirm the plugin is installed and activated: `bin/console plugin:list`
- Confirm the service is tagged with `shopware.mcp.tool` in `services.php`
- Confirm `#[McpTool]` is on the **class**, not on `__invoke()`
- Run `bin/console cache:clear` after changes

**For core/bundle tools:**

- Confirm the service has the correct DI tag (`shopware.mcp.tool`, or `shopware.store_api_mcp.tool` for the Store API)
- Check the warning below the `debug:mcp` tool list. It names capabilities that have an MCP attribute but that no server exposes. `bin/console debug:mcp --native` shows the same for prompts and resources.
- On 6.7.14.x and earlier, confirm the directory is listed in `scan_dirs` in `config/packages/mcp.php`. Since 6.7.15.0, Shopware registers capabilities from their tag, and `scan_dirs` no longer exists.

## Authentication issues

### HTTP 401 with JSON-RPC code `-32001`

Since Shopware 6.7.15.0, `/api/_mcp` answers a missing, invalid, or expired bearer token with HTTP 401 and the JSON-RPC error code `-32001`. The message gives the OAuth reason, for example `Missing "Authorization" header` or `Access token is expired`. Clients that support token refresh then request a new token.

Before 6.7.15.0, the same cases returned HTTP 500 with the code `-32000`. Clients treated that as a server outage. `/store-api/_mcp` already answered with 401.

## Security layers

Every request to the MCP endpoint goes through three independent security layers. A capability only runs when the request passes all three:

```mermaid
flowchart LR
 A[Request] --> B{Authentication}
 B -- fail --> E1["Authentication failed"]
 B -- pass --> C{MCP Allowlist}
 C -- fail --> E2["Not in allowlist"]
 C -- pass --> D{ACL}
 D -- fail --> E3["Missing privilege"]
 D -- pass --> F([Capability executes])
```

**Authentication (Layer 1):** Send the `sw-access-key` and `sw-secret-access-key` headers. Get the credentials from Settings → Integrations.

**MCP Allowlist (Layer 2):** Each user and each integration has its own allowlist:

- Integrations: **Settings → Integrations → Edit MCP Allowlist**
- Users: **Settings → Users & Permissions → [user] → MCP tool allowlist**

For each capability type, an array lists the capabilities the caller can reach. An empty array `[]` means none. Since Shopware 6.7.16.0, an unset allowlist or a `null` type also means none. Before 6.7.16.0, it meant all of them.

The three server-owned discovery tools stay available. They can't expose or enable tools that the effective allowlist denies. The `admin` flag on an integration does **not** bypass the allowlist. It only bypasses layer 3 (ACL).

A rejected call is a JSON-RPC error with code `-32001` and HTTP status 200. The same code with HTTP 401 means an authentication problem instead.

Which allowlist applies depends on how the caller authenticates:

- Integration credentials use the integration allowlist.
- User access keys and user bearer tokens use the per-user allowlist.
- Admin user accounts (`admin = true`) bypass the allowlist entirely.
- When an app sends `sw-app-user-id` together with integration credentials (for example, Copilot), Shopware applies the **intersection** of the integration and user allowlists.

Bearer tokens from the Administration login (`client_id = administration`) belong to the logged-in user. They use that user's allowlist, and an admin user bypasses it. So test allowlist behavior with integration credentials or a non-admin user. Never use a token copied from an admin user's Administration session.

The Store API endpoint has no allowlist layer at all. See [Store API MCP](./store-api.md).

**ACL (Layer 3):** A capability in the allowlist still needs the required entity-level permissions in the ACL role of the integration or user. Since Shopware 6.7.18.0, `/api/_mcp` checks the privileges a tool declares before the tool runs. This covers core, plugin, bundle, and app tools. A denied call is a tool error with the code `missing_privilege`, and `details.privileges` lists the missing privileges. See [ACL and permissions](./configuration.md#acl-and-permissions).
