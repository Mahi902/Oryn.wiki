# Source 05: Navigators, List Styles, Context Menu, Font Size, HR Insert, Banner (lines 15000-16500)

## Table and link navigators (same pattern as HR/image)

Hold-to-open lists of every table / link in the document. Preview scrolls to the item and flashes it (`flash()` timer); **Confirm** selects it; **Cancel** returns to the list.

| Navigator | Functions |
| --- | --- |
| Image (end) | `closeImgNavigator()`, `confirmImgSelect()`, `cancelImgConfirm()` |
| Table | `openTableNavigator()`, `previewTableNavigate(tbl, num)`, `closeTableNavigator()`, `confirmTableSelect()`, `cancelTableConfirm()` |
| Link | `openLinkNavigator()`, `previewLinkNavigate(a, num)`, `closeLinkNavigator()`, `confirmLinkSelect()`, `cancelLinkConfirm()` |

`bindListHold(btnId, holdFn)`: holding a list toolbar button **600 ms** runs `holdFn` and swallows the click. Used to open the custom list builders below.

## Custom numbered list (OL)

Hold the numbered-list button. Flow: `openOlCustomModal()` lists existing numbered lists (`Numbered List N` with checkbox; empty state "No numbered lists..."), `olPickerNext()` leads to `openOlStyleModal()` after 180 ms.

| Function | Does |
| --- | --- |
| `buildDigitGrid()` | Ten inputs `#olDigitGrid` for digits 0-9 (`maxlength=4`), each mapping a digit to any string (e.g. Arabic-Indic, Bengali, emoji) |
| `onDigitInput(inp)` | Updates `_olCustomDigits[digit]`, refreshes preview |
| `digitToCustom(n)` | Converts a number digit by digit |
| `updateOlPreview()` | Live preview |
| `applyOlCustom()` | Start number from `#olStartNum` (default 1). Targets selected lists (`_olSelectedLists`) or inserts a new `<ol>` at the cursor (`insertOrderedList`). Sets `start`, `list-style:none`, `padding-left:0`, `data-cust-type="custom"`, `data-cust-digits` (JSON), then `applyCustomOlToLis(ol)` |
| `applyCustomOlToLis(ol)` | For every `<li>` sets `list-style:none` and a `span.cust-counter` showing the number rewritten with the digit map |

## Custom bullet list (UL)

`openUlCustomModal()`, `ulPickerNext()`, `openUlStyleModal()`, `ulChipSel(chip)`, `updateUlPreview()`, `applyUlCustom()`. Stores `data-cust-bullet` (`_ulCustomBullet`) and `data-cust-color` (`_ulCustomColor`) on the `<ul>`; each `<li>` gets `list-style:none` and a `span.cust-bullet`.

## Context menus

`onContextMenu(e)` (decision order):

1. `VW.mode === 'viewing'`: suppressed.
2. Click inside `.sc-banner`: `showBannerPopup(banner, x, y)`.
3. `<hr>`, `<img>`, `svg[data-shape-type]`: return (their own handlers show popups).
4. Inside a table cell: show `#tableCtxMenu` (sets `S.ctxTable`, `S.ctxCell`); `<=768px` bottom sheet, else positioned at the cursor and flipped if it would overflow.
5. Outside `.page-content`: nothing.
6. Selection present: nothing (the text popup handles it).
7. Otherwise: records `S.currentContextPage`, `_dwEnsureCursorOnCurrentPage()`, saves `S.savedPasteRange`, shows the window menu `#winCtxMenu` via `showWinMenu(x,y)`.

| Function | Does |
| --- | --- |
| `showWinMenu(x,y)` / `closeWinMenu()` | Open/close `#winCtxMenu` (`.open`) |
| `openInlinePanel(panelId)` / `closeInlinePanel()` | Narrow screens only: panel replaces the menu (`.panel-open`); wide screens use fly-out submenus |
| `showSubmenu(id, parentItem)`, `hideSubmenu(id)`, `keepSubmenu(id)`, `checkSubmenuLeave(id)`, `hideAllSubmenus()` | Fly-out submenu hover logic |
| `wcmAction(action)` | `paste` (clipboard read, falls back to `execCommand('paste')`), `pastePlain`, `selectAll`, `locateCursor`, `summonCursor` |

### Cursor locator ("dw" helpers)

| Function | Does |
| --- | --- |
| `_dwRangeInEditor(r)` | Range is connected and inside `#editorArea .page-content[contenteditable="true"]` |
| `_dwGetCursorRange()` | Current selection if in editor, else `S.lastRange` |
| `_dwPageFromRange(r)`, `_dwStartRange(page)` | Page of range / start-of-page range |
| `summonCursor(page)` | Moves the caret to the context-menu page (the page you right-clicked) |
| `_dwEnsureCursorOnCurrentPage()` | Summons cursor to `S.currentContextPage` if none |
| `locateCursor()` | Scrolls caret's page to center and pulses `dw-cursor-target` on it for 1800 ms. No caret: toast `No cursor position to locate` |

## Font size engine

Sizes are stored in **pt** (`_pxToPt(px) = round(px * 0.75)`).

