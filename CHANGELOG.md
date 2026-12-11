# Changelog

All notable changes to `@nobs/ui`. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-11

### Fixed

- `Tabs`: the selected underline on the tab's bottom edge in the sim, take two (0.1.1 still left
  it under the label there). The tab and its icon and label share one fixed height, the new
  `--tab-h` custom property, instead of the label stretching to 100 %, which the sim's browser
  doesn't do inside a button. To change a tab bar's height, set `--tab-h` on its tabs.
- `Popover`: drawn inside its boundary (the anchor's `data-popover-boundary` ancestor) instead of
  on `document.body`. The sim only passes clicks to a toolbar panel while the mouse is over
  its frame, so an open popover on the body swallowed every click: it could neither be used
  nor closed, and the panel seemed frozen. `container` still overrides it.

## [0.1.1] - 2026-12-11

### Fixed

- `Tab` `iconOnly`: the selected underline is exactly as wide as the icon, no longer running
  past it on the right (that run is for a label).
- `Tabs`: the selected underline sits on the tab's bottom edge in the sim too (it sat just
  under the label there): tabs have a fixed height and their content fills it explicitly.

### Changed

- `Tabs`: the selected underline is 3 px thick (was 2).

## [0.1.0] - 2026-12-09

### Added

- Extracted from Nobs SimTools (`packages/ui`, with its history) into its own repo, installed
  from git by tag. Same components and theme as SimTools v0.14.0.
