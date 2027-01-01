---
nav:
  title: Request Headers
  position: 40

---

# Request Headers

These headers let you control how the Shopware API handles language, versioning, inheritance, context, permissions, and other request-specific behavior.

## sw-language-id

By default, the API returns entities in the system language. This can be changed by specifying a language ID using the `sw-language-id` header.

```bash
POST /api/search/product
--header 'sw-language-id: be01bd336c204f20ab86eab45bbdbe45'
```

::: info
Shopware only populates a translatable field if there is an explicit translation for that field. The nested `translated` object always contains values, with language inheritance applied when necessary.

**Example:** You instruct Shopware to fetch the French translation of a product using the `sw-language-id` header, but there's no French translation for the product's name. The resulting field `product.name` will be `null`. When building storefronts or other display-only clients, always use `product.translated.[value]` so you get a resolved translation or fallback. Prefer the plain field only in Admin/CRUD flows where you need the language-specific stored value. See [Plain vs translated entity fields](../../../concepts/framework/translations/plain-vs-translated-fields.md).
:::

## sw-version-id

Shopware 6 allows developers to create multiple versions of an entity. This has been used, for example, for orders. This allows relations, like documents, to pin a specific state of the entity they relate to. However, the API initially returns only the data for the most recent record. To tell the API which version to return, the header `sw-version-id` must be included with the request.

```bash
POST /api/search/order
--header 'sw-version-id: 0fa91ce3e96a4bc2be4bd9ce752c3425'
```

## sw-inheritance

Shopware 6 allows developers to define inheritance \(parent-child\) relationships between entities of the same type.
This has been used, for example, for products and their variants.
Specific fields of a variant can therefore inherit the data from the parent product or define \(i.e., override\) them themselves.
However, the API initially only returns data for its own record, without considering parent-child inheritance.
To tell the API that the inheritance should be considered, the header `sw-inheritance` must be sent along with the request.

```bash
POST /api/search/product
--header 'sw-inheritance: 1'
```

## sw-skip-trigger-flow

Flows are an essential part of Shopware and are triggered by events such as customer creation.
When migrating from another ecommerce platform to shopware, you might import hundreds of thousands of customers via the [Sync API](https://shopware.stoplight.io/docs/admin-api/faf8f8e4e13a0-bulk-payloads).
In that case, you don't want to trigger the `send email on customer creation` flow.
To avoid this behavior, you can pass the `sw-skip-trigger-flow` header.

```bash
POST /api/_action/sync
--header 'sw-skip-trigger-flow: 1'
```

## sw-expect-packages

Use `sw-expect-packages` on authenticated Admin API requests to require active plugins or installed Composer packages in compatible versions.
Provide comma-separated `package:constraint` pairs using Composer version constraints:

```bash
POST /api/_action/sync
--header 'sw-expect-packages: acme/erp-connector:^3.2,shopware/core:~6.7.0'
```

Shopware checks active plugin metadata first and then Composer's installed packages.
It rejects the request with HTTP status `417 Expectation Failed` if a package is unavailable or its version does not satisfy the constraint.
This allows integrations to stop before processing data against an incompatible shop.

## sw-access-token

Any request to the Store API requires authentication with a `sw-access-token`.
Refer to [Authentication & Authorization](https://shopware.stoplight.io/docs/store-api/8e1d78252fa6f-authentication-and-authorisation) section of Store API for more details on this.

## sw-context-token

The `sw-context-token` is used to recognize your customers in the context of the Store API.
Refer to [Authentication & Authorization](https://shopware.stoplight.io/docs/store-api/8e1d78252fa6f-authentication-and-authorisation) section of Store API for more details on this.

## sw-test-session

::: info
This header is available since Shopware version 6.7.19.0
:::

With the `sw-test-session` header, a headless frontend places test orders through the Store API.
Send it with every request of the checkout: an order placed without it is a real order.

Get a token for the sales channel from the Admin API first, which needs the `order:create:test` privilege:

```bash
POST /api/_action/test-session/{salesChannelId}
```

Then send the `token` from the response in the header:

```bash
POST /store-api/checkout/order
--header 'sw-test-session: <token>'
```

A token is valid for 15 minutes by default, `expiresAt` in the response names the exact time.
With an invalid or expired token, a request fails with `401` and `CHECKOUT__TEST_SESSION_TOKEN_INVALID`, so fetch a new token before the old one expires.

Requests from a Storefront page don't need the header: with `sw-context-source: session` instead of a `sw-context-token`, they use the Storefront's test session.

In a test session, real quotes and approvals of the B2B components can't be ordered: the request fails with `400` and `QUOTE_MANAGEMENT__LIVE_QUOTE_IN_TEST_SESSION` or `ORDER_APPROVAL__LIVE_PENDING_ORDER_IN_TEST_SESSION`.

## sw-currency-id

When calling the API, a client can include the `sw-currency-id` header to indicate the currency in which it wants to receive prices.
For example, if the header is set to "USD," the API might respond with prices converted to U.S. dollars.
This header is associated with the currency settings in the admin panel.
It allows clients to switch between currencies based on their preferences dynamically.

```bash
POST /api/search/order
--header 'sw-currency-id: 1987f5c352434028802556e065cd5b1e'
```

## sw-include-seo-urls

This header indicates whether SEO-friendly URLs for products or categories should be included in the API response.
If an API request is made and the `sw-include-seo-urls` header is set, the API response will include all the configured SEO URLs for the specified product.
This can provide the client with additional information about the various SEO-friendly paths associated with the product, enabling better SEO management or customization.

```bash
POST /api/search/product
--header 'sw-include-seo-urls: 1'
```

## sw-app-integration-id

The `sw-app-integration-id` enables seamless connection and data exchange between different software components.
This header is required for correct permission checks performed by the backend when fetching or manipulating data.
It overrides the default behavior and uses the privileges provided by the app.
This is used in the Meteor Admin SDK for the [Repository Data Handling](https://developer.shopware.com/resources/admin-extension-sdk/api-reference/data/repository.html).
But the developer itself doesn’t need to worry about it, since it is handled automatically by the admin.

## sw-app-user-id

The `sw-app-user-id` header allows apps to execute API requests in the context of a specific user.
When this header is included, the system calculates the effective permissions by intersecting the user's permissions with the app's permissions, ensuring that the request runs with the most restrictive permissions from both sources.

This header is particularly useful when an app needs to perform actions on behalf of a user while maintaining proper permission boundaries.

To use the `sw-app-user-id` header, the specified user must either be an admin user, have explicit permission for the specific app, or have the `app.all` permission.
