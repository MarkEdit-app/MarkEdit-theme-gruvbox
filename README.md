# MarkEdit-theme-gruvbox

[Gruvbox](https://github.com/morhetz/gruvbox) Light and Dark for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit).

- [CSS theme](dist/markedit-theme-gruvbox.css) for **MarkEdit v1.38.0+**, following the editor window's appearance and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-gruvbox.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="Gruvbox Light" src="https://github.com/user-attachments/assets/a71bf7e7-dfc6-4523-a4d4-789204233eb7" /> <img width="344" title="Gruvbox Dark" src="https://github.com/user-attachments/assets/5943a526-9391-49f6-8e68-c75ba49f7210" />

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-gruvbox).

Fresh CSS installations and switching between CSS themes do not require restarting. After a JavaScript-to-CSS migration, restart MarkEdit and choose Gruvbox under **Settings > Editor**. Legacy theme choices and settings are not transferred automatically.

## Settings

The CSS theme uses MarkEdit's Light Theme and Dark Theme settings.

The following configuration applies **only to the legacy JavaScript build**. In [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#advanced-settings), its defaults are:

```json
{
  "extension.markeditThemeGruvbox": {
    "enabledMode": "both"
  }
}
```

- `enabledMode`: Enabled color scheme (`both`, `light`, `dark`, or `none` to disable).

For legacy color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization).

## Development

The [CSS stylesheet](dist/markedit-theme-gruvbox.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palettes and syntax colors are adapted from [cm6-themes](https://github.com/craftzdog/cm6-themes), using `cm6-theme-gruvbox-light` and `cm6-theme-gruvbox-dark` v0.2.0. The CSS retains this port's orange inline-code accent. Attribution and the MIT license are included in the stylesheet.
