---
nav:
  title: Examples
  position: 50
meta:
  description: Shopware MCP Server examples show AI agent workflows for entity searches and updates, order state transitions, system configuration, analytics, and media.
---

# Examples

These step-by-step workflows show how the built-in tools and resources work together. Each section shows the tool calls an AI agent makes, in order, for a common task.

## Exploring the data model

**Discover all entity names:**
Read the `shopware://entities` resource. You don't need a tool call.

**Understand an entity's fields and associations:**

::: code-group

```json [Tool: shopware-entity-schema]
{"entity": "product"}
```

:::

Before you build search criteria, check the schema result to see which fields and association names are valid.

Since 6.7.18.0, fields also carry these keys where they apply:

- `description`
- `readOnly`
- `maxLength`
- `requiredOnCreate`
- `allowedValues` with `strict`

Extensions can store values outside `allowedValues`. To see them too, request them. This needs the `read` privilege of the entity:

::: code-group

```json [Tool: shopware-entity-schema]
{"entity": "category", "includeStoredValues": true}
```

:::

A field with a non-strict list then has `storedValues`. For example, `category.type` lists the values that extensions added next to `page`, `link`, and `folder`.

## Searching for products

**Simple term search:**

::: code-group

```json [Tool: shopware-entity-search]
{"entity": "product", "term": "shirt", "limit": 5}
```

:::

**Filter with criteria JSON for active products with stock above 10, sorted by name:**

::: code-group

```json [Tool: shopware-entity-search]
{
    "entity": "product",
    "criteria": "{\"filter\": [{\"type\": \"multi\", \"operator\": \"AND\", \"queries\": [{\"type\": \"equals\", \"field\": \"active\", \"value\": true}, {\"type\": \"range\", \"field\": \"stock\", \"parameters\": {\"gte\": 10}}]}], \"sort\": [{\"field\": \"name\", \"order\": \"ASC\"}]}"
}
```

:::

**Paginate through results:**

::: code-group

```json [Tool: shopware-entity-search]
{"entity": "product", "limit": 10, "page": 3}
```

:::

Keep increasing `page` until `page * limit >= _meta.total`.

**Select specific fields with explicit includes:**

::: code-group

```json [Tool: shopware-entity-search]
{
    "entity": "product",
    "criteria": "{\"includes\": {\"product\": [\"id\", \"name\", \"productNumber\", \"stock\"], \"product_manufacturer\": [\"id\", \"name\"]}, \"associations\": {\"manufacturer\": {}}}"
}
```

:::

## Working with orders

**Recent orders with line items and transactions:**

::: code-group

```json [Tool: shopware-entity-search]
{
    "entity": "order",
    "criteria": "{\"sort\": [{\"field\": \"createdAt\", \"order\": \"DESC\"}], \"limit\": 5, \"associations\": {\"lineItems\": {}, \"transactions\": {}}}"
}
```

:::

