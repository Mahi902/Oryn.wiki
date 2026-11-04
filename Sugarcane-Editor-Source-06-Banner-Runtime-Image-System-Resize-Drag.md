# Source 06: Banner Runtime, Image System, Resize and Drag (lines 16500-17740)

## Banner runtime

| Function | Does |
| --- | --- |
| `hideBannerPopup()` | Closes `#bannerPopup` |
| `bannerPopupDelete()` | Deletes `window._bannerPopupTarget` |
| `isBannerLocked(b)` / `setBannerLocked(b, locked)` / `toggleBannerLock()` | Lock state in `data-banner-locked="true"` |
| `_bannerCaretToPageStart(banner)` | Moves caret to page start (banners are atomic blocks) |
| `wireBanner(banner)` | Pointer logic: action zones (`isActionPart`) vs. drag/select; `finishPointer` distinguishes tap from drag |
| `insertBanner()` | Clones `#bnrPreview`, strips every `id`, sets all `contenteditable=false`, images `draggable=false` and no inline `onclick`, then inserts. Missing preview: toast `Banner preview unavailable` |

## Image modal (`#imageMdl`, stages via `SCFlow`)

Stages: pick source, then `edit`. Sources are tabs: **Upload / drop**, **Generate (AI)**, **From URL**, **Google Drive**. `imgSrcTab(name, silent)` switches; `imgChoose('insert')` clicks `#imgPrimaryBtn`, otherwise moves to the edit stage with `_croppedImgData || S.imgData`.

| Function | Does |
| --- | --- |
| `_imgEl(id)`, `_imgRefresh()` | Helpers |
| `openImageModal()`, `imgResetControls()` | Open/reset |
| `imgTogglePreview(force)`, `imgSetPreview(src)`, `imgRenderPicked()` | Preview panel |
| `imgSetImage(src, name)` / `imgClearPick()` | Set/clear `S.imgData` |
| `setupImgDZ()`, `previewImg(input)`, `readImgFile(file)` | File drop/read |
| `imgPrimary()` | Primary action button |
| `imgChipSel(btn, groupId)`, `imgChipSelById(groupId, val)` | `.sm-chip` groups |
| `imgCtrlPreview()` | Applies controls to preview |
| `getImgStyleFromControls()` | CSS text for the `<img>` |
| `insertImage()` | Builds `<img>` via `makeImg(src)`, applies style, on-click, inserts at cursor |
| `makeImg(src)` | Create and wire image |
| `openEditImgAttrs()` / `applyEditImgAttrs()` | Edit existing image: alt text (`#imgAltText`), style, on-click, link (`data-img-link`), redirect flag (`data-img-redir`, default true) |

### AI image generation (runs in the browser)

- `imgGenLoadHelper()` loads `SP_AI + 'aiimage.js?v=225'` once (`window.AIImage`). `SP_AI` = `vendor/ai/` next to the page on http(s), else `https://mahi902.github.io/Oryn/vendor/ai/`.
- `imgGenStart()` requires a prompt (`Type what you want to see.`), starts a module Worker `imgworker2.js?v=225` (`_igWorker`), shows stage text with elapsed seconds (`Loading the model...`, `Reading your prompt...`, `Drawing...`, `Finishing the picture...`). Result: PNG data URL named `AI: <first 40 chars of prompt>`; status `Done in Ns. Press Next, or change the prompt and generate again.`
- `imgGenCheck()`, `imgGenEnd()` (terminates worker to free all model memory), `imgGenReset()`, `imgGenStatus(t)`.
- No server: model weights are fetched by the worker, generation is local.

### Image from URL

| Function | Does |
| --- | --- |
| `imgUrlStatus(t)` | Status text |
| `imgIsDirect(url)` | True for `data:image/` or known extensions (`png jpe?g gif webp svg bmp avif ico`); otherwise tries loading it as an `Image` (no-referrer) with a **7 s** timeout |
| `imgToDataURL(url, headers)` | Fetch as blob (CORS, no credentials). If blocked, retries via **`https://api.allorigins.win/raw?url=`**; if that fails returns the URL unchanged |
| `imgFetchHtml(url)` | Fetch a web page's HTML (direct, then allorigins) |
| `imgExtractUrls(html, base)` | Collects image URLs: `src`, `srcset` candidates, deduped, http(s) only |
| `imgFetchUrl()` | Direct image: use it. Page: list extracted images in a grid |
| `imgPickRemote(item)` | Convert chosen image to data URL |
| `imgRenderGrid(grid, items, onPick, onDelete)` | Thumbnail grid with two-tap delete (`armed` state) and placeholder on error |

Privacy: URLs you paste may be sent to allorigins.win when the target blocks CORS.

### Google Drive images

