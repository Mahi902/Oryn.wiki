# Source 01: State, Spell Check, Recents DB (lines 9072-10500)

Start of the main `<script>` (`'use strict'`). Defines version constants, global state, assistive writing (spell/predict), the IndexedDB document store, the Recents UI logic, and URL-hash routing.

## Version constants

| Name | Value | Meaning |
| --- | --- | --- |
| `SC_EDITOR_VERSION` | 226 | Editor release number |
| `APP_BUILD` | 71 | Stamped into every saved `.scd` as `meta.lastLoaded` so later builds can tell how old a file is |
| `MIGRATION_BUILD` | 70 | Files at or past this build skip the legacy-position migration. Bump when a new migration is added |

## Global state `S`

| Key | Type | Use |
| --- | --- | --- |
| `pageCount` | number | Pages in document |
| `zoom` | number | Percent, default 100 |
| `font`, `fonts` | string, object | Default font, font registry |
| `imgData`, `selImg` | any | Pending image data, selected image element |
| `selField`, `lastRange` | element, Range | Selected form field, last saved selection range |
| `isResizing`, `isDragging`, `dx` | flags/object | Drag/resize bookkeeping |
| `pdfBlob`, `hasContent` | Blob, bool | Last PDF export, non-empty flag |
| `ctxTable`, `ctxCell` | element | Table/cell targeted by context menu |
| `lockedImgs`, `lockedFields` | `Set` | Elements locked from edit/drag |
| `exportPageFilter` | array/null | 1-based pages to export; `null` = all (used by converter tools) |
| `exportSilent` | bool | `exportImgWithOpts` stores result instead of downloading |
| `lastImgExport` | any | Stored silent image export |
| `currentContextPage` | element | Page right-clicked |
| `pageNumbering` (alias `PN`) | object | `enabled`, `pages` (range string), `start`, `position` (default `top-center`), `formats` (Set), `size` 11, `color` `#888888`, `highlight` `#ffffff` |

## Assistive writing object `AW`

Fields: `open`, `spellCheck`, `wordPred`, `dictionary` (Set), `dictLoading`, `dictLoaded`, `predTimer`, `spellTimer`. Later chunks add `grammarCheck`, `grammarTimer`.

| Function | Does |
| --- | --- |
| `toggleAssistiveWriting()` | Opens/closes `#awDropdown`, rotates `#awChevron` |
| `loadDictionary()` | One-time fetch of `https://mahi902.github.io/Oryn/words.txt`, split by newline, lowercased into `AW.dictionary`. Status text in `#awStatus`. Error text: "Could not load dictionary" |
| `toggleSpellCheck(on)` | Sets `AW.spellCheck`; on = load dictionary then `runSpellCheck()`; off = `clearSpellHighlights()` |
| `toggleWordPrediction(on)` | Sets `AW.wordPred`; off hides box, on loads dictionary |
| `isValidWord(word)` | True if no dictionary loaded, word <2 chars, pure digits, or in dictionary (after stripping non-letters at ends) |
| `clearSpellHighlights()` | Unwraps every `.spell-error` span in `#editorArea .page-content`, normalizes text nodes |
| `runSpellCheck()` | Runs `spellCheckNode` on each `.page-content` |
| `saveCursorPosition(container)` / `restoreCursorPosition(container, saved)` | Preserve caret across DOM rewrites by spell check |
| `spellCheckNode(container)` | TreeWalker over text nodes (skips `SCRIPT`/`STYLE`), wraps misspelled words in `span.spell-error` |
| `levenshtein(a, b)` | Edit distance |
| `getClosestWords(word, count=5)` | Candidates = dictionary words within +/-2 length (cap 10,000), sorted by Levenshtein distance |
| `showSpellSuggestions(spanEl, word, x, y)` | Fills `#spellSugBox` |
| `hideSpellSugBox()` | Closes it |
| `runAutoCorrectAll()` | "Fix All" button `#awAutoCorrectBtn`. Replaces every misspelling with top suggestion, marks `span.spell-corrected`, toasts `Fixed N spelling mistake(s)` or `No spelling mistakes found`, reruns spell check if active |
| `getPredictionWords(partial, count=5)` | Prefix match, needs >=2 chars, scans until `count*4` hits |
| `showWordPredBox(words, x, y)` / `hideWordPredBox()` | `#wordPredBox` |
| `insertWordPrediction(word)` | Replaces typed partial with chosen word |
| `onPageInputAW(e)` | Input hook. Spell check debounced 800 ms; prediction debounced 180 ms (needs collapsed caret in text node, partial >=2 letters, shows above caret if `rect.top > 0`); grammar check debounced 800 ms when `AW.grammarCheck` and `HarperEngine.isLoaded` |

## IndexedDB: `SCEditorDB`

Constants: `DB_NAME='SCEditorDB'`, `DB_VER=2`, `STORE='documents'`, `BIN_STORE='recycleBin'`.

