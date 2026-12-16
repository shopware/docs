---
nav:
  title: Built-in Translation Handling
  position: 50

---

# Built-in Translation Handling

## Overview

The built-in translation system allows you to install and update translations that are not shipped with Shopware by
default.
It provides the same set of translations as the **Language Pack** plugin and is planned to fully replace it.

> **Note:** The Language Pack plugin is deprecated and will be removed with Shopware version **6.8.0.0**.
> If you are currently using the Language Pack plugin, please refer to
> the [Migration guide](../../../guides/upgrades-migrations/language-pack-migration.md) for instructions
> on switching to the new system.

## Where do the translations come from?

Translations are fetched from a public GitHub
repository: [shopware/translations](https://github.com/shopware/translations).
This repository is managed using [Crowdin](https://crowdin.com/project/shopware6) and contains translations for Shopware
as well as for some official plugins. The repository syncs with Crowdin every day to ensure that the latest translations
are always available.

For the full chain from a snippet change to an updated shop, including how to contribute translations in Crowdin, see
[Automated translation updates](automated-translation-updates.md).

## How to install and update translations?

To use the built-in translation system, you can use the following console commands:

### Install translations

The `translation:install` command is used to download and install translations for Shopware and its plugins from the
configured GitHub repository. It allows you to specify which locales to install, whether to install all available
locales, and whether to skip activation of the installed translations.
Re-installing an already installed locale will override its translations.

```bash
$ php bin/console translation:install [--all, --locales, --skip-activation]

# example
$ php bin/console translation:install --locales=fr-FR,pl-PL --skip-activation
```

### Update command

The `translation:update` command is used to update existing translations for Shopware and its plugins from the
configured GitHub repository.

```bash
$ php bin/console translation:update
```

The same update runs automatically once a day through the `translation.update` scheduled task. See
[Automated translation updates](automated-translation-updates.md#the-translationupdate-scheduled-task) for its behavior,
requirements, and how to deactivate it.

### Download all locales from the translation archive

`translation:download` and `translation:install --all` can take the files of all locales from one archive.
The `translations` repository publishes this archive with every [release](https://github.com/shopware/translations/releases),
together with a `manifest.json` that names the archive and its SHA-256 checksum.
The archive is not used by default. Set [`archive_manifest_url`](#archive-manifest-url) to switch it on.
The commands then read that manifest, download the archive, and write only the configured files of the requested
locales.

An installation that reads a [translation package](#translation-packages) takes the archive of that package instead.
The commands then read its manifest from `<archive-packages-url>/<package>/manifest.json`, see
[`archive-packages-url`](#archive-packages-url).

The commands download the files of each locale one by one when the archive cannot be used.
The output then names the reason, for example, an unreachable manifest or an archive that does not match its checksum.
`translation:install --all` also downloads each file when the archive is older than the newest update in the
[metadata](#how-does-the-system-recognize-new-updates).

`translation:install --locales`, `translation:update`, the Admin API and the scheduled task download the files of
each locale.

## Translation packages

::: info
Translation packages are used starting with Shopware 6.7.18.0. Packages for Shopware releases exist from 6.7.2.0 on.
:::

The newest translations follow the development of Shopware. They can contain changes that an older Shopware version
does not support, for example a renamed placeholder. To give every Shopware version a fitting state, the `translations`
repository publishes its translations as packages. Each package is a
[release](https://github.com/shopware/translations/releases) of that repository:

| Package      | Example              | Content                                                                                   |
| ------------ | -------------------- | ----------------------------------------------------------------------------------------- |
| Commit       | `2026-12-01-c33e3ef` | The newest translations at the time of a change. The newest one is the "latest" release   |
| Release      | `v6.7.16.2`          | The translations that belong to one Shopware release. It is never changed                 |
| Release line | `v6.7`               | A copy of the newest release package of that line. It is updated with every newer release |

All patch releases of a minor share the same translations: the state at the time the minor was branched off.

### Which translations does an installation read?

- An installation of a Shopware release reads the package of its own release by default. It does not receive
  translations that were changed after its minor was branched off. This includes the plugin translations: translations
  of snippets that a plugin adds afterward are missing until the installation is updated to the next Shopware minor, or
  until it reads the newest translations.
- An installation whose version is not a release, for example a development version, always reads the newest translations.

This applies to the Administration, the `translation:*` commands, and the scheduled task. An installation that read the
newest translations before is moved to the package of its release by the next translation update.

The package of a Shopware release is published by a daily workflow, so it can be missing for up to a day after the
release. Until it exists, the installation reads the newest package below its own version: the first release of its
minor, or of the minor before it. For example, Shopware 6.7.17.0 reads `v6.7.16.0` until `v6.7.17.0` is published. Only
when none of these packages exists, the installation reads the newest translations. It checks every 15 minutes whether
its own package is published.

When the translations repository cannot be reached, the installation never reads the newest translations instead. It
reads the first of these packages that is not known to be missing, which is its own package unless that one was already
reported as unpublished.

An installation with its own `repository_url` or `metadata_url` reads no packages, unless it also sets
[`package_files_url`](#package-files-url). The same holds for an `archive_manifest_url` outside the releases of the
translations repository. This keeps a mirror from being bypassed.

### Use the newest translations on a release

A release package is never changed, so a translation that is corrected or completed later does not reach an
installation that reads it. To receive such changes, an installation of a Shopware release can read the newest
translations instead. In the Administration, open **Settings > Languages** and open the dropdown of the
**Update all snippets** button. **Always use newest translations** updates all installed translations from the newest
translations and keeps reading them. **Always use translations of v6.7.x.y** switches back to the release package.
The source the installation already reads is disabled in the dropdown.

The newest translations can contain changes the installed Shopware version does not support. Switch back to the release
package when a text is displayed incorrectly afterward.

An installation that has no choice shows the button without the dropdown. This is the case when its version is not a
release, when the release package is enforced, or when it reads no packages because of its own repository, see
[Which translations does an installation read?](#which-translations-does-an-installation-read).

The Admin API offers the same with `POST /api/_action/translation/source` and the payload
`{"useReleasePackage": false}`. `GET /api/_action/translation/meta` returns the current source and whether it is
`selectable`.

Without the Administration, set the system config behind this choice. It applies from the next translation update on:

```bash
bin/console system:config:set --json core.translation.useReleasePackage false
```

The `--json` option is required, because the value is stored as a string otherwise and has no effect.

To enforce the release package for an installation, set [`enforce_release_package`](#configuration-override).

### Download a specific package

`translation:download` can load a specific package instead of the newest translations:

```bash
# the package of a Shopware release
$ php bin/console translation:download --release=6.7.16.2

# the newest package of a release line
$ php bin/console translation:download --major=6.7

# a package by its exact name
$ php bin/console translation:download --package=2026-12-01-c33e3ef
```

Use only one of the three options. When the package cannot be loaded, the command fails and does not download the
newest translations instead. The options only apply to that run: a later `translation:update` reads the source
described in [Which translations does an installation read?](#which-translations-does-an-installation-read) again.

## Language activation

By default, installed translations are automatically activated, making them available for use in Shopware.
If you want to install translations without activating them, you can use the `--skip-activation` option with the
`translation:install` command.
The `active` flag in the `language` table indicates whether a language is active or not. If a language is not active, it
will not be available for selection in the storefront.

## How does the system recognize new updates?

The `translations` repository
includes [metadata](https://github.com/shopware/translations/blob/main/crowdin-metadata.json)
that provides information about the translations, such as available locales, last update timestamps, and completion
percentages for each language. The `updatedAt` field in the metadata is used to determine if a translation needs to be
updated. Installing or updating translations will create or update a `crowdin-metadata.lock` file on your private
filesystem which stores the last known update timestamps for each locale.
This file is used to compare the last update timestamps of installed locales with the ones in the metadata file to
determine if an update is necessary.

An installation that reads a [translation package](#translation-packages) compares against the metadata of that
package. A locale is updated when the timestamps differ, so switching the source also updates the installed locales.

## Loading priority

When loading translations, the system follows a defined priority order to resolve conflicts:

1. Database translations – These have the highest priority. You can define them to override all other translations.
2. Country-specific translations (e.g. `en-GB`, `en-US` or `de-DE`) – These can be provided for country-dependent
   translations or dialects as small patch files. For more information about the language-layer changes, you can have a
   look at its documentation.
3. Country-agnostic translations (`en` and `de`) – These are shipped with Shopware and its plugins. They ensure that the
   system always has a reliable fallback language and provide a consistent developer experience without requiring you to wait until your translations are accepted at [translate.shopware.com](https://crowdin.com/project/shopware6). For more details on selecting a fallback language and structuring your snippet files, see the [Fallback Languages guide](fallback-language-selection.md).
4. Built-in translation system – Finally, the translations installed via the built-in translation system are applied.

## Built-in translation system and Flysystem

The built-in translation system relies on Flysystem for storage abstraction. This allows great flexibility when working
with translations, as Flysystem supports multiple storage backends. For example, external systems can configure the
translation storage to use:

- Local file system (default)
- Cloud storage services such as Amazon S3, Google Cloud Storage, or Azure Blob Storage
- Custom storage adapters that integrate with other systems

This means you can adapt translation storage to your infrastructure needs, whether you want to keep everything local or
centralize it in a cloud-based storage solution.

## Translation configuration

This configuration file is in YAML format and defines how translations for Shopware core and plugins are managed and
retrieved.
It specifies the repository sources, supported plugins and languages, and more.
You can find the configuration file at `src/Core/System/Resources/translation.yaml`.

### Fields

#### `repository-url`

**Type:** `string`
**Example:**

```yaml
repository-url: https://raw.githubusercontent.com/shopware/translations/main/translations
```

**Description:**
The base URL of the translation repository. Translation files for different languages and plugins are fetched from here.

---

#### `metadata-url`

**Type:** `string`
**Example:**

```yaml
metadata-url: https://raw.githubusercontent.com/shopware/translations/main/crowdin-metadata.json
```

**Description:**
The URL for [metadata information](#how-does-the-system-recognize-new-updates) about the translations.

---

#### `archive-manifest-url`

**Type:** `string`
**Example:**

```yaml
archive-manifest-url: https://github.com/shopware/translations/releases/latest/download/manifest.json
```

**Description:**
The URL of the manifest that names the [translation archive](#download-all-locales-from-the-translation-archive).
The archive file is resolved relative to the manifest.
Another archive must use the format described in [Translations archive](https://github.com/shopware/translations#translations-archive).
This field is not set in the shipped `translation.yaml`, so the files of each locale are downloaded by default.
Set `archive_manifest_url` in a [configuration override](#configuration-override) to download the archive, for example
to the manifest of the latest release shown above.
A manifest outside the releases of the translations repository counts as an own repository: the installation then reads
no [translation packages](#translation-packages), unless it also sets [`package_files_url`](#package-files-url).

---

#### `archive-packages-url`

**Type:** `string`
**Example:**

```yaml
archive-packages-url: https://github.com/shopware/translations/releases/download
```

**Description:**
The base URL of the [translation packages](#translation-packages). The manifest of a package is read from
`<archive-packages-url>/<package>/manifest.json`. It is read by `translation:download` with `--release`, `--major` or
`--package`, and by `translation:download` and `translation:install --all` on an installation that reads a package and
sets `archive_manifest_url`.
A configuration override that changes `repository_url`, `metadata_url` or `archive_manifest_url` does not change this
URL, so these commands
still read `github.com` unless `archive_packages_url` is set as well.

---

#### `package-files-url`

**Type:** `string`
**Example:**

```yaml
package-files-url: https://raw.githubusercontent.com/shopware/translations
```

**Description:**
The base URL of the single files of a translation package. An installation that reads a package downloads its
translation files from `<package-files-url>/<package>/translations` and its metadata from
`<package-files-url>/<package>/crowdin-metadata.json`. The installation also checks there whether the package of its
release is published. Without this URL, the newest translations are always read.
A configuration override that changes `repository_url` or `metadata_url`, or sets an `archive_manifest_url` outside the
releases of the translations repository, without setting `package_files_url` reads no packages. To use packages with a mirror, mirror the tags of the translations repository and
set `package_files_url`.
When the mirror also serves the archive download, or `translation:download` is used with `--release`, `--major` or
`--package`, mirror the release manifests and archives as well and set
[`archive_packages_url`](#archive-packages-url) to them, because the archive of a package is not read from
`package_files_url`.

---

#### `plugins`

**Type:** `array[string]`
**Example:**

```yaml
plugins: [
  'PluginPublisher',
  'SwagB2bPlatform',
  'SwagCmsExtensions'
]
```

**Description:**
A list of supported plugins for which translations are available.

---

#### `excluded-locales`

**Type:** `array[string]`
**Example:**

```yaml
excluded-locales: [ 'de-DE', 'en-GB' ]
```

**Description:**
A list of language locales to be excluded from translation processing. German (Germany) and English (UK) are excluded by
default since they are shipped with Shopware. The exclusion applies to plugins too.

---

#### `plugin-mapping`

**Type:** `array[object]`
**Example:**

```yaml
plugin-mapping:
  - plugin: 'SwagPublisher'
    name: 'PluginPublisher'
```

**Fields:**

- `plugin` (`string`): The internal plugin identifier (e.g., directory or code name).
- `name` (`string`): The corresponding plugin name in the translation repository.

**Description:**
Allows mapping between internal plugin identifiers and repository names in case they differ.

---

#### `languages`

**Type:** `array[object]`
**Example:**

```yaml
languages:
  - name: 'Français'
    locale: 'fr-FR'
```

**Fields:**

- `name` (`string`): Human-readable language name (preferably in the native script).
- `locale` (`string`): Language code according to [IETF BCP 47](https://www.rfc-editor.org/info/bcp47), restricted to [ISO 639-1 (2-letter) language codes](https://en.wikipedia.org/wiki/ISO_639-1), used by
  Shopware for translations.

**Description:**
Defines the set of supported languages for which translations should be retrieved. Each entry specifies a display name
and a locale code.

---

## How to extend or modify the configuration handling

### Configuration override

You can change the configuration from a standard Symfony configuration file in `config/packages` through the
`shopware.translation` section, without touching `translation.yaml` or writing any PHP:

```yaml
# config/packages/translation.yaml
shopware:
    translation:
        repository_url: 'https://raw.githubusercontent.com/my-org/translations/main/translations'
        plugins:
            - 'MyCustomPlugin'
```

Any option left unset falls back to the shipped default. The list options (`plugins`, `excluded_locales`,
`plugin_mapping`, `languages`) replace the shipped default instead of merging into it, so provide the full list or an
empty list (`[]`) to clear it. Configuration keys use `snake_case`, whereas the shipped `translation.yaml` uses the
dash-separated keys documented above. Both describe the same fields.

One option exists only in this section: `enforce_release_package` makes the installation always read the
[translation package](#translation-packages) of its own release. The Administration and the Admin API cannot switch to
the newest translations then.

```yaml
# config/packages/translation.yaml
shopware:
    translation:
        enforce_release_package: true
```

### TranslationConfigLoader

If you need behavior that configuration cannot express, for example, values computed at runtime, you can decorate the
loader. The `TranslationConfigLoader` (`src/Core/System/Snippet/Service/TranslationConfigLoader.php`) is part of the
Shopware core and is responsible for loading and validating the `translation.yaml` file. It provides a
`TranslationConfig` object that contains all configured fields, ensures that URLs are valid, languages and plugins are
properly structured, and plugin mappings are resolved. Errors such as missing files or invalid configuration values are
raised as `SnippetException`.

To change its behavior, services should depend on the abstract class `AbstractTranslationConfigLoader`, and custom
decorators can override methods like `load()` while delegating to the original loader. The concrete
`TranslationConfigLoader` is `@internal`, so decorate the `AbstractTranslationConfigLoader` service ID, not the concrete
class.

For the complete list of extension points across the translation system, see the
[Extension points](extension-points.md) page.

### TranslationConfig

The `TranslationConfig` (`src/Core/System/Snippet/Service/TranslationConfig.php`) is a data structure that holds the
configuration details loaded from the `translation.yaml` file.
You can require it via dependency injection, and because of the usage of the `TranslationConfigLoader` with lazy loading,
the configuration is always available when needed.

More information is available in the [Migration Guide](../../../guides/upgrades-migrations/language-pack-migration.md).
