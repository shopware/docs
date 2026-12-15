---
nav:
  title: Extending the MCP Server
  position: 55
meta:
  description: Extend the Shopware MCP server with tools, prompts, and resources using app webhooks, plugin PHP attributes and service tags, or Symfony bundles.
---

# Extending the MCP Server

You can add three capability types to the MCP server: **tools**, **prompts**, and **resources**. You can build them in three ways:

- As an **app** (webhook-based, works in Shopware Cloud)
- As a **plugin** (in-process PHP, full DAL access)
- As a **Symfony bundle** (in-process, always active, no install lifecycle)

:::info Compatibility with earlier Shopware versions
This page describes Shopware 6.7.14.0 and later. In these versions:

- The feature flag is removed.
- The MCP server is always enabled.
- Tool groups and toolsets exist.

On a Shopware 6.7 version earlier than 6.7.14.0, set `MCP_SERVER=1` in the
environment to enable the server. Those versions have no tool groups. So
`#[McpToolGroup]` does not exist yet, and every allowed tool is advertised
directly.

In both cases, register extension capabilities as usual. The flag controls the
MCP server itself. Extension services do not need a `shopware.feature` tag.
See [Configuration](./configuration.md) for the full version matrix.
:::

This page is a quick reference. For step-by-step guides, see:

- [Extending via Plugin](../../../guides/plugins/plugins/mcp-server.md)
- [Extending via App](../../../guides/plugins/apps/mcp-server.md)

**Working examples:**

