# Step 06 — Live Preview (Shapes Grid)

## Goal
Inject the 9 shape cells into the grid and implement `renderAllShapes()` — so every time the colour or options change, all shape thumbnails update instantly.

## Cell HTML Structure

Each cell in the grid looks like:
```html
<div class="shape-cell" id="cell-hexagon">
  <div class="shape-preview" id="preview-hexagon">
    <!-- SVG injected here -->
  </div>
  <div class="shape-name">Hexagon</div>
  <div class="download-btns">
    <button onclick="downloadShape('hexagon','svg')">svg</button>
    <button onclick="downloadShape('hexagon','png')">png</button>
  </div>
</div>
```

## Implementation

```js
// ── Shapes Grid ─────────────────────────────────────────────────

function initShapesGrid() {
  const grid = document.getElementById('shapesGrid');
  grid.innerHTML = SHAPES.map(s => `
    <div class="shape-cell" id="cell-${s.id}">
      <div class="shape-preview" id="preview-${s.id}"></div>
      <div class="shape-name">${s.label}</div>
      <div class="download-btns">
        <button onclick="downloadShape('${s.id}','svg')">svg</button>
        <button onclick="downloadShape('${s.id}','png')">png</button>
      </div>
    </div>
  `).join('');
}

function renderAllShapes() {
  const activeColour = state.activeColour === 'main' ? state.mainHex : state.tintedHex;
  SHAPES.forEach(s => {
    const preview = document.getElementById(`preview-${s.id}`);
    if (!preview) return;

    // Build a 'combined' SVG for the preview
    const svgStr = buildSVG(s.id, 'combined', activeColour, state.height, state.layers);

    // Scale preview via viewBox — the SVG is 1920×(height*2) but we display it small
    // Replace the fixed width/height with 100%/auto for the preview thumbnail
    const previewSvg = svgStr
      .replace('width="1920"', 'width="100%"')
      .replace(`height="${state.height * 2}"`, 'height="100%"')
      .replace('style=""', '');

    preview.innerHTML = previewSvg;
  });
}

// Initialise grid on page load
initShapesGrid();
```

## Important: Call Order

Make sure `calculateTint()` (which calls `renderAllShapes()`) is called **after** `initShapesGrid()`, otherwise the preview elements won't exist yet.

Recommended init sequence at the bottom of `<script>`:
```js
initShapesGrid();
calculateTint();   // sets state.mainHex/tintedHex and renders all shapes
```

## Notes
- The preview `<div class="shape-preview">` has `aspect-ratio: 4/1` in CSS (see Step 02). The SVG inside has `width="100%"` and `height="100%"`, so it fills the container proportionally.
- The SVG `viewBox` is `0 0 1920 {H*2}` — this ensures the content scales correctly even at thumbnail size.
- `renderAllShapes()` is called from: `calculateTint()`, `selectColour()`, and the options change handlers — all wired in Step 03.

## Verification
1. Open in Chrome
2. The grid shows 9 shape thumbnails, each rendered in the default teal colour
3. Change the height to 250 → all thumbnails update (taller shapes)
4. Change layers to 3 → all thumbnails show lighter outer rings
5. Enter a different colour and click Tint → shapes re-render in the new colour
6. Click "select" under the tinted colour → shapes re-render in the lighter colour

## Next Step
→ [Step 07 — Download Buttons](step-07-download-buttons.md)
