# Source 07: Tables, Links, Sidebar, Watermark, Page Numbers, Page Certificates (lines 17740-19500)

## Table editing

| Function | Does |
| --- | --- |
| `openEditTableAttrs()` / `applyEditTableAttrs()` | Reopen table modal pre-filled from DOM (`_readCellStyleFromDOM`, `_readTableBorderModeFromDOM`) and write changes back |
| `hideCtxMenu()` | Hides `#tableCtxMenu` |
| `tableAction(action)` | Cell-relative actions: `addRowAbove`, `addRowBelow`, `addColLeft`, `addColRight`, `deleteRow` (refuses last row: toast `Cannot delete the only row`), `deleteCol` (keeps at least one column), `deleteTable`. New cells are built by `makeCell(tag='td')` / `makeRow(cols)` |

## Link modal

Two kinds (`switchLinkType`): **link** (`#lnkTypeLink`) or **button** (`#lnkTypeButton`, styled `<a>`). Destination type chips `#lnkDestType` (`switchLinkDestType`): plain URL, or **defw** (dictionary link).

| Function | Does |
| --- | --- |
| `loadCustomLinkPresets()` | Fetches `customlinks.json` once (relative path); `[]` on failure. Source of button presets |
| `openLinkModal()`, `updateLinkDestVisibility()`, `updateLinkPreview()` | Open, show URL vs word field, preview |
| `_defwUrlPreview()` / `_buildDefwUrl(word)` | `https://mahi902.github.io/Oryn/defw.html#<l|d><encoded word>` (`l`/`d` = light/dark from theme). Hint text `Opens: <url>` |
| `lnkChipSel(btn, groupId)` / `lnkChipSelById(groupId, val)` | Chip groups (underline `underline`/none, etc.) |
| `renderBtnPresets(filter)`, `filterBtnPresets()`, `selectBtnPreset(item)` | Button style presets (`.btn-preset-item`, `data-style`) |
| `_normalizeUrl(u)` | Keeps `http(s)://`, `ftp://`, `mailto://`, `tel://`; `//x` becomes `https://x`; anything else gets `https://` prepended |
| `insertLink()` | Needs text and URL (toast `Fill in both fields`). Emits `<a href target="_blank" rel="noopener noreferrer" style=...>`; defw links add `data-no-redir="true"`. Button default style `background:#1976d2;color:#fff;padding:8px 20px;border-radius:6px;...`. Uses `insertHTML`, then autosave |
| `openEditLinkAttrs()` / `applyEditLinkAttrs()` | Edit existing link |
| `checkTextPopupSingleWord()` | Text popup shows word actions only for single words (`_selectionIsSingleWord`) |
| `openLinkModalFromWordPopup()` | Opens the link modal pre-filled with the word |

### Collab Edit/View buttons

