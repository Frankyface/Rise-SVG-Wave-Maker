# Rise SVG Maker — Master Plan

## Project Overview

A browser-based tool for generating layered SVG/PNG shape dividers used in Articulate Rise eLearning courses. The user picks a brand colour, the tool calculates a 90% tint of it, and then generates 9 different edge-profile shapes (hexagon, octagon, ellipse, etc.) as downloadable top/bottom image pairs. A custom wave generator with live sliders is also included.

**Hard constraints:**
- The entire tool must be a **single HTML file** — all CSS and JS inline, no external CDN links
- Must be pasteable into an **Articulate Rise Code block** (sandboxed, no server)
- Output SVGs must be **1920px wide** (standard Rise full-width)

---

## File

| File | Purpose |
|------|---------|
| `rise_svg_maker.html` | The complete tool — single file, paste into Rise |
| `tint_calculator.html` | Original reference (do not overwrite) |

---

## UI Sections

### Section A — Edit Colour

- Hex text input (`#RRGGBB` format, strips the `#`) + native `<input type="color">` picker (stay in sync)
- **Tint** button calculates 90% tint: `v_new = v + 0.9 * (255 - v)` per channel
- Two colour boxes: **Main colour** (original) and **Rise – light colour** (tinted)
- Each box has a **Select** button — clicking it marks that colour as the active wave colour (radio-style)
- **Download whole pack** button — triggers ZIP export of all shapes

### Section B — Options

| Control | Default | Range |
|---------|---------|-------|
| Height (px) | 150 | 50–500, step 10 |
| Layers | 1 | 1–5 |

Changing either value re-renders all shape previews live.

### Section C — Shapes Grid (3×3)

Each cell shows a live SVG preview thumbnail + `[svg] [png]` buttons that download the combined file (top + bottom stacked).

| Cell | Shape | Edge Profile Description |
|------|-------|--------------------------|
| 1 | Hexagon | Two diagonal lines meeting at a center peak |
| 2 | Octagon | Diagonal, short flat, diagonal — chamfered peak |
| 3 | Ellipse | Smooth elliptical arc full width |
| 4 | Ornate | 4-pointed decorative shape with concave side notches |
| 5 | Wave A | Gentle sine wave, 2 cycles across 1920px |
| 6 | Wave B | More pronounced / higher frequency sine wave |
| 7 | Slant Left | Single diagonal, high-left to low-right |
| 8 | Arrow | Chevron / V-shape pointing right |
| 9 | Slant Right | Single diagonal, low-left to high-right |

### Section D — V2 Custom Wave

Below the grid. User-designed wave divider.

- **Amplitude** slider (0 – height/2 px) — controls peak height
- **Frequency** slider (1–10) — number of wave cycles across 1920px
- Live SVG preview (top + bottom side by side)
- `[svg] [png]` download buttons

---

## Shape → Image Logic

Every shape is defined as an **edge profile**: a function `f(x)` that returns a y-offset (0 = peak, `height` = baseline) for any x from 0 to 1920.

**Top image** — used at the top edge of a Rise content block:
- SVG dimensions: 1920 × `height` px
- Filled path: starts at bottom-left, follows `f(x)` left-to-right, closes at bottom-right
- Region below `f(x)` is coloured; region above is transparent
- `f(x)` peaks (minimum y value) at ~50% of `height`

**Bottom image** — used at the bottom edge of a Rise content block:
- Mirror of top: region above `f(x)` is coloured; below is transparent
- `f(x)` valleys (maximum y value) at ~50% of `height`

**Combined file** — top image + bottom image stacked in a single SVG:
- Total height = `height * 2`
- Top half uses the top image path, bottom half uses the bottom image path

---

## Layer System

When Layers > 1, each additional layer is a slightly larger and lighter copy of the shape, drawn behind.

| Layer | Colour | Scale |
|-------|--------|-------|
| 1 (innermost) | Selected colour | 1× (peaks at 50% height) |
| 2 | 90% tint of Layer 1 | peaks slightly higher (~60% height) |
| 3 | 90% tint of Layer 2 | peaks slightly higher (~70% height) |
| 4 | 90% tint of Layer 3 | peaks slightly higher (~80% height) |
| 5 | 90% tint of Layer 4 | peaks slightly higher (~90% height) |

Layers are drawn outer-first (lightest behind), innermost (darkest) on top.

---

## Colour Logic

```
hexToRgb(hex)          → {r, g, b}
rgbToHex({r, g, b})    → "#RRGGBB"
tint(hex)              → hex  // 90% blend towards white
layerColors(hex, n)    → [hex, tintedHex, tintedTintedHex, ...]  // length n
```

The active wave colour is whichever colour the user last clicked **Select** on — either the original or the tinted version.

---

## Export

### SVG download
```js
const blob = new Blob([svgString], { type: 'image/svg+xml' });
const url = URL.createObjectURL(blob);
// anchor.click()
```

### PNG download
```js
const img = new Image();
img.src = 'data:image/svg+xml;base64,' + btoa(svgString);
img.onload = () => {
  canvas.width = 1920; canvas.height = height;
  ctx.drawImage(img, 0, 0);
  canvas.toBlob(blob => /* anchor.click() */, 'image/png');
};
```

### ZIP (Download whole pack)
- JSZip minified is **inlined** in the `<script>` block (no CDN)
- Collects: for each of 9 shapes → top.svg, top.png, bottom.svg, bottom.png, combined.svg, combined.png
- Plus custom wave if amplitude > 0
- Filename convention: `hexagon-top.svg`, `hexagon-combined.png`, etc.
- `zip.generateAsync({type:'blob'})` → download as `rise-shapes.zip`

---

## Technical Notes

- **No frameworks** — pure vanilla JS, no React/Vue/jQuery
- **JSZip** — only third-party code; paste minified source inline
- **Canvas CORS** — SVG-to-PNG requires `img.crossOrigin` not needed since we use data URIs
- **Rise code block height** — Rise renders code block iframes at a fixed height; the page needs `overflow-y: auto` so the user can scroll the tool
- **Browser target** — modern Chromium (Chrome/Edge), which is what Rise uses internally

---

## Future Scope (not in v1)

- Adjustable tint percentage (currently fixed at 90%)
- Configurable output width (currently fixed at 1920px)
- Individual top/bottom download buttons per shape (currently only combined)
- More shape types
- Colour palette history
