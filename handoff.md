# Handoff — Rise SVG Maker

**Date:** 2026-05-26  
**Session status:** v1 complete — ready for browser testing and polish

---

## Goals

Build `rise_svg_maker.html` — a single self-contained HTML file that:
1. Calculates a 90% tint of a user-supplied hex colour
2. Generates 9 layered SVG shape dividers (top + bottom + combined variants)
3. Lets the user download each shape as SVG or PNG, or all shapes as a ZIP
4. Includes a custom wave generator with amplitude/frequency sliders and live preview
5. Can be pasted directly into an Articulate Rise Code block (no external CDN)

---

## Current State

**What exists:**
- `rise_svg_maker.html` — **main deliverable, v1 built (23 KB, fully self-contained)**
- `tint_calculator.html` — original reference (do not modify)
- `BlockBlending Mockup.png` — UI mockup
- `LAyers.pdf` — layer system reference
- `master-plan.md` — full vision document
- `handoff.md` — this file
- `steps/step-01.md` through `steps/step-10.md` — per-step implementation guides

---

## Files Being Worked On

| File | Status |
|------|--------|
| `rise_svg_maker.html` | **Active — v1 built, needs browser QA and shape tuning** |
| `tint_calculator.html` | Reference only — do not modify |

---

## What Has Been Done

- [x] Explored all existing project files
- [x] Read the mockup image and layers PDF
- [x] Clarified requirements with user (see decisions below)
- [x] Created `master-plan.md`
- [x] Created `steps/step-01.md` through `steps/step-10.md`
- [x] Built `rise_svg_maker.html` (v1) — all 10 steps implemented in one session:
  - Minimal ZIP creator (hand-rolled CRC32 + ZIP format, ~60 lines — no JSZip needed)
  - Colour utilities: `hexToRgb`, `rgbToHex`, `tintColour`, `layerColors`
  - Colour picker ↔ hex input sync, tint button, Select buttons
  - `getShapePaths()` for all 9 shapes (hexagon, octagon, ellipse, ornate, wave-a/b, slant-left, arrow, slant-right)
  - `buildSVG(id, variant, colour, H, layers)` — top / bottom / combined variants with N layers
  - Live shape preview grid (3×3, re-renders on any option change)
  - Per-shape SVG and PNG download buttons
  - "Download whole pack" → ZIP with all 9 shapes (SVG + PNG each)
  - Custom wave: amplitude + frequency sliders, live preview, SVG/PNG download
- [x] JS syntax verified clean (Node `new Function()` parse check)
- [x] Confirmed: no external CDN links, no `<script src>`, fully self-contained

---

## Key Decisions Made

| Question | Decision |
|----------|----------|
| Rise embed method | Code block (HTML embed) — no external CDN allowed |
| SVG output width | Fixed 1920px |
| Height | Configurable, default 150px, range 50–500 |
| Download format | Combined (top+bottom in one file) for the main SVG/PNG buttons |
| Wave shape type | One edge only — Wave A has wave on bottom edge, Wave B has wave on top edge |
| Custom wave | Amplitude + Frequency sliders with live preview |
| ZIP library | Inline JSZip (minified, pasted into script tag) |

---

## Architecture Summary

```
rise_svg_maker.html
├── <style>  (all inline)
├── Section A: Edit Colour
│   ├── Hex input + colour picker (stay in sync)
│   ├── Tint button
│   ├── Main colour box + Select button
│   ├── Rise-light colour box + Select button
│   └── Download whole pack button
├── Section B: Options
│   ├── Height (px) input, default 150
│   └── Layers input, default 1, max 5
├── Section C: Shapes Grid (3×3)
│   └── Each cell: SVG preview + [svg] [png] buttons
├── Section D: V2 Custom Wave
│   ├── Amplitude slider
│   ├── Frequency slider
│   ├── Live SVG preview
│   └── [svg] [png] buttons
└── <script>
    ├── JSZip (minified, inlined ~25KB)
    ├── Colour utilities: hexToRgb, rgbToHex, tint, layerColors
    ├── Shape path generators (9 shapes)
    ├── buildSVG(shape, variant, color, height, layers)
    ├── svgToPng(svgString, width, height) → Promise<Blob>
    ├── downloadFile(blob, filename)
    ├── downloadZip()
    └── Custom wave logic
```

---

## Shape Definitions (9 shapes)