`SPECIAL_BTN_DESIGNS`: `filled`, `outline`, `pill`, `ghost`, `underline` ("Text Link"), `subtle` ("Subtle Fill"). `openSpecialBtnPicker(type)` (`'edit'` or `'view'`, `_specialBtnPending`), `renderSpecialBtnDesigns()`, `closeSpecialBtnPicker()`, `confirmInsertSpecialBtn()` (uses the room's `links.edit` or `links.view`; label defaults `Edit` / `View`), `insertSpecialBtn(type)`. Design id in `_specialBtnDesignId` (default `filled`).

## Paste and cursor primitives

| Function | Does |
| --- | --- |
| `onPaste(e)` | If clipboard has an image item: cancels default, reads as data URL, inserts `makeImg(...)` at cursor. Otherwise native paste |
| `saveRange()` / `restoreRange()` | Store/restore selection in `S.lastRange`; used before any modal steals focus |
| `insertAtCursor(node)` | Inserts node at selection and puts caret after it |

## Sidebar controls

| Function | Does |
| --- | --- |
| `toggleSidebar()` | Show/hide `#sidebar` |
| `toggleWatermarkExpand()`, `toggleLineSpacingExpand()`, `toggleBgExpand()`, `togglePageNumberingExpand()`, `toggleTemplateExpand()`, `toggleMarginsExpand()`, `toggleWordCountExpand()` | Collapsible `.sb-section` blocks |
| `updateWatermark()` | Applies to every `.watermark`: text, `font-size` px, bold, font, position (`#wmPosition`, default `center`), color from `#wmColor` at **fixed opacity 0.07** |
| `wmEnsureFontOption(name)`, `wmPopulateFonts()` | Font list for watermark |
| `updateLineSpacing(v)` | Line height on all `.page-content` |
| `toggleGradientUI(t)`, `updateBackground()` | Background solid/gradient |
| `updateMargins(v)` -> `_updateMarginsCore(v)` | Sets `padding: Ncm` on every `.page`, syncs `marginTop/Bottom/Left/Right` inputs, re-renders page numbers; afterwards `mgAfterMargins` when `_mgReady` |
| `updateIndividualMargins()` -> `_updateIndividualMarginsCore()` | Per-side margins (default 2 cm each if blank) |
| `updateWordSpacing(v)` | Word spacing |
| `updateWordCountDetailed()` | Words (`split(/\s+/)`), characters without spaces, with spaces, sentences (`split(/[.!?]+/)`, segments >2 chars), reading time `max(1, round(words/200))` minutes; filled into `#wcs-*` elements |

### Hidden developer triggers in the watermark box

`updateWatermark()` checks the text box. If the text equals one of these strings **and** `#wmFontSize` is exactly `67`, it clears the box, resets size to `72`, and runs a shortcut instead of making a watermark:

| Text | Action |
| --- | --- |
| `test11062026` | `openRecentsScreen()` |
| `test24092026` | Sets `localStorage.scSentModelCtl = '1'`, `spApplyModelCtl()`, toast `Sentence Prediction model controls enabled` |
| `test25082026` | `openCollabLandingScreen(true)` (closable) |

## Page numbering

State `PN` (see source 01). Positions `vert-horiz`: `top|bottom` x `left|center|right`. Inputs: `#pnPages`, `#pnStart`, `#pnSize` (pt), `#pnColor`, `#pnHighlight`.

| Function | Does |
| --- | --- |
| `togglePageNumbering(enabled)`, `setPnPos(btn)`, `togglePnFmt(btn)` | Controls; formats `bold`, `italic`, `underline`, `strike` wrap the number in `<b> <i> <u> <s>` |
| `parsePnPages(str, total)` | Empty = all pages. Else comma list with ranges (`1-3, 5`), clamped to `1..total`, de-duplicated and sorted |
| `renderPageNumbers()` -> `_renderPageNumbersCore()` | Removes all `.page-num-stamp`, then per visible-order page in the filter creates a stamp. Number = `start + index within the filter`, so skipped pages do not consume numbers. Vertical offset 6 px; horizontal offset = page margin x 37.8 px/cm. Color `#888888` is treated as default (unset). Then calls `SCHooks.onPageNumbers` |

## Header and footer

`openHeaderModal(applyAll)`, `openFooterModal(applyAll)`, `applyHF(type)`, `applyHFAll(type)`.

## Page lookup helpers

`getCurrentPageEl()`, `getCurrentPageNum()`, `getPageElByIndex(n)`, `getPageContentByIndex(n)`, `getPageHeaderByIndex(n)`, `getPageFooterByIndex(n)`.

## Page certificate system (anti-duplication)

Every legitimate page carries `data-auth="<id>"` that must match an entry in `CERT.list` (ordered, parallel to page order). Only `addNewPage`, `addPageBefore`, `addPageAfter` may mint; only `_executeDeletePage` may revoke. Any `.page` without a matching certificate is treated as a duplication bug (bad undo replay, stray clone...) and **removed**, without trying to find out why.

| Name | Does |
| --- | --- |
| `CERT = { list, lastReset, _observer }` | State |
| `certGenId()` | 10 random bytes (`crypto.getRandomValues`) as id |
| `certMintForPage(pageEl)` | Sets `data-auth`, inserts id into `CERT.list` at the page's DOM index |
| `certRevokeForPage(pageEl)` | Removes id |
| `certResyncAll()` | Run on every fresh load. Rotates certificates only for pages that already had `data-auth`; a page without one is left uncertified (broken). First resync of a session certifies everything present |
| `certEnforce(opts)` | Removes uncertified pages' `.page-outer`; toast `Certificate check removed N uncertified page(s)` unless `opts.silent` |
| `certStartWatching()` | Debounced `MutationObserver` on `#editorArea` (`childList`, not subtree); re-runs enforcement when `.page` nodes are added/removed |

## Page add/delete

| Function | Does |
| --- | --- |
| `addNewPage()` | Gated `_scGate('addNewPage')`. `S.pageCount++`; builds `.page-outer#pageOuterN > .page#pageN` containing `.watermark#watermarkN`, `.page-header-area#pageHeaderN` (placeholder `Header...`), `.page-content#pageContentN` (`contenteditable=true`), `.page-footer-area#pageFooterN` (`Footer...`); inserted before `.add-page-btn`; inherits style from previous page (`pgInherit`), mints certificate, rebinds, refreshes watermark/background/margins/line spacing/page numbers/margin designs, autosaves unless `_isLoadingData` |
| `_buildPageOuter(uid)`, `_refreshPageState()` | Shared builders |
| `addPageAfter()` / `addPageBefore()` | Insert relative to the targeted page |
| `confirmDeletePage()`, `_resolveTargetPage()`, `_executeDeletePage(pageEl)` | Delete flow (hold-menu and sidebar share the last function) |
| `initPageIndicatorDrag()` | The floating `#pageIndicator` can be dragged after a **450 ms** hold (slop 8 px); position stored under `sc_pageind_pos`; snaps back if it leaves the viewport |
| `updatePageIndicator()` | Shows `cur/total`. With lazy pages (`LAZY.enabled`) it is O(1): `index = floor((scrollTop + clientHeight/2 - 36) / pageHeight) + 1`, page pitch = first page height + 20 |
| `updateWordCount()` | Footer counters; in lazy mode defers to a full pass (`LAZY._wcNow`) |

## Find / Replace (start)

`openFindModal()`, `openFindReplaceModal()`, `getPagesForSearch(pagesStr)`, `doFind()`, `doFindReplace(doReplace)`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
