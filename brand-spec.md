# Brand & Design Specification — Arda Güler (Real Madrid 26/27 Edition)

## Design Read & Calibrated Five Dials

```yaml
Design Read:
  artifact: Editorial campaign & interactive biography website (Arda Güler: Altındağ → Real Madrid 26/27 → Belgium 20')
  audience: Hack Club Vibes judges, designers, and football fans (1m desktop + mobile)
  visual-language: Kinetic luxury sports editorial — PlayValorant tactical section rhythm paired with Adidas × Real Madrid 2026/27 seasonal kit aesthetic
  mode: redesign-overhaul (fresh showcase build in D:\Hack club\Vibes)
  visual-variance: 8   # Asymmetric poster hero, borderless editorial chapter index, full-bleed kinetic typographic interlude, tabbed club dossier, 26/27 kit showcase, cinema finale
  motion-intensity: 7  # Scroll progress beam, layered typography/character depth parallax, pointer spotlight, live 26/27 kit switcher, prefers-reduced-motion compliant
  information-density: 4 # Gallery breathing room, 5–6x display-to-body ratio, zero cardification noise
  asset-dependence: 9  # Unified visual bible bespoke graphical character portraits matched seamlessly to surface grounds
  brand-fidelity: 9    # Real Madrid 2026/27 Home (Chalk White + Dark Pine Green + Wild Pink stripes), Away (Deep Pine Emerald + Cream), Third (Wild Pink + White) + Crest Gold
```

## Real Madrid 2026/27 Mixed Palette (`oklch`)

| Role | Token | `oklch` Value | Hex Fallback | Kit Source |
|---|---|---|---|---|
| Deep Canvas / Primary Dark | `--pine-950` | `oklch(0.20 0.045 178)` | `#071D1A` | 26/27 Away Kit deep emerald |
| Primary Pine Surface | `--pine-900` | `oklch(0.24 0.055 178)` | `#092723` | 26/27 Away Kit / Home collar & cuffs |
| Elevated Pine Surface | `--pine-800` | `oklch(0.30 0.062 178)` | `#0E3B34` | 26/27 Away Kit tonal weave |
| Warm Stadium Chalk | `--chalk-100` | `oklch(0.962 0.009 85)` | `#F5F2EA` | 26/27 Home Kit base |
| Pure White Highlight | `--chalk-0` | `oklch(0.995 0.002 85)` | `#FDFCFA` | 26/27 Home / Third trim |
| Wild Pink / Berry Accent | `--berry-500` | `oklch(0.55 0.21 356)` | `#CC1E5D` | 26/27 Home 3-stripes & Third Kit |
| Wild Pink Luminous | `--berry-400` | `oklch(0.63 0.21 356)` | `#E53573` | Interactive hover / energy highlight |
| Royal Crest Gold | `--gold-500` | `oklch(0.79 0.13 85)` | `#D9B24C` | Real Madrid crest crown & honors |
| Champagne Gold | `--gold-300` | `oklch(0.87 0.10 85)` | `#F0D584` | Display highlights & hairlines |

## Typography System

- **Display & Architectural Headings**: `Syne` (700, 800) — high-fashion sculpted European sports poster display.
- **Editorial Body & UI**: `Outfit` (300, 400, 500, 600, 700) — clean geometric readability with `text-wrap: pretty`.
- **Match Data & Timestamps**: `JetBrains Mono` (500, 600) with `font-variant-numeric: tabular-nums` — reserved strictly for factual years, scores, minutes (`20'`), and stats.

## Asset Inventory (`assets/`)

- `assets/arda-hero-2627.png` — Arda Güler graphical character art in Real Madrid 2026/27 Home Kit (White + Deep Pine + Wild Pink stripes + Gold #15), calibrated for `#092723` dark pine canvas.
- `assets/arda-away-2627.png` — Arda Güler graphical character art in Real Madrid 2026/27 Away Kit (Deep Pine Emerald + Cream #15), calibrated for `#F5F2EA` chalk editorial canvas.
- `assets/arda-turkiye-freekick.png` — Arda Güler graphical character art in Türkiye #8 red-and-white kit striking a curling left-footed free kick, calibrated for `#081A17` obsidian-pine cinema canvas.
- External verified match video: `https://www.youtube-nocookie.com/embed/F2NRHnmqdeI` (UEFA Nations League, Nov 12, 2026 — Türkiye 1–2 Belgium, 20' free kick) + UEFA Official Short (`https://www.youtube.com/shorts/DrFYWwOcCWY`).
