# Changelog

All notable changes to `@iyulab/desktop-patterns` are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) (while the version is `0.x`, a minor
release may change the API). Releases up to 0.6.0 are recorded in the git history.

## [Unreleased]

## [0.13.2] - 2026-12-09

### Changed

- Takes `@iyulab/desktop-compact` 0.18 as a peer too (`^0.15.1 || ^0.16.0 || ^0.17.0 || ^0.18.0`), and is developed and tested against it.
- Development only: refreshed the transitive test-runner packages with published advisories (`cross-spawn`, `ws`) within their ranges. The published package and its dependencies are unchanged.

## [0.13.1] - 2026-12-04

### Changed

- Takes `@iyulab/desktop-compact` 0.17 as a peer too (`^0.15.1 || ^0.16.0 || ^0.17.0`).
- Development only: refreshed the transitive test-runner packages that `npm audit` flagged as fixable within their ranges (`qs`, `zod`, and a few more). The published package and its dependencies are unchanged.

## [0.13.0] - 2026-11-01

### Added

- `dp-tab-strip` (`@iyulab/desktop-patterns/tab-strip`): a strip of document tabs — the container only. It draws the tabs
  (`items`: `id`, `label`, `pinned`, `dirty`, `closable`), marks `active-id`, and reports what the user did
  (`dp-tab-select`, `dp-tab-close`, `dp-tab-pin`) without changing its own state; the host decides what a tab opens, what
  closing means and whether to ask about unsaved changes. Keyboard: roving tab stop, arrows/Home/End select, Delete closes.
  Pointer: click selects, the close button or middle-click closes, double-click toggles pin. No built-in strings — the
  accessible names come from `label` and `close-label`.

## [0.12.2] - 2026-10-24

### Changed

- The peer range admits desktop-compact 0.16 (`^0.15.1 || ^0.16.0`); the components are unchanged and pass their
  tests against it.

## [0.12.1] - 2026-10-23

### Changed

- The shortcut overlay takes `setModalOpen` from `@iyulab/desktop-compact/modal`, so the overlay no longer brings
  every desktop-compact component along. Needs desktop-compact 0.15.1 (the peer range rises to `^0.15.1`).

## [0.12.0] - 2026-10-23

### Added

- `dp-shortcut-overlay` counts as a modal while open for desktop-compact's `isModalOpen()` (0.15.0), so an app that keeps
  its shortcuts quiet while a dialog is open keeps them quiet under the panel too.

### Changed

- Needs `@iyulab/desktop-compact` 0.15 (peer `^0.15.0`, was `^0.2.0` … `^0.14.0`): the overlay registers with its
  `setModalOpen`. An app on an older desktop-compact moves to 0.15 with this version.
- The README's drag-region section no longer names one runtime as the owner of the mapping: it is
  the platform adapter layer's job, shown for runtimes that honour CSS `app-region` and described
  for runtimes that start a window drag from an event or a marker.
- The `guard` script checks platform neutrality only (development only — not part of the package).
  Its other token list was specific to one consumer; a list of names to keep out of a public
  repository publishes them once it is committed there.

## [0.11.2] - 2026-10-14

### Changed

- Accepts `@iyulab/desktop-compact` 0.14 as its peer (develops against it).

## [0.11.1] - 2026-10-13

### Changed

- Accepts `@iyulab/desktop-compact` 0.13 as its peer (develops against it).

## [0.11.0] - 2026-10-12

### Added

