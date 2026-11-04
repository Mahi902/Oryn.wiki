# Source 02: Collab Landing, initEditor, Insert Tools, Fonts (lines 10500-12000)

## Collab landing screen (`#collabl` / `#collabd`)

Opens a create/join room screen instead of the editor. The editor is mounted off-screen underneath so a base `.scd` can be imported and `SCCollab.startSession()` captures real page content when the room is created. Theme comes one-time from the hash (`l` light, `d` dark) and is also written to cookie `toolsuite_theme` (`max-age=31536000`, `SameSite=Lax`).

| Function | Does |
| --- | --- |
| `checkCollabHash()` | Matches only `#collabl`/`#collabd`. Sets theme, awaits `waitForSugarcaneAddons()`, hides `#loadingScreen` and `#editorContainer`, calls `openCollabLandingScreen(false)`, clears hash with `history.replaceState`, after 100 ms runs `initEditor()` and assigns `_currentDocId = genId()` if empty |
| `openCollabLandingScreen(closable)` | Starts on the `create` tab; `closable` decides whether it can be dismissed |
| `renderCollabLandingIdentity()` | Shows current display name |
| `collabLandingNameChanged(v)` | Name input handler |
| `closeCollabLandingScreen()`, `closeCollabBanner()` | Dismiss |
| `collabLandingSwitchTab(tab)` | `create` or `join` |
| `collabImportBase(file)` | Accepts only `.scd` (checked on lowercase name). Reads as text, parses, uses `data.title` or filename stem or `Imported Document`, shows `#collabImportBadgeName` |
| `collabLandingCreate()` | Creates room |
| `collabLandingJoin()` / `collabLandingCancelJoin()` | Join by code / abort |

## `initEditor()` (line 10737)

Called once the editor is shown. In order: `bindPages()`, `updatePageIndicator()`, `updateWordCount()`, `startOverflowCheck()`, `initTheme()`, `initTips()`, `certResyncAll()`, `certStartWatching()`, `loadTemplateFromHash()`, `loadPopupCollapseStates()`.

Listeners added:
- `#editorAreaWrapper` scroll: `updatePageIndicator`.
- document click: `onDocClick`. Capture scroll: `syncResizeHandle`.
- `contextmenu`: default browser menu always blocked (capture phase), then `onContextMenu` handles it.
- `keydown`: **Escape** closes all modals (`closeAllMdl`), font chooser, text/hr/img/banner popups, window menu, `SCTheme`, recents. **Ctrl/Cmd+P** opens export modal (print is overridden). **Ctrl/Cmd+S** blocks the browser save and runs `dbSaveCurrent()` then toast `Saved to Recents`.
- `beforeprint`: stopped (`stopImmediatePropagation`).

## Popup collapse (cookie-persisted)

`POPUP_COLLAPSE_KEYS`: `textPopup`->`tpCollapsed`, `imgPopup`->`imgCollapsed`, `hrPopup`->`hrCollapsed`, `tableCtxMenu`->`tblCollapsed`. Value `'1'` = collapsed. Cookies: path `/`, one year.

| Function | Does |
| --- | --- |
| `getCookie(name)` / `setCookie(name, value)` | Cookie helpers (`encodeURIComponent` on write) |
| `loadPopupCollapseStates()` | Adds `collapsed-popup` to each saved popup |
| `_syncCollapseIcon(pop)` | Updates `.popup-collapse-btn` icon |
| `_clampPopupInViewport(pop)` | Keeps popup on screen |
| `togglePopupCollapse(popupId, cookieKey)` | Toggle and save |
| `buildCollapsedRow(popupId)` | Compact row shown while collapsed |

## ColorLabs iframe integrations

All load from `https://mahi902.github.io/Oryn/ColorLabs/` in an overlay iframe and talk via `postMessage`. Theme is passed in the URL from `body.dark`.

| Tool | URL file | Overlay/ids | Behavior |
| --- | --- | --- | --- |
| Color chooser | `colorchooser1.html` | `#ccOverlay`, `#ccPopup`, `#ccFrame` | Replaces every native `<input type=color>`. Helpers: `ensureColorId`, `makeSwatch` (adds `.cc-swatch-fill` button `<id>_btn`), `scanColorInputs(root)`, `blockNativeColorInput`, `_ccBuildUrl(current)`, `_ccApply(hex)` (sets input, fires `input`/`change`, calls optional callback `window[callbackFnName](index, hex)`), `_ccClose()` |
| Action confirmation | `actionconfirmation1.html` | `#acOverlay`, `#acPopup` | Themed confirm dialog. `_acBuildUrl(opts)`, `_acClose()` |
| Draw | `draw1.html` | Draw overlay | `_drawInsert(dataUrl)` inserts result as image. Listens to `message` |
| Chart | `chartmaker1.html` | Chart modal | Frame src = `CHART_URL + '#theme=<light|dark>|title=Insert+Chart'`. `_chartInsert(dataUrl)` uses the `insertImage()` pipeline (`insertAtCursor(img)`) |

