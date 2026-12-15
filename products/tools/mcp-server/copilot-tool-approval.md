---
nav:
  title: Copilot tool approval
  position: 65
meta:
  description: Shopware Copilot discovers MCP tools through the catalog and uses the dryRun contract to preview data changes and request merchant approval before execution.
---

# Making Your MCP Tools Work With Shopware Copilot

Shopware Copilot can use the MCP tools that your plugin or app registers on a merchant's shop. This guide explains how Copilot finds those tools. It also describes the `dryRun` contract your tool must follow, so the merchant gets an approval step before the tool changes data.

::: info
This works starting with Shopware 6.7.14.0. That version provides the tool groups and progressive discovery this guide uses. The MCP server is experimental.
:::

::: warning
The `dryRun` contract is a temporary solution. A future release is expected to replace it with the standard MCP tool annotations. Until then, Copilot decides about approval as this page describes: by the `dryRun` parameter in the input schema. Since Shopware 6.7.17.0, core tools send the annotations, and your tools can declare them as well. See [Tool annotations](./tools-reference.md#tool-annotations). Declaring annotations doesn't replace `dryRun`.
:::

## Prerequisites

This guide assumes that you know how to extend the Shopware MCP server. For more information, see [MCP Support in Shopware](./index.md).

You need the following:

* A Shopware 6.7 installation with the MCP server enabled
* A plugin or app that registers at least one MCP tool
* Access to Shopware Copilot in the Administration

## Introduction

You don't need to register your tools with Copilot. Copilot finds them through the shop's own MCP catalog.

Copilot looks at a tool's input schema to decide how to call it:

* **With a boolean `dryRun` parameter:** Copilot treats the tool as one that changes data. It first calls the tool with `dryRun: true` to get a preview. It shows the merchant an approval card in the UI. Only after the merchant approves does it call the tool with `dryRun: false`.
* **Without `dryRun`:** Copilot treats the tool as read-only and calls it directly, even if the tool writes data.

If your tool has side effects, declare `dryRun`. That is the whole contract.

## How Copilot uses your tools

Copilot connects to the shop's MCP endpoint with the merchant's permissions. Starting with Shopware 6.7.16.0, your tool must also be selected in two allowlists:

* The MCP allowlist of the Copilot integration
* The merchant's own allowlist, if the merchant is not an admin

See [Delegated user calls](./configuration.md#delegated-user-calls-sw-app-user-id).

The AI model doesn't see your tools by default. Shopware groups tools into toolsets by the group you declare. Copilot enables a toolset only when the conversation needs it.

Two things decide whether Copilot picks your tool at all:

* **Tool description:** Copilot searches descriptions to find a matching tool. Write the description for a reader who doesn't know your extension. Say what the tool does, when to use it, and what it returns.
* **Group name:** Tools that share a `McpToolGroup` become one toolset. Use a short, stable, product-specific name like `b2b-quotes`, not a generic one like `tools`.

Once a toolset is enabled, Copilot calls your tool through its gateway. The gateway checks the call, applies the approval rules below, and passes the call on to the shop. Your tool runs inside Shopware exactly as it does for any other MCP client.

## The contract

The contract has four rules.

### R1 - Declare dryRun on tools with side effects

If a tool creates, updates, deletes, or otherwise changes shop data, it must declare a boolean input parameter named `dryRun` with a default of `true`. The name is case-sensitive. It must be a top-level property in the tool's input schema.

### R2 - Preview without changing anything

When called with `dryRun: true`, the tool must not change anything. It checks all arguments and returns a preview of what the real call does. The merchant sees this preview on the approval card in the Copilot chat.

If the check fails, return an error at this stage. Then the merchant is never asked to approve a change that can't run.

A tool that extends `McpToolResponse` can build the preview with `executeWithDryRunResult()`. It runs the real write and rolls it back. Since Shopware 6.7.18.0, such a dry run has no side effects outside the database. During the dry run, Shopware:

* Dispatches no written events
* Delivers or queues no webhooks
* Drops new messages on the default message bus
* Sends no mail through `MailSender`
* Triggers no flows

The context has the state `Context::DRY_RUN` during the dry run. Anything else is up to your tool, for example a listener that calls an external system directly. Such code should check `$context->hasState(Context::DRY_RUN)`. A failing dry run returns the same error as the real write would. See [Dry-run behavior](./tools-reference.md#dry-run-behavior).

The core write tools follow the same contract. `shopware-entity-sync` and `shopware-state-transition`, added in 6.7.18.0, declare `dryRun` with a default of `true`.

### R3 - Commit from the arguments alone

When called with `dryRun: false`, the tool makes the change and returns the result. Include the identifiers of created or changed records. The commit call has the same arguments as the preview call, except `dryRun`. Don't rely on any state from the preview call.

### R4 - Keep read-only tools free of dryRun

A tool that only reads data must not declare `dryRun`. Copilot calls such tools directly while it answers a question. `dryRun` on a read tool forces a needless approval step and confuses the model.

::: danger
A tool with side effects but no `dryRun` parameter looks exactly like a read tool. Copilot calls it directly and shows the merchant no approval card. Check every tool you publish against rule R1 before release.
:::

### Behavior matrix

This table shows how Copilot treats each tool shape:

| Tool shape                        | How Copilot calls it                         | Merchant approval |
| :-------------------------------- | :------------------------------------------- | :---------------- |
| No `dryRun` in schema             | Directly, during the conversation            | Not shown         |
| Has `dryRun`, called with `true`  | Directly, to obtain the preview              | Not needed        |
| Has `dryRun`, called with `false` | Only after the merchant approves the preview | Required          |
| Has side effects, no `dryRun`     | Directly, treated as read-only               | Bypassed          |

## What the merchant sees

A change request passes through three steps:

1. **Preview:** Copilot calls your tool with `dryRun: true`. Your tool checks the request and returns a description of the planned change. Nothing is written.
2. **Approval:** Copilot shows your preview as a change request in the Administration. The merchant approves or rejects it.
3. **Commit:** Copilot calls your tool with `dryRun: false` and the same arguments as in the first step. Your tool makes the change and returns the result. Copilot reports it back to the merchant.

The following diagram shows the flow between the merchant, Copilot, and your tool:

```mermaid
sequenceDiagram
    participant M as Merchant
    participant C as Copilot
    participant T as Your tool

    M->>C: Asks for a change in plain language
    C->>T: Call with dryRun: true
    T-->>C: Preview (no writes)
    C->>M: Shows approval card
    M->>C: Approves
    C->>T: Call with dryRun: false, same arguments
    T-->>C: Result with record identifiers
    C->>M: Reports the result
```

The preview and commit steps run in separate MCP sessions, maybe minutes apart. Copilot enables your toolset again before the commit call. Your tool must compute everything it needs from the arguments alone.

## Implement a write tool in a plugin

The example below is a complete write tool for a plugin. It extends `McpToolResponse` to use Shopware's result helpers. It returns a `McpToolResult` and follows rules R1 to R3.

Since Shopware 6.7.18.0, Shopware checks the privilege declared with `#[McpToolRequires]` before the tool runs. It does so for both the preview and the commit, so the tool doesn't check it again. Version notes:

* Before 6.7.18.0, also call `$this->requirePrivilegeResult($context, 'promotion:update')` at the start of `__invoke()`.
* Before Shopware 6.7.17.0, use the string helpers `success()`, `error()`, and `requirePrivilege()`, and return a `string` instead.

```PHP
<?php declare(strict_types=1);

namespace Vendor\MyExtension\Mcp\Tool;

use Mcp\Capability\Attribute\McpTool;
use Mcp\Schema\ToolAnnotations;
use Shopware\Core\Framework\Mcp\Attribute\McpToolGroup;
use Shopware\Core\Framework\Mcp\Attribute\McpToolRequires;
use Shopware\Core\Framework\Mcp\Context\McpContextProvider;
use Shopware\Core\Framework\Mcp\Result\McpToolResult;
use Shopware\Core\Framework\Mcp\Tool\McpToolResponse;

#[McpTool(
    name: 'myext-promotion-pause',
    title: 'Pause Promotion',
    description: 'Pause an active promotion so it stops applying to new orders. '
        . 'Use dryRun=true (default) to preview which promotion would be paused; '
        . 'set dryRun=false only to execute an approved change. Returns the promotion ID and new state.',
    annotations: new ToolAnnotations(readOnlyHint: false, destructiveHint: true),
)]
#[McpToolGroup('myext-promotions')]
#[McpToolRequires('promotion:update')]
final class PromotionPauseTool extends McpToolResponse
{
    public function __construct(
        private readonly PromotionService $promotions,
        private readonly McpContextProvider $contextProvider,
    ) {
    }

    public function __invoke(string $promotionId, bool $dryRun = true): McpToolResult
    {
        $context = $this->contextProvider->getContext();

        $promotion = $this->promotions->find($promotionId, $context);

        if ($promotion === null) {
            return $this->errorResult('Promotion not found.');
        }

        if (!$promotion->isActive()) {
            return $this->errorResult('Promotion is already paused.');
        }

        if ($dryRun) {
            // R2: full validation done above, no writes here.
            return $this->successResult([
                'promotionId' => $promotion->getId(),
                'name'        => $promotion->getName(),
                'change'      => ['active' => ['from' => true, 'to' => false]],
            ], ['dryRun' => true]);
        }

        // R3: the approved commit.
        $this->promotions->pause($promotion->getId(), $context);

        return $this->successResult([
            'promotionId' => $promotion->getId(),
            'active'      => false,
        ]);
    }
}
```

Register the class as a service tagged `shopware.mcp.tool`. Shopware builds the input schema from the `__invoke()` signature. So the `bool $dryRun = true` parameter is all you need for rule R1.

```PHP
// Resources/config/services.php
$services->set(PromotionPauseTool::class)
    ->args([
        service(PromotionService::class),
        service(McpContextProvider::class),
    ])
    ->tag('shopware.mcp.tool');
```

### Write the preview

The merchant sees the preview payload, so write it for a person, not for a machine:

* Next to the technical ID, name the affected records by something the merchant knows, like a product number or promotion name.
* Describe the change as *from* and *to* values where you can.
* Keep it small. Summarize bulk operations with counts and a few examples instead of listing every record.
* Return `errorResult()` for anything the commit would reject. A preview that succeeds followed by a commit that fails is the worst experience for the merchant.

### Read-only tools

A read tool has the same class shape, without the `dryRun` parameter. Declare the read privilege it needs and return the data directly. Don't add a `dryRun` parameter to a tool that has no side effects.

### App-based tools

Tools that an app exposes over a webhook follow the same contract. Declare `dryRun` as an optional boolean property with `"default": true` in the tool's JSON input schema. JSON Schema defaults don't fill in properties that the request leaves out. So your webhook handler must treat a missing value as `true` before branching, for example `$dryRun = $args['dryRun'] ?? true`.

## Requirements and limits

* **Stateless between calls:** Preview and commit arrive in different sessions. Never store the preview and replay it on commit. Compute again from the arguments.
* **Idempotent commits where possible:** Copilot runs an approval once, but network retries can repeat a call. Build the commit so that running it twice with the same arguments does no harm.
* **Privileges are the merchant's:** Copilot acts with the permissions of the merchant who is chatting. Declare the privilege your change needs with `McpToolRequires`, so shop administrators can configure roles. Since Shopware 6.7.18.0, Shopware enforces the declaration before the tool runs. It returns `missing_privilege` with the missing privileges in `details.privileges`. The preview needs a declared privilege too, unless you declare it with `exceptDryRun: true`. Use `requirePrivilegeResult()` only for privileges the attribute can't express, or on versions before 6.7.18.0.
* **Result helpers:** Always return through `successResult()` or `errorResult()`. Copilot treats a failed call as a tool error and doesn't go on to the commit. A failed call has `isError: true`. For clients on protocol revisions before 2025-06-18, it also has `success: false`. Before Shopware 6.7.17.0, return through `success()` or `error()`.
* **Response size:** Shopware returns responses larger than 100 KB through a resource URI, not inline. Keep previews and results small, so Copilot can use them directly.
* **Timeouts:** Copilot waits a few seconds for a tool call. Long-running work should return quickly and continue in the background. Return a reference the merchant can check.
* **No preview-only side effects:** Logging is fine. Creating draft records, reserving stock, or sending notifications during a preview is not.

## Test your tool

Follow these steps to check that Copilot finds and calls your tool correctly:

1. Confirm that your tool is registered. The following command lists your tool with its group and privileges:

    ```bash
    bin/console debug:mcp
    ```

2. Call the shop's MCP endpoint directly with an Admin API token. Select your toolset in the endpoint URL, for example `/api/_mcp?toolsets=myext-promotions`. On a session-based protocol revision, you can enable it with `shopware-toolset-enable` instead. Call the tool with `dryRun: true`, and check that nothing changed. Then call it with `dryRun: false` and check the change.

3. In the Copilot chat, ask for the change in plain language. Copilot should search for your tool and show an approval card with your preview. After approval, it should apply the change.

4. Ask Copilot to do something your validation rejects. The failure should show up at the preview stage, before any approval card appears.

::: tip
To trace what Copilot does, inject a logger into the tool and log every call with its `dryRun` value. Tool classes that extend `McpToolResponse` already log to the `mcp` Monolog channel. A `dryRun: true` entry in the log proves that Copilot found the tool, enabled its toolset, and called it.
:::

## Known limitations

::: warning
Copilot as a service can't access tables that your plugin or app creates. If you need that, Copilot users must add a custom ACL with the required permissions in Copilot Settings -> Use custom roles for Copilot.
:::

The `dryRun` contract is Copilot's first way to safely run tools it hasn't seen before. It has two known gaps:

* Tools that change data but can't offer a useful preview (file uploads, for example) can't use this approval flow. Without `dryRun`, Copilot treats them as read-only and may run them right away without merchant approval. Only expose them if that is acceptable.
* The contract relies on a naming convention. Since Shopware 6.7.17.0, you can also declare the standard MCP tool annotations, like `readOnlyHint` and `destructiveHint`, with the `annotations` argument of `#[McpTool]`. Since 6.7.18.0, app tools declare them with the `read-only` and `destructive` attributes of `<mcp-tool>` in `mcp.xml`. Other MCP clients use them to decide when to ask the user. For the Copilot approval step, declare `dryRun` as well.

## Checklist before you publish

* Every tool with side effects declares `bool $dryRun = true`.
* No read-only tool declares `dryRun`.
* Preview calls validate fully and write nothing.
* Commit calls work from the arguments alone and are safe to repeat.
* Descriptions explain when to use the tool and mention the `dryRun` behavior.
* Since Shopware 6.7.17.0, tools also declare annotations that match their behavior. Use `readOnlyHint: true` on read-only tools and `destructiveHint: true` on tools that change or remove data. Write tools still declare `dryRun`.
* Privileges are declared with `McpToolRequires`. Before Shopware 6.7.18.0, they are also checked in the tool.

Now your tools follow the approval contract. For the full list of tool, resource, and prompt extension points of the MCP server, see [MCP Support in Shopware](./index.md).
