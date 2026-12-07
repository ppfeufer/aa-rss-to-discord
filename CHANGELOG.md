# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog] and this project adheres to [Semantic Versioning].

<!--
GitHub MD Syntax:
https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax

Highlighting:
https://docs.github.com/assets/cb-41128/mw-1440/images/help/writing/alerts-rendered.webp

> [!NOTE]
>
> Highlights information that users should take into account, even when skimming.

> [!TIP]
>
> Optional information to help a user be more successful.

> [!IMPORTANT]
>
> Crucial information necessary for users to succeed.

> [!WARNING]
>
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
>
> Advised about risks or negative outcomes of certain actions.
-->

## [In Development] - Unreleased

<!--
Section Order:

### Added
### Fixed
### Changed
### Deprecated
### Removed
### Security
### Miscellaneous
-->

<!-- Your changes go here -->

## [3.2.0] - 2026-12-07

### Removed

- Support for Python 3.10 and 3.11

## [3.1.0] - 2026-08-04

### Changed

- Use `pk` instead of `id` when referring to the primary key of a model instance, since `id` is not guaranteed to be the primary key in Django.

## [3.0.1] - 2026-07-07

### Added

- Support for Python 3.14

### Changed

- Translations updated

## [3.0.0] - 2026-06-07

> [!IMPORTANT]
>
> **This version needs Alliance Auth v5!**
>
> Please make sure to update your Alliance Auth instance **before** you install this
> version, otherwise an update to Alliance Auth will be pulled in unsupervised.

### Removed

- Support for Alliance Auth v4

## [2.6.0] - 2026-06-02

### Changed

- Modular providers

### Removed

- Direct dependency, already covered by `allianceauth-discordbot`

## [2.5.2] - 2026-05-05

### Miscellaneous

- Ready for Alliance Auth v5

## [2.5.1] - 2026-02-03

### Changed

- Translations updated

## [2.5.0] - 2026-01-05

### Changed

- Process RSS feeds in parallel to speed up processing time
- Translations updated

## [2.4.0] - 2025-12-02

### Changed

- Task code refactored

### Removed

- `allianceauth-app-utils` as dependency

## [2.3.5] - 2025-11-04

### Fixed

- Use translated title in Django admin backend

### Changed

- Translations updated

## [2.3.4] - 2025-10-07

### Changed

- Translations updated

## [2.3.3] - 2025-08-05

### Changed

- Constants and user agent cleanup
- Translations updated

## [2.3.2] - 2025-05-05

### Changed

- Translations updated

## [2.3.1] - 2025-04-09

### Added

- Type hinting for managers

## [2.3.0] - 2025-04-07

### Added

- Python 3.13 to the test matrix

### Changed

