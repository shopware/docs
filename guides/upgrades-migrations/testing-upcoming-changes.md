---
nav:
  title: Testing upcoming changes
  position: 6
---

# Testing upcoming changes with feature flags

Feature flags let you test implemented upcoming behavior before upgrading to the next major Shopware version.
As an agency, project developer, or extension developer, you can use them to find compatibility problems earlier and evaluate changes separately.

You can enable the upcoming major flag for a combined compatibility test or enable an individual behavior flag to assess one change.
This guide uses Shopware 6.8 as the example while the installation remains on 6.7.

## Before you start

Use a local development or staging environment with the extensions, custom code, and integrations you need to verify.
Update to a current patch release and read the documentation for the feature you want to test.

The parent-child flag behavior described below is available from Shopware 6.7.16.0.
Earlier 6.7 releases have the major flag, but do not provide the same consistent activation of its individual behavior flags.

Keep a test run with your production configuration alongside any upcoming-behavior run.
Both configurations matter while you continue to support the current Shopware version.

## Test the implemented major changes together

Set the upcoming major flag in the test environment:

```dotenv
# .env.local in a local or staging installation
V6_8_0_0=1
```

For CI, set the same variable in the environment of the job that starts Shopware and runs the tests.
Keep the flag confined to that job or environment.

The flag activates implemented changes assigned to the upcoming major.
For usages covered by runtime guards, incompatible calls fail early.
Services scheduled for removal can also become unavailable, exposing dependencies on them before the version update.

From Shopware 6.7.16.0, individual features assigned to the major activate too, unless explicitly overridden.
Review existing environment settings and persisted feature toggles when preparing this run.
An explicit value for an individual feature takes precedence over its major flag.

Use `V6_8_0_0=1` for the 6.8 preparation run.
`FEATURE_ALL=1` enables every registered feature, including experimental features outside that major's scope.

## Test one behavior separately

Leave the major flag inactive and enable the individual flag for the feature you want to evaluate.
For example, to evaluate cache rework:

```dotenv
V6_8_0_0=0
CACHE_REWORK=1
```

This lets you investigate cache behavior without enabling all implemented 6.8 changes.
Follow the [HTTP cache documentation](../../concepts/framework/http_cache.md) and [caching policy guide](../hosting/performance/caches.md#http-caching-policies) for configuration and migration details.

You can also disable an individual behavior in a combined major run while investigating a blocker.
For example, to keep proportional cart taxes disabled:

```dotenv
V6_8_0_0=1
PROPORTIONAL_CART_TAXES=0
```

Record that exclusion as outstanding preparation work.
A passing run with an excluded feature does not verify compatibility with that feature enabled.

## Apply the configuration to the processes you test

Use the environment configuration mechanism provided by your hosting or development setup.
Changing a variable for one terminal command does not change the environment of an already running web server or message worker.
Ensure that web requests, CLI commands, and workers involved in the scenario use the intended settings.

When changing individual flags that affect container compilation, such as `LONGRUNNING_ENVIRONMENT`, clear and rebuild the service-container cache with the intended settings before restarting long-running processes.
Restart long-running processes after changing their flag configuration; restarting alone does not necessarily rebuild the compiled container.
If your deployment sets `APP_BUILD_DIR`, use a separate build directory for each tested flag configuration, or rebuild it when switching.

Check the migration instructions for any additional cache or asset build steps required by the feature.
Check that your test bootstrap or job configuration does not override the flag state you intended to exercise.

## Investigate findings and adopt compatible changes

Run the relevant automated tests and verify the affected business processes in staging.
When a failure appears, trace it to the changed behavior and follow the corresponding migration guidance.
Verify the fix with both your current configuration and the upcoming behavior before releasing it.

Combine runtime testing with [CLI validation](../../products/tools/cli/validation.md) and [extension compatibility guidance](../../resources/guidelines/code/backward-compatibility.md).
Runtime checks only detect usages reached during execution, and some announced changes require static analysis or manual verification.

Where a feature supports early adoption, you can roll it out independently after project testing.
Check its documented stability, extension compatibility, and persisted-data implications before deciding to use it in production.
Turning a flag off does not necessarily undo data or external effects produced while it was enabled.

## What a successful run tells you

A passing run is evidence for the implemented changes and paths exercised by that run.
It does not install future PHP or framework dependencies, execute every final major-version migration, or cover changes that have not yet been implemented.

Repeat the checks as new Shopware releases add preparation support.
Verify the complete installation against the actual release candidate or final release before upgrading production.

For the wider preparation workflow and links to individual changes, see [Preparing for Shopware 6.8](./preparing-for-shopware-6-8.md).
