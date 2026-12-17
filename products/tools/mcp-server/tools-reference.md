---
nav:
  title: Tools Reference
  position: 70
meta:
  description: The Shopware MCP server reference documents tool discovery, toolsets, parameters, ACL requirements, dry-run behavior, resources, and system prompts.
---

# Tools Reference

This page lists all built-in tools and resources of Shopware's MCP server, and its system prompt.

## Response format

Every tool call returns a standard MCP `CallToolResult`. Its format depends on the protocol revision the client negotiated.

### Clients on 2025-06-18 and later

These clients get the MCP format:

- **Text blocks:** The first text block holds the result data as plain JSON. For a failed call, it holds the error message instead. The summary (if the tool sends one) and the metadata (`{"_meta": …}`) follow, each in its own text block. A failed call sends its details (`{"details": …}`) after the message.
- **`structuredContent`** holds the data, so clients don't need to parse JSON out of the text:
  - When the result has metadata for the model (for example `dryRun`, `total` or a summary), it goes under the reserved key `_meta` on every revision. For an object, `_meta` sits next to the object's keys. For a list or a scalar, the shape is `{"result": …, "_meta": …}`.
  - Without such metadata, a list or a scalar is wrapped as `{"result": …}` on 2025-06-18 and 2025-11-25, because these revisions only allow an object. On 2026-07-28, it is sent as is, without the wrapper.
  - A tool that declares an `outputSchema` gets exactly its data in `structuredContent`.
