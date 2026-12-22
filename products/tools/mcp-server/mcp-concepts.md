---
nav:
  title: MCP Concepts
  position: 15
meta:
  description: Shopware's MCP server uses tools for actions and queries, resources for read-only reference data, and prompts for domain guidance and task workflows.
---

# MCP Concepts

The Model Context Protocol (MCP) defines three building blocks that servers can offer: **tools**, **resources**, and **prompts**. Start by learning what each one does and when to use it. You need this to work with Shopware's MCP server or to build your own extensions.

The full specification is available at [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/).

## Tools

A tool is a function the AI agent calls to do something or to fetch data. The agent reads the tool's name and description. Based on the user's request, it decides when to call the tool. Tools take typed parameters and return structured results.

```mermaid
sequenceDiagram
 participant Client as AI Client
 participant SW as Shopware
 Client->>SW: call tool with arguments
 SW-->>Client: structured result
```

**When to use a tool:**

- The agent needs to decide when and whether to call it
- The operation requires parameters beyond a simple identifier
- The capability writes data, changes state, or runs dynamic queries
- You want the tool description to guide agent behavior (for example, "use this before building search criteria")

**Shopware examples:** `shopware-entity-search`, `shopware-entity-upsert`, `shopware-state-transition`

## Resources

A resource is read-only data at a fixed URI. Resources hold stable reference data. The agent or client can fetch it without making any decision. Unlike tools, resources have no description to guide the agent. They are just data at a known address.

```text
shopware://entities          → list of all entity names
shopware://sales-channels    → sales channels with IDs and domains
shopware://state-machines    → states and valid transitions per machine
```

**When to use a resource:**

- The data is read-only and identified by a stable, predictable URI
- The information is needed often and does not change during a session (entity names, currencies, languages)
- You want the client or agent to load context without using up its tool-call budget
- The dataset is small enough to fit in context (for large or dynamic data, use a tool with filter parameters instead)

**Shopware examples:** `shopware://entities`, `shopware://business-events`, `shopware://flow-actions`

## Prompts

A prompt is a named instruction template. It sets how the AI behaves in a specific domain. Prompts:

- Explain how to combine tools for real-world tasks
- Describe entity relationships
- Give guidance on recovering from errors

The user triggers a prompt (the client requests a specific prompt). The agent does not.

```mermaid
sequenceDiagram
 participant Client as AI Client
 participant SW as Shopware
 Client->>SW: request prompt by name
 SW-->>Client: system instructions
```

**When to use a prompt:**

- You want to give step-by-step instructions for common tasks
- You want to explain domain-specific concepts (entity relationships, state machine semantics)
- You want to mention available resources and when to use them

**Shopware example:** `shopware-context` explains the DAL criteria format and core entity relationships. It also lists the available tools by purpose and gives guidance on recovering from errors.

## Comparison

|                                    | Tool                             | Resource                              | Prompt                                |
| ---------------------------------- | -------------------------------- | ------------------------------------- | ------------------------------------- |
| **Invocation**                     | Agent decides when to call       | Client or agent fetches               | User selects in client                |
| **Parameters**                     | Yes, typed and named             | URI only                              | Optional arguments                    |
| **Can write data**                 | Yes                              | No                                    | No                                    |
| **Has description to guide agent** | Yes                              | No                                    | Yes                                   |
| **Counts as a tool call**          | Yes                              | No                                    | No                                    |
| **Best for**                       | Actions, queries with parameters | Reference lookups, pre-loaded context | System instructions, workflow recipes |

## How they work together

A well-designed MCP server uses all three:

1. **Resources** give reference data (entity names, sales channel IDs, state transitions). The agent doesn't waste tool calls on lookups.
2. **Prompts** explain how to combine tools for real tasks and remind the agent which resources exist.
3. **Tools** do the actual work: search, read, write, transition state.

For example, to ship an order, the agent would:

1. Read `shopware://state-machines` to confirm `ship` is a valid delivery action
2. Call `shopware-state-transition` with a transition `{"entity": "order_delivery", "id": "<delivery-uuid>", "action": "ship"}` and `dryRun: true` to preview
3. Call again with `dryRun: false` to execute

Since 6.7.18.0, `shopware-state-transition` replaces the deprecated `shopware-order-state` for this task.

The resource saved one tool that did the work; the prompt explained the pattern.

## Next steps

- [Getting Started](./getting-started.md): connect an AI client to your Shopware shop
- [Tools Reference](./tools-reference.md): all built-in tools, resources, and prompts
- [Best Practices](./best-practices.md): design principles for building your own tools
- [Extending via Plugin](../../../guides/plugins/plugins/mcp-server.md): add custom tools to Shopware
