# mailspring-tokyonight

A [Tokyo Night](https://github.com/folke/tokyonight.nvim) theme for the [Mailspring](https://getmailspring.com/) email client, built for Mailspring 2.0.

Based on Mailspring 2.0's built-in **Nightfall** theme, recolored with the Tokyo Night Night palette:

- Backgrounds `#1a1b26` / `#16161e`, elevated surfaces `#1f2335` / `#24283b`
- Foreground `#c0caf5`, muted `#565f89`
- Accent blue `#7aa2f7`, purple `#bb9af7`, green `#9ece6a`, red `#f7768e`, orange `#ff9e64`, yellow `#e0af68`, cyan `#7dcfff`
- Colored sidebar, toolbar and nav-rail icons
- Styled Linux window controls (close / minimize / maximize) in Tokyo Night colors

![Tokyo Night for Mailspring](screenshot.png)

## Installation

### From Mailspring

1. Clone or download this repository.
   ```sh
   git clone https://github.com/dennybaa/mailspring-tokyonight.git
   ```
2. Open Mailspring and click the hamburger menu in the top-right.
3. Choose **Install Theme...** and select the `mailspring-tokyonight` folder.
4. Open **Preferences → Appearance** and select **Tokyo Night**.
   If you use Automatic mode, set both the light and dark theme to **Tokyo Night**.
5. Restart Mailspring if the theme does not appear immediately.

### Manual installation

Copy the repository into your Mailspring packages directory, keeping the folder name `mailspring-tokyonight`:

| OS | Path |
| --- | --- |
| Linux | `~/.config/Mailspring/packages/mailspring-tokyonight` |
| macOS | `~/Library/Application Support/Mailspring/packages/mailspring-tokyonight` |
| Windows | `%APPDATA%\Mailspring\packages\mailspring-tokyonight` |

```sh
# Linux example
cp -r mailspring-tokyonight ~/.config/Mailspring/packages/
```

Restart Mailspring, then select **Tokyo Night** in **Preferences → Appearance**.

## Uninstall

Switch to another theme in **Preferences → Appearance**, then delete the `mailspring-tokyonight` folder from your Mailspring packages directory.

## Theme contents

```
package.json            Mailspring theme metadata
screenshot.png          Theme preview
styles/
  index.less            Entry point and Mailspring 2.0 overrides
  ui-variables.less     Palette and Mailspring dark base variables
  sky-frame.less        Window surfaces, toolbar, nav rail and content cards
  sky-icons.less        Colored sidebar, toolbar, composer and inline SVG icons
  sky-icon-paths.less   SVG geometry for the redrawn icons
  sky-sidebar.less      Left sidebar styling
  sky-side-panel.less   Right sidebar and calendar/contact panels
  sky-content.less      Thread list, calendar and button styling
  sky-preview.less      Theme picker preview
  theme-colors.less     Theme picker colors
```

## Customizing

- Palette: edit the Tokyo Night overrides in `styles/ui-variables.less` (`@hue-*`, `@background-*`, `@accent-primary`, `@new-color`).
- Icon colors: edit the `.redraw(...)` and `.tint(...)` mappings in `styles/sky-icons.less`.
- Icon shapes: edit the path data in `styles/sky-icon-paths.less`.
- Window controls: edit the `body.platform-linux .toolbar-window-controls` block at the end of `styles/index.less`.

After editing an active theme, reload it from the developer console:

```js
AppEnv.themes.setActiveTheme('ui-light');
AppEnv.themes.setActiveTheme('mailspring-tokyonight');
```

## Compatibility

Built and tested against Mailspring **2.0.3** on Linux. It relies on Mailspring 2.0's theme variables and Nightfall/Daybreak styles, so older Mailspring releases are not supported.

## License

GPL-3.0. Portions are derived from Mailspring's built-in `ui-nightfall`, `ui-daybreak` and `ui-dark` themes, which are distributed under the GPL-3.0. See [LICENSE](LICENSE).
