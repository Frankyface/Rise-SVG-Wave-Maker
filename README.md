# Rise SVG Wave Maker

A single-file browser tool for generating layered SVG and PNG shape dividers for use in **Articulate Rise** eLearning courses.

Pick a brand colour, choose a shape, set your layers — download ready-to-use assets at 1920 px wide.

---

## How to use

**As a standalone tool**
Open `rise_svg_maker.html` directly in Chrome or Edge. No install, no server, no dependencies.

**Inside Articulate Rise**
Copy the entire contents of `rise_svg_maker.html` and paste it into a Rise **Code block**. The tool runs fully self-contained inside the iframe.

---

## Features

### Colour
- Type or pick any hex colour — the hex input and colour picker stay in sync
- Click **Apply** to set the brand colour and auto-generate a 90% tint
- Click either **swatch card** (Main / Tint 90%) to choose the base colour for all shapes
- A **horizontal colour spectrum** (base → white) shows a draggable handle per layer — drag to freely set each layer's colour anywhere between full colour and white
- The tool's UI accent colour follows your chosen brand colour

### Geometry
- **Height** — set the divider height (50–500 px, default 150 px)
- **Layers** — stack up to 5 layers via the −/+ stepper, each with its own colour and peak height
- Per-layer **peak height inputs** — set exactly how many pixels each layer rises from the baseline, independently

### 9 shape profiles

| Shape | Edge profile |
|-------|-------------|
| Hexagon | Two diagonals meeting at a centre peak |
| Octagon | Diagonal — short flat — diagonal (chamfered peak) |
| Ellipse | Smooth quadratic Bézier arc |
| Ornate | Cubic Bézier crown: side bumps, concave dips, centre peak |
| Wave A | Raised-cosine wave, 2 cycles across 1920 px |
| Wave B | Raised-cosine wave, 4 cycles across 1920 px |
| Slant Left | Triangle — tall on the left, tapers to nothing on the right |
| Arrow | Flat band that tapers diagonally on the right |
| Slant Right | Triangle — tall on the right, tapers to nothing on the left |

Each shape cell shows a live preview that updates as you change any option.

### Download options
Every shape card has:
- **SVG / PNG** — combined file (top edge + bottom edge stacked, height × 2)
- **▼ expand** — reveals individual top-half and bottom-half downloads

PNG output has a transparent background — previews sit on a checkerboard so you can see it. Every download confirms with a toast notification.

### Custom wave
A separate wave builder with:
- **Amplitude** slider — peak height in px (capped at half the canvas height)
- **Frequency** slider — number of wave cycles across 1920 px (1–10)
- Live preview that updates as you drag
- SVG and PNG download

### Download whole pack
The **Export all · ZIP** button in the header exports all 9 shapes (SVG + PNG each) plus the custom wave (if amplitude > 0) into a single `rise-shapes.zip`.

---

## How the shapes work

Each shape is defined as a **top half** and a **bottom half** — two SVG paths for a 1920 × H canvas.

- **Top half** — coloured region fills from the bottom edge upward to the decorative peak. Place at the top of a Rise section.
- **Bottom half** — coloured region fills from the top edge downward to the decorative valley. Place at the bottom of a Rise section.
- **Combined** — both halves stacked in one file (1920 × 2H). Most convenient for most Rise placements.

### Layer system
When you use more than one layer, shapes are drawn outer-first:

- The outermost layer (highest index, lightest colour, largest peak) is drawn behind
- The innermost layer (Layer 1, darkest, smallest peak by default) sits on top

You control both the **colour** of each layer (via the spectrum handles) and the **peak height** in px (via the inputs in Options). This lets you create anything from a subtle halo to a bold multi-tone band.

---

## Technical notes

| Constraint | Detail |
|------------|--------|
| Self-contained | Single HTML file — all CSS and JS inline, zero external CDN links |
| Output width | Fixed 1920 px (Rise full-width standard) |
| ZIP | Hand-rolled ZIP creator (CRC32 + stored format) — no library needed |
| PNG export | SVG → `<canvas>` → PNG blob via `canvas.toBlob()` |
| Browser target | Modern Chromium (Chrome / Edge) — the same engine Rise uses |
| Frameworks | None — vanilla JS only |

---

## Files in this repo

| File | Purpose |
|------|---------|
| `rise_svg_maker.html` | The complete tool — open this or paste into Rise |
| `tint_calculator.html` | Original reference tool (do not modify) |
| `master-plan.md` | Full project spec and architecture notes |
| `handoff.md` | Session handoff log and QA checklist |
| `BlockBlocking Mockup.png` | UI reference mockup |
| `LAyers.pdf` | Layer system visual reference |
| `steps/` | Per-step implementation guides (step 01–10) |
