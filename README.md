# bifolium

**Read two PDFs in lockstep and see what actually changed. One HTML file, no install, nothing leaves your machine.**

A bifolium is a sheet folded once into two conjoined leaves: two pages joined at the fold. **bifolium** joins two versions of a document at the fold. Drop them into your browser and it shows them side by side with synchronized scrolling, word-level difference highlighting, moved-text detection, and PDF comment display. Built for the real-world case that breaks most diff tools: the same document re-typeset with a different font or template, where every line breaks in a new place.

## Features

- **True side-by-side view**, not an overlay. Each PDF renders in its own pane with lazy page rendering, so 200+ page documents stay fast and memory-friendly.
- **Whole-document word diff.** The diff runs across the entire document, not page by page, so a paragraph that pushed onto the next page is matched, not flagged.
- **Typesetting-aware matching.** Words hyphenated across line breaks are rejoined before comparison, and ligatures, curly quotes and soft hyphens are normalized. Two versions of a thesis compiled with different fonts diff cleanly instead of lighting up every page.
- **Patience-anchored diff engine.** Unique words shared by both documents form a skeleton and only the segments between them are diffed. Two 57,000-word documents compare in well under a second, and the engine never silently gives up and marks everything.
- **Moved-text detection.** A paragraph deleted in one place and inserted in another is shown as a single violet *moved* entry, origin on the left, destination on the right, instead of a false delete plus add.
- **Header and footer suppression.** Repeating page furniture (page numbers, running heads) is auto-detected and excluded, so renumbered pages do not flood the change list. One click includes it again.
- **Content-aware synchronized scrolling.** Matched words build a position map between the documents, so panes stay aligned even when paragraphs grew or shrank. A manual align mode pins your own offset when you want it.
- **Focus mode.** Collapse unchanged pages to stubs and review a 126-page document by looking at the six pages that differ. Click any stub to expand it.
- **Visual (pixel) diff layer.** An optional overlay that rasterizes page pairs and marks regions that differ visually. Pages are paired through the matched-text sync map, so an inserted page does not throw off every comparison after it. Catches swapped images and layout shifts that text diffing cannot see, and gives scanned PDFs at least a coarse comparison.
- **PDF comments.** Sticky notes, highlights and other annotations from both files render in place with author, date and threaded replies.
- **Exports.** A self-contained HTML report with the change table and page images with highlights burned in (ready to email or print), plus JSON and CSV of the change list.
- **Change navigation.** A tick per change on the central fold, a filterable change list with character-level previews for replacements, and n / p keyboard navigation.

## Quick start

1. Download `bifolium.html`.
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Drop your original PDF on the left, the revised one on the right.

That is the entire installation.

### Fully offline use

The app itself runs 100% locally; the only network access is loading two libraries from cdnjs on first load. To remove even that:

1. Download these two files next to the HTML:
   - https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js
   - https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js
   - https://cdnjs.cloudflare.com/ajax/libs/jsdiff/5.1.0/diff.min.js
2. In `bifolium.html`, change the two `<script src="https://cdnjs...">` tags and the `workerSrc` line to the local filenames.

## How it compares

| | bifolium | Browser text-diff tools (pdf.js based) | Pixel tools (diff-pdf, PdfDiff.js) | Desktop apps (PDFComp, DiffPDF) | Acrobat Pro |
|---|---|---|---|---|---|
| Runs locally, no upload | yes | yes | yes / varies | yes | yes |
| No install, single file | yes | mostly | varies | no (build / installer) | no (subscription) |
| Survives re-typesetting (hyphenation, font change) | **yes** | no | no | no | partly |
| Cross-page reflow handled | **yes** (whole-doc diff) | rarely (page-by-page) | no | varies | yes |
| Moved-text detection | **yes** | no | no | no | limited |
| Header/footer noise suppression | **yes** | no | n/a | no | yes |
| Content-aware sync scroll + manual align | **yes** | basic | no | partial | n/a (report) |
| Collapse unchanged pages | **yes** | no | no | no | no |
| PDF comments displayed | **yes** | no | no | no | yes |
| Text + pixel diff in one tool | **yes** | no | pixel only | text only | yes |
| Shareable report with highlighted page images | **yes** | some (text reports) | PDF overlay | no | yes |

## How the diff works

1. pdf.js extracts the text layer. Glyph fragments are merged back into runs, split into words with bounding boxes, and words hyphenated across line breaks are rejoined into single tokens that keep both fragments' geometry.
2. Comparison keys are normalized (NFKC, quote unification, hyphen stripping) so typesetting artifacts compare equal.
3. Repeating headers, footers and page numbers are detected by digit-masked line signatures in the top and bottom page bands and excluded from the token stream (toggleable).
4. Words unique to both documents are chained (longest increasing subsequence) into anchors; a Myers diff (jsdiff) runs only on the short segments between anchors. This keeps the comparison near-linear and prevents the classic failure where a large edit distance makes the tool mark the whole document as changed.
5. Identical deleted and inserted blocks are paired into moves. Matched words also build the piecewise position map that drives synchronized scrolling.

## Limitations

- The text diff needs a text layer. Scanned PDFs without OCR fall back to view-only plus the pixel layer.
- Highlight boxes are approximate on proportional fonts (per-character widths are averaged within a run); rotated or vertical text gets misplaced boxes.
- The pixel layer pairs pages through the matched-text sync map (falling back to your manual alignment, then 1:1 order), so inserted or deleted pages do not desynchronize it. It is intentionally noisy when the two files use different fonts; it is meant for image and layout changes, not re-typeset text.
- Word-level granularity: pure formatting changes (bold, color) are invisible to the text diff (the pixel layer catches them).

## Privacy

Both PDFs are parsed, compared and rendered in your browser. No uploads, no analytics, no accounts. Exports are generated locally.

## License

**GNU Affero General Public License, version 3** (AGPL-3.0-only). See [LICENSE](LICENSE).

In plain terms: bifolium is open source. Anyone may use it for anything, also at work, and may change and share it.
If you pass it on or offer it to others, changed or unchanged, on a website or inside a product, you do so under the
same license: your version's source stays open and the copyright notice stays in it. Comparisons and reports you
make with it are yours.

If you want to build bifolium into a product without those conditions, a commercial license is available: write to
hello@tellurion.at.

Versions published before 26 November 2026 were under the PolyForm Noncommercial License 1.0.0.

The app loads two third-party libraries at runtime from cdnjs: [pdf.js](https://mozilla.github.io/pdf.js/) (Apache-2.0) and [jsdiff](https://github.com/kpdecker/jsdiff) (BSD-3-Clause). They are not distributed in this repository; if you vendor them for offline use, include their license files alongside.

## Roadmap ideas

- OCR fallback for scanned PDFs via tesseract.js
- Selectable text layer for copy and paste
- In-document search across both panes
- Ignore-case and ignore-numbers diff options
- Web Worker offload for parsing very large files

## Made by

bifolium is a free tool by [Tellurion](https://tellurion.at), a one-person studio in Vienna that also makes the learning apps LoreLeaf and LearnHub Studio. Legal notice: [tellurion.at/imprint](https://tellurion.at/imprint/).

If bifolium saves you time, you can leave a tip on [Ko-fi](https://ko-fi.com/tellurion) (card, PayPal, Apple Pay) or use the Sponsor button on this repository. It is never required.
