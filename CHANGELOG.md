# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Recognize absolute URLs with mixed- or uppercase schemes.

### Changed

- Remove all obsolete members.
- Move WebDriver-related types to Atata.WebDriver project.
- In `AtataSessionBuilder<TSession, TBuilder>` rename because of typo property `DynamicConfiguratonActions` to `DynamicConfigurationActions`.

### Removed

- Remove Selenium.WebDriver package reference

## [4.1.0] - 2026-12-04

### Changed

- Upgrade Selenium.WebDriver package reference to v4.54.0.
- Upgrade Atata.WebDriverExtras package reference to v4.1.0.

### Fixed

- In `UriUtils.TryCreateAbsoluteUrl` method fix absolute URL detection for uppercase schemes.

## [4.0.1] - 2026-09-09

### Fixed

- Dynamic and dependent session configurations are executed after a session is created and don't affect the session.

[Unreleased]: https://github.com/atata-framework/atata/compare/v4.1.0...HEAD
[4.1.0]: https://github.com/atata-framework/atata/compare/v4.0.1...v4.1.0
[4.0.1]: https://github.com/atata-framework/atata/compare/v4.0.0...v4.0.1
