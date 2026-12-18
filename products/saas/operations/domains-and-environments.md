---
nav:
  title: 'Domains, TLS and environments'
  position: 10
---

# Domains, TLS and environments

You connect your own domains yourself in the Administration; Shopware issues and renews all TLS certificates automatically.

## Custom domains

- Add a domain with the custom domain wizard in the Administration (**Settings > System**) and verify ownership with a DNS TXT record.
- You can add a domain only for sending email, without routing storefront traffic to SaaS, for example when using a headless frontend.
- Redirects between domains, such as `www` to the apex domain or an old domain to a new one, are set up by Shopware support as temporary (307) or permanent (308) redirects.
- Changing your shop's primary store domain requires help from support.

## TLS certificates

Shopware issues and renews TLS certificates automatically for all domains, including your custom domains. Uploading your own certificates is not supported.

## Staging shops

A staging shop is a separate SaaS shop, booked like any other, with no connection to your production shop. Configuration isn't synced between them automatically. To keep a staging shop private, use Shopware's maintenance mode, which supports IP filters and password protection.

## Developer sandboxes

App developers and agencies can use developer sandboxes, which receive new SaaS versions first.
