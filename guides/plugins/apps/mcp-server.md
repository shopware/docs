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

For an external URL, Shopware sends an HMAC-signed POST. For an internal path, it runs a Symfony subrequest. See [URL modes: external vs internal](#url-modes-external-vs-internal).

## Naming convention

When Shopware loads a capability into the MCP registry, it puts the app name in front of the name you declared in `mcp.xml`:

```text
app name: "my-erp"
declared name: "sync-orders"
→ final tool name: "my-erp-sync-orders"
```

Names may only contain `a-zA-Z0-9_-` (no dots). The final name is `<app name>-<declared name>`. So if the app's technical name is `shopware` or starts with `shopware-`, Shopware skips the capability and only logs a warning.

## Tool groups and discovery

Shopware puts all tools of an active app into one toolset, named after the app's technical name. You don't need an extra field in `mcp.xml` for this. An MCP client can find the tools with `shopware-tool-search`, or enable the whole app toolset with `shopware-toolset-enable`.

Shopware builds the toolset title from the app name. It replaces hyphens with spaces and capitalizes the first letter. For example, an app named `my-integration` gets the title "My integration tools".

Clients learn about app changes so they can refresh their tools, prompts, or resources. When you install, update, activate, deactivate, or delete an app, Shopware queues a `notifications/*/list_changed` message for the MCP sessions on the Admin API endpoint (`/api/_mcp`). It does so only for the capability types the app declares. Since Shopware 6.7.16.0, the message reaches every session, whichever server it is connected to. Before, only sessions on the server that handled the app change were notified.

:::info How notifications reach the client
On the session-based handshake revisions, Shopware queues notifications in the MCP session instead of pushing them. Since Shopware 6.7.16.0, a session detects an app change on its next request. The client then gets the notification with a later response. A client that sends no further request sees nothing. Queuing also needs a configured session store. See [Session store](../../../products/tools/mcp-server/configuration.md#session-store).

Since 6.7.17.0, clients on the stateless 2026-07-28 revision get the change through `subscriptions/listen` within about a second, if the shop serves that revision. Since 6.7.18.0, the Admin API endpoint serves it by default. See [Protocol revisions](../../../products/tools/mcp-server/configuration.md#protocol-revisions).

Since 6.7.17.0, Shopware also sends these notifications when someone edits an MCP allowlist or changes a user's `admin` flag. Running sessions are not told about changes in plugins and Symfony bundles, because those register their capabilities at container build time.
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

AI clients use the description to choose a tool. If `<description>` is missing, Shopware uses the label, and if that is missing too, the capability name.

### Input schema properties

Each `<property>` maps to a JSON Schema property in the tool's `inputSchema`:

| Attribute     | Required | Description                                                                                       |
| ------------- | -------- | ------------------------------------------------------------------------------------------------- |
| `name`        | yes      | Parameter name                                                                                    |
| `type`        | no       | JSON Schema type: `string`, `integer`, `number`, `boolean`, `array`, `object` (default: `string`) |
| `description` | no       | Description shown to the AI client                                                                |
| `required`    | no       | Whether the parameter is required (default: `false`)                                              |

### Tool annotations

Since Shopware 6.7.18.0, `<mcp-tool>` takes two optional attributes. Shopware sends them as the [tool annotations](../../../products/tools/mcp-server/tools-reference.md#tool-annotations) of the MCP specification. MCP clients use them to decide when to ask the user before a call:

| Attribute     | Annotation        | Description                                                                                                                    |
| ------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `read-only`   | `readOnlyHint`    | `true` when the tool never changes data, so clients can call it without asking the user                                        |
| `destructive` | `destructiveHint` | `true` when the tool can remove or overwrite existing data, `false` when it only adds data. Only meaningful when not read-only |

If you leave an attribute out, Shopware sends no hint for it. Clients then assume the tool may change data and is destructive. If you leave out both, the tool has no annotations. The `mcp-1.0.xsd` schema declares both as optional booleans:

```xml
<xs:attribute name="read-only" type="xs:boolean" use="optional"/>
<xs:attribute name="destructive" type="xs:boolean" use="optional"/>
```

A read-only tool:

```xml
<mcp-tool name="stock-check" url="https://app.example.com/mcp/stock-check" read-only="true">
    <label>Stock Check</label>
    <required-privileges>
        <privilege>product:read</privilege>
    </required-privileges>
</mcp-tool>
```

If the attributes contradict each other or the privileges, the app fails to install or update. The error `Contradicting MCP tool annotations in mcp.xml` names the tool. These combinations contradict:

- `read-only="true"` together with `destructive="true"`
- `read-only="true"` on a tool whose `<required-privileges>` contain a privilege that does not end in `:read`
- `destructive="false"` on a tool whose `<required-privileges>` contain a `:delete` privilege

`read-only="true" destructive="false"` is valid.

:::warning Require Shopware 6.7.18
Shopware 6.7.11 to 6.7.17 do not know the `read-only` and `destructive` attributes and reject an app that uses them. If you set them, require at least 6.7.18 in `<compatibility>` of your `manifest.xml`.
:::

### Required privileges

List the ACL privileges your tool needs with `<required-privileges>`. Since Shopware 6.7.18.0, Shopware checks them on the Admin API endpoint for every call, before it calls your tool. If the caller's ACL role lacks one of them:

- The call fails with the code `missing_privilege`.
- `details.privileges` lists the missing privileges.
- Shopware does not call your webhook or app script.

The Administration also uses the list. It warns operators when an integration's role is missing privileges that a tool expects.

The tool runs with the app's integration role. So you must also declare every privilege of `<required-privileges>` in the `<permissions>` of your manifest. Otherwise, the app fails to install or update, and the error names the tool and the missing privilege. Starting with Shopware 6.7.16.0, this also applies to apps without a `<permissions>` block. Before, those apps skipped the check.

The check applies to both URL modes:

- **External URL** (`https://...`): Shopware checks the privileges before it calls your webhook. Before 6.7.18.0, the list was for information only for external URLs, and Shopware called the webhook without checking it. If your backend controls access in other ways, keep doing so. For example, it may check `source.shopId` against what that shop is allowed to do.
- **Internal path** (`/...`): Shopware checks the privileges before the call, too. It then runs the call as a Symfony subrequest through the normal Admin API stack. So the ACL role is checked again, as with any other API call.

Declare exactly the privileges the tool needs. Since 6.7.18.0, an integration whose role lacks one of them can no longer call the tool. This holds even if the tool does not use that privilege in every call.

## URL modes: external vs internal

The `url` attribute supports two modes:

- **External URL** (`https://...`): Shopware sends an HMAC-signed POST to your remote endpoint. This is the default for SaaS integrations and any app hosted outside Shopware.
- **Internal path** (`/...`): Shopware runs the call as a Symfony subrequest. Your app can then serve the capability with [app scripts](./app-scripts/), without running an external server. Example: `url="/api/script/mcp-greet"`.

::: warning
An app without a `<setup>` section in `manifest.xml` has no secret. Shopware then skips that app's prompts, resources, and external tools, and writes no log entry. Internal-path tools don't need a secret.
:::

Use an internal path when your tool is a thin wrapper around data that Shopware already has. Use an external URL when you need to call an ERP, PIM, or any other system that Shopware can't reach directly.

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

In `Resources/scripts/api-mcp-greet/greet.twig`, read the call's `arguments` directly from `hook.request`:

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

`hook.request` holds the parsed POST body, and the arguments are in `hook.request.arguments`. Internal calls use the authentication context of the parent request, not webhook HMAC signatures. You only need to return the JSON envelope.

## Webhook protocol

When the AI client calls a capability with an external URL, Shopware sends an HTTP POST to the URL in `mcp.xml`:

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

In external webhooks, use `source.appVersion` when tool handling depends on the installed app version. Prompts and resources get the placeholder `"0.0.0"`.

For prompts, `tool` in the request body holds the prompt name, and `arguments` is an empty array:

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

Return a JSON array of message objects. Each has a `user` or `assistant` role and `content`:

```json
[
    {
        "role": "user",
        "content": "You are working with ERP-synced Shopware data..."
    }
]
```

Since Shopware 6.7.17.0, Shopware turns the array into prompt messages with a `user` or `assistant` role. In 6.7.16.0 and earlier, Shopware passes the response to the MCP SDK as a plain string, and the client gets "Error while handling prompt".

For resources, `tool` in the request body holds the resource name, and `arguments` holds the resource URI:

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

Return a JSON object with a `text` string:

```json
{"mimeType": "application/json", "text": "{\"connected\": true}"}
```

For binary content, return a `blob` string with base64-encoded data instead of `text`:

```json
{"mimeType": "image/png", "blob": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII="}
```

A few more rules for the resource response:

- A `uri` field is optional, and Shopware ignores it. It always uses the URI declared in `mcp.xml`.
- A non-empty `mimeType` wins over the `mime-type` in `mcp.xml`.
- Since Shopware 6.7.17.0, Shopware no longer accepts a plain-text response. Wrap the content in a JSON object.

Since 6.7.17.0, the client gets an MCP error for any of these responses:

- Invalid JSON
- Malformed messages or resource contents
- `{"success": false, "error": "..."}`

The error carries your `error` message. Otherwise, it names the prompt or resource and what is wrong with the response.

Since 6.7.18.0, an HTTP status outside 2xx, an empty body, or an unreachable endpoint fails with the generic messages in [Returning a response](#returning-a-response). This also applies to an internal path.

## Verifying the signature

Shopware signs every external webhook request with HMAC-SHA256. It uses the shop-specific secret exchanged during app registration. Always check the `shopware-shop-signature` header before you process the request:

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

Return JSON as the tool result body. When the call succeeds, Shopware passes that body on to the AI client:

```json
{"success": true, "data": {"synced": 42, "errors": 0}}
```

To match core tools, follow the `{"success": bool, "data": ..., "_meta": ...}` / `{"success": false, "error": "..."}` convention. If an external response decodes to an array without a `success` key, Shopware logs a warning. It does not reject the response just because the key is missing.

To report a failure with your own message, return the failure envelope. Any HTTP status works:

```json
{"success": false, "error": "Order 10042 is locked in the ERP.", "code": "erp_locked"}
```

Since Shopware 6.7.18.0, every other failure is a failed tool call with `isError: true` and the code `app_error`, in both URL modes. The message is generic. It doesn't contain your response body or an exception message. Shopware logs the details:

| Situation                                               | Message to the client                                                           |
| ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| HTTP status outside 2xx, body is not a failure envelope | `App capability "<name>" failed with HTTP status <status>.`                     |
| 2xx with an empty or whitespace-only body               | `App capability "<name>" returned an empty response with HTTP status <status>.` |
| Timeout or connection error of an external URL          | `App capability "<name>" could not be reached.`                                 |
| Exception during an internal-path call                  | `App capability "<name>" internal execution failed.`                            |

Before 6.7.18.0, it worked like this:

- The client got `{"success": false, "error": "App capability \"…\" execution failed: …"}` with the exception message.
- An internal path returned the response body, whatever the HTTP status.
- An empty body became `{"success": false, "error": "Empty response"}`.

Starting with Shopware 6.7.16.0, Shopware reads a body with a boolean `success` as a tool result:

- A top-level `code`, or `error` as an object with `message` and `code`, becomes `structuredContent.error.code`.
- Other top-level keys become metadata.

Shopware passes any other body on as text only.

Since 6.7.18.0, a failure envelope can also point to where the problem is, like the errors of core tools. Shopware copies these fields into `structuredContent.error`:

- `pointer`: a JSON pointer to the field, for example `/since`
- `recordIndex`: an integer
- `details`: an object

```json
{
  "success": false,
  "error": "record 0, /since: The date is in the future.",
  "code": "validation_failed",
  "pointer": "/since",
  "recordIndex": 0,
  "details": {"latestAllowed": "2026-12-10"}
}
```

Since Shopware 6.7.17.0, the client gets the result in the format of its protocol revision:

- Clients on 2025-06-18 and later get your `data` as plain JSON in the text block and as `structuredContent`. A failed call has `isError`.
- Clients on older revisions get your body as the text block.

In 6.7.16.x, every client got your body as the text block. App tools still respond with the envelope. See [Response format](../../../products/tools/mcp-server/tools-reference.md#response-format).

Since 6.7.17.0, if the envelope holds more than about 100 KB of data, Shopware stores the result and sends a link, as it does for core tools. Before, app tool results were never offloaded. See [Large tool results](../../../products/tools/mcp-server/tools-reference.md#large-tool-results).

**Timeout:** App webhook calls time out after `shopware.mcp.app_tool_timeout` seconds (default: 10). Keep responses fast, or use async patterns with status polling.

## Locale resolution

You can translate labels and descriptions in `mcp.xml` with `lang` attributes. Shopware serves the translation for the system default language. If that one is missing, it uses `en-GB`, or else the first translation you declared.

MCP clients like Claude Desktop or Cursor show the capability title instead of the technical name. App tools and prompts send their stored label as the title. App resources don't set a title yet.

## Installing the app

Install the app through the standard Shopware app lifecycle: **Settings → Extensions → My Apps**, or the **Shopware CLI**. After you install and activate it, Shopware loads its eligible MCP capabilities into the server catalogue. Tools start out deferred. They become available once the client discovers them or enables the app's toolset.

Verify with:

```bash
bin/console debug:mcp
```

The list shows tools only. The Handler column shows `(app-provided)` for app tools. `bin/console debug:mcp <name>` shows one tool, prompt, or resource, including its handler. To see what a specific integration can reach under its own allowlist, pass `--integration=SWIA...` with the integration's access key.

Starting with Shopware 6.7.16.0, integrations and non-admin users can only call your tools once the tools are selected in their MCP allowlist. Tell operators which tools to select. See [Allowlist per user or integration](../../../products/tools/mcp-server/configuration.md#per-principal-allowlist).

## Further reading

- [MCP Concepts](../../../products/tools/mcp-server/mcp-concepts.md): tools, resources, and prompts explained
- [Best Practices](../../../products/tools/mcp-server/best-practices.md): design principles for MCP tools
- [Extending via Plugin](../plugins/mcp-server.md): in-process PHP alternative
- [McpHelloWorld](https://github.com/shopwareLabs/McpHelloWorld): minimal example app registering tools, prompts, and resources via webhook
