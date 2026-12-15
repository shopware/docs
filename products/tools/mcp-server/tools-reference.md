---
nav:
  title: Tools Reference
  position: 70
meta:
  description: The Shopware MCP server reference documents tool discovery, toolsets, parameters, ACL requirements, dry-run behavior, resources, and system prompts.
---

# Tools Reference

This page documents all built-in tools, resources, and the system prompt provided by Shopware's MCP server.

## Response format

Every tool call returns a standard MCP `CallToolResult`. Its format depends on the protocol revision the client negotiated.

### Clients on 2025-06-18 and later

These clients get the MCP format:

- **Text blocks:** The first text block is the result data as plain JSON, or the error message for a failed call. The summary, if the tool sends one, and the metadata (`{"_meta": …}`) follow as text blocks of their own. A failed call sends its details (`{"details": …}`) after the message.
- **`structuredContent`** holds the data, so clients don't need to parse JSON out of the text. When the result has metadata for the model, such as `dryRun`, `total`, or a summary, `structuredContent` carries it under the reserved key `_meta`: next to the keys of an object, or as `{"result": …, "_meta": …}` for a list or a scalar, on every revision. Without such metadata, a list or a scalar is wrapped as `{"result": …}` on 2025-06-18 and 2025-11-25, which only allow an object. On 2026-07-28, it is sent as is, without the wrapper. A tool that declares an `outputSchema` gets exactly its data in `structuredContent`.
- **`isError`** is `true` for a failed call. `structuredContent.error` then has `code`, `message`, and, if present, `details`.
- **`_meta`** holds every metadata key with the prefix `shopware/`, such as `_meta["shopware/total"]`, and `_meta["shopware/generatedAt"]` with the time the result was created.

```json
{
  "content": [
    {"type": "text", "text": "[{\"id\":\"…\",\"orderNumber\":\"10001\"}]"},
    {"type": "text", "text": "{\"_meta\":{\"total\":1,\"page\":1,\"limit\":25}}"}
  ],
  "isError": false,
  "structuredContent": {"result": [{"id": "…", "orderNumber": "10001"}], "_meta": {"total": 1, "page": 1, "limit": 25}},
  "_meta": {"shopware/total": 1, "shopware/page": 1, "shopware/limit": 25, "shopware/generatedAt": "2026-12-01T10:00:00+00:00"}
}
```

A failed call:

```json
{
  "content": [{"type": "text", "text": "Missing privilege: order:read"}],
  "isError": true,
  "structuredContent": {"error": {"code": "missing_privilege", "message": "Missing privilege: order:read"}},
  "_meta": {"shopware/generatedAt": "2026-12-01T10:00:00+00:00"}
}
```

Integrations that parse `success` out of `content[0].text` have to read `isError` and `structuredContent` instead, or negotiate an older revision.

### Clients on 2024-11-05 and 2025-03-26

These clients get the legacy envelope as the only text block, unchanged. They also get `isError` and `_meta["shopware/generatedAt"]`, but no `structuredContent`, because 2025-06-18 introduced it.

```json
{"success": true, "data": [], "_meta": {"total": 42, "page": 1, "limit": 25}}
```

```json
{"success": false, "error": "Human-readable message telling the agent what to do next", "code": "tool_error"}
```

The `_meta` field is optional and used for pagination context, dry-run status, and sales channel scope. The envelope is deprecated as a wire format. It is kept for these clients and is not removed in 6.8.0.

### Error codes

The error `code` is stable and one of `tool_error`, `missing_privilege`, `invalid_arguments`, or `not_found`. It is in `structuredContent.error.code`, and in the `code` of the legacy envelope.

`shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-entity-upsert`, `shopware-entity-delete`, and `shopware-theme-config` describe each parameter in their `inputSchema`. Parameters that take a JSON-encoded string, such as `criteria` or `aggregations`, state whether an object or an array is expected and include an example.

When `shopware-entity-search`, `shopware-entity-read`, or `shopware-entity-aggregate` receives criteria or aggregations it cannot parse, the error message names every rejected element by its JSON pointer. The code is `invalid_arguments`:

