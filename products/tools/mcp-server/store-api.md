---
nav:
  title: Store API MCP
  position: 75
meta:
  description: Shopware's Store API MCP server at /store-api/_mcp gives shopper-side agents sales-channel context, Store API authentication, and progressive tool discovery.
---

# Store API MCP

Next to the Admin API MCP server at `/api/_mcp`, Shopware exposes a second, sales-channel-facing MCP server at `/store-api/_mcp`. It runs in a Store API sales-channel context instead of an Admin API session, which makes it the endpoint for shopper-side agents: an AI client that browses a shop, resolves the current context, and works with the same data a storefront would see.

:::info Experimental
The Store API MCP server was introduced in Shopware 6.7.11.0 and, like the Admin API server, is experimental until Shopware 6.8. Tool names and payloads may still change.
:::

## Endpoint

| Property    | Value                              |
| ----------- | ---------------------------------- |
| Path        | `/store-api/_mcp`                  |
| Methods     | `GET`, `POST`, `DELETE`, `OPTIONS` |
| Transport   | Streamable HTTP transport          |
| Route scope | `store-api`                        |

`POST` carries the JSON-RPC messages, `GET` opens a stream for server-initiated messages such as `notifications/tools/list_changed`, and `DELETE` ends the MCP session and releases its state.

