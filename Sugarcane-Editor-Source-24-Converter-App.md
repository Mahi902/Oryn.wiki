# Source 24: Converter App Runtime (lines 34112-34561)

Script behind the standalone converter pages (`#converterApp`, markup 4417-4570, summary in [[Recents, Accounts and Embedded Tools|Sugarcane-Editor-Recents-Accounts-and-Embedded-Tools]]). Hash routing to modes is in [[Source 01|Sugarcane-Editor-Source-01-State-Spellcheck-and-Recents-DB]] (`checkConverterHash`). Previous: [[Source 23|Sugarcane-Editor-Source-23-Insert-Shape-Modal]]. The SCD Translate tool (line 34562 onward) continues in the next source page.

## State `CONV`

| Field | Meaning |
| --- | --- |
| `mode` | `pdf`, `jpg`, `update`, `translate` |
| `scdData` | Parsed `.scd` JSON |
| `fileName` | Defaults `document`; set to `data.title` or the file name without `.scd` |
| `selectedPages` | `Set` of **1-based** page numbers |
| `pageCount` | Pages found after loading |
| `resultBlobs`, `resultIsZip` | Output for the done page |

## `initConverterUI(mode)`

Resets `scdData`, `selectedPages`, `pageCount`; file input accepts only `.scd`. Upload card text per mode:

| Mode | Title | Subtitle |
| --- | --- | --- |
| `pdf` | **SCD** to PDF | Upload your Sugarcane document to convert to PDF |
| `jpg` | **SCD** to JPG | Upload your Sugarcane document to convert to images |
| `update` | **Update** SCD | Upload an .scd file to update it to the latest version |
| `translate` | **SCD** Translate | Upload your Sugarcane document to translate it |

Shows the PDF settings panel only in `pdf` mode and the JPG panel only in `jpg` mode (the translate panel is controlled by `convOpenSettings`). Then `bindConverterEvents()` and `convShowPage('upload')`.

## Events (`bindConverterEvents`, bound once via `_convEventsBound`)

| Target | Behavior |
| --- | --- |
| Browse button | Opens the file picker (click does not bubble to the drop zone) |
| Drop zone | Click opens picker. Drag over adds `drag-over`. Drop accepts **only the first file** and only if the name ends `.scd`, else toast `Please drop a .scd file` |
| File input | First file goes to `convHandleFile` |
| Settings FAB / overlay | FAB toggles the panel; clicking the overlay closes it |
| Select all button | If every page is selected, clears all; else selects `1..pageCount`. Updates thumbs, Convert button enabled state, label |
| Convert button | `convStartConvert` |
| Done filename input | `input` -> `convResizeInput` (auto-width) |
| Download button | `convDownloadResult` |
| Done "home" button | `convReset` |

## Pages and settings

Four views toggled with `.active`: `upload`, `select`, `converting`, `done` (`convShowPage`). The settings FAB (`#conv-settings-fab`) is shown **only on the select page and only in pdf, jpg or translate mode**. Changing page always closes the settings panel.

`convOpenSettings()` picks the panel by mode (`pdf` -> `-panel-pdf`, `translate` -> `-panel-translate`, else `-panel-jpg`) and opens it with the overlay. `convCloseSettings()` closes all three. `convToast(msg)` appends `.c-toast` to `#conv-toast-container` and removes it after **2700 ms**.

## `convHandleFile(file)`

1. Name must end `.scd` (case-insensitive) else toast `Only .scd files are supported`.
2. `FileReader.readAsText`; `JSON.parse` must succeed **and `data.pages` must be an array**, else toast `Invalid .scd file: <message>` (`Not a valid SCD file` for the array check). Read errors: toast `Failed to read file`.
3. Stores `scdData` and `fileName`.
4. `update` mode -> `convRunUpdate(data)` (next page). `pdf`, `jpg`, `translate` -> `convLoadForSelection(data)` (translate uses the same page-select UI).

## `convLoadForSelection(data)`

- Sets the labels `#conv-doc-name-label` (`<name>.scd`) and `#conv-doc-meta-label` (`Loading…`), clears the grid, disables Convert.
- **Relabels the Convert button**: translate mode gets a translate icon and calls `trInitPanel()`; other modes get a refresh/convert icon.
- Shows the select page.
- **Loads the document into the real (hidden) editor** with `loadData(data)` so the converter reuses the genuine export pipeline, waits `delay(400)`, counts `#editorArea .page`. Meta label becomes `N page(s)`. Select-all label reset to `Select all`.
- `convRenderThumbnails(n)`.

