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
- Type or pick any hex colour — the hex input and colour picker stay in sync (pasted values like `#3355AA` are cleaned automatically)
- Click **Apply** to set the brand colour and auto-generate a 90% tint
- Click either **swatch card** (Main / Tint 90%) to choose the base colour for all shapes
- A **horizontal colour spectrum** (base → white) shows a handle per layer — drag it, or focus it and use **arrow keys** (Shift for bigger steps, Home/End to snap), to set each layer's colour anywhere between full colour and white
- The tool's UI accent colour follows your chosen brand colour

### Palette
- Save up to 8 brand colours and re-apply any of them with one click
- Each chip shows **WCAG contrast badges** against white and dark course backgrounds (3:1 minimum for graphics) so accessibility failures are caught before upload
- The palette travels inside share links, so a whole team can work from the same swatches

### Geometry
- **Height** — set the divider height (50–500 px, default 150 px). Changing height preserves each layer's peak in absolute pixels and warns via toast if a peak had to be clamped
- **Layers** — stack up to 5 layers via the −/+ stepper, each with its own colour and peak height
- Per-layer **peak height inputs** — set exactly how many pixels each layer rises from the baseline, independently
- **Flip horizontal** — mirrors every shape (turns Slant Left into Slant Right, mirrors Arrow and the irregular wave, etc.)
- **Gradient fills** — each layer fills with a vertical gradient from its colour toward a lighter tint instead of a flat colour

### Seam backdrop (banding fix)
Rise designers' classic pain: two blocks with different background colours meet at a hard seam. Turn on **Seam backdrop**, set the two pickers to the background colours of the Rise blocks **above** and **below** the divider, and the export fills behind the shapes so the image blends seamlessly into both blocks — no more hand-building masking images in PowerPoint.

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
- **Copy** — copies the raw SVG markup straight to the clipboard (with a fallback for sandboxed iframes)
- **▼ expand** — reveals individual top-half and bottom-half downloads

PNG output has a transparent background — previews sit on a checkerboard so you can see it. Every download confirms with a toast notification.

### Export options (sidebar panel)
- **Filename prefix** — optional, prepended in front of everything else, e.g. `acme-course`
- **PNG scale** — 1× (1920 px) or **2× retina** (3840 px) for high-DPI displays
- **Skip Rise compression** — appends `_NOPROCESS_` to filenames; Rise then uploads the file untouched instead of re-compressing it, keeping vector edges crisp

Every filename always includes the current **main brand colour hex code**, e.g. `156082-hexagon-combined.svg`, or with a prefix set: `acme-course-156082-hexagon-combined.svg`. That way re-exporting after a colour change never collides with (or gets confused for) an earlier batch sitting in the same downloads folder.

### Custom wave
A separate wave builder with:
- **Amplitude** slider — peak height in px (capped at half the canvas height)
- **Frequency** slider — number of wave cycles across 1920 px (1–10)
- **Irregularity** slider + re-roll button — deterministic, seeded organic variation so the wave stops looking machine-perfect; the same seed always reproduces the same wave (and survives share links)
- Live preview, SVG/PNG download, copy-to-clipboard, and a **▼ expand** button revealing individual top-half and bottom-half downloads (SVG + PNG), matching the shape cards

**Saved waves** — click **+ Save current** to snapshot the whole look (brand colour, layer colours/peaks, height, flip, gradient, and the amplitude/frequency/irregularity/seed sliders) as a thumbnail chip below the wave stage. Click a chip anytime to load it back into the editor and keep tweaking — nothing else on screen changes (your palette, seam backdrop, and export settings are left alone). Up to 8 saved waves, and they travel inside share links just like the palette does.

### Randomise
The **Randomise** button generates a fresh composition — layer count, peak heights, colour spread, wave settings, flip — while keeping your brand colour untouched.

### Crop-safety preview
Rise crops full-width images per breakpoint rather than scaling them. The **Full / Tablet / Phone** toggle above the gallery simulates the centre crop at smaller breakpoints so you can check nothing important lives at the edges.

### Share links
**Share link** encodes the entire configuration (colours, layers, geometry, wave, palette, export settings) into the URL and copies it — send it to a teammate and they get your exact setup. Nothing is stored anywhere; the link *is* the save file.

### Undo / redo
Every committed change is history-tracked — use the header buttons or **Ctrl+Z / Ctrl+Y** (60 steps, in-memory).

### Download whole pack
The **Export all · ZIP** button in the header exports every shape in **all three variants** — combined, top, and bottom — as both SVG and PNG (9 shapes × 3 variants × 2 formats = 54 files), plus the custom wave in the same three variants and two formats (if amplitude > 0), all honouring the hex/prefix/scale/`_NOPROCESS_` filename settings, into a single `rise-shapes.zip`. A live "Generating… (n/total)" counter tracks progress since this is a larger batch than a single download.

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
