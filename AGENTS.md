# AGENTS.md

Score Cleaner is a **single-file** client-side web app: everything (HTML, CSS, JS) lives in `index.html`. There is no package manager, build step, test suite, lint config, or backend. Do not invent `npm`/`make` commands.

## Running / verifying

- Serve statically and open in a browser: `python3 -m http.server 8000` → http://localhost:8000
- Verification is manual: upload a PDF, drag sliders, page through, click "Export enhanced PDF".
- `pdf.js` and `pdf-lib` load from cdnjs at runtime, so the page needs network access even though PDF processing is local (PDFs never leave the browser).

## Things easy to get wrong

- **Pinned CDN versions must match.** `pdf.js` and its worker are both `3.11.174`; bumping the main script requires updating `pdfjsLib.GlobalWorkerOptions.workerSrc` to the same version.
- **`defaults` in JS must stay in sync with the HTML control attributes** (`value=` / `checked`). Reset reads `defaults`; initial load reads the HTML. Change one without the other and the initial and reset states diverge.
- **DOM IDs are wired via the `$` helper** and inline `onclick`/`addEventListener` handlers. Renaming an ID means updating every reference.
- **Renders are dropped, not queued.** `renderCurrentPage()` early-returns when `rendering` is true, and every slider `input` event calls it. Rapid slider moves skip intermediate frames — this is intentional throttling; don't "fix" it by removing the guard without adding debouncing.
- **`enhance(source, target, options)` mutates the target canvas** and applies steps in a fixed order: grayscale → contrast/brightness → auto paper whitening → black-point darken → clamp. Reordering changes output.
- **Export preserves original page dimensions** from `page.view` (`[2]-[0]`, `[3]-[1]`), re-renders every page at scale 2, encodes JPEG quality 0.96, and zeroes canvas sizes after each page to free memory. Keep that pattern for large PDFs.
- File validation requires `file.type === "application/pdf"`; some browsers report an empty type for valid PDFs.
