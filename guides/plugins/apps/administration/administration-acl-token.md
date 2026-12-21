---
nav:
  title: Administration ACL Token
  position: 40

---

# Administration ACL Token for App Backends

## Overview

An iframe module of your app in the Administration usually talks to your own app backend, which has to know which Administration user is calling and what this user may do.
Asking the shop is not always possible, because many app backends cannot reach it, for example when the shop runs in a private network.
Instead, the iframe requests a short-lived, signed JSON Web Token (JWT) from the Administration and sends it to the backend, which verifies it locally and reads the permissions of the user from it.
Use it for every backend action that depends on what the current user is allowed to do.

::: warning
Checks in the iframe, such as `context.can()` or `context.getUserInformation()`, are fine to decide what to render.
They run in the browser, where anyone can change them, so they are not enough to authorize an action in your backend.
Base that decision on the verified token.
:::

::: info
This feature has been introduced with Shopware version 6.7.18.0 and is not available in earlier versions.
Your iframe also needs a release of the [Meteor Admin SDK](meteor-admin-sdk.md) that provides `context.getAclToken()`, and your backend a release of the app SDK that provides the verification helpers.
:::

## Prerequisites

Your app needs an [iframe module](add-custom-modules.md) and a backend that completed the [registration](../lifecycle/app-registration-setup.md).
The token is signed with the `shop-secret` your backend provided in the registration response, so the backend can verify it without calling the shop.
The `app-secret` from the Shopware Account plays no role here.

