# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

[Unreleased]: https://github.com/Siteation/magento2-storeinfo-payments/compare/2.2.0...main

### Added

- An ACL resource `Siteation_StoreInfoPayments::config` ("Store Payment Methods", under Stores > Settings > Configuration) now guards the Payment Methods config section on the Siteation tab, which used core's `Magento_Config::payment` before.
  Admin roles that don't have full access need this resource granted to keep seeing the section.
- Support for Adyen: its credit card method shows an icon per card type enabled in the Adyen config
  (or the bundled creditcard icon), and Adyen Bancontact shows the bancontact icon.

## [2.2.0] - 2026-09-12

[2.2.0]: https://github.com/Siteation/magento2-storeinfo-payments/compare/2.1.0...2.2.0

### Added

- Support for Luma and Breeze themes, each with their own styling.

### Changed

- Decoupled the Hyvä requirement, the payment icons now come from the framework
  agnostic Siteation Payment Icons module, so the module runs on any Magento 2 theme.
- Reworked the templates to render theme neutral markup, with the styling for each
  frontend kept alongside it. A Hyvä store keeps its Hyvä styling and the Hyvä CMS
  components.

## [2.1.0] - 2026-02-14

[2.1.0]: https://github.com/Siteation/magento2-storeinfo-payments/compare/2.0.0...2.1.0

### Added

- Support for changing the iDeal logo to the new iDeal - Wero Logo
- Tailwind 4 support for Hyvä.

### Fixed

- Creditcard Bundeling option with AmericanExpress

## [2.0.0] - 2025-12-28

[2.0.0]: https://github.com/Siteation/magento2-storeinfo-payments/compare/1.2.0...2.0.0

### Added

- Added Hyvä CMS support, allowing the templates to be used as components.
- Added Icon Style option for Default, Mono and Flat styles.
- Added support for Location display conditions.
- Added Footer Payment Icons to before footer as a default in marquee style.

### Changed

- Reworked templates to be more modular and easier to customize.

## [1.2.0] - 2024-12-29

[1.2.0]: https://github.com/Siteation/magento2-storeinfo-payments/compare/1.1.0...1.2.0

### Added

- Support for more payment options, see readme for what is supported
- PayOne to the support chart

## [1.1.0] - 2024-06-02

[1.1.0]: https://github.com/Siteation/magento2-storeinfo-payments/compare/1.0.0...1.1.0

### Added

- Option to show each Creditcard icon separate, instead of the bundled creditcard icon
- Support for more payment options, see readme for what is supported
- Buckaroo to the support chart

## 1.0.2 - 2024-04-06

### Changed

- Update dependencies

## 1.0.1 - 2023-08-18

### Fixed

- Missing column style for default Hyva theme
- SVG icon path issue

## 1.0.0 - 2023-04-28

Initial release 🎉
