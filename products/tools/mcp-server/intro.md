---
nav:
  title: MCP Server
  position: 30
meta:
  description: Shopware's native MCP server connects AI clients to Admin API and Store API endpoints with authentication, tool discovery, and extensible capabilities.
---

# MCP Server

The Model Context Protocol (MCP) is an open standard that lets AI clients talk to external systems through a structured, tool-based interface. Examples of AI clients are Claude Desktop, Cursor, and Claude Code. Instead of copy-pasting data into a chat window, an AI agent calls a tool like `shopware-entity-search` directly. It gets structured results back that it can reason about.

Shopware ships a native MCP server with the core platform. It has two endpoints:

- `/api/_mcp`: any MCP-compatible AI client can connect here with integration credentials or, since 6.7.17.0, [OAuth login](./oauth.md).
- `/store-api/_mcp`: the endpoint for sales channels. See [Store API MCP](./store-api.md).

:::info Shopware PaaS Native
This section covers the MCP server of the Shopware core. To manage Shopware PaaS Native resources from an AI client, use the separate MCP server of the `sw-paas` CLI, see [PaaS MCP Server](../../paas/shopware/fundamentals/mcp.md).
:::

:::info Experimental
The MCP server is experimental. It stays experimental as long as the MCP protocol and the libraries it builds on are experimental. These are `symfony/mcp-bundle` and the PHP MCP SDK `mcp/sdk`, which both have no stable release yet. We aim to make it stable with Shopware 6.8. If those libraries are still experimental then, the MCP server stays experimental longer, for example until Shopware 6.9. Until then, APIs and tool names may change.

How the MCP server changed per version:

- **6.7.11.0**: introduces the MCP server behind the `MCP_SERVER` feature flag.
- **6.7.14.0**: removes the flag and adds progressive tool discovery.
- **6.7.15.0**: moves to `symfony/mcp-bundle` 0.13 and adds connect-time toolset selection.
- **6.7.16.0**: moves to `symfony/mcp-bundle` 0.14. An unset MCP allowlist now means "nothing allowed" instead of "everything allowed". Tool results get `structuredContent` and `isError`.
- **6.7.17.0**: moves to `symfony/mcp-bundle` 0.15 and adds OAuth login for MCP clients on `/api/_mcp`.
- **6.7.18.0**: serves the stateless 2026-07-28 protocol revision by default. Shopware checks the privileges a tool declares before the tool runs and returns error codes for failed tool calls. `/store-api/_mcp` is off until a sales channel enables it.

See the [Upgrade notes](./upgrade-notes.md) for what applies to which version. See [Configuration](./configuration.md) for the current settings.
:::

## What the MCP server provides

The following table summarizes the MCP server's core capabilities.

| Capability         | Details                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **HTTP endpoints** | `POST /api/_mcp` and `POST /store-api/_mcp` via Streamable HTTP transport                                                    |
| **Authentication** | Integration or OAuth credentials for Admin API; Store API authentication headers for Store API                               |
| **Authorization**  | Admin API ACL enforcement or the current Store API sales-channel context                                                     |
| **Tool allowlist** | Per-integration and per-user selection in Admin UI; intersected when an app forwards `sw-app-user-id`                        |
| **Rate limiting**  | Per-endpoint rate limiting, keyed per user or integration (Admin API) or per sales-channel context and client IP (Store API) |
| **Discovery**      | A small default tool surface with search, session-scoped toolsets, and connect-time `?toolsets`                              |
| **Extensibility**  | Extensions can contribute custom tools, prompts, and resources                                                               |

## Architecture

**Core** owns the platform foundation: the HTTP endpoint, authentication bridge, ACL enforcement, rate limiting, capability discovery, and a set of low-level data access primitives (`shopware-entity-*`, `shopware-system-config-*`).

**Plugins and Symfony bundles** run in-process. They have full access to DAL repositories, the service container, and the Shopware plugin lifecycle. They register tools, prompts, and resources through Symfony service tags. Shopware ships two examples of what plugins and bundles can do: [SwagMcpMerchantTools](./shopware-extensions.md) (merchant workflow tools) and [SwagMcpDevTools](./shopware-extensions.md) (developer diagnostics). You are free to build any capability as a plugin.

**Apps** declare their capabilities in `Resources/mcp.xml`. At runtime, Shopware calls the app's endpoint over HTTP with an HMAC-signed request. Use an app when your logic runs on a remote service, needs cloud compatibility, or should deploy independently from Shopware.

### Two servers, one bundle

Shopware runs two MCP servers side by side:

- `admin` behind `/api/_mcp`
- `store_api` behind `/store-api/_mcp`

Both have existed since Shopware 6.7.11.0. Up to 6.7.14.x, Shopware built the Store API server by hand next to the bundle's single server. Since 6.7.15.0, both are declared under the `servers` key of the `symfony/mcp-bundle` configuration. Each server has its own registry, session store, and protocol handlers. So a session created on one endpoint is not valid on the other.