The Administration finds your app by the origin of the iframe, so your manifest needs a [`<base-app-url>`](starter-admin-extension.md#add-the-entry-point-link-to-your-manifest) in the `<admin>` section, and the iframe has to be served from the origin of that URL. Give each app its own origin.

## The Flow

```mermaid
sequenceDiagram
    participant Iframe as App iframe
    participant Administration
    participant Shopware Backend
    participant App Backend
    Iframe->>Administration: context.getAclToken()
    Administration->>Shopware Backend: POST /api/app-system/MyApp/acl-token
    Shopware Backend->>Administration: Responds with signed JWT
    Administration->>Iframe: Resolves with token and expiresAt
    Iframe->>App Backend: Request containing the JWT in the x-shopware-auth header
    Note over App Backend: Verifies the JWT locally and checks the permission
    App Backend->>Iframe: Responds
```

The Administration picks the app by comparing the origin of the iframe with the origin of the `base-app-url` of the installed apps. You cannot pass an app name.
If two installed apps share an origin, for example at different paths of one domain, the Administration takes the first match and can issue the token of the other app. Your backend then rejects it.

## Get the token in the iframe

Request the token with the [Meteor Admin SDK](https://developer.shopware.com/resources/admin-extension-sdk/api-reference/context.html) and send it to your backend in the `x-shopware-auth` header.
Send only the token as the header value, without a `Bearer` prefix.

```ts
import { context } from '@shopware-ag/meteor-admin-sdk';

const { token, expiresAt } = await context.getAclToken();

const response = await fetch('https://my-app-backend.example.com/admin/products', {
    headers: { 'x-shopware-auth': token },
});
```

`expiresAt` is an ISO 8601 date-time, for example `2026-12-02T12:05:00+00:00`.

`getAclToken()` rejects when the Administration cannot issue a token. This happens when:

- the current user is not allowed to use your app. The user needs to be an admin or have the `app.all` or `app.<appName>` privilege.
- the extension is a plugin. Only apps can request the token.
- no installed app has the origin of the iframe as the origin of its `base-app-url`.

### Reuse the token

The SDK keeps the last token in memory and returns it on the next calls while more than one minute of its lifetime is left.
You can therefore call `getAclToken()` before every request.
Calls that happen at the same time share one request, and a page reload starts with a new token.

### Force a new token

If your backend rejects a token that should still be valid, for example because the permissions of the user changed a moment ago, ask for a new token and retry once:

```ts
import { context } from '@shopware-ag/meteor-admin-sdk';

const request = async (forceRefresh = false) => {
    const { token } = await context.getAclToken({ forceRefresh });

    return fetch('https://my-app-backend.example.com/admin/products', {
        headers: { 'x-shopware-auth': token },
    });
};

let response = await request();

if (response.status === 401 || response.status === 403) {
    response = await request(true);
}
```

## The Token

The token is a JWT signed with `HS256`. The secret is the `shop-secret` from the app registration. It contains the following claims:

- `iss`: the ID of the shop
- `aud`: `app:<appName>`, for example `app:MyApp`
- `sub`: the ID of the Administration user
- `iat`, `nbf`, `exp`: issued at, not before and expiry, as Unix timestamps in seconds
- `jti`: a unique ID of the token
- `shopId`: the ID of the shop, the same value as `iss`
- `shopUrl`: the URL of the shop
- `appName`: the technical name of the app
- `appVersion`: the installed version of the app
- `integrationId`: the ID of the integration of the app
- `permissions`: the privileges the user has through your app, see below

```json
{
    "iss": "shop-id",
    "aud": "app:MyApp",
    "sub": "administration-user-id",
    "iat": 1781510400,
    "nbf": 1781510400,
    "exp": 1781510700,
    "jti": "7e0b4c2a1f3d4a5b8c6d9e0f1a2b3c4d",
    "shopId": "shop-id",
    "shopUrl": "https://shop.example",
    "appName": "MyApp",
    "appVersion": "1.2.3",
    "integrationId": "app-integration-id",
    "permissions": ["order:read", "sales_channel:read"]
}
```

### Permissions

`permissions` is always present and can be empty. It lists the [privileges of your app](../lifecycle/app-registration-setup.md#permissions) that the current user has as well:

- For an admin user, it contains all privileges of your app.
- For any other user, it contains the privileges of your app that the roles of the user also grant. Privileges every Administration user has, such as `language:read`, count as granted.
- Your app never gets a privilege it has not been granted, whatever the user is allowed to do.

The entries are the raw privilege names, for example `product:read`, `order:update` or `api_send_email`. They are not the aliases of the Administration roles, such as `product.viewer`.

### Lifetime and snapshot

The token is valid for five minutes.
It is a snapshot of the permissions at the moment it was issued. It is not a login and not a session credential, so do not use it to sign a user in or to keep a user signed in.

## Verify the token in the app backend

Verify the token on every request before you trust anything in it, then check that `permissions` contains the privilege the action needs.

<Tabs>

<Tab title="App PHP SDK">

`resolveAclToken()` reads the `x-shopware-auth` header, loads the shop from the token and verifies the token. During a secret rotation it also accepts the previous secret for a short time.

```php
use Shopware\App\SDK\Exception\ShopNotFoundException;
use Shopware\App\SDK\Exception\SignatureInvalidException;
use Shopware\App\SDK\Exception\SignatureNotFoundException;

try {
    $action = $shopResolver->resolveAclToken($serverRequest, 'MyApp');
} catch (SignatureNotFoundException|SignatureInvalidException|ShopNotFoundException) {
    // respond with 401
}

if (!$action->aclToken->hasPermission('product:read')) {
    // respond with 403
}

$userId = $action->aclToken->userId;
```

`$action->shop` is the shop of the token. `$action->aclToken` exposes `shopId`, `shopUrl`, `appName`, `appVersion`, `userId`, `integrationId`, `permissions`, `expiresAt` and `hasPermission()`.

To verify a raw token, for example one that you received in the request body, use the `AclTokenVerifier`. It only checks against the secret you pass and throws exceptions of the JWT library for an invalid token.

```php
use Shopware\App\SDK\Authentication\AclTokenVerifier;

$shop = $shopRepository->getShopFromId(AclTokenVerifier::getUnverifiedShopId($token));

if ($shop === null) {
    // respond with 401
}

$aclToken = (new AclTokenVerifier())->verify($token, $shop->getShopSecret(), $shop->getShopId(), 'MyApp');
```

`getUnverifiedShopId()` only reads the `iss` claim to find the shop. It verifies nothing.

</Tab>

<Tab title="App JS SDK">

`fromAdministrationAclToken()` reads the `x-shopware-auth` header, loads the shop from the token and verifies the token. Shortly after a secret rotation it also accepts the previous secret.

```ts
import { AdministrationAclTokenInvalid } from '@shopware-ag/app-server-sdk';

try {
    const { shop, payload: claims } = await app.contextResolver.fromAdministrationAclToken(request, 'MyApp');

    if (!claims.permissions.includes('product:read')) {
        return new Response('Forbidden', { status: 403 });
    }
} catch (error) {
    if (error instanceof AdministrationAclTokenInvalid) {
        return new Response('Unauthorized', { status: 401 });
    }

    throw error;
}
```

A missing header or an unknown shop throws a plain `Error`. Answer these cases with 401 as well.

To verify a raw token, for example one that you received in the request body, use `verifyAdministrationAclToken`. It only checks against the secret you pass and throws `AdministrationAclTokenInvalid` if the token is not valid. The `shopSecret` is the secret of the shop, not the `appSecret` of your app configuration.

```ts
import {
    getUnverifiedAdministrationAclTokenShopId,
    verifyAdministrationAclToken,
} from '@shopware-ag/app-server-sdk';

const shop = await app.repository.getShopById(
    getUnverifiedAdministrationAclTokenShopId(token),
);

if (shop === null) {
    return new Response('Unauthorized', { status: 401 });
}

const claims = await verifyAdministrationAclToken(token, {
    shopSecret: shop.getShopSecret(),
    shopId: shop.getShopId(),
    appName: 'MyApp',
});
```

`getUnverifiedAdministrationAclTokenShopId()` only reads the `iss` claim to find the shop. It verifies nothing.

</Tab>

<Tab title="Custom">

Without an SDK, check the following in this order and reject the request with 401 as soon as one check fails:

1. Read the token from the `x-shopware-auth` header.
2. Read the `iss` claim without trusting it and load the shop with this ID and its `shop-secret`. Reject the token if the shop is unknown.
3. Verify the signature with the `shop-secret` as `HMAC-SHA256` secret. Accept only tokens whose `alg` header is `HS256`.
4. Check that `iss` and `shopId` are the ID of this shop.
5. Check that `aud` is `app:<appName>` with the technical name of your app.
6. Check the time claims. `iat` and `nbf` must not be in the future and `exp` must be in the future.
7. Check that `appName` is the technical name of your app.
8. Check that `sub` is not empty and that `permissions` is a list of strings.

Then check that `permissions` contains the privilege the action needs. If it does not, respond with 403.

Shortly after a [secret rotation](../lifecycle/app-registration-setup.md#secret-rotation-and-shop-url-changes), tokens signed with the previous secret can still arrive. Accept the previous secret for the same short period as for other requests of the shop.

</Tab>

</Tabs>

## Things to know

### Keep the clocks in sync

Both SDKs check `iat`, `nbf` and `exp` strictly, without any tolerance. Check them the same way when you verify by hand.
The clock of your backend has to be in sync with the clock of the shop, for example through automatic time synchronization on the server.
A backend clock that runs behind the shop rejects a fresh token as issued in the future.

### Permission changes apply after the token expires

There is no revocation. A token stays valid until it expires, so a permission change or a deactivated user takes effect at most five minutes later.
When a user gains a permission, the iframe can get it sooner by [forcing a new token](#force-a-new-token).

### Mind the header size

A request header fits roughly 250 permissions. If the token of a user carries more than that and requests fail because of the header size, send the token in the request body instead.
The SDK helpers that take a request read the header only, so verify a token from the body with the raw verification.

### Keep the token out of the iframe URL

Do not add the token to the URL of the iframe or to the query string of any request.
URLs end up in access logs, in the browser history and in referrer headers, and they have a length limit.
Request the token after the iframe has loaded and send it in a header or in the body.

### Allow the header with CORS

If the iframe is served from another origin than your app backend, the browser sends a CORS preflight request. Your backend has to allow the `x-shopware-auth` header, for example with `Access-Control-Allow-Headers: x-shopware-auth`.

### Request the token from the app backend

A backend can request the same token itself from the Admin API route `POST /api/app-system/{appName}/acl-token` with the integration of the app.
The request has to carry the ID of the Administration user in the `sw-app-user-id` header. The response contains `token` and `expiresAt`.

The route rejects requests with 403 when the integration has no user, when it belongs to another app, or when the user is not allowed to use the app.
The token represents the user from the header and is verified like a token from the iframe.

## See also

- [Client-Side App Backend Communication](../lifecycle/clientside-to-app-backend.md) for the counterpart in the Storefront
- [Context](../app-sdks/php/03-context.md) of the App PHP SDK
- [Context](../app-sdks/javascript/03-context.md) of the JavaScript App Server SDK