- `documents`: keyPath `id`; indexes `modified`, `opened` (on `lastOpened`), `name` (on `title`).
- `recycleBin`: keyPath `id`; records get `deletedAt`.
- Record fields seen here: `id`, `title`, `data` (JSON string of the document), `modified`, `lastOpened`, `deletedAt`.

State vars: `_db`, `_currentDocId`, `_recSort` (`modified|opened|size|name`), `_recView` (`list|grid`), `_recPinned` (Set from `sc_pinned`), `_defaultSaveLocation` (`sc_default_save`: `device|drive`), `_dontSaveEmpty` (`sc_dont_save_empty` = `'1'`), `_recGridHoldTimers`.

| Function | Does |
| --- | --- |
| `openDB()` | Opens/caches DB, creates stores/indexes on upgrade |
| `genId()` | `Date.now().toString(36)` + random base36 |
| `makeUniqueTitle(base, excludeId)` | Appends ` (1)`, ` (2)`... if title exists |
| `dbMoveToBin(id)` | Copies doc to bin with `deletedAt`, removes from `documents` |
| `dbGetBin()` | All bin records |
| `dbRestoreFromBin(id)` | Moves back |
| `dbPermanentDelete(id)` | Removes from bin |
| `dbTouchOpened(id)` | Sets `lastOpened` |
| `dbGetAll()` | All documents |
| `dbDelete(id)` | Hard delete from `documents` |
| `dbRename(id, newTitle)` | Updates title |
| `formatSize(bytes)`, `formatDate(ts)` | Display helpers |

## Recents UI

| Function | Does |
| --- | --- |
| `recGridHoldStart/HoldEnd/ShowOverlay/HideOverlay/CardClick` | Grid cards: holding 3 s shows an action overlay; a normal click opens |
| `recOpenPicker()` / `recClosePicker()` | Sort and view picker (`#recPickerOverlay`) |
| `recOpenOptions()` / `recCloseOptions()` | Options sheet (`#recOptionsOverlay`) |
| `recOpenBulkDelete()`, `recBulkDeleteSelectAll()`, `recDoBulkDelete()` | Multi-select delete (`_bulkSelected`) |
| `recSavePins()`, `recTogglePin(id,title)`, `recOpenPinManager()` | Pins persisted to `sc_pinned` |
| `recOpenRecycleBin()` | Bin list with restore/delete forever |
| `recOpenBulkExport()`, `recBulkToggle`, `recDoBulkExport(asZip)` | Exports each doc as `.scd` (mime `application/x-sugarcane-document`) or `.txt` (pages joined by `\n\n---\n\n`); filenames sanitized to `[a-z0-9_-. ]`; zip via `JSZip` into `bulk_export.zip`, else individual downloads |
| `recRender()` | Builds the list/grid, sorted by `_recSort`, pinned first |
| `recCardHTML(doc,isLive)` / `recGridCardHTML` | Card markup |
| `escHtml(str)` | HTML escape |
| `recOpenDoc(id)` | Concurrency gate (`DOC.opening`), read from IDB, `DOC.flush()` current doc, set `_currentDocId`, `DOC.lockedTitle`, touch `lastOpened`, close recents, show `#editorContainer`, `loadData(JSON.parse(rec.data))` with stored title forced, show back button `#recBackBtn` |
| `recStartRename/FinishRename/RenameKey(id)` | Inline rename |
| `syncTitleToRecents()` | Pushes `#docTitle` to the record |
| `scheduleDriveTitleRename()` | Debounced (`_driveTitleRenameTimer`) Drive rename |
| `recConfirmDelete/CancelDelete/DoDelete(id)` | Two-step delete into bin |
| `recCreateNew()` | Gated by `_scGate('recCreateNew')`. Flushes old doc, clears identity, `resetPages()`, title `Untitled Document`, new `genId()`, `DOC.saveLocal()`; if default save is Drive and signed in, `makeDocLive(id)` |

## Routing and hooks

- `_scGate(name)`: calls `window.SCHooks.gate(name)`; a result of `false` blocks the action. `SCHooks = { gate, onFontLoaded, onPageNumbers }` are integration points for add-ons.
- `_isLoadingData`: true during `loadData`, suppresses autosave. `_openedFromRecents`, `_mgReady` (margin-barrier module ready), `_autoSaveTimer`.
- `checkConverterHash()`: hash to mode map. `#scd2pdfl/d` PDF, `#scd2jpgl/d` JPG, `#old2newl/d` update old `.scd`, `#scd2translatel/d` translate (`l` light, `d` dark). Theme is one-time, never saved. Adds `converter-mode` to `<body>` and shows `#converterApp`.
- `openRecentsScreen()` / `closeRecentsScreen()`: toggle `.visible` on `#recentsScreen`.
- `checkRecentsHash()`: `#recents`, `#recentsl`, `#recentsd`, `#recentslg`, `#recentsdg`, `#recentsll`, `#recentsdl`. Letter after `recents`: `l` light, `d` dark, none auto; trailing `g` grid, `l` list.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
