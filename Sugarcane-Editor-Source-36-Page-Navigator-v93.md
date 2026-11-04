# Source 36: v93 Page Navigator (Thumbnail Grid, Reorder, Duplicate, Delete, Insert) (lines 38897-39391)

Follows [[Source 35|Sugarcane-Editor-Source-35-Sheet-Dock-Top-Bottom-Handles]]. One IIFE in `<script id="sc-v93-pages">`, guarded by `window.__scPgx`. Click the **page indicator** (top right, `#pageIndicator`; Enter or Space also open it) to see every page as a small preview: jump to a page, drag to reorder, select several to delete or duplicate, or insert a blank page at any position. Modal id `#pageNavMdl`, grid `#pgxGrid`.

## State `PGX`

`{sel:Set(cards), selMode, press, drag, pw:793.8, ph:1122.5, io, lastDrag, busy, quiet}`. Helpers: `unit(p)` (page's `.page-outer` or itself), `pagesNow()` (all `#editorArea .page`), `cards()` (all `.pgx-card`), `toast`, `reduced()` (reduced-motion).

`lock()`: re-entrancy guard for add/duplicate/delete. If `busy`, returns false; else sets `busy` (cleared after 500 ms) and `quiet = now + 700 ms` (clicks in that window are ignored).

## Document operations (global, collab-gateable)

| Function | Does |
| --- | --- |
| `pgxAddPageAt(index)` | Gate `_scGate('pgxAddPageAt')`. New page uid `Date.now()_random`, `_buildPageOuter(uid)`, `pgInherit` copies settings from the page **before** the insertion point (clamped), inserts at the index (end: after the last page, or before `.add-page-btn`), `certMintForPage`, `_refreshPageState()`, `DOC.schedule()`. Returns the new `.page` |
| `pgxDuplicatePages(pageEls)` | Deep-clones each connected page's outer wrapper; rewrites every descendant `id` (suffix swap old uid -> new uid, else appends `_uid`), sets `pageOuter<uid>`, strips `data-auth`, `.selected`, `.img-selected`; `S.pageCount++`; inserts the copy **right after its source**; mints certificate state per copy. Returns the new pages |
| `pgxMovePage(from, to)` | Gate. Validates indices (returns false if equal or out of range), moves the outer wrapper before/after the target in the reduced list |
| `pgxDeletePagesExec(pageEls)` | Gate. **Refuses to delete all pages** (toast `At least one page must remain`). `certRevokeForPage`, removes wrappers, clears `S.currentContextPage` if it was deleted, recounts `S.pageCount`; toast `Page deleted` / `N pages deleted` |

(Collab: `pgxAddPageAt` is gated by `canAdd`, `pgxDeletePagesExec` by `canDelete`, `pgxMovePage` is always blocked while collaborating; see [[Source 28|Sugarcane-Editor-Source-28-Collab-Gates-Chat-PeerJS-Handshake-Moderation]].)

## Layout and thumbnails

`geom()`: reads the first page's size into `PGX.pw/ph`. Card width `w` = **148 px**; on `<=600` px viewports, three columns: `max(78, floor((min(innerWidth,820) - 36 - 32 + 8 - 2*10) / 3))`. Sets modal CSS vars `--pgx-w`, `--pgx-th` (thumb height = `w * ph / pw`), `--pgx-s` (scale = `w / pw`).

`fill(card)` (lazy, once per card via `dataset.f`): clones the page, strips `id`s, `data-auth`, `contenteditable`, `script/iframe/video/audio`, copies canvas bitmaps with `drawImage`, marks `.pgx-clone`, `aria-hidden`, `inert`; sizes it to the page's real size (`pgOf(page)` inches x `PG_PX`) and scales the thumb container to the card width.

`observe()`: an `IntersectionObserver` rooted on the grid with `rootMargin:260px 0` fills cards as they approach the viewport (falls back to filling all if unsupported).

`mkCard(page, cur, i)`: `.pgx-card` (class `current` for the page in view), `tabindex=0`, `role=button`, with: thumb (`loading` state), check mark, drag **grip** (`Drag to reorder`), **Duplicate** button, **Add page before** and **Add page after** buttons (`+` on the left/right edge), meta with page number and a **text snippet** (first 40 characters of `.page-content` text, or `Blank` styled `empty`). `renumber()` sets numbers and `aria-label="Page N"`.

`render(keepScroll)`: recomputes geometry, clears selection, rebuilds all cards, toggles `selmode`, hides the confirm bar, `updateActions()`, restores scroll if asked.

`updateActions()`: `#pgxTotal` (`N page(s)`), `#pgxGoto` max, action bar on in select mode, Select/Cancel label, All/None label (None when everything is selected), Delete and Duplicate disabled when nothing is selected, delete count `(n)`, move-left/right (`#pgxMvL`/`#pgxMvR`) enabled only when **exactly one** card is selected and it can move.

## Open, close, navigate

| Function | Does |
| --- | --- |
| `openPageNavigator()` | Exit select mode, `openMdl('pageNavMdl')`, render, clear go-to box, scroll the current card to center |
| `closePageNavigator()` | `endDrag()`, close modal, clear selection |
| `go(card)` | Close, then smooth `scrollIntoView` the page after 60 ms |
| `pgxGoto()` | Go-to-page box: number clamped to `1..total` |
| `pgxToggleSelect()` | Enter/leave select mode (clears selection) |
| `pgxSelectAll()` | Select all, or none if all were selected |
| `activate(card)` | Select mode toggles the card; otherwise `go` |

## Add, duplicate, delete

- `insertAt(index)`: locked; adds, re-renders keeping scroll, scrolls the new card to center, `flash` class for 1.3 s, toast `Page added at position N`.
- `pgxAddEnd()`: insert at the end.
- `dupCards(cards)`: duplicates selected cards in order; leaves select mode; scrolls to and flashes the new cards; toast `Page duplicated` / `N pages duplicated`. `pgxDuplicateSelected()` calls it with the selection.
- `pgxAskDelete()`: nothing selected = nothing; all selected = toast `At least one page must remain`; otherwise shows the confirm bar `Delete page N? This can't be undone.` (up to 8 numbers listed, then an ellipsis). `pgxConfirmDelete(yes)` runs `pgxDeletePagesExec` and re-renders.

## Reordering

Three ways: arrow buttons for the single selected card, drag and drop, keyboard.

- `flip(fn)`: FLIP animation. Records every card's rect, runs the DOM change, animates each card from its old position (190 ms, `cubic-bezier(.2,.8,.2,1)`); skipped under reduced motion.
- `moveDom(i, j)`, `step(card, dir)`: swaps in the data (`pgxMovePage`), animates the DOM, renumbers; on failure re-renders. `pgxStep(dir)` applies to the one selected card.
- **Drag**: started by pressing the **grip** immediately, by moving a **mouse** more than 5 px, or by **long-press 380 ms** on touch (movement over 9 px before that cancels the press). `startDrag()` fills the thumb, creates a floating `.pgx-ghost` clone, captures the pointer, marks `dragging`, disables text selection (`pgx-no-select`), vibrates 10 ms if supported. The ghost follows the pointer (`translate3d ... rotate(2deg) scale(1.05)`).
- `slotAt(px, py)`: picks the card under the pointer from **layout** positions (`offsetLeft/Top`), which ignore in-flight FLIP transforms, so the target never flickers; if the pointer is over the dragged card returns null; otherwise the nearest card within 0.9 card widths.
- `hover()`: moves the dragged card before/after the target with a FLIP animation. `tick()` runs per frame: auto-scrolls the grid when the pointer is within **60 px** of the top/bottom edge (speed up to 16 px/frame) and re-evaluates the hover.
- `endDrag()`: commits with `pgxMovePage(from, to)` (re-renders if refused), records `lastDrag` (clicks within 350 ms are ignored), animates the ghost settling into its slot over 170 ms (400 ms safety removal).
- **Keyboard** on a card: Enter/Space activate; arrows move focus (columns computed from cards sharing the first row's `offsetTop`); **Alt+Left/Right** moves the page.

## Event wiring (`init`)

Pointer handling skips presses on `.pgx-add` and `.pgx-dup` and non-primary mouse buttons. Click handling: add buttons insert before/after, duplicate button duplicates that card, grip click ignored, otherwise `activate`. A touchmove during a drag is `preventDefault`ed. Clicking the dimmed backdrop (mousedown and click both on the modal itself) closes it. Resize recomputes geometry when open.

## Start of next section

Lines 39392-39395 begin the Editor Widgets block (`#ewStyles`, FAB z-index fix: `#pageIndicator`, `#viewingFab`, `#inkTraceFab` get `z-index:9050`; `#viewingPanel`, `#inkTracePanel` 9051), covered next.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
