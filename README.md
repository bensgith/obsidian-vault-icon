# Vault Color Icon

**English** | [简体中文](README.zh.md)

Give each Obsidian vault its own color for its window and taskbar icon. When you have several vaults open at once, you can tell them apart at a glance in the taskbar without switching to each window.

![Settings screen](docs/settings.png)

## Features

- **Per-vault colors**: Each vault's color is stored in its own `.obsidian/plugins/vault-color-icon/data.json`, so vaults do not affect one another.
- **10 preset colors**: Purple, Sky Blue, Ocean Blue, Teal, Emerald, Lemon Yellow, Orange, Crimson, Rose Pink, Graphite.
- **Any custom color**: Pick one with the color picker on the settings page, or enter a hex value (for example, `#5FADDD`).
- **Recolors the whole gem**: Uses Obsidian's original gem icon as the base and applies HSV recoloring for the selected color, preserving the original gradients and glossy highlights rather than adding just a small badge.
- **Immediate effect**: After you choose a color on the settings page, the current vault's windows (including its Settings and other auxiliary windows) change color immediately, with no restart required.
- **Generated on demand and cached**: `icon.ico` is rebuilt only when the color changes, the file is missing, or the plugin is upgraded; when the color is unchanged and `icon.ico` exists, it is reused as-is and only `setIcon` is called.
- **Fully local**: No network access and no reading of note contents; all icons are generated locally.

## Palette

| Preset | Color |
| --- | --- |
| Purple | `#926CDD` |
| Sky Blue | `#5FADDD` |
| Ocean Blue | `#4F7FE8` |
| Teal | `#45D1C6` |
| Emerald | `#62DD98` |
| Lemon Yellow | `#E9D05D` |
| Orange | `#E28F5E` |
| Crimson | `#DD6473` |
| Rose Pink | `#E86FB0` |
| Graphite | `#9AA3AE` |

![Palette](docs/palette.png)

## Installation

Works with Obsidian desktop (`minAppVersion: 1.5.0`, `isDesktopOnly: true`). The taskbar effect has been tested on Windows; macOS and Linux are untested.

> Each vault you want to recolor needs its own installation and its own color selection.

### Option 1: Download a release (recommended)

1. Open the [latest release](https://github.com/bensgith/obsidian-vault-icon/releases/latest).
2. Download and extract `vault-color-icon-2.0.1.zip`; alternatively, download the four files `main.js`, `manifest.json`, `styles.css`, and `versions.json` directly from the release.
3. Place the `vault-color-icon` folder under the target vault's `.obsidian/plugins/`:

   ```text
   <your vault>/.obsidian/plugins/vault-color-icon/
   ├── main.js
   ├── manifest.json
   ├── styles.css
   └── versions.json
   ```

4. Restart Obsidian (or reload it), go to Settings → Community plugins, turn off Restricted mode, and enable **Vault Color Icon**.
5. In that vault's settings sidebar, click **Vault Color Icon** and choose the color you want.

### Option 2: Clone the repository

```bash
git clone https://github.com/bensgith/obsidian-vault-icon.git "<your vault>/.obsidian/plugins/vault-color-icon"
```

Then enable the plugin in Obsidian; `icon.ico` is generated automatically in the plugin folder on first load.

## Usage

- **Preset colors**: Click a swatch to change the color and save it immediately; the current color has a ✓ mark in its top-right corner.
- **Custom color**: In the **Custom color** section at the bottom of the settings page, either pick a color in the picker or enter `#RRGGBB` on the right and press Enter.
- **Restore the default**: Select **Purple**.
- After the plugin is disabled, the icon in the current session does not revert immediately; restart or reload Obsidian to restore the default.

## How it works

1. The plugin embeds a 512×512 PNG of the Obsidian gem (a base64 data URL).
2. Using the selected color's HSV: the hue is shifted, saturation and value are scaled relative to the original image's averages, and the icon is recolored on a Canvas while preserving the original light and dark layers.
3. `nativeImage` scales it to 16 / 20 / 24 / 32 / 40 / 48 / 64 / 96 / 128 / 256, packs the sizes into a multi-size `.ico`, and writes `icon.ico` to the plugin folder.
4. Electron's `BrowserWindow.setIcon()` applies it to that vault's windows (including the Settings window for the same vault).
5. Color settings are saved with Obsidian's `saveData()` to this vault's plugin `data.json`, along with `iconColor` (the color `icon.ico` corresponds to) and `iconRevision` (the icon generation rule version).
6. Each time the plugin loads, it first checks whether `color` matches `iconColor` in `data.json`, `iconRevision` matches the current version, and `icon.ico` exists; if so, it calls `setIcon(icon.ico)` directly. Otherwise, it recolors and rewrites `icon.ico`.

## Privacy

- No network access, no reading of note contents, and no data collection.
- At runtime, it writes only two local files to the plugin folder: `icon.ico` (the generated icon) and `data.json` (color settings and cache metadata).

## Directory structure

```text
vault-color-icon/
├── main.js          # Plugin code (base icon embedded; no build step required)
├── manifest.json    # Plugin manifest
├── styles.css       # Settings page styles
├── versions.json    # Version mapping
├── docs/            # README screenshots
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Notes

- This is an unofficial plugin. It is not in the Obsidian community plugin marketplace and has no auto-updates. To upgrade, overwrite `main.js` and the other files and reload the plugin; the color setting in `data.json` is preserved.
- The icon is recolored from the Obsidian app icon. The Obsidian name and icon belong to Obsidian; this plugin is not affiliated with Obsidian.
- To use it across multiple vaults in bulk: copy the `vault-color-icon` folder into each vault's `.obsidian/plugins/`, and add `"vault-color-icon"` to that vault's `.obsidian/community-plugins.json` array (or let Obsidian write it automatically after you enable the plugin).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
