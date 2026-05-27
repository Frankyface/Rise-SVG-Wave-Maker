# Step 09 — Custom Wave (V2)

## Goal
Wire up the custom wave sliders so the live preview updates in real time, and implement `downloadCustom()` for SVG and PNG export of the custom wave shape.

## Custom Wave Formula

```
y(x) = baseline - amplitude * sin(2π * frequency * x / W)
```
Where:
- `baseline = H / 2` — center of the image height
- `amplitude` — from slider (0 to H/2 px)
- `frequency` — from slider (1–10 cycles across 1920px)
- `W = 1920`

## buildCustomWaveSVG()

This function builds the combined SVG (top + bottom) using the current slider values:

```js
function buildCustomWaveSVG() {
  const amplitude = parseInt(document.getElementById('waveAmplitude').value) || 0;
  const frequency = parseInt(document.getElementById('waveFrequency').value) || 3;
  const H   = state.height;
  const svgH = H * 2;
  const baseColour = state.activeColour === 'main' ? state.mainHex : state.tintedHex;
  const colours = layerColors(baseColour, state.layers);

  function wavePath(flip, layerScale = 1) {
    const amp = amplitude * layerScale;
    const baseline = H / 2;
    const steps = 300;
    const pts = [];
    for (let i = 0; i <= steps; i++) {
      const x = (i / steps) * W;
      const y = baseline - amp * Math.sin(2 * Math.PI * frequency * i / steps);
      pts.push(`L ${x.toFixed(1)},${y.toFixed(1)}`);
    }
    if (!flip) {
      // Top image: fill below the wave
      return `M 0,${H} ${pts.join(' ')} L ${W},${H} Z`;
    } else {
      // Bottom image: fill above the wave (mirror — fill from 0 down to wave)
      const mirrorPts = [];
      for (let i = 0; i <= steps; i++) {
        const x = (i / steps) * W;
        const y = baseline + amp * Math.sin(2 * Math.PI * frequency * i / steps);
        mirrorPts.push(`L ${x.toFixed(1)},${y.toFixed(1)}`);
      }
      return `M 0,0 ${mirrorPts.join(' ')} L ${W},0 Z`;
    }
  }

  // Build layers (outer first)
  const topPaths = [];
  const botPaths = [];
  for (let i = state.layers - 1; i >= 0; i--) {
    const scale = 1 + i * 0.2;
    topPaths.push(`<path d="${wavePath(false, scale)}" fill="${colours[i]}"/>`);
    botPaths.push(`<path d="${wavePath(true,  scale)}" fill="${colours[i]}"/>`);
  }

  const botOffset = botPaths.map(p =>
    p.replace('<path ', `<path transform="translate(0,${H})" `)
  );

  return `<svg xmlns="http://www.w3.org/2000/svg" width="1920" height="${svgH}" viewBox="0 0 1920 ${svgH}">` +
    `<g>${topPaths.join('')}</g>` +
    `<g>${botOffset.join('')}</g>` +
    `</svg>`;
}
```

## Live Preview Wiring

```js
function renderCustomWave() {
  const preview = document.getElementById('customWavePreview');
  if (!preview) return;

  // Update displayed slider values
  const amp  = document.getElementById('waveAmplitude').value;
  const freq = document.getElementById('waveFrequency').value;
  document.getElementById('ampVal').textContent  = amp;
  document.getElementById('freqVal').textContent = freq;

  // Also clamp amplitude max to half the current height
  const maxAmp = Math.floor(state.height / 2);
  document.getElementById('waveAmplitude').max = maxAmp;

  const svgStr = buildCustomWaveSVG();
  // Show at preview scale
  const scaledSvg = svgStr
    .replace('width="1920"', 'width="100%"')
    .replace(`height="${state.height * 2}"`, 'height="100%"');
  preview.innerHTML = scaledSvg;
}

// Wire up slider events
document.getElementById('waveAmplitude').addEventListener('input', renderCustomWave);
document.getElementById('waveFrequency').addEventListener('input', renderCustomWave);

// Also re-render when colour/options change — hook into renderAllShapes
const _origRenderAll = renderAllShapes;
renderAllShapes = function() {
  _origRenderAll();
  renderCustomWave();
};
```

## Download Buttons

```js
async function downloadCustom(format) {
  const svgStr = buildCustomWaveSVG();
  if (format === 'svg') {
    const blob = new Blob([svgStr], { type: 'image/svg+xml' });
    downloadFile(blob, 'custom-wave-combined.svg');
  } else {
    try {
      const pngBlob = await svgToPngBlob(svgStr, 1920, state.height * 2);
      downloadFile(pngBlob, 'custom-wave-combined.png');
    } catch (e) {
      console.error('Custom wave PNG failed:', e);
      alert('PNG export failed.');
    }
  }
}
```

## Initial Render

Add to the init sequence:
```js
initShapesGrid();
calculateTint();
renderCustomWave();  // ← add this
```

## Verification
1. Open in Chrome and scroll to the V2 Custom Wave section
2. Move the Amplitude slider → the wave preview updates in real time
3. Move the Frequency slider → more/fewer peaks visible in the preview
4. Change the main colour and click Tint → the custom wave re-renders in the new colour
5. Click `[svg]` → downloads `custom-wave-combined.svg`, opens correctly in browser
6. Click `[png]` → downloads `custom-wave-combined.png`
7. Set amplitude to 0 → the preview shows a flat line (rectangle)

## Next Step
→ [Step 10 — Test & Polish](step-10-test-and-polish.md)
