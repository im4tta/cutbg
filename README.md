# Sticker Cropper

A single-file, static web app for batch-cropping stickers: transparent PNG/WEBP export,
512px max side, multi-sticker sheet splitting, and background removal.

## Hosting

This is one self-contained file, `index.html`. Any static host works — no build step,
no server code:

- **Drag-and-drop hosts:** Netlify Drop, Vercel, Cloudflare Pages, GitHub Pages
- **Anything else:** upload `index.html` to any static file server / S3 bucket / nginx `root`

Just make sure `index.html` is served over `http://` or `https://` (not opened as a
`file://` path) — the AI background removal feature loads its model over HTTPS and
some browsers block that from `file://` pages. Everything else (crop, split, manual
cutout tools, export) works fine from `file://`.

## The interface

Built around one happy path — **upload → remove background → download** — with everything
else tucked away until asked for:

- **Empty state that explains itself.** The canvas starts as a hero panel with the three
  steps, a big upload button, and the privacy promise, instead of a bare drop target.
- **Files land from anywhere.** Drag onto any part of the page, paste with `Ctrl/Cmd-V`,
  use the upload button, or the `+` tile in the batch strip.
- **Simple by default, "Pro tools" on demand.** The toggle in the top bar reveals the
  manual brush/wand tools, the sheet splitter and the colour sliders. The preference is
  remembered in `localStorage`. New visitors only see the AI cutout, the crop frame and
  export.
- **Collapsible sections** instead of six always-open panels, with export pinned to a
  sticky footer and a mirrored "Download all" in the top bar.
- **Live feedback.** Every slider shows its value, status messages surface as toasts so
  they can't scroll out of view, and a progress line runs under the top bar while the AI
  model works.
- **Keyboard + a11y.** `←/→` walks the batch, `Ctrl/Cmd-Z` undoes, `[` / `]` resize the
  brush, `V/W/E/R` pick tools, `?` opens help. Tool buttons expose `aria-pressed`,
  sections expose `aria-expanded`, focus rings are visible, and labels are wired to inputs.
- **Responsive.** The canvas is fluid and always square, and the panel stacks under the
  stage below 860px.
- **Light / dark / system themes.** The 🌗 button in the top bar cycles system → light →
  dark and remembers the choice. Light is the default; a tiny inline script in `<head>`
  resolves the saved preference into `html[data-theme]` before the first paint, so there
  is no flash of the wrong theme.
- **Preview surface.** The transparency checkerboard, the dimming outside the crop frame,
  the frame accents and the region overlays are all read from the CSS custom properties
  and repainted when the theme changes, so the canvas never looks glued on from another
  design. The checker is larger and lower-contrast than the classic 8px grid, the stage
  behind it carries a subtle dot texture, corner brackets mark the crop edge, and a
  hairline ring frames the preview.

The editing engine (cutouts, splitting, crop maths, export) is unchanged — this pass only
reorganised how it's presented.

## AI background removal

The **✨ Remove background** button is the primary action. It runs [@imgly/background-removal](https://github.com/imgly/background-removal-js)
fully client-side in the visitor's browser (WASM + ONNX) — no image data is ever sent
to a server. It automatically finds and cuts out the subject, which works on real
photos and gradients, not just flat colors.

### The import map is required

`@imgly/background-removal` keeps **onnxruntime-web as a peer dependency** and imports it
by bare specifier. Loaded straight from a CDN with no bundler, the browser cannot resolve
that specifier, so every cutout used to die with:

```
TypeError: Failed to resolve module specifier 'onnxruntime-web'
```

`index.html` therefore ships an `<script type="importmap">` that points `onnxruntime-web`
and `onnxruntime-web/webgpu` at the exact onnxruntime build pinned in
`@imgly/background-removal@1.5.8`'s `peerDependencies`
(`1.21.0-dev.20250114-228dd16893`). Keep those two versions in step if you upgrade either
one — a mismatch shows up as "Failed to create session".

Verified end to end in headless Chrome over `http://`: model download plus cutout in
~19s on a cold cache, and the exported 512px PNG came back ~89% transparent with the
subject fully opaque in the middle and alpha 0 in the corners.

Notes:
- The first time it's used, the browser downloads a ~40–80MB model file (from IMG.LY's
  CDN, cached afterward by the browser). This requires the visitor to have internet
  access; if they're fully offline, the button will show an error and the manual tools
  still work as before.
- There's a checkbox to apply it to every image in the batch in one go.
- The AI library is free to use under the AGPL license for the hosted/CDN model setup
  used here. If you want to remove that dependency, or need a different license for a
  closed-source deployment, see IMG.LY's site (https://img.ly) for commercial options,
  or self-host the model files per their docs.

## Cutout quality tools (under "Fine-tune by hand")

- **Feathered edges** — the "Edge feather" slider softens the cutoff between kept
  and removed pixels (for both the magic wand and auto-remove), instead of a hard,
  jagged cut.
- **Clear edges** samples many points around the full perimeter of the image (not just
  the 4 corners), grouped by color, so gradient or multi-tone backgrounds get picked up too.
- **Soften edges** button — a small blur applied only to the alpha channel near
  transparency boundaries, to smooth jagged cutout edges (useful after both AI and
  manual removal).
- **Undo** (button + Ctrl/Cmd-Z) — steps back through recent brush strokes, wand
  clicks, and AI/auto removals per image. **Start over** reverts an image all the way
  back to the original upload.

## Everything else

Unchanged from the original: batch upload, sheet-splitting into individual stickers,
crop/aspect ratio tools, brightness/contrast/saturation adjustments, and ZIP export
of the whole batch as 512px transparent PNG/WEBP.
