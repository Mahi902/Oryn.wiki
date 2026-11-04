# Source 43: Storage Tray Script (`SCStash`) and Radial Storage Menu (lines 42091-42417)

Follows [[Source 42|Sugarcane-Editor-Source-42-Field-Skin-SCHit-Overlap-Engine-Stash-CSS]] (tray CSS lives there). User-level behavior: [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]].

Header: drag an element up onto the toolbar to store it (data intact); drag it back out onto any page. Exits silently if `.toolbar` is missing.

## State and storage

| Var | Meaning |
| --- | --- |
| `SK = 'sc_stash_v1'` | **`sessionStorage`** key: tray survives reload, not a closed tab |
| `items` | Array of records `{id, html, icon, label, thumb?}` |
| `uid` | Next id = max stored id + 1 (computed on load) |
| `mode` | `'closed'` or `'open'` (tray visible without dragging) |
| `dragging` | True while an element is being dragged toward the tray |
| `lastTouchAt` | Timestamp used to ignore emulated mouse events after a touch |

`save()` writes JSON (errors swallowed).

## DOM built at boot

- **Tray bar** `div#scStash.toolbar.sc-stash`, inserted right after `.toolbar`. Children: `.sc-st-col` (chevron_left, title `Collapse — back to toolbar`), `.sc-st-title` (icon `inventory_2`, `Stored`, `.sc-st-n` count), `.sc-st-drop` (icon `move_to_inbox`, `Drop here to store`), `.sc-st-items` (chip strip), `.sc-st-clr` (Delete, title `Hold 3 seconds to delete all stored items`, with `.sc-clr-fill` + `.sc-clr-content`).
- Chip strip wheel: vertical wheel scrolls it **horizontally** (`scrollLeft += deltaY`, non-passive).
- **Ghost** `#scStashGhost` appended to `body`.
- **Expand button** `.tbtn.sc-st-exp` (icon `inventory_2` + `.sc-st-badge`, title `Open storage tray`): inserted as the **first child of the toolbar** only while the tray has items; removed at zero. Click -> `mode='open'`.

## `apply()`: the single render function

1. No items and not dragging -> `mode='closed'`.
2. Bar is shown when `dragging` **or** (`mode==='open'` and items exist). Showing the bar **hides the main toolbar** (`.sc-tb-hide`); classes `show` and `drag` are set.
3. Updates both counters, adds/removes the expand button, rebuilds all chips, saves.

## Hold-to-clear (`CLR_MS = 3000`)

Mouse (left button only) or touch (`passive:false`) on Delete with at least one item: starts `holding`, animates `.sc-clr-fill` width 0 -> 100% over 3 s (`transition:none` then a double step via rAF), and a 3 s timeout empties `items` and toasts `Storage cleared` (success). Release, leave, touchend or touchcancel resets (`width .15s ease`) and clears the timer. Context menu suppressed.

## Chips (`chip(it)`)

Title: `Drag onto a page to move it out · click to place a copy (stays stored)`. Shows a 28 px thumbnail (images) or icon, a truncated label, and a remove `x` (removes only that item). Both `mousedown` and `touchstart` (passive:false) call `chipDrag`; a mousedown within **800 ms** after a touch is ignored so one tap cannot act twice.

## Snapshot format

| Function | Behavior |
| --- | --- |
| `describe(el)` | Host = `el.closest('.sc-banner-shield')` or `el`. **Text box**: icon `text_fields`, label = first 22 chars of its text (whitespace collapsed) or `Text box`. **Image**: icon `image`, label `Image`, `thumb` = its src. **Banner** (`.sc-banner`, `.sc-banner-shield`, or contains one): icon `view_carousel`, label = `.sc-banner-title` text (22 chars) or `Banner`. Anything else: icon `widgets`, label = lowercase tag name |
| `snapshot(el)` | Deep clone of the host; strips classes matching `sc-hit-bad`, `picked`, `selected`, `img-active` from every node; record `{id, html: outerHTML, ...describe}` |

## Dragging an element INTO the tray

`begin(el, e)` is exported as `SCStash.begin`; called by the text box drag (Source 40) and by a wrapper on `window.startImgDrag` (images and banners; **skipped for locked images** via `S.lockedImgs`). It records the start point and attaches capture-phase move/up listeners.

