---
nav:
  title: 'Email delivery'
  position: 20
---

# Email delivery

Shopware SaaS includes a preconfigured mail service for transactional emails such as order confirmations and password resets, sent through AWS SES.

## Sending from your own domain

Add your sending domain in the Administration under **Domains**. To sign your emails, add the DKIM record shown there to your DNS (required). Adding SPF and DMARC records is recommended for better deliverability.

## Own SMTP server

Using your own SMTP server or email provider is not supported; all transactional email goes through Shopware's mail service.

## Delivery logs and bounces

Delivery logs, bounces and complaints are not visible to merchants.