- **`isError`** is `true` for a failed call. `structuredContent.error` then has `code` and `message`. Since 6.7.18.0, it also has `pointer` and `recordIndex` when the failure is tied to a field or a record (see [Error codes](#error-codes)). `details` is left out when empty.
- **`_meta`** holds every metadata key with the prefix `shopware/`, for example `_meta["shopware/total"]`. `_meta["shopware/generatedAt"]` holds the time the result was created.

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
  "content": [
    {"type": "text", "text": "Missing privilege: order:read"},
    {"type": "text", "text": "{\"details\":{\"privileges\":[\"order:read\"]}}"}
  ],
  "isError": true,
  "structuredContent": {"error": {"code": "missing_privilege", "message": "Missing privilege: order:read", "details": {"privileges": ["order:read"]}}},
  "_meta": {"shopware/generatedAt": "2026-12-01T10:00:00+00:00"}
}
```

If your integration parses `success` out of `content[0].text`, read `isError` and `structuredContent` instead, or negotiate an older revision.

### Clients on 2024-11-05 and 2025-03-26

These clients get the legacy envelope, unchanged, as the only text block. They also get `isError` and `_meta["shopware/generatedAt"]`. They get no `structuredContent`, because 2025-06-18 introduced it.

```json
{"success": true, "data": [], "_meta": {"total": 42, "page": 1, "limit": 25}}
```

```json
{"success": false, "error": "Human-readable message telling the agent what to do next", "code": "tool_error"}
```

Since 6.7.18.0, a failure envelope also carries `pointer`, `recordIndex` and `details` when they are set. They mean the same as in `structuredContent.error`:

```json
{"success": false, "error": "record 1, /name: This value should not be blank.", "code": "required_field_missing", "pointer": "/name", "recordIndex": 1}
```

The optional `_meta` field carries pagination context, dry-run status and sales channel scope. The envelope is deprecated as a wire format. Shopware keeps it for these clients and does not remove it in 6.8.0.

### Error codes

Match on the error `code`: it is stable, while the message can change. You find it in `structuredContent.error.code`, or in the `code` of the legacy envelope.

| Code                     | Meaning                                                                                                                                                                                 | `pointer`  | `recordIndex` |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------- |
| `tool_error`             | Generic failure of a tool, with its message. For a Shopware exception with a client status code, `details.errorCode` holds its error code.                                              | no         | no            |
| `invalid_arguments`      | The arguments of the call are wrong: malformed JSON, an unknown entity, or invalid criteria. For an unknown entity, `details.suggestion` names the entity the caller most likely meant. | no         | no            |
| `not_found`              | A record, such as an order to read or the rows to delete, does not exist.                                                                                                               | no         | no            |
| `missing_privilege`      | The caller lacks a privilege. The message lists it, and `details.privileges` when the privileges are known.                                                                             | no         | no            |
| `validation_failed`      | A value violates a constraint of the field, for example a wrong type, or the DAL rejects the field.                                                                                     | yes        | yes           |
| `required_field_missing` | A required field is missing or blank.                                                                                                                                                   | when known | when known    |
| `unknown_field`          | The payload has a key the entity does not have. `details.suggestion` names the closest writable field when there is one.                                                                | yes        | yes           |
| `read_only_field`        | The payload sets a field that cannot be written. `details.reason` is `write_protected`, `computed`, `runtime`, or `timestamp`.                                                          | yes        | yes           |
| `reference_not_found`    | A field references a record that does not exist.                                                                                                                                        | no         | no            |
| `duplicate_value`        | A value that has to be unique exists already.                                                                                                                                           | no         | no            |
| `delete_restricted`      | The record cannot be deleted because other records use it. `details.usages` lists them when the DAL knows them.                                                                         | no         | no            |
| `write_failed`           | A write failed for several reasons at once, or for a database constraint of no known kind.                                                                                              | no         | no            |
| `internal_error`         | An unexpected exception. The message names no cause; the exception is in the server log.                                                                                                | no         | no            |
| `app_error`              | The app behind an app tool answered with a non-2xx status or an empty body, could not be reached, or its internal-path call threw.                                                      | no         | no            |

Before 6.7.18.0, the code was one of `tool_error`, `missing_privilege`, `invalid_arguments`, or `not_found`.

**Pointer and record index:**

- `recordIndex` is the position of the record in the payload of the write, starting at 0. A write of one object is a batch of one, so its record index is 0.
- `pointer` is a JSON pointer into that record, for example `/taxRate`, `/manufacturer/name` or `/translations/en-GB/name`.
- The message starts with both, as in `record 1, /name: This value should not be blank.`
- A failure that the database reports (for example a missing reference or a duplicate value) names the field in the message. It has no `pointer` and no `recordIndex`.
- `shopware-entity-sync` counts the records across all operations of the call. It names the operation in `details.operation`.

**Several failures in one write:** A write that fails for several fields or records returns one error with the code `write_failed`. `details.violations` lists every failure. Each entry has its own `code`, `message`, `pointer` and `recordIndex`, plus the entries of its own details (for example `suggestion`, `reason` or the `usages` of `delete_restricted`). At most 50 violations are listed. When there are more, `details.totalViolations` holds the count. A single failure is the error itself, without `details.violations`.

```json
{
  "error": {
    "code": "write_failed",
    "message": "2 errors while writing: 1. record 0, /name: This value should not be blank. 2. record 1, /taxRate: This value should be of type numeric.",
    "details": {
      "violations": [
        {"code": "required_field_missing", "message": "record 0, /name: This value should not be blank.", "pointer": "/name", "recordIndex": 0},
        {"code": "validation_failed", "message": "record 1, /taxRate: This value should be of type numeric.", "pointer": "/taxRate", "recordIndex": 1}
      ]
    }
  }
}
```

**What never reaches the client:** The message of a database exception names tables, columns and values, so Shopware never sends it. Instead, it describes a database constraint by its kind, for example `duplicate_value` with `A record with the same value already exists.`

Since 6.7.18.0, an exception that a tool does not handle no longer ends as a JSON-RPC `-32603` error. It becomes a failed tool result with a code. For an exception of no known kind, that is `internal_error` with the message `The tool failed unexpectedly. The cause is in the server log, not in this message.` Shopware logs the exception on the `mcp` log channel.

`shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-entity-upsert`, `shopware-entity-delete` and `shopware-theme-config` describe each parameter in their `inputSchema`. Some parameters take a JSON-encoded string, for example `criteria` or `aggregations`. Their description says whether an object or an array is expected and includes an example.

Sometimes `shopware-entity-search`, `shopware-entity-read` or `shopware-entity-aggregate` gets criteria or aggregations it cannot parse. The error message then names every rejected element by its JSON pointer. The code is `invalid_arguments`:

```text
Invalid criteria: /aggregations/0/avg/field: The aggregation should contain a "field".
```

Correct the named element and call the tool again.

Since 6.7.18.0, the `shopware-entity-*` tools answer an unknown entity name with the entity the caller most likely meant. The same name is in `details.suggestion`. For example: `Entity "manufacturer" not found. Did you mean "product_manufacturer"? Use the shopware://entities resource for available entity names.`

::: info Before Shopware 6.7.17.0
The format depended on the `v6.8.0.0` feature flag, not on the protocol revision. Every client got the legacy envelope as the first text block. Since 6.7.16.0, clients on 2025-06-18 and later also got `structuredContent`, and only the feature flag switched the text to the plain data. See [Upgrading to 6.7.17.0](./upgrade-notes.md#upgrading-to-shopware-6-7-17-0).
:::

## Discovery tools

With core alone, the first `tools/list` advertises only the discovery tools below. Every other core tool becomes visible when you enable its toolset for the session or name it in [`?toolsets=`](./getting-started.md#select-toolsets-when-connecting). Which discovery tools are advertised depends on the protocol revision:

- **Handshake revisions up to 2025-11-25:** `shopware-tool-search`, `shopware-toolsets-list` and `shopware-toolset-enable`.
- **Stateless 2026-07-28 revision:** only `shopware-tool-search`. On this revision, you choose toolsets with `?toolsets=`.

On `/api/_mcp`, `shopware-mcp-feedback` is advertised next to them on both revisions. Unlike the three discovery tools, it follows the effective allowlist. So if your integration has an allowlist, add it there.

Since 6.7.18.0, `/api/_mcp` and `/store-api/_mcp` serve the stateless revision by default, next to the handshake revisions. A client that speaks both picks the stateless one. You can still call a tool that is not advertised by name. A client that calls only advertised tools cannot reach it, though. Connect such a client with `?toolsets=`, for example `?toolsets=entity,state`, or `?toolsets=all` for the whole allowed catalogue. To keep an endpoint on the handshake revisions, see [Protocol revisions](./configuration.md#protocol-revisions).

Since 6.7.18.0, `tools/list` returns the tools sorted by name, byte-wise, on every protocol revision. Look tools up by name. Do not rely on the position of a tool. `prompts/list` and `resources/list` keep their order.

The `discovery` group is reserved for these tools. Starting with Shopware 6.7.16.0, a plugin or bundle tool that declares `#[McpToolGroup('discovery')]` is moved to the `other` toolset. It stays callable and can be enabled, but it is not advertised from the start. To show tools on the first `tools/list`, connect with [`?toolsets=<group>`](./getting-started.md#select-toolsets-when-connecting). See [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group).

### shopware-tool-search

Search the tool catalogue with a free-text query. The search covers every registered tool, including tools that are not advertised yet. It drops everything the effective allowlist does not permit. It never returns deprecated tools, for example `shopware-order-state`.

| Name         | Type   | Required | Default | Description                                              |
| ------------ | ------ | -------- | ------- | -------------------------------------------------------- |
| `query`      | string | yes      | —       | Free-text search query, such as `upload a product image` |
| `maxResults` | int    | no       | 3       | Maximum number of results, capped at 20                  |

Each result contains:

- the complete `tool` definition
- a `score`
- `matchedIn`: the places the query matched, for example `name:token`, `description` or `parameter`
- on `/api/_mcp` only, possibly `entity`: the entity the query names, for example `product` for "count products". Pass it to the entity parameter of a generic entity tool. `matchedIn` then contains `entity`, or `field` for a field of that entity (for example "price").

The `_meta` field reports the echoed `query`, the number of `totalCandidates` considered and a `usage` hint that describes the next step.

Since 6.7.18.0, the search matches whole words in their singular form. So "count" no longer matches "account", and "orders" matches "order". Matching works like this:

- A word counts once, where it matches best. The order is: tool name, then title or first sentence of the description, then a parameter name, then the rest of the description.
- The search ignores filler words, numbers and the words of a date range (for example "last month").
- "How many" and "number of" read as "count".
- Some everyday verbs match the verb the tools use, for example "remove" for "delete" or "find" for "search".
- An entity the query names (for example "shipping methods") matches the generic entity tools only on `/api/_mcp`. It also matches only when the caller holds a privilege the tool needs on that entity.

A tool has to match more than half of the words of the query. On an equal score, the tool that matches more words comes first, then read-only tools, then the tools by name. The search drops matches below an internal relevance threshold. So for a vague query, it is normal to get fewer results than `maxResults`, or none at all. Out-of-range `maxResults` values are clamped, not rejected.

Some clients can call a returned tool definition directly. Otherwise, find and enable its toolset before you call it. On the stateless 2026-07-28 revision, each result also names its `toolset`. The client puts it into `?toolsets=`.

### shopware-toolsets-list

List the toolsets available to the current user or integration. Each entry contains:

- the toolset `name`, `title` and `description`
- `tools`: the tool names it contains
- `enabled`: whether it is already active for the current session

A toolset is not listed at all when the allowlist denies all of its tools.

This tool has no parameters. A toolset named in [`?toolsets`](./getting-started.md#select-toolsets-when-connecting) reports `enabled: true` as well. Without an `Mcp-Session-Id` header, only those do. On the stateless 2026-07-28 revision, the tool is not advertised. A direct call gets an error that points to `?toolsets=`.

### shopware-toolset-enable

Enable one toolset for the current MCP session.

| Name      | Type   | Required | Description                                       |
| --------- | ------ | -------- | ------------------------------------------------- |
| `toolset` | string | yes      | Toolset name returned by `shopware-toolsets-list` |

Enable one toolset per call. There is no tool to disable a toolset. Enabling the same toolset twice does nothing.

The call needs an active MCP session:

- Since 6.7.17.0, a call without a session, or on the stateless 2026-07-28 revision, fails. The message starts with `shopware-toolset-enable is not available on protocol revision 2026-07-28` and points to `?toolsets=`.
- Before 6.7.17.0, a call without a session failed with `Cannot enable an MCP toolset without an active MCP session.`

On the stateless revision, `shopware-toolsets-list` and `shopware-toolset-enable` are not advertised (see [Protocol revisions](./configuration.md#protocol-revisions)). An unknown or non-visible name fails with `Unknown MCP toolset "<name>". Call shopware-toolsets-list first to list available toolsets.`

The response sets `_meta.listChanged` to `true`, and Shopware emits `notifications/tools/list_changed`. Clients that do not refresh automatically must request `tools/list` again. Enabling a toolset does not grant permission to call its tools. The effective MCP allowlist remains the security boundary.

For clients that never refresh `tools/list`, name the toolsets in the connection URL instead, for example `/api/_mcp?toolsets=entity,state`. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting).

### shopware-mcp-feedback

Since 6.7.18.0, `/api/_mcp` has a tool that an agent calls when it is stuck. That is when:

- a tool returned an error it could not resolve
- it called the same tools in a loop
- no tool fits the task
- a tool description was unclear
- the user asks to send feedback

The tool sends nothing itself. It scrubs the report on the shop and returns it with a link to a prefilled Google Form of the Shopware MCP team. The agent shows both to the user. The user opens the link, reviews the prefilled form and submits it. No account is needed. Submitted reports go to a private Google Sheet that the MCP team reviews. The report is part of the link, so it reaches Google when the user opens the form.

Before it builds the link, the tool normalizes the text: it folds compatibility characters and removes invisible and control characters. Then it replaces the following with placeholders:

- URLs, including `www.` addresses and `mailto:`, `data:`, `javascript:`, and `tel:` links: `[url]`
- Email addresses: `[email]`
- UUIDs and hex strings of 16 or more digits: `[id]`
- IPv4 and IPv6 addresses, also with port or zone: `[ip]`
- `localhost` and host names that end in a common top-level domain, such as `my-shop.de:8443`: `[host]`
- `Bearer` and `Basic` credentials, JWTs, Shopware access keys (`SWIA`, `SWUA`, `SWSC`, `SWPE`), and words of 20 or more characters that mix letters and digits: `[token]`
- Numbers of 6 or more digits, and digit groups of 9 or more digits in total, such as phone numbers or an IBAN: `[number]`
- `@name` mentions: `[mention]`
- The shop's own host, and in an error message the values of the parameters of that error: `[redacted]`

Dotted field paths (for example `product.manufacturer.name`), file names, short numbers, dates and times stay. A four-part version number is taken for an IP address. That is why the report carries the Shopware version in `environment`. The tool cuts the fields to their limits after scrubbing.

| Name       | Type   | Required | Default | Description                                                                                                                                                                                             |
| ---------- | ------ | -------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `category` | string | yes      | —       | `error`, `loop`, `missing_capability`, `unclear_tool`, or `other`                                                                                                                                       |
| `goal`     | string | yes      | —       | What the agent tried to do, up to 500 characters                                                                                                                                                        |
| `steps`    | array  | no       | `[]`    | Up to 20 entries of `{tool, outcome}`, outcome up to 200 characters. Further entries are dropped                                                                                                        |
| `errors`   | array  | no       | `[]`    | Up to 10 entries of `{code, message, tool?, parameters?}`. `parameters` holds parameter names only; values are never kept and are removed from the message as `[redacted]`. Further entries are dropped |
| `expected` | string | no       | `''`    | What the agent expected, up to 500 characters                                                                                                                                                           |
| `actual`   | string | no       | `''`    | What happened instead, up to 500 characters                                                                                                                                                             |

The tools named in `steps` and `errors` have to be tools the caller can use. Otherwise, the call fails with `invalid_arguments`. Describe a missing tool in `expected` instead.

The result holds `report`, `feedbackUrl` and `feedbackUrlTruncated`. `report` repeats the scrubbed fields and adds `environment` with:

- the Shopware version
- the protocol revision
- the client name and version
- the toolsets
- the plugins and apps that own the tools named in the report

It never contains the shop URL, the caller or ids. If the link would be longer than 6,000 characters, the tool shortens the longest fields in the link and sets `feedbackUrlTruncated` to `true`. The result always has the full report.

**ACL:** None. The tool reads no shop data. To remove it, set `shopware.mcp.feedback_tool_enabled` to `false` (see [Configuration](./configuration.md#shopware-mcp-configuration)).

## Toolsets

Every tool belongs to exactly one group. Every group except `discovery` becomes a toolset that a client can enable. Core ships these toolsets:

| Toolset         | Title               | Tools                                                                                                                                                                               |
| --------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entity`        | Entity tools        | `shopware-entity-schema`, `shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-entity-upsert`, `shopware-entity-delete`, `shopware-entity-sync` |
| `system-config` | System config tools | `shopware-system-config-read`, `shopware-system-config-write`                                                                                                                       |
| `media`         | Media tools         | `shopware-media-upload`                                                                                                                                                             |
| `state`         | State tools         | `shopware-state-transition`                                                                                                                                                         |
| `order`         | Order tools         | `shopware-order-state` (deprecated, use the `state` toolset)                                                                                                                        |
| `theme`         | Theme tools         | `shopware-theme-config` (Storefront bundle)                                                                                                                                         |
| `store-api`     | Store api tools     | `shopware-store-api-context` ([Store API endpoint](./store-api.md) only)                                                                                                            |

The `discovery` group holds `shopware-tool-search`, `shopware-toolsets-list` and `shopware-toolset-enable`. On `/api/_mcp`, it also holds `shopware-mcp-feedback`. The group is always advertised and never appears in `shopware-toolsets-list`, so you cannot enable or disable it. No other tool can join this group.

Shopware generates titles from the group name. For example, `#[McpToolGroup('swag-my-plugin')]` produces the title "Swag my plugin tools". Extensions cannot override the generated title, so choose the group name with this in mind.

Since 6.7.17.0, every core toolset has a description that tells a model which tasks it fits. `shopware-toolsets-list` and `shopware-toolset-enable` return it. A toolset without a description gets the generated `Tools explicitly assigned to the "<group>" MCP tool group.` When the allowlist hides some tools of a toolset, that toolset gets the generated description as well. This way, a model is not sent to it for a tool it cannot call. Extensions set a description with `#[McpToolGroup]` (see [Assign a tool group](../../../guides/plugins/plugins/mcp-server.md#step-2-assign-a-tool-group)).

## Large tool results

Shopware does not return a tool result inline when it holds more than about 100 KB of data. It stores the result and returns a link to a `shopware://tool-result/…` URI instead. The client reads it with `resources/read` through the matching resource template. This applies on both endpoints.

The result renderer makes this decision for every tool result in the `{"success": …}` envelope or returned as a `McpToolResult`. That covers:

- core tools
- plugin and bundle tools, including those that build the envelope string by hand
- app tools

A result that is not in the envelope (for example plain text) is never stored. On 2025-06-18 and later, a tool that declares an `outputSchema` is never stored either. A link carries no `structuredContent` that could match the schema. Such a tool has to keep its results small itself.

The limit applies to the rendered result: the text blocks plus `structuredContent`. It is set so that results are stored from about 100 KB of data. How the link reaches the client depends on the protocol revision:

- **2025-06-18 and later:** a `resource_link` content block. `resources/read` returns the plain data. Metadata such as `total` comes with the link in the tool result.
- **Before 2025-06-18:** `_meta.resourceUri` in the envelope. `resources/read` returns the `{"success": true, "data": …}` envelope.

The linked result keeps the tool's summary (cut at 2,000 bytes) and its metadata up to 10 KB. It also keeps the tool's own links. These are the `McpToolResultLink` entries a tool adds to its `McpToolResult`. They are sent as `resource_link` blocks next to the link to the stored result. Shopware keeps up to 20 of them, and up to 10 KB in total. The number of dropped links is in `_meta.omittedLinkCount`. `_meta.omittedMeta` names larger metadata values. On 2025-06-18 and later, you cannot fetch these values, because the stored result holds only the data. Put large values into the data instead.

The URI is a signed pointer for the caller and expires after one hour. `_meta["shopware/expiresAt"]` holds the expiry (`_meta.expiresAt` in the envelope). Read it on the same endpoint as the same caller:

- On `/api/_mcp`, the same integration or user.
- On `/store-api/_mcp`, the same sales channel and `sw-context-token`. A Store API call without `sw-context-token` gets its result inline, because no later request could read it back.

The read works on any later request of that caller, with or without an MCP session. Any other caller gets `Tool result "<id>" not found. It may have expired or been stored by another caller.`

The link stops working after one hour. The stored row stays in the database until it is cleaned up:

- When the client ends its session with `DELETE`, Shopware deletes its stored results.
- Otherwise, the hourly `mcp_tool_result_cache.cleanup` scheduled task deletes them after `shopware.mcp.tool_result_cache_ttl` seconds (24 hours by default).

The setting only controls how long the data is kept, not how long the link works. See [Configuration](./configuration.md#shopware-mcp-configuration).

::: info Before Shopware 6.7.17.0
Only results built with `McpToolResponse::success()` were stored. App tool results were never stored. Before 6.7.16.0:

- Links were bound to the MCP session and did not expire.
- Results were only removed when the session ended.
- The Store API endpoint could not read its links back.

See [Upgrading to 6.7.16.0](./upgrade-notes.md#upgrading-to-shopware-6-7-16-0).
:::

## Dry-run behavior

All write tools except `shopware-media-upload` default to `dryRun=true`. To commit the change, pass `dryRun=false` explicitly.

`shopware-entity-upsert`, `shopware-entity-delete` and `shopware-entity-sync` run the write in a database transaction and roll it back. A plugin tool that uses the dry-run helpers of `McpToolResponse` behaves the same. In such a dry run:

- Shopware validates and previews the changes but does **not persist** them. The response shows what would have happened, for example whether each record would be inserted, updated or deleted.
- A failing dry run returns the same error as the real write, with the same code and pointer.
- Flow Builder actions are suppressed (`SKIP_TRIGGER_FLOW`).
- Since 6.7.18.0, the context carries `Context::DRY_RUN`, and the dry run has no side effects outside the database:
  - No written events are dispatched, so nothing is indexed and no cache is invalidated.
  - Webhooks of apps and users are neither delivered nor queued.
  - New messages on the message bus are dropped.
  - `MailSender` sends no mail.

A plugin can still react to a write in another way during a dry run, for example by calling an external system from a listener of `EntityWriteEvent`. Such code has to check `$context->hasState(Context::DRY_RUN)`.

`shopware-entity-sync` runs the whole batch in one transaction and rolls it back, also when the last operation fails. In the dry run, references between the operations of the batch are resolved.

`shopware-state-transition` and `shopware-order-state` open no transaction in a dry run. They only read the current state and the available transitions of each record.

## Tool annotations

Since Shopware 6.7.17.0, the core tools on both endpoints send the tool annotations of the MCP specification. They appear in `tools/list` and in `shopware-tool-search` results. MCP clients use them to decide when to ask the user before a call:

- **`readOnlyHint: true`:** `shopware-tool-search`, `shopware-toolsets-list`, `shopware-entity-schema`, `shopware-entity-search`, `shopware-entity-read`, `shopware-entity-aggregate`, `shopware-system-config-read`, `shopware-store-api-context`, and `shopware-mcp-feedback`. `shopware-mcp-feedback` also sends `openWorldHint: true`.
- **`destructiveHint: true`:** `shopware-entity-upsert`, `shopware-entity-delete`, `shopware-entity-sync`, `shopware-system-config-write`, `shopware-state-transition`, `shopware-order-state`, `shopware-media-upload`, and `shopware-theme-config`.
- **Neither:** `shopware-toolset-enable`, which only changes the tool list of the session.

Clients that honor the hints may run the read tools without asking, and ask before the destructive tools. `shopware-theme-config` is marked destructive for both of its actions. Plugin and bundle tools declare the same hints with the `annotations` argument of `#[McpTool]` (see [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class)).

Since 6.7.18.0, app tools send `readOnlyHint` and `destructiveHint`. The values come from the `read-only` and `destructive` attributes of `<mcp-tool>` in `mcp.xml`. An app tool without these attributes sends no hint. See [MCP tools for apps](../../../guides/plugins/apps/mcp-server.md).

## Tool dependency graph

When you enable a tool in the integration's tool allowlist, Shopware adds its declared dependencies automatically:

| Tool                           | Depends on                    |
| ------------------------------ | ----------------------------- |
| `shopware-entity-read`         | `shopware-entity-schema`      |
| `shopware-entity-search`       | `shopware-entity-schema`      |
| `shopware-entity-aggregate`    | `shopware-entity-schema`      |
| `shopware-entity-upsert`       | `shopware-entity-schema`      |
| `shopware-entity-sync`         | `shopware-entity-schema`      |
| `shopware-entity-delete`       | `shopware-entity-search`      |
| `shopware-system-config-write` | `shopware-system-config-read` |

## Read Tools

The entity tools below belong to the `entity` toolset. `shopware-system-config-read` belongs to `system-config`. Enable the toolset before you call them.

The **ACL** line of each tool names the privileges a call needs. Since 6.7.18.0, Shopware checks them on `/api/_mcp` before the tool runs, for core, plugin and app tools alike. A call that lacks one fails with `missing_privilege`. `details.privileges` lists the missing privileges.

Since 6.7.18.0, `shopware-entity-search`, `shopware-entity-read` and `shopware-entity-aggregate` read with DAL inheritance on `/api/_mcp`. Say a variant stores `null` for a field, for example `active`. The tools then return, filter, sort and aggregate it with the value of its parent. You cannot turn this off with a parameter. Writes are unchanged.

### shopware-entity-schema

Get the field and association schema of any Shopware entity. Use it first to find field names and types before you build search criteria.

**Parameters:**

| Name                  | Type   | Required | Default | Description                                                                                                          |
| --------------------- | ------ | -------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| `entity`              | string | yes      | —       | Entity name, for example `product`, `order` or `customer`                                                            |
| `includeStoredValues` | bool   | no       | `false` | For fields with a non-strict list of allowed values, add the values stored in the database that are not in that list |

**Example:**

```json
{"entity": "product"}
```

The response contains:

- `entity`
- `fields`, each with `name`, `type` and `required`
- `associations`, each with `name`, `type` and `entity`

For a many-to-many association, `entity` is the target entity, for example `category`. Starting with Shopware 6.7.16.0, `mappingEntity` names the mapping entity, for example `product_category`. `shopware-entity-delete` uses it to remove a link. Before 6.7.16.0, `entity` named the mapping entity for many-to-many associations.

Since 6.7.18.0, a field has these keys as well, each only when it applies:

- `description`: the description of the field. Associations get it too.
- `readOnly: true`: the DAL fills the field itself (for example `createdAt`, `updatedAt`, or a computed or runtime field). Or the field is write-protected for the `user` scope.
- `maxLength`: the maximum length of a string field.
- `requiredOnCreate: true`: the field is required and has no default, so a create has to set it.
- `allowedValues` and `strict`: the values the field accepts. With `strict: false`, the write layer does not reject other values. So extensions may store their own, for example for `category.type`.
- `storedValues`: with `includeStoredValues: true`, the values stored in the database that are not in `allowedValues` (at most 50).
- `inheritable: true`: a variant can hold the parent's value, and reads return that inherited value. Associations get it too.

Translated fields take these keys from the translation definition. For example, the `type` field of `category`:

```json
{"name": "type", "type": "string", "required": true, "description": "Type of categories like `page`, `folder`, `link`.", "allowedValues": ["page", "link", "folder"], "strict": false}
```

For the full Admin API schema of an entity, read the resource template `shopware://openapi/admin/entity/{entity}` (see [Resources](#resources)).

**ACL:** None. Since 6.7.18.0, `{entity}:read` when `includeStoredValues` is `true`.

### shopware-entity-search

Search, list and page through records of any entity type (for example orders, products, customers or categories) with Admin API criteria. The tool returns entity rows with pagination metadata. Use `criteria.sort` for requests like "the last 10 orders". The tool does **not** return aggregation results. For counts, averages and other metrics, use `shopware-entity-aggregate`.

**Response optimization:** When the criteria specify no `includes`, Shopware trims responses to scalar fields and explicitly requested associations. This strips thumbnails, extensions and translated duplicates, so responses stay well within the 100 KB limit. Since 6.7.18.0, `includes` for an entity also narrow its `translated` block. The block keeps only the translated fields listed there. When none are listed, the block is left out.

**Parameters:**

| Name       | Type   | Required | Default | Description                                      |
| ---------- | ------ | -------- | ------- | ------------------------------------------------ |
| `entity`   | string | yes      | —       | Entity name                                      |
| `criteria` | string | no       | `{}`    | JSON criteria object                             |
| `limit`    | int    | no       | 25      | Results per page, up to `shopware.api.max_limit` |
| `page`     | int    | no       | 1       | Page number                                      |
| `term`     | string | no       | —       | Full-text search term                            |

**Criteria supports:** `filter`, `sort`, `limit`, `page`, `associations`, `includes`, `fields`, `ids`, `term`, `query`, `post-filter`, `grouping`, `total-count-mode`. How criteria and top-level parameters combine:

- A `limit` inside the criteria JSON takes precedence over the top-level `limit`.
- The top-level `page` replaces the criteria page when it is greater than 1.
- A non-empty top-level `term` replaces the criteria term.

**Pagination:** The response `_meta` block always includes `total`, `page` and `limit`. To get all pages, increase `page` until `page * limit >= total`.

**Examples:**

```json
{"entity": "product", "term": "shirt", "limit": 5}
```

```json
{"entity": "product", "criteria": "{\"filter\": [{\"type\": \"range\", \"field\": \"stock\", \"parameters\": {\"lte\": 5}}], \"sort\": [{\"field\": \"stock\", \"order\": \"ASC\"}]}"}
```

**ACL:** `{entity}:read`

### shopware-entity-aggregate

Run aggregations over any entity without fetching records. The tool always returns zero entity rows (`limit: 0` internally). So the response size stays bounded, however large the dataset is.

Use this instead of `shopware-entity-search` when you need counts, averages, sums or bucket distributions. Entity rows plus aggregations in a single response could exceed the 100 KB limit.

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

Read a single entity by its UUID. Use it when you already have an entity ID. To search by other fields, use `shopware-entity-search`.

**Parameters:**

| Name       | Type   | Required | Description                                   |
| ---------- | ------ | -------- | --------------------------------------------- |
| `entity`   | string | yes      | Entity name                                   |
| `id`       | string | yes      | Entity UUID                                   |
| `criteria` | string | no       | JSON criteria for associations and `includes` |

`includes` narrow the `translated` block the same way as in `shopware-entity-search`.

**ACL:** `{entity}:read`

### shopware-system-config-read

Read system configuration values. Pass a domain prefix to retrieve all keys under it, or a full key for a single value.

**Parameters:**

| Name             | Type   | Required | Description                                             |
| ---------------- | ------ | -------- | ------------------------------------------------------- |
| `key`            | string | yes      | Config key or domain prefix, for example `core.listing` |
| `salesChannelId` | string | no       | Scope the read to a specific sales channel              |

**ACL:** `system_config:read`

## Write Tools

Most write tools default to `dryRun=true`. Always preview before you commit. `shopware-media-upload` is the exception: it uploads immediately and has no dry-run mode.

These tools are spread across the `entity`, `system-config`, `state`, `order` and `media` toolsets. Enable the toolset before you call them.

### shopware-entity-upsert

Create or update entity data. Use `shopware-entity-schema` first to find the required fields.

**Parameters:**

| Name      | Type   | Required | Default  | Description                                                                                                       |
| --------- | ------ | -------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `entity`  | string | yes      | —        | Entity name                                                                                                       |
| `payload` | string | yes      | —        | JSON object or array of objects. Omit `id` to create; include `id` to update.                                     |
| `dryRun`  | bool   | no       | `true`   | Preview without persisting                                                                                        |
| `mode`    | string | no       | `upsert` | `upsert` creates or updates each record. `create` fails if a record exists already, `update` if it does not exist |

**Response:** Each entry contains `entity`, `ids` and `operation`. Since 6.7.18.0, `operation` is the operation the DAL made for each record: `insert`, `update` or `delete`. Before, it was `upsert` for every record. A dry run and the real write return the same list. So a dry run shows whether a record would be created or updated. Records are grouped per entity and operation. Side entities (for example translations) carry their own operation.

```json
{"result": [{"entity": "tax", "ids": ["0190…"], "operation": "insert"}], "_meta": {"dryRun": true}}
```

**Mode:** Since 6.7.18.0, `mode` makes the call fail instead of silently doing the other operation:

- With `create`, a record whose id exists already fails.
- With `update`, a record without an id, or whose id does not exist, fails.

On a mismatch, nothing is written and the call fails with `invalid_arguments`. `details.records` lists every mismatching record with `recordIndex`, `id` and `problem`:

```json
{"details": {"records": [{"recordIndex": 1, "id": "<existing id>", "problem": "already exists, mode \"create\" would overwrite it"}]}}
```

Some entities have no `id`, for example a translation or the mapping `category_tag`. Shopware matches them by their primary key fields, for example `productId` and `languageId`. A mismatch names them in `primaryKey` instead of `id`. With `update`, a record of such an entity has to set every primary key field.

**Field check:** Since 6.7.18.0, Shopware checks every key of the payload against the entity definition before the write or the dry run:

- A key the entity does not have fails the whole call with `unknown_field`. When a field name is close, `details.suggestion` names it. Before, the DAL dropped such a key and the tool reported a success.
- A field that cannot be written fails with `read_only_field` and `details.reason`:

  - `write_protected`: the field is write-protected for the `user` scope that the tool writes with.
  - `computed`: the indexer or an external system fills it.
  - `runtime`: an event subscriber fills it when the entity is read.
  - `timestamp`: `updatedAt`, or a `createdAt` that cannot be set. That is the `createdAt` of a record that exists already, of a nested record, or of a repeated id in the same write. The `createdAt` of a top-level record that the write creates is accepted.

The check descends into associations and `translations`. The pointer names the whole path, for example `/manufacturer/nmae` or `/translations/en-GB/nmae`. The content of a JSON field (for example `customFields`) is not checked. All failures are reported at once in one `write_failed` (see [Error codes](#error-codes)).

```json
{"error": {"code": "unknown_field", "message": "record 0, /manusfacturerId: Unknown field \"manusfacturerId\" on \"product\". Did you mean \"manufacturerId\"?", "pointer": "/manusfacturerId", "recordIndex": 0, "details": {"suggestion": "manufacturerId"}}}
```

Upsert can only add many-to-many links, for example product categories. A `remove` or `delete` flag inside `categories` is written to the category itself. To remove a link, use `shopware-entity-delete` on the mapping entity.

**ACL:** Depends on `mode`, also for a dry run:

- `upsert`: checked per record.
  - `{entity}:create` for a record without an `id`, with an id that is not a UUID, or with an id that does not exist yet.
  - `{entity}:update` for a record with an existing id.
  - An integration with only one privilege can use the tool for that subset.
- `create`: only `{entity}:create`.
- `update`: only `{entity}:update`.

### shopware-entity-delete

Delete entities by their UUIDs. In dry-run mode, the tool returns a preview of the cascade impact.

Starting with Shopware 6.7.16.0, the tool also removes a many-to-many link without deleting either side. Delete the row of the mapping entity, for example `product_category` or `product_property`. `shopware-entity-schema` names it as `mappingEntity`.

**Parameters:**

| Name     | Type   | Required | Default | Description                                                                                                                                                                |
| -------- | ------ | -------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entity` | string | yes      | —       | Entity name, or a mapping entity such as `product_category`                                                                                                                |
| `ids`    | string | yes      | —       | JSON array of UUIDs, or a comma-separated list. For a mapping entity, a JSON array of objects that name every key field, such as `[{"productId": "…", "categoryId": "…"}]` |
| `dryRun` | bool   | no       | `true`  | Preview cascade effects                                                                                                                                                    |

Each response entry contains `entity`, `ids` and `operation`. `operation` is `delete` for deleted rows and `update` for the entities whose links changed. Since 6.7.18.0, it is the operation the DAL reports for each record.

- If only some rows don't exist, `_meta.notFound` lists their keys.
- If none exist, the call fails with `Nothing was deleted, none of these rows exist: […]`. Since 6.7.18.0, it also has the code `not_found`.
- A record that other records still use fails with `delete_restricted`.

**Example:** Remove a product from a category.

```json
{"entity": "product_category", "ids": "[{\"productId\": \"<product-id>\", \"categoryId\": \"<category-id>\"}]", "dryRun": true}
```

**ACL:** `{entity}:delete`, for a mapping entity such as `product_category:delete`

### shopware-entity-sync

Since 6.7.18.0, run many upsert and delete operations in one call, on one or several entities. It works the same way as the Admin API sync endpoint (`POST /api/_action/sync`). Use it for:

- imports and bulk changes
- creates, updates and deletes on different entities that belong to one change, for example replacing the categories of many products

For one or a few records of one entity, `shopware-entity-upsert` and `shopware-entity-delete` are simpler.

**Parameters:**

| Name               | Type   | Required | Default | Description                                                                                                                                                                                                                                             |
| ------------------ | ------ | -------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `operations`       | string | yes      | —       | JSON array of operations in the sync endpoint format: `entity`, `action` (`upsert` or `delete`), `payload`, and an optional `key`. A delete may use `criteria` instead of `payload`, such as `[{"type": "equals", "field": "productId", "value": "…"}]` |
| `dryRun`           | bool   | no       | `true`  | Run the whole batch in one transaction and roll it back                                                                                                                                                                                                 |
| `indexingBehavior` | string | no       | `""`    | `""` or `use-queue-indexing`. `disable-indexing` and any other value fail with `invalid_arguments`. A dry run indexes nothing                                                                                                                           |
| `skipTriggerFlow`  | bool   | no       | `false` | Skip flows, like the `sw-skip-trigger-flow` header. A dry run never triggers flows                                                                                                                                                                      |

In an upsert, include `id` to update a record and omit it to create one. A delete lists the primary keys. For a mapping entity, it lists every key field. To remove many-to-many links, delete on the mapping entity, for example `product_category`. Shopware checks every upsert record for unknown and read-only fields, like in `shopware-entity-upsert`. The sync writes with the same scope as the Admin API sync endpoint.

The batch is one transaction, in a dry run and in a real write. When one operation fails, nothing is written.

**Example:** Create a tax, change the stock of a product, and remove the product from a category.

```json
{
  "operations": "[{\"key\": \"tax\", \"entity\": \"tax\", \"action\": \"upsert\", \"payload\": [{\"id\": \"<tax-id>\", \"name\": \"Sync tax\", \"taxRate\": 7}]}, {\"key\": \"stock\", \"entity\": \"product\", \"action\": \"upsert\", \"payload\": [{\"id\": \"<product-id>\", \"stock\": 42}]}, {\"key\": \"unlink\", \"entity\": \"product_category\", \"action\": \"delete\", \"payload\": [{\"productId\": \"<product-id>\", \"categoryId\": \"<category-id>\"}]}]",
  "dryRun": true
}
```

**Response:**

- `results` lists `entity`, `ids` and `operation` (`insert`, `update` or `delete`) per entity and operation.
- `notFound` lists the deletes of records that do not exist.
- `_meta` holds `dryRun`, the number of `operations`, `indexingBehavior` (`default` when empty) and `skipTriggerFlow`.

A dry run and the real write return the same `results`. The summary counts the records, for example `Dry run, nothing was changed. Would be: 1 inserted, 1 updated, 1 deleted, 0 not found. Call again with dryRun=false to write.`

```json
{
  "results": [
    {"entity": "tax", "ids": ["<tax-id>"], "operation": "insert"},
    {"entity": "product", "ids": ["<product-id>"], "operation": "update"},
    {"entity": "product_category", "ids": [{"productId": "<product-id>", "categoryId": "<category-id>"}], "operation": "delete"}
  ],
  "notFound": []
}
```

**Errors:** `recordIndex` counts the records across all operations of the call. `details.operation` holds the `key` of the operation. For example, `"stock": "many"` in the second record of the batch fails with `validation_failed`, `pointer` `/stock`, `recordIndex` 1 and the key of that operation. Failures of several operations come as one `write_failed`, with `operation` in each entry of `details.violations`.

A malformed operation (for example a `payload` that is not a list of objects) fails with `invalid_arguments` before anything is written:

- `details.operation` names the operation.
- `details.field` names the field (`key`, `entity`, `action`, `payload` or `criteria`).
- `details.item` holds the index of the row when a single one is wrong.

**ACL:** Per operation, also for a dry run:

- A delete needs `{entity}:delete`.
- An upsert needs `{entity}:create` for a record without an id or with an id that does not exist yet.
- An upsert needs `{entity}:update` for a record with an existing id.

Some privileges only the DAL checks, for example `category:create` when an upsert of a product creates new categories. A missing one also fails with `missing_privilege` and `details.privileges`.

### shopware-system-config-write

Update a system configuration value. In dry-run mode, the tool shows a before/after diff.

:::warning Sensitive values
`system_config` can contain SMTP credentials, payment API keys and other sensitive data. Restrict access to this tool to match.
:::

**Parameters:**

| Name             | Type   | Required | Default | Description                                |
| ---------------- | ------ | -------- | ------- | ------------------------------------------ |
| `key`            | string | yes      | —       | Full config key                            |
| `value`          | string | yes      | —       | New value (JSON-encoded for complex types) |
| `salesChannelId` | string | no       | —       | Scope to a sales channel                   |
| `dryRun`         | bool   | no       | `true`  | Preview the diff                           |

**ACL:** `system_config:update`

### shopware-state-transition

Since 6.7.18.0, move records through their state machine. For example:

- set an order to paid, cancelled or shipped
- refund or capture a payment
- ship a delivery

The tool works for every entity with a state machine field. One call can move several records, even of different entities. It is in the `state` toolset. For valid states and transitions, see the `shopware://state-machines` resource.

**Parameters:**

| Name          | Type   | Required | Default | Description                                                                                                                                                                                                                                |
| ------------- | ------ | -------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `transitions` | string | yes      | —       | One JSON object or an array, applied in the given order, at most 100 per call. Each has `entity`, `id`, `action`, and `stateField`. `stateField` is the property name of the state field and only needed when the entity has more than one |
| `dryRun`      | bool   | no       | `true`  | Preview without changing anything                                                                                                                                                                                                          |

Shopware checks all transitions first. These fail the call with `invalid_arguments`, and `details.errors` lists every problem:

- an unknown entity
- an entity without a state machine
- a missing or wrong `stateField`
- a key other than `entity`, `id`, `action` and `stateField`

More than 100 transitions fail with `invalid_arguments` as well. A record that does not exist fails with `not_found`. Nothing is changed in these cases.

**Dry run:** The tool reads the current state and the available transitions of each record and writes nothing. A later transition of the same record and state field gets `actionValid: null`. It depends on the earlier transitions, so it is checked when applying.

```json
{"transitions": [{"index": 0, "entity": "order", "stateField": "stateId", "id": "<order-id>", "from": "open", "action": "cancel", "actionValid": true, "availableTransitions": [{"actionName": "process", "toStateName": "in_progress"}, {"actionName": "cancel", "toStateName": "cancelled"}]}]}
```

**Commit:** With `dryRun=false`, Shopware checks the first action of every record again. If one is not available, nothing is applied. The call then fails with `invalid_arguments`, `details.currentState`, `details.availableTransitions` and `details.transitions`.

Then Shopware applies the transitions one by one, each in its own database transaction. The call stops at the first failure. There is no transaction around the batch, because a transition dispatches its events, flows, mails and webhooks right away.

Each entry of the result has a `status`:

- `applied`, with `from` and `to`
- `failed`, with `from` and `error`
- `notAttempted`
- `indeterminate`: the transition failed, and Shopware could not read the record afterwards to tell whether its state was written. Read the record before you retry it, because it may already be applied.

Sometimes the state is written, but a later step fails (for example an event subscriber). That transition is reported as `applied`, together with the error.

```json
{"transitions": [{"index": 0, "entity": "order", "stateField": "stateId", "id": "<order-id>", "action": "cancel", "status": "applied", "from": "open", "to": "cancelled"}]}
```

When a transition fails, the call is an error. The message names the failed transition and how many were applied (and kept) before it. `details.transitions` has the status of each transition.

**Example:** Mark a payment as paid and process the order.

```json
{"transitions": "[{\"entity\": \"order_transaction\", \"id\": \"<transaction-id>\", \"action\": \"paid\"}, {\"entity\": \"order\", \"id\": \"<order-id>\", \"action\": \"process\"}]", "dryRun": true}
```

**ACL:** `{entity}:read` for every entity named in `transitions`. Outside a dry run, also `{entity}:update` for each of them.

### shopware-order-state

::: warning Deprecated
`shopware-order-state` is deprecated. Use [`shopware-state-transition`](#shopware-state-transition) instead: it also moves transactions, deliveries and every other entity with a state machine. The tool will be removed in a future release. `shopware-tool-search` no longer returns it, but you can still call it by name.
:::

Change the state of an order, its transactions, its deliveries, or any combination of them in one call. Provide at least one action parameter. For valid actions per state machine, see the `shopware://state-machines` resource.

**Parameters:**

| Name                | Type   | Required | Default | Description                                                                   |
| ------------------- | ------ | -------- | ------- | ----------------------------------------------------------------------------- |
| `orderNumber`       | string | one of   | —       | Order number, for example `10001`. Mutually exclusive with `orderId`          |
| `orderId`           | string | one of   | —       | Order UUID. Mutually exclusive with `orderNumber`                             |
| `orderAction`       | string | no       | —       | Action for the order, for example `cancel`, `process`, `complete` or `reopen` |
| `transactionAction` | string | no       | —       | Action for all transactions, for example `cancel`, `paid` or `refund`         |
| `deliveryAction`    | string | no       | —       | Action for all deliveries, for example `cancel`, `ship`, `retour` or `reopen` |
| `dryRun`            | bool   | no       | `true`  | Preview transitions without executing                                         |

Since 6.7.18.0, Shopware applies the transitions one by one, without a transaction around them. A record that does not offer the action is skipped. The call stops at the first transition that fails. Transitions applied before it are kept.

Each entry of the result has a `status`: `applied`, `skipped`, `failed`, `notAttempted` or `indeterminate`. Read the order before you retry an `indeterminate` transition, because it may already be applied. A transition whose state was written before a later step failed is reported as `applied`, together with the error. A failed call lists every transition in its `details`.

**ACL:** `order:read` always. On commit, per action: `order:update`, `order_transaction:update`, `order_delivery:update`.

**Example:** Use `shopware-state-transition` for new integrations. With this tool, a delivery is shipped like this:

```json
{"orderNumber": "10001", "deliveryAction": "ship", "dryRun": true}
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

**ACL:** `media:create`. Also `product:update` when `productId` is provided.

## Storefront Bundle Tools

The Storefront bundle registers these tools in the `theme` toolset.

### shopware-theme-config

Read or update the theme configuration for a sales channel: brand colors, logos and fonts. This tool lives in the Storefront bundle and depends on `ThemeService`.

**Parameters:**

| Name             | Type   | Required                   | Default | Description                                                                                                                                                                                                                                 |
| ---------------- | ------ | -------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `salesChannelId` | string | yes (validated at runtime) | `""`    | Sales channel UUID, or its name as shown in the Administration, for example "Storefront". Optional in the JSON schema, so agents do not refuse the call when the user has not provided one. If empty, the tool returns an actionable error. |
| `action`         | string | no                         | `"get"` | `get` or `update`                                                                                                                                                                                                                           |
| `config`         | string | no                         | `"{}"`  | For `update`: JSON key-value pairs, for example `{"sw-color-brand-primary": {"value": "#0000ff"}}`                                                                                                                                          |
| `dryRun`         | bool   | no                         | `true`  | For `update`: preview without persisting                                                                                                                                                                                                    |

**ACL:** `theme:read` for `get`, `theme:update` for `update`.

## Resources

Resources are static reference data that you read through MCP resource URIs. They need no tool call and do not use up tool-call budget.

| URI                                        | Description                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `shopware://entities`                      | All registered entity names                                                                                  |
| `shopware://sales-channels`                | All sales channels with IDs, names, types, and domains                                                       |
| `shopware://currencies`                    | All currencies with ISO codes, symbols, and factors                                                          |
| `shopware://languages`                     | All languages with locale codes                                                                              |
| `shopware://state-machines`                | All state machines with states and valid transitions                                                         |
| `shopware://business-events`               | All events that can trigger flows                                                                            |
| `shopware://flow-actions`                  | All flow actions available in Flow Builder                                                                   |
| `shopware://extensions`                    | Active plugins and bundles with additional MCP tools, including tool prefix and install command              |
| `shopware://tool-result/{id}`              | Resource template for a stored tool result larger than 100 KB, see [Large tool results](#large-tool-results) |
| `shopware://openapi/admin/entity/{entity}` | Resource template for the Admin API OpenAPI schema of one entity, since 6.7.18.0                             |

`shopware://openapi/admin/entity/{entity}` returns the OpenAPI component schema of the entity. It includes field types, descriptions, allowed values, read-only fields and associations. Use it when the compact `shopware-entity-schema` is not enough. Details:

- The JSON text has `entity`, `api` (here always `"api"`, on the Store API `"store-api"`) and `schemas`, keyed by schema name (for example `Category`).
- Translation entities and version entities are not available.
- It needs `{entity}:read`. An entity the caller may not read is treated as unknown.
- `resources/list` has no entry per entity. Clients complete the entity name with `completion/complete`. It lists only entities that the caller can read and the allowlist permits.
- An allowlist entry for the template allows every entity URI of it.
- The Store API endpoint has its own template (see [Store API MCP](./store-api.md)).

## Prompts

### shopware-context

The system prompt that explains how to work with the Shopware MCP server. It covers:

- Core entity relationships (product, order, customer, category)
- How to use the DAL criteria format
- Available tools grouped by purpose
- Common multi-step workflows as recipes
- Error recovery guidance
- Best practices (use `shopware-entity-schema` first, use `dryRun`, use `includes`)

Clients can request this prompt to initialize an AI session with Shopware domain knowledge.
