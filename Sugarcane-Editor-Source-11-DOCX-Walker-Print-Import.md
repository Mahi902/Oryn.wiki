# Source 11: DOCX DOM Walker, TXT/JPG/Print Export, Import Flow (lines 24000-24800)

Continues the `DX` OOXML writer from [[Source 10|Sugarcane-Editor-Source-10-Lazy-Build-Page-Manager-Rulers-Designs-DOCX-Start]]. The DOCX exporter walks computed styles of the live DOM and emits WordprocessingML directly.

## Image and drawing helpers

| Function | Does |
| --- | --- |
| `rasterEl` (tail) | Inline `<svg>`: clones, adds `xmlns`/`xlink`, forces `viewBox`/`width`/`height`, replaces `currentColor` with computed `color`, loads as `data:image/svg+xml`. Canvas scale `min(2, 3000/max(w,h))`; raster `<img>` capped at 3000 px longest side |
| alpha rule | PNG/WebP/GIF/SVG keep alpha (PNG output). Opaque sources with `B.quality < 1` are flattened on white and re-encoded JPEG |
| `drawingXml(B, rid, w, h, alt, anchor)` | `<w:drawing>`; size in EMU (`w * EMU`). `anchor` true = `wp:anchor` with `behindDoc="1"` (overlays/watermarks), else `wp:inline`. `alt` becomes `descr` |
| `imageRun(part, el, w, h, hrefRid, anchor)` | Rasterizes, scales down to `part.maxW` when not anchored, stores `word/media/imageN.ext`, adds an image relationship, returns a `<w:r>` |

## Style mapping

| Function | Maps |
| --- | --- |
| `runPr(cs, el, extra)` | First font-family name to `rFonts`; weight >= 600 bold; italic/oblique; small-caps; color; letter-spacing (px x 15 twips); size = px x 1.5 half-points (min 2); underline (skipped on `.spell-error`); line-through; background to `shd`; super/subscript |
| `pPr(cs, o)` | Options `style`, `keepNext`, `numId`/`ilvl`, `borders`, `shade`, `before`/`after`, `left`/`right`, `hanging`, `sect`. Spacing from margins; line height = `lh/fs * 240` (min 120, `auto` rule); indent from padding+margin plus `text-indent`; `jc` from `text-align` (justify = `both`) |
| `textRun(cs, el, text, pre, extraRPr)` | Applies `text-transform` (upper/lower/capitalize). `pre` mode splits on `\n`/`\t` into `<w:br/>`/`<w:tab/>` |
| `bdrXml(cs)` | Four border sides to `pBdr` (skips `none`/`hidden`/0 width; default color `000000`) |
| `isBlockDisp(d)` | Block unless `inline*`, `contents`, `ruby`, `none`, `table-cell`, `table-row` |

Constants: `INLINE_TAGS` (span, a, b, strong, i, em, u, s, sub, sup, code, mark, small, font, img, br ...), `SKIP_TAGS` (script, style, template, noscript, link, meta, head, iframe, object, embed, audio, video).

**`isSkippable(el)`** drops: skip tags; classes `watermark`, `resize-handle`, `sc-remote-caret`, `page-break-ui`, `sc-page-restricted-overlay`; `data-export="skip"`; `data-no-export`.

## `blocks(part, root, ctx)` - main walker

Builds paragraphs from a run buffer `cur`; `flush()` writes `<w:p>`. Per node:

| Node | Output |
| --- | --- |
| Text | Whitespace collapsed (unless `pre`), zero-width spaces removed, leading space trimmed at paragraph start |
| `display:none`, `visibility:hidden` (non-img) | Skipped |
| `position:absolute` without `img`/`svg` inside | Skipped |
| `<a href>` inline | Walks children with `inh.link`; `http(s):`, `mailto:`, `tel:` become `<w:hyperlink>` (external rel); `#anchors` keep text only |
| `br` | `<w:br/>`; `wbr` ignored |
| `img`/`svg`/`canvas` | Needs non-zero size (falls back to `naturalWidth/Height`); nested svg skipped; wrapped in hyperlink via `imgExportHref(el)` or the surrounding link |
| `input` | checkbox/radio to ☒ ☐ ◉ ○; password to bullets; hidden dropped; text shows value, else placeholder (grey `9E9E9E`) or blanks, underlined when filled |
| `select` | Selected option labels + ▾ |
| `textarea` | Value/placeholder, underlined, pre mode |
| `button` | `[ label ]` bold |
| `hr` | Empty paragraph with bottom border (color from `borderTopColor`, default `CCCCCC`) |
| `table` / `ul` / `ol` | `tableXml` / `listXml` |
| Block elements | Headings `h1-h6` get style `HeadingN` + `keepNext`; `blockquote` without own border gets left border `1976D2`; container with block children passes padding down as indent (`sub2`) and recurses, otherwise `blocksInline` |

## Helpers

| Function | Does |
| --- | --- |
| `blocksInline` | Block with only inline content = one paragraph. `pre` blocks get shade `F5F5F5`. Empty `p`/`div`/`h*` (or `<br>` only) keeps a blank paragraph |
| `listXml(part, el, ctx, inh)` | `ol` formats via `LIST_FMT[list-style-type]` (default decimal); `ul` bullet/circle/square/none. `start` attribute respected. New numbering per list via `B.newNum({fmt,start,ordered})`. Level = nesting depth, max 8 |
| `liOwn` | Leading inline children become the numbered paragraph (spacing 40/40); nested lists follow; block children (`table`,`p`,`div`,`h*`,`pre`,`blockquote`) indented `(ilvl+1)*720+360` |
| `wrapProxy`, `inlineNodes` | Proxy container so `blocks()` can run on a sibling slice; wrapper `<w:p>` stripped, runs kept |
| `tableXml(part, tbl, ctx)` | Grid from unique cell x-edges (merged within 2 px; min column 120 twips); `gridSpan` from width, `vMerge` for rowspan with an `occupied` map; row height `offsetHeight` capped 900 px, `atLeast`; `THEAD` rows get `tblHeader`; every row `cantSplit`; per-cell borders, shade (cell then row), vertical align; fixed layout; empty cell gets `<w:p/>`; table followed by a 60-twip spacer paragraph |

