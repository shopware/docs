---
nav:
  title: Store API MCP
  position: 75
meta:
  description: Shopware's Store API MCP server at /store-api/_mcp gives shopper-side agents sales-channel context, Store API authentication, and progressive tool discovery.
---

# Store API MCP

Use `/store-api/_mcp` for shopper-side agents. That is an AI client that browses a shop, reads the current context, and works with the same data a storefront would see. This second MCP server sits next to the Admin API MCP server at `/api/_mcp` and faces the sales channel. It runs in a Store API sales-channel context instead of an Admin API session.

:::info Experimental
The Store API MCP server was added in Shopware 6.7.11.0. Like the Admin API server, it is experimental as long as the MCP protocol and the libraries it builds on are, see [Introduction](./intro.md). Tool names and payloads may still change.
:::

## Endpoint

| Property    | Value                              |
| ----------- | ---------------------------------- |
| Path        | `/store-api/_mcp`                  |
| Methods     | `GET`, `POST`, `DELETE`, `OPTIONS` |
| Transport   | Streamable HTTP transport          |
| Route scope | `store-api`                        |

What each method does:

- `POST` carries the JSON-RPC messages.
- `GET` opens a stream for messages the server starts, for example `notifications/tools/list_changed`.
- `DELETE` ends the MCP session and frees its state.

