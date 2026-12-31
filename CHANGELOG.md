# Changelog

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
