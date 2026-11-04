# Sugarcane Editor: Document Model and Saving

Source: `sceditor.html` `collectData()` (24794), `DOC` object (~30170-30375), recents globals (9550).

## Save flow

| Piece | Behavior |
| --- | --- |
| `scheduleAutoSave()` | Calls `DOC.schedule()`. Debounced save fires **1500 ms** after the last trigger (typing, page add, etc.) |
| `DOC.save()` | Saves the open document, local or Drive depending on where it lives |
| `DOC.saveLocal()` / `dbSaveCurrent()` | Writes to IndexedDB `SCEditorDB` store `documents` |
| `DOC.saveDrive()` / `driveSaveCurrent()` | Writes to the Drive file for live documents |
| Flush | Saves whatever is open right now and clears the pending debounce |
| Tick | `startTick()` runs `_tick()` every **10 s** (`stopTick()` clears it) |
| Default location | `sc_default_save` = `device` or `drive` |
| `sc_dont_save_empty` | Skip saving empty docs (only relevant when Drive is default) |
| Live docs | `sc_live_index` maps doc ID to Drive file. `isDocLive(id)` checks it |

### Drive sync (`driveFetchAll`)

Lists Drive files whose name contains `.scd` and are not trashed (fields: id, name, modifiedTime, size, ordered by modified desc). Sync bar shows result; "Sync failed, check connection" on error.

### Recents globals

`_currentDocId`, `_recSort` (`modified`, `opened`, `size`, `name`), `_recView` (`list`, `grid`), `_recPinned` (from `sc_pinned`). Grid cards have a 3-second hold gesture.

## Document data (`collectData()`)

Saved into the `.scd` payload.

| Group | Fields |
| --- | --- |
| Identity | `id`, `title`, `pages` |
| Settings | `settings` |
| Margins | `margin`, `marginTop`, `marginBottom`, `marginLeft`, `marginRight`, `allowMarginOverride`, `customMarginsEnabled`, `activeMargins`, `customMargins` |
| Background | `bgType`, `bgColor`, `angle` |
| Text | `spacing`, `font`, `wordSpacing`, `zoom` |
| Watermark | `watermark`, `wmColor`, `wmFontSize`, `wmPosition`, `wmBold`, `wmFont` |
| Page numbers | `pnEnabled`, `pnPages`, `pnStart`, `pnPosition`, `pnFormats`, `pnSize`, `pnColor`, `pnHighlight` |
| View | `scalingEnabled`, `lazyPagesEnabled`, `lazyPagesManual`, `scaleUnit`, `scaleInterval`, `scaleRulerSize` |
| Assistive | `awSpellCheck`, `awWordPred`, `awSentPred`, `awAutoAssist`, `awGrammarCheck`, `awOffensive`, `awPlaceholder` |

Document settings travel with the file, so spell check, watermark, margins and numbering reopen as saved.

## Collab per-user controls (`scCtlModal`, ~37139)

Opened per participant (admin-gated through `SCAdmin.require()` when present). Has a search box and **Reset** (confirm, clears every permission override for that user).

Control fields: `scCtlBC` (blocked commands), `scCtlBF` (blocked functions), `scCtlBS`, `scCtlJs` (JavaScript that runs on the guest's side at every load, saved with "runs on their side"), `scCtlLog`, `scCtlMsg` / `scCtlMsgTitle` (message to the user).
