# Step 03 — Colour Utilities

## Goal
Implement all colour-related functions and wire up the tint calculator UI (colour picker ↔ hex input sync, tint button, Select buttons).

## Functions to Implement

Add these to the `<script>` block (after JSZip):

```js
// ── Colour Utilities ────────────────────────────────────────────

function hexToRgb(hex) {
  hex = hex.replace('#', '');
  return {
    r: parseInt(hex.substring(0, 2), 16),
    g: parseInt(hex.substring(2, 4), 16),
    b: parseInt(hex.substring(4, 6), 16)
  };
}

function rgbToHex({r, g, b}) {
  return '#' + [r, g, b].map(v => v.toString(16).padStart(2, '0').toUpperCase()).join('');
}

function tint(hex) {
  const {r, g, b} = hexToRgb(hex);
  const p = 0.9;
  return rgbToHex({
    r: Math.round(r + p * (255 - r)),
    g: Math.round(g + p * (255 - g)),
    b: Math.round(b + p * (255 - b))
  });
}

// Returns array of N hex colours: [original, tint1, tint2, ...]
function layerColors(hex, n) {
  const colours = [hex];
  for (let i = 1; i < n; i++) {
    colours.push(tint(colours[i - 1]));
  }
  return colours;
}
```

## State Variables

```js
// ── App State ───────────────────────────────────────────────────
let state = {
  mainHex: '#156082',
  tintedHex: '#e9f6fb',
  activeColour: 'main',   // 'main' | 'tinted'
  height: 150,
  layers: 1
};
```

## UI Wiring

```js
// ── Colour UI ───────────────────────────────────────────────────

const hexInputEl     = document.getElementById('hexInput');
const colorPickerEl  = document.getElementById('colorPicker');
const swatchMain     = document.getElementById('swatch-main');
const swatchTinted   = document.getElementById('swatch-tinted');
const hexMainEl      = document.getElementById('hex-main');
const hexTintedEl    = document.getElementById('hex-tinted');
const errorTextEl    = document.getElementById('errorText');
const selectMainBtn  = document.getElementById('select-main');
const selectTintedBtn= document.getElementById('select-tinted');

// Colour picker → hex input sync
colorPickerEl.addEventListener('input', () => {
  const hex = colorPickerEl.value.replace('#', '').toUpperCase();
  hexInputEl.value = hex;
});

// Hex input → colour picker sync (while typing)
hexInputEl.addEventListener('input', () => {
  const hex = hexInputEl.value.toUpperCase();
  if (/^[0-9A-F]{6}$/.test(hex)) {
    colorPickerEl.value = '#' + hex;
    errorTextEl.textContent = '';
  }
});

hexInputEl.addEventListener('keydown', e => {
  if (e.key === 'Enter') calculateTint();
});

function calculateTint() {
  const hex = hexInputEl.value.toUpperCase();
  if (!/^[0-9A-F]{6}$/.test(hex)) {
    errorTextEl.textContent = 'Please enter a valid 6-digit hex code.';
    return;
  }
  errorTextEl.textContent = '';
  state.mainHex   = '#' + hex;
  state.tintedHex = tint(state.mainHex);

  swatchMain.style.backgroundColor   = state.mainHex;
  swatchTinted.style.backgroundColor = state.tintedHex;
  hexMainEl.textContent   = state.mainHex;
  hexTintedEl.textContent = state.tintedHex;
  colorPickerEl.value     = state.mainHex;

  renderAllShapes();  // defined in Step 06
}

function selectColour(which) {
  state.activeColour = which;
  selectMainBtn.classList.toggle('active',   which === 'main');
  selectTintedBtn.classList.toggle('active', which === 'tinted');
  renderAllShapes();
}

// ── Options ─────────────────────────────────────────────────────

const heightEl = document.getElementById('optHeight');
const layersEl = document.getElementById('optLayers');

heightEl.addEventListener('change', () => {
  state.height = Math.max(50, Math.min(500, parseInt(heightEl.value) || 150));
  heightEl.value = state.height;
  renderAllShapes();
});

layersEl.addEventListener('change', () => {
  state.layers = Math.max(1, Math.min(5, parseInt(layersEl.value) || 1));
  layersEl.value = state.layers;
  renderAllShapes();
});

// ── Init ────────────────────────────────────────────────────────
calculateTint();
```

## Notes
- `renderAllShapes()` is called at the end of `calculateTint()` and `selectColour()`. It will be defined in Step 06 — add a stub `function renderAllShapes() {}` for now so the page doesn't error.
- The active colour used for shape generation is: `state.activeColour === 'main' ? state.mainHex : state.tintedHex`

## Verification
1. Open in Chrome
2. Type `156082` in the hex input and click Tint
3. Confirm Main swatch = `#156082` (teal), Tinted swatch = `#E9F6FB` (light blue)
4. Confirm the colour picker wheel updates to `#156082`
5. Click the colour picker, pick a different colour → hex input updates
6. Click "select" under the tinted colour → that button gets active styling

## Next Step
→ [Step 04 — Shape Path Generators](step-04-shape-paths.md)
