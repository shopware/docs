---
nav:
  title: Preparing for Shopware 6.8
  position: 5
---

# Preparing for Shopware 6.8

You can prepare for Shopware 6.8 while your project still runs on Shopware 6.7.
Update compatible infrastructure and extensions, adapt custom code, and test upcoming behavior in separate steps.
This leaves less compatibility work to complete during the final version update.

This guide is for agencies, project developers, and extension developers preparing existing shops and extensions.
Keep your current Shopware line patched throughout preparation.

## Start with a current Shopware release

Update to the latest available patch release in your current Shopware line before evaluating upcoming changes.
New releases add compatibility information, migration paths, and fixes for behavior available behind feature flags.

Review the [release notes](https://developer.shopware.com/release-notes/) and [6.8 upgrade information](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md) as part of regular maintenance.
For how Shopware announces changes and how to adopt them while supporting existing versions, see [Keeping Extensions Compatible](../../resources/guidelines/code/backward-compatibility.md).

If your project is still on an older major version, follow the [upgrade guidance](./upgrade-shopware.md) to prepare the intermediate upgrade first.

## Prepare infrastructure separately

Choose PHP and database versions supported by both your installed Shopware release and the intended target version.
Check installed extensions and integrations before changing either dependency.
Where the supported versions overlap, test and deploy the infrastructure update separately from the Shopware major update.

See the [hosting requirements](../hosting/index.md) for the application stack and [Performing Shopware Updates](../hosting/installation-updates/performing-updates.md) for operational preparation.
See [New System Requirements and Dependency Updates in UPGRADE-6.8.md](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#new-system-requirements-and-dependency-updates) for the Shopware 6.8 requirements and preparation guidance.

Framework dependencies such as Symfony and Twig are resolved with Shopware.
Check your current installation for deprecation notices from these dependencies while running tests and exercising your custom code.
Review their upgrade guides, linked from [UPGRADE-6.8.md](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#new-system-requirements-and-dependency-updates), for changes that affect your extensions and templates.
Resolve the findings where the changes are compatible with your current Shopware version, then test the adapted code again with Shopware 6.8.

## Find and adapt affected custom code

Shopware now provides automated checks for announced PHP API changes in the next major version.
These checks can identify affected calls, overrides, and class references in your custom code while your project still runs on Shopware 6.7.
You can investigate the findings and adopt compatible changes before installing Shopware 6.8.

The checks use machine-readable descriptions of upcoming API changes added to Shopware from 6.7.14.0.
Their coverage grows as more changes are announced, so repeat them when updating Shopware during regular maintenance.

Run the next-major compatibility checks with Shopware CLI for an extension or a project:

```bash
shopware-cli extension validate /path/to/extension --check-against next-major --only phpstan
```

```bash
shopware-cli project validate --check-against next-major --only phpstan
```

See [CLI validation](../../products/tools/cli/validation.md) for prerequisites, version selection, and coverage limitations.
Use the full validation workflow for the additional checks relevant to your extension or project.

Apply compatible migrations in small batches and review the resulting changes.
The [automatic refactoring guide](../../products/tools/cli/automatic-refactoring.md) explains which changes Shopware CLI can apply and how it selects migration rules.
Verify that each replacement is available throughout the Shopware version range you continue to support.

::: tip Release and adopt preparation work early
**Extension developers:** Release compatible preparation work so projects can adopt it before upgrading Shopware.

**Project developers:** Install those extension updates and test them with the project's custom code and integrations.
:::

## Test upcoming behavior on 6.7

Keep your normal tests and add a separate run with the upcoming major flag:

```dotenv
V6_8_0_0=1
```

Use Shopware 6.7.16.0 or later for the documented inheritance between the major flag and its individual behavior flags.
The major run exercises implemented upcoming behavior and detects incompatible usages covered by runtime checks.

See [Testing upcoming changes with feature flags](./testing-upcoming-changes.md) for configuration, individual opt-ins, and how to interpret the results.

## Adopt suitable behavior changes early

Individual flags let you evaluate one change while retaining the current behavior elsewhere.
Start in staging, review current limitations and extension compatibility, and decide whether to adopt the change before the major update.

The following individual flags are assigned to the 6.8 major in Shopware's [feature configuration](https://github.com/shopware/shopware/blob/trunk/src/Core/Framework/Resources/config/packages/feature.yaml).
Their availability depends on your installed 6.7 release.
Use the linked feature documentation and upgrade guidance for the changes relevant to your project.

### Checkout, payments, and promotions

- **`PROPORTIONAL_CART_TAXES`:** Uses existing calculated taxes proportionally for percentage prices and split line-item quantities.
  See [tax calculation changes](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#tax-calculation-for-percentage-discounts-surcharges-and-split-line-item-quantities).
- **`DELETE_CART_AFTER_ORDER_CREATION`:** Deletes the persisted cart before order-placed events are dispatched.
  See [cart deletion timing and event subscriber migration](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#cart-is-deleted-immediately-after-the-order-is-created).
- **`DEFERRED_CART_ERRORS`:** Preserves cart errors raised during sales-channel context creation until subsequent cart processing.
  See [deferred cart errors](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#cart-errors-created-during-saleschannelcontext-construction-are-deferred).
- **`SHIPPING_PRICE_RANGE_CURRENCY_CONVERSION`:** Applies currency conversion when matching price-based shipping ranges.
  See [Shipping Method Prices](../../concepts/commerce/checkout-concept/shipping-method-prices.md#matching-a-price-row).
- **`REPEATED_PAYMENT_FINALIZE`:** Allows payment finalization to be called again with the same token without repeating the payment processing.
  See [repeated payment finalization](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#multiple-payment-finalize-calls-allowed).
- **`PERMANENT_AUTOMATIC_PROMOTIONS`:** Makes automatic promotions without a code non-removable.
  See [automatic promotion changes](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#automatic-promotions-are-no-longer-removable).
- **`PROMOTION_REDEMPTION_OPTIMIZATION`:** Stops maintaining the deprecated per-customer promotion redemption counter and removes its entity field.
  See [promotion redemption counter migration](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#removal-of-the-per-customer-redemption-counter-of-promotions).

### Caching and performance

- **`CACHE_REWORK`:** Changes HTTP cache variations, enables caching for logged-in visits and filled carts, and adds HTTP caching for selected Store API routes.
  See [HTTP cache concepts](../../concepts/framework/http_cache.md), [HTTP caching policies](../hosting/performance/caches.md#http-caching-policies), and the [plugin caching guide](../plugins/plugins/framework/caching/index.md).
- **`PERFORMANCE_TWEAKS`:** Groups performance-related changes, including cache behavior and promotion calculation optimizations.
  See the [cache rollout information](https://github.com/shopware/shopware/blob/trunk/RELEASE_INFO-6.7.md#deprecation-of-sw-states-and-sw-currency-handling-and-new-way-to-disable-caching) and the [promotion calculation implementation](https://github.com/shopware/shopware/blob/trunk/src/Core/Checkout/Promotion/Cart/PromotionCalculator.php).

### Storefront and Administration

- **`MEDIA_URL_PATH_ENCODING`:** Encodes media URL path segments during URL generation.
  See [media URL encoding changes](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#changed-url-generation-of-mediaurlgenerator-to-properly-encode-the-file-path-to-produce-valid-urls) before removing additional encoding in custom code and templates.
- **`JSON_LD_DATA`:** Replaces inline Storefront microdata with JSON-LD structured data.
  See [microdata migration](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#removal-of-inline-microdata-in-favour-of-json-ld-structured-data) and the [JSON-LD template extension points](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#new-json-ld-structured-data-block-system).
- **`BREADCRUMB_REWORK`:** Changes breadcrumb loading and supports product breadcrumbs based on the referrer category.
  See [breadcrumb Twig function replacements](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#removed-sw_breadcrumb_full-and-sw_breadcrumb_full_by_id-twig-functions) and [breadcrumb template variables](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#changed-variables-in-storefrontstorefrontlayoutbreadcrumbhtmltwig).
- **`METEOR_TEXT_EDITOR`:** Enables the Meteor text editor in the Administration.
  See [migration from `sw-text-editor` to `mt-text-editor`](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#sw-text-editor-is-replaced-by-mt-text-editor).
- **`ADMIN_VITE_8`:** Builds the Administration and the Administration code of extensions with Vite 8.
  See [Vite 8 requirements and extension migration guidance](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#administration-build-updated-to-vite-8).

### Business processes and documents

- **`FLOW_EXECUTION_AFTER_BUSINESS_PROCESS`:** Runs flows after the triggering business process.
  See the [execution timing change](../../resources/references/adr/2025-01-31-move-flow-execution-after-business-process.md) and [Flow Builder migration guidance](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#flow-builder-executions-run-after-the-main-business-process).
- **`DOCUMENT_GENERATION_REWORK`:** Enables Document v2 and its accompanying UI changes.
  See the [Document v2 concept](../../concepts/commerce/checkout-concept/document/index.md) and [extension guides](../plugins/plugins/checkout/documents/v2/index.md), including the experimental API status and coexistence with legacy documents.

### Hosting and integrations

- **`DISABLE_SQL_MULTI_STATEMENTS`:** Restricts application database connections to one SQL statement per call while retaining multi-statement support for migration and installation connections.
  Configure this flag through the environment; it cannot be changed through database-backed feature toggles.
  See [SQL statement restrictions and migration connections](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#multiple-sql-statements-restricted-to-migrations-and-installation).
- **`WEBHOOKS_REWORK`:** Moves webhook delivery and retry scheduling to a dedicated outbox-backed transport.
  See [webhook worker configuration and rollback](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.7.md#opt-in-dedicated-webhook-messenger-transport-for-webhook-delivery) and the [webhook outbox architecture](../../resources/references/adr/2026-04-14-webhook-outbox-transport.md).
- **`LONGRUNNING_ENVIRONMENT`:** Resets services between requests handled by the same process and disables Symfony's own `http_cache` service.
  See [service reset and cache migration guidance](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md#services-are-reset-between-requests).

The individual flags do not cover every 6.8 change.
Continue running the combined major-flag tests and reviewing [UPGRADE-6.8.md](https://github.com/shopware/shopware/blob/trunk/UPGRADE-6.8.md).

A flag being available does not establish production readiness for every project.
Use the feature documentation and release notes to assess the version and extension combination you intend to deploy.

## Complete the final upgrade

Test against the actual 6.8 release candidate or release when available.
Feature flags on 6.7 cannot reproduce the full target dependency set or every final migration.

Use the [Shopware CLI upgrade workflow](../../products/tools/cli/project-commands/upgrade.md) to check a supported target, review extension compatibility, and prepare the local upgrade.
Then follow [Upgrade Shopware](./upgrade-shopware.md) and your normal deployment procedure.

If a migration cannot be adopted safely within your supported version range, report the concrete case through [Shopware's issue tracker](https://github.com/shopware/shopware/issues) or your support channel.
Include the affected API, Shopware versions, relevant flag settings, and a minimal reproducer.
