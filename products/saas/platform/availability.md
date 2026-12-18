---
nav:
  title: 'Availability, backups and recovery'
  position: 40
---

# Availability, backups and recovery

The Shopware SaaS infrastructure is designed for 99% annual availability, runs redundantly across availability zones, and is watched by a 24/7 on-call team. Your shop's data is backed up daily, before every update, and off-site.

## Availability

- The infrastructure is designed for 99% annual availability, the same for all plans. Planned maintenance of up to 8 hours a month is excluded ([GTC](https://www.shopware.com/en/gtc/), clause 34.3).
- All systems run redundantly across several availability zones; one zone can fail without impact on your shop.
- A 24/7 on-call team responds to platform incidents.

## Status page and incidents

Measured uptime, incidents and planned maintenance are published at [status.shopware.com](https://status.shopware.com). During an incident, updates are posted there as the situation develops.

## Updates and downtime

Most updates switch your shop to the new version without downtime. Updates that include database migrations or storefront changes cause a short downtime per shop while a backup is taken. Such maintenance is announced in advance on the status page.

## Backups

- Every shop database is backed up daily and before every update or database migration.
- Off-site backups are stored with a second provider.
- File storage is versioned, keeping changes for 30 days.
- Backups are encrypted and kept for the contract term and up to 60 days after it ends.
- Search indexes and caches are not backed up; they are rebuilt from the database.

## Recovery objectives

| Objective                                             | Target         |
| ----------------------------------------------------- | -------------- |
| Recovery point objective (RPO)                        | Up to 6 hours  |
| Recovery time objective (RTO), single shop            | Up to 24 hours |
| Recovery time objective (RTO), platform-wide incident | Up to 6 hours  |

## Restoring your shop

If you lose data, for example after an accidental bulk delete, Shopware can restore your shop from a backup. Restores are free and requested through support; there is no self-service restore.

::: warning
Restores replace the whole database. Single products or orders can't be restored on their own, and anything that changed between the backup and the restore is lost. Treat a restore as a last resort.
:::

## Disaster recovery

Database snapshots, files, secrets and container images are replicated to a standby in another region. Shopware maintains a documented disaster recovery plan and runs recovery drills regularly.