The bundle's own HTTP transport is off for both servers. Shopware's controllers own the endpoints. So authentication, rate limiting, and the capability allowlist always run before a request reaches the bundle.

Shopware registers capabilities from their service tags when the container compiles. It assigns each capability to a server:

- **Core capabilities**: by namespace prefix.
- **Plugin and third-party bundle capabilities**: by tag. `shopware.mcp.*` goes to the Admin API server, `shopware.store_api_mcp.*` goes to the Store API server.
- **App capabilities**: loaded at runtime and served only on the Admin API server.

### Plugin or App?

**Use a plugin or Symfony bundle when:**

- Your tool needs direct DAL/service container access
- You want to ship via the Shopware Marketplace
- Your capability is tightly coupled to Shopware's install / activate lifecycle

**Use an app when:**

- Your logic runs on a remote service (ERP, PIM, CRM, SaaS administration)
- You need Cloud compatibility (apps work where plugins cannot)
- Your capability should deploy and scale independently from Shopware

## Spec coverage and known limitations

Shopware's MCP server is built on `symfony/mcp-bundle` and takes the [MCP specification (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25) as its reference. Shopware 6.7.17.0 and 6.7.18.0 use `symfony/mcp-bundle ~0.15.0` with `mcp/sdk ^0.9.0`. For earlier versions, see the [Upgrade notes](./upgrade-notes.md).

Since 6.7.18.0, both endpoints serve two protocol versions by default, and the client picks one:

- The session-based handshake protocol era, up to revision 2025-11-25. The SDK negotiates the concrete revision from the client's `initialize` request.
- The stateless 2026-07-28 revision. It issues no `Mcp-Session-Id`, so clients select toolsets in the URL. `/api/_mcp` sends list changes through `subscriptions/listen`.

To serve only the handshake era, set `shopware.mcp.protocol_era` to `legacy`. See [Protocol revisions](./configuration.md#protocol-revisions). In 6.7.17.0, the stateless revision was available but off by default. Before 6.7.17.0, Shopware disabled it on both endpoints. The bundle may not cover every feature of the reference revision. Some areas of the spec are only partly implemented.

Shopware supports cursor pagination for capability lists. It sends `listChanged` notifications when capabilities change. The following table lists the remaining known gaps.

| Area                                        | Status                                                                                                                                                                                                                          |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resource subscriptions                      | Not implemented (resource templates are supported)                                                                                                                                                                              |
| Completion utility for prompt/URI arguments | Only for the `{entity}` argument of the OpenAPI entity resource templates, since 6.7.18.0                                                                                                                                       |
| ACL checks on resources                     | Not implemented. Resources are public within the authenticated session. Exceptions: stored tool results (only their caller can read them) and `shopware://openapi/admin/entity/{entity}` (needs `{entity}:read` since 6.7.18.0) |

If a feature you need is missing from `symfony/mcp-bundle`, check its [repository](https://github.com/symfony/mcp-bundle) for open issues and pending releases before building a workaround.

## In this section

The following table lists the pages included in this section.

| Page                                            | What you will find                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------ |
| [MCP Concepts](./mcp-concepts.md)               | What tools, resources, and prompts are and when to use each              |
| [Getting Started](./getting-started.md)         | Connect your first AI client to a Shopware shop                          |
| [OAuth login](./oauth.md)                       | Sign in MCP clients such as claude.ai and Claude Code with OAuth         |
| [Tools Reference](./tools-reference.md)         | All built-in tools, resources, and prompts with parameters               |
| [Store API MCP](./store-api.md)                 | The sales-channel endpoint: auth, tools, rate limits, advertisement      |
| [Configuration](./configuration.md)             | Allowlist, discovery, session store, rate limiting, CLI                  |
| [Upgrade notes](./upgrade-notes.md)             | What changed per Shopware version and what to check after an update      |
| [Best Practices](./best-practices.md)           | Design principles for building MCP tools                                 |
| [Extending the MCP Server](./extending.md)      | Tools, prompts, and resources for all three extension types side by side |
| [Examples](./examples.md)                       | Step-by-step workflows for common tasks                                  |
| [Troubleshooting](./troubleshooting.md)         | Fix common connection and permission issues                              |
| [Shopware Extensions](./shopware-extensions.md) | Copilot, SwagMcpMerchantTools, SwagMcpDevTools, ai-coding-tools          |

## Extension guides

To extend the MCP server with your own tools:

- [Extending via Plugin](../../../guides/plugins/plugins/mcp-server.md): in-process PHP with full DAL access, Shopware lifecycle
- [Extending via App](../../../guides/plugins/apps/mcp-server.md): webhook-based, works in Shopware Cloud
- [Side-by-side comparison](./extending.md): all three capability types for all three extension types
