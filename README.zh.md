# Vault Color Icon

[English](README.md) | **简体中文**

给每个 Obsidian vault 一个专属颜色的窗口 / 任务栏图标。同时打开多个库时，不用点开窗口，扫一眼任务栏就能分清哪个是哪个。

![设置界面](docs/settings.png)

## 功能

- **每个 vault 独立配色**：颜色保存在各自 vault 的 `.obsidian/plugins/vault-color-icon/data.json` 里，互不影响。
- **10 个预设颜色**：Purple、Sky Blue、Ocean Blue、Teal、Emerald、Lemon Yellow、Orange、Crimson、Rose Pink、Graphite。
- **自定义任意颜色**：在设置页用调色器挑选，或输入十六进制色值（如 `#5FADDD`）。
- **整枚宝石变色**：以 Obsidian 原始宝石图标为底，按所选颜色做 HSV 重新着色，保留原本的渐变与高光质感，不是只加一个小角标。
- **立即生效**：在设置页点选颜色后，当前 vault 的窗口（含它的设置等附属窗口）立即换色，无需重启。
- **按需生成 + 缓存**：`icon.ico` 只在颜色变化、文件缺失或插件升级后重建；颜色没变且 `icon.ico` 已存在时直接复用，只调用 `setIcon`。
- **完全本地**：不联网、不读取笔记内容；图标全部在本地生成。

## 效果

| 预设 | 颜色 |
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

![调色板](docs/palette.png)

## 安装

适用于 Obsidian 桌面版（`minAppVersion: 1.5.0`，`isDesktopOnly: true`）。Windows 任务栏效果经过实测；macOS / Linux 未测试。

> 每个想变色的 vault 都需要单独安装一次，并各自选择颜色。

### 方式一：下载 Release（推荐）

1. 打开 [最新 Release](https://github.com/bensgith/obsidian-vault-icon/releases/latest)。
2. 下载 `vault-color-icon-2.0.1.zip` 并解压；也可以直接下载 Release 里的 `main.js`、`manifest.json`、`styles.css`、`versions.json` 四个文件。
3. 把 `vault-color-icon` 文件夹放到目标 vault 的 `.obsidian/plugins/` 下：

   ```text
   <你的 vault>/.obsidian/plugins/vault-color-icon/
   ├── main.js
   ├── manifest.json
   ├── styles.css
   └── versions.json
   ```

4. 重启 Obsidian（或重新加载），进入 设置 → 第三方插件，关闭受限模式，启用 **Vault Color Icon**。
5. 在该 vault 的设置侧栏点击 **Vault Color Icon**，选择想要的颜色。

### 方式二：克隆仓库

```bash
git clone https://github.com/bensgith/obsidian-vault-icon.git "<你的 vault>/.obsidian/plugins/vault-color-icon"
```

然后在 Obsidian 中启用插件即可；`icon.ico` 会在首次加载时自动生成在插件目录里。

## 使用

- **Preset colors**：点击色块立即换色并保存；当前颜色右上角有 ✓ 标记。
- **Custom color**：设置页底部「Custom color」区域，可直接在调色器里选色，或在右侧输入 `#RRGGBB` 后回车。
- **恢复默认**：选「Purple」即可。
- 停用插件后当前会话图标不会立刻复原，重启 Obsidian 或重新加载后恢复默认。

## 工作原理

1. 插件内嵌一张 512×512 的 Obsidian 宝石 PNG（base64 data URL）。
2. 根据所选颜色的 HSV：色相平移，饱和度 / 明度按原图均值等比缩放，在 Canvas 中重新着色，保持原有明暗层次。
3. 用 `nativeImage` 缩放到 16 / 20 / 24 / 32 / 40 / 48 / 64 / 96 / 128 / 256 多个尺寸，打包成多尺寸 `.ico`，写入插件目录的 `icon.ico`。
4. 通过 Electron 的 `BrowserWindow.setIcon()` 应用到该 vault 的窗口（含同 vault 的设置窗口）。
5. 颜色设置通过 Obsidian 的 `saveData()` 保存到本 vault 的插件 `data.json`，同时记录 `iconColor`（`icon.ico` 对应的颜色）和 `iconRevision`（图标生成规则版本）。
6. 每次加载插件时先检查：`data.json` 里的 `color` 与 `iconColor` 相同、`iconRevision` 与当前版本相同且 `icon.ico` 存在，就直接 `setIcon(icon.ico)`；否则才重新着色并重写 `icon.ico`。

## 隐私

- 不联网、不读取笔记内容、不收集任何数据。
- 运行时只会在插件目录写入两个本地文件：`icon.ico`（生成的图标）和 `data.json`（颜色设置与缓存元信息）。

## 目录结构

```text
vault-color-icon/
├── main.js          # 插件本体（内嵌基础图标，无需构建步骤）
├── manifest.json    # 插件清单
├── styles.css       # 设置页样式
├── versions.json    # 版本映射
├── docs/            # README 截图
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## 说明

- 这是一个非官方插件，不在 Obsidian 社区插件市场里，也没有自动更新；升级时覆盖 `main.js` 等文件后重载插件即可，`data.json` 中的颜色设置会保留。
- 图标基于 Obsidian 应用图标重新着色，Obsidian 名称与图标归 Obsidian 所有；本插件与 Obsidian 官方无关。
- 若想在多个 vault 批量使用：把 `vault-color-icon` 文件夹复制到各 vault 的 `.obsidian/plugins/`，并在该 vault 的 `.obsidian/community-plugins.json` 数组中加入 `"vault-color-icon"`（或启用后由 Obsidian 自动写入）。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## License

[MIT](LICENSE)
