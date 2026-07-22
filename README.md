# quick-screens

Quick editor for screens that automatically produces every configuration you
need from a single source image — a title slide, a darkened background, and the
crops for different display regions.

**Live app:** https://c3assembly.github.io/quick-screens/ &nbsp;*(after the first
deploy — see [Deployment](#deployment))*

## What it does

A single static web page that runs **entirely in your browser** — the image
never leaves your machine, and every output is rendered client-side on a
`<canvas>`. Adapted from [squish-left](https://github.com/c3assembly/squish-left).

**Inputs**

1. A **1920×1080 image** (drop or click to choose; other sizes are scaled to
   fit inside a 1920×1080 frame — letterboxed with black bars — and you'll get
   a warning).
2. A **font** file — `.ttf`, `.otf`, `.woff`, or `.woff2` (optional; falls back
   to a selectable system font).
3. A **preach title** — the text drawn onto the title slide.

**Outputs** (generated automatically, each downloadable as PNG):

| # | Output        | Size        | Description                                            |
|---|---------------|-------------|--------------------------------------------------------|
| 1 | Title slide   | 1920×1080   | The image with the preach title drawn in the chosen font. |
| 2 | 30% darker    | 1920×1080   | The image with brightness reduced by 30% (a black overlay at 30% alpha). |
| 3 | Banner crop   | 1920×600    | Center crop of the image.                              |
| 4 | Side panel    | 675×1080    | Center crop of the image.                              |
| 5 | Original      | native      | The untouched source image (downloads the exact bytes you provided). |

The title is adjustable: font size, color, drop shadow, vertical position
(top / center / bottom) and horizontal alignment (left / center / right), with
automatic word-wrapping to fit the frame.

## Usage

Open the live app (or `index.html` locally — no build step, no dependencies),
drop in an image, add a font and title, then download the outputs individually
or all at once with **Download all**.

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
