<div align="center">

# Vortex

**A colorful aerodynamics theme for Omarchy — CFD contours, dye plumes, and shock diamonds.**

![Omarchy theme](https://img.shields.io/badge/Omarchy-theme-22d3ee?style=flat-square&labelColor=0b1220)
![Mode](https://img.shields.io/badge/mode-dark-5b8dff?style=flat-square&labelColor=0b1220)
![Backgrounds](https://img.shields.io/badge/backgrounds-4-e879f9?style=flat-square&labelColor=0b1220)
![License](https://img.shields.io/github/license/lucasthalesmaxi-hub/omarchy-vortex-theme?style=flat-square&color=4ade80&labelColor=0b1220)

<img src="preview.png" alt="Vortex theme preview: desktop, bar, and terminal over a cyan and magenta flow field" width="100%">

</div>

Vortex turns the desktop into a wind tunnel. Deep navy surfaces recede like the walls of a test section while an electric-cyan accent traces the flow; the rest of the palette is a CFD pressure map — crimson, amber, green, blue, and magenta — so every terminal color has a job.

The palette follows the logic of a flow-visualization colormap: cyan for the leading edge, warm colors for high pressure, magenta for the vortex core. It is built natively from `colors.toml`, so Omarchy generates every app's colors from the same source.

## Palette

<a href="assets/palette.png"><img src="assets/palette.png" alt="Vortex color palette with hex values" width="100%"></a>

| Token | Hex | Role |
|:--|:--|:--|
| `background` | `#0B1220` | Wind-tunnel navy |
| `accent` | `#22D3EE` | Velocity streamlines, borders, highlights |
| `foreground` | `#DBE7F3` | Body text |
| `red` | `#FF5470` | High pressure, errors |
| `orange` | `#FF8A3D` | Afterburner glow |
| `yellow` | `#FFD166` | Shock diamonds |
| `green` | `#4ADE80` | Low pressure, success |
| `blue` | `#5B8DFF` | Freestream |
| `magenta` | `#E879F9` | Vortex core, keywords |

The full 25-key palette lives in [`colors.toml`](colors.toml); bright variants are tuned a step lighter for terminals and syntax highlighting.

## Wallpapers

Four backgrounds, all at least 1920×1080. Cycle them with `omarchy theme bg next` or pick one with `omarchy theme bg-switcher`.

| | |
|:--:|:--:|
| [![Contour flow field](assets/1-contour.jpg)](backgrounds/1-contour.jpg) | [![Colored dye plume](assets/2-dye-plume.jpg)](backgrounds/2-dye-plume.jpg) |
| **1 · Contour** — pressure contours wrapping a body | **2 · Dye plume** — a wake made visible |
| [![Jet exhaust with shock diamonds](assets/3-afterburner.jpg)](backgrounds/3-afterburner.jpg) | [![Flow past an obstacle](assets/4-wake.jpg)](backgrounds/4-wake.jpg) |
| **3 · Afterburner** — shock diamonds in the exhaust | **4 · Wake** — separated flow, gold on navy |

## Installation

```bash
omarchy theme install https://github.com/lucasthalesmaxi-hub/omarchy-vortex-theme
```

Then select **Vortex** in the theme switcher:

```bash
omarchy theme switcher
```

Or from the Omarchy menu: `Super + Space` → **Install** → **Style** → **Theme**, and paste the repository URL.

Once the theme is listed in the community catalog, it can also be installed by name:

```bash
omarchy theme install vortex
```

### Update and uninstall

```bash
omarchy theme update          # move a git-installed theme to its latest commit
omarchy theme remove Vortex   # remove the theme
```

## What's inside

```
colors.toml     # the entire palette — Omarchy generates all app colors from it
backgrounds/    # four wallpapers, up to 3840×2160
preview.png     # the image Omarchy shows in the theme switcher
assets/         # palette card and gallery thumbnails used by this README
```

There are no per-app overrides and nothing executable: terminals, btop, Chromium, Neovim, VS Code, Hyprland, the shell, notifications, and the lock screen are all themed by Omarchy from `colors.toml`.

## Validation

- `omarchy agent look theme` reports no problems: required keys present, contrast checks pass, backgrounds valid.
- `hyprctl configerrors` is clean.
- Body text on background is above 7:1 contrast; accent and ANSI colors are above 3:1.

## Credits

Wallpapers sourced from [Wallhaven](https://wallhaven.cc) and included for desktop use. They remain the property of their authors and are not covered by the MIT license below.

| # | Wallpaper | Author | Source |
|:--|:--|:--|:--|
| 1 | Contour | [Xebelion](https://wallhaven.cc/user/Xebelion) | [wallhaven.cc/w/1kwzgw](https://wallhaven.cc/w/1kwzgw) |
| 2 | Dye plume | [sergiucoj](https://wallhaven.cc/user/sergiucoj) | [wallhaven.cc/w/nkxgym](https://wallhaven.cc/w/nkxgym) |
| 3 | Afterburner | *uploader removed* | [wallhaven.cc/w/mdwlx9](https://wallhaven.cc/w/mdwlx9) |
| 4 | Wake | [noderunner](https://wallhaven.cc/user/noderunner) | [wallhaven.cc/w/6k353l](https://wallhaven.cc/w/6k353l) (original: [Paranoid Android](https://paranoidandroid.co)) |

If you own one of these images and would like it removed, please open an issue.

## License

[MIT](LICENSE) © 2026 lucasthalesmaxi-hub. The license covers the theme configuration and documentation; the wallpapers are credited above and excluded.
