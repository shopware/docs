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

| Option                                             | Supported on SaaS                |
| -------------------------------------------------- | -------------------------------- |
| Extensions marked **Cloud** in the Shopware Store  | Yes                              |
| Private apps (your own, not listed in the Store)   | Yes                              |
| App scripts                                        | Yes, run inside SaaS             |
| Themes                                             | Yes, delivered as an app         |
| Headless frontends, for example Shopware Frontends | Yes                              |
| Plugins                                            | No, extensions are built as apps |
| Changes to Shopware's core                         | No                               |
| Database, server or container access               | No                               |

Extensions that work on Shopware SaaS are marked **Cloud** in the [Shopware Store](https://store.shopware.com). You may also see Shopware SaaS called "Shopware Cloud"; both names refer to the same product.

## When an app needs a backend

Not every app needs its own server. Themes and [app scripts](../../../guides/plugins/apps/app-scripts/index.md) are part of the app itself and run inside SaaS.

An app needs a backend when it receives webhooks, calls the Admin API with its own credentials, or provides payment methods, tax providers or other backend-driven features. See the [app base guide](../../../guides/plugins/apps/app-base-guide.md) for the full list. The app developer hosts that backend; it doesn't run on the SaaS infrastructure.

## APIs

- The Admin API and Store API are available. Connect external systems through API integrations.
- Rate limiting is in place to protect the platform.
- Split large payloads into several requests, for example with pagination.

## Webhooks

Webhooks are supported. Failed deliveries are retried using Shopware's standard retry logic.
