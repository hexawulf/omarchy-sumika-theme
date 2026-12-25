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

| Live desktop (Neovim, btop, and the Sumika Fastfetch theme in Ghostty) | Ghostty ANSI & coding view |
|---|---|
| ![Sumika live desktop](previews/desktop.jpg) | ![Sumika Ghostty coding view](previews/ghostty-coding.png) |

| Tiled workflow, menu & notification | Palette card |
|---|---|
| ![Sumika tiled workflow](previews/workflow-tiled.png) | ![Sumika palette card](previews/palette.png) |

### Intro

[![The little robot walks through the dawn grass to the pond edge](previews/intro-treehome.webp)](backgrounds/intros/1-treehome.mp4)

The misty meadow sits empty at sunrise. Then the little robot enters from the lower-left tall grass, walks toward the glowing oak treehouse, and slows to a stop halfway at the near edge of the pond. Omarchy 4.5 and newer play [`backgrounds/intros/1-treehome.mp4`](backgrounds/intros/1-treehome.mp4) once at login or when you switch to **sumika**. The video is 3840x2160 and 8.7 seconds long.

### Animated wallpaper

[![Morning mist drifts over the pond while the robot tilts its head toward the treehouse](previews/loop-treehome.webp)](backgrounds/loops/1-treehome.mp4)

After the intro, the robot stands quietly at the water's edge. Low white mist drifts across the pond, ripples shimmer over the reflection, tall grass sways in the dawn breeze, and the robot tilts its head gently up toward the warm treehouse windows before settling back to its starting pose. The loop is 3840x2160 and 8 seconds long. Neither video has sound. You can [turn the animated wallpaper off or on](#turn-the-animated-wallpaper-on-or-off) with one command.

## Turn the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a desktop with a GeForce RTX 2080 Ti, the graphics card used about 90 W with the animation and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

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

The Ghostty theme matches `colors.toml` 1:1 on the warm dawn-mist pearl canvas (`#F0EBE6`) with deep morning-indigo ink (`#212638`), sunrise-amber cursor (`#944900`), and warm linen selection (`#D8CCBE`).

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

### Ghostty dawn-mist highlights

| Key | Role | Hex | OKLCH | Contrast on `#F0EBE6` |
|---|---|---|---|---|
| `background` | Warm dawn-mist pearl | `#F0EBE6` | `oklch(0.943 0.0086 67.7)` | 1.00:1 |
| `foreground` | Deep morning indigo | `#212638` | `oklch(0.272 0.0343 272.0)` | 12.67:1 |
| `cursor-color` | Deep sunrise amber | `#944900` | `oklch(0.490 0.1228 54.0)` | 5.52:1 |
| `cursor-text` | Sunlit cloud paper | `#F7F4F0` | `oklch(0.968 0.0062 75.4)` | 1.08:1 |
| `selection-background` | Warm mist linen wash | `#D8CCBE` | `oklch(0.851 0.0233 71.8)` | 1.33:1 |
| `palette = 6` | Misty cyan | `#0A6B7D` | `oklch(0.487 0.0836 215.1)` | 5.20:1 |
| `palette = 8` | Misty slate | `#565E73` | `oklch(0.483 0.0353 268.7)` | 5.47:1 |
| `palette = 14` | Bright misty cyan | `#118499` | `oklch(0.565 0.0963 214.6)` | 3.71:1 |

Every normal ANSI ink (slots `1` through `6`) clears 5.20:1 contrast on `#F0EBE6`. Selected text (`#161A28` on `#D8CCBE`) reaches 10.97:1 contrast.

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

We calibrated every surface, ink, and accent in OKLCH against `backgrounds/1-treehome.jpg`. Primary text (`#212638`) reaches 12.67:1 WCAG AAA contrast on the warm dawn-mist canvas (`#f0ebe6`), muted text (`#565e73`) clears 5.47:1, and every normal ANSI hue clears 5.20:1.

### Base, surfaces, and borders

