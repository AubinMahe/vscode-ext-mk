# Change Log

All notable changes to this extension are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-09

### Added

* Add native localization (`package.nls*.json` and `vscode.l10n` bundles) for English (`en`), French (`fr`), Spanish (`es`), Italian (`it`), and German (`de`).

### Changed

* Broaden VS Code compatibility to `^1.100.0` (native ESM baseline) and align `@types/vscode` (`~1.100.0`) and `@types/node` (`20.x`) with the `esbuild` `node20` target.
* Remove unused test scaffolding (`mocha`, `@types/mocha`, `@vscode/test-electron`, `glob`) and local-only `package-json-format` dependency so external contributors can install dependencies out of the box.
* Translate documentation (`README.md`, `CHANGELOG.md`), manifest description, and status bar tooltip into English, and clean up `.vscodeignore`.

### Security

* Update transitive dependencies (`brace-expansion`, `js-yaml`, `cross-spawn`) and pin `minimatch` to `^11.0.11` to resolve npm audit advisories.

## [1.0.0] - 2026-06-29

### Changed

* Enable strict TypeScript typing.
* Migrate build pipeline to `esbuild`.
* Strip debug logs in production builds.

## [0.0.5] - 2026-06-29

### Fixed

* Detect `.PHONY` targets across all `Makefile`s in the workspace.
* Display a target picker prefixed with the project name.

## [0.0.4] - 2023-01-13

### Fixed

* Add multi-project workspace support.
* Improve multi-line `.PHONY` parsing.

## [0.0.3] - 2022-12-30

### Added

* Initial release.
