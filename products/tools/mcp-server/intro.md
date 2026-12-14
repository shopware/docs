---
nav:
  title: MCP Server
  position: 30
meta:
  description: Shopware's native MCP server connects AI clients to Admin API and Store API endpoints with authentication, tool discovery, and extensible capabilities.
---

# MCP Server

The Model Context Protocol (MCP) is an open standard that enables AI clients (Claude Desktop, Cursor, and Claude Code) to communicate with external systems via a structured, tool-based interface. Instead of copy-pasting data into a chat window, an AI agent can call a tool like `shopware-entity-search` directly and receive structured results that it can reason about.

Shopware ships a native MCP server with the core platform. It exposes an endpoint at `/api/_mcp` that any MCP-compatible AI client can connect to using integration credentials or, since 6.7.17.0, [OAuth login](./oauth.md), and a sales-channel-facing endpoint at `/store-api/_mcp` — see [Store API MCP](./store-api.md).

:::info Shopware PaaS Native
This section covers the MCP server of the Shopware core. To manage Shopware PaaS Native resources from an AI client, use the separate MCP server of the `sw-paas` CLI, see [PaaS MCP Server](../../paas/shopware/fundamentals/mcp.md).
:::

:::info Experimental
The MCP server is considered experimental until Shopware 6.8. APIs and tool names may change before the stable release.

The MCP server was introduced in Shopware 6.7.11.0 behind the `MCP_SERVER` feature flag. Shopware 6.7.14.0 removes the flag and introduces progressive tool discovery. Shopware 6.7.15.0 moves to `symfony/mcp-bundle` 0.13 and adds connect-time toolset selection. Shopware 6.7.16.0 moves to `symfony/mcp-bundle` 0.14, changes an unset MCP allowlist from "everything allowed" to "nothing allowed", and adds `structuredContent` and `isError` to tool results. Shopware 6.7.17.0 moves to `symfony/mcp-bundle` 0.15 and adds OAuth login for MCP clients on `/api/_mcp`. Shopware 6.7.18.0 serves the stateless 2026-07-28 protocol revision by default, checks the privileges a tool declares before the tool runs, and returns error codes for failed tool calls. It also switches `/store-api/_mcp` off until a sales channel enables it. See the [Upgrade notes](./upgrade-notes.md) for what applies to which version and [Configuration](./configuration.md) for the current settings.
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

**Plugins and Symfony bundles** run in-process with full access to DAL repositories, the service container, and the Shopware plugin lifecycle. They register tools, prompts, and resources via Symfony service tags. Shopware ships [SwagMcpMerchantTools](./shopware-extensions.md) (merchant workflow tools) and [SwagMcpDevTools](./shopware-extensions.md) (developer diagnostics) as examples of what plugins and bundles can do, but extension developers are free to build any capability as a plugin.

**Apps** register capabilities declaratively in `Resources/mcp.xml`. Shopware calls the app's endpoint over HTTP at runtime, using an HMAC-signed request. Use an app when your logic runs on a remote service, requires cloud compatibility, or should be deployed independently from Shopware.

### Two servers, one bundle

Shopware runs two MCP servers side by side: `admin` behind `/api/_mcp` and `store_api` behind `/store-api/_mcp`. Both have existed since Shopware 6.7.11.0. Up to 6.7.14.x, Shopware built the Store API server by hand next to the bundle's single server. Since 6.7.15.0, both are declared under the `servers` key of the `symfony/mcp-bundle` configuration. Each server has its own registry, its own session store, and its own set of protocol handlers. A session created on one endpoint is therefore not valid on the other.

The bundle's own HTTP transport is switched off for both servers. Shopware's controllers own the endpoints, so authentication, rate limiting, and the capability allowlist always run before a request reaches the bundle.

Capabilities are registered at container compile time from their service tags. Core capabilities are assigned to a server by namespace prefix. Plugin and third-party bundle capabilities are assigned by Shopware based on the tag they carry: `shopware.mcp.*` goes to the Admin API server, and `shopware.store_api_mcp.*` goes to the Store API server. App capabilities are loaded at runtime and are only served on the Admin API server.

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

Since 6.7.18.0, both endpoints serve the session-based handshake protocol era, up to revision 2025-11-25, and the stateless 2026-07-28 revision by default, and the client picks. On the handshake era, the SDK negotiates the concrete revision from the client's `initialize` request. The stateless revision issues no `Mcp-Session-Id`, so clients select toolsets in the URL, and `/api/_mcp` sends list changes through `subscriptions/listen`. Set `shopware.mcp.protocol_era` to `legacy` to serve only the handshake era. See [Protocol revisions](./configuration.md#protocol-revisions). In 6.7.17.0, the stateless revision was available but off by default. Before 6.7.17.0, Shopware disabled it on both endpoints. The bundle may not cover every feature of the reference revision, and some areas of the spec are only partially implemented.

Shopware supports cursor pagination for capability lists and emits `listChanged` notifications when capabilities change. The following table lists the remaining known gaps.

| Area                                        | Status                                                                                                                                                                                                                            |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resource subscriptions                      | Not implemented (resource templates are supported)                                                                                                                                                                                |
| Completion utility for prompt/URI arguments | Only for the `{entity}` argument of the OpenAPI entity resource templates, since 6.7.18.0                                                                                                                                         |
| ACL checks on resources                     | Not implemented (resources are public within the authenticated session, except stored tool results, which only their caller can read, and `shopware://openapi/admin/entity/{entity}`, which needs `{entity}:read` since 6.7.18.0) |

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
