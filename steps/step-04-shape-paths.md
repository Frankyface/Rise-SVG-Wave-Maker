# Step 04 — Shape Path Generators

## Goal
Implement a path generator function for each of the 9 shapes. Each function returns an SVG `<path d="...">` string that traces the coloured region for a **top image** variant (transparent above the edge, coloured below).

## Coordinate System

All shapes are drawn in a canvas of:
- **Width**: `W = 1920` (fixed)
- **Height**: `H = height` (from state, default 150)

For a **top image**:
- The edge profile `f(x)` defines where the colour starts — above this line is transparent, below is coloured
- The minimum y value (highest point of the edge) must be ≤ `H * 0.5` — i.e. the peak sits at or above 50% of image height
- The path closes along the bottom edge (`y = H`) to form a filled shape

**Top image path template:**
```
M 0,H  [edge points from left to right]  L W,H  Z
```
i.e. start at bottom-left, trace the edge profile, close at bottom-right, then back to start.

**Bottom image**: mirror the y-coordinates (flip vertically).
```
M 0,0  [edge points from left to right]  L W,0  Z
```

## Shape Definitions

Add these to the `<script>` block:

```js
// ── Shape Path Generators ────────────────────────────────────────
// Each function returns { topPath, bottomPath }
// topPath: SVG path d string for the top-edge divider
// bottomPath: SVG path d string for the bottom-edge divider

const W = 1920;

function getShapePaths(shapeId, H, layerScale = 1) {
  // layerScale: outer layers use scale > 1 to extend the peak higher/lower
  // For top: peakY = H * 0.5 / layerScale (lower value = higher peak)
  // For bottom: valleyY = H - (H * 0.5 / layerScale)
  const peakY   = H * 0.5 / layerScale;
  const valleyY = H - peakY;
  const mid     = W / 2;

  switch (shapeId) {

    case 'hexagon': {
      // Two diagonals meeting at center peak
      // Left edge rises from (0,H) to (mid,peakY), right edge falls to (W,H)
      const topPath = `M 0,${H} L ${mid},${peakY} L ${W},${H} Z`;
      const botPath = `M 0,0 L ${mid},${valleyY} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'octagon': {
      // Chamfered peak: diagonal | short flat | diagonal
      // Flat section spans middle 30% of width
      const flatW  = W * 0.15;
      const x1 = mid - flatW, x2 = mid + flatW;
      const topPath = `M 0,${H} L ${x1},${peakY} L ${x2},${peakY} L ${W},${H} Z`;
      const botPath = `M 0,0 L ${x1},${valleyY} L ${x2},${valleyY} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'ellipse': {
      // Smooth arc — use SVG arc command
      // rx = W/2 (half width), ry = H/2 - peakY (arc depth)
      const ry = H / 2 - peakY;
      const topPath = `M 0,${H} A ${W/2},${ry} 0 0 1 ${W},${H} Z`;
      const botPath = `M 0,0 A ${W/2},${ry} 0 0 0 ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'ornate': {
      // 4-pointed decorative shape with concave side notches
      // Center peak, concave indentations at quarter points, slight bottom notch
      const qW = W * 0.25;
      const notchY = H * 0.8; // notch sits low (concave)
      const sideY = H * 0.65; // mid-height on sides
      const topPath = [
        `M 0,${H}`,
        `C ${qW * 0.5},${H} ${qW * 0.8},${notchY} ${qW},${sideY}`,
        `C ${qW * 1.2},${sideY * 0.5} ${mid * 0.8},${peakY} ${mid},${peakY}`,
        `C ${mid * 1.2},${peakY} ${qW * 2.8},${sideY * 0.5} ${qW * 3},${sideY}`,
        `C ${qW * 3.2},${notchY} ${qW * 3.5},${H} ${W},${H}`,
        `Z`
      ].join(' ');
      const topFlip = topPath
        .replace(new RegExp(`${H}`, 'g'), '__H__')
        .replace(new RegExp(`${peakY}`, 'g'), `__P__`)
        // Mirror y: y' = H - y
        // We'll compute the mirrored path explicitly
      ;
      // Bottom path: mirror all y values
      const mirrorY = y => H - y;
      const botPath = [
        `M 0,0`,
        `C ${qW * 0.5},0 ${qW * 0.8},${mirrorY(notchY)} ${qW},${mirrorY(sideY)}`,
        `C ${qW * 1.2},${mirrorY(sideY * 0.5)} ${mid * 0.8},${valleyY} ${mid},${valleyY}`,
        `C ${mid * 1.2},${valleyY} ${qW * 2.8},${mirrorY(sideY * 0.5)} ${qW * 3},${mirrorY(sideY)}`,
        `C ${qW * 3.2},${mirrorY(notchY)} ${qW * 3.5},0 ${W},0`,
        `Z`
      ].join(' ');
      return { topPath, botPath };
    }

    case 'wave-a': {
      // Gentle sine wave — 2 full cycles
      const cycles = 2;
      const amplitude = (H / 2 - peakY);
      const baseline = H / 2;
      const points = [];
      const steps = 200;
      for (let i = 0; i <= steps; i++) {
        const x = (i / steps) * W;
        const y = baseline - amplitude * Math.sin(2 * Math.PI * cycles * i / steps);
        points.push(`${i === 0 ? 'L' : 'L'} ${x.toFixed(1)},${y.toFixed(1)}`);
      }
      const topPath = `M 0,${H} ${points.join(' ')} L ${W},${H} Z`;
      // Bottom: reflect y values around H/2
      const botPoints = [];
      for (let i = 0; i <= steps; i++) {
        const x = (i / steps) * W;
        const y = baseline + amplitude * Math.sin(2 * Math.PI * cycles * i / steps);
        botPoints.push(`L ${x.toFixed(1)},${y.toFixed(1)}`);
      }
      const botPath = `M 0,0 ${botPoints.join(' ')} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'wave-b': {
      // More pronounced wave — 4 cycles, higher amplitude
      const cycles = 4;
      const amplitude = (H / 2 - peakY);
      const baseline = H / 2;
      const steps = 200;
      const topPoints = [], botPoints = [];
      for (let i = 0; i <= steps; i++) {
        const x = (i / steps) * W;
        const yTop = baseline - amplitude * Math.sin(2 * Math.PI * cycles * i / steps);
        const yBot = baseline + amplitude * Math.sin(2 * Math.PI * cycles * i / steps);
        topPoints.push(`L ${x.toFixed(1)},${yTop.toFixed(1)}`);
        botPoints.push(`L ${x.toFixed(1)},${yBot.toFixed(1)}`);
      }
      const topPath = `M 0,${H} ${topPoints.join(' ')} L ${W},${H} Z`;
      const botPath = `M 0,0 ${botPoints.join(' ')} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'slant-left': {
      // Diagonal edge: high on left (peakY) descending to H on right
      const topPath = `M 0,${H} L 0,${peakY} L ${W},${H} Z`;
      const botPath = `M 0,0 L 0,${valleyY} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'arrow': {
      // V-shape / chevron pointing right
      // Left edge is at H, peaks at 75% across at peakY, then down to H at right
      const apexX = W * 0.75;
      const topPath = `M 0,${H} L ${apexX},${peakY} L ${W},${H} Z`;
      const botPath = `M 0,0 L ${apexX},${valleyY} L ${W},0 Z`;
      return { topPath, botPath };
    }

    case 'slant-right': {
      // Diagonal edge: low on left (H) rising to peakY on right — mirror of slant-left
      const topPath = `M 0,${H} L ${W},${peakY} L ${W},${H} Z`;
      const botPath = `M 0,0 L ${W},${valleyY} L ${W},0 Z`;
      return { topPath, botPath };
    }

    default:
      return { topPath: `M 0,${H} L ${W},${H} Z`, botPath: `M 0,0 L ${W},0 Z` };
  }
}
```

## Shape Registry
Also define the catalogue that the grid will use:

```js
const SHAPES = [
  { id: 'hexagon',    label: 'Hexagon' },
  { id: 'octagon',    label: 'Octagon' },
  { id: 'ellipse',    label: 'Ellipse' },
  { id: 'ornate',     label: 'Ornate' },
  { id: 'wave-a',     label: 'Wave A' },
  { id: 'wave-b',     label: 'Wave B' },
  { id: 'slant-left', label: 'Slant Left' },
  { id: 'arrow',      label: 'Arrow' },
  { id: 'slant-right',label: 'Slant Right' },
];
```

## Notes
- `layerScale` for each layer: Layer 1 = 1.0, Layer 2 = 1.2, Layer 3 = 1.4, etc. (increases by 0.2 per layer). This pushes the peak higher (lower y value) for outer layers, creating the expanding ring effect.
- The ornate shape uses cubic Bezier curves — tweak the control point coefficients visually until it looks like the mockup's 4-pointed decorative shape.
- Wave shapes use polyline-style `L` commands (200 steps) rather than `C` (cubic) commands, which is fine for SVG smoothness at this resolution.

## Verification
In the browser console:
```js
console.log(getShapePaths('hexagon', 150, 1));
// Should return { topPath: "M 0,150 L 960,75 L 1920,150 Z", botPath: "M 0,0 L 960,75 L 1920,0 Z" }
```

## Next Step
→ [Step 05 — buildSVG](step-05-build-svg.md)
