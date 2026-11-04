# Source 08: Find, Warp, Zoom, View Modes, Modal System, PDF Export (lines 19500-21000)

## Find and Replace

Both call `lazyHydrateAll(false)` first, so lazy-loaded pages are fully rendered before searching.

| Function | Does |
| --- | --- |
| `openFindModal()` / `openFindReplaceModal()` | Clear the count line (`#findCount` / `#frCount`) and open `findMdl` / `findReplaceMdl` |
| `getPagesForSearch(str)` | Same syntax as page numbering: `parsePnPages(str, S.pageCount)` (empty = all; `1-3, 5`) |
| `doFind()` | Term from `#findInput` (trimmed; empty: toast `Enter a search term`). Counts non-overlapping hits with `indexOf` on each page's `textContent`. Result `Found N occurrence(s) across pages 1, 2...` or `Not found.` |
| `doFindReplace(doReplace)` | Find in `#frFindInput`, replacement `#frReplaceInput`, pages `#frPages`. Count-only when `doReplace` is false. Replace does `pc.innerHTML = pc.innerHTML.split(esc(find)).join(esc(replace))`, then message `Replaced N occurrence(s).` |

Behavior to know: search is **case-sensitive, plain text** (no regex, no whole-word). Replace works on the page's HTML string, so a term split across formatting tags (e.g. half bold) is counted but not replaced, and the rewrite re-parses the page's DOM, which drops event bindings on that page until rebinding.

## Warp (jump) tools

| Function | Does |
| --- | --- |
| `openWarpTitleModal()` | Lists every heading (`H1`-`H6` + page, e.g. `H2 · P3`, first 60 chars) in `#warpTitleList`; click scrolls there and closes. Empty: `No headings found in document.` |
| `openWarpPageModal()` | Number box `#warpPageInput` defaulting to current page |
| `doWarpPage()` | Clamps to `1..pageCount`, scrolls to that page |

## Zoom, layout, view modes

| Name | Does |
| --- | --- |
| `adjustZoom(d)` | `S.zoom = clamp(S.zoom + d, 30, 200)` |
| `resetZoom()` | 100 |
| `applyZoom()` | `#editorArea` gets `transform: scale(zoom/100)`; updates `#zoomDisplay` and `#vpZoomDisplay` |
| `scPageContentAt(x, y)` | Page content element under a screen point (zoom-aware) |
| `setPageLayout(n, silent)` | Pages per row. Toggles `pl-cols` on the area (n > 1) and `pl-on` on `<body>`, marks `#vwLayoutRow .vw-mode-btn[data-cols]`, saves `sc_page_layout` unless `silent`. Restored at load from `sc_page_layout` |
| `VW = { open, mode: 'editing', layout: '1-single', panelOpen }` | View-options state |
| `toggleViewingDropdown()` | `#vwDropdown` / `#vwChevron` |
| `setEditorMode(mode)` | `editing` or `viewing`. Viewing adds `body.viewing-mode`, shows `#viewingTitleBar` (copy of title), toggles sidebar buttons `#modeEditBtn`/`#modeViewBtn` and panel buttons. Context menu and image drag are disabled while viewing |
| `toggleViewingPanel()` / `hideViewingPanel()` | Floating options panel (FAB) |
| `onDocClick(e)` | Global click router closing dropdowns |

## Modal system

| Function | Does |
| --- | --- |
| `openMdl(id, opts)` | Closes other overlays (`_closeAllOverlays(id)`) unless `{stack:true}`. Adds `.open`, then `.modal-visible` after two animation frames; selects the `edit` tab |
| `splitTab(mdlId, tab)` | Mobile split modals: `.split-modal-body` gets `tab-edit` or `tab-preview`; `.split-tab[data-tab]` active |
| `closeMdl(id)` | Adds `modal-closing` for the exit animation, then hides |
| `closeAllMdl()` | Closes every `.modal` |
| `setupDZ(zoneId, inputId, onFile)` | Generic drag-and-drop zone wiring |

## Export options (`EXP`)

```
EXP = { pdfTech: 'scanned', pdfQuality: 100, pdfPassword: '',
        scdQuality: 100, docxQuality: 100,
        txtFmt: 'txt', jpgFmt: 'jpg', jpgBundle: true }
```

`pdfTech`: `scanned` (page images), `native` (jsPDF text/vector), `structured` (pdf-lib, real form fields). `txtFmt`: `txt` | `md`. `jpgFmt`: `jpg` | `png` | `webp`.

