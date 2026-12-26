# Changelog

All notable changes to the Plugin Manager. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The README and the manual say how to install the plugin with Homebrew on macOS.

## [1.0.0] - 2026-12-24

The first public, stable release, made for OxiGuitar 1.0. The versions before it were for testers and aren't supported.

### Changed

- Built on OxiGuitar's v1.0.0 SDK.
- The special message for plugin files that aren't archives is gone.

## [0.4.1] - 2026-12-20

### Changed

- **The SDK is at OxiGuitar's tag `v0.29.3`**, every crate of it on the same tag. Dependabot no longer proposes these crates: it moved them one at a time, which can't build.
- the manifest asks for plugin interface 3.3 (from 3.0). The README and the manual's Requirements say OxiGuitar 0.29 or later, without the notes on what older releases of the plugin needed; the Cargo.toml comments no longer tell the SDK's history. Dependencies updated in Cargo.lock.
- Fewer needless copies: clones the compiler doesn't need, and conversions that only cloned, are gone; the views' Slint file no longer names an old interface version.

### Security

- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650): a JSON value from untrusted input could overflow the stack, and a `RawValue` read from a map skipped validation.
- **serde 1.0.230**: the version we used (serde 1.0.229, with serde_core and serde_derive) was yanked from crates.io.

## [0.4.0] - 2026-11-29

### Changed

- **Plugin interface 3.0** (mateusrdp/oxiguitar#358): the manifest asks for `"3.0"` and the SDK is at its tag, `v0.25.0`. Interface 3.0 keeps one version of every message and nothing for older plugins. Its tool takes the options `Tool::run` now gets (it has none). It needs OxiGuitar 0.25 or later, which no longer loads plugins built for interface 2.

## [0.3.0] - 2026-11-29

### Changed

- **Plugin interface 2.0** (mateusrdp/oxiguitar#346): the manifest asks for `"2.0"` and the SDK is at the tag `v0.24.0`. Interface 2.0 is 1.16 without the plugin UI OxiGuitar drew itself; nothing else changes for this plugin. It needs OxiGuitar 0.24 or later, which no longer loads plugins built for interface 1.

### Added

- **A plugin OxiGuitar can't load isn't installed**: a file you add, or a release's file for an install or an update, built for another major version of the plugin interface than OxiGuitar's says so (a plugin built for interface 1 "needs a release built for 2"; one built for a later one asks you to update OxiGuitar) and is left where it was.

## [0.2.0] - 2026-11-25

### Changed

- **Plugin files are archives** (mateusrdp/oxiguitar#347, plugin interface 1.16). The Plugin Manager reads a plugin file's manifest and library from the archive without unpacking it, and says when a file is of the format before OxiGuitar 0.23. Its own file is packed that way (`build-oxp.sh`), with `ui/manager.slint` beside the library, which the manifest names (`ui`). It needs the OxiGuitar after 0.22.0; the SDK is at OxiGuitar v0.23.0.
- **Update goes where OxiGuitar looks**: OxiGuitar now uses the copy in the folder it searches last, whatever the versions (beside the program, then yours, then the system's), so an update is written where the copy in use is when the plugin may write there (your folder, or beside a portable copy), and into your folder otherwise; when a copy inside an AppImage or the macOS app stays in use, the window says so.
- `scripts/test-all.py` 1.1.0, as in every repository.

## [0.1.0] - 2026-11-24

### Added

- **The Plugin Manager** (mateusrdp/oxiguitar#344): Plugins → Plugin Manager… opens its window, **Add…** at the top, **Close** at the bottom, and in between every plugin file OxiGuitar found, every copy of a plugin on its own line with its name, version and path. A `!` before a name marks a plugin that can reach the network, told from the system functions its file imports. Each time it opens it asks GitHub for the newest release of every plugin whose homepage is a GitHub repository (pre-releases included) and offers **Update to …** when one is newer than every copy: the release's file for this system, checked against its SHA256SUMS, goes into your plugin folder and replaces your older copies there. **Add…** copies a `.oxp` you choose there; the **red X** deletes a copy after asking, and is greyed out for a copy in a system folder. Changes are used when OxiGuitar starts again. The window is a Slint file OxiGuitar shows with its own widgets and style (plugin interface 1.15, mateusrdp/oxiguitar#346).
