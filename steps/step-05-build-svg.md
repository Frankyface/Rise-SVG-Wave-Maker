# Step 05 — buildSVG()

## Goal
Implement `buildSVG(shapeId, variant, baseColour, H, numLayers)` — the central function that assembles a complete, valid SVG string with N layers of progressively lighter tints.

## Function Signature

```js
/**
 * @param {string} shapeId    - e.g. 'hexagon'
 * @param {string} variant    - 'top' | 'bottom' | 'combined'
 * @param {string} baseColour - active hex colour e.g. '#156082'
 * @param {number} H          - height in px (the single-half height)
 * @param {number} numLayers  - 1–5
 * @returns {string}          - complete SVG markup string
 */
function buildSVG(shapeId, variant, baseColour, H, numLayers) { ... }
```

## SVG Dimensions

| Variant | Width | Height |
|---------|-------|--------|
| top     | 1920  | H      |
| bottom  | 1920  | H      |
| combined| 1920  | H * 2  |

Always include explicit `width` and `height` attributes (not just `viewBox`) — required for canvas PNG rendering.

## Layer Scale Logic

Each additional layer extends outward. Scale factor per layer:
```
layerScale = 1 + (layerIndex * 0.2)
// Layer 1: scale = 1.0 (peak at H*0.5)
// Layer 2: scale = 1.2 (peak at H*0.5/1.2 ≈ H*0.417)
// Layer 3: scale = 1.4 (peak at H*0.5/1.4 ≈ H*0.357)
```

## Implementation

```js
function buildSVG(shapeId, variant, baseColour, H, numLayers) {
  const colours = layerColors(baseColour, numLayers);
  const svgH = variant === 'combined' ? H * 2 : H;

  // Build layer paths — outer layers first (drawn behind)
  const topLayers = [];
  const botLayers = [];

  for (let i = numLayers - 1; i >= 0; i--) {
    const scale  = 1 + i * 0.2;
    const colour = colours[i];
    const { topPath, botPath } = getShapePaths(shapeId, H, scale);
    topLayers.push(`<path d="${topPath}" fill="${colour}"/>`);
    botLayers.push(`<path d="${botPath}" fill="${colour}"/>`);
  }

  let innerSVG = '';

  if (variant === 'top' || variant === 'combined') {
    innerSVG += `<g>${topLayers.join('')}</g>`;
  }

  if (variant === 'bottom') {
    innerSVG += `<g>${botLayers.join('')}</g>`;
  }

  if (variant === 'combined') {
    // Bottom section is offset downward by H
    const botLayersOffset = botLayers.map(p =>
      p.replace('<path ', `<path transform="translate(0,${H})" `)
    );
    innerSVG += `<g>${botLayersOffset.join('')}</g>`;
  }

  return `<svg xmlns="http://www.w3.org/2000/svg" width="1920" height="${svgH}" viewBox="0 0 1920 ${svgH}">${innerSVG}</svg>`;
}
```

## Notes
- Layers are pushed to the array in reverse order (`numLayers-1` down to `0`) so that the outermost (lightest) layer is drawn first — it appears behind, with the innermost (darkest) layer on top.
- For `combined`, the bottom paths are translated down by `H` using SVG `transform="translate(0,H)"` so they sit in the bottom half of the doubled-height SVG.
- The `combined` variant total height is `H * 2` — the top image occupies `0..H`, the bottom image occupies `H..2H`.
- `layerColors` returns `[base, tint(base), tint(tint(base)), ...]`. Index `0` = innermost (darkest), which is drawn last (on top).

## Verification
In the browser console after Step 04 + 05 are wired in:
```js
const svg = buildSVG('hexagon', 'combined', '#156082', 150, 3);
console.log(svg);
// Should start with <svg xmlns="..." width="1920" height="300"...>
// Should contain 6 <path> elements (3 for top, 3 for bottom)
// First path in top group should have fill="#...light..." (outer layer)
// Last path in top group should have fill="#156082" (inner, darkest)
```

Also paste the SVG string into an online SVG viewer or open as a data URL:
```js
const w = window.open();
w.document.write(svg);
```
Should show a teal diamond/hexagon with lighter blue halos, at 1920×300.

## Next Step
→ [Step 06 — Live Preview](step-06-live-preview.md)
