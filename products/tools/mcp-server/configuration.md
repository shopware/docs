---
nav:
  title: Configuration
  position: 30
meta:
  description: Shopware 6 MCP server configuration covers tool allowlists, ACL permissions, pagination, Redis session stores, and rate limiting.
---

# Configuration

:::info Version requirements
This page describes Shopware 6.7.18.0. The MCP server is always enabled and is experimental, see [Introduction](./intro.md).

For changes between versions, see the [Upgrade notes](./upgrade-notes.md).
:::

## Shopware MCP configuration

Shopware-specific MCP settings go under the `shopware.mcp` key. Put them in `config/packages/shopware.yaml` or any config file your application loads:

```yaml
shopware:
    mcp:
        allowed_tools: []            # Empty = all tools allowed. List tool names to restrict globally.
        allowed_origins: []          # Additional browser origins accepted by both endpoints.
        protocol_era:                # Protocol revisions each endpoint serves.
            admin: auto
            store_api: auto
        app_tool_timeout: 10         # Timeout in seconds for app webhook tool calls.
        feedback_tool_enabled: true  # Offer shopware-mcp-feedback on /api/_mcp.
        tool_result_cache_ttl: 86400 # Seconds a stored oversized tool result is kept.
```

These keys are the complete `shopware.mcp` configuration:

