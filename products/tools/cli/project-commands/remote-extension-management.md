---
nav:
  title: Remote Extension Management
  position: 4
meta:
  description: Shopware CLI manages remote extensions for Shopware SaaS through the Shopware API, supporting uploads, installation, updates, and activation per environment.
---

# Remote Extension Management

Shopware CLI provides a CLI wrapper around Shopware's built-in extension management commands. It lets you install, manage, and control extensions in your Shopware project through the Shopware API—with the same capabilities as the Extension Manager in the Shopware 6 Administration panel, but automation-friendly from the CLI.

This is one of the most commonly used command families in Shopware CLI, especially with [Shopware SaaS](../../../saas/index.md) customers who use it to automate extension uploads and lifecycle management directly to their hosted shops without needing the Admin UI.

::: info
This functionality was designed for Shopware SaaS and should not be used for self-hosted installations. [The recommendation is to use the Deployment Helper and install all plugins via Composer](../../../../guides/hosting/installation-updates/deployments/deployment-helper/index.md)
:::

To use the extension manager, you need a `.config/shopware-project.yml` or set environment variables. See here for more information about the [Fixture Bundle](../../../../guides/development/tooling/fixture-bundle.md).

::: warning
Make sure you log in using your username and password to the CLI. The extension API can be used **only by users**.
:::

## Targeting an environment

All commands in this family accept the global `-e`/`--env` flag to target a named environment from the `environments` section of `.config/shopware-project.yml` (see the [Environment executors](../../../../guides/development/dev-environment.md#environment-executors) reference). When set, the command uses that environment's `url` and `admin_api` credentials instead of the top-level configuration. An unknown environment name causes the command to fail instead of silently falling back to the default configuration.

```bash
shopware-cli project extension list -e staging
```

## Commands

### List all extensions

```bash
shopware-cli project extension list
```

### Install an extension

```bash
shopware-cli project extension install <extension-name>
```

### Uninstall an extension

```bash
shopware-cli project extension uninstall <extension-name>
```

### Update an extension

```bash
shopware-cli project extension update <extension-name>
```

### Outdated extensions

Shows all extensions that have an update available.

```bash
shopware-cli project extension outdated
```

### Upload extension

Uploads an extension to the Shopware instance.

```bash
shopware-cli project extension upload <path-to-extension-zip>
```

### Delete extension

Deletes an extension from the Shopware instance.

```bash
shopware-cli project extension delete <extension-name>
```

### Activate extension

Activates an installed extension in the Shopware instance.

```bash
shopware-cli project extension activate <extension-name>
```

### Deactivate extension

Deactivates an installed extension in the Shopware instance.

```bash
shopware-cli project extension deactivate <extension-name>
```
