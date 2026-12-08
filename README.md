# Snow for T3 Code

A deep obsidian winter night theme for [T3 Code](https://github.com/pingdotgg/t3code) (web & desktop), with falling snow, crystalline frosted composer glass, accumulating snowbanks, and an animated snowplow that clears the drift and sends snow tumbling off the edge.

![Snow theme preview](./assets/preview.gif)

## Install

### Option 1: One-line CLI install (recommended)

**macOS / Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/itsthecsguy/t3code-snow-theme/main/snow.json -o /tmp/snow.json && t3 theme set /tmp/snow.json && rm -f /tmp/snow.json
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/itsthecsguy/t3code-snow-theme/main/snow.json -OutFile "$env:TEMP\snow.json"; t3 theme set "$env:TEMP\snow.json"; rm "$env:TEMP\snow.json"
```

`t3 theme set` publishes the theme to your T3 Code themes directory and switches to it immediately.

> **Cloned this repo?** Run `t3 theme set ./snow.json` from the repo root.

### Option 2: Import in the T3 Code UI (no terminal)

1. Download [`snow.json`](https://raw.githubusercontent.com/itsthecsguy/t3code-snow-theme/main/snow.json) (right-click → **Save Link As…**).
2. In T3 Code, open **Settings → Themes → Import theme** (or **Settings → Appearance → Import theme**) and select the file.

### Switch back or uninstall

Use the theme switcher shortcut — **Cmd+Option+A** (macOS) or **Ctrl+Alt+A** (Linux/Windows) — or restore the default theme via CLI:

```bash
t3 theme set t3-code
```

## Highlights

- **Obsidian winter night palette:** Pure-black winter canvas (`#050506`) paired with crisp icy-blue accents (`#a9d1ff`) and cool slate surfaces (`#111214` / `#1a1b1e`).
- **Continuous snowfall:** GPU-composited (`translate3d`) falling snow layer across the conversation canvas.
- **Frosted composer & snowbanks:** Crystalline ice-fracture glass texture across the composer bar with snow drifting up along the top edge.
- **Animated snowplow:** Periodically sweeps across the composer bar without obscuring start-page text, wiping the snowbank cleanly behind its blade and spilling clumps and powder off the right edge.
- **Reduced-motion friendly:** Respects `prefers-reduced-motion: reduce` with a static snowdrift and disabled animations.
- **Release-safe styling:** Uses only T3 Code's documented semantic color roles, stable `data-*` selectors, and inline `data:image/svg+xml` assets (no external network loads).

## Palette

| Role | Dark |
| --- | --- |
| `canvas` | `#050506` |
| `sidebar` / `chrome` | `#09090b` / `#070708` |
| `surface` / `surfaceRaised` | `#111214` / `#1a1b1e` |
| `accent` | `#a9d1ff` |
| `messageSurface` | `#16181c` |
| `codeBackground` | `#0c0d10` |
| `terminalBackground` | `#050506` |
| `terminalCursor` | `#dff0ff` |

## License

[MIT](./LICENSE)
