---
nav:
  title: About MCP
  position: 30
meta:
  description: The Shopware MCP Server exposes tools, resources, and prompts for AI agents through the Model Context Protocol, with ACL checks, allowlists, and dry runs.
---

# MCP Support in Shopware

## What is MCP?

The Model Context Protocol (MCP) is a standard interface that lets AI agents work with Shopware.

You don't need a custom integration for every AI platform. Shopware offers its features through one MCP server, and any MCP-compatible client can use it. Examples are Claude, Cursor, Codex, ChatGPT, Shopware Copilot, and other AI assistants.

At a high level:

```text

AI Client (Claude, Cursor, Codex, Copilot, ...)
          ↓
      MCP Client
          ↓
 Shopware MCP Server
          ↓
    Shopware Core

```

The MCP server translates between AI agents and Shopware. It offers tools, resources, and prompts. These tell agents what they can do and how to work safely with a Shopware instance.

## Why does Shopware provide MCP?

AI agents are becoming a new way to use software. Users no longer have to click through user interfaces or call APIs directly. They can hand tasks to an agent in natural language.

With MCP, Shopware describes its features in a way AI agents understand. Security, permissions, and operational control stay in place.

With MCP, agents can:

- Discover available tools and capabilities dynamically
- Access Shopware resources and reference data
- Understand data models through schema introspection
- Resolve entities without manually providing UUIDs
- Execute multi-step workflows without human hand-off
- Interact through a single standardized endpoint
- Operate with strict permission and security controls

## What does the Shopware MCP Server provide?

The Shopware MCP Server offers three types of capabilities that AI agents can find and use:

| Capability    | Purpose                                                                                                       | Examples                                                                                                                                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tools**     | Allow agents to perform actions and operations within Shopware                                                | Product search, entity retrieval, entity creation and updates, bulk writes, state transitions of orders, payments, and deliveries, media uploads, system configuration updates, checkout-related operations |
| **Resources** | Provide structured reference information that helps agents understand the Shopware environment and data model | Entity definitions, sales channels, currencies, languages, state machines, business events, extensions                                                                                                      |
| **Prompts**   | Provide domain-specific guidance and context for AI agents                                                    | Shopware context, query patterns, data model guidance, best practices                                                                                                                                       |

:::info

- Write operations support **dry-run execution**. Agents can check an action before they save the changes.
- Which capabilities are available depends on the configured integration, allowlist, and permissions.
- Together, tools, resources, and prompts help AI agents understand Shopware and do tasks safely and efficiently.

:::

## Security and control

Shopware MCP is built with security and governance in mind.

### Access control

Shopware checks every MCP request against Shopware permissions.

- ACL checks run on every call. Since Shopware 6.7.18.0, Shopware also checks the privileges a tool declares before the tool runs
- Agents only see the capabilities they are allowed to use
- Permissions are separated from capability visibility

### Allowlists

Administrators can set exactly which tools, resources, and prompts an agent may use.
So you can build an integration for each persona, for example:

- Buyer agent
- Merchant assistant
- Reporting bot
- Developer assistant

Each agent gets only the capabilities it needs for its job.

### Safe write operations

Write tools support dry-run execution by default. Agents can preview changes before they save them.

## Common use cases

### Shopper

Build buyer agents that help users discover and purchase products. Example: "Find me running shoes under €100 and add the best-rated option to my cart."

Potential capabilities:

- Product discovery
- Product comparison
- Cart management
- Checkout assistance

### Merchant

Build AI assistants that help you manage and run a Shopware store.

Examples:

- Generate product descriptions
- Analyze customer behavior
- Update product information
- Create reports
- Manage catalog changes
- Review orders

### Developer

Build AI-powered integrations and automation workflows.

Examples:

- Store migrations
- Data imports and transformations
- Development assistants
- Custom MCP tools
- Operational automation

Developers can also extend MCP using plugins, bundles, apps, and custom integrations.

## Extending MCP

You can extend the Shopware MCP Server with your own capabilities.

You can extend it with:

- Plugins
- Symfony bundles
- Apps using webhooks
- Apps using scripts

So partners and developers can add their own tools, resources, and prompts that fit their business needs.

## MCP ecosystem

| Component                                                                  | Purpose                                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [`shopware/shopware`](https://github.com/shopware/shopware)                | Core MCP server implementation                                          |
| [`SwagMcpDevTools`](https://github.com/shopware/SwagMcpDevTools)           | Development and debugging tools (log search, log stream, notifications) |
| [`SwagMcpMerchantTools`](https://github.com/shopware/SwagMcpMerchantTools) | Merchant-focused workflows and tools                                    |
| [`sw-paas` CLI MCP server](../../paas/shopware/fundamentals/mcp.md)        | Manage Shopware PaaS Native resources from an AI client                 |

## Status

The Shopware MCP Server is currently available as an experimental feature.

It stays experimental as long as the MCP protocol and the libraries it builds on are experimental. We aim to make it stable with Shopware 6.8, but it may stay experimental longer, for example until Shopware 6.9. See [Introduction](./intro.md).

:::info
Introduced in Shopware 6.7.11.0
Progressive tool discovery and the removal of the `MCP_SERVER` feature flag in Shopware 6.7.14.0
Connect-time toolset selection and `symfony/mcp-bundle` 0.13 in Shopware 6.7.15.0
Explicit MCP allowlists for integrations and non-admin users, `structuredContent` in tool results, and `symfony/mcp-bundle` 0.14 in Shopware 6.7.16.0
OAuth login for MCP clients, tool results in the format of the negotiated protocol revision, the optional stateless 2026-07-28 revision, tool annotations, and `symfony/mcp-bundle` 0.15 in Shopware 6.7.17.0
The stateless 2026-07-28 revision by default, enforced tool privileges, error codes with field pointers, and the bulk write, state transition, and feedback tools in Shopware 6.7.18.0
Based on the MCP specification
Available through the `/api/_mcp` and `/store-api/_mcp` endpoints
:::

The feature is still evolving. APIs, capabilities, and extension points may change based on community and partner feedback. The [Upgrade notes](./upgrade-notes.md) list what changed in each version and what to check after an update.

## Summary

The Shopware MCP Server gives AI agents a standard and secure way to work with Shopware.
It offers tools, resources, and prompts through MCP. Developers, merchants, and AI systems can use them to build strong commerce experiences without custom integrations.
You might want to build a buyer agent, create a merchant assistant, or extend Shopware with your own AI capabilities. In each case, MCP is the foundation for Agentic Commerce.

## Next steps

Now that you know what MCP is, read the technical documentation to set up, configure, and extend the [Shopware MCP Server](../mcp-server/intro.md)
