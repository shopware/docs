---
nav:
  title: 'Hosting and data residency'
  position: 10
---

# Hosting and data residency

Shopware SaaS runs on Amazon Web Services in two regions. You choose the region when you create your shop, and your shop's database, files, cache and search index stay in that region.

## Regions

Shopware SaaS is available in two regions, **EU** and **US**.

Each region runs in its own isolated environment, so a failure in one region does not affect the other. Within a region, all systems are redundant across several availability zones.

## Where your data is stored

- Your shop's database, files, cache and search index are stored in your shop's region.
- Public media such as images and videos is delivered worldwide through the Fastly CDN.
- Backups are also stored off-site with a second provider, so they survive an outage of the primary infrastructure.

## Data processing agreement

Shopware processes personal data on your behalf under a data processing agreement as required by Art. 28 GDPR. Read the [data processing agreement](https://www.shopware.com/en/privacy/dpa) on the Shopware website.
