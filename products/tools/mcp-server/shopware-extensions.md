---
nav:
  title: Shopware Extensions
  position: 80
meta:
  description: Shopware MCP projects include Shopware Copilot, SwagMcpMerchantTools for merchant workflows, SwagMcpDevTools for diagnostics, and local ai-coding-tools.
---

# Shopware MCP Extensions

Besides the core platform, Shopware ships several MCP-related projects. This page explains what each one does, who it is for, and how to get it.

## Shopware Copilot

Shopware Copilot is the AI assistant built into the Shopware Administration. It is the main user of the MCP server. Merchants chat with it to ask questions, get recommendations, and manage their store, without leaving Admin.

Behind the scenes, Copilot connects to the shop's `/api/_mcp` endpoint. You don't need any extra configuration to use Copilot. Once the MCP server is enabled, Copilot automatically has access to the registered tools and can use them on behalf of the merchant.

## SwagMcpMerchantTools

**Repository:** [`shopware/SwagMcpMerchantTools`](https://github.com/shopware/SwagMcpMerchantTools)\
**Distribution:** Composer (`composer require swag/mcp-merchant-tools`)\
**Tool prefix:** `merchant-*`

A Shopware plugin that adds merchant-focused workflow tools to the MCP server. Core tools are DAL primitives (search, read, upsert, delete). These tools are high-level workflows for merchant operators, with parameters people can read.

:::warning Experimental
`SwagMcpMerchantTools` is an experimental proof of concept with no backward-compatibility guarantee. It may be removed at any time, likely in favor of [Shopware Copilot](#shopware-copilot).
:::

### Available tools

| Tool                         | What it does                                                                                               |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `merchant-order-summary`     | Formatted overview of an order including customer, line items, totals, and current state                   |
| `merchant-customer-lookup`   | Find a customer by email address, customer number, or UUID                                                 |
| `merchant-product-create`    | Create a product with natural parameters (gross price, tax rate, currency code) and resolve IDs internally |
| `merchant-revenue-report`    | Revenue breakdown for a date range, grouped by day, week, or month                                         |
| `merchant-bestseller-report` | Top products by quantity sold for a date range                                                             |
| `merchant-storefront-search` | Customer-facing product search with resolved prices and customer-specific pricing                          |
| `merchant-cart-manage`       | Create, inspect, and modify a cart                                                                         |
| `merchant-cart-checkout`     | Complete a cart checkout                                                                                   |
| `merchant-checkout-methods`  | List available payment and shipping methods for a sales channel                                            |

All writing tools default to `dryRun=true`.

## SwagMcpDevTools

**Repository:** [`shopware/SwagMcpDevTools`](https://github.com/shopware/SwagMcpDevTools)\
**Distribution:** Composer (`composer require swag/mcp-dev-tools`)\
**Tool prefix:** `swag-dev-tools-*`

A Symfony bundle (not a plugin) that adds developer diagnostic tools to the MCP server. Use it where tools on your host cannot reach the Shopware instance directly, for example:

- SaaS environments
- Staging servers
- On-premises deployments

:::warning Experimental
`SwagMcpDevTools` is an experimental proof of concept with no backward-compatibility guarantee. It may be removed at any time.
:::

### Diagnostic tools

| Tool                        | What it does                                                                     |
| --------------------------- | -------------------------------------------------------------------------------- |
| `swag-dev-tools-log-stream` | Read recent Monolog entries from disk, filtered by level and timestamp           |
| `swag-dev-tools-log-search` | Search log files for substring matches, with optional level and filename filters |

Access is read-only. MCP authentication and the per-integration allowlist control it. The tools hide sensitive fields (passwords, tokens, auth headers) automatically. They cut values longer than 300 characters.

To install, require the package and add one line to `config/bundles.php`. This is simpler than managing a plugin lifecycle.

## ai-coding-tools

**Repository:** [`shopwareLabs/ai-coding-tools`](https://github.com/shopwareLabs/ai-coding-tools)\
**Distribution:** Claude Code plugin marketplace (community project, MIT-licensed, experimental)

A separate project for local MCP tools aimed at **developers**: code generation, testing, linting, cache clearing, and deployment operations. It is separate from the shop's `/api/_mcp` endpoint.

`/api/_mcp` gives AI clients access to shop data and merchant operations. `ai-coding-tools` gives AI coding assistants in your IDE access to the Shopware development environment itself. Use it when you want an AI coding assistant in your IDE to work against a local Shopware installation, for example to:

- Run `bin/console`
- Run tests
- Generate boilerplate code

### Installation

`ai-coding-tools` is a [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins). With Claude Code installed, add the marketplace and install only the plugins you need:

```bash
/plugin marketplace add shopwareLabs/ai-coding-tools
/plugin install dev-tooling@shopware-ai-coding-tools
```

The marketplace bundles several plugins, for example:

- `dev-tooling` (PHP/JS tooling via MCP)
- `gh-tooling` (GitHub CLI wrapper)
- `test-writing` (PHPUnit test generation)
- `chunkhound-integration` (semantic code research)

Some skills are also exported as portable [Agent Skills](https://agentskills.io) packages for tools such as Cursor, Codex, and Gemini CLI. The repository README has the full plugin list and setup steps.

:::warning Experimental
`ai-coding-tools` is an experimental community project, not an official Shopware product. Its plugins, skills, and commands can change or be removed at any time.
:::
