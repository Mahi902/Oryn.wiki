# Source 10: Lazy Build, Page Manager, Rulers, Margin and Table Designs (lines 22500-24000)

## Lazy pages, remaining pieces

| Function | Does |
| --- | --- |
| `_lazyObserve()` | (Re)creates the IntersectionObservers over `.page-content` |
| `_lazyBuildPages(data)` | Load path for big files: builds page shells and stashes each page's HTML in `pc._lz` instead of parsing it all up front |
| `toggleLazyPages(on, manual, auto)` | Sets `body.lazy-pages`, syncs `#lazyPagesEnabled`; turning off with pending pages hydrates all first. `manual` marks user choice (`LAZY.manual`) and toasts `Lazy Pages on/off` |
| `lazyAutoCheck()` | If page count <= `LAZY.threshold` (50) do nothing; above it auto-enable and toast `Lazy Pages enabled automatically for large document` |
| `_lazyIO(root, margin, cb)` | IntersectionObserver factory |
| `h2c(el, opts)` | Wrapper for `html2canvas`; used by every raster export |
| `_lazyWatchDoc()` | Watches the document for page count changes to re-run auto check |

## Page manager (sidebar page list)

`PGMGR = { selected, multiMode, multiSelected: Set }`.

| Function | Does |
| --- | --- |
| `_pgmgrVisible()` | Is the panel open |
| `renderPageManagerList()` | One row per page with thumbnail (cloned only when scrolled into view). Press-and-hold timer (`startPress`/`cancelPress`) enters multi-select |
| `_pgmgrRefreshStats()` | Counts/word stats in the panel (called every 900 ms and on input) |
| `selectPageManagerPage(n)` | Select a page |
| `warpToPageManagerPage()` | Scroll to the selected page |
| `deletePageManagerPage()` | Delete selected page (goes through `_executeDeletePage`) |
| `_pgmgrCertStart(e)` / `_pgmgrCertReset()` | Hold the certificate button `#pgmgrCertBtn` for `PGMGR_CERT_HOLD_MS = 3000` ms (fill bar `#pgmgrCertFill`) to open the certificate |
| `openPageCertificate()` | `#certMdl`: shows `data-auth` id in `#certAuthId` and badge `Certified` (id present in `CERT.list`) or `Uncertified` (`cert-invalid`) |
| `enterPageManagerMultiMode(startPage)`, `togglePageManagerMultiSelect(n)`, `updatePageManagerMultiCount()`, `exitPageManagerMultiMode()` | Multi-select |
| `createDocFromPageManagerSelection()` | New Recents document from selected pages: title `<current title> (Pages 2,3)`, pages copied from `collectData()`, new `genId()`, stored directly in IndexedDB `documents` with `created`/`modified` |

## Rulers

Settings from source 09 (`unit`, `interval`, `rulerSize`).

| Function | Does |
| --- | --- |
| `setScaleUnit(btn)` / `setScaleInterval(btn)` | Choose unit and tick interval |
| `renderPageRulers()` | Builds horizontal and vertical ruler canvases for pages near the viewport (`_buildRulersFor(page)`) |
| `drawHorizRuler(canvas, width, height, unitPx, interval, label, tickColor, ...)` / `drawVertRuler(...)` | Canvas tick drawing |
| `hideRulersForExport()` / `restoreRulersAfterExport()` | Rulers never appear in exports |

## Custom page margin designs (decorative borders, CMARG)

Library: `https://mahi902.github.io/Oryn/pmarg.json` (fetched once; on failure `console.warn('[CMARG] Could not load pmarg.json')`). State `CMARG` with `active` list of `{id, svg, color, pages}`.

| Function | Does |
| --- | --- |
| `toggleCustomMargins(enabled)` | Feature switch |
| `loadCmargLibrary()`, `allCmargItems()`, `filterCmargLibrary(q)`, `renderCmargLibrary(items)`, `selectCmargItem(id)` | Library browse |
| `addSelectedCmarg()` / `removeCmarg(idx)` | Maintain active list |
| `changeCmargColor(idx, color)` | Recolor |
| `renderCmargActiveList()` | Active list UI |
| `parseCmargPages(str, total)` | Page filter, returns a Set |
| `recolorSvgContent(svgStr, color)` | Rewrites fill/stroke of the design SVG |
| `applyPageMarginDesigns()` | For each page, builds a `.page-margin-overlay` containing one `<svg>` per active design that applies to that page number (uses the SVG's own `viewBox`). Called after page creation |

## Custom table designs (CTAB)

Library: `https://mahi902.github.io/Oryn/ctab.json`. A design has `cells` as a map `color -> cell list`. Cell references are spreadsheet style.

| Function | Does |
| --- | --- |
| `ctabColToIndex(letters)` | `A`=1 ... base-26 (`AA`=27); invalid returns -1 |
| `ctabParseRef(ref)` | `B3` to `{r, c}` |
| `ctabParseRange(part)` | `A1:C3` range |
| `ctabParseCellList(strOrArr)` | List of refs/ranges |
| `ctabBuildMap(design)` | Map `"r_c"` to color |
| `allCtabItems()`, `loadCtabLibrary()`, `filterCtabLibrary(q)`, `renderCtabLibrary(items)`, `selectCtabItem(id)` | Library UI |
| `ctabThumbSvg(item)`, `ctabPlainThumb()` | Thumbnails |
| `toggleCustomTableDesign(enabled)` | Feature switch |
| `applyCtabDesignToTbl()` | Paint the chosen design onto the table being inserted/edited |
| `toggleCtabSetDefault(checked)` | Stores `localStorage.sc_ctab_default = <design id>` (toast `Set as default table design`) or removes it |

## Legacy export entry points

`openExportModal()` opens `#exportMdl`. `doExport(fmt)` is the older dispatcher (pdf/scd/docx/txt/jpg without option handling; `doExportWithOpts` from source 08 is the live one). `exportPDF()` is the **scanned** PDF engine (page images). `exportSCD()` is the old direct SCD export.

## DOCX exporter (`DX`, start at 23945)

Self-contained OOXML writer with no library.

| Piece | Does |
| --- | --- |
| `zip(files)` | Minimal **store-only** ZIP writer with `CRC_T`/`crc32` |
| `X(s)` | XML-escape and strip control chars |
| `px2tw(v)` | px to twips: `round(px * 15)` |
| `hex(c)`, `dataToBytes(url)`, `loadImg(src)` | Color, data URL decode, image load (`crossOrigin`) |
| `Builder(quality)` | Document assembler; `quality` controls image re-encoding |
| `Part(B, maxW)` | A part (body, header, footer) with relationships `addRel(type, target, ...)` and rid counter |
| `rasterEl(B, el, w, h)` | Elements Word cannot represent (charts, shapes, math) are rasterized to images |

Continues in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