| Function | Does |
| --- | --- |
| `saveFsRange()` | Save selection before the toolbar steals focus (`_fsSavedRange`) |
| `stepFont(d)` | +/- step on `#fontSize` |
| `applyFontSizeInstant(size)` / `applyFontSize(size)` | Entry points |
| `_applyStyleToRange(range, cssProp, cssVal)` | Walks intersecting text nodes, reuses an existing single-property `<span>` where possible, otherwise wraps the text node in a new `<span style="prop:val">` |
| `_fsRangeUsable(r)` | Range sanity check |
| `_doApplyFontSize(size)` | Real work. For a collapsed caret it sets `fontSize` on the active span (`_fsActiveSpan`) so repeated steps keep resizing the same run. Otherwise `_applyStyleToRange(range, 'fontSize', size + 'pt')`, then `syncSnippetStyle` so multi-snippet selections resize together. `_fsApplying` guards against the selectionchange this triggers |
| `syncFontSz()` | Updates `#fontSize` from the caret (bound to keyup/mouseup) |

## Horizontal rule insert

| Function | Does |
| --- | --- |
| `insertHR()` / `_doInsertHR()` | Default `<hr>` style: `border:none; border-top:2px solid #ccc; margin:12px 0` |
| `_showHrInsertSheet()` | Style sheet: preview `#hrxInsPrev`, style tiles solid/dotted/dashed, swatches |
| `hrxInsPick(c)`, `hrxInsSync()` | Pick color from `HRX_COLORS` = `#cccccc #888888 #1f2937 #e53935 #fb8c00 #43a047 #1976d2 #8e24aa` |
| `_hrInsertStyle(style)`, `_hrInsertConfirm()` | Choose style, insert |

## Banner builder (`.sc-banner`)

Constants: `BANNER_TEXT_LIMIT = 1500` characters (longer text is cut to 1497 + `...`), `BANNER_LINK_LIMIT = 2000`.

A banner has three clickable zones: **image**, **title**, **description**. Each zone gets an action (`none`, `link`, `copy` text, ...) with a "redirect" flag. Layout `top` (default) and others via `_bannerSetLayout`; options: border toggle, text background (default `#fff`), transition row (default `solid`).

Modal flow (via `SCFlow` stages): `choose` -> `link` (craft from URL) or manual `edit`. `_bnrFrom` remembers the origin so Back says `Back` or `Change how to craft`.

| Function | Does |
| --- | --- |
| `openBannerModal()`, `setupBannerDZ()` | Open, drop zone |
| `bnrPreviewImg(input)`, `readBannerImage(file)` | Image to data URL |
| `bnrLayoutSel(btn)`, `_bannerSetLayout(layout)` | Layout chips |
| `bnrCharCount(inputId, countId)`, `bnrTitleInput()`, `bnrDescInput()` | Counters and limit enforcement |
| `placeCaretEnd`, `bnrSaveSelRange`, `bnrApplyFontSize`, `bnrApplyTextColor` | Rich-text controls in title/desc fields |
| `bnrZoneActionChange(zone)` | Show URL/copy inputs for chosen action |
| `bnrRenderPreview()`, `_bannerReadPreviewAction(kind)` | Preview |
| `_bnrGo(stage)`, `_bnrSyncBack()`, `bnrEdBack()`, `bnrStart(mode)`, `bnrSetChoosePreview()`, `bnrAfterCraft()`, `bnrChoose(mode)` | Stage navigation |
| `craftBanner()` | See below |
| `_bannerApplyToPreview(data)` | Loads saved banner data into editor |
| `openEditBanner()` | Edit existing banner |
| `_bannerReadAction(...)`, `_bannerSetAction(group, value)`, `_bannerSetTheme`, `_bannerResetControls()` | Action UI state (copy theme controls removed; old saved values still read) |
| `_bannerActionUrl(url, redir)` | Normalizes URL (`_normalizeUrl`), caps at link limit |
| `_bannerCopyUrl(text)` | Copy payload capped at text limit |
| `_bannerPlain(el)`, `_bannerLimitText(v)`, `_bannerLimitInput(el)` | Text helpers |
| `_bannerApplyAction(el,cfg,fallbackText)`, `_wireBannerPart(el)`, `_bannerActionText(el)`, `handleBannerPartClick(el,e)` | Runtime click behavior of each zone |
| `showBannerPopup(banner,x,y)` | Right-click popup |

### `craftBanner()` (privacy note)

Builds a banner from a page URL: reads `#bnrCraftUrl`, normalizes, caps length; empty = toast `Enter a page link first`. It fetches the page HTML **from your browser** (`mode: cors`, `credentials: omit`, `cache: no-store`, redirects followed). If that fails (most sites block CORS) it retries through the third-party proxy `https://api.allorigins.win/raw?url=<encoded>`, which means the target URL is sent to that service. Parsed with `DOMParser`; title from `og:title`, `twitter:title`, `<title>`; description from `og:description`, `twitter:description`, `description`; image from `og:image`, `twitter:image`, `twitter:image:src` (resolved against the URL). All three zones are set to action `link` pointing at the URL with redirect on. Success toast `Banner crafted`; failure message says the site may block browser requests.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
