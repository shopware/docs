---
nav:
  title: Shopware SaaS
  position: 10
---

# Shopware SaaS

Shopware SaaS is Shopware run as a fully managed cloud service. Shopware hosts, secures, scales and updates your shop, and you customize it through the [app system](../../concepts/extensions/apps-concept.md) and themes.

## Who Shopware SaaS is for

Shopware SaaS is for merchants who want to sell without running infrastructure. You still shape your shop the way you want: with apps from the Shopware Store, your own private apps, app scripts that run directly inside SaaS, custom themes, webhooks and the Admin and Store APIs.

Need to change Shopware's core? Then [Shopware PaaS Native](../paas/shopware/index.md) or self-hosting is the better fit.

## At a glance

| Topic         | Shopware SaaS                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| Hosting       | AWS, with regions in the EU and the US, chosen when the shop is created                                |
| CDN           | Fastly global network, full page cache, HTTP/2 and HTTP/3, image optimization included                 |
| Availability  | Infrastructure designed for 99% annual availability, redundant across availability zones, 24/7 on-call |
| Backups       | Daily and before every update, plus off-site copies; RPO up to 6 hours                                 |
| Security      | ISO 27001 certified, DDoS protection, encryption at rest and in transit, SSO with 2FA                  |
| Limits        | No limits on products, orders or customers; no traffic cap; maximum file size 30 MB                    |
| Customization | Apps, app scripts, private apps, themes, Store extensions marked **Cloud**                             |
| Updates       | Automatic; new versions and security patches reach SaaS before the self-hosted release                 |
| Pricing       | All technical services included in the plan fee; nothing billed by usage                               |

## In this section

### [Platform](platform/index.md)

- [Hosting and data residency](platform/hosting.md)
- [Delivery, CDN and performance](platform/delivery.md)
- [Limits and scaling](platform/limits.md)
- [Availability, backups and recovery](platform/availability.md)

### [Security](security/index.md)

- [Security and compliance](security/security-and-compliance.md)
- [Shared responsibility](security/shared-responsibility.md)

### [Running your shop](operations/index.md)

- [Domains, TLS and environments](operations/domains-and-environments.md)
- [Email delivery](operations/email.md)
- [Extensibility and APIs](operations/extensibility.md)
- [Updates and releases](operations/updates.md)
- [Logs, monitoring and support](operations/support.md)

### [Data and pricing](commercial/index.md)

- [Data ownership, export and exit](commercial/data-and-exit.md)
- [What's included](commercial/whats-included.md)
