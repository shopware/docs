---
nav:
  title: 'Extensibility and APIs'
  position: 30
---

# Extensibility and APIs

You extend Shopware SaaS through the [app system](../../../concepts/extensions/apps-concept.md): apps from the Shopware Store, your own private apps, app scripts running inside SaaS, themes, webhooks and the APIs. Because Shopware runs the platform for you, extensions are built as apps rather than plugins.

## How apps connect

App scripts and themes run inside SaaS. App backends, headless frontends and your other systems run elsewhere and talk to your shop through webhooks and the Admin and Store APIs.

![How apps and other systems connect to a Shopware SaaS shop through webhooks, the Admin API and the Store API](../../../assets/saas-app-connections.svg)

## What you can customize

| Option                                              | Supported on SaaS                |
| --------------------------------------------------- | -------------------------------- |
| Cloud-compatible extensions from the Shopware Store | Yes                              |
| Private apps (your own, not listed in the Store)    | Yes                              |
| App scripts                                         | Yes, run inside SaaS             |
| Themes                                              | Yes, uploaded as a private app   |
| Headless frontends, for example Shopware Frontends  | Yes                              |
| Plugins                                             | No, extensions are built as apps |
| Changes to Shopware's core                          | No                               |
| Database, server or container access                | No                               |

## App backends

If an app has its own backend, the app developer hosts it; it doesn't run on the SaaS infrastructure.

## APIs

- The Admin API and Store API are available. Connect external systems through API integrations.
- Rate limiting is in place to protect the platform.
- Split large payloads into several requests, for example with pagination.

## Webhooks

Webhooks are supported. Failed deliveries are retried using Shopware's standard retry logic.