## Insert Mind Map (inline IIFE, root node `n1`)

State `S = { n: {id: {id,t,x,y,p,c,l,w,h}}, id: counter, l: [[a,b]...] }`. Starts with `{id:'n1', t:'Central idea'}`.

| Function | Does |
| --- | --- |
| `reset()` | Fresh map |
| `snap()` / `restore(j)` / `btns()` | Undo/redo stack of JSON strings, max 60. `#mmUndo`/`#mmRedo` disabled state |
| `wrap(t)`, `meas(n)` | Word-wrap text, measure node: width `max(96, longestLine*8.2+3x)` |
| `kids(id, side)` | Children; root children alternate left/right |
| `H(id)` | Subtree height |
| `place(id, list, dir)`, `layout()` | Tidy-tree layout from root outward |
| `fit()` | Fit-to-viewport |
| `draw()` | Render SVG |
| `place_tools()` | Floating node toolbar |
| `add(parent, startEdit)`, `del()`, `edit()` | Node CRUD (root can't be deleted; delete removes subtree) |
| `startLink()`, `stopLink()`, `toggleLink(to)` | Cross-links: click source, then target; clicking an existing link removes it (`hasL`) |
| `pickColor()` | Node color via color chooser (default `#fde68a`) |
| `lpath(a,b)` | Cubic bezier link path |
| `accent()`, `ink(c)` | Theme accent; readable text color for a fill |
| `up`, `zoomC(f)` | Pointer pan, pinch (two pointers in `P`), zoom |
| `png()` | Rasterize to PNG for insert |

## Insert Graph (coordinate plot)

Options object `O()` read from the form: `conn` (connect points), `fill`, `lbl` (point labels), `grid`, `nums`, axes `px/nx/py/ny` (show +x/-x/+y/-y), limits `mpx/mnx/mpy/mny`, `freq` (tick spacing), `lw` line width (default 2.5), `ps` point size (default 5), `xl`/`yl` axis labels (default `x`,`y`).

| Function | Does |
| --- | --- |
| `num(id)` | Parse abs value or null |
| `fmt(n)` | Round to 6 dp |
| `rgba(h,a)` | Hex to rgba (fallback blue `37,99,235`) |
| `nice(minUnits)` | Tick step 1/2/5 x 10^n |
| `toX/toY/fromX/fromY` | World/canvas transforms using view `V = {s, ox, oy}`; scale clamped 2..4000 |
| `render(c,w,h,o,exporting)` | Draws axes, grid, arrows (`ar`), points, lines |
| `draw()`, `ratio()`, `size()` | Aspect ratio: `auto`, `custom` (`#gmRw`), preset; canvas sizing |
| `list()`, `addPt(x,y)` | Point list UI, `#gmCount` |
| `rel(e)`, `zoomAt(mx,my,f)`, `fit()` | Pointer to canvas coords, zoom about cursor, fit all points |
| `png()` | Export width clamp 120..2400 (default 720) via `#gmOw` |
| `reset()` | Clears points, default colors `#2563eb` |

## Insert QR / Barcode

State `ST = {kind:'qr', ct:'text', shape:'square', ef:'square', eb:'square', ec:'M', fill:'solid', ws:'WPA'}`. Barcode kinds `BC = ['c128','c39','ean13','ean8','upca','itf','codabar']`. Default output width `#qrOw`: 220 for QR, 360 for barcodes (until user edits).

QR content types (`ST.ct`, built by `qrText()`): `text`, `wifi` (`WIFI:T:<WPA|WEP|nopass>;S:..;P:..;H:true;;`), `email` (`mailto:` with subject/body), `phone` (`tel:`), `sms` (`SMSTO:num:msg`), `vcard` (VERSION 3.0: N, FN, ORG, TEL...), `geo` (`geo:lat,lon`). Special chars `\ ; , : "` escaped.

| Function | Does |
| --- | --- |
| `enc128`, `enc39`, `encItf`, `encCb` | Code 128, Code 39, Interleaved 2 of 5, Codabar encoders to `0/1` module strings. Throw `Enter a value` on empty |
| `digits(v,a,b,name)` | Digit-only length validation |
| `ean13bits(d)`, `chk(body)` | EAN/UPC bits, mod-10 checksum (weights 3/1) |
| `barcode()` | Dispatch by kind |
| `matrix(text, ec)` | Uses `qrcode()` from `vendor/qrcode.js`; throws if library missing |
| `rrp`, `shp(c,x,y,sz,t,inner)` | Rounded-rect and module/eye shape drawing |
| `QO()` | Options: shape, eye frame `ef`, eye ball `eb`, `fill` solid/gradient, colors `qrC1 qrC2 qrCE qrCBg qrBg bcC` |
| `drawQR(c,S,m,o)` | Skips the three finder eyes for custom drawing and modules under the logo (`inLogo`) |
| `drawBC(c,sc,b,o)` | Bars with module width `mw`, margin `mg`, height `h`, optional text line (22 px) |
| `BO()` | Barcode options: module width >=1, height >=30 |
| `ecEff()` | Forces EC level `H` when a logo is set |
| `build()`, `update()`, `sched()` | rAF-debounced render; errors shown in `#qrHint.err` via `hint(t, err)` |
| `chipGroup(id,key,cb)` | `.sm-chip` button groups bound to `ST` |
| `reset()` | Restore defaults |

## Content tracking, binding, overflow, overlap

| Function | Does |
| --- | --- |
| `checkContent()` | Sets `S.hasContent` (any page with text or media). When true, `#importBtn` is disabled with title `Importing is disabled while you have content.`; otherwise title `Import .scd file` |
| `bindPages()` | Once per `.page-content` (`_bound` flag): `input` runs `updateWordCount`, `checkContent`, `wireHr` on every `<hr>`, `onPageInputAW` (if spell/predict on), `scheduleAutoSave`, `_pgmgrRefreshStats`; `paste` -> `onPaste`; `keyup`/`mouseup` -> `syncFontSz`; wires existing `<img>` (`wireImg`) and `.fw-field` (`wireFormField`). Header/footer areas get `contentEditable='false'` (editable only via modal). Ends with `initHoldDetection()` |
| `startOverflowCheck()` | `setInterval` 900 ms: any `.page-content` (lazy-loaded only, `_lazyCheck`) with `scrollHeight > clientHeight + 6` shows `#overflowAlert`; also runs `checkOverlappingPages()` and `_pgmgrRefreshStats()` |
| `OP = { _panelOpen }` | Overlap panel state |
| `checkOverlappingPages()` | Updates badge count, re-renders list if panel open |
| `toggleOverlappingPages()` | Shows `#opPanel`, rotates `#opChevron` |
| `_renderOPList(pages)` | Lists overflowing pages as red rows (`Page N`, overflow px = `scrollHeight - clientHeight`); click jumps to page. Empty state: `No overlapping pages` text |

## Font chooser (`FC`)

Scope `document` or `selection` (selection only if `FC.savedRange` is non-collapsed; shows `#fcScopeRow`, buttons `#fcScopeDoc`/`#fcScopeSel`).

| Function | Does |
| --- | --- |
| `openFontChooser(scope)` / `closeFontChooser()` / `setFcScope(scope)` | Open, close, switch scope |
| `fcSelectFont(name)` | Apply to doc or selection |
| `addFcFontOption(name)` | Adds to list, also repopulates header/footer font list (`hfPopulateFonts`) |
| `deleteFcFont(name, item)` | Remove custom font |
| `filterFcFonts(q)` / `filterFcOnlineFonts(q)` | Search installed / online lists |
| `loadFcCustomUrl()` | Accepts Google Fonts URL. A `fonts.google.com/specimen/<Family>` link is converted to `https://fonts.googleapis.com/css2?family=<Family>&display=swap`. Anything not starting with `https://fonts.googleapis.com/` is rejected. Empty input toast: `Enter a Google Fonts URL` |
| `handleFontUpload(input)` / `handleFontUploadFc(input)` | Upload font file (second form auto-selects it) |
| `_loadFontFile(file, autoSelect)` | Wraps `__loadFontFileCore` and fires `SCHooks.onFontLoaded` |
| `selectFont(name)`, `addFontOption(name)` | Legacy aliases |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