Since Shopware 6.7.17.0, a `DELETE` of an unknown session gets HTTP 404 instead of 200. A browser client must send an origin the shop accepts, see [Allowed origins](./configuration.md#allowed-origins).

If `symfony/mcp-bundle` is not installed, the endpoint answers with HTTP 404.

Since Shopware 6.7.18.0, the endpoint is switched off by default and has to be switched on per sales channel, see [Switching the endpoint on](#enable-the-endpoint).

## Switching the endpoint on {#enable-the-endpoint}

Since Shopware 6.7.18.0, `/store-api/_mcp` is off by default and is switched on per sales channel. The sales channel access key is not a secret, because headless frontends ship it to the browser. The merchant therefore decides for each sales channel whether agents may connect at all.

There are two ways to switch it on:

- **Administration:** Open the sales channel and use the switch "AI agent access (MCP)" in the "Status" card. The switch is shown for Storefront and Headless sales channels.
- **System config:** Set `core.mcp.storeApiEnabled`. A sales channel without its own value uses the value for all sales channels, so a value without a sales channel switches the endpoint on or off for the whole installation.

```bash
# switch the endpoint on for all sales channels
bin/console system:config:set --json core.mcp.storeApiEnabled true

# switch it off for one sales channel again
bin/console system:config:set --json --salesChannelId=<id> core.mcp.storeApiEnabled false
```

A sales channel that has the endpoint switched off answers every request with HTTP 404, whatever the method. That covers `initialize`, `tools/list`, `tools/call`, `server/discover`, and `DELETE`. The body is a JSON-RPC error, and the code of the failure is in `error.data.errorCode`:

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

Check `error.data.errorCode` to tell a switched off endpoint from other 404 answers, such as a missing `symfony/mcp-bundle`. Shopware checks the switch before the session ID, the rate limiter, and the protocol, so a request to a switched off sales channel creates no session and uses none of the rate limit. A request without a resolvable sales channel is treated as switched off.

## Authentication and authorization

The endpoint uses standard Store API authentication:

| Header             | Required | Purpose                                                                                        |
| ------------------ | -------- | ---------------------------------------------------------------------------------------------- |
| `sw-access-key`    | yes      | Sales channel access key, as for any other Store API route                                     |
| `sw-context-token` | no       | Continues an existing sales-channel context. Without it, Shopware creates an anonymous context |
| `Mcp-Session-Id`   | no       | Returned by `initialize`; required for session-scoped features such as toolsets                |

No customer login is required. Whether a customer is logged in only changes what the context reports and what the sales-channel context permits.

Authorization differs from the Admin API server in two important ways:

- **No Admin API ACL.** Access is bounded by the Store API and the current sales-channel context, not by ACL privileges.
- **No MCP allowlist.** The per-integration and per-user allowlists apply to the Admin API server only. Every tool registered for the Store API scope is reachable by every client that can authenticate against a sales channel that has the endpoint switched on.

Keep both in mind when you register your own Store API tools: the sales channel context is the entire security boundary, so each tool must validate its own input and scope its own data access.

## Progressive discovery

The Store API server uses the same progressive discovery flow as the Admin API server. A fresh connection advertises only the discovery tools; every other tool is deferred until its toolset is enabled or named in `?toolsets=`.

:::warning Behavior change
Since Shopware 6.7.14.0, a bare `tools/list` on `/store-api/_mcp` no longer returns the full catalogue. Even `shopware-store-api-context` is deferred behind the `store-api` toolset. Clients that expected the complete list must either follow the discovery flow or enable the toolset explicitly.
:::

Since Shopware 6.7.15.0, clients can also select toolsets in the connection URL, for example `/store-api/_mcp?toolsets=store-api`. The tools of the named toolsets are part of the first `tools/list`, without a `shopware-toolset-enable` call. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

The Store API server keeps its sessions in its own session store, separate from the Admin API server. An `Mcp-Session-Id` from `/api/_mcp` is not valid on `/store-api/_mcp`. See [Session store](./configuration.md#session-store).

The server advertises `instructions` during `initialize` that state the same thing:

> This MCP server exposes Store API capabilities. All operations run in the current sales-channel context and use Store API authentication headers. The advertised tool list is not the full catalogue: if no advertised tool matches the requested action, call shopware-tool-search first instead of assuming the action is unsupported, then find its toolset with shopware-toolsets-list and enable it with shopware-toolset-enable before you call the tool: most clients refuse a tool that is not advertised yet. Questions about this session itself, such as the sales channel, language or currency in use, or whether a customer is logged in, are answered by shopware-store-api-context in the store-api toolset; do not answer them without it. Read the resource template shopware://openapi/store/entity/{entity} for the Store API schema of an entity: the fields the Store API exposes with their types and allowed values.

On the stateless 2026-07-28 revision, the instructions tell the client to call a matched tool by name, or to reconnect with its toolset in `?toolsets=`, for example `?toolsets=store-api`. The last two sentences, about `shopware-store-api-context` and the resource template, are part of the instructions since Shopware 6.7.18.0.

## Tools

The discovery tools use the same names and parameters as on the Admin API — see [Discovery tools](./tools-reference.md#discovery-tools):

- `shopware-tool-search`
- `shopware-toolsets-list`
- `shopware-toolset-enable`

Core ships one domain tool:

### shopware-store-api-context

Reads the current sales-channel context for the session. It has no parameters and belongs to the `store-api` toolset.

Since Shopware 6.7.17.0, clients on protocol revision `2025-06-18` or later get the context as `structuredContent`, and the same object as plain JSON in the text block:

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
Clients on protocol revisions before `2025-06-18` get the object wrapped in the deprecated envelope, `{"success": true, "data": {...}}`, as the only text block. In 6.7.16.x, clients on `2025-06-18` or later got that envelope as text and the `data` object as `structuredContent`.
:::

If the request carries no resolvable sales-channel context, the tool returns `No Store API sales-channel context is available for this MCP request.`

Core registers no prompts for the Store API scope. It registers these resource templates:

- `shopware://tool-result/{id}`, since Shopware 6.7.16.0, serves tool results larger than 100 KB. Send the same `sw-context-token` on `resources/read` as on the tool call. A call without `sw-context-token` gets its result inline. See [Large tool results](./tools-reference.md#large-tool-results).
- `shopware://openapi/store/entity/{entity}`, since Shopware 6.7.18.0, serves the Store API OpenAPI schema of one entity, for example `shopware://openapi/store/entity/product`. It contains only the fields the Store API exposes, with their types, descriptions, and allowed values. Its name is `openapi-store-entity`.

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

`schemas` holds the OpenAPI component schemas of the entity, keyed by schema name. The template is not listed per entity in `resources/list`. Clients get the entity names through `completion/complete` on the `{entity}` argument, which filters by the typed prefix. Translation entities, entities whose name starts with `version`, and entities without a field the Store API exposes are not available. Reading one of them, or an unknown entity, fails with `No OpenAPI schema for entity "<entity>". It does not exist, the API does not expose it, or the caller may not read it.`

The Admin API endpoint has the counterpart `shopware://openapi/admin/entity/{entity}`, see [Resources](./tools-reference.md#resources).

## Sessions and rate limiting

MCP sessions live in the Store API server's own session store. Enabled toolsets are stored in the `mcp_toolset_session` table, which both endpoints share, including its daily cleanup task. See [Session store](./configuration.md#session-store). Toolset names are not namespaced per endpoint.

Sessions on this endpoint are not bound to a caller, unlike sessions on `/api/_mcp`.

Since Shopware 6.7.18.0, the endpoint serves the stateless 2026-07-28 revision by default, next to the handshake revisions. Set `shopware.mcp.protocol_era.store_api` to `legacy` to serve only the handshake revisions. On the stateless revision, clients select toolsets with `?toolsets=`, and the endpoint announces no list changes. It answers `subscriptions/listen` with the JSON-RPC error `-32601`. See [Protocol revisions](./configuration.md#protocol-revisions).

Rate limiting applies to sales channels that have the endpoint switched on and uses its own bucket, `mcp_store_api`: 120 requests per minute in a sliding window, keyed on the sales channel and context token, plus an additional per-client-IP limit with the same value. Before 6.7.16.0, the bucket used `time_backoff` with an additional limit of 600 requests per 10 minutes. The limits are deliberately tighter than the Admin API's, because a context token is cheap to rotate. See [Rate limiting](./configuration.md#rate-limiting).

## Advertising the endpoint

Headless and API sales channels can advertise the endpoint through the `agentic` file family, in `/.well-known/ai-catalog.json`. Shopware adds the entry only when all of the following are true:

- The `agentic` file family is enabled for the sales channel in the Administration.
- The sales channel resolves a base URL from one of its domains.
- The sales channel is of type API (headless).
- Since Shopware 6.7.18.0, the endpoint is switched on for the sales channel, see [Switching the endpoint on](#enable-the-endpoint). A sales channel that has it switched off does not list an endpoint that would answer 404.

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

Advertising is separate from switching the endpoint on: the catalogue entry follows the switch, but switching the endpoint on does not enable the `agentic` file family. See [Agentic files](../../../guides/plugins/plugins/storefront/templates/agentic-files.md) for how to enable and override the templates.

## Extending the Store API server

Registering a Store API capability works like the Admin API equivalent, but with its own service tags:

| Tag                                        | Registers                                                         |
| ------------------------------------------ | ----------------------------------------------------------------- |
| `shopware.store_api_mcp.tool`              | A tool on `/store-api/_mcp`                                       |
| `shopware.store_api_mcp.prompt`            | A prompt on `/store-api/_mcp`                                     |
| `shopware.store_api_mcp.resource`          | A resource on `/store-api/_mcp`                                   |
| `shopware.store_api_mcp.resource_template` | A resource template on `/store-api/_mcp`, since Shopware 6.7.18.0 |

Notes for extension developers:

- Use `StoreApiMcpContextProvider` to obtain the sales-channel context. There is no Admin API context and no `requirePrivilege()` equivalent.
- Assign a group with `#[McpToolGroup]` so clients can discover and enable your tools — the same grouping rules apply as for the Admin API. See [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).
- Registering the same tool name for both scopes requires two classes. The MCP SDK binds a tool to the class that carries the `#[McpTool]` attribute, which is why core has separate Admin API and Store API discovery tool classes.
- `bin/console debug:mcp` lists the tools of both servers. Use `bin/console debug:mcp --scope=store-api` to show only the Store API server, and `bin/console debug:mcp --native` for prompts and resources.
- Capabilities are assigned to the Store API server by their `shopware.store_api_mcp.*` tag. No namespace or directory configuration is required.
