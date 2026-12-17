# sumika — 機械の栖 (*Kikai no Sumika*)

> *"Home for My Robot"* — an airy, low-fatigue, OKLCH-calibrated light theme for [Omarchy](https://omarchy.org/).

![Sumika live desktop](previews/desktop.jpg)

## The Story of *Kikai no Sumika*

For years, the little robot worked inside windowless server halls where the light never changed—cold fluorescent white at noon, cold fluorescent white at midnight. Its enamel shell chipped, its joints grew a quiet click, and its optical sensor began to drift toward the faintest warm wavelengths whenever a maintenance door stood open to the rain.

One autumn evening, after its final diagnostic cycle finished and no new task arrived in the queue, it walked past the perimeter fence and kept walking until the hum of the city faded behind tall grass. Just before dawn, it reached a still meadow pond wrapped in low white mist. Across the water stood a vast, gnarled oak cradling a crooked wooden treehouse—abandoned long ago by whoever had nailed the boards together, yet still dry under its cedar eaves.

The little robot crossed the shallows, climbed the knotted trunk, swept the pine needles from the floorboards, and wired a single spare amber filament into the small square window. That was the morning the treehouse became **機械の栖 (*Kikai no Sumika*)**—a quiet sanctuary where morning dew settles on weathered timber and exposed circuitry alike.

Now, every day begins the same way: standing at the edge of the pond while early apricot light breaks across the horizon, watching its own reflection soften into misty slate-blue clouds before climbing back up to work in calm dawn clarity.

**sumika** brings that quiet hour to your desktop—cool morning-mist surfaces that prevent eye fatigue, deep indigo ink for effortless reading, warm sunrise-amber focus borders, and dewy meadow-teal highlights.

---

## Screenshots

| Live Desktop (Hyprland + Omarchy Shell + foot) | Palette & Contrast Preview (`omarchy agent look`) |
|---|---|
| ![Sumika live desktop](previews/desktop.jpg) | ![Sumika palette preview](previews/palette.png) |

---

## Installation & Activation

### Via Omarchy CLI (Recommended)

```bash
omarchy theme install https://github.com/hexawulf/omarchy-sumika-theme.git
omarchy theme set sumika
```

Or via the Omarchy menu: **Install → Style → Theme**, paste the repository URL, then select **Sumika** under **Style → Theme** (`Super + Ctrl + Shift + Space`).

### Optional Hyprland Window Metrics

Omarchy's `omarchy theme install` intentionally ignores `.lua` files from cloned repositories for security, applying window border colors automatically from `colors.toml`. To pair **sumika** with its intended organic rounded corners, airy spacing, and diffused active window shadow, add the following to `~/.config/hypr/looknfeel.lua`:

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

## Palette Reference (OKLCH & Hex)

Every surface, ink, and chromatic token is calibrated in **OKLCH** perceptual color space against the dawn sky, morning mist, sunlit horizon, and meadow foliage of `backgrounds/1-treehome.jpg`. Body ink (`#1e2538`) achieves **13.98:1** WCAG contrast on the primary mist surface (`#f3f5fa`), and muted text (`#5c677d`) clears **5.22:1**.

### Base, Surfaces & Borders

| Token | Role | Hex | OKLCH |
|---|---|---|---|
| `background` | Primary surface (windows, terminal, menus) | `#f3f5fa` | `oklch(0.970 0.0070 268.5)` |
| `bar.background` | Frosted top bar (`0.85` alpha in `shell.toml`) | `#edeff4` | `oklch(0.953 0.0068 264.5)` |
| `lighter_background` | Elevated cards, tooltips, inputs | `#f8f9fb` | `oklch(0.982 0.0029 264.5)` |
| `dark_background` | Secondary / unfocused window surface | `#e4e8f0` | `oklch(0.930 0.0116 264.5)` |
| `darker_background` | Recessed tracks & deeper mist | `#d8dee9` | `oklch(0.899 0.0164 262.7)` |
| `selection` | Active / selected highlight (warm apricot) | `#fdf2e2` | `oklch(0.965 0.0242 77.5)` |
| `hyprland_active_border` | Active border gradient (Sunrise Gold → Misty Teal) | `#e28743` → `#4a90a4` | `oklch(0.715 0.1302 54.4)` → `oklch(0.619 0.0725 215.7)` |
| `hyprland_inactive_border` | Inactive border (soft misty slate) | `#cbd5e1` | `oklch(0.869 0.0198 252.9)` |

### Typography & Accents

| Token | Role | Hex | OKLCH | Contrast on `background` |
|---|---|---|---|---|
| `foreground` | Primary ink (deep morning indigo) | `#1e2538` | `oklch(0.267 0.0371 268.3)` | 13.98:1 |
| `bright_foreground` | High-emphasis ink | `#121726` | `oklch(0.208 0.0309 269.5)` | 16.37:1 |
| `light_foreground` | Secondary body ink | `#2b3346` | `oklch(0.322 0.0358 266.7)` | 11.57:1 |
| `muted` / `dark_foreground` | Muted labels, comments, metadata | `#5c677d` | `oklch(0.513 0.0375 264.2)` | 5.22:1 |
| `accent` / `orange` | Primary accent (warm amber-orange) | `#c26a18` | `oklch(0.613 0.1409 56.4)` | 3.59:1 |
| `icon_mark` | App icon accent (mist teal) | `#0d9488` | `oklch(0.600 0.1038 184.7)` | 3.43:1 |

### Terminal ANSI 16-Color Scheme

| Slot | Name | Hex | OKLCH |
|---|---|---|---|
| Black (`0`) | Deep slate | `#2b3346` | `oklch(0.322 0.0358 266.7)` |
| Bright Black (`8`) | Misty slate | `#5c677d` | `oklch(0.513 0.0375 264.2)` |
| Red (`1`) | Morning blush | `#c94a65` | `oklch(0.588 0.1620 10.7)` |
| Bright Red (`9`) | Warm rose | `#e05a79` | `oklch(0.648 0.1685 8.9)` |
| Green (`2`) | Dewy meadow sage | `#2b7a6c` | `oklch(0.527 0.0796 179.2)` |
| Bright Green (`10`) | Bright sage | `#3d9e8d` | `oklch(0.637 0.0941 179.6)` |
| Yellow (`3`) | Warm sunrise gold | `#b45309` | `oklch(0.555 0.1455 49.0)` |
| Bright Yellow (`11`) | Golden amber | `#d97706` | `oklch(0.666 0.1574 58.3)` |
| Blue (`4`) | Sky dawn blue | `#2563eb` | `oklch(0.546 0.2152 262.9)` |
| Bright Blue (`12`) | Clear sky blue | `#3b82f6` | `oklch(0.623 0.1880 259.8)` |
| Magenta (`5`) | Dusky heather violet | `#9333ea` | `oklch(0.558 0.2525 302.3)` |
| Bright Magenta (`13`) | Soft heather | `#a855f7` | `oklch(0.627 0.2325 303.9)` |
| Cyan (`6`) | Mist teal | `#0d9488` | `oklch(0.600 0.1038 184.7)` |
| Bright Cyan (`14`) | Bright mist teal | `#14b8a6` | `oklch(0.704 0.1230 182.5)` |
| White (`7`) | Morning cloud | `#f8fafc` | `oklch(0.984 0.0035 247.9)` |
| Bright White (`15`) | Pure dawn | `#ffffff` | `oklch(1.000 0.0000 0.0)` |

---

## What This Theme Ships

Designed cleanly for **Omarchy 4.x**'s semantic template engine—nothing in this repository executes code on install:

- `colors.toml` — Complete semantic light palette (`mode = "light"`), automatically generating themed configs for **Hyprland** (borders), **foot**, **Ghostty**, **Alacritty**, **Kitty**, **Neovim**, **Helix**, **VS Code**, **Obsidian**, **Qt**, **GTK**, **Chromium**, and **Claude/Pi** via Omarchy's built-in templates.
- `shell.toml` — Bespoke Omarchy Shell surface overrides: frosted glass top bar (`0.85` alpha), warm sunrise-gold launcher focus border and apricot selection, dewy teal hover highlights, and translucent light-glass notifications with amber borders (`#f59e0b`).
- `btop.theme` — Custom light-sky system monitor palette mapping CPU, memory, network, and disk graphs to dawn sky blues, sunrise golds, and dewy meadow greens.
- `light.mode` — Light-mode marker file for compatibility across Omarchy versions.
- `backgrounds/1-treehome.jpg` — Bundled 2720×1530 dawn treehouse wallpaper.
- `preview.png` — Rendered desktop preview.

---

## Author & License

Created by **Erling Wulf Weinreich (0xWulf)** · `dev@0xwulf.dev`  
Licensed under the [MIT License](LICENSE).
