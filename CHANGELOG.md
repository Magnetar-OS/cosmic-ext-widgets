# Changelog

All notable changes to this crate are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crate
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

It is consumed by git tag, so each version below is a tag of that name.

## [Unreleased]

## [1.3.5] - 2026-12-26

### Changed

- The minimum supported Rust version is 1.101.0, raised from 1.100.1. The
  pinned toolchain and `rust-version` move together.
- The lockfile builds against libcosmic `ea55b48` and the latest compatible
  releases.

## [1.3.4] - 2026-12-16

### Changed

- The lockfile builds against libcosmic `b3ce212`, where `Application::nav_bar`
  returns an `Element` rather than an `Option`. The `SidebarState` docs and the
  `sidebar` example show the new form: an absent sidebar becomes an empty
  space. The example's condensed toggle uses `Core::nav_bar_toggle`, since
  `nav_bar_toggle_condensed` is gone.
- `unicode-segmentation` is required at 1.14.

## [1.3.3] - 2026-11-28

### Changed

- The minimum supported Rust version is 1.100.1, raised from 1.100.0. The
  pinned toolchain and `rust-version` move together.
- The lockfile builds against libcosmic `009fb9d` and the latest compatible
  releases.

## [1.3.2] - 2026-11-21

### Changed

- The minimum supported Rust version is 1.100.0, raised from 1.99.1. The pinned
  toolchain and `rust-version` move together.
- The lockfile builds against libcosmic `be7937d` and the latest compatible
  releases.

## [1.3.1] - 2026-11-01

### Fixed

- A rail whose items overflow embeds its scrollbar beside them instead of
  floating it over their right edge. The rail is 16px wider only while it
  scrolls.

## [1.3.0] - 2026-11-01

### Added

- `search_field`: libcosmic's `search_input` with a clear button that is
  there only while the field has text, as a close mark in a small box held
  off the pill's right edge. `on_clear` attaches a backspace glyph in a 32px
  box to every field, empty or not.

## [1.2.0] - 2026-11-01

### Added

- `header_button` / `HeaderButton`: an icon button for the header bar with
  libcosmic's window-control size (a 16px icon, 8px padding), a tooltip below
  it and its label as the accessible name. `button::icon` pads by the
  density's `space_xxs`, so at Spacious density it is 40px tall and the
  header bar's 32px row cuts off its top.

### Changed

- The minimum supported Rust version is 1.99.1, raised from 1.99.0. The pinned
  toolchain and `rust-version` move together.

## [1.1.0] - 2026-10-06

### Added

- With the `a11y` feature (default), a `Reveal` that has settled open returns
  its content's accessibility nodes, so what is inside a `reveal` — a sidebar
  drawn through `SidebarState` included — is no longer missing from the
  accessibility tree the widgets build. Closed or mid-slide it returns none,
  the same condition under which it withholds focus and input. The feature
  now depends on `iced_accessibility`, named by libcosmic's git URL so that it
  is the copy libcosmic itself builds against.

### Changed

- The minimum supported Rust version is 1.99.0, raised from 1.98.1. The pinned
  toolchain and `rust-version` move together, so the crate no longer builds
  on an older compiler.

## [1.0.1] - 2026-09-29

### Fixed

- `rail` and `nav_rail` stay as narrow as their widest item when a child is
  `Fill` wide. An entry with `divider_above`, or a full-width header or
  footer, used to make the rail claim the whole window row.
- A `SidebarState` created in `Mode::Hidden` now slides in the first time it
  is shown, instead of appearing at full width in one frame.
- Focus and scroll operations no longer reach a `Reveal`'s content while it
  is still sliding open. Focus could land on content whose keyboard input the
  widget was still holding back, so the first keys typed were lost.
- `nav_rail` shows the first whole character of an entry without an icon.
  A flag, emoji sequence or accented letter written with a combining mark
  used to be cut to its first code point.
- The README's integration and `examples/sidebar.rs` keep libcosmic's
  nav-bar state in step with the sidebar: shown-at-all lives in
  `core.nav_bar_active()` and the mode is derived from it. Following the old
  instructions, a hidden sidebar left the main content flush against the
  window edge and a condensed window padded it twice. The README's expanded
  nav bar is also `Shrink` wide and capped at 280 px, as libcosmic's own is;
  as written before, it claimed the whole row.

### Changed

- `Reveal::duration` and `Reveal::easing` take effect when changed on a live
  widget, from its next slide. They used to be read only when the widget was
  first created. A slide already running finishes with the timing it started
  with.
- The crate is marked `publish = false`: it builds on libcosmic, which is only
  published as a git repository, so crates.io cannot take it.

## [1.0.0] - 2026-09-10

### Added

- `reveal` / `Reveal`: animates its content's width or height between zero
  and its natural size, along any of the four edges (`Edge`). The slide is
  interruptible, clipped rather than reflowed, driven from the widget tree's
  own clock, and reports `on_closed` once the content has settled hidden.
- `rail`, `rail_item` and `nav_rail`: an icon-only nav bar on libcosmic's
  nav-bar surface, with tooltips, pinned `header`/`footer`, and `nav_rail`
  reading the same `nav_bar::Model` as the stock nav bar (icons, active,
  disabled, dividers, `on_context`).
- `SidebarState` and `Mode`: a sidebar with expanded, rail and hidden widths
  in libcosmic's nav-bar slot, animated between them and dropped from the
  tree once hidden.
- `a11y` feature (default): the rail's icon-only buttons carry their label as
  their accessible name.
- `examples/sidebar.rs`: a window that runs the three widths.

[Unreleased]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/Magnetar-OS/cosmic-ext-widgets/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Magnetar-OS/cosmic-ext-widgets/releases/tag/v1.0.0