- `mv`: after the pointer moves **> 8 px**, `dragging=true`, the ghost shows the item's icon + label and `apply()` swaps the toolbar for the tray's drop zone. While moving, the ghost follows at `+14, +14`; `over(p)` tests the pointer against the visible bar rect and toggles `.hot`.
- `up`: listeners removed. If the pointer was released over the bar after a real drag: pushes `snapshot(el)`, then in a `setTimeout(0)` (after the editor's own drag-end handlers) removes the host element, drops it from `S.lockedImgs`, calls `hideImgPopup()`, `depickImg()`, `checkContent()`, re-applies, and toasts `Stored — drag it from the tray onto any page` (success). If it was a drag that missed: just `apply()` to restore the toolbar.

## Dragging a chip OUT (`chipDrag`)

- Never cancels `touchstart` (`touch-action:pan-x` lets sideways swipes scroll the tray; vertical drags reach the handler). Mouse path calls `preventDefault`.
- **Drag** (moved > 6 px): ghost follows; on release `pageAt(x,y)` finds the page under the pointer (`elementFromPoint` with ghost hidden; `.page-content` or the page's content child). If found and not `_busy`: `restore()`; on success the item is **removed from storage** (a move). `_busy` prevents double-drop.
- **Click/tap** (no move): target page = `viewPage()`; position = 35% across the page and about a third down the visible part (clamped 40-160 px from the visible top). Places a **copy**; the original stays; each repeat click offsets the copy by `(k % 6) * 22` px diagonally; toast `Copy placed — still in storage`.
- `touchcancel` aborts and hides the ghost.

### `restore(it, pc, x, y)`

Parses `it.html` through a `<template>`, appends the root hidden to the page, then (all in try/catch, because **once appended it counts as placed**; a later error must never leave the item in storage or duplicates appear): finds the first descendant with `position:absolute` (else forces `position:absolute` on the root), converts screen x/y to page coordinates using the page zoom `z = rect.width / offsetWidth`, centers the element on the point (clamped to >= 0), reveals it, **re-wires** behaviors (`wireImg` on the root and on images outside banners; `wireBanner` for banners), runs `SCHit.place(posEl)` (free-spot search, Source 42) and `checkContent()`. Returns false only if the HTML has no element.

### `viewPage()`

Picks the page with the largest visible height inside `#editorAreaWrapper`; if the caret's page has more than **80 px** visible, it wins instead. Returns its `.page-content` or null.

## Radial storage menu (desktop right-click)

API: `openRad(x, y)` / `closeRad()` (exported as `SCStash.openRadial` / `closeRadial`). Does nothing with no items. Closing: Escape (capture), window resize, the close button `.sc-rad-x`, or a mousedown on the backdrop. Context menu on the overlay is blocked.

**Layout** (center clamped to 70 px inside the viewport):

| Items | Mode |
| --- | --- |
| **N <= 12** | **Ring**: radius `max(84, N*52/(2*PI))`, items start at the top and go clockwise. Label `Storage · N items` |
| **N > 12** | **4 quadrants** (Top left, Top right, Bottom right, Bottom left), `per = ceil(N/4)` items each. Each quadrant is first a stacked **badge** at radius 74 along its diagonal (first item's face + count) |

**Quadrant levels** (`st = {sec, lvl, page}`), driven by `mousemove` distance `d` from center:
- `d < 30` -> none (`sec=-1`, label `Move toward a corner · N items`).
- Otherwise `sec` = sector by angle; `lvl 1` for `d < 118`, **`lvl 2` for `d >= 118`**; once at level 2 it stays until `d < 84` (hysteresis).
- **Level 1**: preview of the **first 5** items of that quadrant as small tiles (`.sm`) on an arc at radius 130 (span 1.45 rad). Other quadrants' badges stay; the active one is replaced.
- **Level 2**: fan of up to **25 per page** (`PAGE = 25`) on concentric arcs: ring `r = 100 + ri*54`, capacity `floor(r*span/54)` per ring (span 1.5 rad), whole fan shifted to stay **8 px inside the viewport**. Other quadrants' badges dim. More than 25: **mouse wheel pages** through (wraps); label shows `scroll for page n/m`.
- Hovering a tile swaps the label to that item's label (`data-label`).

**Interaction**: mousedown on a tile (left button) hides the overlay (`visibility:hidden`, `pointer-events:none`, so the page beneath receives the drop), starts `chipDrag` (same click = copy / drag = move rules), and closes the menu after the next mouseup.

## "Storage" entry in the desktop right-click menu

If `#wcmPaste` exists, inserts `#wcmStorage` (`.wcm-item`: icon + `Storage` + count pill `.sc-wcm-n`) right after it, hidden by default. `window.showWinMenu` is wrapped: shown only when there are items **and `innerWidth > 768`**; count refreshed each time. Click: closes the window menu (`closeWinMenu`) and opens the radial menu at the click point.

## Exports and init

`window.SCStash = { begin, get items(), openRadial, closeRadial }`, then `apply()` (restores the expand button/badge from session storage).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
