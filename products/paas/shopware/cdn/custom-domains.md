---
nav:
  title: Custom Domains
  position: 44
---

# Custom Domains

## Prerequisites

Before adding a custom domain to your Shopware PaaS Native environment, ensure you have:

- Shopware PaaS CLI installed and configured (`sw-paas`)
- Your organization ID (retrieve it using `sw-paas org list`)
- A registered domain with access to DNS management
- Permissions to deploy your application

## Overview

Custom domains allow you to serve your Shopware shop through your own branded domain while leveraging Fastly's CDN for optimal performance. The platform actively validates your DNS configuration during domain creation to ensure proper routing and security.

**Important:** DNS records must be configured and fully propagated **before** creating the domain in the PaaS platform. The domain creation process validates all DNS records in real-time and will fail if they are not correctly configured.

## Quick Reference: DNS Records

| Record Type | For Apex Domains | For Non-Apex Domains | Target                 | Count | Purpose                                |
| ----------- | :--------------: | :------------------: | ---------------------- | :---: | -------------------------------------- |
| `CNAME`     |        No        |       **Yes**        | `cdn.shopware.shop`    |   1   | Routes subdomain traffic to Fastly CDN |
| `A`         |     **Yes**      |          No          | Fastly IPv4 addresses  |   4   | Routes apex domain traffic (IPv4)      |
| `AAAA`      |     **Yes**      |          No          | Fastly IPv6 addresses  |   4   | Routes apex domain traffic (IPv6)      |
| `TXT`       |     **Yes**      |       **Yes**        | Domain ownership proof |   1   | Validates domain ownership             |

The `TXT` challenge record is required for all root domains.

## Step 1: Configure DNS Records

Configure DNS records at your domain registrar or DNS provider. The required records differ based on whether you're using an apex domain or a subdomain.

### For Non-Apex Record

If your custom domain is not an APEX record (e.g., `shop.example.com`, `www.example.com`), create a `CNAME` record in your DNS zone:

```dns
CNAME: cdn.shopware.shop
```

**Example:**

```dns
shop.example.com.  IN  CNAME  cdn.shopware.shop.
```

### For Apex Record

If your custom domain is an Apex record (e.g., `example.com`), you need to configure multiple record types in your DNS zone:

**1. IPv4 routing** - Create all `A` records:

```dns
151.101.3.52
151.101.67.52
151.101.131.52
151.101.195.52
```

**2. IPv6 routing** - Create all `AAAA` records:

```dns
2a04:4e42::820
2a04:4e42:200::820
2a04:4e42:400::820
2a04:4e42:600::820
```

## Step 2: Domain ownership

To prove that you own the domain, add the following `TXT` record to your DNS zone:

```dns
_shopware-challenge.<domain> IN TXT "shopware-challenge=<organization id>"
```

Replace `<domain>` with your domain and `<organization ID>` with your organization ID from `sw-paas org list`.

Example with the following setup:

- your custom domain is `shop.example.com`
- your zone is `example.com`
- your organization ID is `abc123`

Create the following record in the DNS zone `example.com`:

```dns
_shopware-challenge.example.com.  IN  TXT  "shopware-challenge=abc123"
```

::: info
The challenge record needs to stay as long as the custom domain is configured in our PaaS.
:::

::: info
**DNS Propagation Time:** DNS changes typically propagate within 15-30 minutes but can take up to 48 hours depending on TTL settings and DNS provider. We strongly recommend waiting for full propagation before proceeding to Step 4.
Use Step 3 to validate all records are correct and propagated.
:::

## Step 3: Verify DNS Propagation

Before creating the domain in the PaaS platform, verify that your DNS records have propagated correctly using the `dig` command or online DNS lookup tools.

**For non-apex domains (CNAME):**

```bash
dig shop.example.com CNAME
```

**For apex domains:**

```bash
# Verify A records
dig example.com A

# Verify AAAA records
dig example.com AAAA
```

**For the ownership challenge record:**

```bash
# Verify TXT record
dig _shopware-challenge.example.com TXT
```

Ensure the responses match the values you configured in Step 1 and 2.

## Step 4: Create a Domain in PaaS

Once DNS records are configured and propagated, create the domain using the CLI:

```bash
sw-paas domain create
```

You can attach multiple domains to a single shop by running this command for each domain.

::: warning
**Active DNS Validation:** The platform performs real-time validation of your DNS configuration during domain creation. The following checks must pass:

- **For apex domains:** A records point to correct Fastly IPv4 addresses, AAAA records point to correct Fastly IPv6 addresses, and TXT record matches your organization ID
- **For non-apex domains:** CNAME record points to `cdn.shopware.shop`
- **DNS propagation:** Records must be resolvable through public DNS

If validation fails, verify your DNS configuration and wait for propagation before retrying.
:::

