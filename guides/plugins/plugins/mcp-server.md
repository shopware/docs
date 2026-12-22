---
nav:
  title: MCP Server Extension
  position: 80

---

# Extending the MCP Server via Plugin

Shopware plugins and Symfony bundles can add custom tools, prompts, and resources to the MCP server. This guide covers plugins. A plugin runs as PHP inside the Shopware process, with full DAL access and the Shopware plugin lifecycle.

Use a plugin when:

- Your tool needs deep access to DAL repositories, services, or the Symfony container
- You want to ship via the Shopware Marketplace
- Your capability is tightly coupled to Shopware's plugin lifecycle (install, activate, deactivate)

For capabilities that run remotely or through webhooks, see [Extending via App](../apps/mcp-server.md). For a side-by-side comparison of all three extension types, see [Extending the MCP Server](../../../products/tools/mcp-server/extending.md).

:::info Version requirements
This guide describes Shopware 6.7.14.0 and later. Earlier 6.7 versions need `MCP_SERVER=1` in the environment. They also have no tool groups or toolsets, so skip [Step 2](#step-2-assign-a-tool-group) there. See the [Upgrade notes](../../../products/tools/mcp-server/upgrade-notes.md) for details.

The examples use two APIs added in 6.7.17.0:

- the `McpToolResponse` helpers that end in `Result`, such as `successResult()`
- the `description` argument of `#[McpToolGroup]`

On earlier versions, return the string of `success()` and `error()` instead (see [Returning a string is deprecated](#returning-a-string-is-deprecated)), and leave out the `description` argument. The `annotations` argument of `#[McpTool]` comes from the MCP SDK and also works on 6.7.16.0.

Since 6.7.18.0, Shopware enforces the privileges a tool declares with `#[McpToolRequires]` before the tool runs. That is why the examples don't check them in `__invoke()`. On earlier versions, the attribute is declarative only. Call `$this->requirePrivilegeResult()` for every declared privilege yourself, see [Required privileges](#required-privileges).
:::

## Naming convention

All capability names must only contain `a-zA-Z0-9_-` (no dots). To avoid conflicts, start each name with a hyphen-separated vendor prefix:

- **Core:** `shopware-{name}` (reserved, do not use in extensions)
- **Plugin / Bundle:** `{vendor-name}-{tool-name}` (for example, `swag-erp-sync-orders`)
- **App:** `{app-name}-{tool-name}` (prefixed automatically)

The same convention applies to tools, prompts, and resources.

## Plugin structure

```text
custom/plugins/SwagMyPlugin/
├── composer.json
└── src/
 ├── SwagMyPlugin.php              # Plugin class
 ├── Mcp/
 │   └── Tool/
 │       └── MyTool.php            # MCP tool class
 └── Resources/
 └── config/
 └── services.php          # Service registration
```

## Step 1: Create the tool class

The example needs Shopware 6.7.17.0 or later, see [Version requirements](#extending-the-mcp-server-via-plugin). Put the `#[McpTool]` attribute on the **class**, not on `__invoke()`. Extend `McpToolResponse` to get the helpers that build the result, and return a `McpToolResult`.

```php
<?php declare(strict_types=1);

namespace Swag\MyPlugin\Mcp\Tool;

use Mcp\Capability\Attribute\McpTool;
use Mcp\Capability\Attribute\Schema;
use Mcp\Schema\ToolAnnotations;
use Shopware\Core\Framework\DataAbstractionLayer\EntityRepository;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Criteria;
use Shopware\Core\Framework\Mcp\Attribute\McpToolDependsOn;
use Shopware\Core\Framework\Mcp\Attribute\McpToolGroup;
use Shopware\Core\Framework\Mcp\Attribute\McpToolRequires;
use Shopware\Core\Framework\Mcp\Context\McpContextProvider;
use Shopware\Core\Framework\Mcp\Result\McpToolResult;
use Shopware\Core\Framework\Mcp\Tool\McpToolResponse;

#[McpTool(
    name: 'swag-my-plugin-orders',
    title: 'Order List',
    description: 'List recent orders for a given customer email.',
    annotations: new ToolAnnotations(readOnlyHint: true),
)]
#[McpToolGroup('swag-my-plugin', description: 'Orders and customers of My Plugin. Enable it for questions about a customer\'s orders.')]
#[McpToolDependsOn('shopware-entity-schema')]
#[McpToolRequires('order:read')]
class MyTool extends McpToolResponse
{
    public function __construct(
        private readonly EntityRepository $orderRepository,
        private readonly McpContextProvider $contextProvider,
    ) {
    }

    public function __invoke(
        #[Schema(description: 'The customer\'s email address.')]
        string $email,
        #[Schema(description: 'How many orders to return, newest first.')]
        int $limit = 10,
    ): McpToolResult
    {
        // order:read is declared with #[McpToolRequires] and checked before __invoke() runs
        $context = $this->contextProvider->getContext();

        $criteria = new Criteria();
        $criteria->addFilter(/* ... */);
        $criteria->setLimit($limit);

        $orders = $this->orderRepository->search($criteria, $context);

        return $this->successResult(
            array_values($orders->map(fn($o) => ['id' => $o->getId(), 'orderNumber' => $o->getOrderNumber()])),
            ['total' => $orders->getTotal()],
        );
    }
}
```

**Key rules:**

- `#[McpTool]` goes on the class, not on `__invoke()`. The MCP compiler reads class-level attributes and silently ignores method-level ones.
- `title` is optional. If you set it, MCP clients (Claude Desktop, Cursor, etc.) show it in their tool list instead of the machine-readable `name`. Leave it out if you have no better label.
- Names must only contain `a-zA-Z0-9_-`.
- Parameter types on `__invoke()` are mapped to JSON schema. Supported types are `string`, `int`, `float`, and `bool`. A parameter with a default value is optional.
- Describe each `__invoke()` parameter with `#[Schema(description: '...')]` from `Mcp\Capability\Attribute\Schema`. The MCP SDK copies the text into the parameter's `description` in `inputSchema`. A `@param` docblock works as a fallback. Core uses the attribute, and the attribute wins when both are present. See [Best Practices](../../../products/tools/mcp-server/best-practices.md#write-tool-descriptions-for-agent-routing).
- Get the request context from `McpContextProvider::getContext()`, injected through the constructor. Don't add a `Context` parameter to `__invoke()`, because the MCP SDK does not inject it there.
- Declare the privileges of the tool with `#[McpToolRequires]`. Since 6.7.18.0, Shopware checks them before `__invoke()` runs, so don't check them again in the tool. Use `requirePrivilegeResult()` only for a privilege the attribute cannot express. Check its return value with `if ($error = $this->requirePrivilegeResult(...)) { return $error; }`. See [Required privileges](#required-privileges).
- Never use `Context::createDefaultContext()` inside a tool. It bypasses the integration's ACL. Use `McpContextProvider::getContext()` instead.
- Declare `__invoke(): McpToolResult` and return the result of `$this->successResult()` or `$this->errorResult()`. `successResult()` takes the data, the metadata, and an optional summary for the model. Shopware renders the result in the format of the client's protocol revision. It stores results larger than about 100 KB, see [Response format](../../../products/tools/mcp-server/tools-reference.md#response-format). A tool that only has text for the model returns `McpToolResult::text('…')`.
- Pass a stable error code as the second argument of `$this->errorResult()`. Take it from `Shopware\Core\Framework\Mcp\Result\McpToolError`, for example `McpToolError::NOT_FOUND` or `McpToolError::INVALID_ARGUMENTS`. The default is `McpToolError::TOOL_ERROR`. The third argument takes error details, for example the rejected fields. Don't put the message of an unexpected exception into `errorResult()`, see [Unhandled exceptions](#unhandled-exceptions).
- Declare the tool annotations of the MCP specification with the `annotations` argument of `#[McpTool]`:

    - `readOnlyHint: true` for a tool that only reads
    - `destructiveHint: true` for a tool that changes or removes data

    MCP clients use the annotations to decide when to ask the user before a call. Core tools send them since 6.7.17.0, see [Tool annotations](../../../products/tools/mcp-server/tools-reference.md#tool-annotations). Keep the hint consistent with the declared privileges:

    - A tool whose `#[McpToolRequires]` privileges are all `:read` privileges states `readOnlyHint`.
    - A tool with `readOnlyHint: true` declares no other privilege.
    - An explicit `readOnlyHint: false` is fine for a tool that changes data no privilege covers, such as a cart.

    Since 6.7.18.0, the PHPStan rule `shopware.mcpToolAnnotation` checks this, conditional privileges included. It also reads the literal privileges a tool checks itself with `requirePrivilegeResult()`. It reports two more cases: a tool that sets both `readOnlyHint: true` and `destructiveHint: true`, and a tool with `destructiveHint: false` and a `:delete` privilege. Until 6.8.0, the rule is in `core-rules.neon` only. To check your tools, add it to the `rules` of your `phpstan.neon`:

    ```neon
    rules:
        - Shopware\Core\DevOps\StaticAnalyze\PHPStan\Rules\McpToolAnnotationRule
    ```

- A tool can declare the JSON Schema of its result with the `outputSchema` argument of `#[McpTool]`. Since 6.7.17.0, the MCP SDK checks `structuredContent` against it. A result that does not match is sent with `isError: true`. Return `new \stdClass()` for an empty object, because `[]` is sent as an array:

    ```php
    #[McpTool(
        name: 'swag-my-plugin-order-count',
        description: 'Count the orders of a customer.',
        outputSchema: [
            'type' => 'object',
            'properties' => ['count' => ['type' => 'integer']],
            'required' => ['count'],
        ],
    )]
    ```

- Since 6.7.16.0, a `%` in a description or schema is kept as written. Before, text between two `%` without whitespace (for example "5%-10%") was read as a container parameter and broke the MCP endpoint. If you wrote `%%` as a workaround, remove it. Otherwise the description now shows `%%`.

### Read tools

Since 6.7.18.0, the core read tools read with DAL inheritance. A variant is searched, filtered, and returned with the values it inherits from its parent product. To get the same behavior in a read tool of your own, use `withInheritance()` of `McpToolResponse`. It returns a copy of the context with inheritance enabled:

```php
$context = $this->withInheritance($this->contextProvider->getContext());
```

Don't call `setConsiderInheritance()` on the context of `McpContextProvider`, because the rest of the request shares that object. Write tools keep the unchanged context.

A tool that returns entities through `JsonEntityEncoder` can use the `McpEntityIncludes` trait (`@experimental`). Its `applyDefaultIncludes()` sets compact default `includes` when the caller sends none. Otherwise, it adds the `translated` block. Since 6.7.18.0, it returns the entities whose `translated` block it added. Pass that list to `narrowTranslated()` after encoding. Then `translated` keeps only the translated fields the caller listed in `includes`:

```php
$narrowedEntities = $this->applyDefaultIncludes($definition, $criteria);

$entity = $repository->search($criteria, $context)->getEntities()->get($id);

return $this->successResult($this->narrowTranslated(
    $this->encoder->encode($criteria, $definition, $entity, '/api'),
    $definition,
    $criteria,
    $narrowedEntities,
));
```

### Write tools and dry runs

A write tool previews its changes with `executeWithDryRunResult()`. The helper runs the operation in a database transaction and always rolls it back:

```php
if ($dryRun) {
    return $this->executeWithDryRunResult($this->connection, $context, fn (): McpToolResult => $this->write($payload, $context));
}

return $this->write($payload, $context);
```

Since 6.7.18.0, the context carries the state `Context::DRY_RUN` next to `Context::SKIP_TRIGGER_FLOW` while the operation runs. During that time, Shopware:

- does not dispatch `EntityWrittenContainerEvent`: no cache invalidation, no indexing, no update of the search cluster, and your listeners of that event don't see the write
- does not run the `addSuccess()` callbacks of `EntityWriteEvent` and `EntityDeleteEvent` (error callbacks still run)
- delivers and queues no webhooks of apps or users
- drops every message newly dispatched to the default message bus
- sends no mail through `MailSender`
- triggers no flows

A dry run does not cover code that reacts to the write in another way, for example:

- a listener of `EntityWriteEvent`
- your tool itself calling an external system
- code that sends mail without `MailSender`

Such code checks `$context->hasState(Context::DRY_RUN)` and skips the call.

Do not call `createVersion()` or `merge()` of a repository in a dry run. Both still dispatch their written events.

Since 6.7.18.0, when the operation throws, `executeWithDryRunResult()` rolls back and rethrows the exception. Shopware then reports it with the same code and pointer as a failed real write, see [Unhandled exceptions](#unhandled-exceptions). If the rollback fails, the client receives `internal_error` with the message "Dry-run rollback failed: data may have been persisted." Before 6.7.18.0, the helper returned the exception message as an error result.

A dry run needs the same declared privileges as the write. To let a caller without the write privilege run the preview, add `exceptDryRun: true` to that privilege, see [Required privileges](#required-privileges).

To list what a write did, pass the `EntityWrittenContainerEvent` to `$this->formatWriteResults()` (available since 6.7.18.0). It returns one entry per entity and operation. Each entry has the `operation` the DAL reports for each record: `insert`, `update`, or `delete`. It also lists the entities the write touched on the side, such as the translation of a product. For an entity without an `id`, the `ids` are objects of its primary key fields. The older `formatWriteEvents()` labels every entry with the operation you pass in. It is deprecated since 6.7.18.0 and is removed in 6.8.0.

### Returning a string is deprecated

:::warning
Before 6.7.17.0, tools returned the `{"success": …}` JSON string that `$this->success()`, `$this->error()`, and the other string helpers build. Since 6.7.17.0, returning a string from a PHP tool is deprecated. This covers strings built with the helpers, strings built by hand, and plain text. A string keeps working in 6.7, including for tools that declare `__invoke(): string`. But it can't carry a summary or error details.

The string helpers are marked `@deprecated tag:v6.8.0`. They trigger a deprecation, and they throw once the `v6.8.0.0` feature flag is active. To find the calls that are left, run your tests with `V6_8_0_0=1` in your `.env.local` or test environment, see [Testing upcoming changes with feature flags](../../upgrades-migrations/testing-upcoming-changes.md). Replace each call with its counterpart:

| Deprecated                 | Replacement                      |
| -------------------------- | -------------------------------- |
| `success()`                | `successResult()`                |
| `error()`                  | `errorResult()`                  |
| `requirePrivilege()`       | `requirePrivilegeResult()`       |
| `missingPrivilegesError()` | `missingPrivilegesResult()`      |
| `invalidCriteriaError()`   | `invalidCriteriaResult()`        |
| `decodeJsonOrError()`      | `decodeJsonOrErrorResult()`      |
| `executeWithDryRun()`      | `executeWithDryRunResult()`      |
| Plain text                 | `McpToolResult::text('…')`       |

The PHPStan rule `shopware.mcpToolLegacyStringResult` reports a `#[McpTool]` method whose native return type is one of these:

- `string` or `?string`
- a union containing `string`
- `mixed`
- missing

The rule is in `core-rules.neon`, not in the `rules.neon` that [Required privileges](#required-privileges) uses. To check your tools, add it to the `rules` of your `phpstan.neon`:

```neon
rules:
    - Shopware\Core\DevOps\StaticAnalyze\PHPStan\Rules\McpToolLegacyStringResultRule
```

:::

### Deprecating a tool

Since 6.7.18.0, you can mark a tool you plan to remove with two `meta` keys of `Shopware\Core\Framework\Mcp\McpCapabilityCatalog`:

```php
#[McpTool(
    name: 'swag-order-export',
    description: 'Deprecated, use swag-report-export instead. ...',
    meta: [McpCapabilityCatalog::META_DEPRECATED => true, McpCapabilityCatalog::META_REPLACED_BY => 'swag-report-export'],
)]
```

`META_DEPRECATED` counts only when it is `true`. `META_REPLACED_BY` is optional and names the replacing tool. Both keys show up in two places:

- The tool entries of `GET /api/_action/mcp/tools` and `GET /api/_action/mcp/capabilities` return them as `deprecated` and `replacedBy`.
- The MCP allowlist in the Administration shows a "Deprecated" badge.

Keep the deprecation in the `description` as well, because the model reads the description.

## Step 2: Assign a tool group

In an in-process extension (a plugin or a Symfony bundle), assign every tool to a focused group with `#[McpToolGroup]`:

```php
#[McpToolGroup('swag-my-plugin')]
```

Groups organize tools in the Administration allowlist and in `debug:mcp`. Each group also becomes a toolset that an MCP client can enable for its current session. Use a stable, hyphenated name. The group should keep related tools together without loading unrelated schemas. A tool belongs to exactly one group, so you can't repeat the attribute. Shopware generates the toolset title from the group name: `swag-my-plugin` becomes "Swag my plugin tools".

Since 6.7.17.0, `#[McpToolGroup]` takes an optional `description` of the whole toolset. `shopware-toolsets-list` and `shopware-toolset-enable` return it, so a model can tell which toolset fits a task. Set it on one tool of the group:

```php
#[McpToolGroup('swag-report', description: 'Revenue, bestseller and customer reports for a date range. Enable it for questions about sales figures.')]
```

Without a description, the toolset gets the generated text `Tools explicitly assigned to the "<group>" MCP tool group.` Your tools can join a core toolset such as `entity`, but they can't change its description.

The attribute is optional. Without it, Shopware derives the group from the tool name:

- It uses the longest hyphen-separated name prefix that the tool shares with another tool that also has no explicit group. For example, `swag-my-plugin-orders` and `swag-my-plugin-products` form the group `swag-my-plugin`.
- A tool without a longer shared prefix falls back to its first name segment, such as `swag`.
- Prefixes are compared segment by segment and case-insensitively, so `swagfoo-orders` and `swag-orders` share nothing.

The inferred group depends on which other tools are registered without a group. So declare the group explicitly when you need a stable toolset name or want a different grouping. An explicit group also takes precedence over the group Shopware derives for app tools.

The `discovery` group is reserved for core tools. Do not use it for your own tools. It holds the core discovery tools `shopware-tool-search`, `shopware-toolsets-list`, and `shopware-toolset-enable`.

Starting with Shopware 6.7.16.0, Shopware moves a tool that declares `#[McpToolGroup('discovery')]` to the `other` toolset when the container is built. The tool stays callable and can be enabled. But it is no longer advertised at the start of a session. `bin/console debug:mcp` lists such tools in a warning, and the PHPStan rule `shopware.mcpReservedToolGroup` reports them. To make your tools visible on the first `tools/list`, give them a group of their own. Clients can then select it with `?toolsets=<group>`, see [Select toolsets when connecting](../../../products/tools/mcp-server/getting-started.md#select-toolsets-when-connecting).

Before 6.7.16.0, a tool in the `discovery` group was always advertised and could be neither enabled nor disabled.

## Step 3: Declare dependencies and privileges

### Tool dependencies

When your tool only makes sense after the agent has used another tool, declare that with `#[McpToolDependsOn]`:

```php
#[McpToolDependsOn('shopware-entity-schema')]   // agent should know the schema first
#[McpToolDependsOn('shopware-entity-search')]    // and be able to search
```

The attribute is repeatable. When an operator enables your tool in the Admin UI, Shopware adds all declared dependencies, and their transitive dependencies, to the integration's allowlist.

Only declare a dependency when the tool really needs it. Unneeded dependencies inflate every integration's allowlist.

### Required privileges

Declare the [ACL privileges](../../../products/tools/mcp-server/configuration.md#acl-and-permissions) your tool needs with `#[McpToolRequires]`:

```php
// Static privilege
#[McpToolRequires('order:read')]

// Dynamic privilege (entity name comes from a runtime parameter), renders as "<entity>:read"
#[McpToolRequires(entityParam: 'entity', operations: ['read'])]
```

Since 6.7.18.0, Shopware enforces the declaration on the Admin API endpoint before it calls `__invoke()`. It checks the context of the MCP call, so a tool does not check a declared privilege itself. The attribute is repeatable, and a call needs every privilege that applies to it. A call that lacks one never reaches the tool. It fails with the code `missing_privilege`. The message lists the missing privileges, and `details.privileges` holds them as a list:

```json
{
  "error": {
    "code": "missing_privilege",
    "message": "Missing privilege: order:update",
    "details": {"privileges": ["order:update"]}
  }
}
```

The DAL still checks the ACL of every repository operation on top. Operators see every privilege a tool can need, conditional ones included, in `bin/console debug:mcp`, the capabilities API, and the integration allowlist.

Before 6.7.18.0, the attribute was declarative only, and a tool had to call `$this->requirePrivilegeResult()` for each privilege. Since 6.7.18.0, a privilege that is declared but not needed blocks calls. So declare only what the tool needs. Keep `requirePrivilegeResult()` for a privilege that the attribute cannot express. Since 6.7.18.0, its failure also carries `details.privileges`.

If `entityParam` names an entity that does not exist, Shopware checks no privilege for it, and the tool returns its own not-found error.

#### Conditional privileges

A privilege that not every call needs is conditional. Since 6.7.18.0, `#[McpToolRequires]` takes the named arguments below as conditions. Always pass them by name, as in the examples. The position of a parameter is not stable, so a positional call can break. The examples come from core tools:

- `whenArgument`: needed only when the call sets that argument. These count as not set: a missing argument, `null`, `false`, an empty string, and an empty array. Together with `whenArgumentEquals`, the privilege is needed only when the argument has exactly that value:

    ```php
    #[McpToolRequires('product:update', whenArgument: 'productId')]
    #[McpToolRequires('theme:update', whenArgument: 'action', whenArgumentEquals: 'update')]
    ```

- `exceptDryRun`: not needed while the call is a dry run, that is, while the `dryRun` argument is `true`. Any other value needs it:

    ```php
    #[McpToolRequires('order:update', whenArgument: 'orderAction', exceptDryRun: true)]
    ```

- `recordsArgument` (with `entityParam` and the operations `create` and `update`): the argument holds one record or a list of records as JSON.

    - A record without `id`, or with an `id` that does not exist yet, needs `create`.
    - A record with an existing `id` needs `update`.
    - An entity without an `id` primary key, such as a translation, is matched by its primary key fields instead. A record that does not set every key field needs `create`.

    Shopware looks the records up with one query per entity and version. It does so only for a caller that holds exactly one of the two privileges:

    ```php
    #[McpToolRequires(entityParam: 'entity', operations: ['create', 'update'], recordsArgument: 'payload')]
    ```

- `modeArgument` (with `entityParam`, usually together with `recordsArgument`): the argument names the one operation the call performs.

    - A value that is one of the `operations` needs only that operation, and no ids are looked up.
    - `upsert` keeps the other conditions of the instance.
    - A call that leaves the argument out gets the default of the `__invoke()` parameter. Without a default, it keeps the other conditions as well.
    - Any other value needs every operation.

    For example:

    ```php
    #[McpToolRequires(entityParam: 'entity', operations: ['create', 'update'], recordsArgument: 'payload', modeArgument: 'mode')]
    ```

- `operationsArgument` (with `entityParam` and the operations `create`, `update`, and `delete`): the argument holds the operations of a batch as JSON. Each operation is `{"entity": ..., "action": "upsert" or "delete", "payload": [...]}`, the way the Admin API sync endpoint reads them. `entityParam` then names the key that holds the entity of an operation. A delete needs `delete` on its entity. An upsert needs `create` and `update` per record, as with `recordsArgument`:

    ```php
    #[McpToolRequires(entityParam: 'entity', operations: ['create', 'update', 'delete'], operationsArgument: 'operations')]
    ```

- `entityKey` (with `recordsArgument` and `operations`): each record of the argument names its own entity under this key. The call needs `<entity>:<operation>` for every distinct entity it names:

    ```php
    #[McpToolRequires(operations: ['update'], recordsArgument: 'transitions', entityKey: 'entity', exceptDryRun: true)]
    ```

If the call leaves an argument out or sets it to `null`, Shopware uses the default of your `__invoke()` parameter, as the tool receives it. Without a default, the argument counts as not set. So `exceptDryRun` skips the privilege for a call without `dryRun` only when the parameter is `bool $dryRun = true`. If Shopware cannot interpret a value (for example, records that are not valid JSON), the call requires every privilege of the instance.

The arguments you name must be parameters of `__invoke()`. Otherwise, the container build fails. This also applies to `entityParam`, except together with `operationsArgument`, and to `exceptDryRun`, which needs a `dryRun` parameter.

#### Tools that extend another tool

Since 6.7.18.0, a tool class that extends another tool class inherits its `#[McpToolRequires]` and `#[McpToolDependsOn]` attributes. The nearest parent class that declares them counts:

- If your class declares the attribute itself, its own declarations replace the inherited ones. They are not merged.
- If your class declares `#[McpToolRequiresNoPrivilege]`, it needs no privilege.
- If your class overrides `__invoke()`, keep the parameters that the inherited conditions name. Otherwise, the container build fails.
- A Store API tool does not inherit `#[McpToolRequires]`, because Admin ACL privileges don't exist there.

`#[McpToolRequires]` and its arguments are experimental, like the whole MCP server, see [Introduction](../../../products/tools/mcp-server/intro.md). For the reasoning behind the conditions, see the [ADR on conditional MCP tool privileges](../../../resources/references/adr/2026-12-03-mcp-conditional-privileges.md).

Since 6.7.17.0, a tool that reads no shop data declares `#[McpToolRequiresNoPrivilege]` from `Shopware\Core\Framework\Mcp\Attribute` instead and states the reason:

```php
#[McpToolRequiresNoPrivilege(reason: 'Reads entity definitions only, never shop data.')]
```

Since 6.7.18.0, a tool can take an entity name as an argument but need no privilege on it. Such a tool names that parameter with `entityParam`. `shopware-tool-search` then matches an entity the query names, such as "tax" in "tax schema", for every caller. This only affects the ranking of the tool search:

```php
#[McpToolRequiresNoPrivilege(reason: 'Reads entity definitions only, never shop data.', entityParam: 'entity')]
```

Two PHPStan rules check these attributes:

- `shopware.mcpAdminToolMissingRequires` reports an Admin API tool that neither declares nor inherits one of the attributes, or that declares both.
- `shopware.mcpStoreApiToolAdminAcl` reports `#[McpToolRequires]` or a `requirePrivilegeResult()` call in a [Store API tool](../../../products/tools/mcp-server/store-api.md). Admin ACL privileges don't exist in a sales channel context.

Both rules are in the `rules.neon` that ships with `shopware/core`. They read your services from the compiled container through [`phpstan/phpstan-symfony`](https://github.com/phpstan/phpstan-symfony). So they only report when `parameters.symfony.containerXmlPath` points to the container XML of a shop with your plugin installed. Adjust the paths in this `phpstan.neon` to your setup:

```neon
includes:
    - vendor/shopware/core/DevOps/StaticAnalyze/PHPStan/rules.neon

parameters:
    symfony:
        containerXmlPath: var/cache/dev_h<hash>/Shopware_Core_KernelDevDebugContainer.xml
```

## Step 4: Register the service

In `src/Resources/config/services.php`, tag the service with `shopware.mcp.tool`:

```php
<?php declare(strict_types=1);

use Shopware\Core\Framework\Mcp\Context\McpContextProvider;
use Swag\MyPlugin\Mcp\Tool\MyTool;
use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

use function Symfony\Component\DependencyInjection\Loader\Configurator\service;

return static function (ContainerConfigurator $configurator): void {
    $services = $configurator->services();

    $services->set(MyTool::class)
        ->args([
            service('order.repository'),
            service(McpContextProvider::class),
        ])
        ->tag('shopware.mcp.tool');
};
```

Plugin tools use `shopware.mcp.tool`, not `mcp.tool`. The MCP compiler remaps this tag to `mcp.tool` at compile time and assigns the tool to the Admin API server (`/api/_mcp`). You don't need a `shopware.feature` flag tag. You also don't need to list your plugin's namespace or directory in any MCP configuration.

### Available tags

| Shopware tag            | Purpose             |
| ----------------------- | ------------------- |
| `shopware.mcp.tool`     | Register a tool     |
| `shopware.mcp.prompt`   | Register a prompt   |
| `shopware.mcp.resource` | Register a resource |

## Step 5: Install and verify

```bash
bin/console plugin:refresh
bin/console plugin:install --activate SwagMyPlugin
bin/console cache:clear
```

Check that the tool is registered:

```bash
bin/console debug:mcp
```

If the tool appears here, it is registered in the live HTTP endpoint, and clients can discover it through its toolset. If it does not appear, check:

- Plugin is installed and active
- Service is tagged with `shopware.mcp.tool`
- `#[McpTool]` is on the class, not on `__invoke()`

Since Shopware 6.7.16.0, `debug:mcp` also warns about tools that were moved from the reserved `discovery` group to `other`. Give such a tool a group of its own.

Since Shopware 6.7.15.0, `debug:mcp` lists tools only. Use `bin/console debug:mcp --native` to verify prompts and resources.

Starting with Shopware 6.7.16.0, integrations and non-admin users can only call your tool after it is selected in their MCP allowlist. Tell operators which tools to select, or group the tools so that one toolset covers the use case.

## Adding prompts

Follow the same pattern with `#[McpPrompt]` and `shopware.mcp.prompt`:

```php
use Mcp\Capability\Attribute\McpPrompt;

#[McpPrompt(name: 'swag-my-plugin-context', title: 'My Plugin Context', description: 'Context for using the My Plugin MCP tools.')]
class MyPluginContextPrompt
{
    public function __invoke(): array
    {
        return [
            ['role' => 'user', 'content' => 'You are working with the My Plugin Shopware extension...'],
        ];
    }
}
```

## Adding resources

Follow the same pattern with `#[McpResource]` and `shopware.mcp.resource`:

```php
use Mcp\Capability\Attribute\McpResource;

#[McpResource(uri: 'swag-my-plugin://config', name: 'swag-my-plugin-config', description: 'Current configuration values.')]
class MyPluginConfigResource
{
    public function __invoke(): array
    {
        return [
            'uri' => 'swag-my-plugin://config',
            'mimeType' => 'application/json',
            'text' => json_encode(['key' => 'value']),
        ];
    }
}
```

Since 6.7.17.0, answers on the stateless 2026-07-28 protocol revision can carry cache hints. Without a hint, the resource is not cached. A resource sets its own hint by returning a `Mcp\Schema\Result\ReadResourceResult` with `ttlMs` and `cacheScope`. Only set them on that revision. To find out which revision a request uses, add a `Mcp\Server\RequestContext` parameter to `__invoke()`. The MCP SDK injects it. On 2026-07-28, `getProtocolVersion()->isModern()` is `true`:

```php
use Mcp\Capability\Attribute\McpResource;
use Mcp\Schema\Content\TextResourceContents;
use Mcp\Schema\Enum\CacheScope;
use Mcp\Schema\Result\ReadResourceResult;
use Mcp\Server\RequestContext;

#[McpResource(uri: 'swag-my-plugin://config', name: 'swag-my-plugin-config', description: 'Current configuration values.')]
class MyPluginConfigResource
{
    public function __invoke(?RequestContext $requestContext = null): ReadResourceResult
    {
        $hinted = $requestContext?->getProtocolVersion()->isModern() ?? false;

        return new ReadResourceResult(
            [new TextResourceContents('swag-my-plugin://config', 'application/json', json_encode(['key' => 'value']))],
            $hinted ? 60_000 : null,
            $hinted ? CacheScope::Private : null,
        );
    }
}
```

Use `CacheScope::Private` for data that depends on the caller, because a shared cache must not hand one caller's answer to another. See [Protocol revisions](../../../products/tools/mcp-server/configuration.md#protocol-revisions).

## Extending via Symfony bundle

Symfony bundles (not Shopware plugins) use the same `shopware.mcp.tool` tag. The key differences:

- The bundle class extends `Symfony\Component\HttpKernel\Bundle\Bundle`, not `Shopware\Core\Framework\Plugin`
- No Shopware install/activate lifecycle. The bundle is always active when registered in `config/bundles.php`
- Load services unconditionally in the bundle's `build()` method:

```php
public function build(ContainerBuilder $container): void
{
    $loader = new PhpFileLoader($container, new FileLocator(__DIR__ . '/Resources/config'));
    $loader->load('services.php');
}
```

## Common pitfalls

### Dots in capability names

Names must only contain `a-zA-Z0-9_-`. Dots are not allowed:

```php
// Wrong
#[McpTool(name: 'swag-my-plugin.orders', description: '...')]

// Correct
#[McpTool(name: 'swag-my-plugin-orders', description: '...')]
```

### Attribute on the wrong level

`#[McpTool]` must be on the class. Putting it on `__invoke()` silently drops the tool:

```php
// Wrong (tool is silently skipped)
class MyTool extends McpToolResponse
{
 #[McpTool(name: 'swag-my-plugin-orders', description: '...')]
    public function __invoke(): McpToolResult { ... }
}

// Correct
#[McpTool(name: 'swag-my-plugin-orders', description: '...')]
class MyTool extends McpToolResponse
{
    public function __invoke(): McpToolResult { ... }
}
```

### Unhandled exceptions

Since 6.7.18.0, an exception that escapes `__invoke()` no longer ends as the generic JSON-RPC error `-32603`. Instead, Shopware turns it into a tool result with `isError: true` and a code:

- DAL write errors, constraint violations, and database constraints get a code such as `validation_failed`, `required_field_missing`, `reference_not_found`, `duplicate_value`, `delete_restricted`, or `write_failed`. Where known, the result also has the `pointer` and `recordIndex` of the field.
- A Shopware exception with a 4xx status stays `tool_error` with its message, and `details.errorCode` holds its error code.
- Any other exception becomes `internal_error` with the fixed message "The tool failed unexpectedly. The cause is in the server log, not in this message." Shopware logs the exception on the `mcp` log channel.

The message of a database exception never reaches the client. See [Response format](../../../products/tools/mcp-server/tools-reference.md#response-format) for the codes.

So don't wrap the tool in a `catch (\Throwable $e)` that returns `$this->errorResult($e->getMessage())`. A database message names tables, columns, and values. Instead:

- Catch only the exceptions you expect, and return an error result with a code of your own.
- Let everything else propagate.
- To send a message of your own from deeper code, throw `Mcp\Exception\ToolCallException`.

Exceptions of the MCP SDK pass through unchanged, and the client receives their message as an error result:

```php
use Mcp\Exception\ToolCallException;
use Shopware\Core\Framework\Mcp\Result\McpToolError;

public function __invoke(string $orderNumber): McpToolResult
{
    $order = $this->findOrder($orderNumber, $this->contextProvider->getContext());
    if ($order === null) {
        return $this->errorResult(\sprintf('No order with number "%s".', $orderNumber), McpToolError::NOT_FOUND);
    }

    // Unexpected exceptions propagate and are reported with a code
    return $this->successResult($this->export($order));
}

private function export(OrderEntity $order): array
{
    if ($order->getAmountTotal() <= 0.0) {
        throw new ToolCallException('Orders without an amount cannot be exported.');
    }

    // ...
}
```

Before 6.7.18.0, an unhandled exception produced the generic MCP error `-32603`, so tools caught exceptions and returned their message. Remove such catch blocks when you require 6.7.18.0. `executeWithDryRunResult()` rethrows the exception of the operation after the rollback. So the same rules apply to dry runs, see [Write tools and dry runs](#write-tools-and-dry-runs).

## Further reading

- [MCP Concepts](../../../products/tools/mcp-server/mcp-concepts.md): tools, resources, and prompts explained
- [Best Practices](../../../products/tools/mcp-server/best-practices.md): design principles for MCP tools
- [Configuration](../../../products/tools/mcp-server/configuration.md): allowlist, ACL, and CLI debugging
- [SwagMcpAdminUsers](https://github.com/shopwareLabs/SwagMcpAdminUsers): example plugin registering tools, prompts, and resources for admin user management
