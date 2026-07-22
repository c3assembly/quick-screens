# quick-screens

Quick editor for screens that automatically produces every configuration you
need from a single source image, as a 3×3 grid of treatment × frame size.

**Live app:** https://c3assembly.github.io/quick-screens/ &nbsp;*(after the first
deploy — see [Deployment](#deployment))*

## What it does

A single static web page that runs **entirely in your browser** — the image
never leaves your machine, and every output is rendered client-side on a
`<canvas>`. Adapted from [squish-left](https://github.com/c3assembly/squish-left).

**Inputs**

1. A **1920×1080 image** (drop or click to choose; other sizes are center-cropped
   to fill each output frame — you'll get a warning if the aspect ratio isn't 16:9,
   since some edges may be cut off).
2. A **font** file — `.ttf`, `.otf`, `.woff`, or `.woff2` (optional; falls back
   to a selectable system font).
3. A **preach title** — the text drawn onto the Title row.

**Outputs**: a 3×3 grid, each cell downloadable as PNG — rows are a treatment,
columns are a frame size, and every cell is cover-cropped from center (fills
the frame completely, no letterboxing anywhere):

|              | Full (1920×1080) | Midtown LED (1920×600) | Downtown LED (675×1080) |
|--------------|-------------------|-------------------------|---------------------------|
| **Title**    | Image + preach title, own font-size slider per column | same, own slider | same, own slider |
| **Darker**   | Image darkened by one shared ☀️/🌑 slider | same, shared | same, shared |
| **Original** | Untouched image | same, cropped | same, cropped |

The title is adjustable: color, outline, vertical position (top / center /
bottom), horizontal alignment (left / center / right), and **font size
independently per column** — each Title-row card has its own vertical slider,
since a title made for the Full frame won't necessarily fit the narrower LED
crops. Word-wrapping is automatic to fit each frame.

The Darker row instead shares **one** vertical slider (in the row label,
leftmost column) across all 3 of its cells — a vertical ☀️ (bright) to 🌑
(dark) control, 0–90%.

The Midtown LED column has 480px of vertical slack (a 600px-tall crop out of
a 1080px-tall source) — a **Top / Mid / Bot** toggle above that column picks
where the crop window sits, applied across all 3 rows.

## Usage

Open the live app (or `index.html` locally — no build step, no dependencies),
drop in an image, add a font and title, then download cells individually, or
all nine bundled into one ZIP with **Download all**.

## Deployment

Pushing to `main` triggers the
[`Deploy to GitHub Pages`](.github/workflows/deploy-pages.yml) workflow, which
publishes the site automatically. The workflow also runs on the
`major/prototype` branch so the change can be previewed before merge (remove
that trigger once merged).

The workflow calls `actions/configure-pages` with `enablement: true`, which
enables GitHub Pages (Source = "GitHub Actions") automatically on the first run.
If your org restricts that, enable it once manually under
**Settings → Pages → Source → "GitHub Actions"**.
