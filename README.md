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
some browsers block that from `file://` pages.

## What's new: AI background removal

The "Remove background" step now has a one-click **✨ Auto-remove background (AI)**
button. It runs [@imgly/background-removal](https://github.com/imgly/background-removal-js)
fully client-side in the visitor's browser (WASM + ONNX) — no image data is ever sent
to a server. It automatically finds and cuts out the subject, which works on real
photos and gradients, not just flat colors.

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

## Also improved in this pass

- **Feathered edges** — a new "Edge feather" slider softens the cutoff between kept
  and removed pixels (for both the magic wand and auto-remove), instead of a hard,
  jagged cut.
- **Auto-remove edges** now samples many points around the full perimeter of the
  image (not just the 4 corners), grouped by color, so gradient or multi-tone
  backgrounds get picked up too.
- **Soften edges** button — a small blur applied only to the alpha channel near
  transparency boundaries, to smooth jagged cutout edges (useful after both AI and
  manual removal).
- **Undo** (button + Ctrl/Cmd-Z) — steps back through recent brush strokes, wand
  clicks, and AI/auto removals per image, in addition to the existing full "Reset
  this image" which reverts to the original upload.

## Everything else

Unchanged from the original: batch upload, sheet-splitting into individual stickers,
crop/aspect ratio tools, brightness/contrast/saturation adjustments, and ZIP export
of the whole batch as 512px transparent PNG/WEBP.
