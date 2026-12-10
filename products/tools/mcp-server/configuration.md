---
nav:
  title: Configuration
  position: 30
meta:
  description: Shopware 6 MCP server configuration covers tool allowlists, ACL permissions, pagination, Redis session stores, rate limiting, and version-specific changes.
---

# Configuration

:::info Version requirements
This page describes Shopware 6.7.18.0. The MCP server is always enabled since Shopware 6.7.14.0 and stays experimental until Shopware 6.8.0. On Shopware 6.7.11.0 to Shopware 6.7.13.x, enable it with `MCP_SERVER=1` in your `.env` file. Those versions have no progressive tool discovery. Since Shopware 6.7.14.0, the flag has no effect.

For changes between versions, see [Upgrading to Shopware 6.7.18.0](#upgrading-to-shopware-6-7-18-0), [Upgrading to Shopware 6.7.17.0](#upgrading-to-shopware-6-7-17-0), [Upgrading to Shopware 6.7.16.0](#upgrading-to-shopware-6-7-16-0), and [Upgrading to Shopware 6.7.15.0](#upgrading-to-shopware-6-7-15-0).
:::

## Shopware MCP configuration

Shopware-specific MCP settings live under the `shopware.mcp` key in `config/packages/shopware.yaml` or any config file loaded in your application:

```yaml
shopware:
    mcp:
        allowed_tools: []            # Empty = all tools allowed. List tool names to restrict globally.
        allowed_origins: []          # Additional browser origins accepted by both endpoints (Shopware 6.7.17.0 and later).
        protocol_era:                # Protocol revisions each endpoint serves (Shopware 6.7.17.0 and later).
            admin: auto
            store_api: auto
        app_tool_timeout: 10         # Timeout in seconds for app webhook tool calls.
        feedback_tool_enabled: true  # Offer shopware-mcp-feedback on /api/_mcp (Shopware 6.7.18.0 and later).
        tool_result_cache_ttl: 86400 # Seconds a stored oversized tool result is kept (Shopware 6.7.16.0 and later).
```

These keys are the complete `shopware.mcp` configuration:

| Key                      | Type               | Default | Description                                                                                                                                          |
| ------------------------ | ------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `allowed_tools`          | list of strings    | `[]`    | Installation-wide tool allowlist applied at compile time. Empty = all.                                                                               |
| `allowed_origins`        | list of strings    | `[]`    | Browser origins accepted on top of the shop's own, see [Allowed origins](#allowed-origins). Since Shopware 6.7.17.0.                                 |
| `protocol_era.admin`     | `legacy` or `auto` | `auto`  | Protocol revisions of `/api/_mcp`, see [Protocol revisions](#protocol-revisions). Since Shopware 6.7.17.0. The default was `legacy` before 6.7.18.0. |
| `protocol_era.store_api` | `legacy` or `auto` | `auto`  | Protocol revisions of `/store-api/_mcp`. Since Shopware 6.7.17.0. The default was `legacy` before 6.7.18.0.                                          |
| `app_tool_timeout`       | integer            | `10`    | Timeout in seconds for app webhook tool calls. Minimum `1`.                                                                                          |
| `feedback_tool_enabled`  | boolean            | `true`  | Whether `/api/_mcp` offers `shopware-mcp-feedback`, see [Feedback tool](#feedback-tool). `false` removes the tool. Since Shopware 6.7.18.0.          |
| `tool_result_cache_ttl`  | integer            | `86400` | Seconds a stored tool result larger than 100 KB is kept. Minimum `60`. Since Shopware 6.7.16.0.                                                      |

The hourly `mcp_tool_result_cache.cleanup` scheduled task removes stored tool results older than `tool_result_cache_ttl`, so a result can stay up to an hour longer. Stored results can contain customer and order data. Lower the value to keep them shorter, but not below `3600`, because a link to a stored result is valid for one hour. The cleanup only runs where [scheduled tasks](../../../guides/hosting/infrastructure/scheduled-task.md) are consumed. See [Large tool results](./tools-reference.md#large-tool-results).

The servers, their instructions, and their session stores are configured on the `symfony/mcp-bundle` extension, not under `shopware.mcp`. The list page size is the `shopware.mcp.pagination_limit` container parameter, see [Capability list pagination](#capability-list-pagination).

### Global tool allowlist

`allowed_tools` is an installation-wide safety switch. It restricts which tools are available across **all** integrations at compile time:

```yaml
shopware:
    mcp:
        allowed_tools:
            - shopware-tool-search
            - shopware-toolsets-list
            - shopware-toolset-enable
            - shopware-entity-schema
            - shopware-entity-search
            - shopware-system-config-read
```

An empty list (the default) means no compile-time restriction; all registered tools are available. When the list is not empty, add the three discovery tools and every domain tool that should remain available globally. Since Shopware 6.7.18.0, add `shopware-mcp-feedback` as well if agents should be able to report problems, see [Feedback tool](#feedback-tool). The domain tools in the example are only an illustrative subset; you do not need to list every registered tool unless you want all of them available.

Removing the discovery tools at compile time prevents clients from finding and enabling the remaining tools. The per-integration and per-user allowlists in the Administration are the primary controls for day-to-day access management.

### Allowlist per user or integration {#per-principal-allowlist}

Each user and each integration has its own MCP allowlist. Which one applies depends on how the client authenticates:

| Auth mode                                | Allowlist source                                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| Integration access key (`SWIA...`)       | Per-integration allowlist under **Settings → Integrations → Edit MCP Allowlist**          |
| User access key (`SWUA...`)              | Per-user allowlist under **Settings → Users & Permissions → [user] → MCP tool allowlist** |
| Bearer JWT, password / refresh grant     | Per-user allowlist of the authenticated user                                              |
| Bearer JWT, authorization code (PKCE)    | Per-user allowlist of the user who approved the request                                   |
| Bearer JWT, client_credentials           | Per-integration allowlist                                                                 |
| Integration + `sw-app-user-id` (Copilot) | Intersection of the integration allowlist and the user allowlist                          |

The allowlist is stored per capability type (`tools`, `resources`, `prompts`). A JSON array restricts access to the listed names, and an empty array `[]` denies access to that capability type. What an unset value means depends on the Shopware version:

| Stored value                                          | Shopware 6.7.16.0 and later   | Before Shopware 6.7.16.0         |
| ----------------------------------------------------- | ----------------------------- | -------------------------------- |
| Column unset (`NULL`)                                 | Nothing allowed               | Everything allowed               |
| Type key missing or `null`, such as `"prompts": null` | Nothing allowed for that type | Everything allowed for that type |
| Array of names                                        | Only those names              | Only those names                 |
| `[]`                                                  | Nothing allowed               | Nothing allowed                  |

Starting with Shopware 6.7.16.0, there is no stored value that means "everything" for an integration or a non-admin user. A user or integration that Shopware cannot resolve, such as an unknown access key or an inactive user, is blocked as well. In the Administration, the **All** switch of an integration or non-admin user saves the list of capabilities that exist at that moment. Capabilities that a plugin or app adds later must be selected explicitly. For an admin user, the switch stores no list (`null`). This only matters if the user later loses admin rights, because they then have no MCP access until capabilities are selected. Values Shopware cannot read as a list of names, such as invalid JSON or an object instead of an array, also count as nothing selected.

The three server-owned discovery tools are the exception for tool allowlists. They remain available so that clients can use the discovery flow, but their search results and toolsets contain only tools permitted by the effective allowlist. A user or integration without any selection therefore sees the three discovery tools, and they return nothing. Since Shopware 6.7.18.0, `shopware-mcp-feedback` is in the same `discovery` group, but it is not an exception: it is only listed and callable when the effective allowlist contains it.

Admin user accounts (`admin = true`) always bypass the allowlist regardless of auth mode. This applies to user accounts, not to integrations created with `--admin` (which bypasses ACL but still respects the per-integration allowlist).

:::warning MCP access after the update to Shopware 6.7.16.0
Existing integrations and non-admin users without an allowlist lose MCP access after the update. They still authenticate, but `tools/list` returns only the discovery tools, and calling a domain tool fails with `Tool "<name>" is not enabled in your MCP allowlist.` Before updating, write down which capabilities each integration uses. `bin/console debug:mcp` lists the exact tool names, and `bin/console debug:mcp --native` also lists prompt names and resource URIs. Afterwards, select them under **Settings → Integrations → Edit MCP Allowlist** or on the user detail page, or send them to the API:

```text
POST /api/_action/integration/{integrationId}/mcp-allowlist
POST /api/_action/user/{userId}/mcp-allowlist
```

```json
{
    "allowlist": {
        "tools": ["shopware-entity-search", "shopware-entity-schema"],
        "resources": ["shopware://entities"],
        "prompts": []
    }
}
```

An allowlist stored as `{"tools": [...], "resources": null, "prompts": null}` keeps its tools and loses all resources and prompts. If you used the per-type **All** switch before, open the allowlist, switch **All** on again for each affected type, and save. Saving without a change writes the `null` values back. The switch now stores the explicit list of capabilities.

Both routes now also require the matching entity privilege, `user:update` or `integration:update`, and answer `403` without it. In the role settings, the **Edit** permission of **Settings → Users & permissions** grants both privileges for users. For integrations, the **Edit MCP allowlist** permission under **Additional permissions → Integrations** is not enough on its own. The role also needs the **Edit** permission of **Settings → Integrations**, which grants `integration:update`. Extend custom roles that only have **Edit MCP allowlist**.
:::

The routes answer `204` on success, `404` for an unknown ID, and `400` when `allowlist` is missing, has keys other than `tools`, `resources`, and `prompts`, or a type is not a list of strings. `"allowlist": null` clears the allowlist, which for an integration or a non-admin user means nothing is allowed. There is no `GET` route. Read the `mcpAllowlist` field of the integration or user entity instead.

Resources are listed by URI, such as `shopware://currencies`, not by name. Stored tool results under `shopware://tool-result/` are always readable by the caller that created them.

Since Shopware 6.7.18.0, a resource entry can also be a resource template, such as `shopware://openapi/admin/entity/{entity}`:

- A template entry allows every concrete URI of the template, for example `shopware://openapi/admin/entity/product`. The placeholder name does not matter.
- A placeholder such as `{entity}` matches exactly one non-empty path segment. It never matches across a `/`.
- An entry is a template only if it contains a placeholder. A prefix such as `shopware://openapi/admin/entity/` allows nothing beyond that exact URI.
- A concrete URI, such as `shopware://openapi/admin/entity/category`, allows only that URI.

`resources/templates/list` and the completion of template arguments follow the allowlist as well. A template is listed when the allowlist contains the template itself or one of its concrete URIs. The `shopware://tool-result/{id}` template is always listed. The completion of `{entity}` in `shopware://openapi/admin/entity/{entity}` only offers entities whose URI the allowlist allows and that the caller may read.

### Delegated user calls (`sw-app-user-id`)

Apps that act on behalf of a logged-in user (for example, a Copilot sidebar embedded in the Admin UI) can pass the `sw-app-user-id` header alongside integration credentials:

```text
sw-access-key: SWIA...
sw-secret-access-key: ...
sw-app-user-id: <user-uuid>
```

The value must be the Shopware user ID (a UUID in hex format, e.g., `01932f3a...`). Apps embedded in the Admin UI can read it from:

- The current session in JavaScript: `Shopware.Store.get('session').currentUser.id`
- The Admin API: `GET /api/_info/me` — the `data.id` field in the response

If the header is absent or invalid (i.e., not a valid UUID), Shopware ignores it and applies only the integration allowlist.

When this header is present, and a valid user UUID is provided, Shopware applies the **intersection** of the integration allowlist and the user allowlist. A tool is only available if both the integration and the user have it enabled:

| Integration allowlist | User allowlist           | Effective allowlist                                     |
| --------------------- | ------------------------ | ------------------------------------------------------- |
| `[tool-a, tool-b]`    | admin user               | `[tool-a, tool-b]`                                      |
| `[tool-a, tool-b]`    | `[tool-b, tool-c]`       | `[tool-b]`                                              |
| `[tool-a]`            | `[]`                     | `[]` (nothing)                                          |
| `[tool-a, tool-b]`    | unset                    | `[]` since Shopware 6.7.16.0, `[tool-a, tool-b]` before |
| unset                 | `[tool-b]`               | `[]` since Shopware 6.7.16.0, `[tool-b]` before         |
| `[tool-a, tool-b]`    | unknown or inactive user | `[]` since Shopware 6.7.16.0, `[tool-a, tool-b]` before |

Admin users bypass the user side of the intersection, so the integration allowlist alone applies. Integrations never bypass the allowlist. Starting with Shopware 6.7.16.0, an app that forwards `sw-app-user-id` therefore needs an explicit integration allowlist, and every non-admin user needs their own selection.

This pattern lets the app owner control which tools the integration may ever call, while users control which of those tools they personally allow the app to use on their behalf. Neither side can grant more than what the other has permitted.

### Allowed origins

Since Shopware 6.7.17.0, both MCP endpoints check the `Origin` header of browser clients. The origin must match exactly, including scheme and port. Shopware accepts:

- The origin of `APP_URL` and of every sales channel domain, whichever of these hosts the request goes to. For example, a page on a sales channel domain may call `/api/_mcp` on the host of `APP_URL`.
- The same origin as the request. The `Origin` header matches the scheme, host, and port the request was sent to, for example a page on `http://shop.example.com:8000` calling `http://shop.example.com:8000/api/_mcp`. This also covers a scheme or port that differs from `APP_URL`. The host itself still has to be the host of `APP_URL`, of a sales channel domain, or `localhost`, `127.0.0.1`, or `[::1]`. Otherwise, the request fails with HTTP 403 `Forbidden: Invalid Host header.`
- A loopback origin, such as the MCP Inspector on `http://localhost:6274`, but only when the request itself goes to a loopback host such as `localhost`, `*.localhost`, or `127.0.0.1`.
- The origins in `allowed_origins`.

Clients that send no `Origin` header, such as CLI clients and desktop apps, are not affected. A rejected origin gets HTTP 403 `Forbidden: Invalid Origin header.` and is logged as a warning in the `mcp` channel.

An entry in `allowed_origins` is an exact origin, such as `https://chat.example.com`, or an origin with `:*` for any port:

```yaml
shopware:
    mcp:
        allowed_origins:
            - 'https://chat.example.com'
            - 'http://localhost:*'
```

The list can also come from an environment variable, for example `allowed_origins: '%env(csv:MCP_ALLOWED_ORIGINS)%'`.

:::warning
The entry `*` accepts every origin. It turns the origin check off for all browser origins, so every website open in a user's browser passes it on both MCP endpoints. Requests still need valid credentials. Only use `*` for local development.
:::

### Feedback tool

Since Shopware 6.7.18.0, `/api/_mcp` offers `shopware-mcp-feedback`. An agent calls it when it is stuck, for example after an error it could not resolve, or when no tool fits the task. The tool sends nothing. It removes IDs, email addresses, URLs, hosts, IP addresses, and long numbers from the report and returns the report with a prefilled link to a new issue in [shopware/shopware-mcp-feedback](https://github.com/shopware/shopware-mcp-feedback). The user reviews the report and submits it with their own GitHub account. See [shopware-mcp-feedback](./tools-reference.md#shopware-mcp-feedback).

The tool is in the `discovery` group, so it is part of the first `tools/list`. Unlike the three discovery tools, it follows the allowlist: select it for every integration or user that should use it. It needs no ACL privilege. `/store-api/_mcp` has no feedback tool.

To remove the tool, turn it off:

```yaml
shopware:
    mcp:
        feedback_tool_enabled: false
```

The tool is then in no list, search result, or toolset.

## MCP bundle configuration

Shopware ships the configuration of the underlying `symfony/mcp-bundle`, and Symfony loads it automatically. You do not need to create or modify it for standard setups.

Shopware has served both MCP endpoints since Shopware 6.7.11.0. Since Shopware 6.7.15.0, the configuration declares them as two servers under the bundle's `servers` key. Before that, Shopware registered the Store API server with its own services outside the bundle configuration. The following table lists the two servers:

| Server      | Endpoint          | Exposes                                                                  |
| ----------- | ----------------- | ------------------------------------------------------------------------ |
| `admin`     | `/api/_mcp`       | Core, Storefront, plugin, bundle, and app capabilities for the Admin API |
| `store_api` | `/store-api/_mcp` | Capabilities tagged with `shopware.store_api_mcp.*`                      |

For both servers, the bundle's HTTP and stdio transports are switched off (`transports.http: false`), because Shopware's own controllers serve the endpoints.

The configuration also sets the server `instructions` that clients receive during `initialize`. They tell the agent that the advertised tool list is not the full catalogue and that it should call `shopware-tool-search` before concluding that an action is unsupported.

You can add settings for a server in your own `config/packages/mcp.yaml`. Symfony merges them with the values shipped by Shopware. Use this for the [session store](#session-store). Do not change `transports` or `registry`, because Shopware relies on them to apply authentication and to assign capabilities.

## Protocol revisions

Both endpoints serve the session-based handshake revisions up to 2025-11-25. Since Shopware 6.7.17.0, they can also serve the stateless 2026-07-28 revision from the same URL, and since Shopware 6.7.18.0 they do so by default. The setting has two values per endpoint:

- `auto`, the default since Shopware 6.7.18.0, serves the handshake revisions and the stateless revision, and the client picks. Clients that use the handshake keep working without changes.
- `legacy`, the default before Shopware 6.7.18.0, serves the handshake revisions only.

A client that speaks both revisions gets the stateless one. On that revision, a tool that is not advertised can still be called by name, but a client that only calls advertised tools cannot reach it. For such a client, select the toolsets in the connection URL, for example `/api/_mcp?toolsets=entity,system-config`, or `?toolsets=all` for the whole allowed catalogue. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

To keep an endpoint on the handshake revisions only, set it to `legacy` in `config/packages/shopware.yaml`:

```yaml
shopware:
    mcp:
        protocol_era:
            admin: legacy
            store_api: legacy
```

`bin/console debug:mcp` shows the protocol era of each endpoint.

Keep `auto` when your MCP clients support 2026-07-28. They then work without an MCP session, choose toolsets in the endpoint URL, and get list changes on `/api/_mcp` through `subscriptions/listen`. Set `legacy` when your clients rely on `shopware-toolset-enable` during a conversation and you can't add `?toolsets=` to their URL, or when your PHP-FPM pool can't spare a worker for each listening client, see the warning below.

The stateless revision has no MCP session:

- Clients choose toolsets in the endpoint URL, for example `/api/_mcp?toolsets=state,media`. `shopware-toolsets-list` and `shopware-toolset-enable` are not listed in `tools/list`. Called directly, they answer with an error that points to `?toolsets=`. Each `shopware-tool-search` match names its toolset, and a found tool can be called by name without being advertised.
- On `/api/_mcp`, list changes reach clients through `subscriptions/listen` within about a second. They are raised by the same events as the [list change notifications](#list-change-notifications-on-several-servers) of the handshake sessions. The stream reads the list versions from the database, so changes made on the CLI, in queue workers, or on another host arrive as well. Each host reads them at most once a second through a `cache.app` entry.
- `/store-api/_mcp` announces no list changes on this revision. It answers `subscriptions/listen` with the JSON-RPC error `-32601`.
- Answers carry cache hints (`ttlMs` and `cacheScope`). Every hint is `private`, because the allowlist and `?toolsets=` make the answers differ per caller. `server/discover`, `tools/list`, `prompts/list`, `resources/list`, and `resources/templates/list` stay fresh for 60 seconds, so an allowlist change reaches a client within a minute even if it does not listen. `shopware://state-machines` stays fresh for one hour, and the other core reference resources for 60 seconds. Everything else, including stored tool results and app resources, is not cached. Answers on the handshake revisions carry no hints.

:::warning PHP workers
Each open `subscriptions/listen` stream holds one PHP-FPM worker for up to 25 seconds. Then the server ends it and the client reconnects. A client that keeps listening therefore occupies one worker almost all the time. Account for it in `pm.max_children`, and keep `max_execution_time` and the timeouts of proxies in front of PHP above 25 seconds.
:::

## Capability list pagination

The `tools/list`, `resources/list`, and `prompts/list` methods use MCP cursor pagination. When a response contains `nextCursor`, pass that value unchanged as `cursor` in the next request. Continue until `nextCursor` is absent.

The default page size is 50 entries. Since Shopware 6.7.15.0, it is the `shopware.mcp.pagination_limit` container parameter, which applies to both servers. To change it, override the parameter:

```yaml
# config/services.yaml
parameters:
    shopware.mcp.pagination_limit: 100
```

On Shopware 6.7.14.x, the page size is the MCP bundle's `pagination_limit` option instead. Configure it with `mcp.pagination_limit` in `config/packages/mcp.yaml`. The bundle removed that option in 0.13.

Since Shopware 6.7.18.0, `tools/list` returns the tools sorted by name, byte-wise, on every protocol revision and on both endpoints. Before, the order followed the registration order, which depended on the plugin load order and on the installed apps. Look tools up by name and don't rely on their position, for example on `shopware-tool-search` being first. `prompts/list` and `resources/list` keep their order.

Treat cursors as opaque values. Shopware applies the effective allowlist and the sorting before pagination, so each page contains only capabilities the current user or integration may access, and a cursor is only meaningful for the user or integration that received it. An unknown, malformed, or out-of-range cursor is answered with the JSON-RPC error `-32602` and the message `Invalid value for pagination parameter "cursor"`.

In practice `tools/list` rarely paginates: it only contains the discovery tools plus the tools of the toolsets enabled for the current session or requested with [`?toolsets`](./getting-started.md#select-toolsets-when-connecting). A client that connects with `?toolsets=all` and ignores `nextCursor` sees only the first page. Since Shopware 6.7.18.0, `resources/templates/list` follows the resource allowlist, see [Allowlist per user or integration](#per-principal-allowlist). Before, it was not filtered.

## Session store

MCP sessions track an ongoing conversation across multiple requests. The client performs an `initialize` handshake first, then sends subsequent `tools/call` requests referencing that session ID. Session data and enabled toolsets must survive between requests.

Each MCP server has its own session store. Session IDs are not namespaced per server, so a shared store would make a session created on `/api/_mcp` valid on `/store-api/_mcp`. The bundle refuses to build the container when two servers share the same storage location.

Shopware defaults to a file-based session store per server, which writes to `%kernel.cache_dir%/mcp-sessions/<server>`, for example `mcp-sessions/admin` and `mcp-sessions/store_api`. Before Shopware 6.7.15.0, both endpoints wrote to `%kernel.cache_dir%/mcp-sessions/`. Sessions that existed before the update are not carried over, on either endpoint, so every MCP client initializes once more.

Enabled toolsets are stored separately, in the `mcp_toolset_session` database table, keyed on the `Mcp-Session-Id` header only, not per user and not per integration. Rows are deleted when the client ends the session with `DELETE /api/_mcp` or `DELETE /store-api/_mcp`. Sessions that are abandoned without a `DELETE` are cleaned up by the daily `mcp_toolset_session.cleanup` scheduled task, which checks the session stores of both servers. The scheduler must run in production.

Since Shopware 6.7.17.0, a session on `/api/_mcp` belongs to the user or integration that sent `initialize`. For an integration that forwards `sw-app-user-id`, the session also belongs to that user. A request with the `Mcp-Session-Id` of a session that belongs to another user or integration gets the same HTTP 404 `Session not found or has expired.` as an unknown session. The session stays valid when the client gets a new access token for the same user or integration. Sessions opened before the update have no owner and are answered with 404 once. MCP clients start a new session on 404. `/store-api/_mcp` sessions are not bound.

The `session` options of each server select the store:

| `store`                            | Multi-worker            | Multi-server            | Backend                                                                        |
| ---------------------------------- | ----------------------- | ----------------------- | ------------------------------------------------------------------------------ |
| `file` (default)                   | No                      | No                      | `session.directory`, default `%kernel.cache_dir%/mcp-sessions/<server>`        |
| `memory`                           | No                      | No                      | Per-process RAM                                                                |
| `cache`                            | Yes, with a shared pool | Yes, with a shared pool | The PSR-16 service in `session.cache_pool`. The default pool wraps `cache.app` |
| `framework` (unusable in Shopware) | Yes                     | Yes                     | Requires active PHP session, not available because the Admin API is stateless  |

The `cache` store is only as shared as its pool. Point `cache_pool` at a Redis-backed pool for production. The `cache` and `framework` stores prefix keys with `mcp-<server>-` by default, so both servers can use the same pool. Every store expires sessions after `session.ttl` seconds (default `3600`).

### Production: Redis session store

The file store works on a single machine. In a multi-server or Kubernetes environment, `initialize` and subsequent tool calls may land on different workers that do not share a local filesystem. Switch both servers to a Redis-backed cache store:

**`config/packages/mcp.yaml`:**

```yaml
mcp:
    servers:
        admin:
            session:
                store: cache
                cache_pool: mcp.session.cache_psr16
        store_api:
            session:
                store: cache
                cache_pool: mcp.session.cache_psr16
```

**`config/services.yaml`:**

```yaml
services:
    mcp.session.cache_psr16:
        class: Symfony\Component\Cache\Psr16Cache
        arguments: ['@cache.mcp_sessions']
```

**`config/packages/framework.yaml`:**

```yaml
framework:
    cache:
        pools:
            cache.mcp_sessions:
                adapter: cache.adapter.redis_tag_aware
                provider: 'redis://your-redis-host:6379'
                default_lifetime: 3600
```

If you already have a Redis/Valkey connection configured for Shopware, set `provider` to the same DSN to avoid opening a second connection.

A configuration that is not picked up leaves the file store in place, and the endpoints keep working. To confirm the switch, inspect the store of each server:

```bash
bin/console debug:container mcp.server.admin.session.store --show-arguments
bin/console debug:container mcp.server.store_api.session.store --show-arguments
```

Both must report the class `Mcp\Server\Session\Psr16SessionStore`, with the prefixes `mcp-admin-` and `mcp-store_api-`. Switching the store discards the sessions that exist at that moment, so connected clients initialize again.

#### List change notifications on several servers

When an app with MCP capabilities is installed, updated, activated, deactivated, or deleted, Shopware sends `notifications/tools/list_changed`, or the prompt or resource variant, to the sessions on `/api/_mcp`. Since Shopware 6.7.17.0, an edit of the MCP allowlist of an integration or a user, through any API, and a change of a user's `admin` flag send them as well.

Starting with Shopware 6.7.16.0, an app change increments a version per capability list in the `mcp_list_version` database table. On every request, Shopware compares these versions with the ones stored in the session and queues the notification for the lists that changed. This works on any number of servers without further configuration, as long as the session store is shared. Clients on the stateless 2026-07-28 revision read the same versions, see [Protocol revisions](#protocol-revisions).

On Shopware 6.7.14.x and Shopware 6.7.15.x, Shopware kept a registry of active sessions in `cache.system`, which is local to each server. Only sessions on the server that processed the app change were notified, unless `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache` pointed at a shared pool and a shared [lock store](../../../guides/hosting/performance/lock-store.md) was configured. Remove those overrides when you update to Shopware 6.7.16.0. The services no longer exist, and MCP notifications no longer need a shared lock.

On Shopware 6.7.14.x, the bundle has no per-server session options. There, override the `mcp.session.store` service with a `Mcp\Server\Session\Psr16SessionStore` that receives `@mcp.session.cache_psr16` and a TTL. Remove that override when you update to Shopware 6.7.15.0, because Shopware no longer uses the `mcp.session.store` service.

## ACL and permissions

All MCP tool operations respect the Admin API ACL role of the integration or user. To restrict what an MCP client can do:

1. Create an ACL role in **Settings → Users & Permissions → Roles** with only the required permissions.
2. Assign that role to the integration (omit `--admin` when creating via CLI).
3. Under **Settings → Integrations → Edit MCP Allowlist**, enable only the tools needed for this integration.

The allowlist and the ACL role are separate checks, and a call has to pass both. An allowlist entry makes a tool visible and callable, but it grants no privilege.

Since Shopware 6.7.18.0, `/api/_mcp` checks the privileges a tool declares before the tool runs. This covers core, plugin, and bundle tools that declare privileges with `#[McpToolRequires]`, and app tools that list them under `<required-privileges>` in `Resources/mcp.xml`. A call that lacks one of them never reaches the tool or the app endpoint. It fails with the error code `missing_privilege`, the message `Missing privilege: <privileges>`, and the missing privileges in `details.privileges`. Before 6.7.18.0, the declared privileges only fed the helpers below, and each tool checked privileges itself. An integration whose role lacks a declared privilege of an app tool can no longer call that tool. Admin users and integrations created with `--admin` pass every privilege check.

Some privileges are only needed for certain arguments. For example, `shopware-entity-upsert` with `mode` set to `create` needs only `<entity>:create`, and `shopware-state-transition` needs `<entity>:update` only when it is not a dry run. See the ACL notes of each tool in the [Tools Reference](./tools-reference.md). Developers declare privileges as described in [Required privileges](../../../guides/plugins/plugins/mcp-server.md#required-privileges) and in the ADR [MCP tools declare conditional privileges](../../../resources/references/adr/2026-12-03-mcp-conditional-privileges.md).

The Admin UI surfaces two helpers for getting ACL right:

- The **Role detail** page shows a banner when the role is assigned to MCP-enabled integrations. Click **Show MCP tool requirements** to open the MCP Tool Requirements modal, which lists every privilege required by the allowed tools, including privileges a tool only needs for some arguments. Switch between **By Permission** (per-entity view with Grant buttons) and **By Tool** (per-tool view). Use **Grant all missing** to add the missing privileges in one click:

<img src="../../../assets/mcp-permissions-privilege-hint.png" alt="MCP Tool Requirements modal showing missing privileges by entity with Grant buttons" width="700">

- The **Edit MCP Allowlist** modal groups tools by their tool group — the same taxonomy that becomes a toolset for progressive discovery. Each group has its own checkbox that also reflects partial selections, plus expand and collapse controls, so you can allow a whole toolset in one click. A tool that another selected tool declares as a dependency is included automatically and marked as such. The modal also shows a coverage warning when the assigned role is missing privileges required by an allowed tool:

<img src="../../../assets/mcp-allowlist-collapsed.png" alt="Privilege gap warnings on the Edit MCP Allowlist modal" width="500">

## CLI: `debug:mcp`

List all registered tools of both servers:

```bash
bin/console debug:mcp
```

The tool output shows five columns: **Name**, **Group**, **Source**, **Dependencies**, and **Privileges**. It reads from the complete live server registry and covers core and extension tools in one view. The **Group** becomes the toolset name used for progressive discovery.

The command prints one section per server. Limit the output to one server with `--scope`:

```bash
bin/console debug:mcp --scope=api        # /api/_mcp only
bin/console debug:mcp --scope=store-api  # /store-api/_mcp only
```

Since Shopware 6.7.15.0, `debug:mcp` lists tools only. `symfony/mcp-bundle` ships its own `debug:mcp` command, which Shopware renames to `debug:mcp:native`. Use it for prompts, resources, resource templates, and the configured servers:

```bash
bin/console debug:mcp --native   # same as bin/console debug:mcp:native
```

The `--tools` option is still accepted but has no effect. The `--prompts` and `--resources` options were removed in Shopware 6.7.15.0.

If a capability carries an MCP attribute but no server exposes it, `debug:mcp` prints a warning below the tool list. Such a capability is unreachable on both endpoints.

Since Shopware 6.7.16.0, `debug:mcp` also warns about plugin or bundle tools that were moved from the reserved `discovery` group to `other`.

Drill into a single capability by name:

```bash
bin/console debug:mcp shopware-entity-search
```

See the registry from a specific integration's perspective (honors its per-integration allowlist):

```bash
bin/console debug:mcp --integration=SWIA...
```

The integration filter applies to the Admin API server only. Store API tools are listed unfiltered. Starting with Shopware 6.7.16.0, the command prints this note for an integration whose allowlist grants no tools, including an unset allowlist:

```text
Integration "<key>": no tools allowed. Integrations have no administrator bypass, so an unset MCP allowlist grants nothing.
```

If a tool is missing from this output, it is also missing from the live endpoint. Common causes:

- Plugin is not installed or activated
- Service tag is missing (`shopware.mcp.tool`)
- `#[McpTool]` attribute is on `__invoke()` instead of the class
- App tool's webhook URL is not reachable

## Rate limiting

Both MCP endpoints are rate limited with their own buckets, configured under `shopware.api.rate_limiter` in `config/packages/shopware.yaml`. Rate limiting protects the endpoints from brute-force attempts and runaway agent loops.

| Bucket          | Endpoint          | Keyed on                                        | Limits         |
| --------------- | ----------------- | ----------------------------------------------- | -------------- |
| `mcp_admin_api` | `/api/_mcp`       | User or integration, falling back to client IP  | 300 per minute |
| `mcp_store_api` | `/store-api/_mcp` | Sales channel and context token, plus client IP | 120 per minute |

Since Shopware 6.7.17.0, `mcp_admin_api` counts the requests of a user or integration. A new or refreshed access token continues in the same bucket, and all MCP clients of one user share it. An integration has one bucket, whichever user it acts for with `sw-app-user-id`. Requests without a known user or integration are counted per client IP. Before Shopware 6.7.17.0, the bucket was keyed on the access token, so a new token started with a fresh limit.

Starting with Shopware 6.7.16.0, both use the `sliding_window` policy. A client may send at most the limit within any 60-second window, and there is no lockout. The Store API limit applies to the context and to the client IP separately. Exceeding a limit returns HTTP 429 with `MCP endpoint throttled for <seconds> seconds.` in the response body; no `Retry-After` header is sent.

To change the limits, override the buckets:

```yaml
shopware:
    api:
        rate_limiter:
            mcp_admin_api:
                enabled: true
                policy: 'sliding_window'
                limit: 300
                interval: '60 seconds'
            mcp_store_api:
                enabled: true
                policy: 'sliding_window'
                limit: 120
                interval: '60 seconds'
```

Before Shopware 6.7.16.0, both used the `time_backoff` policy with additional 10-minute limits of 1000 and 600 requests, and reset after one hour. Once the first limit was reached, that policy accepted only one request per interval, so a busy client got HTTP 429 on almost every call. If you override these buckets, set `policy`, `limit`, and `interval`. The `reset` and `limits` keys only apply to `time_backoff`.

## Upgrading to Shopware 6.7.18.0

Shopware 6.7.18.0 changes the following:

- **Protocol revisions:** `protocol_era.admin` and `protocol_era.store_api` default to `auto`. Clients that use the handshake keep working. A client that speaks both revisions now gets the stateless 2026-07-28 revision, which has no `shopware-toolsets-list` and `shopware-toolset-enable`. Add `?toolsets=` to the connection URL of clients that only call advertised tools, or set `legacy` to keep the previous behavior. On `/api/_mcp`, each listening stateless client holds one PHP worker for up to 25 seconds. See [Protocol revisions](#protocol-revisions).
- **Tool list order:** `tools/list` returns the tools sorted by name. Look tools up by name, not by position. See [Capability list pagination](#capability-list-pagination).
- **Privileges:** `/api/_mcp` enforces the privileges that tools declare with `#[McpToolRequires]` or `<required-privileges>` before the tool runs. A call without them fails with `missing_privilege`, and `details.privileges` lists what is missing. Check the roles of integrations and users, especially for app tools. See [ACL and permissions](#acl-and-permissions).
- **Error codes:** An exception that a tool does not handle no longer ends as the JSON-RPC error `-32603`. The call returns a tool error with a code instead. Write failures get codes such as `validation_failed`, `required_field_missing`, or `reference_not_found`, with the field in `pointer` and the record in `recordIndex`. Unexpected exceptions get `internal_error`, and the cause is logged on the `mcp` log channel. Database messages are no longer sent to the client. Failed app tool calls return `app_error`. See [Error codes](./tools-reference.md#error-codes).
- **Upsert payloads:** `shopware-entity-upsert` rejects fields that the entity does not have or that cannot be written, with `unknown_field` or `read_only_field`, in a dry run and in a real write alike. Before, the DAL dropped such fields and the tool reported success. The content of `customFields` is not checked. See [shopware-entity-upsert](./tools-reference.md#shopware-entity-upsert).
- **Write results:** The `operation` of each result entry of `shopware-entity-upsert` and `shopware-entity-delete` is `insert`, `update`, or `delete` per record, never `upsert`, also in a dry run. Integrations that match `"operation": "upsert"` have to handle `insert` and `update`. `shopware-entity-upsert` has a new `mode` parameter: with `create` or `update`, the call fails and writes nothing when a record would be updated or created instead.
- **Inherited values:** `shopware-entity-search`, `shopware-entity-read`, and `shopware-entity-aggregate` on `/api/_mcp` read with DAL inheritance. A variant that stores `null` for a field, such as `active`, is returned, filtered, sorted, and aggregated with the value of its parent. There is no parameter to turn it off, and writes are unchanged.
- **Dry runs:** A dry run of `shopware-entity-upsert`, `shopware-entity-delete`, or any tool built on `executeWithDryRunResult()` sends no webhooks, mails, or message bus messages, and dispatches no `EntityWrittenContainerEvent`. Plugins that listen to that event no longer see MCP dry-run writes. See [Dry-run behavior](./tools-reference.md#dry-run-behavior).
- **Order states:** `shopware-order-state` is deprecated in favor of [`shopware-state-transition`](./tools-reference.md#shopware-state-transition) in the new `state` toolset. It is no longer returned by `shopware-tool-search`, can still be called by name, and will be removed in a future release. A failing transition no longer rolls back the earlier ones, and each transition reports its own `status`. Move clients and `?toolsets=order` URLs to `state`, and add `shopware-state-transition` to the allowlists.
- **New tools:** [`shopware-entity-sync`](./tools-reference.md#shopware-entity-sync) in the `entity` toolset, `shopware-state-transition` in the `state` toolset, and [`shopware-mcp-feedback`](#feedback-tool). Integrations and non-admin users can only call them after they are added to their allowlist.
- **Resources:** The resource templates `shopware://openapi/admin/entity/{entity}` on `/api/_mcp` and `shopware://openapi/store/entity/{entity}` on `/store-api/_mcp` serve the OpenAPI schema of one entity. Resource allowlist entries can be templates, and `resources/templates/list` and completion follow the allowlist. See [Allowlist per user or integration](#per-principal-allowlist).

## Upgrading to Shopware 6.7.17.0

Shopware 6.7.17.0 changes the following:

- **Tool results:** The format follows the protocol revision the client negotiated, no longer the `v6.8.0.0` feature flag. Clients on 2025-06-18 and later get the plain data as the first text block instead of the `{"success": …}` envelope. Integrations that parse `success` out of `content[0].text` have to read `isError` and `structuredContent` instead, or negotiate an older revision. See [Response format](./tools-reference.md#response-format).
- **Large results:** Every result in the `{"success": …}` envelope can be stored and linked, including app tools and plugin tools that build the string by hand. See [Large tool results](./tools-reference.md#large-tool-results).
- **Sessions:** A session on `/api/_mcp` belongs to the user or integration that opened it. Sessions from before the update are answered with HTTP 404 once, and clients start a new one. See [Session store](#session-store).
- **Rate limiting:** `mcp_admin_api` counts per user or integration, not per access token. Clients that requested a new token to get a fresh limit are throttled sooner. See [Rate limiting](#rate-limiting).
- **Origins:** Browser clients on an origin that is not one of the shop's own are rejected with HTTP 403, unless the origin is in `allowed_origins`. See [Allowed origins](#allowed-origins).
- **Store API:** A `DELETE` of an unknown session on `/store-api/_mcp` gets HTTP 404 instead of 200.
- **Tool annotations:** Core tools send `readOnlyHint` and `destructiveHint`. Clients that honor them may run read tools without asking, and ask before destructive tools where they did not before. See [Tools Reference](./tools-reference.md#tool-annotations).
- **Plugin tools:** Returning the `{"success": …}` string is deprecated. Return a `McpToolResult` instead, see [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class).
- **App prompts and resources:** Shopware decodes the responses. A resource must answer with a JSON object, plain text is no longer accepted. See [Webhook protocol](../../../guides/plugins/apps/mcp-server.md#webhook-protocol).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.15 and `mcp/sdk` 0.9. A tool that declares an `outputSchema` has its `structuredContent` validated against it, and a result that does not match is sent with `isError: true`. Return `new \stdClass()` for an empty object, since `[]` is sent as an array. A tool whose `inputSchema` has a `properties` member that is not an object, or a `required` member that is not a list, is rejected when it is registered. `#[CompletionProvider]` no longer takes `providerClass`; pass the class to `provider` instead.
- **Protocol revisions:** Both endpoints can serve the stateless 2026-07-28 revision. It is off by default in this version. Shopware 6.7.18.0 switches it on, see [Upgrading to Shopware 6.7.18.0](#upgrading-to-shopware-6-7-18-0).

## Upgrading to Shopware 6.7.16.0

Shopware 6.7.16.0 changes these MCP defaults:

- **Allowlists:** An unset allowlist of an integration or non-admin user grants nothing. Select capabilities before or right after the update, see [Allowlist per user or integration](#per-principal-allowlist).
- **Rate limiting:** `mcp_admin_api` and `mcp_store_api` use `sliding_window`. Adjust overrides of these buckets, see [Rate limiting](#rate-limiting).
- **Notifications:** The session registry services are removed. Remove overrides of `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache`, see [List change notifications on several servers](#list-change-notifications-on-several-servers).
- **Discovery group:** Plugin and bundle tools in the `discovery` group are moved to `other`, see [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).
- **Tool results:** Results carry `structuredContent` and `isError`. Stored results use signed links that expire after one hour and are removed after `tool_result_cache_ttl`, see [Response format](./tools-reference.md#response-format).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.14.1, still on `mcp/sdk` 0.8. A `%` in the metadata of a tagged tool, prompt, or resource is now kept as written. If you wrote `%%` as a workaround, remove it. App capabilities are not affected.

## Upgrading to Shopware 6.7.15.0

Shopware 6.7.15.0 updates `symfony/mcp-bundle` to 0.13 and `mcp/sdk` to 0.8. Plugins and apps that register tools, prompts, or resources through the `shopware.mcp.*` or `shopware.store_api_mcp.*` tags or through `Resources/mcp.xml` need no changes.

Code that integrates with the MCP internals must be updated. These classes and services are marked `@experimental stableVersion:v6.8.0`.

The bundle registers one set of services per server, so the flat service IDs were renamed:

| Before                         | After                                                                                     |
| ------------------------------ | ----------------------------------------------------------------------------------------- |
| `mcp.server`                   | `mcp.server.admin`                                                                        |
| `mcp.server.builder`           | `mcp.server.admin.builder`                                                                |
| `mcp.registry`                 | `mcp.server.admin.registry`                                                               |
| `mcp.store_api.server`         | `mcp.server.store_api`                                                                    |
| `mcp.store_api.server.builder` | `mcp.server.store_api.builder`                                                            |
| `mcp.store_api.registry`       | `mcp.server.store_api.registry`                                                           |
| `mcp.session.store`            | `mcp.server.admin.session.store` and `mcp.server.store_api.session.store` (shared before) |

The `StoreApiMcpServerBuilderCompilerPass` was removed.

Protocol request and notification handlers are scoped per server:

| Target server | Request handler tag             | Notification handler tag             |
| ------------- | ------------------------------- | ------------------------------------ |
| Admin API     | `mcp.admin.request_handler`     | `mcp.admin.notification_handler`     |
| Store API     | `mcp.store_api.request_handler` | `mcp.store_api.notification_handler` |

A handler that only carries the bundle's global `mcp.request_handler` or `mcp.notification_handler` tag reaches neither server.

Further changes:

- The `discovery.scan_dirs` option was removed. Capabilities are registered from their service tag at compile time. Each server lists the namespace prefixes it exposes under `mcp.servers.<name>.registry`, and Shopware assigns plugin and third-party bundle capabilities automatically.
- The bundle's `mcp.pagination_limit` option was removed. Use the `shopware.mcp.pagination_limit` parameter, see [Capability list pagination](#capability-list-pagination).
- Each server has its own session store. A custom `mcp.session.store` service is no longer used, see [Session store](#session-store).
- `debug:mcp` lists tools only. Use `debug:mcp --native` for prompts and resources.
- Both endpoints keep serving the protocol revisions they served before, so the negotiated `protocolVersion` and the `Mcp-Session-Id` behavior are unchanged.

For the reasoning behind these changes, see the ADR [MCP capability registration via the container](../../../resources/references/adr/2026-08-31-mcp-capability-registration-via-container.md).
