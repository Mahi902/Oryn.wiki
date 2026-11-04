# Source 32: Margin Barrier (Allow Margin Override / Show Margin Border) and Manage/Import Screen Markup (lines 37657-37959)

Follows [[Source 31|Sugarcane-Editor-Source-31-SCCtl-Guest-Enforcement-Commands]]. A plain `<script>` (37657-37896), then CSS (37897-37945) and two screens' HTML (37946-37959) that [[Source 33|Sugarcane-Editor-Source-33-DocIDs-Manage-Hash-Import-JSON-API]] drives.

## Concept

`.page-content` is exactly the area inside the page margins, so "content exceeds page" follows the bottom margin. With **Allow Margin Override OFF**, any edit that pushes content into a margin is **undone**, and floating elements (images, fields, shapes) snap back inside. Setting `allowMarginOverride` is saved in document settings (`st.allowMarginOverride !== false`, default on).

## State `MG`

`{allowOverride:true, showBorder:false, loading:false, busy:false, lastSel:null, lastToast:0, guideRaf:0, guideTimer:0}`. `busy` suppresses the observer while the barrier itself mutates; `loading` suppresses enforcement during document loads.

## Helpers

| Function | Does |
| --- | --- |
| `mgPcOf(node)` | Closest `#editorArea .page-content` of a node or its parent element |
| `mgOverflow(pc)` | `max(0, scrollHeight - clientHeight, scrollWidth - clientWidth)` |
| `mgNodeLen(n)` | Text length or child count (selection offset clamping) |
| `mgCandidates(pc)` | Direct children plus `img, svg, canvas, video, iframe, table, hr, [data-shape-type], .fw-field`, and anything with inline `position` or `transform` |
| `mgLocalRect(el, pageContentRect, zoom)` | Element rect in page-content coordinates, divided by zoom (zoom = rendered width / `offsetWidth`) |

## `mgClampPc(pc)`: snap inside

For each candidate that is displayed:

1. **Too big** (wider or taller than the box by >0.5 px) and either media or movable: scale width (and height for media or explicit heights) by `min(W/w, H/h)`.
2. **Movable** (`position:absolute` with `offsetParent === pc`, or `relative` with inline left/top): shift by `dx`/`dy` to bring all four sides inside; writes px `left`/`top` (falls back to `offsetLeft`/`offsetTop`), sets `right`/`bottom` to `auto`.
3. **In-flow static** element sticking out horizontally: zero a negative left margin, `max-width:100%`; a `TABLE` still too wide gets `width:100%` and `table-layout:fixed`.

## Undo machinery

`mgRevert(records)` replays `MutationRecord`s **newest first**: `characterData` restores `oldValue`; `attributes` restores or removes; `childList` removes added nodes and reinserts removed nodes before the recorded `nextSibling` (or after `previousSibling`). All wrapped in try/catch.

`mgRestoreSel(fallbackPc)`: ignored if the current selection is outside pages (e.g. an image drag); else restores the last saved selection (`MG.lastSel`, offsets clamped); falls back to a collapsed caret at the end of the page content.

`mgToast()`: `Blocked - that would go past the page margin`, throttled to once per **1500 ms**.

`mgEnforce(touched, mine)`:
- A single `childList` record that both removes and adds on the `.page-content` itself is a **bulk programmatic reload**, not an edit: clamp, take records, reset baselines, stop.
- Otherwise clamp, collect the observer's own records, then if any touched page's overflow is >1 px **and** greater than its baseline (`pc._mgLast`) by more than 0.5, **revert** all records, restore selection, toast. Finally update baselines.

`mgSnapAll(announce)`: for every page, clamp (only when override is off), store the overflow baseline. If announcing and some text already sits in a margin: toast `Some text already sits in a margin. It stays, but nothing more can be added there.`

## Observers

`mgObs` (`MutationObserver` on `#editorArea`: subtree, childList, attributes with old values, characterData with old values): skips changes inside `.margin-guide`; groups records by page; when override is off, not loading, and pages were touched, calls `mgEnforce`; when the border is shown, schedules a guide redraw. `selectionchange` records `{an, ao, fn, fo}` (anchor/focus node and offset) whenever the selection is inside a page and the barrier is not busy.

## Margin border guide

`mgScanPc(pc)` -> `{t,b,l,r}` booleans where content crosses the box: scroll extents, and any visible candidate's rect beyond the edges (tolerance 1 px).

`mgUpdateGuides()`: when the border is off, removes all `.margin-guide`. Otherwise for each `.page` creates (once) `<div class="margin-guide" contenteditable="false" data-html2canvas-ignore>` with four children `.mg-t .mg-b .mg-l .mg-r`, sized from `.page-content`'s `offsetTop/Left/Width/Height` (bands = the margins). A band gets class `over` when content crosses that side. `mgScheduleGuides()` coalesces with `requestAnimationFrame`.

## Toggles and hooks

| Function | Does |
| --- | --- |
| `mgSetOverride(on, silent)` | Sets `allowOverride`, syncs `#allowMarginOverride`, `mgSnapAll` (announces when turned off and not silent), redraws guides, `scheduleAutoSave()` unless silent |
| `mgSetBorder(on)` | Sets `showBorder`; when on, redraws every **500 ms** (`guideTimer`); redraws now |
| `window.mgAfterMargins()` | Called by the margin code after margins change: `mgSnapAll()` (unless loading) and redraw |

On load: observer attached, `_mgReady = true`, `mgSnapAll()`.

## CSS and markup for Manage / Import screens

Classes: `.mng-screen` (fixed full-screen, `z-index:20500`, hidden until `.visible`), `.mng-card` (440 px card, rounded 20 px), `.mng-icon` (`.ok` green, `.err` red; `.mng-spin` rotates), `.mng-title`, `.mng-sub`, `.mng-bar` + `.mng-fill` (`.ind` = indeterminate sliding bar), `.mng-rows`/`.mng-row` (key-value table), `.mng-actions`, `.mng-btn` (`.primary`), `.mng-linkbox`, `.mng-drop` (dashed drop zone, `.over`), `.mng-or`, `.mng-list`, `.mng-item` (`.good`, `.bad`), `.mng-chip` (monospace Document ID chip). Dark variants for each. 

`body.manage-mode` hides modals, `#toastStack`, `#tipBox`, `#ccOverlay`, `#recentsScreen`, and moves `#editorContainer` **off-screen** (`left:-99999px`, invisible, no pointer events) so export code can run on a real DOM. Print hides `.mng-screen`.

HTML: `#manageScreen` > `#mngCard` (filled by JS), and `#importScreen`: title `Import documents`, sub `Add .scd files straight to Recents. No need to open a document first.`, drop zone `#impDrop` (`Drop .scd files here`), hidden `#impFile` (`accept=".scd"`, multiple), text `or paste a raw link`, link input `#impLink` with `#impLinkBtn`, result list `#impList`, and `#impRecentsBtn` (Open Recents).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
