---
nav:
  title: MCP Server Extension
  position: 80

---

# Extending the MCP Server via App

Shopware apps can add custom tools, prompts, and resources to the MCP server through a declarative `Resources/mcp.xml` file.

Use an app when:

- Your capability runs on a remote service (ERP, PIM, CRM, SaaS backend)
- You want cloud compatibility (apps work in Shopware Cloud environments where plugins cannot run)
- Your capability needs to scale or deploy independently from Shopware
- You are building a SaaS integration where isolation matters more than in-process performance

For in-process PHP with full DAL access, see [Extending via Plugin](../plugins/mcp-server.md). For a side-by-side comparison of all three extension types, see [Extending the MCP Server](../../../products/tools/mcp-server/extending.md).

## How app capabilities work

```mermaid
sequenceDiagram
    participant client as AI Client
    participant shopware as Shopware
    participant app as Your App
    client->>shopware: Call tool
    alt External URL
        shopware->>app: Send HMAC-signed POST
        app-->>shopware: Return JSON response
    else Internal path
        shopware->>shopware: Dispatch Symfony subrequest
    end
    shopware-->>client: Return result
```

All three capability types (tools, prompts, resources) follow the same lifecycle:

| Step                 | Tools                      | Prompts                      | Resources                      |
| -------------------- | -------------------------- | ---------------------------- | ------------------------------ |
| Declared in          | `mcp.xml`                  | `mcp.xml`                    | `mcp.xml`                      |
| Persisted on install | `app_feature` (`mcp_tool`) | `app_feature` (`mcp_prompt`) | `app_feature` (`mcp_resource`) |
| Loaded at runtime    | `AppMcpToolLoader`         | `AppMcpPromptLoader`         | `AppMcpResourceLoader`         |

