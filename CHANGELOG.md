# Changelog

All notable changes to `ms_pricing` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-13

### Added

- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Pricing - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages`, replacing the deprecated `ext_emconf.php` data.
- GitHub Actions CI, aligned with `typo3-mcp-server`: PHPStan matrix over PHP 8.3/8.4 × TYPO3 13.4/14.3, Composer dependency audit and PHPCS.
- `.gitattributes` excluding development files from distribution archives.

### Changed

- Development dependencies (PHPStan and its extensions, PHPUnit, ShipMonk rules, Slevomat coding standard) updated to their newest versions installable on PHP 8.3.

### Fixed

- `ext_emconf.php` and `composer.json` (`extra.typo3/cms.version`) declare version 1.0.1, matching the latest release; they still said 1.0.0.

### Security

- Minimum TYPO3 version raised from 13.4.24 / 14.1.0 to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories (latest batch 2026-11-17, e.g. CVE-2026-125161).

## [1.0.1] - 2026-03-06

### Fixed

- Translated pricing tables: cell values are now always taken from the default-language plan's **Plan Feature** records and matched to translated plans and features through their `l10n_parent`, so a translated page shows the same values as the default language.

### Changed

- **Plan Feature** records are no longer localizable; the localization controls were removed from the plan's inline *Plan features* field.

## [1.0.0] - 2026-03-06

Initial release of the Pricing Table extension for TYPO3.

### Added

- **Pricing Table** content element plugin (`PricingController`) rendering a responsive pricing comparison table with a monthly/yearly price toggle that switches without a page reload.
- Domain models with TCA and repositories:
  - `Plan` — table column with name, subtitle, monthly and yearly price, currency and a CSS class (e.g. to highlight a plan).
  - `FeatureGroup` — optional section header grouping feature rows.
  - `Feature` — table row with name, optional description shown as a tooltip, and feature group.
  - `PlanFeature` — inline per-plan cell value: *available* (checkmark), *unavailable* (dash, also used when no record exists), *unlimited* (∞) or custom *text*.
- `PricingTableService` that maps plans, feature groups and features into `PricingGroupDto` / `FeatureRowDto` objects for the template, and a `CellValueViewHelper` rendering the cell values.
- TypoScript Site Set **Pricing** with a `settings.currency` setting, overridable template, partial and layout paths, a minimal stylesheet and the toggle script.
- Language labels in English, Czech and German.

### Requirements

- PHP 8.3 or newer.
- TYPO3 13.4 or 14.x.

[1.0.2]: https://github.com/marekskopal/typo3-pricing/releases/tag/v1.0.2
[1.0.1]: https://github.com/marekskopal/typo3-pricing/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-pricing/releases/tag/v1.0.0