```text
Invalid criteria: /aggregations/0/avg/field: The aggregation should contain a "field".
```

Correct the named element and call the tool again.

::: info Before Shopware 6.7.17.0
The format depended on the `v6.8.0.0` feature flag, not on the protocol revision. Every client got the legacy envelope as the first text block. Since 6.7.16.0, clients on 2025-06-18 and later also got `structuredContent`, and only the feature flag switched the text to the plain data. See [Upgrading to 6.7.17.0](./configuration.md#upgrading-to-shopware-6-7-17-0).
:::

## Discovery tools

With core alone, a fresh MCP session advertises only the three discovery tools below; every other core tool becomes visible when its toolset is enabled for the session. The `discovery` group is reserved for these three tools. Starting with Shopware 6.7.16.0, a plugin or bundle tool that declares `#[McpToolGroup('discovery')]` is moved to the `other` toolset. It stays callable and can be enabled, but it is not advertised from the start. To show tools on the first `tools/list`, connect with [`?toolsets=<group>`](./getting-started.md#select-toolsets-when-connecting). See [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).

### shopware-tool-search

Search the tool catalogue using a free-text query. The search covers every registered tool, including tools that are not currently advertised, and drops everything the effective allowlist does not permit.

| Name         | Type   | Required | Default | Description                                              |
| ------------ | ------ | -------- | ------- | -------------------------------------------------------- |
| `query`      | string | yes      | —       | Free-text search query, such as `upload a product image` |
| `maxResults` | int    | no       | 3       | Maximum number of results, capped at 20                  |

Each result contains the complete `tool` definition, a `score`, and `matchedIn` — the places the query matched, such as `name:prefix`, `description`, or `parameter`. The `_meta` field reports the echoed `query`, the number of `totalCandidates` considered, and a `usage` hint describing the next step.

Matches below an internal relevance threshold are discarded, so receiving fewer results than `maxResults` — or none at all — is normal for a vague query. Out-of-range `maxResults` values are clamped rather than rejected.

Some clients can call a returned tool definition directly. Otherwise, find and enable its toolset before calling it. On the stateless 2026-07-28 revision, each result also names its `toolset`, which the client puts into `?toolsets=`.

### shopware-toolsets-list

List toolsets available to the current user or integration. Each entry contains the toolset `name`, `title`, `description`, `tools` (the tool names it contains), and `enabled` — whether it is already active for the current session. A toolset whose tools are all denied by the allowlist is not listed at all.

This tool has no parameters. A toolset named in [`?toolsets`](./getting-started.md#select-toolsets-when-connecting) reports `enabled: true` as well. Without an `Mcp-Session-Id` header, only those do. On the stateless 2026-07-28 revision, the tool is not advertised and answers a direct call with an error that points to `?toolsets=`.

### shopware-toolset-enable

Enable one toolset for the current MCP session.

| Name      | Type   | Required | Description                                       |
| --------- | ------ | -------- | ------------------------------------------------- |
| `toolset` | string | yes      | Toolset name returned by `shopware-toolsets-list` |

Enable one toolset per call. There is no counterpart for disabling a toolset, and enabling the same toolset twice is a no-op. The call needs an active MCP session. Since 6.7.17.0, a call without one, or on the stateless 2026-07-28 revision, fails with a message that starts with `shopware-toolset-enable is not available on protocol revision 2026-07-28` and points to `?toolsets=`. Before 6.7.17.0, a call without a session failed with `Cannot enable an MCP toolset without an active MCP session.` On the stateless revision, `shopware-toolsets-list` and `shopware-toolset-enable` are not advertised, see [Protocol revisions](./configuration.md#protocol-revisions). An unknown or non-visible name fails with `Unknown MCP toolset "<name>". Call shopware-toolsets-list first to list available toolsets.`

The response sets `_meta.listChanged` to `true` and Shopware emits `notifications/tools/list_changed`. Clients that do not refresh automatically must request `tools/list` again. Enabling a toolset does not grant permission to call its tools; the effective MCP allowlist remains the security boundary.

For clients that never refresh `tools/list`, name the toolsets in the connection URL instead, for example `/api/_mcp?toolsets=entity,order`. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

## Toolsets

Every tool belongs to exactly one group, and every group except `discovery` becomes a toolset that a client can enable. Core ships these toolsets:

| Toolset         | Title               | Tools                                                                                                                                                       |
| --------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entity`        | Entity tools        | `shopware-entity-schema`, `shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-entity-upsert`, `shopware-entity-delete` |
| `system-config` | System config tools | `shopware-system-config-read`, `shopware-system-config-write`                                                                                               |
| `media`         | Media tools         | `shopware-media-upload`                                                                                                                                     |
| `order`         | Order tools         | `shopware-order-state`                                                                                                                                      |
| `theme`         | Theme tools         | `shopware-theme-config` (Storefront bundle)                                                                                                                 |
| `store-api`     | Store api tools     | `shopware-store-api-context` — [Store API endpoint](./store-api.md) only                                                                                    |

The `discovery` group holds `shopware-tool-search`, `shopware-toolsets-list`, and `shopware-toolset-enable`. It is always advertised and never appears in `shopware-toolsets-list`, so it cannot be enabled or disabled. No other tool can join this group.

Titles are generated from the group name: `#[McpToolGroup('swag-my-plugin')]` produces the title "Swag my plugin tools". Extensions cannot override the generated title, so choose the group name accordingly.

Since 6.7.17.0, every core toolset has a description that tells a model which tasks it fits. `shopware-toolsets-list` and `shopware-toolset-enable` return it. A toolset without a description gets the generated `Tools explicitly assigned to the "<group>" MCP tool group.` When the allowlist hides some tools of a toolset, the toolset gets the generated description as well, so a model is not sent to it for a tool it cannot call. Extensions set a description with `#[McpToolGroup]`, see [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).

## Large tool results

A tool result larger than about 100 KB of data is not returned inline. Shopware stores it and returns a link to a `shopware://tool-result/…` URI instead, which the client reads with `resources/read` through the matching resource template. This applies on both endpoints.

The result renderer makes this decision for every tool result in the `{"success": …}` envelope or returned as a `McpToolResult`: core tools, plugin and bundle tools, including those that build the envelope string by hand, and app tools. A result that is not in the envelope, such as plain text, is never stored. On 2025-06-18 and later, a tool that declares an `outputSchema` is never stored either, because a link carries no `structuredContent` that could match the schema. Such a tool has to keep its results small itself.

The limit applies to the rendered result, the text blocks plus `structuredContent`, and is set so that results are stored from about 100 KB of data. How the link reaches the client depends on the protocol revision:

- **2025-06-18 and later:** a `resource_link` content block. `resources/read` returns the plain data. Metadata such as `total` comes with the link in the tool result.
- **Before 2025-06-18:** `_meta.resourceUri` in the envelope. `resources/read` returns the `{"success": true, "data": …}` envelope.

The linked result keeps the tool's summary, cut at 2,000 bytes, and its metadata up to 10 KB. It also keeps the tool's own links: the `McpToolResultLink` entries a tool adds to its `McpToolResult`, sent as `resource_link` blocks next to the link to the stored result. Up to 20 of them, and up to 10 KB in total, are kept. The number of dropped links is in `_meta.omittedLinkCount`. Larger metadata values are named in `_meta.omittedMeta`. On 2025-06-18 and later, these values cannot be fetched, because the stored result holds only the data. Put large values into the data instead.

The URI is a signed pointer for the caller and expires after one hour. `_meta["shopware/expiresAt"]` holds the expiry, and `_meta.expiresAt` in the envelope. Read it on the same endpoint as the same caller:

- On `/api/_mcp`, the same integration or user.
- On `/store-api/_mcp`, the same sales channel and `sw-context-token`. A Store API call without `sw-context-token` gets its result inline, because no later request could read it back.

The read works on any later request of that caller, with or without an MCP session. Any other caller gets `Tool result "<id>" not found. It may have expired or been stored by another caller.`

The link stops working after one hour, but the stored row stays in the database until it is cleaned up. Stored results are deleted when the client ends its session with `DELETE`, and otherwise by the hourly `mcp_tool_result_cache.cleanup` scheduled task after `shopware.mcp.tool_result_cache_ttl` seconds, 24 hours by default. The setting only controls how long the data is kept, not how long the link works. See [Configuration](./configuration.md#shopware-mcp-configuration).

::: info Before Shopware 6.7.17.0
Only results built with `McpToolResponse::success()` were stored, and app tool results were never stored. Before 6.7.16.0, links were bound to the MCP session and did not expire, results were only removed when the session ended, and the Store API endpoint could not read its links back. See [Upgrading to 6.7.16.0](./configuration.md#upgrading-to-shopware-6-7-16-0).
:::

## Dry-run behavior

All write tools default to `dryRun=true`. In dry-run mode:

- Changes are validated and previewed but **not persisted**
- A database transaction is opened, the operation runs, then the transaction is rolled back
- Flow Builder actions are suppressed (`SKIP_TRIGGER_FLOW`)
- The response shows what would have happened

Pass `dryRun=false` explicitly to commit the change.

## Tool annotations

Since Shopware 6.7.17.0, the core tools on both endpoints send the tool annotations of the MCP specification in `tools/list` and in `shopware-tool-search` results. MCP clients use them to decide when to ask the user before a call:

- **`readOnlyHint: true`:** `shopware-tool-search`, `shopware-toolsets-list`, `shopware-entity-schema`, `shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-system-config-read`, and `shopware-store-api-context`.
- **`destructiveHint: true`:** `shopware-entity-upsert`, `shopware-entity-delete`, `shopware-system-config-write`, `shopware-order-state`, `shopware-media-upload`, and `shopware-theme-config`.
- **Neither:** `shopware-toolset-enable`, which only changes the tool list of the session.

Clients that honor the hints may run the read tools without asking, and ask before the destructive tools. `shopware-theme-config` is marked destructive for both of its actions. Plugin and bundle tools declare the same hints with the `annotations` argument of `#[McpTool]`, see [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class).

## Tool dependency graph

When you enable a tool in the integration's tool allowlist, its declared dependencies are automatically included:

| Tool                           | Depends on                    |
| ------------------------------ | ----------------------------- |
| `shopware-entity-read`         | `shopware-entity-schema`      |
| `shopware-entity-search`       | `shopware-entity-schema`      |
| `shopware-entity-aggregate`    | `shopware-entity-schema`      |
| `shopware-entity-upsert`       | `shopware-entity-schema`      |
| `shopware-entity-delete`       | `shopware-entity-search`      |
| `shopware-system-config-write` | `shopware-system-config-read` |

## Read Tools

The entity tools below belong to the `entity` toolset, `shopware-system-config-read` to `system-config`. Enable the toolset before calling them.

### shopware-entity-schema

Get the field and association schema of any Shopware entity. Use this first to discover field names and types before building search criteria.

**Parameters:**

| Name     | Type   | Required | Description                                        |
| -------- | ------ | -------- | -------------------------------------------------- |
| `entity` | string | yes      | Entity name (e.g., `product`, `order`, `customer`) |

**Example:**

```json
{"entity": "product"}
```

The response contains `entity`, `fields` with `name`, `type`, and `required`, and `associations` with `name`, `type`, and `entity`. For a many-to-many association, `entity` is the target entity, such as `category`. Starting with Shopware 6.7.16.0, `mappingEntity` names the mapping entity, such as `product_category`, which `shopware-entity-delete` uses to remove a link. Before 6.7.16.0, `entity` named the mapping entity for many-to-many associations.

**ACL:** None (schema introspection only).

### shopware-entity-search

Search, list, and page through records of any entity type, such as orders, products, customers, or categories, using Admin API criteria. Returns entity rows with pagination metadata. Use `criteria.sort` for requests such as "the last 10 orders". Does **not** return aggregation results; use `shopware-entity-aggregate` for counts, averages, and other metrics.

**Response optimization:** When no `includes` are specified in the criteria, responses are automatically trimmed to scalar fields and explicitly requested associations. This strips thumbnails, extensions, and translated duplicates, keeping responses well within the 100 KB limit.

**Parameters:**

| Name       | Type   | Required | Default | Description                                      |
| ---------- | ------ | -------- | ------- | ------------------------------------------------ |
| `entity`   | string | yes      | —       | Entity name                                      |
| `criteria` | string | no       | `{}`    | JSON criteria object                             |
| `limit`    | int    | no       | 25      | Results per page, up to `shopware.api.max_limit` |
| `page`     | int    | no       | 1       | Page number                                      |
| `term`     | string | no       | —       | Full-text search term                            |

**Criteria supports:** `filter`, `sort`, `limit`, `page`, `associations`, `includes`, `fields`, `ids`, `term`, `query`, `post-filter`, `grouping`, `total-count-mode`. A `limit` inside the criteria JSON takes precedence over the top-level `limit`. The top-level `page` replaces the criteria page when it is greater than 1, and a non-empty top-level `term` replaces the criteria term.

**Pagination:** The response `_meta` block always includes `total`, `page`, and `limit`. Iterate by incrementing `page` until `page * limit >= total`.

**Examples:**

```json
{"entity": "product", "term": "shirt", "limit": 5}
```

```json
{"entity": "product", "criteria": "{\"filter\": [{\"type\": \"range\", \"field\": \"stock\", \"parameters\": {\"lte\": 5}}], \"sort\": [{\"field\": \"stock\", \"order\": \"ASC\"}]}"}
```

**ACL:** `{entity}:read`

### shopware-entity-aggregate

Run aggregations over any entity without fetching records. Always returns zero entity rows (`limit: 0` internally), so the response size is bounded regardless of dataset size.

Use this instead of `shopware-entity-search` when you need counts, averages, sums, or bucket distributions. Mixing entity rows with aggregations in a single response could exceed the 100 KB limit.

**Parameters:**

| Name           | Type   | Required | Default | Description                                                                                                                                                                                                                                           |
| -------------- | ------ | -------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entity`       | string | yes      | —       | Entity name                                                                                                                                                                                                                                           |
| `aggregations` | string | yes      | —       | JSON array of aggregation definitions. Each element needs `name` and `type`, and every type except `filter` also needs `field`. A `filter` element takes `filter` and a nested `aggregation` instead. A single object instead of an array is rejected |
| `filters`      | string | no       | `[]`    | JSON array of filter definitions narrowing what is aggregated                                                                                                                                                                                         |

**Supported aggregation types:** `avg`, `sum`, `min`, `max`, `stats`, `count`, `terms`, `histogram` (a date histogram with `interval`), `range`, `filter`, `entity`

**Response:** The data is `{"aggregations": {"<name>": {...}}}`. In the legacy envelope: `{"success": true, "data": {"aggregations": {"<name>": {...}}}}`.

**Examples:**

```json
{"entity": "order", "aggregations": "[{\"type\": \"avg\", \"name\": \"avgOrderValue\", \"field\": \"amountTotal\"}]"}
```

```json
{
  "entity": "newsletter_recipient",
  "aggregations": "[{\"type\": \"count\", \"name\": \"total\", \"field\": \"id\"}]",
  "filters": "[{\"type\": \"equals\", \"field\": \"status\", \"value\": \"optIn\"}]"
}
```

**ACL:** `{entity}:read`

### shopware-entity-read

Read a single entity by its UUID. Use when you already have an entity ID; for searching by other fields, use `shopware-entity-search`.

**Parameters:**

| Name       | Type   | Required | Description                    |
| ---------- | ------ | -------- | ------------------------------ |
| `entity`   | string | yes      | Entity name                    |
| `id`       | string | yes      | Entity UUID                    |
| `criteria` | string | no       | JSON criteria for associations |

**ACL:** `{entity}:read`

### shopware-system-config-read

Read system configuration values. Pass a domain prefix to retrieve all keys under it, or a full key for a single value.

**Parameters:**

| Name             | Type   | Required | Description                                        |
| ---------------- | ------ | -------- | -------------------------------------------------- |
| `key`            | string | yes      | Config key or domain prefix (e.g., `core.listing`) |
| `salesChannelId` | string | no       | Scope the read to a specific sales channel         |

**ACL:** `system_config:read`

## Write Tools

Most write tools default to `dryRun=true`. Always preview before committing. `shopware-media-upload` is the exception — it performs the upload immediately and has no dry-run mode.

These tools are spread across the `entity`, `system-config`, `order`, and `media` toolsets. Enable the toolset before calling them.

### shopware-entity-upsert

Create or update entity data. Use `shopware-entity-schema` to discover required fields first.

ACL is checked per item: payloads **without** an `id` require `{entity}:create`; payloads **with** an `id` require `{entity}:update`. An integration with only one privilege can use the tool for that subset.

**Parameters:**

| Name      | Type   | Required | Default | Description                                                                   |
| --------- | ------ | -------- | ------- | ----------------------------------------------------------------------------- |
| `entity`  | string | yes      | —       | Entity name                                                                   |
| `payload` | string | yes      | —       | JSON object or array of objects. Omit `id` to create; include `id` to update. |
| `dryRun`  | bool   | no       | `true`  | Preview without persisting                                                    |

Upsert can only add many-to-many links, such as product categories. A `remove` or `delete` flag inside `categories` is written to the category itself. To remove a link, use `shopware-entity-delete` on the mapping entity.

**ACL:** `{entity}:create` and/or `{entity}:update`

### shopware-entity-delete

Delete entities by their UUIDs. Returns a cascade impact preview in dry-run mode.

Starting with Shopware 6.7.16.0, the tool also removes a many-to-many link without deleting either side. Delete the row of the mapping entity, such as `product_category` or `product_property`. `shopware-entity-schema` names it as `mappingEntity`.

**Parameters:**

| Name     | Type   | Required | Default | Description                                                                                                                                                                |
| -------- | ------ | -------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entity` | string | yes      | —       | Entity name, or a mapping entity such as `product_category`                                                                                                                |
| `ids`    | string | yes      | —       | JSON array of UUIDs, or a comma-separated list. For a mapping entity, a JSON array of objects that name every key field, such as `[{"productId": "…", "categoryId": "…"}]` |
| `dryRun` | bool   | no       | `true`  | Preview cascade effects                                                                                                                                                    |

Each response entry contains `entity`, `ids`, and `operation`. `operation` is `delete` for deleted rows and `update` for the entities whose links changed. If only some rows don't exist, their keys are listed in `_meta.notFound`. If none exist, the call fails with `Nothing was deleted, none of these rows exist: […]`.

**Example:** Remove a product from a category.

```json
{"entity": "product_category", "ids": "[{\"productId\": \"<product-id>\", \"categoryId\": \"<category-id>\"}]", "dryRun": true}
```

**ACL:** `{entity}:delete`, for a mapping entity such as `product_category:delete`

### shopware-system-config-write

Update a system configuration value. Shows a before/after diff in dry-run mode.

:::warning Sensitive values
`system_config` can contain SMTP credentials, payment API keys, and other sensitive data. Restrict this tool's access accordingly.
:::

**Parameters:**

| Name             | Type   | Required | Default | Description                                |
| ---------------- | ------ | -------- | ------- | ------------------------------------------ |
| `key`            | string | yes      | —       | Full config key                            |
| `value`          | string | yes      | —       | New value (JSON-encoded for complex types) |
| `salesChannelId` | string | no       | —       | Scope to a sales channel                   |
| `dryRun`         | bool   | no       | `true`  | Preview the diff                           |

**ACL:** `system_config:update`

### shopware-order-state

Change the state of an order, its transactions, and/or its deliveries in one call. Provide at least one action parameter. See the `shopware://state-machines` resource for valid actions per state machine.

**Parameters:**

| Name                | Type   | Required | Default | Description                                                            |
| ------------------- | ------ | -------- | ------- | ---------------------------------------------------------------------- |
| `orderNumber`       | string | one of   | —       | Order number (e.g., `10001`). Mutually exclusive with `orderId`        |
| `orderId`           | string | one of   | —       | Order UUID. Mutually exclusive with `orderNumber`                      |
| `orderAction`       | string | no       | —       | Action for the order (e.g., `cancel`, `process`, `complete`, `reopen`) |
| `transactionAction` | string | no       | —       | Action for all transactions (e.g., `cancel`, `paid`, `refund`)         |
| `deliveryAction`    | string | no       | —       | Action for all deliveries (e.g., `cancel`, `ship`, `retour`, `reopen`) |
| `dryRun`            | bool   | no       | `true`  | Preview transitions without executing                                  |

**ACL:** `order:read` always; `order:update`, `order_transaction:update`, `order_delivery:update` per action on commit.

**Examples:**

```json
{"orderNumber": "10001", "deliveryAction": "ship", "dryRun": true}
```

```json
{"orderNumber": "10001", "orderAction": "cancel", "transactionAction": "refund", "deliveryAction": "cancel", "dryRun": false}
```

### shopware-media-upload

Upload a media file from a public URL. Optionally, assign it as the product's cover image.

**Parameters:**

| Name            | Type   | Required | Description                                                          |
| --------------- | ------ | -------- | -------------------------------------------------------------------- |
| `url`           | string | yes      | Public URL of the file to download                                   |
| `fileName`      | string | no       | Desired file name (defaults to basename of URL)                      |
| `mediaFolderId` | string | no       | UUID of the media folder                                             |
| `productId`     | string | no       | If provided, assigns the uploaded media as the product's cover image |

**ACL:** `media:create`; additionally `product:update` when `productId` is provided.

## Storefront Bundle Tools

Registered by the Storefront bundle in the `theme` toolset.

### shopware-theme-config

Read or update the theme configuration for a sales channel. Manages brand colors, logos, and fonts. This tool lives in the Storefront bundle and depends on `ThemeService`.

**Parameters:**

| Name             | Type   | Required                   | Default | Description                                                                                                                                                                                                                            |
| ---------------- | ------ | -------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `salesChannelId` | string | yes (validated at runtime) | `""`    | Sales channel UUID, or its name as shown in the Administration, such as "Storefront". Optional in the JSON schema, so agents do not refuse the call when the user has not provided one; the tool returns an actionable error if empty. |
| `action`         | string | no                         | `"get"` | `get` or `update`                                                                                                                                                                                                                      |
| `config`         | string | no                         | `"{}"`  | For `update`: JSON key-value pairs, e.g., `{"sw-color-brand-primary": {"value": "#0000ff"}}`                                                                                                                                           |
| `dryRun`         | bool   | no                         | `true`  | For `update`: preview without persisting                                                                                                                                                                                               |

**ACL:** `theme:read` for `get`; `theme:update` for `update`.

## Resources

Resources are static reference data available via MCP resource URIs. They require no tool call and do not consume tool-call budget.

| URI                           | Description                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `shopware://entities`         | All registered entity names                                                                                  |
| `shopware://sales-channels`   | All sales channels with IDs, names, types, and domains                                                       |
| `shopware://currencies`       | All currencies with ISO codes, symbols, and factors                                                          |
| `shopware://languages`        | All languages with locale codes                                                                              |
| `shopware://state-machines`   | All state machines with states and valid transitions                                                         |
| `shopware://business-events`  | All events that can trigger flows                                                                            |
| `shopware://flow-actions`     | All flow actions available in Flow Builder                                                                   |
| `shopware://extensions`       | Active plugins and bundles with additional MCP tools, including tool prefix and install command              |
| `shopware://tool-result/{id}` | Resource template for a stored tool result larger than 100 KB, see [Large tool results](#large-tool-results) |

## Prompts

### shopware-context

The system prompts that explain how to work with the Shopware MCP server. It covers:

- Core entity relationships (product, order, customer, category)
- How to use the DAL criteria format
- Available tools grouped by purpose
- Common multi-step workflows as recipes
- Error recovery guidance
- Best practices (use `shopware-entity-schema` first, use `dryRun`, use `includes`)

Clients can request this prompt to initialize an AI session with Shopware domain knowledge.
