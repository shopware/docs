---
nav:
  title: Upgrade notes
  position: 62
meta:
  description: Changes to the Shopware 6 MCP server per Shopware version, with what operators, clients, and extension developers need to do after an update.
---

# Upgrade notes

This page lists what changed in the MCP server per Shopware version and what to check after an update. The other pages describe the current version; see [Configuration](./configuration.md) for the settings themselves.

## Upgrading to Shopware 6.7.18.0

Shopware 6.7.18.0 changes the following:

- **Protocol revisions:** `protocol_era.admin` and `protocol_era.store_api` default to `auto`. Clients that use the handshake keep working. A client that speaks both revisions now gets the stateless 2026-07-28 revision, which has no `shopware-toolsets-list` and `shopware-toolset-enable`. Add `?toolsets=` to the connection URL of clients that only call advertised tools, or set `legacy` to keep the previous behavior. On `/api/_mcp`, each listening stateless client holds one PHP worker for up to 25 seconds. See [Protocol revisions](./configuration.md#protocol-revisions).
- **Tool list order:** `tools/list` returns the tools sorted by name. Look tools up by name, not by position. See [Capability list pagination](./configuration.md#capability-list-pagination).
- **Privileges:** `/api/_mcp` enforces the privileges that tools declare with `#[McpToolRequires]` or `<required-privileges>` before the tool runs. A call without them fails with `missing_privilege`, and `details.privileges` lists what is missing. Check the roles of integrations and users, especially for app tools. See [ACL and permissions](./configuration.md#acl-and-permissions).
- **Error codes:** An exception that a tool does not handle no longer ends as the JSON-RPC error `-32603`. The call returns a tool error with a code instead. Write failures get codes such as `validation_failed`, `required_field_missing`, or `reference_not_found`, with the field in `pointer` and the record in `recordIndex` when they are known. Unexpected exceptions get `internal_error`, and the cause is logged on the `mcp` log channel. Database messages are no longer sent to the client. Failed app tool calls return `app_error`. See [Error codes](./tools-reference.md#error-codes).
- **Upsert payloads:** `shopware-entity-upsert` rejects fields that the entity does not have or that cannot be written, with `unknown_field` or `read_only_field`, in a dry run and in a real write alike. Before, the DAL dropped such fields and the tool reported success. The content of `customFields` is not checked. See [shopware-entity-upsert](./tools-reference.md#shopware-entity-upsert).
- **Write results:** The `operation` of each result entry of `shopware-entity-upsert` and `shopware-entity-delete` is `insert`, `update`, or `delete` per record, never `upsert`, also in a dry run. Integrations that match `"operation": "upsert"` have to handle `insert` and `update`. `shopware-entity-upsert` has a new `mode` parameter: with `create` or `update`, the call fails and writes nothing when a record would be updated or created instead.
- **Inherited values:** `shopware-entity-search`, `shopware-entity-read`, and `shopware-entity-aggregate` on `/api/_mcp` read with DAL inheritance. A variant that stores `null` for a field, such as `active`, is returned, filtered, sorted, and aggregated with the value of its parent. There is no parameter to turn it off, and writes are unchanged.
- **Dry runs:** A dry run of `shopware-entity-upsert`, `shopware-entity-delete`, or any tool built on `executeWithDryRunResult()` sends no webhooks, mails, or message bus messages, and dispatches no `EntityWrittenContainerEvent`. Plugins that listen to that event no longer see MCP dry-run writes. See [Dry-run behavior](./tools-reference.md#dry-run-behavior).
- **Order states:** `shopware-order-state` is deprecated in favor of [`shopware-state-transition`](./tools-reference.md#shopware-state-transition) in the new `state` toolset. It is no longer returned by `shopware-tool-search`, can still be called by name, and will be removed in a future release. A failing transition no longer rolls back the earlier ones, and each transition reports its own `status`. Move clients and `?toolsets=order` URLs to `state`, and add `shopware-state-transition` to the allowlists.
- **New tools:** [`shopware-entity-sync`](./tools-reference.md#shopware-entity-sync) in the `entity` toolset, `shopware-state-transition` in the `state` toolset, and [`shopware-mcp-feedback`](./configuration.md#feedback-tool). Integrations and non-admin users can only call them after they are added to their allowlist.
- **Resources:** The resource templates `shopware://openapi/admin/entity/{entity}` on `/api/_mcp` and `shopware://openapi/store/entity/{entity}` on `/store-api/_mcp` serve the OpenAPI schema of one entity. Resource allowlist entries can be templates, and `resources/templates/list` and completion follow the allowlist. See [Allowlist per user or integration](./configuration.md#per-principal-allowlist).
- **Store API endpoint switch:** `/store-api/_mcp` is off by default and answers HTTP 404 with `error.data.errorCode` `MCP__STORE_API_DISABLED` until you switch it on for a sales channel. Use the switch "AI agent access (MCP)" in the "Status" card of the sales channel, or set `core.mcp.storeApiEnabled`. A sales channel that has it switched off is also left out of `/.well-known/ai-catalog.json`. Switch the endpoint on for every sales channel whose agents connect to it, or the clients lose access after the update. See [Switching the endpoint on](./store-api.md#enable-the-endpoint).
- **Endpoint errors:** Errors that Shopware raises on `/api/_mcp` and `/store-api/_mcp`, such as HTTP 429, carry the Shopware error code in `error.data.errorCode`, for example `MCP__THROTTLED`.
- **Tool search:** `shopware-tool-search` matches whole words and weighs the tool name, title, and first sentence of the description most. A tool has to match more than half of the query words. On `/api/_mcp`, a result can name the `entity` the query refers to. Rankings change for app and plugin tools as well, so put the words users search for in the first sentence of the description. See [shopware-tool-search](./tools-reference.md#shopware-tool-search).
- **Allowlist in the Administration:** The Edit MCP Allowlist modal lists tools by title, marks deprecated tools, and flags an entity privilege such as `<entity>:update` as missing only when the role grants that operation on no entity. The tool entries of `GET /api/_action/mcp/tools` and `GET /api/_action/mcp/capabilities` have the new fields `deprecated` and `replacedBy`.
- **Extension developers:** `#[McpToolRequires]` conditions read an argument the call leaves out with the default of the `__invoke()` parameter, so `exceptDryRun` skips the privilege for a call without `dryRun` only for `bool $dryRun = true`. `McpToolResponse::formatWriteEvents()` is deprecated in favor of `formatWriteResults()`. A tool can be marked deprecated with `McpCapabilityCatalog::META_DEPRECATED`. See [Adding MCP tools to a plugin](../../../guides/plugins/plugins/mcp-server.md).

## Upgrading to Shopware 6.7.17.0

Shopware 6.7.17.0 changes the following:

- **Tool results:** The format follows the protocol revision the client negotiated, no longer the `v6.8.0.0` feature flag. Clients on 2025-06-18 and later get the plain data as the first text block instead of the `{"success": …}` envelope. Integrations that parse `success` out of `content[0].text` have to read `isError` and `structuredContent` instead, or negotiate an older revision. See [Response format](./tools-reference.md#response-format).
- **Large results:** Every result in the `{"success": …}` envelope can be stored and linked, including app tools and plugin tools that build the string by hand. See [Large tool results](./tools-reference.md#large-tool-results).
- **Sessions:** A session on `/api/_mcp` belongs to the user or integration that opened it. Sessions from before the update are answered with HTTP 404 once, and clients start a new one. See [Session store](./configuration.md#session-store).
- **Rate limiting:** `mcp_admin_api` counts per user or integration, not per access token. Clients that requested a new token to get a fresh limit are throttled sooner. See [Rate limiting](./configuration.md#rate-limiting).
- **Origins:** Browser clients on an origin that is not one of the shop's own are rejected with HTTP 403, unless the origin is in `allowed_origins`. See [Allowed origins](./configuration.md#allowed-origins).
- **Store API:** A `DELETE` of an unknown session on `/store-api/_mcp` gets HTTP 404 instead of 200.
- **Tool annotations:** Core tools send `readOnlyHint` and `destructiveHint`. Clients that honor them may run read tools without asking, and ask before destructive tools where they did not before. See [Tools Reference](./tools-reference.md#tool-annotations).
- **Plugin tools:** Returning the `{"success": …}` string is deprecated. Return a `McpToolResult` instead, see [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class).
- **App prompts and resources:** Shopware decodes the responses. A resource must answer with a JSON object, plain text is no longer accepted. See [Webhook protocol](../../../guides/plugins/apps/mcp-server.md#webhook-protocol).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.15 and `mcp/sdk` 0.9. A tool that declares an `outputSchema` has its `structuredContent` validated against it, and a result that does not match is sent with `isError: true`. Return `new \stdClass()` for an empty object, since `[]` is sent as an array. A tool whose `inputSchema` has a `properties` member that is not an object, or a `required` member that is not a list, is rejected when it is registered. `#[CompletionProvider]` no longer takes `providerClass`; pass the class to `provider` instead.
- **Protocol revisions:** Both endpoints can serve the stateless 2026-07-28 revision. It is off by default in this version. Shopware 6.7.18.0 switches it on, see [Upgrading to Shopware 6.7.18.0](#upgrading-to-shopware-6-7-18-0).

## Upgrading to Shopware 6.7.16.0

Shopware 6.7.16.0 changes these MCP defaults:

- **Allowlists:** An unset allowlist of an integration or non-admin user grants nothing. Select capabilities before or right after the update, see [Allowlist per user or integration](./configuration.md#per-principal-allowlist).
- **Rate limiting:** `mcp_admin_api` and `mcp_store_api` use `sliding_window`. Before, both used the `time_backoff` policy with additional 10-minute limits of 1000 and 600 requests, and reset after one hour. Once the first limit was reached, that policy accepted only one request per interval, so a busy client got HTTP 429 on almost every call. If you override these buckets, set `policy`, `limit`, and `interval`. The `reset` and `limits` keys only apply to `time_backoff`. See [Rate limiting](./configuration.md#rate-limiting).
- **Notifications:** The session registry services are removed. Before, Shopware kept a registry of active sessions in `cache.system`, which is local to each server, so only sessions on the server that processed the app change were notified, unless `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache` pointed at a shared pool and a shared [lock store](../../../guides/hosting/performance/lock-store.md) was configured. MCP notifications no longer need a shared lock. Remove overrides of `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache`, see [List change notifications on several servers](./configuration.md#list-change-notifications-on-several-servers).
- **Discovery group:** Plugin and bundle tools in the `discovery` group are moved to `other`, see [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).
- **Tool results:** Results carry `structuredContent` and `isError`. Stored results use signed links that expire after one hour and are removed after `tool_result_cache_ttl`, see [Response format](./tools-reference.md#response-format).
- **MCP bundle:** Shopware requires `symfony/mcp-bundle` 0.14.1, still on `mcp/sdk` 0.8. A `%` in the metadata of a tagged tool, prompt, or resource is now kept as written. If you wrote `%%` as a workaround, remove it. App capabilities are not affected.

Before Shopware 6.7.16.0, an unset value allowed everything:

| Stored value                                          | Shopware 6.7.16.0 and later   | Before Shopware 6.7.16.0         |
| ----------------------------------------------------- | ----------------------------- | -------------------------------- |
| Column unset (`NULL`)                                 | Nothing allowed               | Everything allowed               |
| Type key missing or `null`, such as `"prompts": null` | Nothing allowed for that type | Everything allowed for that type |
| Array of names                                        | Only those names              | Only those names                 |
| `[]`                                                  | Nothing allowed               | Nothing allowed                  |

With `sw-app-user-id`, an unset integration or user allowlist, or an unknown or inactive user, also made the intersection empty since 6.7.16.0; before, the other side applied alone.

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
- The bundle's `mcp.pagination_limit` option was removed. Use the `shopware.mcp.pagination_limit` parameter, see [Capability list pagination](./configuration.md#capability-list-pagination).
- Each server has its own session store in `%kernel.cache_dir%/mcp-sessions/<server>`. Before, both endpoints wrote to `%kernel.cache_dir%/mcp-sessions/`. Sessions that existed before the update are not carried over, so every MCP client initializes once more. A custom `mcp.session.store` service is no longer used, see [Session store](./configuration.md#session-store).
- `debug:mcp` lists tools only. Use `debug:mcp --native` for prompts and resources. The `--prompts` and `--resources` options were removed.
- The configuration declares both endpoints as two servers under the bundle's `servers` key. Before, Shopware registered the Store API server with its own services outside the bundle configuration.
- Both endpoints keep serving the protocol revisions they served before, so the negotiated `protocolVersion` and the `Mcp-Session-Id` behavior are unchanged.

For the reasoning behind these changes, see the ADR [MCP capability registration via the container](../../../resources/references/adr/2026-08-31-mcp-capability-registration-via-container.md).

## Shopware 6.7.11.0 to 6.7.14.x

- **Shopware 6.7.11.0 to 6.7.13.x:** The MCP server is behind a feature flag. Enable it with `MCP_SERVER=1` in your `.env` file. These versions have no progressive tool discovery. Since Shopware 6.7.14.0, the server is always enabled and the flag has no effect.
- **Shopware 6.7.14.x:** The page size of capability lists is the MCP bundle's `pagination_limit` option. Configure it with `mcp.pagination_limit` in `config/packages/mcp.yaml`. The bundle removed that option in 0.13.
- **Shopware 6.7.14.x:** The bundle has no per-server session options. To use a shared session store, override the `mcp.session.store` service with a `Mcp\Server\Session\Psr16SessionStore` that receives `@mcp.session.cache_psr16` and a TTL. Remove that override when you update to Shopware 6.7.15.0.