Shopware executes capabilities through an HMAC-signed POST for external URLs or a Symfony subrequest for internal paths; see [URL modes: external vs internal](#url-modes-external-vs-internal).

## Naming convention

Names declared in `mcp.xml` are automatically prefixed with the app name when the capability is loaded into the MCP registry:

```text
app name: "my-erp"
declared name: "sync-orders"
→ final tool name: "my-erp-sync-orders"
```

Names must only contain `a-zA-Z0-9_-` (no dots). The final name is `<app name>-<declared name>`, so Shopware only warns and skips the capability when the app's technical name is `shopware` or starts with `shopware-`.

## Tool groups and discovery

Shopware automatically groups all tools from an active app into a toolset named after the app's technical name. No additional field in `mcp.xml` is required. An MCP client can find the tools with `shopware-tool-search` or enable the complete app toolset with `shopware-toolset-enable`. The toolset title is generated from the app name by replacing hyphens with spaces and capitalizing the first letter, so an app named `my-integration` produces the title "My integration tools".

When an app is installed, updated, activated, deactivated, or deleted, Shopware queues the relevant `notifications/*/list_changed` message for the MCP sessions on the Admin API endpoint (`/api/_mcp`), and only for the capability types the app actually declares. Since Shopware 6.7.16.0, this reaches every session, whichever server it is connected to. Before, only sessions on the server that processed the app change were notified. Clients can then refresh their tools, prompts, or resources.

:::info How notifications reach the client
On the session-based handshake revisions, notifications are queued into the MCP session rather than pushed. Since Shopware 6.7.16.0, a session detects an app change on its next request, and the client receives the notification with a later response. A client that sends no further request sees nothing. Queuing also requires a configured session store — see [Session store](../../../products/tools/mcp-server/configuration.md#session-store).

Since 6.7.17.0, clients on the stateless 2026-07-28 revision receive the change through `subscriptions/listen` within about a second, if the shop serves that revision. See [Protocol revisions](../../../products/tools/mcp-server/configuration.md#protocol-revisions).

Since 6.7.17.0, an edit of an MCP allowlist and a change of a user's `admin` flag emit these notifications as well. Plugins and Symfony bundles register their capabilities at container build time, so their changes are not announced to running sessions.
:::

## `mcp.xml` structure

Place `Resources/mcp.xml` in your app bundle:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mcp xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/shopware/shopware/trunk/src/Core/Framework/App/Mcp/Schema/mcp-1.0.xsd">

    <mcp-tools>
        <mcp-tool name="sync-orders" url="https://app.example.com/mcp/sync-orders">
            <label>Sync Orders</label>
            <label lang="de-DE">Bestellungen synchronisieren</label>
            <description>Synchronize orders with the external ERP system</description>
            <input-schema>
                <property name="since" type="string" description="ISO 8601 date, sync orders after this date" required="true"/>
                <property name="limit" type="integer" description="Maximum number of orders to sync" required="false"/>
            </input-schema>
            <required-privileges>
                <privilege>order:read</privilege>
                <privilege>order:update</privilege>
            </required-privileges>
        </mcp-tool>
    </mcp-tools>

    <mcp-prompts>
        <mcp-prompt name="erp-context" url="https://app.example.com/mcp/prompts/erp-context">
            <label>ERP Context</label>
            <description>Background context for working with ERP-synced data</description>
        </mcp-prompt>
    </mcp-prompts>

    <mcp-resources>
        <mcp-resource name="erp-status" uri="my-erp://erp-status"
            url="https://app.example.com/mcp/resources/erp-status" mime-type="application/json">
            <label>ERP Status</label>
            <description>Current ERP connection status and last sync timestamp</description>
        </mcp-resource>
    </mcp-resources>

</mcp>
```

If `<description>` is missing, Shopware uses the label, then the capability name. AI clients use the description to choose a tool.

### Input schema properties

Each `<property>` maps to a JSON Schema property in the tool's `inputSchema`:

| Attribute     | Required | Description                                                                                       |
| ------------- | -------- | ------------------------------------------------------------------------------------------------- |
| `name`        | yes      | Parameter name                                                                                    |
| `type`        | no       | JSON Schema type: `string`, `integer`, `number`, `boolean`, `array`, `object` (default: `string`) |
| `description` | no       | Description shown to the AI client                                                                |
| `required`    | no       | Whether the parameter is required (default: `false`)                                              |

### Required privileges

List the ACL privileges your tool needs with `<required-privileges>`. The admin UI uses this list to warn operators when an integration's role is missing privileges a tool expects.

Every privilege in `<required-privileges>` must also be declared in the `<permissions>` of your manifest, because the tool runs with the app's integration role. Otherwise, the app fails to install or update, and the error names the tool and the missing privilege. Starting with Shopware 6.7.16.0, this also applies to apps without a `<permissions>` block. Before, those apps skipped the check.

How strictly these privileges are enforced depends on the URL mode:

- **External URL** (`https://...`): informational only. Shopware does not check these privileges before calling your webhook. Your app must enforce them on its own side - for example, by validating `source.shopId` against what that shop is permitted to do in your backend.
- **Internal path** (`/...`): enforced by Shopware. The call is dispatched as a Symfony subrequest via the normal Admin API stack, so the integration's ACL role is checked just as with any other API call. Declare the privileges accurately so the Admin UI can warn operators about gaps.

## URL modes: external vs internal

The `url` attribute supports two modes:

- **External URL** (`https://...`): Shopware sends an HMAC-signed POST to your remote endpoint. This is the default for SaaS integrations and any app hosted outside Shopware.
- **Internal path** (`/...`): Shopware dispatches the call as a Symfony subrequest. This lets an app use [app scripts](./app-scripts/) to serve capability logic without running an external server. Example: `url="/api/script/mcp-greet"`.

::: warning
An app without a `<setup>` section in `manifest.xml` has no secret. Shopware then skips that app's prompts, resources, and external tools, and writes no log entry. Internal-path tools do not need a secret.
:::

Use the internal-path mode when your tool is a thin wrapper around data that Shopware already has. Use external URLs when you need to call out to an ERP, PIM, or any system that Shopware cannot reach directly.

### Internal-path example: app script

Point the tool at an [app script endpoint](./app-scripts/add-api-endpoint.md):

```xml
<mcp-tool name="greet" url="/api/script/mcp-greet">
    <label>Greet</label>
    <description>Return a greeting for the given name.</description>
    <input-schema>
        <property name="name" type="string" description="Name to greet" required="true"/>
    </input-schema>
</mcp-tool>
```

In `Resources/scripts/api-mcp-greet/greet.twig`, access the call's `arguments` directly through `hook.request`:

```twig
{% block response %}
    {% set args = hook.request.arguments ?? {} %}
    {% set name = args.name ?? 'World' %}

    {% set response = services.response.json({
        success: true,
        data: { message: 'Hello, ' ~ name ~ '!' }
    }) %}

    {% do hook.setResponse(response) %}
{% endblock %}
```

`hook.request` exposes the parsed POST body. Arguments live under `hook.request.arguments`. Internal calls inherit the parent request's authentication context and do not use webhook HMAC signatures. You only need to return the JSON envelope.

## Webhook protocol

When the AI client calls a capability with an external URL, Shopware sends an HTTP POST to the URL declared in `mcp.xml`:

**Request body:**

```json
{
  "tool": "my-erp-sync-orders",
  "arguments": {
    "since": "2026-01-01",
    "limit": 100
  },
  "source": {
    "url": "https://shop.example.com",
    "shopId": "abc123def456",
    "appVersion": "1.0.0"
  }
}
```

| Field               | Description                                                                            |
| ------------------- | -------------------------------------------------------------------------------------- |
| `tool`              | The full tool name (app prefix + declared name)                                        |
| `arguments`         | The arguments provided by the AI client                                                |
| `source.url`        | The shop's base URL                                                                    |
| `source.shopId`     | Unique shop identifier. Use this for multi-tenant app backends                         |
| `source.appVersion` | Installed app version for external tools; `"0.0.0"` for external prompts and resources |

For external webhooks, use `source.appVersion` when tool handling depends on the installed app version; prompts and resources receive the placeholder `"0.0.0"`.

For prompts, the request body uses `tool` for the prompt name and includes an empty `arguments` array:

```json
{
  "tool": "my-erp-erp-context",
  "arguments": [],
  "source": {
    "url": "https://shop.example.com",
    "shopId": "abc123def456",
    "appVersion": "0.0.0"
  }
}
```

The response must be a JSON array of message objects, each with a `user` or `assistant` role and `content`:

```json
[
    {
        "role": "user",
        "content": "You are working with ERP-synced Shopware data..."
    }
]
```

Since Shopware 6.7.17.0, Shopware decodes the array into prompt messages with a `user` or `assistant` role. In 6.7.16.0 and earlier, Shopware passes the response to the MCP SDK as a plain string, and the client receives "Error while handling prompt".

For resources, the request body uses `tool` for the resource name and includes the resource URI in `arguments`:

```json
{
  "tool": "my-erp-erp-status",
  "arguments": {
    "uri": "my-erp://erp-status"
  },
  "source": {
    "url": "https://shop.example.com",
    "shopId": "abc123def456",
    "appVersion": "0.0.0"
  }
}
```

The response must be a JSON object with a `text` string:

```json
{"mimeType": "application/json", "text": "{\"connected\": true}"}
```

For binary content, return a `blob` string with base64-encoded data instead of `text`:

```json
{"mimeType": "image/png", "blob": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII="}
```

A `uri` field in the response is optional and ignored. Shopware always uses the URI declared in `mcp.xml`. A non-empty `mimeType` in the response takes precedence over the `mime-type` in `mcp.xml`. Since Shopware 6.7.17.0, a plain-text response is no longer accepted. Wrap the content in a JSON object.

Since 6.7.17.0, invalid JSON, malformed messages or resource contents, and a `{"success": false, "error": "..."}` response produce an MCP error for the client. The error carries your `error` message, or a message that names the prompt or resource and what is wrong with the response.

## Verifying the signature

Every external webhook request is signed with HMAC-SHA256 using the shop-specific secret exchanged during app registration. Always verify the `shopware-shop-signature` header before processing the request:

```javascript
// Node.js example
const crypto = require('crypto');

function verifySignature(body, signature, appSecret) {
    if (typeof signature !== 'string' || signature.length === 0) return false;
    const expected = crypto
        .createHmac('sha256', appSecret)
        .update(body)
        .digest();
    const received = Buffer.from(signature, 'hex');
    if (received.length !== expected.length) return false;
    return crypto.timingSafeEqual(received, expected);
}

app.post('/mcp/sync-orders', (req, res) => {
    const signature = req.headers['shopware-shop-signature'];
    const rawBody = req.rawBody; // unparsed request body string

    // Set APP_SECRET to the shop-specific secret exchanged during app registration.
    if (!verifySignature(rawBody, signature, process.env.APP_SECRET)) {
        return res.status(401).json({ error: 'Invalid signature' });
    }

    const { arguments: args, source } = req.body;
    // ... handle the tool call
});
```

## Returning a response

Return JSON as the tool result body. When the call succeeds, Shopware forwards that body to the AI client:

```json
{"success": true, "data": {"synced": 42, "errors": 0}}
```

For consistency with core tools, follow the `{"success": bool, "data": ..., "_meta": ...}` / `{"success": false, "error": "..."}` convention. If an external response decodes to an array without a `success` key, Shopware logs a warning; it does not reject the response solely for that omission.

On a timeout, connection error, or HTTP 4xx or 5xx, Shopware does not forward the app's body. The client receives `{"success": false, "error": "App capability \"…\" execution failed: …"}`, including the exception message. For an internal path, Shopware returns the response body whatever the HTTP status. An empty body becomes `{"success": false, "error": "Empty response"}`.

Starting with Shopware 6.7.16.0, Shopware reads a body with a boolean `success` as a tool result. A top-level `code`, or `error` as an object with `message` and `code`, becomes `structuredContent.error.code`. Other top-level keys become metadata. Any other body is passed on as text only.

Since Shopware 6.7.17.0, the client gets the result in the format of its protocol revision. Clients on 2025-06-18 and later get your `data` as plain JSON in the text block and as `structuredContent`, with `isError` for a failed call. Clients on older revisions get your body as the text block. In 6.7.16.x, every client got your body as the text block. The envelope stays the response format of app tools. See [Response format](../../../products/tools/mcp-server/tools-reference.md#response-format).

Since 6.7.17.0, a result in the envelope that is larger than about 100 KB of data is stored and sent as a link, like the results of core tools. Before, app tool results were never offloaded. See [Large tool results](../../../products/tools/mcp-server/tools-reference.md#large-tool-results).

**Timeout:** App webhook calls time out after `shopware.mcp.app_tool_timeout` seconds (default: 10). Keep responses fast or use async patterns with status polling.

## Locale resolution

Labels and descriptions in `mcp.xml` support translations via `lang` attributes. Shopware serves the translation for the system default language. If that language is missing, it uses `en-GB`, or the first translation you declared.

MCP clients such as Claude Desktop or Cursor show the capability title instead of the technical name. App tools and prompts forward their stored label as the title; app resources do not currently set a title.

## Installing the app

Apps are installed through the standard Shopware app lifecycle (**Settings → Extensions → My Apps**, or via the **Shopware CLI**). After installation and activation, eligible MCP capabilities are loaded automatically into the server catalogue. Tools are initially deferred until the client discovers them or enables the app's toolset.

Verify with:

```bash
bin/console debug:mcp
```

The list covers tools only, and the Handler column shows `(app-provided)` for app tools. `bin/console debug:mcp <name>` shows one capability, including its handler, for a tool, prompt, or resource. To see what a specific integration can reach (respecting its per-integration allowlist), pass `--integration=SWIA...` with the integration's access key.

Starting with Shopware 6.7.16.0, integrations and non-admin users can only call your tools after they are selected in their MCP allowlist. Tell operators which tools to select, see [Allowlist per user or integration](../../../products/tools/mcp-server/configuration.md#per-principal-allowlist).

## Further reading

- [MCP Concepts](../../../products/tools/mcp-server/mcp-concepts.md): tools, resources, and prompts explained
- [Best Practices](../../../products/tools/mcp-server/best-practices.md): design principles for MCP tools
- [Extending via Plugin](../plugins/mcp-server.md): in-process PHP alternative
- [McpHelloWorld](https://github.com/shopwareLabs/McpHelloWorld): minimal example app registering tools, prompts, and resources via webhook