| Function | Does |
| --- | --- |
| `openExpOptions()` / `closeExpOptions()` | Options panel for the active `.exp-fmt-tab` (default `pdf`) |
| `switchExpOptTab(fmt, btn)` | Shows `#expOpts-<fmt>` |
| `setExpOpt(key, val, btn)` | Writes `EXP[key]`; changing `pdfTech` swaps `#pdfNativeHint` / `#pdfStructuredHint` |
| `updateQualityDisplay(fmt, val)` | `EXP[fmt+'Quality']`, label `#<fmt>QualityVal` |
| `updateTxtBtnLabel()` / `updateJpgBtnLabel()` | Button text follows format |
| `doExportWithOpts(fmt)` | `refreshSpecialBtns()`, closes `exportMdl`, `await scEnlargePrep()`. `pdf`: sets `window._pdfPwd` (always cleared in `finally`) and runs `exportPDFNative()` / `exportPDFStructured()` / `exportPDF()` by `pdfTech`. Others: `exportSCDWithOpts()`, `exportDOCX()`, `exportTXTWithOpts()`, `exportImgWithOpts()` |

## PDF password encryption (in-house)

`encryptPdfBytes(bytes, password)` implements the PDF **Standard security handler, V=2, R=3, 128-bit RC4** with pure-JS helpers `_pwMD5`, `_pwRC4`, `_pwCat`. Steps: pad password to 32 bytes; owner password = `password + "\0owner"` (distinct key, so owner and user passwords are effectively the same secret); compute `O` and `U` with the 19 extra RC4 rounds; random file id via `crypto.getRandomValues`; load with pdf-lib (`updateMetadata:false`), encrypt every string and stream with per-object keys (`objKey(num, gen)`), write `/Encrypt` dictionary, save with `useObjectStreams:false`. `_pdfApplyPassword()` shows `Encrypting with password...`; on failure the PDF is exported **unprotected** with toast `Password protection failed — PDF exported without a password`. RC4-128 is legacy cryptography: treat it as a deterrent, not strong protection.

## Real PDF links and form fields

| Function | Does |
| --- | --- |
| `addBannerActionLinks(pdfDoc, pageEl, pageRect, sx, sy)` | Link annotations over banner image/title/description zones |
| `addFormFieldLinksToPDF(...)` | Link annotations for action buttons whose action is a URL |
| `_pdfHexRgb(PDFLib, hex, fallback)` | Color helper |
| `_pdfSetWidgetAction`, `_pdfMakeAction`, `_pdfEscapeJsString` | PDF widget actions (including JavaScript actions) |
| `_pdfAddKeystrokeValidation(PDFLib, pdfDoc, field, cfg)` | Keystroke validators in the PDF |
| `_pdfAddSignatureField(...)` | Empty signature field widget |
| `collectFillableFields(pageIndex, pageEl, pageRect, sx, sy, allowedTypes)` | Gathers `.fw-field` configs, skipping `PDF_ACROFORM_SKIP_TYPES`; checkbox/radio options are handled specially (option text part of the control) |
| `prepFieldsForAcroFormCapture(root, allowedTypes)` / `restoreFieldsAfterAcroFormCapture(list)` | Temporarily hide live controls while the page is rasterized, then restore |
| `_pdfMakeWidgetBorderless`, `_pdfBorderlessLastWidget` | Strip widget borders |
| `buildRealPdfFormFields(rawArrayBuffer, queue)` | Builds AcroForm with pdf-lib: `createTextField` (text, multiline, date, number...), `createButton`, `createCheckBox`, `createRadioGroup`, `createDropdown`, `createOptionList`; appearance from field style (`appearanceFor`) |

## Native PDF engine (`exportPDFNative`)

jsPDF in millimetres; page format from the first page's size (`pgOf`, `pgPdfFormat`, orientation by w/h). Waits for `document.fonts.ready`; requires `window.jspdf.jsPDF` (else `PDF library not loaded.`). Walks every text node (`walkTree`, `processTextNode`, `getWordFragments` using range rects per word) and draws real text. Text not representable is rasterized per token (`_tokenNeedsRaster`, `_rasterizeToken`).

| Helper | Does |
| --- | --- |
| `_cssColorToRgb(str)`, `_cssAlpha(str)` | Parse CSS color/alpha |
| `_mapPdfFont(fontFamily)` | Only three PDF base fonts: `courier` (courier, mono, consolas, menlo, lucida console), `times` (times, georgia, cambria, garamond, any serif not sans), else `helvetica`. Custom fonts are not embedded in native mode |
| `_imgToDataURL(imgEl, cssW, cssH)` | Rescale image for embedding |

## Structured PDF engine (`exportPDFStructured`)

Starts with `lazyHydrateAll(false)`, empties `window._pdfFormFieldQueue`, opens `#pdfMdl` titled `Building Structured PDF...` with progress bar `#pdfFill`, injects a temporary `<style>` hiding `.image-resize-handle` and similar editing chrome during capture. Uses `pdf-lib` and `buildRealPdfFormFields` so form fields stay fillable.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
