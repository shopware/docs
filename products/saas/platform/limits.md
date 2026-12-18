---
nav:
  title: 'Limits and scaling'
  position: 30
---

# Limits and scaling

Shopware SaaS sets no limits on your catalog or traffic. The infrastructure scales automatically, and only a few technical limits apply.

## Automatic scaling

Shopware SaaS scales automatically with demand. You don't need to announce campaigns such as Black Friday or TV advertising in advance.

## Technical limits

| Limit                                                 | Value                                             |
| ----------------------------------------------------- | ------------------------------------------------- |
| Products, variants, orders, customers, sales channels | No limit                                          |
| Bandwidth and traffic                                 | No cap                                            |
| Maximum file size                                     | 30 MB                                             |
| PHP memory limit                                      | 512 MB                                            |
| Maximum request execution time                        | 30 seconds                                        |
| API requests                                          | Rate limiting is in place to protect the platform |

For large API requests, split the data into several requests, for example with pagination.

## Background jobs

Shopware runs background jobs such as imports, exports, indexing and scheduled tasks for you. There are no hard limits, but throughput is capped to protect the platform, so very large datasets may take longer to process.

## Fair use

Shopware monitors usage for fair use. No restrictions are enforced today.
