# Source 33: Document IDs, `#manage(id)=command`, `#import` Page, JSON API Hashes (lines 37960-38501)

Follows [[Source 32|Sugarcane-Editor-Source-32-Margin-Barrier-Manage-Import-Screens]]. All URL-hash driven. The standalone screens never need the editor to be open first. Companion (iframe) API is in [[Source 34|Sugarcane-Editor-Source-34-Companion-API-Format-Icons]].

## Document IDs

Each local document has a permanent **`docId`**: 8 characters from `abcdefghjkmnpqrstuvwxyz23456789` (no `i`, `l`, `o`, `0`, `1`), from `crypto.getRandomValues`. It lives on the **IndexedDB record**, never inside the `.scd` data, so it does not travel when a document is shared or exported.

| Function | Does |
| --- | --- |
| `genDocId()` | Random 8-char id |
| `IDBObjectStore.prototype.put` patch | Any record put into the documents store (`STORE`) or bin (`BIN_STORE`) without a `docId` gets one automatically |
| `_scStoreGetAll(db, name)` | Promise around `getAll()` |
| `scBackfillDocIds()` | Gives every existing record (documents + bin) a unique id; reassigns duplicates |
| `scMakeDocId()` | New id unique across both stores |
| `scEnsureDocId(internalId)` | Reads the record; adds and saves an id if missing; `null` if no record |
| `scFindDoc(ref)` | Looks up by docId (case-insensitive) or internal id; documents first, then bin; returns `{rec, inBin}` or `null` |
| `scCopy(text)` | Clipboard API, falling back to an offscreen textarea + `execCommand('copy')` |

**3-dot menu Document ID sheet** (`_recDocMenuRenderDocId`): read-only input showing the ID (click selects), Copy button (`scCopyDocIdBtn`: `Copied` / `Copy failed`, toast `Document ID copied`), a note that the ID is the document's permanent address on this device and is kept by the app, not inside the file, and an example `#manage(<id>)=pin`.

## Screen helpers

`MNG = {editorReady, usedManageMode, lastHash}`. `mngEnsureEditor()` runs `initEditor()` once, lazily.

| Function | Does |
| --- | --- |
| `mngApplyTheme(mode)` | `'l'` light, `'d'` dark, else reads cookie `toolsuite_theme`; toggles `dark` on body and `<html>`; a given mode also writes the cookie (1 year) |
| `mngPrepPage()` | Hides `#loadingScreen` and `#editorContainer` |
| `mngShow({icon, tone, spin, title, sub, progress, body, actions})` | Renders the card: icon, title, subtitle, progress bar (`progress < 0` = indeterminate), extra HTML, action buttons `{label, icon, primary, fn}` |
| `mngProgress(pct, text)`, `mngHide()` | Update bar/subtitle; hide the screen |
| `mngGoRecents()` | Hide screens, leave manage-mode if used, show Recents, build the editor after 100 ms |
| `scCompanionNotify(ok, title)` | If framed, `postMessage` to the parent `{source:'sugarcane-editor', command:'manage', cmd, ok, title}` (cmd parsed from the hash) |
| `mngFail(msg, extra)` | Notifies the parent (failure), card `Something went wrong` plus an **Open Recents** button |
| `mngDone(title, sub)` | Notifies the parent (success), shows `... closing...`, tries `window.close()` after **1.5 s**; if the tab stays open (browsers only close tabs scripts opened) shows `All done. You can close this tab.` |
| `mngOpenInEditor(id, mode, thenPrint)` | Shows `Opening document...`, `await waitForSugarcaneAddons()`, builds the editor, `recOpenDoc(id)`, switches to viewing or editing (copying the viewing title back first), hides the card, optionally `window.print()` after 700 ms |

## `#manage(docid)=command`

Regex `^#manage\(\s*([^()]*?)\s*\)\s*=\s*([A-Za-z0-9_]+)\s*$`. `checkManageHash()` decodes the hash, themes the page, hides the editor, **`history.replaceState` clears the hash so a refresh never re-runs it**. Unknown commands show a table of valid ones. A document in the Recycle Bin fails (except `data`) with a **Restore & run** button (`dbRestoreFromBin`, then reloads with the same hash). Errors: `No Document ID was given.` / `No document with the ID "<id>" exists on this device.`