- [shopwareLabs/SwagMcpAdminUsers](https://github.com/shopwareLabs/SwagMcpAdminUsers): plugin with tools, prompts, and resources for admin user management
- [shopwareLabs/McpHelloWorld](https://github.com/shopwareLabs/McpHelloWorld): minimal app with tools, prompts, and resources

## Tools

Tools let the AI agent call your code to take action or fetch data.

<Tabs>

<Tab title="App">

Declare the tool in `Resources/mcp.xml` and handle it with a webhook POST.

- Shopware adds the app name as a prefix to the full tool name.
- All tools from an active app form a toolset named after the app's technical name.
- Use `<required-privileges>` to list the ACL privileges the tool needs. Since 6.7.18.0, Shopware checks them before every call. A caller that lacks one gets `missing_privilege`.
- Since 6.7.18.0, the optional `read-only` and `destructive` attributes of `<mcp-tool>` set the `readOnlyHint` and `destructiveHint` [tool annotations](../../../guides/plugins/apps/mcp-server.md#tool-annotations).
- Use `url="/..."` to route to an app script instead of an external URL.

```xml
<mcp-tools>
    <mcp-tool name="sync-orders" url="https://app.example.com/mcp/sync-orders">
        <label>Sync Orders</label><!-- shown as the tool title in MCP client UIs -->
        <description>Synchronize orders with the ERP</description>
        <input-schema>
            <property name="since" type="string" description="ISO 8601 date" required="true"/>
        </input-schema>
        <required-privileges>
            <privilege>order:read</privilege>
        </required-privileges>
    </mcp-tool>
</mcp-tools>
```

Webhook response: return a JSON object, ideally in the `{"success": bool, "data": ...}` envelope. Report your own failures with `{"success": false, "error": "...", "code": "..."}`.

Since 6.7.18.0, the call fails with the code `app_error` and a generic message in these cases:

- The response has an HTTP status outside 2xx and no envelope.
- The body is empty.
- The endpoint can't be reached.

→ [Full app guide](../../../guides/plugins/apps/mcp-server.md): webhook protocol, signature verification, lifecycle

</Tab>

<Tab title="Plugin">

Write a PHP class with `#[McpTool]` on the class. Tag it `shopware.mcp.tool` in `services.php`.

```php
#[McpTool(name: 'swag-my-plugin-orders', title: 'Order List', description: 'List recent orders.')]
#[McpToolGroup('swag-my-plugin')]
#[McpToolRequires('order:read')]
class OrdersTool extends McpToolResponse
{
    public function __invoke(int $limit = 10): McpToolResult
    {
        // order:read is checked before __invoke() runs
        $context = $this->contextProvider->getContext();
        // ... query and return $this->successResult([...])
    }
}
```

Since 6.7.18.0, Shopware checks the privileges declared with `#[McpToolRequires]` before the tool runs. Conditional arguments such as `whenArgument` or `exceptDryRun` limit a privilege to the calls that need it. See [Required privileges](../../../guides/plugins/plugins/mcp-server.md#required-privileges). On earlier versions, also call `requirePrivilegeResult()` in the tool.

If the tool doesn't handle an exception, the client gets a code such as `internal_error`. It does not get the generic JSON-RPC error `-32603`. See [Unhandled exceptions](../../../guides/plugins/plugins/mcp-server.md#unhandled-exceptions).

Since 6.7.17.0, a tool returns a `McpToolResult`. Returning the `{"success": …}` string of `success()` and `error()` is deprecated. See [Create the tool class](../../../guides/plugins/plugins/mcp-server.md#step-1-create-the-tool-class).

`#[McpToolGroup]` is optional and takes exactly one group. Without it,
Shopware picks the group from the tool name. It uses the longest
hyphen-separated name prefix that the tool shares with another tool that also
has no explicit group. For example, `swag-my-plugin-orders` and
`swag-my-plugin-products` form the group `swag-my-plugin`. A tool without a
longer shared prefix falls back to its first name segment, such as `swag`.
Set the attribute explicitly if the group should not change when the registered
tool catalogue changes.

→ [Full plugin guide](../../../guides/plugins/plugins/mcp-server.md): class structure, DI, pitfalls, verification

</Tab>

<Tab title="Bundle">

Use the same PHP class and `services.php` as for a plugin. Load the services unconditionally in the bundle's `build()` method:

```php
public function build(ContainerBuilder $container): void
{
    // load services.php with shopware.mcp.tool tag
}
```

Bundles have no install/activate lifecycle. Once registered in `config/bundles.php`, they are always active.

→ [Plugin guide](../../../guides/plugins/plugins/mcp-server.md): the PHP class and services.php patterns are identical

</Tab>

</Tabs>

## Prompts

Prompts give the AI context and instructions before the tool calls start. Return an array of `{role, content}` message objects.

<Tabs>

<Tab title="App">

Declare the prompt in `Resources/mcp.xml`. The webhook body has the same shape as for tools: `tool` holds the prompt name, and `arguments` is empty. Return an array of message objects:

```xml
<mcp-prompts>
    <mcp-prompt name="erp-context" url="https://app.example.com/mcp/prompt/erp-context">
        <label>ERP Context</label>
        <description>Background context for ERP-synced data</description>
    </mcp-prompt>
</mcp-prompts>
```

```json
[{"role": "user", "content": "You are working with ERP-synced Shopware data..."}]
```

→ [Full app guide](../../../guides/plugins/apps/mcp-server.md#webhook-protocol)

</Tab>

<Tab title="Plugin">

Write a PHP class with `#[McpPrompt]` and tag it `shopware.mcp.prompt`. You don't need to extend `McpToolResponse`.

```php
#[McpPrompt(name: 'swag-my-plugin-context', title: 'My Plugin Context', description: 'Context for My Plugin tools.')]
class MyPluginContextPrompt
{
    public function __invoke(): array
    {
        return [
            ['role' => 'user', 'content' => 'You have access to order management tools...'],
        ];
    }
}
```

→ [Full plugin guide](../../../guides/plugins/plugins/mcp-server.md#adding-prompts)

</Tab>

<Tab title="Bundle">

Same as the plugin pattern. Register with `shopware.mcp.prompt` and load the services unconditionally in `build()`.

</Tab>

</Tabs>

## Resources

Resources offer read-only reference data at a URI, without consuming the tool's call budget. Return `{uri, mimeType, text}`.

<Tabs>

<Tab title="App">

Declare the resource in `Resources/mcp.xml` with both a `uri` (MCP identifier) and a `url` (webhook endpoint). The webhook body has the same shape as for tools: `tool` holds the resource name, and `arguments` holds the `uri`:

```xml
<mcp-resources>
    <mcp-resource name="erp-status" uri="my-erp://status"
        url="https://app.example.com/mcp/resource/status" mime-type="application/json">
        <label>ERP Status</label>
        <description>Current ERP connection status</description>
    </mcp-resource>
</mcp-resources>
```

```json
{"mimeType": "application/json", "text": "{\"connected\": true}"}
```

Since 6.7.17.0, the response must be a JSON object with a `text` string or a base64-encoded `blob` string. Plain text is no longer accepted. Shopware uses the `uri` from `mcp.xml` and ignores a `uri` in the response.

→ [Full app guide](../../../guides/plugins/apps/mcp-server.md#webhook-protocol)

</Tab>

<Tab title="Plugin">

Write a PHP class with `#[McpResource]` and tag it `shopware.mcp.resource`. It returns `array{uri, mimeType, text}`.

```php
#[McpResource(uri: 'swag-my-plugin://config', name: 'swag-my-plugin-config',
 description: 'Current plugin configuration.')]
class MyPluginConfigResource
{
    public function __invoke(): array
    {
        return [
            'uri' => 'swag-my-plugin://config',
            'mimeType' => 'application/json',
            'text' => json_encode(['mode' => 'production'], \JSON_THROW_ON_ERROR),
        ];
    }
}
```

→ [Full plugin guide](../../../guides/plugins/plugins/mcp-server.md#adding-resources)

</Tab>

<Tab title="Bundle">

Same as the plugin pattern. Register with `shopware.mcp.resource` and load the services unconditionally in `build()`.

</Tab>

</Tabs>

## Summary

|                    | App                                                                     | Plugin                                               | Bundle         |
| ------------------ | ----------------------------------------------------------------------- | ---------------------------------------------------- | -------------- |
| **Tool**           | `<mcp-tool>` in `mcp.xml` + webhook handler                             | Attributes + `shopware.mcp.tool` service tag         | Same as plugin |
| **Prompt**         | `<mcp-prompt>` in `mcp.xml` + webhook returns message array             | `#[McpPrompt]` class + `shopware.mcp.prompt` tag     | Same as plugin |
| **Resource**       | `<mcp-resource>` in `mcp.xml` + webhook returns `{mimeType, text}`      | `#[McpResource]` class + `shopware.mcp.resource` tag | Same as plugin |
| **Context access** | Via `source.shopId` in webhook body                                     | `McpContextProvider::getContext()`                   | Same as plugin |
| **DAL access**     | No (remote process)                                                     | Full                                                 | Full           |
| **Lifecycle**      | App install/update                                                      | Plugin install/activate                              | Always active  |