| Token | Role | Hex | OKLCH |
|---|---|---|---|
| `background` | Primary surface (warm dawn-mist pearl) | `#f0ebe6` | `oklch(0.943 0.0086 67.7)` |
| `bar.background` / `dark_background` | Frosted top bar and secondary surface | `#e4ddd6` | `oklch(0.901 0.0122 67.7)` |
| `lighter_background` | Elevated cards, tooltips, inputs | `#f7f4f0` | `oklch(0.968 0.0062 75.4)` |
| `darker_background` | Recessed tracks and deeper mist | `#d6cec6` | `oklch(0.856 0.0141 67.6)` |
| `selection` | Active / selected highlight (warm mist linen) | `#d8ccbe` | `oklch(0.851 0.0233 71.8)` |
| `hyprland_active_border` | Active border gradient (Sunrise Gold to Misty Teal) | `#e28743` to `#4a90a4` | `oklch(0.715 0.1302 54.4)` to `oklch(0.619 0.0725 215.7)` |
| `hyprland_inactive_border` | Inactive border (soft warm stone) | `#c7bfb7` | `oklch(0.809 0.0145 67.5)` |

### Typography and accents

| Token | Role | Hex | OKLCH | Contrast on `background` |
|---|---|---|---|---|
| `foreground` | Primary ink (deep morning indigo) | `#212638` | `oklch(0.272 0.0343 272.0)` | 12.67:1 |
| `bright_foreground` | High-emphasis ink | `#161a28` | `oklch(0.221 0.0282 271.7)` | 14.62:1 |
| `light_foreground` | Secondary body ink | `#343b52` | `oklch(0.356 0.0412 271.1)` | 9.36:1 |
| `muted` / `dark_foreground` | Muted labels, comments, metadata | `#565e73` | `oklch(0.483 0.0353 268.7)` | 5.47:1 |
| `accent` / `orange` | Primary accent (deep sunrise amber) | `#944900` | `oklch(0.490 0.1228 54.0)` | 5.52:1 |
| `icon_mark` / `cyan` | App icon accent (mist teal) | `#0a6b7d` | `oklch(0.487 0.0836 215.1)` | 5.20:1 |

### Terminal ANSI 16-color scheme

| Slot | Name | Hex | OKLCH |
|---|---|---|---|
| Black (`0`) | Deep morning indigo | `#212638` | `oklch(0.272 0.0343 272.0)` |
| Bright Black (`8`) | Misty slate | `#565e73` | `oklch(0.483 0.0353 268.7)` |
| Red (`1`) | Morning blush | `#b0324e` | `oklch(0.515 0.1620 12.1)` |
| Bright Red (`9`) | Warm rose | `#cc4563` | `oklch(0.586 0.1709 10.8)` |
| Green (`2`) | Dewy meadow sage | `#256d49` | `oklch(0.480 0.0925 158.0)` |
| Bright Green (`10`) | Bright sage | `#33875c` | `oklch(0.560 0.1057 157.8)` |
| Yellow (`3`) | Warm sunrise gold | `#8d4e06` | `oklch(0.489 0.1121 60.0)` |
| Bright Yellow (`11`) | Golden amber | `#a8610f` | `oklch(0.562 0.1249 61.5)` |
| Blue (`4`) | Sky dawn blue | `#2753b8` | `oklch(0.473 0.1674 263.5)` |
| Bright Blue (`12`) | Clear sky blue | `#3a6ad6` | `oklch(0.551 0.1744 263.6)` |
| Magenta (`5`) | Dusky heather violet | `#7c32b8` | `oklch(0.489 0.2002 305.2)` |
| Bright Magenta (`13`) | Soft heather | `#944ad1` | `oklch(0.565 0.2021 306.1)` |
| Cyan (`6`) | Misty cyan | `#0a6b7d` | `oklch(0.487 0.0836 215.1)` |
| Bright Cyan (`14`) | Bright misty cyan | `#118499` | `oklch(0.565 0.0963 214.6)` |
| White (`7`) | Frosted dawn bar | `#e4ddd6` | `oklch(0.901 0.0122 67.7)` |
| Bright White (`15`) | Sunlit cloud paper | `#f7f4f0` | `oklch(0.968 0.0062 75.4)` |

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
- `backgrounds/intros/1-treehome.mp4`: 8.7-second walk-in intro for login and theme switch (3840x2160, 24 fps, H.264).
- `backgrounds/loops/1-treehome.mp4`: 8-second seamless animated wallpaper (3840x2160, 24 fps, H.264).
- `preview.png` and `previews/`: Live desktop, palette card, coding/tiled views, and animated WebP previews of the intro and the loop.

---

## Author and license

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).  
Licensed under the [MIT License](LICENSE).

Google Veo 3.1 made the movement of the intro and the animated wallpaper at 1080p. The videos are enlarged to 4K with Lanczos scaling and composited against the original wallpaper.