| ID | Name | Edge profile |
|----|------|-------------|
| hexagon | Hexagon | Two diagonals meeting at center top |
| octagon | Octagon | Diagonal, short flat, diagonal (chamfered) |
| ellipse | Ellipse | Smooth arc (SVG ellipse) |
| ornate | Ornate | 4-pointed decorative with concave sides |
| wave-a | Wave A | Gentle sine, ~2 cycles (wave on bottom edge) |
| wave-b | Wave B | More pronounced sine (wave on top edge) |
| slant-left | Slant Left | Single diagonal high-left to low-right |
| arrow | Arrow | V-shape / chevron pointing right |
| slant-right | Slant Right | Single diagonal low-left to high-right |

---

## Layer System

- Layer 1 = selected colour, peaks at 50% of height
- Layer 2 = 90% tint of Layer 1, slightly wider peak (~60% height)
- Layer N = 90% tint of Layer N-1, progressively wider
- Outer layers drawn first (behind), inner layers on top
- All layers combined in a single SVG file

---

## What Has Been Tried and Failed / Key Decisions

- **JSZip (97 KB minified) was rejected** — too large to paste into Rise. Replaced with a hand-rolled ZIP creator (CRC32 + stored-file ZIP format) in ~60 lines. Works without any external library.
- **Wave amplitude formula** — initially used `H/2 - peakY` which gave zero amplitude at the default scale. Fixed by using a raised-cosine profile: `y = H - amp * ((1 - cos(2π·cycles·x/W)) / 2)` where `amp = H - peakY`. This guarantees the wave starts and ends at the baseline (`y=H` at `x=0` and `x=W`).
- **Layer scale** — set to `1 + i * 0.22` per layer index (not 0.2 as originally planned). Slightly larger step gives a more visible halo effect at small heights.

---

## What to Do Next (QA + Polish)

These are the likely things to check and fix after first visual review:

1. **Ornate shape** — the cubic Bezier crown shape is a first approximation. Compare against `BlockBlending Mockup.png` row 2 col 1 and adjust control point coefficients in `getShapePaths('ornate', ...)`.
2. **PNG transparency** — open any downloaded PNG in an image viewer that shows transparency (checkerboard). Confirm the background is transparent, not white.
3. **ZIP contents** — extract `rise-shapes.zip`, confirm 18 files (`{shape}-combined.svg` + `{shape}-combined.png` × 9), all open correctly.
4. **Rise paste test** — copy the full HTML, paste into a Rise Code block, confirm it renders without errors.
5. **Responsive layout** — at narrow widths (≤ 600 px), the grid collapses to 2 columns. Check it doesn't break the layout.
6. **Wave amplitude clamping** — the `waveAmp` slider max updates when height changes (`max = height/2`). Verify this updates correctly when height is changed in the Options section.
7. **Custom wave in ZIP** — confirm the custom wave SVG/PNG is included in the ZIP only when amplitude > 0.

---

## Architecture Quick Reference

```
rise_svg_maker.html  (23 KB, single file)
└── <script>
    ├── createZip(files)           hand-rolled ZIP (CRC32, stored, no compression)
    ├── state{}                    { mainHex, tintedHex, activeColour, height, layers }
    ├── hexToRgb / rgbToHex / tintColour / layerColors
    ├── getShapePaths(id, H, scale)  returns { top, bot } SVG path strings
    ├── _sineWave(H, pk, vl, cycles, steps)  shared helper for wave-a and wave-b
    ├── buildSVG(id, variant, colour, H, layers)  variant = 'top'|'bottom'|'combined'
    ├── initGrid()                 injects 9 shape cells into #shapesGrid
    ├── renderAllShapes()          re-renders all previews + custom wave
    ├── _triggerDownload(blob, filename)
    ├── _svgToPngBlob(svgStr, w, h)  → Promise<Blob> via canvas
    ├── downloadShape(id, fmt)     svg or png, combined variant
    ├── downloadZip()              all 9 shapes + custom wave → rise-shapes.zip
    ├── buildCustomWaveSVG()       uses waveAmp + waveFreq sliders
    ├── renderCustomWave()         updates #wavePreview
    └── downloadCustom(fmt)        svg or png for custom wave
```

## Potential Pain Points

- **SVG-to-PNG in Rise**: Canvas `drawImage` with SVG blob URLs works in Chrome. SVGs have explicit `width` and `height` attributes (required — `viewBox` alone is not enough for `drawImage` sizing).
- **Rise iframe height**: Body has `overflow-y: auto` so the tool scrolls within the Rise iframe.
- **Ornate shape cubic Beziers**: First approximation — may need visual tuning to match the mockup.
