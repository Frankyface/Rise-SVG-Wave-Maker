# Step 01 — Inline JSZip

## Goal
Obtain the minified JSZip 3.10.1 source and prepare it for inlining into the HTML file's `<script>` block.

## Why
The ZIP export feature ("Download whole pack") requires a client-side ZIP library. Rise Code blocks are sandboxed with no network access, so the library must be pasted directly into the file. No `<script src>` allowed.

## Instructions

### Option A — Fetch from CDN (preferred)
1. Open a browser and navigate to:
   `https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js`
2. Select all, copy the entire minified JS source (~26KB, one long line)
3. Paste it at the **top** of the `<script>` block in `rise_svg_maker.html`, before any application code

### Option B — Fetch via curl / PowerShell
```powershell
Invoke-WebRequest -Uri "https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js" `
  -OutFile "jszip.min.js"
```
Then read the file content and paste it into the script block.

### Option C — Use WebFetch tool
If using Claude Code, use WebFetch to retrieve the source. Note: the response may be truncated if the output token limit is hit. If truncated, try fetching it in smaller chunks or use Option B instead.

## Verification
After inlining, add this test snippet temporarily after the JSZip source to confirm it loaded:
```js
const testZip = new JSZip();
testZip.file("hello.txt", "Hello World");
testZip.generateAsync({type:"blob"}).then(blob => console.log("JSZip OK, size:", blob.size));
```
Open the HTML in Chrome DevTools → Console should print `JSZip OK, size: 178` (or similar).
Remove the test snippet after confirming.

## Output
- JSZip minified source pasted at the top of `<script>` in `rise_svg_maker.html`
- No `<script src>` tags referencing CDN URLs

## Next Step
→ [Step 02 — HTML Structure](step-02-html-structure.md)
