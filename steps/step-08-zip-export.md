# Step 08 — ZIP Export

## Goal
Implement `downloadZip()` — collects SVG and PNG for all 9 shapes (combined variant), packages them into a ZIP using the inlined JSZip library, and triggers a download.

## Prerequisite
JSZip must be inlined in the `<script>` block (Step 01). Verify with `typeof JSZip !== 'undefined'` in console before starting this step.

## File Naming Convention

For each shape, the ZIP includes:
```
{shapeId}-combined.svg
{shapeId}-combined.png
```

Example for all 9 shapes:
```
rise-shapes/
  hexagon-combined.svg
  hexagon-combined.png
  octagon-combined.svg
  octagon-combined.png
  ellipse-combined.svg
  ellipse-combined.png
  ornate-combined.svg
  ornate-combined.png
  wave-a-combined.svg
  wave-a-combined.png
  wave-b-combined.svg
  wave-b-combined.png
  slant-left-combined.svg
  slant-left-combined.png
  arrow-combined.svg
  arrow-combined.png
  slant-right-combined.svg
  slant-right-combined.png
```

## Implementation

```js
async function downloadZip() {
  const activeColour = state.activeColour === 'main' ? state.mainHex : state.tintedHex;
  const zip = new JSZip();
  const folder = zip.folder('rise-shapes');

  // Show a simple status message while generating
  const btn = document.querySelector('[onclick="downloadZip()"]');
  const originalText = btn ? btn.textContent : '';
  if (btn) btn.textContent = 'Generating…';

  try {
    for (const shape of SHAPES) {
      const svgH   = state.height * 2;
      const svgStr = buildSVG(shape.id, 'combined', activeColour, state.height, state.layers);

      // Add SVG (text)
      folder.file(`${shape.id}-combined.svg`, svgStr);

      // Add PNG (binary blob → ArrayBuffer)
      const pngBlob = await svgToPngBlob(svgStr, 1920, svgH);
      const pngBuffer = await pngBlob.arrayBuffer();
      folder.file(`${shape.id}-combined.png`, pngBuffer, { binary: true });
    }

    // Include custom wave if amplitude > 0
    const amp = parseInt(document.getElementById('waveAmplitude').value);
    if (amp > 0) {
      const waveSvg = buildCustomWaveSVG();
      folder.file('custom-wave-combined.svg', waveSvg);
      const waveH = state.height * 2;
      const wavePng = await svgToPngBlob(waveSvg, 1920, waveH);
      const waveBuffer = await wavePng.arrayBuffer();
      folder.file('custom-wave-combined.png', waveBuffer, { binary: true });
    }

    const zipBlob = await zip.generateAsync({ type: 'blob' });
    downloadFile(zipBlob, 'rise-shapes.zip');
  } catch (e) {
    console.error('ZIP generation failed:', e);
    alert('ZIP export failed: ' + e.message);
  } finally {
    if (btn) btn.textContent = originalText;
  }
}
```

## Notes
- `pngBlob.arrayBuffer()` converts the Blob to an ArrayBuffer so JSZip can store it as binary.
- All 9 shapes are processed sequentially (`for...of` + `await`) to avoid overwhelming the browser with 9 simultaneous canvas operations.
- The ZIP is created in memory and downloaded as a single blob — no server required.
- The folder `rise-shapes/` inside the ZIP keeps the files organized when extracted.
- `buildCustomWaveSVG()` is defined in Step 09.

## Verification
1. Set a colour and click "Download whole pack"
2. The button shows "Generating…" while processing (~2–5 seconds for 9 PNG renders)
3. A file `rise-shapes.zip` downloads
4. Extract the ZIP — should contain a `rise-shapes/` folder with 18 files (9 SVG + 9 PNG)
5. Open any SVG — correct shape, correct colour, 1920×(height*2) dimensions
6. Open any PNG — same, with transparent background

## Next Step
→ [Step 09 — Custom Wave](step-09-custom-wave.md)
