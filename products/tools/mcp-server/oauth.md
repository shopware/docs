---
nav:
  title: OAuth login
  position: 25
meta:
  description: Let MCP clients such as claude.ai and Claude Code sign in to the Shopware Admin API MCP endpoint with OAuth, using an Administration user and a registered OAuth client.
---

# OAuth login for MCP clients

Since Shopware 6.7.17.0, MCP clients can sign in to the Admin API endpoint `/api/_mcp` with OAuth. The client opens the Administration login, and the user approves access. The client then gets a token that works only on the MCP endpoint.

Shopware supports neither dynamic client registration nor client ID metadata documents. So the login needs two steps:

1. A server administrator registers the MCP client in `config/packages/shopware.yaml` and clears the cache. See [Register the client](#register-the-client).
2. The user enters the endpoint URL and the registered client ID in the MCP client. Claude Code also needs the registered callback port.

OAuth is an additional way in. Integration credentials, user access keys, and all existing bearer tokens keep working. See [Authentication methods](./getting-started.md#authentication-methods). The Store API endpoint `/store-api/_mcp` does not use OAuth.

:::warning Administration logout signs out MCP clients
Logging out of the Administration revokes the refresh tokens of all the user's MCP clients. They lose access once their current access token expires. Then the user must sign in again. See [Revoke access](#revoke-access).
:::

## Register the client

Clients can't register themselves. Shopware answers a request to `POST /register` with `invalid_client`. A server administrator adds each MCP client as a public OAuth client under `shopware.api.oauth_clients`, for example in `config/packages/shopware.yaml`:

```yaml
shopware:
    api:
        oauth_clients:
            claude-ai:
                name: 'Claude'
                redirect_uris:
                    - 'https://claude.ai/api/mcp/auth_callback'
```

Then clear the cache with `bin/console cache:clear`.

- The key (`claude-ai`) is the client ID. You can choose it freely and enter it in the MCP client.
- `name` is shown on the consent page. Both `name` and at least one entry in `redirect_uris` are required.
- Your entries are added to the default client `shopware-cli`. They don't replace it.
- Public clients have no client secret. Leave the secret empty in the MCP client.

Don't use the name or the access key of an integration as the client ID. Shopware rejects both before the login page appears.

Redirect URIs must match exactly, with these rules:

- `https` URIs and private-use schemes of native apps, such as `cursor://`, are allowed.
- `http` is allowed only for `localhost`, `127.0.0.1`, and `[::1]`.
- On `http://127.0.0.1` and `http://[::1]`, any port matches. On `http://localhost`, the port must match exactly.
- When the kernel runs in the `dev` environment, `http` is allowed for every host.

Shopware rejects an authorization request to an `http` redirect URI on another host with `400` and `FRAMEWORK__OAUTH_INSECURE_REDIRECT_URI`. The check runs on each request, not when the configuration is loaded. So an existing `http` entry doesn't break the Admin API. Change such entries to `https`.

## Connect Claude (claude.ai)

This section covers custom connectors added in Claude, including when you use them from Claude Desktop. It doesn't apply to servers configured locally in `claude_desktop_config.json`. For those, see [Getting Started](./getting-started.md#claude-desktop-and-cursor).

Requirements:

- Shopware 6.7.17.0 or later.
- The shop is reachable on the public internet over `https` on port 443. Custom connectors connect from Anthropic's cloud, not from your computer. This is also true when you use them in Claude Desktop. If a firewall protects the shop, allow [Anthropic's IP addresses](https://platform.claude.com/docs/en/api/ip-addresses).
- An Administration user who may use MCP. See [What the token allows](#what-the-token-allows).

Steps:

1. Register Claude as described in [Register the client](#register-the-client), with the redirect URI `https://claude.ai/api/mcp/auth_callback`.
2. In Claude, open [Customize → Connectors](https://claude.ai/customize/connectors). On Team plans, Owners and Primary Owners add connectors under **Organization settings → Connectors**. On Enterprise plans, a custom role with **Manage access to Libraries** can also add them.
3. Click **+ Add**, then **Add custom connector**.
4. Enter a name and the URL with the toolsets you need, for example `https://<your-shop>/api/_mcp?toolsets=entity,state`. Claude reads `tools/list` once per connection and ignores `notifications/tools/list_changed`. Without `?toolsets=`, Claude sees only the discovery tools. A toolset enabled during the conversation never becomes visible. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting) and the [list of toolsets](./tools-reference.md#toolsets).
5. Choose **OAuth**, then **Your own OAuth client**.
6. Enter the client ID, for example `claude-ai`, and leave the client secret empty.
7. Click **Add**, then **Connect**. Shopware opens the Administration login. Sign in, check the consent page, and click **Allow access**.

The consent page names the client and the host it redirects to. It also says that access is limited to the MCP endpoint.

For the current Claude UI, see [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

## Connect Claude Code

Claude Code calls back on `http://localhost:<port>/callback`. `localhost` ports must match exactly, so register a fixed port:

```yaml
shopware:
    api:
        oauth_clients:
            claude-code:
                name: 'Claude Code'
                redirect_uris:
                    - 'http://localhost:53682/callback'
```

Then add the server with the same client ID and port:

```bash
claude mcp add --transport http --client-id claude-code --callback-port 53682 shopware 'https://your-shop.example.com/api/_mcp?toolsets=entity'
```

Since Shopware 6.7.18.0, a client that speaks the stateless 2026-07-28 revision uses it. That revision has no `shopware-toolset-enable`. So name the toolsets you need in the URL. See [Select toolsets when connecting](./getting-started.md#select-toolsets-when-connecting) and [Protocol revisions](./configuration.md#protocol-revisions).

Adding the server doesn't sign in yet. Start Claude Code and run `/mcp` to authenticate the `shopware` server. Claude Code opens the Administration login in the browser. Sign in and click **Allow access**. Alternatively, run `claude mcp login shopware` from your shell.

Claude Code refuses plain `http` token endpoints on hosts other than `localhost`, `127.0.0.1`, and `::1`. A local shop on another host, such as `shop.localhost`, needs `https`.

## What the token allows

The token carries the rights of the user who approved the request:

- The user's ACL role decides which data the tools may read and change. Since Shopware 6.7.18.0, Shopware checks the privileges a tool declares before the tool runs. See [ACL and permissions](./configuration.md#acl-and-permissions).
- The user's MCP allowlist decides which tools, resources, and prompts the client sees. An admin user skips the allowlist and can use every tool. For any other user, select the capabilities under **Settings → Users & Permissions → [user] → MCP tool allowlist**. A user without a selection can't use any tool. See [allowlists per user or integration](./configuration.md#per-principal-allowlist).

A token issued with the MCP `resource` works on `/api/_mcp` only. Every other Admin API route answers it with `401`, including `/api/_info/system-health-check`. A refresh keeps the resource. Tokens requested without `resource` are plain Admin API tokens and also work on `/api/_mcp`. `shopware-cli` requests such tokens, for example.

Token lifetimes:

- Access tokens are valid for `shopware.api.access_token_ttl` (default 10 minutes).
- Refresh tokens are valid for `shopware.api.refresh_token_ttl` (default one week).

There is no separate setting for MCP tokens.

## Revoke access

In Shopware 6.7.17.0, you can't revoke a single client session. These actions revoke the refresh tokens of every client of a user, including all other MCP clients and the Administration:

- Logging out of the Administration. The clients lose access once their current access token expires, at most `access_token_ttl` later.
- Changing the user's password, or deactivating or deleting the user. This also invalidates the user's access tokens immediately.

## How it works

This section is for integration developers and for debugging.

1. The client calls `/api/_mcp` without a token. Shopware answers `401` with `WWW-Authenticate: Bearer resource_metadata="..."`. This header points to the protected resource metadata (RFC 9728). If the client sent an invalid or expired token, the header also contains `error="invalid_token"`.
2. The client reads the protected resource metadata and the authorization server metadata (RFC 8414):

   | Document                       | URL                                                            |
   | ------------------------------ | -------------------------------------------------------------- |
   | Protected resource metadata    | `https://<shop>/.well-known/oauth-protected-resource/api/_mcp` |
   | Authorization server metadata  | `https://<shop>/.well-known/oauth-authorization-server/api`    |

   The issuer is `https://<shop>/api`. The authorization server metadata advertises only these:

   - The authorization code grant with PKCE (`S256`)
   - Refresh tokens
   - Public clients (`token_endpoint_auth_methods_supported: ["none"]`)

   The other grants of `/api/oauth/token` keep working but are not advertised.
3. The client opens `/api/oauth/authorize` in the browser with the RFC 8707 `resource` parameter set to the MCP endpoint. Shopware forwards to the Administration. There the user logs in and approves access on the consent page.
4. The client exchanges the code at `/api/oauth/token`. The authorization response contains `iss` (RFC 9207).

The URLs use the request host if it is an allowed MCP host. Allowed MCP hosts are the host of `APP_URL` and the hosts of all sales channel domains. Otherwise the URLs use `APP_URL`.

The endpoint URL may have a query, such as `/api/_mcp?toolsets=state`. Then the metadata URL and the `resource` in the metadata keep that query, as RFC 9728 requires. The token itself is valid with and without the query.

The protected resource metadata requires `https`, except for `localhost`, `127.0.0.1`, and `::1`. A shop on another plain `http` host answers the metadata URL with `404` and `MCP__OAUTH_PROTECTED_RESOURCE_METADATA_UNAVAILABLE`. So clients cannot discover the login.

## Installations in a subdirectory

The well-known URIs are always at the host root. For a shop at `https://shop.example/shop`, the issuer is `https://shop.example/shop/api` and the metadata URLs are:

```text
https://shop.example/.well-known/oauth-protected-resource/shop/api/_mcp
https://shop.example/.well-known/oauth-authorization-server/shop/api
```

These paths are outside Shopware. Rewrite them in the web server to `/shop/.well-known/oauth-protected-resource/api/_mcp` and `/shop/.well-known/oauth-authorization-server/api`.

Nginx:

```nginx
location = /.well-known/oauth-protected-resource/shop/api/_mcp { rewrite ^ /shop/.well-known/oauth-protected-resource/api/_mcp last; }
location = /.well-known/oauth-authorization-server/shop/api { rewrite ^ /shop/.well-known/oauth-authorization-server/api last; }
```

Apache, in the virtual host:

```apache
RewriteEngine On
RewriteRule ^/?\.well-known/oauth-protected-resource/shop/api/_mcp$ /shop/.well-known/oauth-protected-resource/api/_mcp [PT,L]
RewriteRule ^/?\.well-known/oauth-authorization-server/shop/api$ /shop/.well-known/oauth-authorization-server/api [PT,L]
```

Keep the query string. The metadata URL carries the query of the endpoint URL, such as `?toolsets=entity,state`. The metadata must return it. Both examples pass it on, because the target has no `?` of its own.

Shopware does not serve `/.well-known/oauth-authorization-server` or `/.well-known/oauth-protected-resource` at the root. Those paths stay free for extensions.

## Troubleshooting

| Symptom                                                                                | Cause                                                                                                                                                                               |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `401` with `invalid_client` (`Client authentication failed`) instead of the login page | The client ID is not registered under `shopware.api.oauth_clients`, or the cache was not cleared after adding it                                                                    |
| `400` with `FRAMEWORK__OAUTH_INVALID_REDIRECT_URI` instead of the login page           | The redirect URI the client sent doesn't match a registered one exactly, for example a different `localhost` port                                                                   |
| `400` with `FRAMEWORK__OAUTH_INSECURE_REDIRECT_URI`                                    | The redirect URI uses `http` on a host other than `localhost`, `127.0.0.1`, or `[::1]`                                                                                              |
| Token request fails with `invalid_target`                                              | The Administration was built before Shopware 6.7.17.0 and drops `resource` on the consent page. Rebuild the Administration. The error also occurs when `resource` names another URL |
| The client finds no login, or the metadata URL answers `404`                           | The shop runs on plain `http`, or it is installed in a subdirectory without the [rewrite](#installations-in-a-subdirectory)                                                         |
| Connected, but the discovery tools find no tools                                       | The user has no MCP allowlist selection, see [What the token allows](#what-the-token-allows)                                                                                        |
| Another Admin API call with the MCP token answers `401`                                | Expected. A token issued for the MCP endpoint works only there                                                                                                                      |
| claude.ai can't connect at all                                                         | The shop isn't reachable from Anthropic's IP addresses, or it uses a port other than 443                                                                                            |

OAuth errors of the Admin API carry these fields at the top level of the response body (RFC 6749, section 5.2), next to the existing `errors` array:

- `error`
- `error_description`
- `hint`, when known

For the design decisions, see the ADR [OAuth authentication of MCP clients on the Admin API](../../../resources/references/adr/2026-10-21-mcp-oauth-client-authentication.md).
