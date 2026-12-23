---
nav:
  title: Performance Tweaks
  position: 70

---

# Performance Tweaks

Shopware is a platform for many different projects.
It needs to handle a broad range of load characteristics and environments.
It means that the default configuration is optimized for the best out-of-the-box experience.
However, there are many opportunities to increase the performance by fitting the configuration to your needs.

## HTTP cache

To ensure a high RPS (Requests Per Second), Shopware offers an integrated HTTP cache with a possible reverse proxy configuration.
Any system that handles high user numbers should always use HTTP caching to reduce server resources.

To enable this, set `SHOPWARE_HTTP_CACHE_ENABLED=1` in the `.env`

### Reverse proxy cache

When you have many app servers, you should consider using a [reverse proxy cache](../infrastructure/reverse-http-cache.md) like Varnish.
Shopware offers a default configuration for Varnish out-of-the-box and a [Varnish Docker image](https://github.com/shopware/varnish-shopware) for development.

### Logged-in / cart-filled

By default, Shopware can no longer deliver complete pages from a cache for a logged-in customer or if products are in the shopping cart.
As soon as this happens, the user sessions differ, and the context rules could be different depending on the user.
This results in different content for each customer.
A good example is the [Dynamic Access](https://docs.shopware.com/en/shopware-6-en/extensions/dynamiccontent) plugin.

However, if the project does not require such functionality, pages can also be cached by the HTTP cache/reverse proxy.
To disable cache invalidation in these cases:

```yaml
# config/packages/prod/shopware.yaml
shopware:
    cache:
        invalidation:
            http_cache: []
```

### Redis for delayed cache invalidation

The HTTP cache will be invalidated in regular intervals, benefitting systems with a high update frequency for the inventory (products, categories).
Once the instruction to delete the cache entries for a specific product or category occurs, they are not deleted instantly but processed later by a background task.
Thus, if two processes invalidate the cache in quick succession, the timer for the invalidation of this cache entry will only reset.
By default, the scheduled task will run every 5 minutes, but the interval can be adjusted over the `scheduled_taks` DB table, by setting the `run_interval` to the desired value (it is configured in seconds) for the entry with the name `shopware.invalidate_cache`.

Information about which tags need to be invalidated is stored in the DB.
However, especially in systems which have a high number of concurrent write requests, this can become a bottleneck, and at a certain load, deadlocks are inevitable.
If you already use Redis, use it also for the delayed cached.
The MySQL adapter should only be used when you cannot use Redis.
To offload this to a Redis instance, you can configure the following:

```yaml
# config/packages/prod/shopware.yaml
shopware:
    cache:
        invalidation:
            delay_options:
                storage: redis
                connection: 'ephemeral' # connection name from redis configuration
```

### Cache control header for assets

If you are using a CDN to provide assets, ensure that the assets utilize the `Cache-Control` header.
E.g., `public, max-age=86400`.
How this is achieved is highly dependent on the setup.
Please refer to the docs of your server components in use.

## MySQL configuration

Shopware initializes MySQL/MariaDB session variables whenever it opens a database connection, including connections to replicas.
It sets the session time zone to UTC and applies the following settings:

- Raise `group_concat_max_len` to at least `320000`.
- Remove `ONLY_FULL_GROUP_BY` from `sql_mode`.

Since Shopware 6.7, `SQL_SET_DEFAULT_SESSION_VARIABLES` has no effect; session initialization is always applied.
These settings affect the connection's session rather than the global database configuration.

### DAL indexing batch size

::: info
Available from Shopware 6.7.18.0.
:::

`SHOPWARE_DAL_INDEXING_BATCH_SIZE` accepts positive integers and defaults to `500`.
It supplies the default for `shopware.dal.indexing_batch_size`.
Product and category indexing after DAL writes, including products affected by category moves, uses this batch size for indexing messages and the affected updater read/write batches.
Core DAL indexers also use this batch size when rebuilding an entire index.
Custom indexers using `IteratorFactory::createIterator()` still fetch up to 50 IDs unless they pass an explicit limit.
The setting applies to synchronous and queued indexing.

To use batches of 50 IDs for indexing, set the following in `.env.local`.

```dotenv
# .env.local
SHOPWARE_DAL_INDEXING_BATCH_SIZE=50
```

Larger batches reduce message overhead but can require more memory and make individual synchronous writes take longer.
Measure throughput, memory use and write latency with a representative catalog and worker configuration before increasing the value.
Elasticsearch/OpenSearch indexing batch sizes and product-stream search-page limits are configured separately.

During connection setup, Shopware raises the MySQL/MariaDB session's `eq_range_index_dive_limit` to at least the environment variable's value plus one, capped at `4294967295`.
The default batch size of 500 therefore requires a threshold of at least 501.
An existing value of zero (unlimited) or a higher threshold is preserved.

This variable controls when the optimizer uses index dives to estimate equality ranges, such as values in an `IN (...)` condition; it does not limit the number of rows a query can process.
The threshold must exceed the number of equality ranges to permit index dives for that batch.

Use the environment variable to keep DAL batching and database session tuning aligned.
Overriding only `shopware.dal.indexing_batch_size` in YAML changes the DAL batches without changing the connection's threshold.

## SQL is faster than DAL

The DAL (Data Abstraction Layer) has been designed suitably to provide developers with flexible and extensible data management.
However, features in such a system come at the cost of performance.
Therefore, using DBAL (plain SQL) is much faster than using the DAL in many scenarios, especially when it comes to internal processes, where often only one ID of an entity is needed.

Refer to this article to know more on [when to use plain SQL and DAL](../../../resources/references/adr/2021-05-14-when-to-use-plain-sql-or-dal.md).

## Elasticsearch/OpenSearch

Elasticsearch/OpenSearch is a great tool to reduce the load of the MySQL server.
Especially for systems with large product assortments, this is a must-have since MySQL simply does not cope well above a certain assortment size.

When using Elasticsearch, it is important to set the `SHOPWARE_ES_THROW_EXCEPTION=1` `.env` variable.
This ensures that there is no fallback to the MySQL server if an error occurs when querying the data via Elasticsearch.
In large projects, the failure of Elasticsearch leads to the MySQL server being completely overloaded otherwise.

If you use Elasticsearch/OpenSearch for Administration as well, you can set `SHOPWARE_ADMIN_ES_THROW_EXCEPTION=1` in local development to debug admin search issues more easily.

To apply OpenSearch globally for supported Admin API searches and listings in Administration, first ensure that Administration OpenSearch is configured (`ADMIN_OPENSEARCH_URL` is set and `SHOPWARE_ADMIN_ES_ENABLED=1`). Then enable `ENABLE_OPENSEARCH_FOR_ADMIN_API=1` and reindex admin indices with `bin/console es:admin:index`.

::: info
Supported since Shopware `6.7.9.0`. This is an experimental feature. For implementation details and supported entities, refer to the ADR [Apply OpenSearch globally for admin-api](../../../resources/references/adr/2026-01-28-apply-opensearch-in-admin-api.md).
:::

Read more on [Elasticsearch setup](../infrastructure/elasticsearch/elasticsearch-setup.md).

## Reduced product data in listings

Product listings can load a reduced, curated field set instead of full product entities.
This includes the `descriptionTeaser`, a shortened (max. 512 characters), HTML-free excerpt that replaces the full description in listings.
It lowers database load, memory usage, and transfer size — especially for catalogs with large product descriptions.

Enable the setting per sales channel under `Settings > Products > Load reduced product data in listings` (`core.listing.partialDataLoading`).
With the setting enabled, listing products are partial entities — only enable it if your theme and extensions do not require additional product data in listings.
The underlying mechanism is described in [Partial data loading](../../development/integrations-api/partial-data-loading.md).

::: info
Supported since Shopware `6.7.12.0`. New installations have this setting enabled by default; existing shops continue loading full product data in listings until they opt in.
:::

## Prevent mail data updates

To provide auto-completion for different mail templates in the Administration UI, Shopware has a mechanism that writes an example mail into the database when sending the mail.

With the `shopware.mail.update_mail_variables_on_send` configuration, you can disable this source of database load:

```yaml
# config/packages/prod/shopware.yaml
shopware:
    mail:
        update_mail_variables_on_send: false
```

If you ever wonder why it is in `prod`, take a look into the [Symfony configuration environments](https://symfony.com/doc/current/configuration.html#configuration-environments).

## Increment storage

The [Increment storage](./increment.md) is used to store the state and display it in the Administration.
This storage increments or decrements a given key in a transaction-safe way, which causes locks upon the storage.
Therefore, we recommend moving this source of server load to a separate Redis, as described in [Increment storage Redis configuration](./increment.md#redis-configuration).  
If you don't need such functionality, it is highly recommended that you disable this behavior by using `array` as a type.

## Lock storage

Shopware uses [Symfony's Lock component](https://symfony.com/doc/5.x/lock.html) to implement locking functionality.
By default, Symfony will use a local file-based [lock store](./lock-store.md), which breaks into multi-machine (cluster) setups.
This is avoided using one of the [supported remote stores](https://symfony.com/doc/5.x/components/lock.html#available-stores).
For more information on how to configure the lock store, refer to the [Lock storage guide](./lock-store.md).

## Number ranges

[Number Ranges](./number-ranges.md) provide a consistent way to generate a consecutive number sequence that is used for order numbers, invoice numbers, etc.
The generation of the number ranges is an **atomic** operation, which guarantees that the sequence is consecutive and no number is generated twice.

By default, the number range states are stored in the database.
In scenarios where high throughput is required (e.g., thousands of orders per minute), the database can become a performance bottleneck because of the requirement for atomicity.
Redis offers better support for atomic increments than the database.
Therefore, the number ranges should be [stored in Redis](./number-ranges.md#using-redis-as-storage) in such scenarios.

## Sending mails with the Queue

Shopware sends the mails synchronously by default.
This process can take a while when the remote SMTP server is struggling.
For this purpose, it is possible to handle the mails in the message queue.
To enable this, add the following config to your config:

```yaml
# config/packages/prod/framework.yaml
framework:
    mailer:
        message_bus: 'messenger.default_bus'
```

## PHP Config tweaks

```ini
; don't evaluate assert()
zend.assertions=-1

; cache file_exists,is_file
; WARNING: this will lead to thrown errors after clearing cache while it tries to access cached Shopware_Core_KernelProdDebugContainer.php
opcache.enable_file_override=1

; increase opcache string buffer as shopware has many files
opcache.interned_strings_buffer=20

; disables opcache validation for timestamp for reinvalidation of the cache
; WARNING: you need to clear on deployments the opcache by reloading php-fpm or cachetool (https://github.com/gordalina/cachetool)
opcache.validate_timestamps=0

; disable check for BOM
zend.detect_unicode=0

; increase default realpath cache
realpath_cache_ttl=3600
```

::: info
The web updater is not compatible with opcache, as updates require an opcache clear.
:::

Also, PHP PCRE Jit Target should be enabled.
This can be checked using `php -i | grep 'PCRE JIT Target'` or looking into the *phpinfo* page.

For an additional 2-5% performance improvement, it is possible to provide a preload file to opcache.
Preload also brings a lot of drawbacks:

- Each cache clear requires a PHP-FPM restart
- Each file change requires a PHP-FPM restart
- The Extension Manager does not work

The PHP configuration would look like:

```ini
opcache.preload=/var/www/html/var/cache/opcache-preload.php
opcache.preload_user=nginx
```

## .env.local.php

[Symfony recommends](https://symfony.com/doc/current/configuration.html#configuring-environment-variables-in-production) that a `.env.local.php` file is used in production instead of a `.env` file to skip parsing of the `.env` file on every request.
If you are using a containerized environment, all those variables can also be set directly in the environment variables instead of dumping them into a file.

Since Shopware v6.4.15.0, you can dump the content of the `.env` file to a `.env.local.php` file by running `bin/console system:setup --dump-env` or `bin/console dotenv:dump {APP_ENV}`.

## Benchmarks

In addition to the benchmarks that Shopware regularly performs with the software, we strongly recommend integrating your benchmark tools and pipelines for larger systems.
A generic benchmark of a product can rarely be adapted to individual, highly customized projects.
Tools such as [locust](https://locust.io/) or [k6](https://k6.io/) can be used for this purpose.

## Logging

Set the log level of the monolog to `error` to reduce the number of logged events.
Also, limiting the `buffer_size` of monolog prevents memory overflows for long-lived jobs:

```yaml
# config/packages/prod/monolog.yaml
monolog:
    handlers:
        main:
            level: error
            buffer_size: 30
        business_event_handler_buffer:
            level: error
```

The `business_event_handler_buffer` handler logs flow.
Setting it to `error` will disable the logging of flow activities that succeed.

## Using zstd instead of gzip for compression

Shopware uses `gzip` for compressing the cache elements and the cart when enabled.
`gzip` saves a lot of storage, but it can be slow with huge values.

Since Shopware v6.6.4.0, it has been possible to use `zstd` as an alternative compression algorithm.
`zstd` is faster than `gzip` and has a better compression ratio.
Unfortunately, `zstd` is not included by default in PHP, so you need to install the extension first.

```yaml
# Enabling cart compression with zstd
shopware:
    cart:
      compress: true
      compression_method: zstd
```

::: danger
If you are changing the **cache** compression method, you need to clear the cache after changing the configuration.
:::

```yaml
# Enabling cache compression with zstd
shopware:
  cache:
    cache_compression: true
    cache_compression_method: 'zstd'
```

## Disable Symfony Secrets

Symfony has a [secret](https://symfony.com/doc/current/configuration/secrets.html) implementation.
That allows the encryption of environment variables and their decryption on the fly.
If you don't use Symfony Secrets, you can disable this complete behaviour, saving some CPU cycles while booting the application.

```yaml
framework:
  secrets:
    enabled: false
```

## Disable auto_setup

By default, [Symfony Messenger](https://symfony.com/doc/current/messenger.html#transport-configuration) checks if the queue exists and creates it when not.
This can be an overhead when the system is under load.
Therefore, make sure that you disable the `auto_setup` in the connection URL like so: `redis://localhost?auto_setup=false`.
That query parameter can be passed to all transports.
After disabling `auto_setup`, make sure you are running `bin/console messenger:setup-transports` during deployment to make sure that the transports exist, or when you use the [Deployment Helper](../installation-updates/deployments/deployment-helper/index.md) it will do that for you.

## Disable Product Stream Indexer

::: info
This is available starting with Shopware 6.6.10.0
:::

The **Product Stream Indexer** is a background process that creates a mapping table of products to their streams.
It is used to find which category pages are affected by product changes.
On a larger inventory set or a high update frequency, the **Product Stream Indexer** can be a performance bottleneck.

Disabling the Product Stream Indexer has the following disadvantages:

- When you change a product in a stream, the category page is not updated until the HTTP cache expires
    - You could also explicitly update the category page containing the stream to workaround if that is a problem
- Also, the Line Item in the Stream Rule will always be evaluated to `false`

To disable the Product Stream Indexer, you can set the following configuration:

<<< @/docs/snippets/config/product_stream.yaml

## Disable Scheduled Sitemap Generation

::: info
This is available starting with Shopware v6.7.1.0
:::

The sitemap generation can be a resource-intensive and time-consuming task, especially for shops with large product catalogs.
When running as a scheduled task through the message queue, it can block the queue for an extended period, preventing other important tasks from being processed.

To disable the scheduled sitemap generation and set up your own cronjob instead, you can use the following configuration:

```yaml
# config/packages/prod/shopware.yaml
shopware:
    sitemap:
        scheduled_task:
            enabled: false
```

After disabling the scheduled task, you should set up a dedicated cronjob to generate the sitemap at a time that suits your needs:

```bash
# Example crontab entry to run sitemap generation daily at 2 AM
0 2 * * * cd /path/to/shopware && php bin/console sitemap:generate
```

This approach offers several advantages:

- The message queue remains available for other tasks
- You can schedule sitemap generation during off-peak hours
- You have better control over when this resource-intensive task runs
- You can run it on a dedicated worker server if needed

## Enable the Speculation Rules API

::: info
This feature is available starting with Shopware 6.6.10.0
:::

The Speculation Rules API allows browsers to pre-render pages based on user interactions or immediately, depending on the eagerness setting.
This can improve the perceived performance of a website by loading pages in the background before the user navigates to them.

You can enable that **experimental feature** via `Admin > Settings > System > Storefront`.
The JavaScript Plugin will then check if the [Browser supports the Speculation Rules API](https://caniuse.com/mdn-http_headers_speculation-rules) and if so,
it will add a script tag to the head of the document.
For the [eagerness setting](https://developer.chrome.com/docs/web-platform/prerender-pages#eagerness) we are using `moderate` everywhere.
That means **a user must interact** with a link to execute the pre-rendering.

::: info
Keep in mind that pre-rendering puts extra load on your server and also can affect your [Analytics](https://developer.chrome.com/docs/web-platform/prerender-pages#impact-on-analytics).
:::

## Optimize class loading

### opcache.max_accelerated_files

PHP loads many classes on each request, which can be a performance bottleneck.
To optimize this, make sure `opcache.max_accelerated_files` is set to `20000` or higher.

### classmap-authoritative

Additionally, when all plugins are installed directly through Composer and managed by Composer, you can generate a static autoloader which does no class mapping at runtime.

To enable this, set the following configuration in your `composer.json`:

```diff
"config": {
        "allow-plugins": {
            "symfony/flex": true,
            "symfony/runtime": true
        },
        "optimize-autoloader": true,
+       "classmap-authoritative": true,
        "sort-packages": true
},
```

For more information, check out the [Composer documentation](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-a-authoritative-class-maps).

### opcache.preload

To completely reduce the class loading at runtime, you can enable `opcache.preload` by setting it to `<project-root>/var/cache/opcache-preload.php` and `opcache.preload_user` to the user running the PHP process.
This will preload all classes into the opcache on PHP-FPM startup and reduce the class loading at runtime.

::: warning
When using `opcache.preload`, you need to **restart** the PHP-FPM after each modification to reload the preloaded classes.
:::

## Deep clone extension

Shopware hydrates objects with `deepclone_hydrate()`, for example when reading cached product price containers or restoring rule containers from serialized data.
The function is provided by the pure-PHP `symfony/polyfill-deepclone` package by default.
The [deepclone PHP extension](https://github.com/symfony/php-ext-deepclone) provides the same functions natively and replaces the polyfill automatically when loaded, which is faster and uses less memory without requiring code changes.

The extension requires PHP 8.2 or higher and can be installed with [PIE](https://github.com/php/pie):

```bash
pie install symfony/deepclone
```

If PIE does not enable the extension automatically, add it to your `php.ini`:

```ini
extension=deepclone
```

::: info
Restart PHP-FPM after installing or enabling the extension.
:::