Since 6.7.18.0, you change states with `shopware-state-transition` in the `state` toolset. It replaces the deprecated `shopware-order-state`. `shopware-tool-search` no longer returns the old tool, and it will be removed in a future release. The tool takes record IDs, not order numbers, so find them first. See [shopware-state-transition](./tools-reference.md#shopware-state-transition).

**Find the IDs of an order, its transactions, and its deliveries:**

::: code-group

```json [Tool: shopware-entity-search]
{
    "entity": "order",
    "criteria": "{\"filter\": [{\"type\": \"equals\", \"field\": \"orderNumber\", \"value\": \"10001\"}], \"associations\": {\"transactions\": {}, \"deliveries\": {}}, \"includes\": {\"order\": [\"id\", \"orderNumber\", \"transactions\", \"deliveries\"], \"order_transaction\": [\"id\"], \"order_delivery\": [\"id\"]}}"
}
```

:::

**Preview shipping a delivery:**

::: code-group

```json [Tool: shopware-state-transition]
{"transitions": "[{\"entity\": \"order_delivery\", \"id\": \"<delivery-uuid>\", \"action\": \"ship\"}]", "dryRun": true}
```

:::

The dry run changes nothing. For each record, it returns:

- The current state in `from`
- Whether the action is valid, in `actionValid`
- The `availableTransitions`

**Execute the shipment:**

::: code-group

```json [Tool: shopware-state-transition]
{"transitions": "[{\"entity\": \"order_delivery\", \"id\": \"<delivery-uuid>\", \"action\": \"ship\"}]", "dryRun": false}
```

:::

**Preview full cancellation (order + transaction + delivery):**

::: code-group

```json [Tool: shopware-state-transition]
{
    "transitions": "[{\"entity\": \"order\", \"id\": \"<order-uuid>\", \"action\": \"cancel\"}, {\"entity\": \"order_transaction\", \"id\": \"<transaction-uuid>\", \"action\": \"cancel\"}, {\"entity\": \"order_delivery\", \"id\": \"<delivery-uuid>\", \"action\": \"cancel\"}]",
    "dryRun": true
}
```

:::

**Cancel the order and refund the paid transaction:**

::: code-group

```json [Tool: shopware-state-transition]
{
    "transitions": "[{\"entity\": \"order\", \"id\": \"<order-uuid>\", \"action\": \"cancel\"}, {\"entity\": \"order_transaction\", \"id\": \"<transaction-uuid>\", \"action\": \"refund\"}, {\"entity\": \"order_delivery\", \"id\": \"<delivery-uuid>\", \"action\": \"cancel\"}]",
    "dryRun": false
}
```

:::

A call takes at most 100 transitions. Before it applies anything, Shopware checks the first action of every record. Then it applies the transitions one by one, in the given order.

There is no batch transaction. On the first failure:

- The call stops.
- Transitions applied before the failure stay applied.
- `details.transitions` reports each transition with the status `applied`, `failed`, `notAttempted`, or `indeterminate`.

Never retry an `indeterminate` transition blindly. Read the record first, because the transition may already be applied.

Read `shopware://state-machines` to see all states and valid transition actions. The tool works for every entity with a state machine field. When an entity has more than one, name the field in `stateField`.

## System configuration

**Read all listing settings:**

::: code-group

```json [Tool: shopware-system-config-read]
{"key": "core.listing"}
```

:::

**Preview a config change:**

::: code-group

```json [Tool: shopware-system-config-write]
{"key": "core.listing.defaultSorting", "value": "\"price-asc\"", "dryRun": true}
```

:::

**Apply the change:**

::: code-group

```json [Tool: shopware-system-config-write]
{"key": "core.listing.defaultSorting", "value": "\"price-asc\"", "dryRun": false}
```

:::

## Creating and updating entities

**Create a product (preview first):**

::: code-group

```json [Tool: shopware-entity-upsert]
{
    "entity": "product",
    "payload": "{\"name\": \"New Product\", \"productNumber\": \"SW-NEW-001\", \"stock\": 100, \"taxId\": \"<tax-uuid>\", \"price\": [{\"currencyId\": \"<currency-uuid>\", \"gross\": 29.99, \"net\": 25.20, \"linked\": true}]}",
    "dryRun": true
}
```

:::

Use `shopware://currencies` to find `currencyId`. Use `shopware-entity-search` on `tax` to find `taxId`.

Since 6.7.18.0, pass `"mode": "create"` to make sure the call only creates records. If a record with the given id already exists, the call fails and writes nothing. The result names the operation of each record:

::: code-group

```json [Tool: shopware-entity-upsert]
{
    "entity": "tax",
    "payload": "{\"name\": \"Reduced rate\", \"taxRate\": 7}",
    "mode": "create",
    "dryRun": true
}
```

```json [structuredContent]
{"result": [{"entity": "tax", "ids": ["<tax-uuid>"], "operation": "insert"}], "_meta": {"dryRun": true}}
```

:::

A typo in a field name fails the whole call, both in the dry run and in the real write. The error points to the field and suggests the closest match:

```json
{"error": {"code": "unknown_field",
  "message": "record 0, /manusfacturerId: Unknown field \"manusfacturerId\" on \"product\". Did you mean \"manufacturerId\"?",
  "pointer": "/manusfacturerId", "recordIndex": 0, "details": {"suggestion": "manufacturerId"}}}
```

**Update an existing entity:**

::: code-group

```json [Tool: shopware-entity-upsert]
{
    "entity": "product",
    "payload": "{\"id\": \"<product-uuid>\", \"stock\": 50}",
    "mode": "update",
    "dryRun": false
}
```

:::

With `"mode": "update"`, the call fails if the id does not exist. It does not create a new product. Without `mode`, the default `upsert` creates each record that doesn't exist and updates each one that does.

**Change many records in one call (preview first):**

For imports and bulk changes, use `shopware-entity-sync`. This example adds a category to two products and removes another category from one of them. To remove a many-to-many link, delete it on the mapping entity:

::: code-group

```json [Tool: shopware-entity-sync]
{
    "operations": "[{\"key\": \"add-category\", \"entity\": \"product\", \"action\": \"upsert\", \"payload\": [{\"id\": \"<product-uuid-1>\", \"categories\": [{\"id\": \"<new-category-uuid>\"}]}, {\"id\": \"<product-uuid-2>\", \"categories\": [{\"id\": \"<new-category-uuid>\"}]}]}, {\"key\": \"remove-category\", \"entity\": \"product_category\", \"action\": \"delete\", \"payload\": [{\"productId\": \"<product-uuid-1>\", \"categoryId\": \"<old-category-uuid>\"}]}]",
    "dryRun": true
}
```

:::

The dry run runs every operation in one transaction and then rolls it back, so it changes nothing. For each record, it reports whether it would be inserted, updated, or deleted. If a record fails, the error names it in two ways:

- `recordIndex`, counted across the whole batch
- Its operation key in `details.operation`

To write, call again with `"dryRun": false`. See [shopware-entity-sync](./tools-reference.md#shopware-entity-sync).

## Analytics and reporting

**Count opt-in newsletter subscribers:**

::: code-group

```json [Tool: shopware-entity-aggregate]
{
    "entity": "newsletter_recipient",
    "aggregations": "[{\"type\": \"count\", \"name\": \"total\", \"field\": \"id\"}]",
    "filters": "[{\"type\": \"equals\", \"field\": \"status\", \"value\": \"optIn\"}]"
}
```

:::

**Average order value for the current month:**

::: code-group

```json [Tool: shopware-entity-aggregate]
{
    "entity": "order",
    "aggregations": "[{\"type\": \"avg\", \"name\": \"avgOrderValue\", \"field\": \"amountTotal\"}]",
    "filters": "[{\"type\": \"range\", \"field\": \"orderDateTime\", \"parameters\": {\"gte\": \"2026-04-01\"}}]"
}
```

:::

**Orders by month (date histogram):**

::: code-group

```json [Tool: shopware-entity-aggregate]
{
    "entity": "order",
    "aggregations": "[{\"type\": \"histogram\", \"name\": \"ordersByMonth\", \"field\": \"orderDateTime\", \"interval\": \"month\"}]"
}
```

:::

## Media and appearance

**Upload a product image from a URL:**

::: code-group

```json [Tool: shopware-media-upload]
{"url": "https://example.com/images/product.jpg", "productId": "<product-uuid>"}
```

:::

**Upload a logo and update the theme:**

**Step 1:** Upload the image:

::: code-group

```json [Tool: shopware-media-upload]
{"url": "https://example.com/logo.svg", "fileName": "shop-logo"}
```

:::

**Step 2:** Use the returned `mediaId` to update the theme:

::: code-group

```json [Tool: shopware-theme-config]
{
    "salesChannelId": "<sales-channel-uuid>",
    "action": "update",
    "config": "{\"sw-logo-desktop\": {\"value\": \"<mediaId>\"}}",
    "dryRun": false
}
```

:::

Read `shopware://sales-channels` to find `salesChannelId`.

## Using resources

**Find sales channel IDs:**
Read `shopware://sales-channels` to get all sales channels with IDs, names, types, and domains.

**Discover available flow events and actions:**
Read `shopware://business-events` and `shopware://flow-actions`.

**Check valid state transitions for orders:**
Read `shopware://state-machines` to see all states and valid transition actions for the order, delivery, and transaction state machines.

## Merchant workflow tools

The [SwagMcpMerchantTools](./shopware-extensions.md#swagmcpmerchanttools) plugin adds higher-level tools for merchant operations under the `merchant-*` namespace:

- Order summaries
- Customer lookup
- Product creation with human-readable parameters
- Revenue and bestseller reports
- Storefront search
- Cart management
- Checkout flows

That plugin's documentation has examples.
