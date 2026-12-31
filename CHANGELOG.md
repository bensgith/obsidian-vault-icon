# Changelog

## Unreleased

### Fixed

- Window icon application no longer relies on a single `require("@electron/remote")` path: several Electron remote resolution routes are tried in order, and if none is available the user gets a one-time Notice while color settings and icon caching keep working.
- Same-vault window matching now parses the window title (stripping the trailing ` - Obsidian` app suffix, including an optional version such as ` - Obsidian 1.16.2`) and compares the vault name exactly instead of substring matching, so vaults whose names are suffixes of others (e.g. `Work` vs `My Work`) no longer receive the wrong icon.
- Color settings are now persisted only after `icon.ico` is generated and applied, with in-memory state rolled back and the existing Notice shown if generation fails; settings writes are serialized and gated on the latest applied task, so rapid color switches always end with the last color in `data.json` and cache hits do not write again.
- Icon cache validation is now strict: `data.json` records `iconSize` and a sha256 `iconHash` of the generated `icon.ico`, and a cached file is reused only when its size, hash, and ICO structure (header, entry count/dimensions, bounds, PNG payloads, total length) all validate. Truncated, corrupted, or mismatched files, and settings from older versions without the new fields, trigger a one-time rebuild and metadata update instead of being trusted.

## 2.0.1 — 2026-12-31

### Added

- Icon cache: `data.json` now stores `iconColor` and `iconRevision`. When the configured color is unchanged, the icon generator revision matches, and `icon.ico` exists, the plugin skips Canvas recoloring and ICO writing, and only calls `setIcon()` on the existing file.

### Changed

- Upgrading from 2.0.0 rebuilds `icon.ico` once so the cache metadata is initialized; subsequent loads reuse the file.

## 2.0.0 — 2026-12-31

### Added

- Settings tab with a live icon preview, 10 preset colors, and a custom color picker / hex input.
- Runtime icon generation: embedded base image, Canvas recolor, multi-size ICO writer, and `BrowserWindow.setIcon()` application.
- Per-vault color stored in the plugin's `data.json`.

## 1.0.0 — 2026-12-31

- Initial local prototype that generated a colored `icon.ico` for each vault.