- `dp-shell`: `mainElement` — the box that scrolls the main content. The shell holds the window's height, so the
  document never scrolls; code that saves and restores where the user was reading (a router's scroll restoration)
  reads and writes this box's `scrollTop`. It sits in the shadow root, so this is the supported way to reach it.

## [0.10.1] - 2026-10-07

### Fixed

- `dp-sidebar`: the group disclosure caret no longer turns with an animation when the user prefers reduced motion
  (`prefers-reduced-motion: reduce`) — it takes its new angle at once.

## [0.10.0] - 2026-10-07

### Added

- `dp-sidebar` toggle actions: a bottom action with `pressed` (`SidebarAction.pressed`) is a setting it turns on
  and off. The button carries `aria-pressed`, and when on it gets a quiet ground and an accent icon
  (`--dp-sidebar-pressed-bg`, `--dp-sidebar-pressed-icon-color`), visible in the collapsed rail too and distinct
  from the current page's marker. A setting such as a dense or touch mode no longer has to rename itself
  "turn on / turn off" to show its state. The consumer owns the value: change it on `dp-sidebar-action` and pass
  `bottomItems` again. `bottomItems` is now typed `SidebarAction[]` (a `SidebarItem` still fits).

## [0.9.0] - 2026-10-06

### Added

- Accepts `@iyulab/desktop-compact` 0.12 as its peer.
- `dp-list-detail` `list-collapsed` (`listCollapsed`): at desktop width, folds the list away and gives the item
  the whole width — for reading a wide table. The consumer owns it, with a control that brings the list back.
  Below desktop width it changes nothing; `detail-open` still picks the one pane shown.

### Changed

- `dp-sidebar`: a group without an `icon` reads as a section heading over its items — smaller and quieter than
  they are (`--dp-sidebar-group-size`, default `--dc-font-size-xs`), with no empty icon box, its label flush with
  the items' icons, and its items at the rail's own indent. Before, the heading sat after an empty icon box and its
  items one step further in, so the heading looked indented past its items. A group with an icon keeps reading as
  a parent item with its items one step in.

## [0.8.0] - 2026-10-03

### Added

- `dp-sidebar` `pinnedItems`: places kept at the foot of the rail, inside the navigation landmark and below the
  scrolling list. They select and show as the current page like any other item; `bottomItems` stay actions. A
  settings or help page placed among the bottom actions had no current-page mark while it was shown.

### Fixed

- `dp-page-header` squeezed its heading toward nothing when the actions were wide — a few form fields in the
  `actions` slot left the heading a column one letter wide. The heading now keeps a readable width (about 20em)
  and actions that do not fit beside it wrap under it, at any width rather than only below 480px.

### Changed

- Development: `tsc` (and `npm run typecheck`) is TypeScript 7, installed as `@typescript/native`; `typescript`
  resolves to `@typescript/typescript6`, whose compiler API the declaration build reads. The published files are
  unchanged.

## [0.7.2] - 2026-10-03

### Fixed

- Printing a page laid out in `dp-shell` printed only what fitted in the window: the shell, `dp-list-detail` and a
  `fill` `dp-page` held their content to the window's height. On paper the shell now drops its sidebar and toolbar,
  `dp-list-detail` prints only the item picked, and every scrolling region runs on across pages.

## [0.7.1] - 2026-10-02

### Changed

- The `@iyulab/desktop-compact` peer range takes 0.11.

### Fixed

- `dp-sidebar` shows its header label as given: it no longer turns it to capitals, which changed a name the app put
  there (a folder's or a person's) into a different spelling.

## [0.7.0] - 2026-10-01

### Added

- `dp-page-header`: eyebrow, heading (`<h2>`), description and actions, ruled off below; reads the `--dc-page-*` role tokens

### Changed

- `dp-sidebar` reads `--dp-sidebar-bg`, `--dp-sidebar-item-size`, and `--dc-selection-bg` / `--dc-indicator-color` for the active item; defaults keep its look. The two `--dp-sidebar-*` tokens are declared in `tokens.css` with `@property` (no value at `:root`), so a subtree override of `--dc-color-surface` / `--dc-font-size-sm` still reaches the sidebar

## [0.6.2] - 2026-10-01

### Changed

- The shortcut overlay's key caps read the `--dc-font-mono` token, so an app's fixed-width font applies there too.

## [0.6.1] - 2026-10-01

### Changed

- The peer range of `@iyulab/desktop-compact` takes 0.9 as well.
