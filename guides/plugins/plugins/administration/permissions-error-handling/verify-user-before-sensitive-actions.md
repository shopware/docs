---
nav:
  title: Verifying the User Before Sensitive Actions
  position: 140

---

# Verifying the user before sensitive actions

::: info
The `userVerificationService` is available from Shopware 6.7.18.0.
:::

## Overview

Some actions in the Administration should only run after the current user has proven their identity again, for example changing users, roles, or access keys. The Admin API rejects these writes unless the request carries a verified token.

The `userVerificationService` asks the user for that proof and hands you an API context with the verified token. It works for both kinds of sessions:

| Session                                   | What the user does                                                    |
| ----------------------------------------- | --------------------------------------------------------------------- |
| Logged in with a password                 | Confirms the password in the verify user modal.                       |
| Logged in through single sign-on (SSO)    | Signs in again at the identity provider in a separate browser window. |

Your code does not need to know which kind of session it is.

## Prerequisites

All you need for this guide is a running Shopware 6 instance and full access to both the files and a running plugin. You should also know how to [inject a service](../services-utilities/injecting-services.md) and how to [save data through a repository](../data-handling-processing/using-data-handling.md).

## Verify the user and run the action

Inject the service and call `verify()` when the user triggers the action. The returned promise resolves with an API context. Pass that context to the request that needs the verified token:

```javascript
const { Component } = Shopware;

Component.register('swag-basic-example', {
    inject: [
        'repositoryFactory',
        'userVerificationService',
    ],

    computed: {
        userRepository() {
            return this.repositoryFactory.create('user');
        },
    },

    methods: {
        onSave() {
            return this.userVerificationService
                .verify()
                .then((context) => this.userRepository.save(this.user, context))
                .catch((error) => {
                    if (error.isCancelled) {
                        // The user closed the modal. Nothing was saved.
                        return;
                    }

                    throw error;
                });
        },
    },
});
```

`verify()` opens the verify user modal on top of the current page. You do not render the modal in your own template, and the page keeps its state while the user verifies.

If `verify()` is called while a verification is already open, the second call joins the first one and both receive the same result.

## Handle a cancelled verification

The promise rejects with a `UserVerificationError` when the user closes the modal. Its `isCancelled` property is `true` in that case, and you usually do not show a message for it.

A wrong password ends the same way: the modal shows an error notification, closes, and the promise rejects with `isCancelled` set to `true`. The user already saw the reason, which is why you do not need a message of your own.

The same `catch` also receives errors from the action itself, such as a failed save. Ignore only the cancelled verification and handle every other error as you would without the verification, as the example above does by throwing it again.

A failed sign-in at the identity provider does not reject the promise. The service tells the user what went wrong and keeps the modal open for another try.

## Check whether the session is already verified

`isVerified()` returns whether the current access token already carries the verified scope:

```javascript
if (this.userVerificationService.isVerified()) {
    // the token of this session is verified
}
```

A token loses the scope when it is refreshed, so treat the result as a snapshot and still call `verify()` before the action.

## Components that render the modal themselves

Before the service existed, components rendered `sw-verify-user-modal` in their own template and listened to its `verified` event:

```vue
<sw-verify-user-modal
    v-if="showVerifyModal"
    @verified="onVerified"
    @close="showVerifyModal = false"
/>
```

This keeps working. On an SSO session the modal offers the identity provider instead of the password field and emits `verified` with the API context after the sign-in, as it does after a password confirmation.

For new code, use `userVerificationService.verify()` instead. It removes the modal and its visibility flag from your component.
