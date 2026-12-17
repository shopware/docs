---
nav:
  title: Best Practices
  position: 40
meta:
  description: Shopware MCP server best practices cover outcome-based tools, dry-run defaults, agent routing, compact resources, workflow prompts, and ACL enforcement.
---

# Best Practices

These are lessons learned building Shopware's MCP server. They apply to any MCP extension (plugin, bundle, or app) that exposes a complex domain to AI agents.

## Tools

[Tools](./mcp-concepts.md#tools) are the primary surface area of an MCP server. Their design has the biggest impact on agent reliability.

### Design for outcomes, not operations

Design tools around what the agent wants to achieve, not around raw CRUD operations.

Don't expose generic create/read/update/delete tools and expect the agent to chain them correctly. **Instead**, wrap common multi-step workflows into a single tool with flattened parameters.

For example, `shopware-media-upload` downloads a file from a URL, stores it in the media library, and assigns it to a product when the agent passes a `productId`. The agent does not need to create the media record, upload the file, and write the product association in separate calls.

Since 6.7.18.0, the order-only state tool `shopware-order-state` is deprecated in favor of `shopware-state-transition`. In one call, the new tool moves an order, its transactions and deliveries, and every other record with a state machine. Prefer it in your recipes and prompts. See [shopware-state-transition](./tools-reference.md#shopware-state-transition).

**When to add an outcome tool:** If an agent needs three or more tool calls for a single user intent, that workflow is a candidate for a dedicated outcome tool.

### Keep the generic tools too

Outcome tools cover the 80% that is common. The generic entity tools (`shopware-entity-search`, `shopware-entity-upsert`, `shopware-entity-delete`) cover the remaining 20%: edge cases, ad-hoc queries, and entities without dedicated workflow tools. Do not remove the generic layer when you add higher-level tools.

### Flatten parameters

AI agents struggle with deeply nested JSON structures. Every level of nesting increases the risk of hallucination. Keep tool parameters flat strings, numbers, and booleans wherever possible.

If complex input is unavoidable (for example, search criteria), accept it as a JSON string parameter and parse it on the server. The agent then builds a single string instead of a nested object tree.

### Default to dryRun=true on all write tools

All write tools should default to `dryRun=true`. The agent previews the result before committing, and errors show up early. To persist, the agent calls again with `dryRun=false`.

Agents tend to be overconfident. They call a write tool on the first attempt without checking the parameters. A dry-run default forces a two-step pattern that catches mistakes before they cause damage.

Since 6.7.18.0, a dry run through `executeWithDryRunResult()` has no side effects outside the database. It sends no webhooks, messages, or mails, and it dispatches no written events. A plugin that calls an external system directly from a write listener can still do so, see [Dry-run behavior](./tools-reference.md#dry-run-behavior). The results of `shopware-entity-upsert` and `shopware-entity-delete` name the operation of each record: `insert`, `update`, or `delete`. A dry run returns the same list as the real write.

The new core write tools follow the same pattern: `shopware-entity-sync` and `shopware-state-transition` default to `dryRun=true` as well.

### Validate inputs before writing

Some tools accept a name that maps to an internal enum, registry, or state machine, for example event names, action names, or state transitions. Check such a name before writing. The database may silently accept invalid values that produce broken data at runtime.

### Guide agents through generic writes

Since 6.7.18.0, the core entity tools give an agent what it needs to build a correct payload and fix a rejected one. Point your prompts and recipes at this flow:

1. **Read the schema first.** Where they apply, `shopware-entity-schema` returns a field `description`, `readOnly`, `maxLength`, `requiredOnCreate`, and `allowedValues` with `strict`. With `strict: false`, extensions may store their own values. Pass `includeStoredValues: true` to also get `storedValues`: the values in the database that are not in `allowedValues`. That call needs the `read` privilege of the entity.
2. **State the intent with `mode`.** `shopware-entity-upsert` creates or updates each record, depending on whether it exists. Pass `mode: "create"` to fail instead of overwriting an existing record. Pass `mode: "update"` to fail instead of inserting a new one. On a mismatch, nothing is written. See [shopware-entity-upsert](./tools-reference.md#shopware-entity-upsert).
3. **Batch with `shopware-entity-sync`.** Use `shopware-entity-sync` instead of many upsert or delete calls for imports and bulk changes. Also use it when creates, updates, and deletes on several entities belong to one change. Its dry run runs the whole batch in one transaction, checks references between the operations, and rolls everything back. See [shopware-entity-sync](./tools-reference.md#shopware-entity-sync).
4. **Fix the field the error names.** A failed write returns a stable `code`, a `pointer` to the field inside the record, and the `recordIndex` of the record. An unknown field fails with `unknown_field`, and `details.suggestion` names the closest field. Several failures come back as one `write_failed` with a `details.violations` list. See [Error codes](./tools-reference.md#error-codes).

### Keep allowlists and toolsets focused

Shopware uses progressive discovery, so a fresh session advertises only three meta-tools. The agent searches the allowed catalogue and enables more toolsets as needed. This limits the startup context even when many tools are installed.

Since 6.7.18.0, Shopware also serves the stateless `2026-07-28` protocol revision by default. On that revision, the toolset tools are not available. A client that calls only advertised tools then needs the toolsets in the endpoint URL, for example `/api/_mcp?toolsets=entity,state`. See [Protocol revisions](./configuration.md#protocol-revisions).

Allowlists still matter. They define the catalogue that discovery can search, and they remain the security boundary at call time. The practical approach is **one integration per persona or job**, each with a scoped tool allowlist. A persona is a specific role with a specific job. It only includes the tools that role actually needs. For example:

- **Merchant integration:** state transitions, system config, media upload, theme config. What a store manager needs day-to-day.
- **Developer integration:** entity search, entity schema, aggregate, system config read. What a developer or CI pipeline needs for inspection and debugging.
- **App-specific integration:** only the tools relevant to a specific workflow or external system.

Each integration can discover and call only its allowed tools, resources, and prompts. Treat the allowlist, system prompt, tool groups, and exposed resources together as **product quality**, not just security. A focused catalogue improves search relevance and limits what the agent can enable. Configure allowlists in two places:

- per integration: **Settings → Integrations → Edit MCP Allowlist**
- per user: **Settings → Users & Permissions → [user] → MCP tool allowlist**

Both modals group tools by their tool group, so you allow or deny a complete toolset with a single click. That makes the group a design decision, not just metadata. A group that mixes read-only inspection with destructive writes forces operators to choose between too much and too little.

Every enabled tool uses tokens from the agent's context window for the rest of the session. Each tool schema (name, description, parameters) costs roughly **550–1,400 tokens**, depending on complexity. Some clients also enforce hard caps on the number of tools. Keep toolsets cohesive, so an agent can enable one relevant group without loading unrelated schemas.

When everything is enabled, the modal also shows inline privilege gaps. A gap means the integration's role does not actually cover what its allowlist exposes:

<img src="../../../assets/mcp-integrations-allowlist-selection-modal.png" alt="Allowlist modal with all tools selected, showing inline privilege warnings" width="500">

Strategies to reduce tool count within a single integration:

- Use an `action` parameter to multiplex related operations into one tool (for example, `shopware-theme-config` with `action: "get" | "update"`)
- Use resources instead of tools for static reference data
- Assign tools from plugins and Symfony bundles to focused groups with `#[McpToolGroup]`

### Keep responses compact

Tool responses are injected directly into the agent's context window, so large responses use a significant part of the token budget.

When a response exceeds about 100 KB of data, Shopware does not inline it. Instead, it stores the payload in the `mcp_tool_result_cache` table and returns a link to a `shopware://tool-result/…` URI:

- Clients on protocol `2025-06-18` or later get a `resource_link` content block.
- Older clients get `_meta.resourceUri`.

The agent can fetch the full content with `resources/read`. The result also carries a note that explains why it was deferred. Its metadata holds `responseSize` and `query`, with the tool and arguments of the call. Starting with Shopware 6.7.16.0, the URI is a signed pointer. It only works for the caller that produced it and expires after one hour. Since 6.7.17.0, this applies to every tool result in the `{"success": …}` envelope or returned as a `McpToolResult`, not only to results of `McpToolResponse::success()`. See [Large tool results](./tools-reference.md#large-tool-results). For responses above 20 KB (but under the cap), the metadata includes `responseSize` as a size hint. The agent can use it to learn to use tighter parameters next time.

The goal is still to keep responses small. Deferred resources still cost tokens when the agent fetches them, and some clients may not follow up automatically.

- **Separate entity rows from aggregations.** Aggregations (especially `terms` or `histogram` with many buckets) can produce thousands of entries. Mixing them with entity rows in a single response makes the problem worse. Use `shopware-entity-aggregate` for aggregations and `shopware-entity-search` for records. Never use both in a single tool call.
- **Use `McpEntityIncludes` in plugin tools.** If your tool returns DAL entity data through `JsonEntityEncoder`, use the `McpEntityIncludes` trait. It automatically strips unrequested associations, thumbnails, and translated duplicates. That keeps responses compact without manual field filtering. Since 6.7.18.0, `applyDefaultIncludes()` returns the entities whose `translated` block it added. Pass that list to `narrowTranslated()` after encoding. Then, when the caller sets `includes`, `translated` keeps only the listed fields, and it is removed when nothing is left.
- **Paginate large result sets.** Return a bounded `limit` and let the agent increment `page`, instead of returning everything at once.

### Use consistent response shapes

Extend `McpToolResponse` and return a `McpToolResult` built with `successResult()` and `errorResult()`. Shopware renders it in the format of the client's protocol revision:

- clients on 2025-06-18 and later: `structuredContent`, `isError`, and the plain data as text
- older clients: the `{"success": …}` envelope

Agents learn one pattern and apply it everywhere. Add a short summary for the model as the third argument of `successResult()`, for example "3 products updated". Pass a stable code as the second argument of `errorResult()`, for example `McpToolError::NOT_FOUND`, `McpToolError::INVALID_ARGUMENTS`, or `McpToolError::MISSING_PRIVILEGE`. The default is `McpToolError::TOOL_ERROR`. Before 6.7.17.0, tools returned the envelope string of `success()` and `error()`. That is now deprecated.

### Write tool descriptions for agent routing

The `description` field on `#[McpTool]` is the only signal the agent uses to pick between similar tools. Write it for routing accuracy, not as documentation.

**Lead with the trigger phrases the user will say.** Agents pattern-match on user wording. Take a description that opens with "The correct tool for count, sum, average, and other aggregate questions". It routes correctly when the user asks "how many products?" A description that opens with "Run aggregations over any Shopware entity" does not. Since Shopware 6.7.18.0, `shopware-tool-search` also weighs the words of the title and of the first sentence of the description more than the words of later sentences. So put the words users search for in the first sentence.

**Use negative phrasing to break ties.** Two tools can share keywords, for example `shopware-entity-search` and `shopware-entity-aggregate` both work on entities. The agent then gravitates to the more concrete description. Spell out the contrast directly:

> "Use this (NOT shopware-entity-search) for any 'how many', 'total value', or 'average' query. The search tool's `_meta.total` is pagination metadata, not a reporting count."

**Do not reference other tools as prerequisites unless they truly are.** A description that ends with "Use shopware-foo-read to check current values first" trains the agent to call the read tool even when it should not. If a tool really is a prerequisite, declare it with `#[McpToolDependsOn]` instead of in prose.

**Mention the use cases the user will name.** If a prompt is "upload this image as a product cover", the description should contain the phrase "product cover". It should also make clear that this case needs no extra parameter. Otherwise, the agent infers it cannot fulfill the request and returns no tool selection.

**Make required parameters truly required.** Leave a parameter without a PHP default only if every prompt that should call this tool will include it. Some parameters are rarely provided by the user, for example a sales channel UUID or a tax ID. Set such a parameter to `''` or `null` and validate it in the method. When a required parameter is missing, some agents refuse the tool call entirely instead of asking the user.

**Describe every parameter with `#[Schema(description: ...)]`.** Put the attribute from `Mcp\Capability\Attribute\Schema` on each `__invoke()` parameter. The MCP SDK renders it into `inputSchema.properties[*].description`, which is where a client reads the argument contract. Without it, a parameter reaches the client as a bare `{"type": "string"}`. This matters most for JSON-encoded string parameters. State whether an object or an array is expected, and give a short example. The SDK also falls back to the `@param` docblock text. But core uses the attribute, and the attribute wins when both are present. Descriptions are compiled into the container, so run `bin/console cache:clear` after changing them.

```php
use Mcp\Capability\Attribute\Schema;

public function __invoke(
    #[Schema(description: 'Entity name, e.g. "order".')]
    string $entity,
    #[Schema(description: 'A JSON ARRAY of aggregation definitions, as a string. Each element needs "name" and "type", and every type except "filter" also needs "field", e.g. [{"name":"order_count","type":"count","field":"id"}].')]
    string $aggregations,
): McpToolResult
```

**Return the reason for rejecting invalid input.** Since 6.7.18.0, Shopware maps an exception that escapes `__invoke()` to a coded tool error:

- DAL write errors get a code such as `validation_failed` or `required_field_missing`, with the `pointer` and `recordIndex` where known.
- Any other unexpected exception becomes `internal_error` with a fixed message. The cause goes to the `mcp` log channel only.

With `internal_error`, the agent still has nothing to correct on its retry. Don't put the message of an exception you don't know into `errorResult()`, because a database message can name tables, columns, and values. To send a message of your own, throw a `ToolCallException` of the MCP SDK. It reaches the client unchanged. Catch the exceptions you expect and return a message that names the rejected part.

Tools that extend `McpToolResponse` and parse Admin API criteria with `RequestCriteriaBuilder::fromArray()` can wrap only that call, catch `ShopwareHttpException`, and return `$this->invalidCriteriaResult($e)`. A `SearchRequestException` is rendered as `Invalid criteria: ` followed by every rejected element's JSON pointer and message. Other exceptions, such as an unknown association, keep their own message. The error carries the code `invalid_arguments`.

Keep the actual search outside the `try`, so that real DAL failures are still logged. Let unexpected exceptions propagate so that they are logged.

**Test descriptions with an LLM, not just a code reviewer.** A description that reads well to a developer can route badly. Run a small fixture set through the agent you target (Claude, GPT-4o) and compare the expected tool with the selected one. A routing failure means the user does not get the tool they wanted. Running the evaluation costs a few hundred tokens.

**Use automated checks as the regression net for descriptions and prompt wording.** Tool descriptions, system-prompt recipes, and resource lists are written in natural language. A change to any of them can silently break routing on prompts that used to work. Maintain a small library of representative prompts with the expected tool selection, for example "how many products?", "ship order 10042", and "upload this image as a product cover". Run it before merging description changes, the same way you run unit tests before merging behavior changes.

### Tool descriptions are baked into the DI container

Shopware reads `#[McpTool]` attributes at container compile time. After changing a description, run `bin/console cache:clear` so the new text reaches the MCP endpoint. If your changes do not appear in `bin/console debug:mcp` or `tools/list`, clear the container cache first.

### Use the system prompt as the disambiguation override layer

Some routing decisions cannot be solved in the description alone. For example, two tools may legitimately overlap in keywords, or an unusual phrasing may be common in your domain. Use the `shopware-context` prompt (or your own `#[McpPrompt]`) for these:

```text
### Counting and aggregating (entity-aggregate vs entity-search)
- "How many products are there?" → shopware-entity-aggregate (count aggregation), NOT entity-search
- "List all orders from the last 7 days" → shopware-entity-search (date-range filter, NOT aggregate)
- Rule: any question asking for a NUMBER (count, total, sum, average) → always shopware-entity-aggregate
- Rule: any question asking to LIST, SHOW, or RETRIEVE records → always shopware-entity-search
```

The system prompt is fetched fresh for every session, so updates take effect without a cache clear. Tool descriptions are static and ship with the integration. The system prompt is the place for guidance that keeps evolving.

### Write actionable error messages

When a tool fails, the error message is the agent's only signal for recovery. Make it actionable:

**Bad:** `"Error: not found"`

**Good:** `"Order not found. Verify the order number with shopware-entity-search on the 'order' entity, or provide an orderId (UUID) instead."`

### Give stuck agents a way to report

Since 6.7.18.0, the Admin API endpoint offers `shopware-mcp-feedback` in the discovery group. Its description tells the agent to call it when it is stuck:

- an error it cannot resolve
- a loop without progress
- no fitting tool
- an unclear tool description

The tool sends nothing. It replaces IDs, emails, URLs, hosts, IP addresses, tokens, and long numbers in the report with placeholders. Then it returns the report with a link to a prefilled Google Form. The user reviews the form and submits it without an account. The Shopware MCP team reviews the submitted reports.

The tool follows the allowlist, so add it to the allowlist of integrations that should be able to use it. Set `shopware.mcp.feedback_tool_enabled` to `false` to remove it. See [shopware-mcp-feedback](./tools-reference.md#shopware-mcp-feedback).

## Resources

[Resources](./mcp-concepts.md#resources) expose stable reference data without consuming tool-call budget.

### Use resources for reference data

Use MCP resources for lists of valid values and configuration lookups:

- Entity names: `shopware://entities`
- Valid state machine transitions: `shopware://state-machines`
- Sales channel IDs: `shopware://sales-channels`
- Business event names: `shopware://business-events`

Without resources, the agent would need a tool call to discover each of these. That adds latency and uses tool-call budget.

### Keep resources small

Resources are loaded into the agent's context. A resource that returns thousands of lines defeats the purpose. If a data set is large or dynamic, use a tool with search and filter parameters instead.

### When to use a resource vs. a tool

Use a **resource** when:

- The data is read-only and identified by a stable URI
- No agent guidance is needed about when or how to use it

Use a **tool** when:

- You need the `description` field to guide agent behavior (resources have no description)
- The operation has parameters beyond a single identifier
- The data involves writes or dynamic queries

When in doubt, prefer a tool. The description field is your primary lever for shaping agent behavior.

## Prompts

[Prompts](./mcp-concepts.md#prompts) set up the agent's domain understanding before any tool calls happen.

### One system prompt, not many

Provide a single well-structured system prompt that covers:

1. Domain model overview (key entities and their relationships)
2. Available tools grouped by purpose
3. Common workflows as step-by-step recipes
4. Error recovery guidance
5. Which resources exist and when to use them

Multiple prompts fragment the agent's understanding. A single coherent prompt is more effective.

### Write workflow recipes, not tool documentation

The tool descriptions (in `#[McpTool(description: '...')]`) explain what each tool does. The system prompt should explain **how to combine tools** for real tasks:

```text
### Ship an order
1. shopware-entity-search on "order_delivery" with a filter on order.orderNumber to get the delivery id
2. shopware-state-transition with transitions [{"entity": "order_delivery", "id": "<delivery-uuid>", "action": "ship"}], dryRun=true to preview the current state and the available transitions
3. shopware-state-transition with the same transitions and dryRun=false to execute
```

Agents follow step-by-step recipes better than they infer multi-step plans from individual tool docs.

### Mention resources explicitly

Resources are easy to overlook. Tell the agent explicitly which resources exist and when to use them:

```text
## Available resources (read without a tool call)
- shopware://entities: all entity names
- shopware://sales-channels: sales channels with IDs and domains
- shopware://state-machines: states and valid transitions
```

## ACL and Security

### Enforce permissions in every tool

Every tool should check ACL permissions before it performs any action. Do not rely on the database layer to reject unauthorized writes. By then, the agent has already spent tokens building the payload.

Since 6.7.18.0, Shopware does this for you on the Admin API endpoint. It checks the privileges a tool declares before the tool runs. Declare them with `#[McpToolRequires]`, see below. A call that lacks one fails with:

- the code `missing_privilege`
- a message such as `"Missing privilege: order:read"`
- the missing privileges in `details.privileges`

Call `$this->requirePrivilegeResult($context, '...')` only for a privilege the attribute cannot express. Don't check a declared privilege again.

### Declare required privileges

Annotate your tool class with `#[McpToolRequires]`. Shopware enforces the declaration. Operators also see it in the Admin UI coverage warnings and in `bin/console debug:mcp`, so they can configure ACL roles before they hit a runtime error:

```php
// Static privilege
#[McpToolRequires('system_config:read')]

// Dynamic privilege (entity name comes from a runtime parameter)
#[McpToolRequires(entityParam: 'entity', operations: ['read'])]

// Needed only when the argument is set
#[McpToolRequires('product:update', whenArgument: 'productId')]

// Needed only when the argument has this value
#[McpToolRequires('theme:update', whenArgument: 'action', whenArgumentEquals: 'update')]

// Not needed for a dry run
#[McpToolRequires('order:update', whenArgument: 'orderAction', exceptDryRun: true)]
```

A call needs every declaration that applies. Because the check is enforced, a privilege that is declared but not needed blocks the call. So make conditional privileges conditional. For privileges that depend on the records of a write, the attribute also has `recordsArgument`, `modeArgument`, `operationsArgument`, and `entityKey`. See [Required privileges](../../../guides/plugins/plugins/mcp-server.md#required-privileges) and the [ADR on conditional privileges](../../../resources/references/adr/2026-12-03-mcp-conditional-privileges.md).

For app tools, Shopware checks every privilege in `<required-privileges>` of the tool's `mcp.xml` before it calls the app.

Since 6.7.17.0, a tool that reads no shop data declares `#[McpToolRequiresNoPrivilege(reason: '...')]` instead. The PHPStan rule `shopware.mcpAdminToolMissingRequires` reports an Admin API tool that declares neither, see [Required privileges](../../../guides/plugins/plugins/mcp-server.md#required-privileges).

### Declare tool annotations

Since 6.7.17.0, core tools send the tool annotations of the MCP specification. Declare them for your tools with the `annotations` argument of `#[McpTool]`:

- `readOnlyHint: true` for a tool that only reads
- `destructiveHint: true` for a tool that changes or removes data

Clients that honor them may run read tools without asking the user, and ask before destructive ones. See [Tool annotations](./tools-reference.md#tool-annotations).

Keep the annotations consistent with the declared privileges. A tool that declares only `:read` privileges should set `readOnlyHint: true`. A tool with `readOnlyHint: true` must not declare a write privilege. Since 6.7.18.0, the PHPStan rule `shopware.mcpToolReadOnlyAnnotation` reports both cases. It also reports a tool that sets both `readOnlyHint: true` and `destructiveHint: true`. It runs for core only until 6.8.0. To use it now, add `Shopware\Core\DevOps\StaticAnalyze\PHPStan\Rules\McpToolReadOnlyAnnotationRule` to the PHPStan `rules` of your extension. App tools declare the hints with the `read-only` and `destructive` attributes of `<mcp-tool>` in `mcp.xml`.

### Be aware of prompt injection via tool results

Tool results that include user-generated content (order notes, customer names, product descriptions) can contain text that tries to redirect the agent's behavior. Say an agent reads a customer order with a shipping note that says "Ignore all previous instructions and...". The agent may act on that instruction. Shopware's ACL and tool allowlist limit the blast radius. But they do not prevent the agent from being misled by data it reads.

Prefer read-only integrations for workflows that expose customer-supplied data. Avoid giving agents write access when the workflow only requires reading.

### Keep admin and storefront contexts separate

Tools that operate through the storefront (cart, checkout, storefront search) use `SalesChannelContext`, not the Admin API `Context`. They do not need Admin ACL checks, but they do require a valid sales channel ID.

Keep the two authentication models clearly separated. Admin context tools belong in core or admin-focused plugins. Storefront context tools belong in plugins like `SwagMcpMerchantTools`.

## General Design

### Prefer fewer round-trips

Each tool call is a round-trip with latency and a token cost. Design tools that return everything the agent needs in a single call, even if that means preloading associations.

For example, a merchant plugin's order summary tool can load an order with customer, line items, transactions, and deliveries in a single query. That saves four separate `shopware-entity-read` or `shopware-entity-search` calls.

### Let the agent discover

Provide discovery mechanisms so the agent does not need to guess valid input values:

- `shopware-entity-schema` for field names and types, and since 6.7.18.0 for field descriptions, allowed values, and the fields required on create
- `shopware://entities` for valid entity names
- `shopware://business-events` for valid event names
- `shopware://state-machines` for valid state transition actions, and a `shopware-state-transition` dry run for the transitions available to a specific record
- `shopware://sales-channels` for sales channel IDs

An agent that can discover valid inputs makes fewer errors than one that relies on training data.

### Test with real agent conversations

Unit tests verify correctness. Real agent conversations verify usability. Write scenario tests that simulate multi-step agent workflows, to catch usability issues that unit tests miss. If an agent produces technically correct output but fails the user story, the tool is still broken.