- Switch to slash commands for the Discord bot commands (See [Discord Bot Commands](https://github.com/ppfeufer/aa-rss-to-discord#discord-bot-commands))
- Set user agent according to MDN guidelines

## [2.2.0] - 2024-09-16

### Changed

- Dependencies updated
  - `allianceauth`>=4.3.1
- French translation improved
- Japanese translation improved
- Lingua codes updated to match Alliance Auth v4.3.1

## [2.1.0] - 2024-07-30

### Changed

- French translation updated

### Removed

- Support for Python 3.8 and Python 3.9

## [2.0.1] - 2024-05-16

### Changed

- Translations updated

## [2.0.0] - 2024-03-16

> [!NOTE]
>
> **This version needs at least Alliance Auth v4.0.0!**
>
> Please make sure to update your Alliance Auth instance **before**
> you install this version, otherwise, an update to Alliance Auth will
> be pulled in unsupervised.

### Added

- Compatibility to Alliance Auth v4
  - Bootstrap 5
  - Django 4.2

### Changed

- App title is now translatable
- Templates changed to Bootstrap 5

### Removed

- Compatibility to Alliance Auth v3

## [2.0.0-beta.2] - 2024-02-19

> [!NOTE]
>
> **This version needs at least Alliance Auth v4.0.0b1!**
>
> Please make sure to update your Alliance Auth instance **before**
> you install this version, otherwise, an update to Alliance Auth will
> be pulled in unsupervised.

### Fixed

- Project classifier in `pyproject.toml`

## [2.0.0-beta.1] - 2024-02-18

> [!NOTE]
>
> **This version needs at least Alliance Auth v4.0.0b1!**
>
> Please make sure to update your Alliance Auth instance **before**
> you install this version, otherwise, an update to Alliance Auth will
> be pulled in unsupervised.

### Added

- Compatibility to Alliance Auth v4
  - Bootstrap 5
  - Django 4.2

### Changed

- App title is now translatable
- Templates changed to Bootstrap 5

### Removed

- Compatibility to Alliance Auth v3

## [1.8.2] - 2023-10-30

> [!NOTE]
>
> **This is the last version compatible with Alliance Auth v3.**

### Changed

- Switching away from deprecated discordbot API

## [1.8.1] - 2023-09-26

### Changed

- Translations updated
- Test suite updated

## [1.8.0] - 2023-08-29

### Added

- Korean translation

## [1.7.0] - 2023-08-15

### Added

- Spanish translation
- Ukrainian translation

## [1.6.0] - 2023-04-25

### Changed

- Moved the build process to PEP 621 / pyproject.toml

## [1.5.0] - 2023-04-16

### Added

- Russian translation

## [1.4.2] - 2023-04-13

### Added

- German translation

## [1.4.1] - 2023-01-15

### Added

- More Debug logging for the task to figure out what's going on for issue #23

### Changed

- Requirements:
  - Alliance Auth >= 3.0.0
- Switched to Allianceauth App Utils for better logging

## [1.4.0] - 2022-05-09

### Added

- Test suite for AA 3.x and Django 4

## Changed

- Switched to `setup.cfg` as config file, since `setup.py` is deprecated now
- Requirements:
  - Alliance Auth >= 2.11.0
  - Allianceauth Discordbot >= 3.0.5

### Removed

- Deprecated settings
- Support for Python 3.7, since `allianceauth-discordbot` needs at least Python 3.8

## [1.3.1] - 2022-02-04

### Added

- Tests for Python 3.11

### Changed

- Requirements:
  - Alliance Auth >= 2.9.4
  - Allianceauth Discordbot < 3.0.0 (Until this bug is fixed » https://github.com/pvyParts/allianceauth-discordbot/issues/56)

## [1.3.0] - 2021-11-30

### Changed

- Minimum requirements
  - Python 3.7
  - Alliance Auth v2.9.3

## [1.2.1] - 2021-11-17

### Fixed

- Min python version is 3.7

## [1.2.0] - 2021-11-16

### Added

- Basic test suite

### Changed

- Minimum requirements

## [1.1.2] - 2021-10-19

### Changed

- Task improved so it doesn't throw a confusing log message

## [1.1.1] - 2021-09-03

### Changed

- Added some sanity checks to the task

## [1.1.0] - 2021-09-03

### Added

- Commands for the Discord bot to manage RSS/Atom feeds. The following commands have
  been added:

  | Command                         | Options                                                                               | What it does                                                     |
  | :------------------------------ | :------------------------------------------------------------------------------------ | :--------------------------------------------------------------- |
  | `!rss_add <rss_url> <rss_name>` | `rss_url` - The URL of the RSS/Atom feed<br>`rss_name` - A Name for the RSS/Atom Feed | Adding a RSS/Atom feed to the current channel                    |
  | `!rss_delete <rss_feed_id>`     | `rss_feed_id` - The ID of the RSS/Atom feed you want to remove                        | Remove a RSS/Atom feed from the current Discord channel          |
  | `!rss_disable <rss_feed_id>`    | `rss_feed_id` - The ID of the RSS/Atom feed you want to disable                       | Disable an enabled RSS/Atom feed for the current Discord channel |
  | `!rss_enable <rss_feed_id>`     | `rss_feed_id` - The ID of the RSS/Atom feed you want to enable                        | Enable a disabled RSS/Atom feed for the current Discord channel  |
  | `!rss_list`                     | None                                                                                  | List all RSS/Atom feeds for the <br/>current Discord channel     |

## [1.0.0] - 2021-09-03

### Changed

- Moved from Beta to Stable

## [0.1.0-beta.7] - 2021-07-08

### Added

- Tested for compatibility with Python 3.9 and Django 3.2

## [0.1.0-beta.6] - 2021-05-27

### Changed

- Update the last item instead of removing and adding it again

## [0.1.0-beta.5] - 2021-05-25

### Added

- Switch to enable/disable RSS feeds in admin interface

### Changed

- Cleaned up the filter in admin interface

## [0.1.0-beta.4] - 2021-05-05

### Fixed

- Using Django application registry instead of directly accessing `INSTALLED_APPS`

## [0.1.0-beta.3] - 2021-04-30

### Fixed

- SQL error when there are emojis in the RSS title

## [0.1.0-beta.2] - 2021-04-30

### Changed

- Last item check via db instead of redis cache

### ⚠️ Important ⚠️

Migrations have been reset. Run **before** updating via pip:

```shell
python myauth/manage.py migrate aa_rss_to_discord zero
```

Run migrations after updating as usual.

## [0.1.0-beta.1] - 2021-04-29

- First public beta release

<!-- Links to be updated upon release -->

[0.1.0-beta.1]: https://github.com/ppfeufer/aa-rss-to-discord/commits/v0.1.0-beta.1 "v0.1.0-beta.1"
[0.1.0-beta.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.1...v0.1.0-beta.2 "v0.1.0-beta.2"
[0.1.0-beta.3]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.2...v0.1.0-beta.3 "v0.1.0-beta.3"
[0.1.0-beta.4]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.3...v0.1.0-beta.4 "v0.1.0-beta.4"
[0.1.0-beta.5]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.4...v0.1.0-beta.5 "v0.1.0-beta.5"
[0.1.0-beta.6]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.5...v0.1.0-beta.6 "v0.1.0-beta.6"
[0.1.0-beta.7]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.6...v0.1.0-beta.7 "v0.1.0-beta.7"
[1.0.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v0.1.0-beta.7...v1.0.0 "v1.0.0"
[1.1.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.0.0...v1.1.0 "v1.1.0"
[1.1.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.1.0...v1.1.1 "v1.1.1"
[1.1.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.1.1...v1.1.2 "v1.1.2"
[1.2.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.1.2...v1.2.0 "v1.2.0"
[1.2.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.2.0...v1.2.1 "v1.2.1"
[1.3.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.2.1...v1.3.0 "v1.3.0"
[1.3.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.3.0...v1.3.1 "v1.3.1"
[1.4.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.3.1...v1.4.0 "v1.4.0"
[1.4.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.4.0...v1.4.1 "v1.4.1"
[1.4.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.4.1...v1.4.2 "v1.4.2"
[1.5.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.4.2...v1.5.0 "v1.5.0"
[1.6.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.5.0...v1.6.0 "v1.6.0"
[1.7.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.6.0...v1.7.0 "v1.7.0"
[1.8.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.7.0...v1.8.0 "v1.8.0"
[1.8.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.8.0...v1.8.1 "v1.8.1"
[1.8.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.8.1...v1.8.2 "v1.8.2"
[2.0.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.8.2...v2.0.0 "v2.0.0"
[2.0.0-beta.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v1.8.2...v2.0.0-beta.1 "v2.0.0-beta.1"
[2.0.0-beta.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.0.0-beta.1...v2.0.0-beta.2 "v2.0.0-beta.2"
[2.0.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.0.0...v2.0.1 "v2.0.1"
[2.1.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.0.1...v2.1.0 "v2.1.0"
[2.2.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.1.0...v2.2.0 "v2.2.0"
[2.3.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.2.0...v2.3.0 "v2.3.0"
[2.3.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.0...v2.3.1 "v2.3.1"
[2.3.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.1...v2.3.2 "v2.3.2"
[2.3.3]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.2...v2.3.3 "v2.3.3"
[2.3.4]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.3...v2.3.4 "v2.3.4"
[2.3.5]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.4...v2.3.5 "v2.3.5"
[2.4.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.3.5...v2.4.0 "v2.4.0"
[2.5.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.4.0...v2.5.0 "v2.5.0"
[2.5.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.5.0...v2.5.1 "v2.5.1"
[2.5.2]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.5.1...v2.5.2 "v2.5.2"
[2.6.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.5.2...v2.6.0 "v2.6.0"
[3.0.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v2.6.0...v3.0.0 "v3.0.0"
[3.0.1]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v3.0.0...v3.0.1 "v3.0.1"
[3.1.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v3.0.1...v3.1.0 "v3.1.0"
[3.2.0]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v3.1.0...v3.2.0 "v3.2.0"
[in development]: https://github.com/ppfeufer/aa-rss-to-discord/compare/v3.2.0...HEAD "In Development"
[keep a changelog]: http://keepachangelog.com/ "Keep a Changelog"
[semantic versioning]: http://semver.org/ "Semantic Versioning"
