# Arda Güler — Real Madrid 26/27 Story Website

I made this site during the Hack Club Vibes workshop to tell Arda Güler's story from his childhood in Altındağ, Ankara to Real Madrid and his 20th-minute free kick for Türkiye against Belgium.

## Design and Layout

The page layout follows the full-width modular grid style of `playvalorant.com`. For the colors, I mixed shades straight from Real Madrid's 2026/27 Home, Away, and Third kits: warm chalk white, dark pine green, wild berry pink stripes, and crest gold written in `oklch()`. The typography pairs `Syne` for display headings, `Outfit` for body copy, and `JetBrains Mono` for dates and match scores.

Three custom VALORANT-style character illustrations of Arda Güler sit in front of oversized background text across the page. As you scroll or move your mouse, the text and character layers shift at different speeds, and a collapsible **Tweaks** panel in the bottom-right corner lets you toggle the 26/27 kit mood live.

## Story Sections

- **Hero Poster** — Introduces Arda in the 26/27 Home kit (`#15`) with a quick career timeline strip.
- **Four Chapters** — Asymmetric three-column index linking directly to each stage of his career.
- **Altındağ Origins (2005–2019)** — Covers his childhood in Ankara (born February 25, 2005), starting out at Gençlerbirliği at age 9, and moving to Istanbul at 14.
- **Turkish Teams** — Interactive tabbed breakdown of Gençlerbirliği (2014–19), Fenerbahçe (2019–23, senior debut at 16, `#10` shirt, 7 goals in 32 senior games, 2023 Turkish Cup final Man of the Match), and the Türkiye national team (Euro 2024 vs Georgia through the 2026 Nations League).
- **Real Madrid (2023–2032)** — Interactive season tabs covering his July 2023 arrival, early injury comeback, Champions League and La Liga titles, UEFA Super Cup, FIFA Intercontinental Cup, and `#15` role through 2032.
- **Türkiye vs Belgium (20' Free Kick)** — Match breakdown of November 12, 2026 in İzmir (Gürsel Aksel Stadium, Türkiye 1–2 Belgium), where Arda drew a foul outside the box in the 20th minute and curled a left-footed free kick into the top corner. Includes a click-to-play YouTube embed plus direct YouTube and UEFA links.

## My 5 Manual Edits

1. Adjusted the `oklch` wild pink (`--berry-500`, `--berry-400`) and crest gold (`--gold-500`, `--gold-300`) color tokens in `styles.css`.
2. Rewrote the hero headline (`THE GOLDEN LEFT FOOT OF MADRID.`) and intro text in `index.html`.
3. Changed the chapters grid from three equal columns to an asymmetric `1.25fr 1fr 1fr` layout with a `28px` gap and `2px` border radius.
4. Updated the Real Madrid stat strip to highlight shirt `#15` alongside his 5 Madrid titles and 2032 contract.
5. Increased chapter card hover lift to `-10px` and added a dark pine drop shadow to `.chapter-frame`.

## My 3 Manual Features

1. **Playstyle Skill Bars** — Added rating bars inside the Teams dossier (`Left-Foot Precision 97`, `Free-Kick Curve 95`, `Vision & Through Balls 94`).
2. **Interactive 26/27 Kit Mood Switcher** — Added four live swatch buttons (`Mixed`, `Home Chalk`, `Away Pine`, `Third Pink`) inside the Real Madrid section synced with the Tweaks panel dropdown.
3. **Free-Kick Applause Counter** — Added an interactive `Applaud the 20' Free Kick` button in the Belgium section that saves clicks in `localStorage`.

## Running Locally

Open the `D:\Hack club\Vibes` folder in a terminal and start a local HTTP server (using HTTP avoids YouTube embed errors that happen on `file://` URLs):

```bash
python -m http.server 8780
```

Then open `http://127.0.0.1:8780` in your browser.

## Project Structure

- `index.html` — Page structure, interactive tabs, kit mood switcher, video facade, and applause counter.
- `styles.css` — Real Madrid 26/27 `oklch` design tokens, responsive grid rules, and motion styles.
- `brand-spec.md` — Palette reference, typography notes, and asset list.
- `assets/` — Custom graphical portraits (`arda-hero-2627.png`, `arda-away-2627.png`, `arda-turkiye-freekick.png`).