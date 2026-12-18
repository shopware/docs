---
nav:
  title: 'Delivery, CDN and performance'
  position: 20
---

# Delivery, CDN and performance

Every Shopware SaaS shop is delivered through Fastly's global CDN, with full page caching, HTTP/2 and HTTP/3, and image optimization included at no extra cost.

## How a request is served

Cached pages are answered directly at the Fastly edge, close to the shopper. Everything else, such as cart and checkout, is forwarded to your shop's region.

![How a request to a Shopware SaaS shop is served: security checks and page cache at the Fastly edge, uncached requests forwarded to your shop's region](../../../assets/saas-request-flow.svg)

## Content delivery network

- Fastly's full global network serves your storefront, with no regional restriction on delivery.
- Static assets, media and full storefront pages are cached at the edge.
- HTTP/2 and HTTP/3 are enabled.
- TLS 1.2 or newer is enforced on all connections.

## Image optimization

Images are optimized at the CDN edge. This is included in every SaaS plan at no extra cost.

## Cache invalidation

When products, prices or stock change, the affected cache entries are queued and cleared automatically. Some actions are flushed immediately. If you need all pending changes to appear right away, flush the queue from the Administration or ask support.

## Using your own CDN

Placing your own CDN, for example Cloudflare, in front of a SaaS shop is not supported and may break the shop. Fastly is the only CDN in front of Shopware SaaS.