## Step 5: Deploy Application

After successful domain creation, trigger an application deployment to activate the domain:

```bash
sw-paas application deploy create
```

Alternatively, you can use:

```bash
sw-paas application update
```

You may use the same commit to trigger a deployment.

## Step 6: Configure in Shopware

After deployment completes:

1. Log in to your Shopware administration panel
2. Navigate to domain/storefront configuration
3. Associate the custom domain with your desired storefront

The domain should now serve traffic through the Fastly CDN.

## CDN Domains

When you run `sw-paas domain create`, the CLI asks which type of domain you are adding:

```text
   Please select a Domain type

 > 1. Storefront - serves the shop, multiple per application
   2. CDN - serves the CDN hostname, only one per application
```

A **CDN** domain serves your shop's assets, and an application can have only one. The DNS setup in Steps 1 to 3 is the same, but what happens after creation is not: Steps 5 and 6 do not apply, and two additional steps do.

### Wait for the domain to become active

Adding or changing a CDN domain takes **10 to 15 minutes**. The workflow includes a deployment of its own, so the domain is not ready when the command returns.

Check the progress:

```bash
sw-paas domain list
```

Two columns matter:

- **Domain Status** — `SUCCEEDED` once DNS validation has passed
- **Status** — `PENDING` while the deployment runs, `RUNNING` once the domain is live

```text
╭──────────────┬──────────────────────────────┬──────┬───────────────┬─────────╮
│      ID      │            Domain            │ Type │ Domain Status │ Status  │
├──────────────┼──────────────────────────────┼──────┼───────────────┼─────────┤
│ 6f89859e-... │ cdn.my-shop.example.com      │ CDN  │ SUCCEEDED     │ PENDING │
╰──────────────┴──────────────────────────────┴──────┴───────────────┴─────────╯
```

Wait until **Status** shows `RUNNING` before continuing.

### Recompile the theme

::: warning
**Once the domain reaches `RUNNING`, your storefront will most likely lose its styling.** The shop renders as unstyled HTML until you recompile the theme. There is currently no way to avoid this gap, so plan the change outside peak hours.

Theme assets are compiled against the asset URL that was in place when they were built. As soon as the new CDN domain starts serving, the compiled theme still points at the old location.
:::

Open an exec session against your application:

```bash
sw-paas exec --new
```

You are now inside the container. Recompile the theme there:

```bash
bin/console theme:compile
```

One exec session is enough. The compiled assets are shared across all replicas.

The storefront renders correctly again once the command has finished.

## Troubleshooting

### DNS Validation Fails During Domain Creation

**Symptoms:**

- Error message during `sw-paas domain create`
- Domain creation rejected or fails validation

**Solutions:**

1. **Verify DNS record configuration**
   - Double-check that all required records are configured correctly
   - For apex domains: Ensure all 4 A records, all 4 AAAA records, and the TXT record are present
   - For non-apex domains: Ensure CNAME points to `cdn.shopware.shop`

2. **Check DNS propagation**
   - Use `dig` commands (see Step 3) to verify records are resolvable
   - Try querying from different DNS servers: `dig @8.8.8.8 example.com A`
   - Use online tools like [whatsmydns.net](https://www.whatsmydns.net) to check global propagation

3. **Wait for propagation**
   - If records appear correct in your DNS provider but aren't resolving, wait longer for propagation
   - DNS changes can take up to 48 hours in some cases

4. **Verify organization ID**
   - Run `sw-paas org list` to confirm your organization ID
   - Ensure the TXT record value exactly matches: `shopware-challenge=<your-org-id>`

5. **Check for typos**
   - Verify the domain name is spelled correctly
   - Ensure no extra spaces or characters in DNS records

### Domain Created But Not Serving Traffic

**Symptoms:**

- Domain creation succeeded, but the site is not accessible
- SSL/TLS certificate errors
- Connection timeouts

**Solutions:**

1. **Verify deployment completed**
   - Check that Step 4 deployment finished successfully
   - Run `sw-paas application deploy get` to check application status

2. **Check Shopware configuration**
   - Ensure domain is associated with a storefront in Shopware admin (Step 5)
   - Verify sales channel configuration

3. **Clear caches**
   - Clear browser cache and cookies
   - Try accessing the domain in incognito/private browsing mode
   - Clear Shopware caches if necessary

4. **DNS propagation delay**
   - Even after domain creation, DNS changes may still be propagating globally
   - Wait additional time and retest

### Getting Help

If issues persist after trying the above solutions, contact Shopware support with the following information:

- Domain name you're trying to configure
- Your organization ID
- Complete error messages (exact text)
- DNS query results (output from `dig` commands)
- Timeline of actions taken and when errors occurred
- Screenshots of DNS configuration from your provider

This information will help the support to diagnose and resolve the issue quickly.