## `build(opts)` - assembly

1. Iterates `#editorArea .page`. Margins read from page padding (default 76 px). Content width `cw = pw - ml - mr`.
2. Each page gets its own header/footer parts (`headerN.xml`, `footerN.xml`) when header/footer area has text or an image.
3. Overlay children of the page (anything except content/header/footer/watermark that holds svg/img/canvas) are drawn as anchored images inside the header part, so they sit behind text.
4. Watermark: VML WordArt (`v:shapetype` 136) in the header; width `min(560, max(120, chars * fs * 0.62))`, height `fs * 1.4`, font size px x 0.75.
5. One section per page (`nextPage`, `pgSz`, `pgMar`); the last page's `sectPr` is body-level, others sit in a trailing empty paragraph.
6. rIds are remapped globally (`rId100+`) so parts never collide.
7. `numbering.xml` has 9 abstract definitions (bullet, circle, square, decimal, decimalZero, lowerLetter, upperLetter, lowerRoman, upperRoman) x 9 levels, indent `(l+1)*720`, hanging 360. Bullet glyphs cycle `•` `o` `▪`.
8. `styles.xml`: base font = first page-content family, size = px x 1.5; headings 1-6 at sizes 48/40/32/28/24/22 half-points.
9. Also writes `settings.xml` (100% zoom, tab stop 720, compat mode), `[Content_Types].xml`, `_rels/.rels`, `docProps/core.xml`, `docProps/app.xml` (`Application` = `Sugarcane`, `Pages`), then `zip()`.

## `exportDOCX()`

`lazyHydrateAll(false)`, toast `Building DOCX…`, forces zoom 100 and waits 150 ms, `DX.build({title, quality: (EXP.docxQuality || 100)/100})`, downloads `safeFile(title).docx`. Zoom restored in `finally`. Failure toast: `Export failed: <message>`.

## Other exports

| Function | Does |
| --- | --- |
| `compressImgToDataUrl(src, quality)` | Passes SVG through. PNG/WebP/GIF (by data URL prefix or extension) stay PNG with transparency; everything else is white-filled and re-encoded JPEG at `quality`. On load error returns the original `src` |
| `exportTXT()` | Each page's `innerText`, joined with `\n\n---\n\n`, `text/plain;charset=utf-8` |
| `exportJPG()` | Zoom 100, clones each page off-screen (`left:-9999px`), `h2c` at scale 3 on white, JPEG quality 0.92, one file per page `<title>_page<N>.jpg`. Clone removed in `finally` so a failure never leaves it in `document.body` |
| `printDoc()` | Closes `exportMdl`, clones pages, strips `.image-resize-handle`, `#imgSelectionBorder`, `.page-num-stamp-editor`, caps images at 100% width, applies document font to unstyled content, runs `wrapImgsForExport`. Embedded fonts become `@font-face` from `S.fonts`. Builds a standalone HTML (A4-like `.page`, `page-break-after`, header/footer, watermark rotated -45deg 72 px, table/hr/heading/blockquote rules, full `.fw-*` form-field stylesheet duplicated because the print document cannot see the main CSS). Printed through a hidden iframe `#_scPrintFrame` (avoids popup blockers), auto-calls `window.print()` 400 ms after load |

## Import flow

| Function | Does |
| --- | --- |
| `openImportModal()` | Gated by `_scGate`. Resets status, progress, choice and `.uscd` panels, wires dropzone `importDZ` to `handleImport` |
| `isLegacyFile(data)` | True unless `meta.lastLoaded` is a number >= `MIGRATION_BUILD` |
| `handleImport(file)` | Accepts only `.scd` and `.uscd` (error `Only .scd and .uscd files can be imported.`). Refuses while `DOC.opening` (`Please wait for the current document to finish loading.`). `.uscd` goes to `handleUSCDImport`. Otherwise `FileReader` to `JSON.parse`; missing `pages` throws `Not a valid SCD file`. Legacy files stop at the update/direct choice; others go straight to `finishImport(data, file, false)` |
| `showImportChoice` / `hideImportChoice` | Toggle `#importChoice` vs `#importDZ`, show file name |
| `importChoiceUpdate()` | Runs `finishImport(..., true)` (with position migration) |
| `importChoiceDirect()` | Runs `finishImport(..., false)` (load as-is) |
| `finishImport(data, file, migrate)` | `DOC.flush()`; new id `genId()`; title = `data.title` or file name without extension or `Imported Document`; resets `_currentDocIsLive`, `_currentDocDriveId`; sets `DOC.lockedTitle`; `loadData(data)`; if `migrate`: waits 300 ms then `migrateLegacyAbsPositions(data)`; `DOC.saveLocal()` so it lands in Recents; if default save location is Drive and signed in, `makeDocLive`; shows Recents back button; toast `Document imported — saved to Recents` after 1.2 s |

`collectData()` begins here: collects locked image sources from `S.lockedImgs` plus `LAZY._lockSrcs`, then embedded fonts. Continues in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
