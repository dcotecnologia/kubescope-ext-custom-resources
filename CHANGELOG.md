# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.5.0] - 2026-11-30

### Changed

- The rows come ordered by the first column, as every table of the app does now by @danilogco
- The tests run in parallel with at most 3 workers (`pytest-xdist`, `-n 3`) and show their progress with `pytest-sugar`, both added to the `dev` dependencies by @danilogco

## [1.4.0] - 2026-11-26

### Added

- The **Details**, **Resync** and **Resync All** buttons and the **Details** and **Resync** entries of the menu of a row wear the icons of the app (the new `refresh`, a circular arrow, for the resync); with a KubeScope that does not have an icon they show without it by @danilogco

## [1.3.0] - 2026-11-25

### Added

- The manifest says the newest KubeScope the extension works with (`max_app`, 3.0.0), so a KubeScope newer than that neither installs nor offers it, and keeps the version made for it by @danilogco

## [1.2.0] - 2026-11-25

### Changed

- The extension imports nothing from `PySide6`, in its code or in its tests: its page is a plain object that holds its widget, and every widget, timer, icon, text and test helper comes from the SDK (`ctx.ui.components`, `translate`) by @danilogco
- The page is built with the elements of the app, through `ctx.ui.components` (SDK 1.12 and KubeScope 2.9): its table, the sorting by a click on a header, the badges, the buttons, the search box and the selects and fields, so it has no copy of them by @danilogco

## [1.1.1] - 2026-11-25

### Fixed

- The badges of the table are as wide as their column, so they line up, and a text that does not fit is cut with an ellipsis by @danilogco

## [1.1.0] - 2026-11-24

### Fixed

- **Resync** and **Resync All** are out of sight while the app is read-only, and come back with the write mode by @danilogco

### Added

- A click on the header of a list sorts it, and a second one reverses it, by what the cells mean (ages, numbers, versions), as the lists of the app do; it needs the SDK 1.8 by @danilogco

## [1.0.0] - 2026-11-23

### Added

- A **Custom Resources** section in the side menu, the way Lens has it: a **Definitions** page with the CRDs of the cluster and, for each API group, a page for each of its kinds by @danilogco
- The list of a kind has the columns its CRD asks for (the printer columns), a namespace filter, a search over every column and **Details**, which shows the object by @danilogco
- The lists have no namespace column, like the Pods: the filter has it by @danilogco
- Right-clicking a row of any list offers **Details** (and **Resync** on an ExternalSecret, in the write mode) by @danilogco
- The refresh interval of an ExternalSecret is said like the ages of the lists ("1d", not "24h0m0s") by @danilogco
- After a **Resync** the page says it is waiting for the operator and reads the cluster again a few times, so the new status shows by @danilogco
- The ExternalSecrets of the External Secrets Operator show how their last sync went (a badge, the reason, how long ago and the refresh interval) with a **Resync** button for the one selected and a **Resync All** for the ones shown, both only in the write mode and after a confirmation by @danilogco
- The menu looks for the definitions again, every few seconds, while the app has no context yet or a read failed, so it is not left empty after a restart by @danilogco
- The menu is built again when the context or the definitions change, and a list reads again every 30 seconds while it is open by @danilogco

[Unreleased]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/dcotecnologia/kubescope-ext-custom-resources/releases/tag/v1.0.0