## Thumbnails and selection

| Function | Does |
| --- | --- |
| `convRenderThumbnails(n)` | Builds `n` `.c-page-thumb` cards (loading shimmer, label `Page i`, check icon) immediately, then renders **sequentially** with `h2c` at `scale: 0.25` (white background, `useCORS`, `allowTaint`) and swaps the canvas in. A page that fails keeps its shimmer placeholder |
| `convTogglePage(num, el)` | Toggle in `selectedPages` and the `.selected` class; Convert button disabled while nothing is selected |
| `convUpdateSelectAllBtn()` | Label `Deselect all` when all selected, else `Select all` |

## `convStartConvert()`

Does nothing with no selected pages. **Translate mode** hands off to `convRunTranslate()` (next page). Otherwise: shows the `converting` view, sets `S.exportPageFilter` to the **sorted selected page numbers**, progress bar starts at 10% with label `0 / N`. The filter and `S.exportSilent` are always reset in `finally`.

### PDF mode

Title `Converting to PDF`, sub `Rendering pages…`. Reads `#conv-pdf-type` and `#conv-pdf-quality`, sets `EXP.pdfTech` and `EXP.pdfQuality` (`parseInt`, fallback **100**):

| `#conv-pdf-type` | Engine called |
| --- | --- |
| `native` | `exportPDFNative()` |
| `structured` | `exportPDFStructured()` |
| anything else (`scanned`) | `exportPDF()` |

Then progress 100% / `N / N`. If `S.pdfBlob` is empty: error `PDF generation failed`. Result is one blob named `<fileName>.pdf`; done meta text `N page(s)`.

### JPG mode

Title `Converting to JPG`. Sets `EXP.jpgFmt = 'jpg'`, `EXP.jpgBundle = #conv-jpg-zip checked`, `S.exportSilent = true`, runs `exportImgWithOpts()`, reads `S.lastImgExport`. No blobs: error `Image generation failed`.

| Case | Result |
| --- | --- |
| Zip on, more than 1 image, `JSZip` available | Sub `Packaging…`; zip with **STORE** (no compression); one blob `<fileName>_pages.zip`; meta `N images · X.XX MB` |
| Otherwise | The individual blobs; meta `N image(s)` |

Any error: toast `Conversion failed: <message>` and return to the select page.

## Done page

| Function | Does |
| --- | --- |
| `convShowDone(meta)` | Fills `#conv-done-filename-input` with `CONV.fileName`, sizes it, sets `#conv-done-meta`, shows `done` |
| `convResizeInput(inp)` | Measures the text in a hidden span (18 px, weight 500, DM Sans) and sets input width to measured width + 4 px (`x` if empty) |
| `convDownloadResult()` | Name = input value or `converted`. **One blob:** keeps its original extension, `dlBlob`, toast `Download started`. **Several blobs:** downloads each **120 ms apart**; suffix = trailing `_pageN.ext` of the original name if present, else `_<originalName>`; toast `Downloading N file(s)` |
| `convReset()` | Clears `scdData`, selection, count, results, the file input value and grid, calls `resetPages()` (clears the hidden editor), back to upload |

## SCD Update engine (`old2new`)

`convRunUpdate(data)`: view `converting`, title `Updating document`, sub `Reading file…`, progress 20%, no label.

1. `loadData(data)`: loads the file into the hidden editor; anything the file lacks keeps the current defaults. Wait **500 ms**.
2. `migrateLegacyAbsPositions(data)`: fixes free-floating element positions saved under the old `.page` anchor (any version). See [[Source 12|Sugarcane-Editor-Source-12-Save-Data-Templates-Theme-Tips-DateTime-Icons]].
3. Sub `Rebuilding document…`, progress 70%, wait 150 ms.
4. `collectData()`: re-serializes with every field the current version expects and stamps the current format version. `title` is kept from the file (fallback file name).
5. Output: `JSON.stringify(updated, null, 2)` as a Blob of type `application/x-sugarcane-document`, named `<fileName>.scd`. Done meta `Updated to format v<meta.version>`.
6. Error: toast `Update failed: <message>` and back to the upload page.

The update is a pure load-then-save round trip; there is no per-version patch table, so any compatibility is whatever `loadData` and `migrateLegacyAbsPositions` handle.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
