---
nav:
  title: MCP Server
  position: 110
---

# MCP Server

The `sw-paas` CLI includes a [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server. It lets AI assistants such as Claude Code, Codex, or any other MCP-compatible client query and manage your Shopware PaaS Native resources on your behalf.

The server runs locally over stdio and uses the same configuration and session as the other `sw-paas` commands. Every unary RPC of the Shopware PaaS Native API is exposed as an MCP tool, so the server covers organizations, projects, applications, builds, deployments, domains, commands, snapshots, secrets, and account management.

## Prerequisites

The MCP server needs a valid session. If you do not have an authenticated session, log in with the CLI first:

```sh
sw-paas auth
```

The server never starts the interactive browser login itself, because its standard output is reserved for the MCP protocol. If no valid session is found, it exits with an error asking you to run `sw-paas auth`.

For non-interactive environments, you can authenticate with an access token instead, either via the `--token` flag or the `SW_PAAS_TOKEN` environment variable. See the [account guide](./account.md) for how to create tokens.

## Register the server

Register the server with your MCP client using `sw-paas mcp-server` as the command. For Claude Code:

```sh
claude mcp add --scope user shopware-paas -- sw-paas mcp-server
```

For clients configured with a JSON file, such as Codex or Claude Desktop, add an entry like this:

```json
{
  "mcpServers": {
    "shopware-paas": {
      "command": "sw-paas",
      "args": ["mcp-server"]
    }
  }
}
```

Global CLI options, such as `--environment` or `--token`, can be added to the command arguments as needed.

## Options

| Option            | Default | Description                                                    |
| ----------------- | ------- | -------------------------------------------------------------- |
| `--read-only`     | `true`  | Only expose tools that do not modify any state                 |
| `--allow-secrets` | `false` | Also expose tools that return secret values or credentials     |
| `--list-tools`    | `false` | Print the available tools with their classification, then exit |

### Read-only mode

By default, only read-only tools are exposed. The assistant can inspect resources, read build logs, or check deployment statuses, but cannot change anything.

To also expose the tools that create, update, or delete resources, disable read-only mode, **use this very carefully**:

```sh
claude mcp add --scope user shopware-paas -- sw-paas mcp-server --read-only=false
```

::: warning
With `--read-only=false`, the assistant can trigger builds and deployments, run shell commands inside your applications, restore snapshots, and delete resources such as applications, projects, or secrets. Review each tool call before approving it, especially those marked as destructive. 
:::

### Secrets

Tools whose response contains secret values or credentials are hidden unless `--allow-secrets` is set, so that secrets are not sent to the model by accident:

| Tool                     | Returns                                       |
| ------------------------ | --------------------------------------------- |
| `get_secret`             | The secret, including its value               |
| `get_secret_by_id`       | The secret, including its value               |
| `list_secrets`           | The secrets, including their values           |
| `create_secret_bulk`     | The created secrets, including their values   |
| `create_token`           | The secret value of the new access token      |
| `create_service_account` | The secret token value of the service account |

**We recommend to not pass any secrets to your agent**

::: info
`create_secret_bulk`, `create_token`, and `create_service_account` also modify state, so they additionally require `--read-only=false`.
:::

## Available tools

Every unary RPC of the Shopware PaaS Native API is exposed as a tool, named after the RPC in snake case. To list all available tools, run:

```sh
sw-paas mcp-server --list-tools
```

For each tool, the output shows whether it is `read`, `write`, or `destructive`, whether it requires `--allow-secrets`, and the underlying RPC. This command does not require a session.

Streaming operations, such as the remote terminal, are not available through the MCP server. Use the corresponding `sw-paas` commands instead.

## Usage

Resources are nested as organization, project, and application, and most tools need an `organization_id`, `project_id`, and/or `application_id`. The assistant usually starts with `whoami` or `list_organizations` to discover these IDs, so you can refer to resources by name in your prompts.

Example prompts:

- "Why did the last build of the staging application fail?"
- "List the deployments of my production application from the last week."
- "Which domains are configured for my project, and are they validated?"
- "Show the output of the last command run in the staging application."

List tools hide deleted resources by default. Ask explicitly for deleted resources if you need them, and the assistant will pass `include_deleted=true`.
