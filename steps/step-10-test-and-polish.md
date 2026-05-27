# Step 10 — Test & Polish

## Goal
End-to-end verification of the complete tool, plus minor polish fixes before the file is considered ready to paste into Rise.

---

## Functional Test Checklist

### Section A — Edit Colour
- [ ] Enter `156082`, click Tint → Main swatch = `#156082`, Tinted = `#E9F6FB`
- [ ] Colour picker opens and updates the hex input on change
- [ ] Hex input updates the colour picker while typing
- [ ] Pressing Enter triggers Tint calculation
- [ ] Invalid hex (e.g. `ZZZZZZ`) shows a red error message
- [ ] Clicking "select" under Tinted marks it active (highlighted border/bg)
- [ ] Clicking "select" under Main switches active back to Main

### Section B — Options
- [ ] Changing Height → all 9 shape previews update
- [ ] Changing Layers to 3 → shapes show outer lighter rings
- [ ] Height clamped to 50–500 on blur
- [ ] Layers clamped to 1–5 on blur

### Section C — Shapes Grid
- [ ] All 9 cells render thumbnails with correct shape profiles
- [ ] Hexagon looks like a diamond (two diagonals)
- [ ] Octagon looks like a chamfered peak
- [ ] Ellipse looks like a smooth arc
- [ ] Wave A shows gentle waves
- [ ] Wave B shows more pronounced/frequent waves
- [ ] Slant Left diagonal goes high-left to low-right
- [ ] Arrow / chevron peak is at 75% across
- [ ] Slant Right diagonal goes low-left to high-right
- [ ] `[svg]` button downloads a valid SVG file
- [ ] SVG opens in Chrome at 1920×(height*2) with transparent bg
- [ ] `[png]` button downloads a valid PNG file
- [ ] PNG has correct dimensions and transparent background

### Section D — Custom Wave
- [ ] Amplitude slider updates the wave height in real time
- [ ] Frequency slider changes number of peaks in real time
- [ ] Wave respects active colour selection
- [ ] Wave re-renders when colour or options change
- [ ] `[svg]` and `[png]` download correctly

### ZIP Export
- [ ] "Download whole pack" button shows "Generating…" while processing
- [ ] ZIP file downloads as `rise-shapes.zip`
- [ ] ZIP extracts to `rise-shapes/` folder with 18 files (9 SVG + 9 PNG)
- [ ] All 18 files open correctly
- [ ] Custom wave files included if amplitude > 0

---

## Rise Compatibility Checks

1. Open `rise_svg_maker.html` in Chrome
2. Open DevTools → Console → confirm **zero errors** on load
3. In DevTools, set the viewport to a narrow width (e.g. 800px) → tool should not overflow horizontally (use `overflow-x: hidden` if needed)
4. Copy the **entire** file contents (Ctrl+A, Ctrl+C)
5. In Articulate Rise, add a **Code** block and paste
6. Confirm the tool renders inside the Rise block without errors
7. Test Tint, shape downloads, and ZIP within Rise

---

## Known Rise Constraints

| Issue | Fix |
|-------|-----|
| Tool taller than iframe | Body has `overflow-y: auto` (set in Step 02) |
| External CDN blocked | JSZip is inlined (set in Step 01) |
| File size too large | If Rise has a character limit, minify the HTML — remove all whitespace from the JSZip block and compress CSS comments |

---

## Polish Items

### Ornate shape tuning
The ornate shape uses cubic Bezier curves — visually compare against the mockup (`BlockBlending Mockup.png`) and adjust control point coefficients in `getShapePaths('ornate', ...)` until it matches the 4-pointed decorative style.

### Responsive grid
On narrow viewports (< 600px), the 3-column grid should collapse to 1 column:
```css
@media (max-width: 600px) {
  .shapes-grid { grid-template-columns: 1fr; }
  .colour-row { flex-direction: column; }
}
```

### Button loading states
The individual `[png]` buttons can freeze for 0.5–2s while canvas renders. Add a brief loading indicator:
```js
async function downloadShapePNG(shapeId) {
  const btns = document.querySelectorAll(`#cell-${shapeId} button`);
  btns.forEach(b => b.disabled = true);
  try {
    // ... existing PNG logic
  } finally {
    btns.forEach(b => b.disabled = false);
  }
}
```

### File naming with colour
Optionally suffix filenames with the active hex so the user knows which colour was used when they extract the ZIP:
```
hexagon-combined-156082.svg
```
Implement by adding `const colourTag = activeColour.replace('#','')` to the filename.

---

## Final File Check

Before declaring done:
- [ ] Only ONE `<script>` tag in the file
- [ ] No `<link>` or `<script src>` tags pointing to external URLs
- [ ] No inline `fetch()` calls or `XMLHttpRequest` to external URLs
- [ ] File opens and works correctly when loaded as a local file (`file://` URL)
- [ ] File opens and works correctly when embedded in a Rise Code block

---

## Done!

The file `rise_svg_maker.html` is complete and ready to paste into Rise.
