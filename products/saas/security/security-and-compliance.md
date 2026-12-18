---
nav:
  title: 'Security and compliance'
  position: 10
---

# Security and compliance

Shopware is ISO 27001 certified, encrypts data at rest and in transit, protects every shop with DDoS protection and default geo-blocking, and secures admin access through the Shopware Account with 2FA.

## Certifications

- Shopware is ISO 27001 certified, including Shopware SaaS. The certificate is available on request.
- External security firms run regular penetration tests; results of the latest test are available on request.

## Encryption

- **At rest:** all databases, file storage and backups are encrypted, with keys managed in AWS KMS.
- **In transit:** storefront and APIs are reachable over HTTPS only; TLS 1.2 or newer is enforced and outdated ciphers are disabled.

## Network protection

- DDoS protection and rate limiting through Fastly.
- Your shop only accepts traffic routed through the CDN.
- There is no web application firewall (WAF) with customer-defined rules.

### Geo-blocking

By default, a shop can only be reached by visitors from Europe (the whole continent, including non-EU countries such as the UK, Switzerland and Norway) and North America. To sell to other continents or countries, contact Shopware support to have them allowed for your shop.

## Admin login

- Admins sign in to the Administration with their Shopware Account (single sign-on); there is no separate shop password.
- Two-factor authentication is available through the Shopware Account.
- Changes to users, roles, access keys or your own profile require you to sign in again.
- External systems such as ERPs connect through API integrations; password login over the API is disabled.
- An IP allowlist is available only for Shopware's maintenance mode, not for the Administration in general.

## Payment card data

Card data never passes through Shopware SaaS. Payments are handled by payment providers such as Shopware Payments, PayPal or Mollie.

## Security patches

Security patches are applied automatically and reach SaaS before they are released publicly for self-hosted Shopware.

## Access by Shopware staff

Only Shopware's infrastructure engineering team has system-level access, used to fix errors, on a least-privilege basis and over encrypted connections. All infrastructure activity is logged. Support can access your Administration only through a support link you create.

## Reporting a vulnerability

Report security issues through [GitHub security advisories](https://github.com/shopware/shopware/security/advisories/new). Shopware also runs a bug bounty program.
