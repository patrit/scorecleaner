# Score Cleaner

A single-file, fully client-side web app that cleans up scanned sheet music
and exports a tidier PDF. Drop in a scanned PDF, tune the enhancement
settings live, and download a cleaner, straightened, tightly-cropped copy of
the same pages. **Your PDFs never leave the browser.**

**Live demo:** <https://patrit.github.io/scalecleaner/>

![Score Cleaner screenshot](docs/screenshot.png)

## Why

Scanned parts are usually grey, low-contrast, slightly rotated, and carry
scanner artefacts (edge shadows, fold lines, stray specks). Reading them on a
tablet is unpleasant, and printing them wastes ink. Score Cleaner applies a
small, tunable image pipeline so the notes stay crisp while the paper goes
white and the page is squared up — without uploading anything or installing
anything.

## Features

- **Live side-by-side preview** — the raw page next to the enhanced result.
- **Automatic paper cleanup** — gently whitens the background while protecting
  the notation.
- **Brightness, Contrast, Background cleanup, Black point, Grayscale** controls.
- **Deskew** — estimates and removes small page rotations automatically.
- **Remove edge traces** — deletes thin scanner/fold lines that run along the
  page edges, without touching the music.
- **Fit to page width** — crops the empty margins and scales the score up,
  centred, using the detected staff lines as the width limit.
- **Zoom & pan** — magnify both previews together (100–400%) and drag to
  inspect fine detail while tuning.
- **Export enhanced PDF** — re-renders every page at high resolution, keeping
  the original page dimensions.

## Quick start

Use the hosted version at <https://patrit.github.io/scalecleaner/>, or run it
locally. The app is a single `index.html` file with no build step — serve it
statically and open it in a browser:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

`pdf.js` and `pdf-lib` are loaded from cdnjs at runtime, so the page needs
network access even though all PDF processing happens locally in your browser.

> Opening `index.html` directly via `file://` may be blocked by the browser's
> PDF worker/CORS rules — use the local server above.

## How to use

1. **Upload** — click “Upload a music sheet PDF” and pick a scanned PDF.
2. **Preview** — the left pane is the original, the right pane is the enhanced
   result. Use `←` / `→` (or the page counter) to move through pages.
3. **Tune the settings** — every change re-renders the enhanced preview
   immediately. Use the **Zoom** slider and drag inside a pane to inspect a
   passage up close; both panes stay in sync.
4. **Export** — click “Export enhanced PDF”. The download keeps each original
   page's size and writes one enhanced image per page.

Start from the defaults, then adjust only if needed:

- Background still grey → raise **Background cleanup**.
- Notes look washed out / too thin → raise **Contrast**, or lower **Black point**.
- Page looks dirty around the edges → keep **Remove edge traces** on.
- Scan is slightly tilted → keep **Deskew page** on.
- Big empty margins → enable **Fit to page width**.

**Reset settings** returns every control (and the zoom) to its default.

## Settings reference

| Control | Default | What it does |
| --- | --- | --- |
| Automatic paper cleanup | on | Whitens the paper background while keeping dark notation. |
| Fit to page width | on | Crops empty margins and scales the score up, centred. |
| Remove edge traces | on | Removes thin edge/fold lines that are not part of the music. |
| Deskew page | on | Detects and removes small page rotation (skipped when already straight). |
| Brightness | −16 | Shifts overall lightness (−60…60). |
| Contrast | 11 | Expands tonal range around mid-grey (−50…100). |
| Background cleanup | 35 | Strength of the paper-whitening step (0…100). |
| Black point | 100 | Darkens everything below this luminance toward black (0…220). |
| Grayscale output | on | Converts to greyscale; off keeps the original colours. |
| Zoom | 100% | Preview magnification only — never affects the export. |

## How it works

Everything is plain Canvas/JavaScript in `index.html`:

1. **Deskew** — dark pixels are projected along `u = y − x·tan(θ)` for
   candidate angles in ±6°; the angle whose projection is most concentrated is
   the page skew, and the page is rotated back. The angle is cached per page so
   slider changes don't re-estimate.
2. **Enhance** — applied in a fixed order: greyscale → contrast/brightness →
   automatic paper whitening → black-point darken → clamp.
3. **Remove edge traces** — long horizontal runs are grouped into bands; bands
   too short to be a five-line staff are whitened, and long vertical fold lines
   are removed (only outside the staff width, and never inside the notation).
4. **Fit to page width** — the five staff lines are detected from long
   horizontal runs and used as the horizontal limit, so a stray vertical line
   can't widen the crop. The ink bounding box sets the vertical extent, and a
   single scale factor keeps the aspect ratio, centred with a small margin.
5. **Export** — each page is re-rendered at scale 2, run through the same
   pipeline, encoded as JPEG (quality 0.96), and placed back at the original
   `page.view` dimensions.

## Privacy

PDF parsing, rendering and enhancement all happen locally in the browser. No
file is uploaded to any server. The only network requests are for the pinned
`pdf.js` / `pdf-lib` libraries on cdnjs.

## Limitations & tips

- Works best on **printed Western notation**. Handwritten scores and unusual
  notation may confuse the staff/ink detection.
- If a score is printed extremely close to the page edge, edge-trace removal or
  the fit crop can shave it — turn off **Remove edge traces** / **Fit to page
  width** for those pages.
- “Fit to page width” and “Remove edge traces” are most useful together.
- Deskew only corrects small rotations (up to ~6°); heavily skewed photos are
  out of scope.

## Project layout

```
index.html      the entire app (HTML + CSS + JS)
AGENTS.md       contributor notes for working on the file
docs/           README assets (screenshot)
```

There is no package manager, build step, test suite, or backend. Verification
is manual: serve the file, upload a PDF, and page through it.

## Third-party

- [pdf.js](https://mozilla.github.io/pdf.js/) `3.11.174` — PDF rendering (cdnjs).
- [pdf-lib](https://github.com/Hopding/pdf-lib) `1.17.1` — PDF generation (cdnjs).

Both are loaded from cdnjs at runtime; keep their pinned versions in sync (the
pdf.js main script and its worker must match).

## License

Released under the [MIT License](LICENSE). The third-party libraries above are
loaded from cdnjs at runtime and remain under their own licenses.
