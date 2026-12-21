---
nav:
  title: Context
  position: 30

---

# Context

The `ContextResolver` validates incoming requests, resolves the corresponding shop, and returns a typed context for further processing.

- `fromBrowser()` resolves requests coming from browser-based app modules, such as iframes.
- `fromAPI()` resolves requests coming from Shopware server-to-server calls, such as webhooks or action buttons.
- `fromAdministrationAclToken()` resolves requests coming from an app iframe in the Administration that carry a signed ACL token.

## Usage

```javascript
import { AppServer } from '@shopware-ag/app-server-sdk'

const app = new AppServer(/** ... */);

// Resolve the context from the request like iframe
app.contextResolver.fromBrowser(/** Request */);

// Resolve the context from the request like webhook, action button
app.contextResolver.fromAPI(/** Request */);
```

`fromBrowser()` and `fromAPI()` accept a generic type parameter to define the expected context payload.

```ts
import { BrowserAppModuleRequest } from '@shopware-ag/app-server-sdk/types'

const ctx = await app.contextResolver.fromBrowser<BrowserAppModuleRequest>(/** Request */);

// This is now typed
console.log(ctx.payload['sw-version']);
```

See the [types.ts](https://github.com/shopware/app-sdk-js/blob/main/src/types.ts) for the available built-in types.

If a type is missing, either file an issue on the SDK repository or define your own in your project.

```ts
type MyCustomWebHook = {
  foo: string;
}

const ctx = await app.contextResolver.fromBrowser<MyCustomWebHook>(/** Request */);

ctx.payload.foo; // This is now typed and the IDE will help you
```

## Administration ACL token

An app iframe in the Administration sends a signed ACL token in the `x-shopware-auth` header of its requests. `fromAdministrationAclToken()` loads the shop, verifies the token and returns the shop and the verified claims as `payload`:

```ts
const { shop, payload: claims } = await app.contextResolver.fromAdministrationAclToken(request, 'MyApp');

if (!claims.permissions.includes('product:read')) {
    // respond with 403
}
```

An invalid token throws an `AdministrationAclTokenInvalid`. A missing header or an unknown shop throws a plain `Error`.
For the claims, the checks and the verification of a raw token, see [Administration ACL Token for App Backends](../../administration/administration-acl-token.md).

Next, we will look into [Signing Responses](./04-signing).
