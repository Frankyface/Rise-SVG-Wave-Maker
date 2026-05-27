# Step 07 — Download Buttons (SVG + PNG)

## Goal
Implement the per-shape `[svg]` and `[png]` download buttons. SVG is a direct blob download; PNG uses canvas to render the SVG then exports it.

## SVG Download

```js
function downloadFile(blob, filename) {
  const url = URL.createObjectURL(blob);
  const a   = document.createElement('a');
  a.href     = url;
  a.download = filename;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  setTimeout(() => URL.revokeObjectURL(url), 5000);
}

function downloadShapeSVG(shapeId) {
  const activeColour = state.activeColour === 'main' ? state.mainHex : state.tintedHex;
  const svgStr = buildSVG(shapeId, 'combined', activeColour, state.height, state.layers);
  const blob   = new Blob([svgStr], { type: 'image/svg+xml' });
  downloadFile(blob, `${shapeId}-combined.svg`);
}
```

## PNG Download

PNG export requires rendering the SVG onto an off-screen `<canvas>` element. The key constraint: the SVG **must** have explicit `width` and `height` attributes (not just `viewBox`) for `drawImage` to know the raster size. `buildSVG` already includes these.

```js
function svgToPngBlob(svgStr, width, height) {
  return new Promise((resolve, reject) => {
    const canvas  = document.createElement('canvas');
    canvas.width  = width;
    canvas.height = height;
    const ctx = canvas.getContext('2d');

    const blob   = new Blob([svgStr], { type: 'image/svg+xml' });
    const url    = URL.createObjectURL(blob);
    const img    = new Image();
    img.crossOrigin = 'anonymous';  // needed in some browsers even for blob URLs

    img.onload = () => {
      ctx.clearRect(0, 0, width, height);
      ctx.drawImage(img, 0, 0, width, height);
      URL.revokeObjectURL(url);
      canvas.toBlob(resolve, 'image/png');
    };
    img.onerror = reject;
    img.src = url;
  });
}

async function downloadShapePNG(shapeId) {
  const activeColour = state.activeColour === 'main' ? state.mainHex : state.tintedHex;
  const svgH  = state.height * 2;  // combined = double height
  const svgStr = buildSVG(shapeId, 'combined', activeColour, state.height, state.layers);

  try {
    const pngBlob = await svgToPngBlob(svgStr, 1920, svgH);
    downloadFile(pngBlob, `${shapeId}-combined.png`);
  } catch (e) {
    console.error('PNG export failed:', e);
    alert('PNG export failed. Try the SVG option instead.');
  }
}
```

## Unified Entry Point

The shape cells call `downloadShape(id, format)` — route to the right function:

```js
function downloadShape(shapeId, format) {
  if (format === 'svg') {
    downloadShapeSVG(shapeId);
  } else {
    downloadShapePNG(shapeId);
  }
}
```

## Notes
- `canvas.toBlob()` is async; we use a Promise wrapper so it fits the `async/await` pattern.
- PNG files will be large (1920 × `height*2` px uncompressed by canvas) — this is expected. The browser's `toBlob('image/png')` does apply PNG compression.
- In Rise's sandboxed iframe, `URL.createObjectURL` and canvas work fine in Chrome/Edge.
- If PNG export fails with a "tainted canvas" error, it means the SVG references external resources — our SVGs are self-contained so this should not occur.

## Verification
1. Click `[svg]` on any shape → file downloads as `hexagon-combined.svg`
2. Open the SVG in Chrome → see the shape at 1920×300 (or 1920×height*2)
3. Open the SVG in a vector tool (Inkscape, Illustrator) → confirm transparent background
4. Click `[png]` on any shape → file downloads as `hexagon-combined.png`
5. Open the PNG → confirm correct dimensions, correct colour, transparent background (checkerboard in an image viewer that shows transparency)

## Next Step
→ [Step 08 — ZIP Export](step-08-zip-export.md)