| Key                      | Type               | Default | Description                                                                                                                                          |
| ------------------------ | ------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `allowed_tools`          | list of strings    | `[]`    | Installation-wide tool allowlist applied at compile time. Empty = all.                                                                               |
| `allowed_origins`        | list of strings    | `[]`    | Browser origins accepted on top of the shop's own, see [Allowed origins](#allowed-origins).                                                          |
| `protocol_era.admin`     | `legacy` or `auto` | `auto`  | Protocol revisions of `/api/_mcp`, see [Protocol revisions](#protocol-revisions).                                                                    |
| `protocol_era.store_api` | `legacy` or `auto` | `auto`  | Protocol revisions of `/store-api/_mcp`.                                                                                                             |
| `app_tool_timeout`       | integer            | `10`    | Timeout in seconds for app webhook tool calls. Minimum `1`.                                                                                          |
| `feedback_tool_enabled`  | boolean            | `true`  | Whether `/api/_mcp` offers `shopware-mcp-feedback`, see [Feedback tool](#feedback-tool). `false` removes the tool.                                   |
| `tool_result_cache_ttl`  | integer            | `86400` | Seconds a stored tool result larger than 100 KB is kept. Minimum `60`.                                                                               |

The hourly `mcp_tool_result_cache.cleanup` scheduled task removes stored tool results older than `tool_result_cache_ttl`. So a result can stay up to an hour longer. Stored results can contain customer and order data. To keep them for a shorter time, lower the value. Do not go below `3600`, because a link to a stored result is valid for one hour. The cleanup only runs where [scheduled tasks](../../../guides/hosting/infrastructure/scheduled-task.md) are consumed. See [Large tool results](./tools-reference.md#large-tool-results).

You configure the servers, their instructions, and their session stores on the `symfony/mcp-bundle` extension, not under `shopware.mcp`. The list page size is the `shopware.mcp.pagination_limit` container parameter. See [Capability list pagination](#capability-list-pagination).

Whether `/store-api/_mcp` is reachable is not a `shopware.mcp` key. Each sales channel controls it with the system config value `core.mcp.storeApiEnabled`. See [Store API endpoint](#store-api-endpoint).

### Global tool allowlist

`allowed_tools` is an installation-wide safety switch. It restricts at compile time which tools are available across **all** integrations:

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

By default, the list is empty. Then there is no compile-time restriction, and all registered tools are available. If you fill the list, add the three discovery tools and every domain tool that should stay available globally. To let agents report problems, also add `shopware-mcp-feedback`. See [Feedback tool](#feedback-tool). The domain tools in the example are only a sample. You only need to list every registered tool if you want all of them available.

If you remove the discovery tools at compile time, clients cannot find and enable the remaining tools. For day-to-day access management, the per-integration and per-user allowlists in the Administration are the main controls.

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

Shopware stores the allowlist per capability type (`tools`, `resources`, `prompts`). A JSON array restricts access to the listed names. An empty array `[]` denies access to that capability type. An unset value allows nothing:

| Stored value                                          | Allowed                       |
| ----------------------------------------------------- | ----------------------------- |
| Column unset (`NULL`)                                 | Nothing                       |
| Type key missing or `null`, such as `"prompts": null` | Nothing for that type         |
| Array of names                                        | Only those names              |
| `[]`                                                  | Nothing                       |

No stored value means "everything" for an integration or a non-admin user. Shopware also blocks a user or integration that it cannot resolve, for example an unknown access key or an inactive user. Values that Shopware cannot read as a list of names also count as nothing selected, for example invalid JSON or an object instead of an array.

What the **All** switch in the Administration stores:

- **Integration or non-admin user:** the list of capabilities that exist at that moment. You must select capabilities that a plugin or app adds later explicitly.
- **Admin user:** no list (`null`). This only matters if the user later loses admin rights. They then have no MCP access until capabilities are selected.

The three server-owned discovery tools are the exception for tool allowlists. They stay available so that clients can use the discovery flow. But their search results and toolsets contain only tools that the effective allowlist permits. So a user or integration without any selection sees the three discovery tools, and they return nothing. `shopware-mcp-feedback` is in the same `discovery` group, but it is not an exception. It is only listed and callable when the effective allowlist contains it.

Admin user accounts (`admin = true`) always bypass the allowlist, whatever the auth mode. This applies to user accounts only. An integration created with `--admin` bypasses ACL but still respects the per-integration allowlist.

::: warning
If you update from a version before Shopware 6.7.16.0, integrations and non-admin users without an allowlist lose MCP access, see [Upgrading to Shopware 6.7.16.0](./upgrade-notes.md#upgrading-to-shopware-6-7-16-0).
:::

Select capabilities under **Settings → Integrations → Edit MCP Allowlist** or on the user detail page. Or send them to the API:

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

Both routes require the matching entity privilege (`user:update` or `integration:update`). Without it, they answer `403`. For users, the **Edit** permission of **Settings → Users & permissions** in the role settings grants both privileges. For integrations, the **Edit MCP allowlist** permission under **Additional permissions → Integrations** is not enough on its own. The role also needs the **Edit** permission of **Settings → Integrations**, which grants `integration:update`.

The routes answer with these status codes:

- `204` on success.
- `404` for an unknown ID.
- `400` when `allowlist` is missing, has keys other than `tools`, `resources`, and `prompts`, or a type is not a list of strings.

`"allowlist": null` clears the allowlist. For an integration or a non-admin user, this means nothing is allowed. There is no `GET` route. Read the `mcpAllowlist` field of the integration or user entity instead.

List resources by URI, for example `shopware://currencies`, not by name. The caller that created a stored tool result under `shopware://tool-result/` can always read it.

A resource entry can also be a resource template, for example `shopware://openapi/admin/entity/{entity}`:

- A template entry allows every concrete URI of the template, for example `shopware://openapi/admin/entity/product`. The placeholder name does not matter.
- A placeholder such as `{entity}` matches exactly one non-empty path segment. It never matches across a `/`.
- An entry is a template only if it contains a placeholder. A prefix such as `shopware://openapi/admin/entity/` allows nothing beyond that exact URI.
- A concrete URI, such as `shopware://openapi/admin/entity/category`, allows only that URI.

`resources/templates/list` and the completion of template arguments follow the allowlist as well:

- A template is listed when the allowlist contains the template itself or one of its concrete URIs.
- The `shopware://tool-result/{id}` template is always listed.
- The completion of `{entity}` in `shopware://openapi/admin/entity/{entity}` only offers entities whose URI the allowlist allows and that the caller may read.

### Delegated user calls (`sw-app-user-id`)

Some apps act on behalf of a logged-in user, for example a Copilot sidebar embedded in the Admin UI. They can pass the `sw-app-user-id` header alongside integration credentials:

```text
sw-access-key: SWIA...
sw-secret-access-key: ...
sw-app-user-id: <user-uuid>
```

The value must be the Shopware user ID (a UUID in hex format, for example `01932f3a...`). Apps embedded in the Admin UI can read it from:

- The current session in JavaScript: `Shopware.Store.get('session').currentUser.id`
- The Admin API: the `data.id` field in the response of `GET /api/_info/me`

If the header is missing or not a valid UUID, Shopware ignores it and applies only the integration allowlist.

If the header holds a valid user UUID, Shopware applies the **intersection** of the integration allowlist and the user allowlist. A tool is only available if both the integration and the user have it enabled:

| Integration allowlist | User allowlist           | Effective allowlist                                     |
| --------------------- | ------------------------ | ------------------------------------------------------- |
| `[tool-a, tool-b]`    | admin user               | `[tool-a, tool-b]`                                      |
| `[tool-a, tool-b]`    | `[tool-b, tool-c]`       | `[tool-b]`                                              |
| `[tool-a]`            | `[]`                     | `[]` (nothing)                                          |
| `[tool-a, tool-b]`    | unset                    | `[]`                                                    |
| unset                 | `[tool-b]`               | `[]`                                                    |
| `[tool-a, tool-b]`    | unknown or inactive user | `[]`                                                    |

Admin users bypass the user side of the intersection, so the integration allowlist alone applies. Integrations never bypass the allowlist. So an app that forwards `sw-app-user-id` needs an explicit integration allowlist. Every non-admin user needs their own selection.

With this pattern, the app owner controls which tools the integration may ever call. Users control which of those tools they personally allow the app to use on their behalf. Neither side can grant more than the other has permitted.

For resources, a template on one side covers the concrete URIs of the other. If the integration allows `shopware://openapi/admin/entity/{entity}` and the user allows `shopware://openapi/admin/entity/product`, the effective allowlist contains `shopware://openapi/admin/entity/product`.

### Allowed origins

Both MCP endpoints check the `Origin` header of browser clients. The origin must match exactly, including scheme and port. Shopware accepts:

- The origin of `APP_URL` and of every sales channel domain, whichever of these hosts receives the request. For example, a page on a sales channel domain may call `/api/_mcp` on the host of `APP_URL`.
- The same origin as the request: the `Origin` header matches the scheme, host, and port the request was sent to. For example, a page on `http://shop.example.com:8000` calls `http://shop.example.com:8000/api/_mcp`. This also covers a scheme or port that differs from `APP_URL`. The host itself must still be the host of `APP_URL`, a sales channel domain, `localhost`, `127.0.0.1`, or `[::1]`. Otherwise, the request fails with HTTP 403 `Forbidden: Invalid Host header.`
- A loopback origin, for example the MCP Inspector on `http://localhost:6274`. This only applies when the request itself goes to a loopback host, for example `localhost`, `*.localhost`, or `127.0.0.1`.
- The origins in `allowed_origins`.

Clients that send no `Origin` header are not affected, for example CLI clients and desktop apps. Shopware rejects any other origin with HTTP 403 `Forbidden: Invalid Origin header.` and logs a warning in the `mcp` channel.

An entry in `allowed_origins` is either an exact origin, for example `https://chat.example.com`, or an origin with `:*` for any port:

```yaml
shopware:
    mcp:
        allowed_origins:
            - 'https://chat.example.com'
            - 'http://localhost:*'
```

The list can also come from an environment variable, for example `allowed_origins: '%env(csv:MCP_ALLOWED_ORIGINS)%'`.

:::warning
The entry `*` accepts every origin. It turns the origin check off for all browser origins. So every website open in a user's browser passes the check on both MCP endpoints. Requests still need valid credentials. Only use `*` for local development.
:::

### Feedback tool

`/api/_mcp` offers `shopware-mcp-feedback`. An agent calls it when it is stuck, for example after an error it could not resolve, or when no tool fits the task.

The tool sends nothing itself. This is how a report travels:

1. The tool replaces these values in the report with placeholders: IDs, email addresses, URLs, hosts, IP addresses, tokens, long numbers, and the shop's own host.
2. It returns the report with a link to a prefilled Google Form of the Shopware MCP team.
3. The user opens the link, reviews the form, and submits it. No account is needed.
4. Submitted reports go to a private Google Sheet that the MCP team reviews.

The report is part of the link. So it reaches Google when the user opens the form, even before they submit it. For the full list of scrubbing rules, see [shopware-mcp-feedback](./tools-reference.md#shopware-mcp-feedback).

The tool is in the `discovery` group, so it is part of the first `tools/list`. Unlike the three discovery tools, it follows the allowlist. Select it for every integration or user that should use it. It needs no ACL privilege. `/store-api/_mcp` has no feedback tool.

To remove the tool, turn it off:

```yaml
shopware:
    mcp:
        feedback_tool_enabled: false
```

The tool is then in no list, search result, or toolset.

### Store API endpoint {#store-api-endpoint}

`/store-api/_mcp` is off by default. Switch it on per sales channel in one of two ways:

- Set the system config value `core.mcp.storeApiEnabled`.
- Use the switch "AI agent access (MCP)" in the "Status" card of a Storefront or Headless sales channel.

A sales channel without its own value uses the value for all sales channels.

```bash
bin/console system:config:set --json core.mcp.storeApiEnabled true
bin/console system:config:set --json --salesChannelId=<id> core.mcp.storeApiEnabled false
```

A sales channel with the endpoint switched off answers with HTTP 404 and the error code `MCP__STORE_API_DISABLED` in `error.data.errorCode`. It is not listed in `/.well-known/ai-catalog.json`. The `mcp_store_api` rate limit does not apply to it. See [Switching the endpoint on](./store-api.md#enable-the-endpoint).

## MCP bundle configuration

Shopware ships the configuration of the underlying `symfony/mcp-bundle`, and Symfony loads it automatically. For standard setups, you do not need to create or change it.

The configuration declares both MCP endpoints as two servers under the bundle's `servers` key:

| Server      | Endpoint          | Exposes                                                                  |
| ----------- | ----------------- | ------------------------------------------------------------------------ |
| `admin`     | `/api/_mcp`       | Core, Storefront, plugin, bundle, and app capabilities for the Admin API |
| `store_api` | `/store-api/_mcp` | Capabilities tagged with `shopware.store_api_mcp.*`                      |

For both servers, the bundle's HTTP and stdio transports are off (`transports.http: false`). Shopware's own controllers serve the endpoints instead.

The configuration also sets the server `instructions` that clients receive during `initialize`. They tell the agent two things:

- The advertised tool list is not the full catalogue.
- It should call `shopware-tool-search` before concluding that an action is unsupported.

You can add settings for a server in your own `config/packages/mcp.yaml`. Symfony merges them with the values Shopware ships. Use this for the [session store](#session-store). Do not change `transports` or `registry`. Shopware relies on them to apply authentication and to assign capabilities.

## Protocol revisions

Both endpoints serve the session-based handshake revisions up to 2025-11-25. By default, they also serve the stateless 2026-07-28 revision from the same URL. The setting has two values per endpoint:

- `auto` (default): serves the handshake revisions and the stateless revision, and the client picks. Clients that use the handshake keep working without changes.
- `legacy`: serves the handshake revisions only.

A client that speaks both revisions gets the stateless one. On that revision, you can still call a tool that is not advertised by name. But a client that only calls advertised tools cannot reach it. For such a client, select the toolsets in the connection URL. For example, use `/api/_mcp?toolsets=entity,system-config`, or `?toolsets=all` for the whole allowed catalogue. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

To keep an endpoint on the handshake revisions only, set it to `legacy` in `config/packages/shopware.yaml`:

```yaml
shopware:
    mcp:
        protocol_era:
            admin: legacy
            store_api: legacy
```

`bin/console debug:mcp` shows the protocol era of each endpoint.

Keep `auto` when your MCP clients support 2026-07-28. They then work without an MCP session, choose toolsets in the endpoint URL, and get list changes on `/api/_mcp` through `subscriptions/listen`. Set `legacy` in these cases:

- Your clients rely on `shopware-toolset-enable` during a conversation, and you can't add `?toolsets=` to their URL.
- Your PHP-FPM pool can't spare a worker for each listening client. See the warning below.

The stateless revision has no MCP session:

- Clients choose toolsets in the endpoint URL, for example `/api/_mcp?toolsets=state,media`. `tools/list` does not list `shopware-toolsets-list` and `shopware-toolset-enable`. If called directly, they answer with an error that points to `?toolsets=`. Each `shopware-tool-search` match names its toolset. You can call a found tool by name without it being advertised.
- On `/api/_mcp`, list changes reach clients through `subscriptions/listen` within about a second. The same events raise them as the [list change notifications](#list-change-notifications-on-several-servers) of the handshake sessions. The stream reads the list versions from the database. So changes made on the CLI, in queue workers, or on another host arrive as well. Each host reads them at most once a second through a `cache.app` entry.
- `/store-api/_mcp` announces no list changes on this revision. It answers `subscriptions/listen` with the JSON-RPC error `-32601`.
- Answers carry cache hints (`ttlMs` and `cacheScope`). Every hint is `private`, because the allowlist and `?toolsets=` make the answers differ per caller. `server/discover`, `tools/list`, `prompts/list`, `resources/list`, and `resources/templates/list` stay fresh for 60 seconds. So an allowlist change reaches a client within a minute, even if it does not listen. `shopware://state-machines` stays fresh for one hour, the other core reference resources for 60 seconds. Everything else is not cached, including stored tool results and app resources. Answers on the handshake revisions carry no hints.

:::warning PHP workers
Each open `subscriptions/listen` stream holds one PHP-FPM worker for up to 25 seconds. Then the server ends it and the client reconnects. So a client that keeps listening occupies one worker almost all the time. Account for it in `pm.max_children`. Keep `max_execution_time` and the timeouts of proxies in front of PHP above 25 seconds.
:::

## Capability list pagination

The `tools/list`, `resources/list`, and `prompts/list` methods use MCP cursor pagination. When a response contains `nextCursor`, pass that value unchanged as `cursor` in the next request. Continue until `nextCursor` is absent.

The default page size is 50 entries. It is the `shopware.mcp.pagination_limit` container parameter, which applies to both servers. To change it, override the parameter:

```yaml
# config/services.yaml
parameters:
    shopware.mcp.pagination_limit: 100
```

`tools/list` returns the tools sorted by name, byte-wise. This applies on every protocol revision and on both endpoints. Look tools up by name, and don't rely on their position, for example on `shopware-tool-search` being first. `prompts/list` and `resources/list` keep their order.

Treat cursors as opaque values. Shopware applies the effective allowlist and the sorting before pagination. So each page contains only capabilities the current user or integration may access. A cursor is only meaningful for the user or integration that received it. Shopware answers an unknown, malformed, or out-of-range cursor with the JSON-RPC error `-32602` and the message `Invalid value for pagination parameter "cursor"`.

In practice, `tools/list` rarely paginates. It only contains the discovery tools plus the tools of the toolsets enabled for the current session or requested with [`?toolsets`](./getting-started.md#select-toolsets-when-connecting). A client that connects with `?toolsets=all` and ignores `nextCursor` sees only the first page. `resources/templates/list` follows the resource allowlist. See [Allowlist per user or integration](#per-principal-allowlist).

## Session store

MCP sessions track an ongoing conversation across multiple requests. The client first performs an `initialize` handshake. It then sends `tools/call` requests that reference that session ID. Session data and enabled toolsets must survive between requests.

Each MCP server has its own session store. Session IDs are not namespaced per server. With a shared store, a session created on `/api/_mcp` would be valid on `/store-api/_mcp`. The bundle refuses to build the container when two servers share the same storage location.

By default, Shopware uses a file-based session store per server. It writes to `%kernel.cache_dir%/mcp-sessions/<server>`, for example `mcp-sessions/admin` and `mcp-sessions/store_api`.

Enabled toolsets are stored separately, in the `mcp_toolset_session` database table. They are keyed on the `Mcp-Session-Id` header only, not per user and not per integration. Rows are deleted when the client ends the session with `DELETE /api/_mcp` or `DELETE /store-api/_mcp`. The daily `mcp_toolset_session.cleanup` scheduled task cleans up sessions that are abandoned without a `DELETE`. It checks the session stores of both servers. The scheduler must run in production.

A session on `/api/_mcp` belongs to the user or integration that sent `initialize`. For an integration that forwards `sw-app-user-id`, the session also belongs to that user. A request with the `Mcp-Session-Id` of another user's or integration's session gets the same answer as an unknown session: HTTP 404 `Session not found or has expired.` The session stays valid when the client gets a new access token for the same user or integration. MCP clients start a new session on 404. `/store-api/_mcp` sessions are not bound.

The `session` options of each server select the store:

| `store`                            | Multi-worker            | Multi-server            | Backend                                                                        |
| ---------------------------------- | ----------------------- | ----------------------- | ------------------------------------------------------------------------------ |
| `file` (default)                   | No                      | No                      | `session.directory`, default `%kernel.cache_dir%/mcp-sessions/<server>`        |
| `memory`                           | No                      | No                      | Per-process RAM                                                                |
| `cache`                            | Yes, with a shared pool | Yes, with a shared pool | The PSR-16 service in `session.cache_pool`. The default pool wraps `cache.app` |
| `framework` (unusable in Shopware) | Yes                     | Yes                     | Requires active PHP session, not available because the Admin API is stateless  |

The `cache` store is only as shared as its pool. For production, point `cache_pool` at a Redis-backed pool. By default, the `cache` and `framework` stores prefix keys with `mcp-<server>-`, so both servers can use the same pool. Every store expires sessions after `session.ttl` seconds (default `3600`).

### Production: Redis session store

The file store works on a single machine. In a multi-server or Kubernetes environment, `initialize` and later tool calls may land on different workers that do not share a local filesystem. Switch both servers to a Redis-backed cache store:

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

If you already have a Redis or Valkey connection configured for Shopware, set `provider` to the same DSN. This avoids opening a second connection.

If Shopware does not pick up the configuration, the file store stays in place and the endpoints keep working. To confirm the switch, check the store of each server:

```bash
bin/console debug:container mcp.server.admin.session.store --show-arguments
bin/console debug:container mcp.server.store_api.session.store --show-arguments
```

Both must report the class `Mcp\Server\Session\Psr16SessionStore`, with the prefixes `mcp-admin-` and `mcp-store_api-`. Switching the store discards the sessions that exist at that moment, so connected clients initialize again.

#### List change notifications on several servers

Shopware sends `notifications/tools/list_changed`, or the prompt or resource variant, to the sessions on `/api/_mcp` when:

- An app with MCP capabilities is installed, updated, activated, deactivated, or deleted.
- The MCP allowlist of an integration or a user is edited, through any API.
- A user's `admin` flag changes.

An app change increments a version per capability list in the `mcp_list_version` database table. On every request, Shopware compares these versions with the ones stored in the session. It then queues the notification for the lists that changed. This works on any number of servers without further configuration, as long as the session store is shared. Clients on the stateless 2026-07-28 revision read the same versions. See [Protocol revisions](#protocol-revisions).

## ACL and permissions

All MCP tool operations respect the Admin API ACL role of the integration or user. To restrict what an MCP client can do:

1. Create an ACL role in **Settings → Users & Permissions → Roles** with only the required permissions.
2. Assign that role to the integration (omit `--admin` when creating via CLI).
3. Under **Settings → Integrations → Edit MCP Allowlist**, enable only the tools needed for this integration.

The allowlist and the ACL role are separate checks, and a call has to pass both. An allowlist entry makes a tool visible and callable, but it grants no privilege.

Before a tool runs, `/api/_mcp` checks the privileges the tool declares. This covers:

- Core, plugin, and bundle tools that declare privileges with `#[McpToolRequires]`.
- App tools that list them under `<required-privileges>` in `Resources/mcp.xml`.

A call that lacks one of them never reaches the tool or the app endpoint. It fails with the error code `missing_privilege` and the message `Missing privilege: <privileges>`. `details.privileges` lists the missing privileges. An integration whose role lacks a declared privilege of an app tool cannot call that tool. Admin users and integrations created with `--admin` pass every privilege check.

Some privileges are only needed for certain arguments. For example:

- `shopware-entity-upsert` with `mode` set to `create` needs only `<entity>:create`.
- `shopware-state-transition` needs `<entity>:update` only when it is not a dry run.

See the ACL notes of each tool in the [Tools Reference](./tools-reference.md). Developers declare privileges as described in [Required privileges](../../../guides/plugins/plugins/mcp-server.md#required-privileges) and in the ADR [MCP tools declare conditional privileges](../../../resources/references/adr/2026-12-03-mcp-conditional-privileges.md).

The Admin UI surfaces two helpers for getting ACL right:

- The **Role detail** page shows a banner when the role is assigned to MCP-enabled integrations. Click **Show MCP tool requirements** to open the MCP Tool Requirements modal. It lists every privilege that the allowed tools require, including privileges a tool only needs for some arguments. Switch between **By Permission** (per-entity view with Grant buttons) and **By Tool** (per-tool view). Use **Grant all missing** to add the missing privileges in one click:

<img src="../../../assets/mcp-permissions-privilege-hint.png" alt="MCP Tool Requirements modal showing missing privileges by entity with Grant buttons" width="700">

- The **Edit MCP Allowlist** modal groups tools by their tool group. This is the same taxonomy that becomes a toolset for progressive discovery. Each group has its own checkbox, which also reflects partial selections, plus expand and collapse controls. So you can allow a whole toolset in one click. If another selected tool declares a tool as a dependency, the modal includes it automatically and marks it as such. The modal also shows a coverage warning when the assigned role is missing privileges that an allowed tool requires. It lists tools by their title, with the technical name next to it. A type with more than one group shows a header for every group. A deprecated tool has a **Deprecated** badge, which names the replacing tool when there is one. Some tools take the entity as an argument, for example `shopware-entity-upsert`. For them, the modal shows the privilege as `<entity>:<operation>`. It counts as missing only when the role grants that operation on no entity at all, because the entity is only known when the tool is called.

<img src="../../../assets/mcp-allowlist-collapsed.png" alt="Privilege gap warnings on the Edit MCP Allowlist modal" width="500">

## CLI: `debug:mcp`

List all registered tools of both servers:

```bash
bin/console debug:mcp
```

The tool output shows five columns: **Name**, **Group**, **Source**, **Dependencies**, and **Privileges**. It reads from the complete live server registry and covers core and extension tools in one view. The **Group** becomes the toolset name for progressive discovery.

The command prints one section per server. To limit the output to one server, use `--scope`:

```bash
bin/console debug:mcp --scope=api        # /api/_mcp only
bin/console debug:mcp --scope=store-api  # /store-api/_mcp only
```

`debug:mcp` lists tools only. `symfony/mcp-bundle` ships its own `debug:mcp` command, which Shopware renames to `debug:mcp:native`. Use it for prompts, resources, resource templates, and the configured servers:

```bash
bin/console debug:mcp --native   # same as bin/console debug:mcp:native
```

The `--tools` option is still accepted but has no effect.

If a capability carries an MCP attribute but no server exposes it, `debug:mcp` prints a warning below the tool list. Such a capability is unreachable on both endpoints.

`debug:mcp` also warns about plugin or bundle tools that were moved from the reserved `discovery` group to `other`.

Drill into a single capability by name:

```bash
bin/console debug:mcp shopware-entity-search
```

To see the registry from a specific integration's perspective, use `--integration`. It honors the per-integration allowlist:

```bash
bin/console debug:mcp --integration=SWIA...
```

The integration filter applies to the Admin API server only. Store API tools are listed unfiltered. For an integration whose allowlist grants no tools, the command prints this note. This includes an unset allowlist:

```text
Integration "<key>": no tools allowed. Integrations have no administrator bypass, so an unset MCP allowlist grants nothing.
```

If a tool is missing from this output, it is also missing from the live endpoint. Common causes:

- Plugin is not installed or activated
- Service tag is missing (`shopware.mcp.tool`)
- `#[McpTool]` attribute is on `__invoke()` instead of the class
- App tool's webhook URL is not reachable

## Rate limiting

Each MCP endpoint has its own rate limit bucket. You configure them under `shopware.api.rate_limiter` in `config/packages/shopware.yaml`. Rate limiting protects the endpoints from brute-force attempts and runaway agent loops.

| Bucket          | Endpoint          | Keyed on                                        | Limits         |
| --------------- | ----------------- | ----------------------------------------------- | -------------- |
| `mcp_admin_api` | `/api/_mcp`       | User or integration, falling back to client IP  | 300 per minute |
| `mcp_store_api` | `/store-api/_mcp` | Sales channel and context token, plus client IP | 120 per minute |

`mcp_admin_api` counts the requests of a user or integration:

- A new or refreshed access token continues in the same bucket.
- All MCP clients of one user share the bucket.
- An integration has one bucket, whichever user it acts for with `sw-app-user-id`.
- Requests without a known user or integration are counted per client IP.

Both use the `sliding_window` policy. A client may send at most the limit within any 60-second window, and there is no lockout. The Store API limit applies to the context and to the client IP separately. A client that exceeds a limit gets HTTP 429 with `MCP endpoint throttled for <seconds> seconds.` in the response body. Shopware sends no `Retry-After` header. Endpoint errors that Shopware raises, like this one, carry their error code in `error.data.errorCode` of the JSON-RPC error. Here it is `MCP__THROTTLED`.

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