Since Shopware 6.7.17.0, a `DELETE` of an unknown session gets HTTP 404 instead of 200. A browser client must send an origin the shop accepts. See [Allowed origins](./configuration.md#allowed-origins).

If `symfony/mcp-bundle` is not installed, the endpoint answers with HTTP 404.

Since Shopware 6.7.18.0, the endpoint is off by default. You switch it on per sales channel. See [Switching the endpoint on](#enable-the-endpoint).

## Switching the endpoint on {#enable-the-endpoint}

Since Shopware 6.7.18.0, `/store-api/_mcp` is off by default, and you switch it on per sales channel. The sales channel access key is not a secret, because headless frontends ship it to the browser. So the merchant decides for each sales channel whether agents may connect at all.

There are two ways to switch it on:

- **Administration:** Open the sales channel and use the switch "AI agent access (MCP)" in the "Status" card. Storefront and Headless sales channels show the switch.
- **System config:** Set `core.mcp.storeApiEnabled`. A sales channel without its own value uses the value for all sales channels. So a value set without a sales channel switches the endpoint on or off for the whole installation.

```bash
# switch the endpoint on for all sales channels
bin/console system:config:set --json core.mcp.storeApiEnabled true

# switch it off for one sales channel again
bin/console system:config:set --json --salesChannelId=<id> core.mcp.storeApiEnabled false
```

If the endpoint is off for a sales channel, every request gets HTTP 404, whatever the method. That covers `initialize`, `tools/list`, `tools/call`, `server/discover`, and `DELETE`. The body is a JSON-RPC error, with the failure code in `error.data.errorCode`:

```json
{
  "jsonrpc": "2.0",
  "id": "",
  "error": {
    "code": -32600,
    "message": "The Store API MCP endpoint is not enabled for this sales channel.",
    "data": { "errorCode": "MCP__STORE_API_DISABLED" }
  }
}
```

Check `error.data.errorCode` to tell a switched-off endpoint from other 404 answers, for example a missing `symfony/mcp-bundle`. Shopware checks the switch before the session ID, the rate limiter, and the protocol. So a request to a switched-off sales channel creates no session and uses none of the rate limit. Shopware treats a request without a resolvable sales channel as switched off.

## Authentication and authorization

The endpoint uses standard Store API authentication:

| Header             | Required | Purpose                                                                                        |
| ------------------ | -------- | ---------------------------------------------------------------------------------------------- |
| `sw-access-key`    | yes      | Sales channel access key, as for any other Store API route                                     |
| `sw-context-token` | no       | Continues an existing sales-channel context. Without it, Shopware creates an anonymous context |
| `Mcp-Session-Id`   | no       | Returned by `initialize`; required for session-scoped features such as toolsets                |

No customer login is required. A logged-in customer only changes what the context reports and what the sales-channel context allows.

Authorization works differently from the Admin API server in two important ways:

- **No Admin API ACL.** The Store API and the current sales-channel context limit access, not ACL privileges.
- **No MCP allowlist.** The per-integration and per-user allowlists apply to the Admin API server only. Any client that can authenticate against a sales channel with the endpoint switched on can reach every tool registered for the Store API scope.

Keep both in mind when you register your own Store API tools. The sales channel context is the entire security boundary. So each tool must check its own input and limit its own data access.

## Progressive discovery

The Store API server uses the same progressive discovery flow as the Admin API server. A fresh connection advertises only the discovery tools. Every other tool stays deferred until its toolset is enabled or named in `?toolsets=`.

:::warning Behavior change
Since Shopware 6.7.14.0, a bare `tools/list` on `/store-api/_mcp` no longer returns the full catalogue. Even `shopware-store-api-context` is deferred behind the `store-api` toolset. Clients that expected the complete list must follow the discovery flow or enable the toolset explicitly.
:::

Since Shopware 6.7.15.0, clients can also select toolsets in the connection URL, for example `/store-api/_mcp?toolsets=store-api`. The first `tools/list` then includes the tools of the named toolsets, without a `shopware-toolset-enable` call. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

The Store API server keeps its sessions in its own session store, apart from the Admin API server. An `Mcp-Session-Id` from `/api/_mcp` is not valid on `/store-api/_mcp`. See [Session store](./configuration.md#session-store).

During `initialize`, the server sends `instructions` that say the same thing:

> This MCP server exposes Store API capabilities. All operations run in the current sales-channel context and use Store API authentication headers. The advertised tool list is not the full catalogue: if no advertised tool matches the requested action, call shopware-tool-search first instead of assuming the action is unsupported, then find its toolset with shopware-toolsets-list and enable it with shopware-toolset-enable before you call the tool: most clients refuse a tool that is not advertised yet. Questions about this session itself, such as the sales channel, language or currency in use, or whether a customer is logged in, are answered by shopware-store-api-context in the store-api toolset; do not answer them without it. Read the resource template shopware://openapi/store/entity/{entity} for the Store API schema of an entity: the fields the Store API exposes with their types and allowed values.

On the stateless 2026-07-28 revision, the instructions tell the client to call a matched tool by name, or to reconnect with its toolset in `?toolsets=` (for example `?toolsets=store-api`). Since Shopware 6.7.18.0, the instructions include the last two sentences, about `shopware-store-api-context` and the resource template.

## Tools

The discovery tools use the same names and parameters as on the Admin API. See [Discovery tools](./tools-reference.md#discovery-tools):

- `shopware-tool-search`
- `shopware-toolsets-list`
- `shopware-toolset-enable`

Core ships one domain tool:

### shopware-store-api-context

Reads the current sales-channel context for the session. It has no parameters and belongs to the `store-api` toolset.

Since Shopware 6.7.17.0, clients on protocol revision `2025-06-18` or later get the context as `structuredContent`. They get the same object as plain JSON in the text block:

```json
{
  "salesChannelId": "...",
  "token": "...",
  "languageId": "...",
  "currencyId": "...",
  "customerAuthenticated": false,
  "customerId": null
}
```

See [Response format](./tools-reference.md#response-format).

::: info Legacy envelope
Clients on protocol revisions before `2025-06-18` get the object in the deprecated envelope, `{"success": true, "data": {...}}`, as the only text block. In 6.7.16.x, clients on `2025-06-18` or later got that envelope as text, and the `data` object as `structuredContent`.
:::

If the request has no resolvable sales-channel context, the tool returns `No Store API sales-channel context is available for this MCP request.`

Core registers no prompts for the Store API scope. It registers these resource templates:

- `shopware://tool-result/{id}` (since Shopware 6.7.16.0) serves tool results larger than 100 KB. Send the same `sw-context-token` on `resources/read` as on the tool call. A call without `sw-context-token` gets its result inline. See [Large tool results](./tools-reference.md#large-tool-results).
- `shopware://openapi/store/entity/{entity}` (since Shopware 6.7.18.0) serves the Store API OpenAPI schema of one entity, for example `shopware://openapi/store/entity/product`. It holds only the fields the Store API exposes, with their types, descriptions, and allowed values. Its name is `openapi-store-entity`.

### OpenAPI schema of an entity

`resources/read` on `shopware://openapi/store/entity/{entity}` returns a JSON text of this shape:

```json
{
  "entity": "product",
  "api": "store-api",
  "schemas": {
    "Product": {}
  }
}
```

`schemas` holds the OpenAPI component schemas of the entity, keyed by schema name. `resources/list` doesn't list the template per entity. Clients get the entity names through `completion/complete` on the `{entity}` argument, which filters by the typed prefix.

These entities are not available:

- Translation entities
- Entities whose name starts with `version`
- Entities without a field the Store API exposes

Reading one of them, or an unknown entity, fails with `No OpenAPI schema for entity "<entity>". It does not exist, the API does not expose it, or the caller may not read it.`

The Admin API endpoint has the counterpart `shopware://openapi/admin/entity/{entity}`. See [Resources](./tools-reference.md#resources).

## Sessions and rate limiting

MCP sessions live in the Store API server's own session store. Enabled toolsets are stored in the `mcp_toolset_session` table. Both endpoints share that table, and its daily cleanup task. See [Session store](./configuration.md#session-store). Toolset names are not namespaced per endpoint.

Sessions on this endpoint are not bound to a caller, unlike sessions on `/api/_mcp`.

Since Shopware 6.7.18.0, the endpoint serves the stateless 2026-07-28 revision by default, next to the handshake revisions. To serve only the handshake revisions, set `shopware.mcp.protocol_era.store_api` to `legacy`. On the stateless revision, clients select toolsets with `?toolsets=`. The endpoint announces no list changes there. It answers `subscriptions/listen` with the JSON-RPC error `-32601`. See [Protocol revisions](./configuration.md#protocol-revisions).

Rate limiting applies to sales channels that have the endpoint switched on. It uses its own bucket, `mcp_store_api`:

- 120 requests per minute in a sliding window, keyed on the sales channel and context token
- An additional per-client-IP limit with the same value

Before 6.7.16.0, the bucket used `time_backoff` with an additional limit of 600 requests per 10 minutes. The limits are tighter than the Admin API's on purpose, because a context token is cheap to rotate. See [Rate limiting](./configuration.md#rate-limiting).

## Advertising the endpoint

Headless and API sales channels can advertise the endpoint in `/.well-known/ai-catalog.json`, through the `agentic` file family. Shopware adds the entry only when all of these are true:

- The `agentic` file family is enabled for the sales channel in the Administration.
- The sales channel resolves a base URL from one of its domains.
- The sales channel is of type API (headless).
- Since Shopware 6.7.18.0, the endpoint is switched on for the sales channel. See [Switching the endpoint on](#enable-the-endpoint). A sales channel with the endpoint off does not list an endpoint that would answer 404.

The generated entry looks like this:

```json
{
  "identifier": "urn:air:example.com:server:store-api-mcp",
  "displayName": "Shopware Store API MCP Server",
  "type": "application/mcp-server-card+json",
  "url": "https://example.com/store-api/_mcp",
  "tags": ["shopware", "store-api", "mcp"],
  "capabilities": ["shopware-store-api-context"]
}
```

Advertising and switching the endpoint on are separate. The catalogue entry follows the switch. But switching the endpoint on does not enable the `agentic` file family. To enable and override the templates, see [Agentic files](../../../guides/plugins/plugins/storefront/templates/agentic-files.md).

## Extending the Store API server

You register a Store API capability like its Admin API equivalent, but with its own service tags:

| Tag                                        | Registers                                                         |
| ------------------------------------------ | ----------------------------------------------------------------- |
| `shopware.store_api_mcp.tool`              | A tool on `/store-api/_mcp`                                       |
| `shopware.store_api_mcp.prompt`            | A prompt on `/store-api/_mcp`                                     |
| `shopware.store_api_mcp.resource`          | A resource on `/store-api/_mcp`                                   |
| `shopware.store_api_mcp.resource_template` | A resource template on `/store-api/_mcp`, since Shopware 6.7.18.0 |

Notes for extension developers:

- Use `StoreApiMcpContextProvider` to get the sales-channel context. There is no Admin API context and no `requirePrivilege()` equivalent.
- Assign a group with `#[McpToolGroup]` so clients can discover and enable your tools. The same grouping rules apply as for the Admin API. See [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).
- To register the same tool name for both scopes, you need two classes. The MCP SDK binds a tool to the class that has the `#[McpTool]` attribute. That is why core has separate Admin API and Store API discovery tool classes.
- `bin/console debug:mcp` lists the tools of both servers. To show only the Store API server, use `bin/console debug:mcp --scope=store-api`. For prompts and resources, use `bin/console debug:mcp --native`.
- Shopware assigns capabilities to the Store API server by their `shopware.store_api_mcp.*` tag. You don't need any namespace or directory configuration.
