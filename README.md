# sumika: 機械の栖 (*Kikai no Sumika*)

> "Home for My Robot." A light desktop theme for [Omarchy](https://omarchy.org/), tuned in OKLCH for low eye strain.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/sumika)

![Sumika live desktop](previews/desktop.jpg)

## The story of *Kikai no Sumika*

For years, the little robot worked in windowless server halls. The light never changed: cold fluorescent white at noon, cold fluorescent white at midnight. Its enamel shell chipped, and its joints grew a quiet click. Whenever a maintenance door stood open to the rain, its optical sensor drifted toward the faint warm light outside.

One autumn evening, its last diagnostic cycle finished and no new task arrived. It walked past the fence and kept going until the city hum faded behind tall grass. Just before dawn, it reached a still meadow pond under low white mist. Across the water stood a wide oak with a crooked wooden treehouse in its branches. Someone built the house years ago and left it behind, but the cedar roof still kept the rain out.

The little robot crossed the shallows and climbed the trunk. It swept pine needles off the floorboards and wired a spare amber bulb into the small square window. That morning, the treehouse became **機械の栖 (*Kikai no Sumika*)**. Morning dew settles on old timber and exposed metal alike.

Now every day starts the same way. The little robot stands by the water while early apricot light breaks over the trees. It watches its reflection soften into slate-blue morning clouds, then climbs up to work in calm dawn light.

**sumika** brings that morning palette to your desktop. It pairs cool mist surfaces with dark indigo text, warm sunrise borders, and meadow-teal accents.

---

## Screenshots

| Live desktop (Neovim, btop, and the Sumika Fastfetch theme in Ghostty) | Palette and contrast preview (`omarchy agent look`) |
|---|---|
| ![Sumika live desktop](previews/desktop.jpg) | ![Sumika palette preview](previews/palette.png) |

### Boot and theme-switch intro

Omarchy 4.5 and newer play [`backgrounds/intros/1-treehome.mp4`](backgrounds/intros/1-treehome.mp4) automatically at login or when you switch to **sumika**. Morning mist drifts over the pond and clears into the static wallpaper. Select the preview below for the full 2560x1440 video.

[![Sumika dawn-mist intro preview](previews/intro-treehome.webp)](backgrounds/intros/1-treehome.mp4)

---

## Installation and activation

### Omarchy CLI (recommended)

```bash
omarchy theme install https://github.com/hexawulf/omarchy-sumika-theme.git
omarchy theme set sumika
```

You can also install from the Omarchy menu. Open **Install > Style > Theme**, paste the repository URL, and pick **Sumika** under **Style > Theme** (`Super + Ctrl + Shift + Space`).

### Optional Hyprland window metrics

For security, `omarchy theme install` ignores `.lua` files from cloned repositories. Omarchy still applies active and inactive window border colors from `colors.toml`. To add rounded corners, wider gaps, and soft window shadows, put this block in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 12,
  },
  decoration = {
    rounding = 10,
    shadow = {
      enabled = true,
      range = 20,
      render_power = 3,
      color = "rgba(1e253826)",
      color_inactive = "rgba(1e253814)",
    },
  },
})
```

Then reload Hyprland:

```bash
hyprctl reload && hyprctl configerrors
```

---

## Ghostty light teal theme (extra)

This repository includes an optional standalone Ghostty theme at [`extras/ghostty/Sumika`](extras/ghostty/Sumika).

It lives under `extras/ghostty/` rather than the repository root because `omarchy theme install` strips top-level terminal configs and generates `ghostty.conf` from `colors.toml`. That path avoids install warnings and lets you opt in when you want a teal-tinted Ghostty palette alongside the desktop theme.

The Ghostty theme uses the 0xWulf canonical teal palette (`#14B8A6`, `#0D9488`, `#0F766E`, `#99F6E4`, `#134E4A`) paired with Sumika's dawn accents on a soft teal-mist canvas (`#ECF6F5`).

