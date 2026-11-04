# Source 18: Open Drive Doc, Backup Sheet, Recents Picker, Per-Document Menu (lines 30530-31735)

Continues [[Source 17|Sugarcane-Editor-Source-17-Auth-Flow-DOC-Save-Engine-Drive-Live-Docs]]. UI-level description of Recents is on [[Recents, Accounts and Embedded Tools|Sugarcane-Editor-Recents-Accounts-and-Embedded-Tools]].

## `recOpenLiveDoc(driveFileId)`

1. `DOC.opening` already true: toast `Please wait, document is loading…` and return.
2. Sets `DOC.opening`, animates the card, `await DOC.flush()` (saves whatever is open).
3. Fetches and parses the file. Failure: `Could not parse Drive document`.
4. Title priority: list cache, then `data.title`, then `data.meta.title`, then `Untitled`; written into `data.title` so `loadData` restores it.
5. **Identity is stamped before `loadData`**: `_currentDocId = null`, `_currentDocIsLive = true`, `_currentDocDriveId = id`, `DOC.lockedTitle = title`. This keeps any save triggered during load pointed at Drive.
6. Closes Recents, shows `#editorContainer` (`flex`), `loadData(data)`, re-stamps `#docTitle`, shows the Recents back button, toast `Drive document opened`.
7. Error: `Failed to open Drive document: <msg>`. `finally` always clears `DOC.opening` and the card's opening state.

## `openDriveBackupSheet()` (`#driveBackupOverlay`)

- Signed out: message `Sign in with Google to manage Drive documents.` and a Google button that closes the sheet and opens the auth modal.
- Nothing anywhere: `No documents yet.`
- Otherwise two sections: **local** documents (title, date, size, **Move to Drive** button calling `makeDocLive(id)`) and **live** documents (title, date, size, `Live` badge, remove button).

## Recents sort and options picker (`recOpenCombinedPicker`, `#recPickerOverlay`)

| Section | Options |
| --- | --- |
| Sort By (`_recSort`) | `modified` (Last Modified), `opened` (Last Opened), `size` (File Size), `name` (Name). Picking closes the picker and calls `recRender()` |
| Options | **Manage Pinned** (`recOpenPinManager()`) |
| Default Save Location (`_defaultSaveLocation`) | `device` or Drive; checked option is highlighted. `finishImport` uses it to decide whether to auto-move an imported document to Drive |

Colors follow `body.dark`.

## Per-document bottom sheet

State: `_dmDocId`, `_dmDocIsLive`, `_dmDocTitle`, `_dmDocIsPinned`, `_dmSheetStack` (back navigation: `{title, renderFn}`), drag vars `_dmDragStartY/CurY/ing/_dmSheetH`. `recShowDropdown(docId, btnEl, title, isPinned, isLive)` opens it; `recDocMenuClose()`, `recDocMenuBack()`, `_recDocMenuPush(title, renderFn)`, `_recDocMenuPushMain()`, `_recDocMenuRender(title, renderFn, showBack)` manage the stack; `_rdmsRow(icon, label, sub, danger, chevron, onclick)` and `_rdmsGroup(...rows)` build rows. `_dmInitDrag()` adds drag-to-dismiss (`onStart`/`onMove`/`onEnd`).

Main menu (`_recDocMenuRenderMain`), by group and document type:

| Group | Local document | Drive (live) document |
| --- | --- | --- |
| 1 | **Pin/Unpin** (`recTogglePin`), **Share**, **Move to Cloud** (signed in only; if Drive still loading: toast `Drive is still loading, please wait.`), **Details** | **Share**, **Move to Device** (confirm page), **Details** |
| 2 | **Copy Raw Link** ("Quick link with the file baked in"), **Make a Copy**, **Download** | Copy Raw Link, Download (no Make a Copy) |
| 3 | **Rename** (inline `recStartRename`), **Print** (`recOpenDoc(id)` then `window.print()` after 600 ms) | **Rename** ("Change document name on Drive") |
| ID | **Document ID** row: permanent device-local address from `scEnsureDocId(id)`; shows `Loading…` then the id or `Unavailable` | none |
| Danger | **Move to Bin** ("Can be restored within 7 days", `recConfirmDelete`) | **Delete from Drive** ("Cannot be undone", confirm page) |

Sub-pages: `_recDocMenuRenderShare` (public-link toggle via `driveSetPublic`/`driveRemovePublic`, `applyDriveShareState`, `rawLink = origin+pathname`), `_recGenerateTempLink`, `_rdmsCopyDriveLink`, `_rdmsCopyShareLink`, `_recShareAsSCD`, `_recDocMenuRenderDetails` (preview, word count, size, dates, location), `_recDocMenuRenderMoveToDevice`, `_recDocMenuRenderDeleteFromDrive`, `_recDocMenuRenderRename`, `_recDocMenuRenderCopyLink` + `_rdmsDoCopyLink`, `_recDocMenuRenderDownload`, `_recDocMenuRenderDocId`.

## Actions

| Function | Behavior |
| --- | --- |
| `_recDownloadDocAs(id, isLive, fmt)` | Loads from Drive or IndexedDB (`Document not found`). File name = title with anything outside `a-z0-9_-. ` replaced by `_`. `scd`: JSON, toast `Exported as SCD`. `txt`: each page's HTML to text, joined by blank lines, `Exported as TXT`. `pdf`/`docx`/`jpg`: if the document is not the open one, toast `Opening document for export…`, opens it, waits 500 ms, then `doExport(fmt)`. Error: `Export failed: <msg>` |
| `_recDuplicateDoc(id)` | Copies the IDB record with title `<title> Copy` made unique by `makeUniqueTitle`, new `genId()`, `created = modified = now`, `lastOpened = 0`. Toast `"<title>" created`; error `Duplicate failed: <msg>` |
| `recDropAction(action)` | Legacy router (`delete`, `rename`, `pin`) for old callers |
| `driveSyncLiveDoc(fileId)` | Toast `Fetching latest from Drive…`; re-fetches. If that document is open it is **reloaded** (`Document updated from Drive`) so unsaved local edits are replaced; otherwise `Synced`. Error `Sync failed: <msg>` |

`authInitFromCookie()` runs both on `DOMContentLoaded` and immediately at script load (line 31734-31735).

Continues at 31737: import dialog sources (Upload, URL, Google Drive).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