| Command | Action |
| --- | --- |
| `data` | Info card (below) |
| `edit` / `view` | Open in the editor (editing / viewing) |
| `print` | Open and print |
| `pin` / `unpin` | Update `_recPinned`, `recSavePins()`; reports if already in that state |
| `del` | Move to bin (`dbMoveToBin`); **errors if pinned** (`Unpin it before deleting.`); message says restorable for 7 days |
| `rawlink` | Builds `origin + path + #TMP=<base64(JSON)>` and copies it; if copying is blocked shows it in a box |
| `exportscd` | Downloads the stored JSON as `.scd` |
| `exporttxt` | Page texts joined by `\n\n---\n\n` |
| `exportmd` | `htmlToMarkdown` per page, joined by `---` |
| `exportdocx`, `exportpng`, `exportwebp`, `exportpdfscanned`, `exportpdfstructured`, `exportpdfnative` | Need the real DOM: see below |

`MNG_CMDS` maps each command to icon and label (format icons use the `fmt_*` ligatures, see Source 34).

**Editor-dependent exports** (`mngRun`): add `manage-mode`, build the editor off-screen, set `_currentDocId`/`_currentDocIsLive`, `loadData(data)`, set title, wait for `document.fonts.ready` plus **900 ms**, then call the real exporter (`exportImgWithOpts` with `EXP.jpgFmt` png/webp, `exportDOCX`, `exportPDFNative`/`exportPDFStructured`/`exportPDF`). For PDF it mirrors the PDF modal's `#pdfFill` width and `#pdfStatus` text onto the card every 300 ms, polls `#pdfActions` until visible (**180 s** timeout `PDF export timed out`), then clicks `#pdfDlBtn`. **The document is not saved or modified.** Cleans up and shows `Export complete`.

`mngRunData(rec, inBin)` card rows: Title, Document ID (code), Location (`On this device`), Status (`In Recycle Bin` / `Pinned` / `Normal`), Pages, Words, Size (KB or MB), Created, Last modified, Last opened (`Never`), Margins T/B/L/R cm (default `2`). Buttons: Edit, View (not for bin items), Copy ID, Copy data, Recents.

## `#import`, `#importl`, `#importd`

`checkImportHash()`: `#import` follows the saved theme, `#importl` light, `#importd` dark. Shows `#importScreen`, clears the hash.

| Function | Does |
| --- | --- |
| `impSave(data, fallbackName)` | Unique title (`makeUniqueTitle`), new internal id (`genId`) and `docId`, record `{id, docId, title, data, created, modified, lastOpened:0, size}` into `STORE` |
| `impRow(name, status)` | Adds a list row; `.ok(rec, legacy)` shows `Imported` (plus `(older file format, imported as-is)`), a docId chip (click copies) and an **Open** button; `.fail(msg)` marks it bad |
| `impFiles(files)` | Per file: must end `.scd` (`Only .scd files can be imported`), valid JSON with a `pages` array (`Not a valid SCD file`), legacy check `isLegacyFile` |
| `impLink(text)` | Finds `#TMP=` or `#VIEW=`, rejects payloads that are URLs (`Links that point to a URL aren't supported here`), decodes base64 JSON, needs `pages` (`Not a valid document`) |

Wiring: click or drag-drop on the zone, multi-file input, link box (Enter or Import), **Open Recents**. A `hashchange` matching `#manage(`, `#import[l|d]`, `#listdoc` or `#fetchdoc(` **reloads** the page so a hash pasted into an open tab runs.

## JSON API hashes (38413-38501)

CSS `.api-screen` (`z-index:20600`), `#apiOut` (monospace pre), `#apiCopy` (Copy JSON button). Screen markup `#apiScreen`.

| Hash | Result |
| --- | --- |
| `#listdoc` | Every local document (documents and bin), newest-modified first: `{source:'sugarcane-editor', command, ok:true, count, documents}` |
| `#fetchdoc(docid)` | One document: `{ok, document}`, or `{ok:false, error:'missing_docid'}` / `'not_found'` (with message) |

`apiBase(rec, inBin)` fields: `docId`, `title`, `status` (`bin`/`pinned`/`normal`), `pinned`, `inBin`, ISO and ms timestamps for `created`, `modified`, `lastOpened`, `sizeBytes`, `deletedAt` (bin only). `apiDetails` adds `location:'device'`, `pages`, `words`, `characters`, `margins {unit:'cm', top, bottom, left, right}`, `allowMarginOverride`. **Document content is never included.**

`checkApiHash()` runs the command (errors become `error:'internal_error'`), sets `window.SC_API_RESULT`, sets the tab title `Sugarcane API · <cmd>`, shows pretty JSON with a **Copy JSON** button, and posts the same object to `window.opener` and `window.parent` (target `*`) so a calling site can read it with a `message` listener.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
