---
nav:
  title: Upgrade notes
  position: 62
meta:
  description: Changes to the Shopware 6 MCP server per Shopware version, with what operators, clients, and extension developers need to do after an update.
---

# Upgrade notes

This page lists what changed in the MCP server per Shopware version and what to check after an update. The other pages describe the current version. For the settings themselves, see [Configuration](./configuration.md).

## Upgrading to Shopware 6.7.18.0 (upcoming) {#upgrading-to-shopware-6-7-18-0}

:::info Upcoming release
Shopware 6.7.18.0 is not released yet. This section describes the planned changes, and they can still change before the release.
:::

Shopware 6.7.18.0 changes the following:

- **Protocol revisions:** `protocol_era.admin` and `protocol_era.store_api` default to `auto`. Clients that use the handshake keep working. A client that speaks both revisions now gets the stateless 2026-07-28 revision. That revision has no `shopware-toolsets-list` and `shopware-toolset-enable`. For clients that only call advertised tools, add `?toolsets=` to the connection URL. Or set `legacy` to keep the previous behavior. On `/api/_mcp`, each listening stateless client holds one PHP worker for up to 25 seconds. A client can keep at most `shopware.mcp.listen_streams_per_principal` streams open (default `3`). A further one gets HTTP 429. See [Protocol revisions](./configuration.md#protocol-revisions).
- **Tool list order:** `tools/list` returns the tools sorted by name. Look tools up by name, not by position. See [Capability list pagination](./configuration.md#capability-list-pagination).
- **Privileges:** Before a tool runs, `/api/_mcp` checks the privileges the tool declares with `#[McpToolRequires]` or `<required-privileges>`. A call without them fails with `missing_privilege`. `details.privileges` lists what is missing. Check the roles of integrations and users, especially for app tools. See [ACL and permissions](./configuration.md#acl-and-permissions).
- **Error codes:** An exception that a tool does not handle no longer ends as the JSON-RPC error `-32603`. Instead, the call returns a tool error with a code. Write failures get codes such as `validation_failed`, `required_field_missing`, or `reference_not_found`. When they are known, the field is in `pointer` and the record in `recordIndex`. Unexpected exceptions get `internal_error`, and Shopware logs the cause on the `mcp` log channel. Database messages no longer reach the client. Failed app tool calls return `app_error`. See [Error codes](./tools-reference.md#error-codes).
- **Upsert payloads:** `shopware-entity-upsert` rejects fields that the entity does not have (`unknown_field`) or that cannot be written (`read_only_field`). This applies to a dry run and a real write alike. Before, the DAL dropped such fields and the tool reported success. Shopware does not check the content of `customFields`. See [shopware-entity-upsert](./tools-reference.md#shopware-entity-upsert).
- **Write results:** In the result entries of `shopware-entity-upsert` and `shopware-entity-delete`, `operation` is `insert`, `update`, or `delete` per record. It is never `upsert`, also in a dry run. Integrations that match `"operation": "upsert"` have to handle `insert` and `update`. `shopware-entity-upsert` has a new `mode` parameter. With `create`, the call fails and writes nothing when a record would be updated instead. With `update`, it fails and writes nothing when a record would be created instead.
- **Inherited values:** On `/api/_mcp`, `shopware-entity-search`, `shopware-entity-read`, and `shopware-entity-aggregate` read with DAL inheritance. If a variant stores `null` for a field (for example `active`), Shopware uses the parent's value to return, filter, sort, and aggregate it. There is no parameter to turn this off. Writes are unchanged.
- **Dry runs:** A dry run sends no webhooks, mails, or message bus messages, and dispatches no `EntityWrittenContainerEvent`. This applies to `shopware-entity-upsert`, `shopware-entity-delete`, and any tool built on `executeWithDryRunResult()`. Plugins that listen to that event no longer see MCP dry-run writes. See [Dry-run behavior](./tools-reference.md#dry-run-behavior).
- **Order states:** `shopware-order-state` is deprecated. Use [`shopware-state-transition`](./tools-reference.md#shopware-state-transition) in the new `state` toolset instead. `shopware-tool-search` no longer returns the old tool. You can still call it by name, but it will be removed in 6.8.0.0. A failing transition no longer rolls back the earlier ones. Each transition reports its own `status`. Move clients and `?toolsets=order` URLs to `state`, and add `shopware-state-transition` to the allowlists.
- **New tools:** [`shopware-entity-sync`](./tools-reference.md#shopware-entity-sync) in the `entity` toolset and `shopware-state-transition` in the `state` toolset. Integrations and non-admin users can call them only after you add them to their allowlist.
- **Resources:** Two resource templates serve the OpenAPI schema of one entity: `shopware://openapi/admin/entity/{entity}` on `/api/_mcp` and `shopware://openapi/store/entity/{entity}` on `/store-api/_mcp`. Resource allowlist entries can be templates. `resources/templates/list` and completion follow the allowlist. See [Allowlist per user or integration](./configuration.md#per-principal-allowlist).
- **Store API endpoint switch:** `/store-api/_mcp` is off by default. Until you switch it on for a sales channel, it answers HTTP 404 with `error.data.errorCode` `MCP__STORE_API_DISABLED`. To switch it on, use "AI agent access (MCP)" in the "Status" card of the sales channel, or set `core.mcp.storeApiEnabled`. A sales channel with the endpoint off is also left out of `/.well-known/ai-catalog.json`. Switch the endpoint on for every sales channel whose agents connect to it. Otherwise, the clients lose access after the update. See [Switching the endpoint on](./store-api.md#enable-the-endpoint).
- **Endpoint errors:** Errors that Shopware raises on `/api/_mcp` and `/store-api/_mcp` carry the Shopware error code in `error.data.errorCode`. For example, HTTP 429 carries `MCP__THROTTLED`.
- **Tool search:** `shopware-tool-search` matches whole words. It weighs the tool name, title, and first sentence of the description most. For a query of up to five words, a tool has to match more than half of them. For a longer query, two matching words are enough. On `/api/_mcp`, a result can name the `entity` the query refers to. Rankings change for app and plugin tools as well. So put the words users search for in the first sentence of the description. See [shopware-tool-search](./tools-reference.md#shopware-tool-search).
- **Allowlist in the Administration:** The Edit MCP Allowlist modal lists tools by title and marks deprecated tools. It flags entity privileges such as `<entity>:update` only when the tool cannot work for any entity with that role. The tool entries of `GET /api/_action/mcp/tools` and `GET /api/_action/mcp/capabilities` have the new fields `deprecated` and `replacedBy`.
- **Extension developers:** When a call leaves out an argument, `#[McpToolRequires]` conditions read the default of the `__invoke()` parameter. So for a call without `dryRun`, `exceptDryRun` skips the privilege only for `bool $dryRun = true`. A tool that extends another tool class inherits its `#[McpToolRequires]` and `#[McpToolDependsOn]`, unless it declares its own. A condition that names an argument the tool does not have fails the container build. `McpToolResponse::formatWriteEvents()` is deprecated in favor of `formatWriteResults()`. To mark a tool deprecated, use `McpCapabilityCatalog::META_DEPRECATED`. See [Adding MCP tools to a plugin](../../../guides/plugins/plugins/mcp-server.md).

## Upgrading to Shopware 6.7.17.0

Shopware 6.7.17.0 changes the following:

- **Tool results:** The format now follows the protocol revision the client negotiated, not the `v6.8.0.0` feature flag. Clients on 2025-06-18 and later get the plain data as the first text block instead of the `{"success": …}` envelope. Integrations that parse `success` out of `content[0].text` have to read `isError` and `structuredContent` instead. Or they negotiate an older revision. See [Response format](./tools-reference.md#response-format).
- **Large results:** Every result in the `{"success": …}` envelope can be stored and linked. This includes app tools and plugin tools that build the string by hand. See [Large tool results](./tools-reference.md#large-tool-results).
- **Sessions:** A session on `/api/_mcp` belongs to the user or integration that opened it. Shopware answers sessions from before the update with HTTP 404 once, and clients start a new one. See [Session store](./configuration.md#session-store).
- **Rate limiting:** `mcp_admin_api` counts per user or integration, not per access token. Clients that requested a new token to get a fresh limit are throttled sooner. See [Rate limiting](./configuration.md#rate-limiting).
- **Origins:** Shopware rejects browser clients with HTTP 403 when their origin is not one of the shop's own, unless the origin is in `allowed_origins`. See [Allowed origins](./configuration.md#allowed-origins).
- **Store API:** A `DELETE` of an unknown session on `/store-api/_mcp` gets HTTP 404 instead of 200.
- **Tool annotations:** Core tools send `readOnlyHint` and `destructiveHint`. Clients that honor them may run read tools without asking. They may also ask before destructive tools where they did not before. See [Tools Reference](./tools-reference.md#tool-annotations).
- **Plugin tools:** Returning the `{"success": …}` string is deprecated. Return a `McpToolResult` instead. See [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class).
- **App prompts and resources:** Shopware decodes the responses. A resource must answer with a JSON object. Plain text is no longer accepted. See [Webhook protocol](../../../guides/plugins/apps/mcp-server.md#webhook-protocol).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.15 and `mcp/sdk` 0.9. If a tool declares an `outputSchema`, its `structuredContent` is checked against it. A result that does not match is sent with `isError: true`. Return `new \stdClass()` for an empty object, because `[]` is sent as an array. A tool is rejected at registration when its `inputSchema` has a `properties` member that is not an object, or a `required` member that is not a list. `#[CompletionProvider]` no longer takes `providerClass`. Pass the class to `provider` instead.
- **Protocol revisions:** Both endpoints can serve the stateless 2026-07-28 revision. It is off by default in this version. Shopware 6.7.18.0 switches it on. See [Upgrading to Shopware 6.7.18.0](#upgrading-to-shopware-6-7-18-0).

## Upgrading to Shopware 6.7.16.0

Shopware 6.7.16.0 changes these MCP defaults:

- **Allowlists:** An unset allowlist of an integration or non-admin user grants nothing. Select capabilities before or right after the update. See [Allowlist per user or integration](./configuration.md#per-principal-allowlist).
- **Rate limiting:** `mcp_admin_api` and `mcp_store_api` use `sliding_window`. Before, both used the `time_backoff` policy and reset after one hour. That policy had additional 10-minute limits of 1000 and 600 requests. Once a client reached the first limit, it accepted only one request per interval. So a busy client got HTTP 429 on almost every call. If you override these buckets, set `policy`, `limit`, and `interval`. The `reset` and `limits` keys only apply to `time_backoff`. See [Rate limiting](./configuration.md#rate-limiting).
- **Notifications:** The session registry services are removed. MCP notifications no longer need a shared lock. Remove overrides of `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache`. See [List change notifications on several servers](./configuration.md#list-change-notifications-on-several-servers). Before, Shopware kept a registry of active sessions in `cache.system`, which is local to each server. So only sessions on the server that processed the app change were notified. The exception was a setup where `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache` pointed at a shared pool and a shared [lock store](../../../guides/hosting/performance/lock-store.md) was configured.
- **Discovery group:** Plugin and bundle tools in the `discovery` group move to `other`. See [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).
- **Tool results:** Results carry `structuredContent` and `isError`. Stored results use signed links that expire after one hour. The stored results themselves are removed after `tool_result_cache_ttl`. See [Response format](./tools-reference.md#response-format).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.14.1, still on `mcp/sdk` 0.8. A `%` in the metadata of a tagged tool, prompt, or resource now stays as written. If you wrote `%%` as a workaround, remove it. App capabilities are not affected.

Before Shopware 6.7.16.0, an unset value allowed everything:

| Stored value                                          | Shopware 6.7.16.0 and later   | Before Shopware 6.7.16.0         |
| ----------------------------------------------------- | ----------------------------- | -------------------------------- |
| Column unset (`NULL`)                                 | Nothing allowed               | Everything allowed               |
| Type key missing or `null`, such as `"prompts": null` | Nothing allowed for that type | Everything allowed for that type |
| Array of names                                        | Only those names              | Only those names                 |
| `[]`                                                  | Nothing allowed               | Nothing allowed                  |

Since 6.7.16.0, the intersection with `sw-app-user-id` is also empty in these cases:

- The integration or user allowlist is unset.
- The user is unknown or inactive.

Before, the other side applied alone.

:::warning MCP access after the update to Shopware 6.7.16.0
Existing integrations and non-admin users without an allowlist lose MCP access after the update. They still authenticate, but `tools/list` returns only the discovery tools. Calling a domain tool fails with `Tool "<name>" is not enabled in your MCP allowlist.`

Before updating, write down which capabilities each integration uses. `bin/console debug:mcp` lists the exact tool names. `bin/console debug:mcp --native` also lists prompt names and resource URIs. After the update, select them under **Settings → Integrations → Edit MCP Allowlist** or on the user detail page. Or send them to the API:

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

Both routes now also require the matching entity privilege (`user:update` or `integration:update`). Without it, they answer `403`. For users, the **Edit** permission of **Settings → Users & permissions** in the role settings grants both privileges. For integrations, the **Edit MCP allowlist** permission under **Additional permissions → Integrations** is not enough on its own. The role also needs the **Edit** permission of **Settings → Integrations**, which grants `integration:update`. Extend custom roles that only have **Edit MCP allowlist**.
:::

## Upgrading to Shopware 6.7.15.0

Shopware 6.7.15.0 updates `symfony/mcp-bundle` to 0.13 and `mcp/sdk` to 0.8. Plugins and apps need no changes if they register tools, prompts, or resources through `Resources/mcp.xml` or the `shopware.mcp.*` or `shopware.store_api_mcp.*` tags.

You must update code that integrates with the MCP internals. These classes and services are marked `@experimental stableVersion:v6.8.0`.

The bundle registers one set of services per server. So the flat service IDs have new names:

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

- The `discovery.scan_dirs` option was removed. Capabilities are registered from their service tag at compile time. Each server lists the namespace prefixes it exposes under `mcp.servers.<name>.registry`. Shopware assigns plugin and third-party bundle capabilities automatically.
- The bundle's `mcp.pagination_limit` option was removed. Use the `shopware.mcp.pagination_limit` parameter instead. See [Capability list pagination](./configuration.md#capability-list-pagination).
- Each server has its own session store in `%kernel.cache_dir%/mcp-sessions/<server>`. Before, both endpoints wrote to `%kernel.cache_dir%/mcp-sessions/`. Sessions from before the update are not carried over, so every MCP client initializes once more. Shopware no longer uses a custom `mcp.session.store` service. See [Session store](./configuration.md#session-store).
- `debug:mcp` lists tools only. Use `debug:mcp --native` for prompts and resources. The `--prompts` and `--resources` options were removed.
- The configuration declares both endpoints as two servers under the bundle's `servers` key. Before, Shopware registered the Store API server with its own services outside the bundle configuration.
- Both endpoints keep serving the protocol revisions they served before. So the negotiated `protocolVersion` and the `Mcp-Session-Id` behavior are unchanged.

For the reasoning behind these changes, see the ADR [MCP capability registration via the container](../../../resources/references/adr/2026-08-31-mcp-capability-registration-via-container.md).

## Shopware 6.7.11.0 to 6.7.14.x

- **Shopware 6.7.11.0 to 6.7.13.x:** The MCP server is behind a feature flag. To enable it, set `MCP_SERVER=1` in your `.env` file. These versions have no progressive tool discovery. Since Shopware 6.7.14.0, the server is always enabled and the flag has no effect.
- **Shopware 6.7.14.x:** The page size of capability lists is the MCP bundle's `pagination_limit` option. Configure it with `mcp.pagination_limit` in `config/packages/mcp.yaml`. The bundle removed that option in 0.13.
- **Shopware 6.7.14.x:** The bundle has no per-server session options. To use a shared session store, override the `mcp.session.store` service with a `Mcp\Server\Session\Psr16SessionStore` that receives `@mcp.session.cache_psr16` and a TTL. Remove that override when you update to Shopware 6.7.15.0.
