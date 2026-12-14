# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- build(deps): allow drupal/coder ^9

### Changed
- ci: test Drupal 11.4 as a stable version
- build(docker): use Drupal 11.4 as default base image
- ci: run Upgrade Status on Drupal 11.4
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: test Drupal 11.5 as a stable version
- build(docker): use Drupal 11.5 as default base image
- ci: run Upgrade Status on Drupal 11.5
- ci(gitlab): always run the next minor Drupal version
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci: use the upgrade-status:analyze command name

### Removed
- ci: remove PhpDeprecationDetector (phpdd) job, tool and docs

### Fixed
- style(phpcs): fix coding standards reported by drupal/coder 9
- fix(ci): restore PHP 8.4 for the code styles jobs

## [1.1.6] - 2026-10-19
### Changed
- refactor: autowire the event subscribers, keeping the previous service ids as aliases
- refactor: add strict types and return types to the SettingsForm
- refactor: convert procedural hooks to invokable OOP hook classes
- refactor: move the install requirements to an InstallRequirementsInterface class - [#3409372](https://www.drupal.org/project/drupal/issues/3409372)
- refactor: mark internal classes final and use constructor property promotion
- ci(phpmd): use the PHPMD 3 analyze command
- ci: run code styles on PHP 8.4

### Added
- add official support of Drupal 12
- add PHPUnit attributes, keeping the doc-comment annotations for Drupal 10
- add experimental support of drupal 11.4

### Fixed
- fix(cspell): add codesniffer to the project words

## [1.1.5] - 2026-08-25
### Changed
- ci(phpcs): exclude generated gitlab_templates_version.txt

### Fixed
- fix: use PathMatcherInterface instead of the concrete PathMatcher in event subscribers - #3613725

## [1.1.4] - 2026-02-13
### Added
- add official support of drupal 10.6
- add official support of drupal 11.3

## [1.1.3] - 2025-08-25
### Added
- update cpsell allowed words
- add official support of drupal 10.5
- add official support of drupal 11.2

### Removed
- drop coverage of Drupal 10.0.x
- drop coverage of Drupal 10.1.x
- drop coverage of Drupal 10.2.x
- drop coverage of Drupal 10.3.x
- drop coverage of Drupal 10.4.x

## [1.1.2] - 2025-06-03
### Removed
- drop support of Drupal 9.x

## [1.1.1] - 2025-03-20
### Added
- add official stable support for drupal 10.4
- add official stable support for drupal 11.1

### Fixed
- fix obsolete docker-compose command in CIs

### Removed
- remove legacy version annotation on docker-compose.yml

### Changed
- update Docker MariaDB 10.3 -> 10.6

## [1.1.0] - 2024-05-31
### Added
- add Drupal GitlabCI
- add coverage of Drupal 10.2.x
- add coverage of Drupal 10.3.x
- add experimental coverage of Drupal 11.0-dev
- add cspell project words for Gitlab-CI
- add phpstan.neon file

### Removed
- drop tests support on Drupal <= 9.4

### Fixed
- fix deprecation creation of dynamic property
- fix phpcs use statements should be sorted alphabetically
- fix missing call to parent::setUp() on tests
- use responseHeaderDoesNotExist instead of responseHeaderEquals with NULL value
- fix automated Drupal 10 compatibility fixes - Issue #3329302 by Project Update Bot
- fix library testing path that may be inconsistent between Github Actions & GitlabCI
- fix call to deprecated method withConsecutive() on PHPUnit
- fix deprecation by passing @dataprovider as static function
- fix deprecation using HttpKernelInterface::MAIN_REQUEST instead of HttpKernelInterface::MASTER_REQUEST until drop support of Drupal 9.x

## [1.0.0] - 2022-12-16
### Fixed
- fix Issue #3320300: Avoid "Uncaught ReferenceError: Drupal is not defined" for anonymous users
- fix parse_url(): passing null to parameter #1 () of type string is deprecated
- fix Drupal 10 (Symfony 6) Kernel Event Priorities

### Removed
- remove satackey/action-docker-layer-caching on Github Actions
- drop support of drupal below 9.3.x

### Added
- add coverage for Drupal 9.3, 9.4 & 9.5
- add official support of drupal 9.5 & 10.0

### Changed
- re-enable PHPUnit Symfony Deprecation notice

## [1.0.0-alpha1] - 2022-09-22
### Added
- init module with Cookies & Browser redirection on Homepage only
- handling of missing common JS library
- remove dependency on JQuery

[Unreleased]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.6...HEAD
[1.1.6]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.5...1.1.6
[1.1.5]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.4...1.1.5
[1.1.4]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.3...1.1.4
[1.1.3]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.2...1.1.3
[1.1.2]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/antistatique/drupal-home-redirect-lang/compare/1.0.0-alpha1...1.0.0
[1.0.0-alpha1]: https://github.com/antistatique/drupal-home-redirect-lang/releases/tag/1.0.0-alpha1