### Install the Ghostty theme

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/sumika/extras/ghostty/Sumika ~/.config/ghostty/themes/Sumika
```

Then select it in `~/.config/ghostty/config`:

```ini
theme = Sumika
```

If your `~/.config/ghostty/config` loads Omarchy dynamic terminal theming, comment out the `config-file = ?"~/.local/state/omarchy/current/theme/ghostty.conf"` line so your static theme wins.

### Ghostty light teal highlights

| Key | Role | Hex | OKLCH | Contrast on `#ECF6F5` |
|---|---|---|---|---|
| `background` | Light teal dawn mist | `#ECF6F5` | `oklch(0.965 0.0107 189.8)` | 1.00:1 |
| `foreground` | Deep slate-teal ink | `#132428` | `oklch(0.247 0.0239 214.3)` | 14.55:1 |
| `cursor-color` | Canonical light-mode primary teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.40:1 |
| `cursor-text` | Pale mist cursor glyph (`teal-50`) | `#F0FDFA` | `oklch(0.984 0.0142 180.7)` | 1.06:1 |
| `selection-background` | Canonical light selection (`teal-200`) | `#99F6E4` | `oklch(0.910 0.0927 180.4)` | 1.14:1 |
| `palette = 6` | Deep teal cyan (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 4.97:1 |
| `palette = 8` | Bright black (`teal-900`) | `#134E4A` | `oklch(0.386 0.0590 188.4)` | 8.60:1 |
| `palette = 14` | Bright cyan (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.40:1 |

Every normal ANSI ink (slots `0` through `7`) clears WCAG AA (4.5:1) on `#ECF6F5`. Selected text (`#132428` on `#99F6E4`) reaches 12.71:1 contrast.

---

## Fastfetch theme (extra)

[`extras/fastfetch/`](extras/fastfetch) holds a custom [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout with true-color pixel art. It shows the little robot, the sunrise, the lit treehouse, and the pond. The text colors match the Ghostty theme above.

### Install the Fastfetch theme

An install from the Omarchy Marketplace can leave out the `extras/` folder, so clone the repository first:

```bash
git clone https://github.com/hexawulf/omarchy-sumika-theme.git
mkdir -p ~/.config/fastfetch/themes/sumika
cp omarchy-sumika-theme/extras/fastfetch/{config.jsonc,logo.txt} ~/.config/fastfetch/themes/sumika/
```

Show it once without changing your setup:

```bash
fastfetch -c ~/.config/fastfetch/themes/sumika/config.jsonc
```

To make it the default, back up your current config and link the new one:

```bash
[ -e ~/.config/fastfetch/config.jsonc ] && mv ~/.config/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc.bak
ln -s ~/.config/fastfetch/themes/sumika/config.jsonc ~/.config/fastfetch/config.jsonc
```

To switch the layout with the theme, use `fastfetch-theme.sh` from [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) instead of these steps.

### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Sumika compact Fastfetch layout](previews/fastfetch-compact.png)

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install sumika --compact
```

To go back to the full layout, run the same command without `--compact`.

---

## Palette reference (OKLCH and hex)

We calibrated every surface, ink, and accent in OKLCH against `backgrounds/1-treehome.jpg`. Primary text (`#1e2538`) reaches 13.98:1 WCAG contrast on the main background (`#f3f5fa`), and muted text (`#5c677d`) clears 5.22:1.

### Base, surfaces, and borders

| Token | Role | Hex | OKLCH |
|---|---|---|---|
| `background` | Primary surface (windows, terminal, menus) | `#f3f5fa` | `oklch(0.970 0.0070 268.5)` |
| `bar.background` | Frosted top bar (`0.85` alpha in `shell.toml`) | `#edeff4` | `oklch(0.953 0.0068 264.5)` |
| `lighter_background` | Elevated cards, tooltips, inputs | `#f8f9fb` | `oklch(0.982 0.0029 264.5)` |
| `dark_background` | Secondary / unfocused window surface | `#e4e8f0` | `oklch(0.930 0.0116 264.5)` |
| `darker_background` | Recessed tracks and deeper mist | `#d8dee9` | `oklch(0.899 0.0164 262.7)` |
| `selection` | Active / selected highlight (warm apricot) | `#fdf2e2` | `oklch(0.965 0.0242 77.5)` |
| `hyprland_active_border` | Active border gradient (Sunrise Gold to Misty Teal) | `#e28743` to `#4a90a4` | `oklch(0.715 0.1302 54.4)` to `oklch(0.619 0.0725 215.7)` |
| `hyprland_inactive_border` | Inactive border (soft misty slate) | `#cbd5e1` | `oklch(0.869 0.0198 252.9)` |

### Typography and accents

| Token | Role | Hex | OKLCH | Contrast on `background` |
|---|---|---|---|---|
| `foreground` | Primary ink (deep morning indigo) | `#1e2538` | `oklch(0.267 0.0371 268.3)` | 13.98:1 |
| `bright_foreground` | High-emphasis ink | `#121726` | `oklch(0.208 0.0309 269.5)` | 16.37:1 |
| `light_foreground` | Secondary body ink | `#2b3346` | `oklch(0.322 0.0358 266.7)` | 11.57:1 |
| `muted` / `dark_foreground` | Muted labels, comments, metadata | `#5c677d` | `oklch(0.513 0.0375 264.2)` | 5.22:1 |
| `accent` / `orange` | Primary accent (deep sunrise orange) | `#ac5a01` | `oklch(0.555 0.1345 56.5)` | 4.57:1 |
| `icon_mark` | App icon accent (mist teal) | `#0d9488` | `oklch(0.600 0.1038 184.7)` | 3.43:1 |

### Terminal ANSI 16-color scheme

| Slot | Name | Hex | OKLCH |
|---|---|---|---|
| Black (`0`) | Deep slate | `#2b3346` | `oklch(0.322 0.0358 266.7)` |
| Bright Black (`8`) | Misty slate | `#5c677d` | `oklch(0.513 0.0375 264.2)` |
| Red (`1`) | Morning blush | `#c1425e` | `oklch(0.564 0.1626 10.8)` |
| Bright Red (`9`) | Warm rose | `#e05a79` | `oklch(0.648 0.1685 8.9)` |
| Green (`2`) | Dewy meadow sage | `#2b7a6c` | `oklch(0.527 0.0796 179.2)` |
| Bright Green (`10`) | Bright sage | `#3a9c8b` | `oklch(0.631 0.0945 179.6)` |
| Yellow (`3`) | Warm sunrise gold | `#b45309` | `oklch(0.555 0.1455 49.0)` |
| Bright Yellow (`11`) | Golden amber | `#d47402` | `oklch(0.654 0.1552 58.5)` |
| Blue (`4`) | Sky dawn blue | `#2563eb` | `oklch(0.546 0.2152 262.9)` |
| Bright Blue (`12`) | Clear sky blue | `#3b82f6` | `oklch(0.623 0.1880 259.8)` |
| Magenta (`5`) | Dusky heather violet | `#9333ea` | `oklch(0.558 0.2525 302.3)` |
| Bright Magenta (`13`) | Soft heather | `#a855f7` | `oklch(0.627 0.2325 303.9)` |
| Cyan (`6`) | Misty cyan | `#037a8f` | `oklch(0.534 0.0939 215.4)` |
| Bright Cyan (`14`) | Bright misty cyan | `#0399ae` | `oklch(0.627 0.1087 211.8)` |
| White (`7`) | Morning cloud | `#f8fafc` | `oklch(0.984 0.0035 247.9)` |
| Bright White (`15`) | Pure dawn | `#ffffff` | `oklch(1.000 0.0000 0.0)` |

---

## Files in this repository

This theme targets Omarchy 4.x and contains no executable install code.

- `colors.toml`: Complete light palette (`mode = "light"`). Omarchy templates generate configs for Hyprland borders, foot, Ghostty, Alacritty, Kitty, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and Claude/Pi from this file.
- `shell.toml`: Omarchy Shell surface overrides for the frosted top bar (`0.85` alpha), launcher focus border, apricot selection tint, teal hover highlights, and amber-bordered notifications (`#f59e0b`).
- `btop.theme`: Light system monitor palette with dawn sky blues, sunrise golds, and meadow greens for CPU, memory, network, and disk graphs.
- `chromium.theme`: Browser frame color that matches the top bar.
- `extras/ghostty/Sumika`: Standalone light teal Ghostty theme based on the 0xWulf canonical teal palette.
- `extras/fastfetch/`: Fastfetch layout (`config.jsonc`) and robot-and-treehouse pixel art (`logo.txt`), and a compact version of both (`config-compact.jsonc`, `logo-compact.txt`).
- `light.mode`: Light-mode marker file for older Omarchy versions.
- `backgrounds/1-treehome.jpg`: Bundled 2720x1530 dawn treehouse wallpaper.
- `backgrounds/intros/1-treehome.mp4`: 5.2-second dawn-mist boot and theme-switch intro (2560x1440, 24 fps, H.264).
- `preview.png` and `previews/`: Live desktop, palette, and animated WebP intro previews.

---

## Author and license

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).  
Licensed under the [MIT License](LICENSE).