| Function | Does |
| --- | --- |
| `imgLoadDrive(force)` | Lists images: query `mimeType contains 'image/' and trashed=false` (thumbnails included) via `driveRequest` |
| `_loadPicker()` / `imgOpenDrivePicker()` | Google Picker so the user can grant per-file access (`drive.file` scope) to any Drive image |
| `imgPickDrive(item)` | Download file as the image |
| `imgDeleteDrive(item)` | Delete from Drive |

### Crop (fabric.js)

`openFabricCrop()` opens `#fabricCropMdl` (stacked) with `fabric.Canvas('fabricCropCanvas', {selection:true})`; `applyFabricCrop()` stores `_croppedImgData`; `cancelFabricCrop()`; `resetImgCrop()`; `_imgLoadEl(src)` loads an `Image` promise.

### Enlarge on click (`enlimg.html`)

`ENL_PAGE = https://mahi902.github.io/Oryn/enlimg.html`, `ENL_MAX_URL = 100000` characters. The image is encoded **into the URL fragment** so the page needs no server.

| Fragment | Meaning |
| --- | --- |
| `#u=<encoded http(s) url>` | Remote image |
| `#m=<mime>&d=<base64url>` | Inline data (`_enlB64u` makes it URL-safe: `+`->`-`, `/`->`_`, strips `=`) |

`_enlCompute(src)`: if too long, re-encodes progressively: max side 1600, 1200, 900, 700, 500, 350 px, quality 0.85, 0.7, 0.55, 0.4, 0.3, as WebP when the canvas supports it (`_enlWebp()`), else JPEG on white. Still too big: `null` and Enlarge is disabled for that image (`imgEnlDisable`, note "This image is too big"). Other functions: `imgEnlUrl(src)`, `scEnlargePrep()` (precompute for all enlarge images), `imgEnlargeOpen(img)` (navigates, supports prev/next via `nav`).

### Image on-click action

Chips `#imgOnClickType`: `none`, `link`, `enlarge`. Stored in `data-img-onclick`, `data-img-link`, `data-img-redir`. `imgOnClickTypeChange()` toggles fields and the enlarge note ("Opens the image on its own blank page."), `applyImgOnClick(img)` writes attributes and `cursor:pointer`, `resetImgOnClickFields()`, `handleImgOnClick(img, e)` runs it, `_imgTapStart/_imgTapEnd` separate taps from drags.

### Export-time image handling

`_pdfLinkHref(raw, noRedir)`, `addMapPinLinksToPDF(pdf, root, CR, sx, sy)`, `imgExportHref(img)`, `wrapImgsForExport(clone)`: make image/map-pin links clickable in exported PDFs and wrap linked images in anchors.

## Image selection, resize, drag

| Function | Does |
| --- | --- |
| `wireImg(img)` | Once per image (`_imgBound`). Mouse/touch tap tracking; drag disabled in `viewing-mode` and for locked images |
| `pickImg(img)` / `depickImg()` | Sets `S.selImg`, shows resize handles |
| `showResizeH(img)` / `hideResizeH()` / `syncResizeHandle()` | Handles hidden for locked images; re-synced on scroll |
| `startResize(e, img, dir)` | Corner/edge resize keeping `aspectRatio = w/h`; `S.isResizing`; blocked when locked |
| `startImgDrag(e, img)` | Drag reposition; `S.isDragging` |
| `rgbToHex(rgb)` | Helper (also defined earlier; later definition wins) |

## Table modal (start)

State `TBL` = `{rows, cols, selCells:Set, cellStyles:{}, ...}`; defaults 3x3.

| Function | Does |
| --- | --- |
| `openTableModal()` | `saveRange()`, reset to 3x3 |
| `tblSpin(dim, delta)` | +/- rows or columns |
| `tblChipSel(btn, groupId)`, `tblChipSelById(groupId, val)` | Chip groups |
| `renderTblPreview()`, `tblCellClick(e, r, c)`, `updateCellSelInfo()` | Clickable preview grid |
| `colLabel(c)` | `A`, `B`, ... (`String.fromCharCode(65 + c)`) |
| `updateCellPreview()`, `getCellStyleFromControls()` | Cell style panel |
| `applyCellStyle()` / `applyAllCellStyle()` | Apply to selected cells / all |
| `insertTable()` | Border mode chips `#tblBorderMode`: `default`, `noborder`, `nodivider` (outer `1px solid #ccc`, inner none), `custom`. Emits `<table style="border-collapse:collapse;width:100%;margin:10px 0;border:...">` with per-cell styles from `TBL.cellStyles` |
| `_tblParsePx(v)`, `_readCellStyleFromDOM(cell, refBorder)`, `_readTableBorderModeFromDOM(table)` | Reverse-read existing table for editing |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
