# Step 02 — HTML Structure

## Goal
Create `rise_svg_maker.html` with the full page layout and CSS — four sections matching the mockup, no JS logic yet.

## Source File
Start from `tint_calculator.html` (214 lines). Create a new file `rise_svg_maker.html` — do NOT modify the original.

## Layout Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rise SVG Maker</title>
  <style>/* all CSS here */</style>
</head>
<body>

  <!-- SECTION A: Edit Colour -->
  <section id="section-colour" class="card">
    <h2>Edit colour</h2>
    <div class="colour-row">
      <!-- Main colour box -->
      <div class="colour-block">
        <div class="colour-swatch" id="swatch-main"></div>
        <div class="colour-hex" id="hex-main">#156082</div>
        <button class="select-btn active" id="select-main" onclick="selectColour('main')">select</button>
      </div>
      <!-- Tinted colour box -->
      <div class="colour-block">
        <div class="colour-swatch" id="swatch-tinted"></div>
        <div class="colour-hex" id="hex-tinted">#e9f6fb</div>
        <button class="select-btn" id="select-tinted" onclick="selectColour('tinted')">select</button>
      </div>
      <!-- Download whole pack -->
      <div class="colour-block download-block">
        <span>Download whole pack</span>
        <button class="select-btn" onclick="downloadZip()">select</button>
      </div>
    </div>
    <!-- Input row -->
    <div class="input-row">
      <input type="color" id="colorPicker" value="#156082">
      <span class="hash">#</span>
      <input type="text" id="hexInput" maxlength="6" placeholder="156082" value="156082">
      <button id="tintBtn" onclick="calculateTint()">Tint</button>
    </div>
    <div id="errorText" class="error-text"></div>
  </section>

  <!-- SECTION B: Options -->
  <section id="section-options" class="card">
    <h2>Options</h2>
    <div class="options-row">
      <label>
        Height
        <input type="number" id="optHeight" value="150" min="50" max="500" step="10">
        <span>px</span>
      </label>
      <label>
        Layers
        <input type="number" id="optLayers" value="1" min="1" max="5" step="1">
      </label>
    </div>
  </section>

  <!-- SECTION C: Shapes Grid -->
  <section id="section-shapes" class="card">
    <h2>Shapes</h2>
    <div class="shapes-grid" id="shapesGrid">
      <!-- 9 cells injected by JS -->
    </div>
  </section>

  <!-- SECTION D: Custom Wave -->
  <section id="section-custom" class="card">
    <h2>V2 Custom Wave</h2>
    <div class="custom-wave-controls">
      <label>
        Amplitude
        <input type="range" id="waveAmplitude" min="0" max="75" value="30">
        <span id="ampVal">30</span>px
      </label>
      <label>
        Frequency
        <input type="range" id="waveFrequency" min="1" max="10" value="3">
        <span id="freqVal">3</span>
      </label>
    </div>
    <div id="customWavePreview" class="wave-preview"></div>
    <div class="download-btns">
      <button onclick="downloadCustom('svg')">svg</button>
      <button onclick="downloadCustom('png')">png</button>
    </div>
  </section>

  <script>
    // JSZip inlined here (Step 01)
    // Application logic added in Steps 03–09
  </script>

</body>
</html>
```

## CSS Requirements

Key styles to include in `<style>`:

```css
* { box-sizing: border-box; }

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background: #f4f4f9;
  margin: 0;
  padding: 1rem;
  color: #333;
  overflow-y: auto;        /* critical for Rise iframe scrolling */
}

.card {
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.07);
  padding: 1.5rem;
  margin-bottom: 1.5rem;
}

h2 { margin-top: 0; font-size: 1.25rem; }

/* Colour section */
.colour-row { display: flex; gap: 2rem; align-items: flex-end; flex-wrap: wrap; }
.colour-block { display: flex; flex-direction: column; align-items: center; gap: 0.4rem; }
.colour-swatch {
  width: 120px; height: 80px;
  border-radius: 6px; border: 1px solid #ccc;
  background: #eee;
}
.colour-hex { font-family: monospace; font-size: 0.9rem; }
.select-btn {
  padding: 0.3rem 1rem;
  border: 1px solid #aaa; border-radius: 4px;
  background: #fff; cursor: pointer;
}
.select-btn.active { border-color: #156082; background: #e9f6fb; font-weight: bold; }
.download-block { margin-left: auto; }

/* Input row */
.input-row { display: flex; align-items: center; gap: 0.4rem; margin-top: 1rem; }
.hash { font-size: 1.2rem; color: #999; }
#hexInput {
  font-family: monospace; font-size: 1rem;
  padding: 0.4rem; border: 2px solid #ddd; border-radius: 6px;
  width: 120px; text-transform: uppercase;
}
#colorPicker { width: 40px; height: 36px; border: none; padding: 0; cursor: pointer; }
#tintBtn {
  padding: 0.4rem 0.9rem; background: #007bff; color: #fff;
  border: none; border-radius: 6px; cursor: pointer; font-weight: bold;
}
.error-text { color: #c00; font-size: 0.85rem; min-height: 1.2em; margin-top: 0.3rem; }

/* Options */
.options-row { display: flex; gap: 3rem; align-items: center; }
.options-row label { display: flex; align-items: center; gap: 0.5rem; font-size: 0.95rem; }
.options-row input[type=number] {
  width: 70px; padding: 0.3rem; border: 1px solid #ccc;
  border-radius: 4px; font-size: 0.95rem; text-align: center;
}

/* Shapes grid */
.shapes-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}
.shape-cell { display: flex; flex-direction: column; align-items: center; gap: 0.5rem; }
.shape-preview {
  width: 100%; aspect-ratio: 4/1;
  border: 1px solid #e0e0e0; border-radius: 4px;
  overflow: hidden; background: #fafafa;
}
.shape-preview svg { width: 100%; height: 100%; }
.shape-name { font-size: 0.8rem; color: #666; text-align: center; }
.download-btns { display: flex; gap: 0.4rem; }
.download-btns button {
  padding: 0.25rem 0.6rem; font-size: 0.8rem;
  border: 1px solid #aaa; border-radius: 4px;
  background: #fff; cursor: pointer;
}

/* Custom wave */
.custom-wave-controls { display: flex; flex-direction: column; gap: 0.8rem; margin-bottom: 1rem; }
.custom-wave-controls label { display: flex; align-items: center; gap: 0.5rem; }
.wave-preview { border: 1px solid #e0e0e0; border-radius: 4px; overflow: hidden; height: 120px; }
```

## Notes
- `overflow-y: auto` on body is essential — Rise renders the code block in an iframe with a fixed pixel height. Without this, content below the iframe height is unreachable.
- The shapes grid cells are injected by JS in Step 06 — for now the grid is empty.
- The `#colorPicker` input type `color` opens the OS native colour picker. It stays in sync with `#hexInput` via JS (Step 03).

## Verification
Open `rise_svg_maker.html` in Chrome. You should see:
- Four white cards stacked vertically
- Colour section with two swatches, a text input, and a colour picker
- Options section with height and layers inputs
- Empty shapes grid
- Custom wave section with two sliders

## Next Step
→ [Step 03 — Colour Utilities](step-03-colour-utilities.md)
