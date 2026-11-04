# Source 40: scMotion, unifyCss, Text Box (`tbxJs`) Runtime (lines 40726-41264)

Follows [[Source 39|Sugarcane-Editor-Source-39-SCAdmin-SCTheme-Accent-Rainbow]]. Dialog controls of the Text Box are already tabulated in [[Text Box, Photo Editor, Forms|Sugarcane-Editor-Text-Box-Photo-Editor-and-Forms]]; this page documents the code underneath.

## Style blocks in this range

| Lines | Id | Role |
| --- | --- | --- |
| 40726-40843 | `scMotion` | Accent plumbing for late-added UI, widget dock CSS, all animations |
| 40844-40867 | `unifyCss` | One look for popups, edit dialogs, panels |
| 40868-40878 | `tbxMdlCss` | Split-modal borders, selection and lock language |
| 40879-40907 | `tbxCss` | Text box element, overlay, handles |
| 40908-41264 | `tbxJs` (script) | Text box runtime |

## scMotion: theme variables

Root defaults: `--sc-rb:0` (rainbow on/off), `--sc-h:210` (hue), `--sc-s:1` (saturation multiplier), `--sc-l:0%` (lightness shift), `--sc-on-a:#fff` (text on accent), `--sc-th/--sc-ts/--sc-tld/--sc-tll` (tint hue / saturation / dark shift / light shift for neutral text). Everything below derives colors as `hsl(calc(var(--sc-h) + offset) calc(S% * var(--sc-s)) calc(L% + var(--sc-l) * k))`, so one hue variable recolors the whole UI. Offsets (`+0.2`, `-3.1` ...) preserve the original palette's hue drift.

- **Layout picker** (`#vwLayoutRow .vw-mode-btn`, v152): neutral tinted text `53.3%` lightness, active = bold. On `(hover:none)` inactive buttons flex-grow to fill the row, 2 px border, no transform.
- **Palette tokens** (v155): `--sc-pn` (page-number color) is 46% light / 68% dark. Under `data-sc-accent="rainbow"`: `--ui-muted` and toolbar icon colors (`.tbtn:not(.active) .material-symbols-outlined`, `.dwi`) follow the hue (38% light / 72% dark).
- With any `data-sc-accent`: `.page-indicator` gets accent border + link color; `.page-scale-ruler` is recolored with `filter:hue-rotate((h-210)deg) saturate(s)`; `.ew`, `.ew-chip`, `.ew-bar`, `.ew-collage-pop` borders use `--ui-edge-hover`; grips/icons/gears use `--ui-link`; `.sc-del` stays red (`--sc-hk`, `--sc-rb`, `--sc-rs`, `--sc-rl` keep red from rotating); native `accent-color` = `--ui-link`; collapse buttons, `.aw-header-label`, `.sb-title`, `.vw-sub-title` use link color; dropdown scrollbar thumb uses edge-hover.
- **Toggle row `.stp-tog`**: full-width pill button with a 34x20 switch (`b`), `.on` = link-colored border ring and knob translated 14 px. **`.stp-pal`**: 3-column palette grid; chip `i` is a 10 px color bar.
- **Bloom** (`.sc-bl`): class set on elements near the cursor; re-declares hue-dependent tokens (`--ui-shell-2`, `--ui-card`, `--ui-card-g`, `--ui-line`, `--ui-divider`, dark: `--aw-assist-bg/-color`, `--ui-muted`, `--ui-accent`, `--ui-accent-shadow`) so the rainbow glow only shows locally. See Source 39 for the toggle.
- Skins: dark `.icon-btn` = link color; `coconut` (light) `.icon-btn` = text color; `.sc-btn.sc-leave` = accent gradient, `.vp-btn.sc-leave` = link-colored outline.

## scMotion: toolbar dock CSS (Editor Widgets)

Companion to Source 38 (dock logic).

| Selector | Rule |
| --- | --- |
| `.ew-dock` | Hidden flex strip inside the toolbar, 6 px gap, left divider; `.has` shows it |
| `.ew.ew-docked` | `position:relative!important`, no offsets/transform, `max-height:38px`, later stripped of pill/border/grip so it looks like toolbar buttons; `touch-action:pan-x` |
| `.ew-docked .ew-b / .ew-pill` | padding 6x7, radius 8, hover = card bg + small shadow; icons 19 px, pill text 12.5 px |
| `.ew-note` docked | 30 px tall, 150 px wide |
| `.toolbar.ew-dock-hot` | 2 px dashed link outline = drop target while dragging |
| `.ew-dock-mark` | Fixed 3 px insertion caret (z 9100) |
| `.ew-tbarrow` `.l/.r` | 26 px fixed scroll arrows (z 60) with fading gradient |
| `.ew-docked .ew-grid` | Count panel forced to one line |
| `.ew-dock>.ew-docked:not(:first-child)::before` | 1x18 divider between docked widgets |
| `.snippet-panel-close, .cls-close` | Unified 30 px round chip close buttons |

## scMotion: animations

Keyframes: `scPopIn` (fade + 8 px up + scale .94), `scDrop` (fade + -6 px), `scFade`, `scSlideIn` (14 px up, .96).

| Target | Animation |
| --- | --- |
| `#vwDropdown.open #vwLayoutRow .vw-mode-btn` | `scPopIn .42s`, delays 0/.05/.10/.15 s (children 2-4) |
| `.modal.open` / `.mbox` | `scFade .18s` / `scPopIn .28s` with overshoot curve `cubic-bezier(.34,1.2,.64,1)` |
| `.aw-dropdown.open`, `#vwDropdown.open` | `scDrop .24s`; each `.aw-row` `scDrop .3s` staggered .03 s for rows 2-5 |
| `.ctx-popup`, `#tableCtxMenu`, `#tbxPanel`, `#textPopup`, `#grammarSugBox`, `#inkTracePanel.open` | `scPopIn .18s` |
| `.toast` | `scSlideIn .3s` |
| `#scThemePanel.vis .stp-sw` | `scPopIn .4s`, delays .04 s steps for swatches 2-6 |

Transitions via zero-specificity `:where()` on all button classes (`tbtn, action-btn, icon-btn, mbtn, cpp-*, fc-*, exp-*, fmt-opt, pn-*, vp-btn, vw-mode-btn, vw-mock-card, pgx-chip, snippet-panel-btn, lz-btn, sld-chip`): background/border/color/shadow/transform/filter/opacity. `:active` = `scale(.95)`; hover on `tbtn, action-btn, mbtn, cpp-primary-btn, exp-do-btn` = `translateY(-1px)`; icon inside gets `scale(1.14)` on hover; list rows (`aw-row, fc-font-item, ctx-item`) slide `translateX(2px)`; `.page-outer` animates box-shadow; `.toggle-slider` knob uses spring curve.

**Small screens** (`max-width:600px`): modal pop-in disabled (so the bottom-sheet slide wins); `#scThemePanel` aligns to bottom, box 100% wide, top-rounded 20 px, slides with `translateY(100%)` -> 0 over .34 s. **`prefers-reduced-motion: reduce`**: all animation/transition durations forced to `.01ms`, delays 0.

## unifyCss (40844)

Applies to `body.dark` and `body:not(.dark)` pairs so it wins over both skins.

- `.ctx-popup`, `#tableCtxMenu`, `#tbxPanel`: shell gradient, 1 px line border, 16 px radius, `--ui-shadow-lg`, 8 px padding. Collapsed popup radius 22.
- Text: `.cpp-btn`, `.ctx-item` = `--ui-text`; `.danger` = red HSL (stays red under rainbow); labels (`.sm-label`, `.cpp-section-label`) 10.5 px / 700 / `.6px` uppercase muted; row labels 12 px / 600 muted.
- `.sm-chip`: 6x12 padding, 9 px radius; hover = raise bg + link color; `.active` = `--ui-accent` + `--sc-on-a` text + accent shadow.
- Inputs (`.sm-number, .finput`, `.mbox` select / text / number / url / email / textarea): card bg, divider border, 9 px radius. Focus: border `hsl(h-0.2, 78.7%*s, 46.1%+l)` + 3 px ring at 20% alpha. `.sm-color` / `input[type=color]`: 2 px padding. `.sm-val`: link color, tabular numbers. Range accent-color = same hue. `.sm-upload-btn`: accent-outlined. `.sm-section`: card gradient, 12 px radius, 10x12 padding.
- `#tbxPanel` has `padding:0; overflow:auto`.

## tbxMdlCss (40868)

- Split-modal header/footer/left borders use `--ui-line`; `.split-right` = card bg; `#tbxMdl .sm-section` 12 px bottom margin.
- **Unified selection language** for image / text box / banner / form field: `.page-content img.selected` loses its outline; `.fw-field.selected` and `.sc-banner.selected` get a 2 px outline in the accent hue.
- **Lock**: `.fw-field.fw-locked` = `cursor:not-allowed` and a `::after` padlock badge (16 px icon, 4 px padding, 6 px radius, inline SVG data URI) at top 6 / right 6. `.tbx[data-locked="1"]` = default cursor.

## tbxCss (40879): element and overlay

| Selector | Rule |
| --- | --- |
| `.tbx` | `position:absolute`, border-box, `min-height:36px`, padding 8, 1 px `#bdbdbd` border, `overflow-wrap:anywhere`, line-height 1.4, 16 px, transparent bg, `transform-origin:center` |
| `.tbx:empty::before` | Placeholder from `data-ph` in tinted gray (`62%`), no pointer events |
| `#tbxOv` | Fixed overlay (z 40, `pointer-events:none`), 2 px accent border, `transform-origin:center`; children re-enable pointer events |
| `#tbxOv .h` | 10 px square resize handles, white 2 px border, `margin:-7px 0 0 -7px`, `touch-action:none` |
| `#tbxOv .rot` | 20 px round, `top:-40px`, grab cursor |
| `#tbxOv .mv` | 20 px round, `bottom:-40px`, move cursor |
| `#tbxOv .lk` | Lock badge top-right, shown only when locked |
| `#tbxPanel` | Legacy side panel (fixed right 18 / top 76, 300 px, z 9500, `.open` shows). On `max-width:768px` becomes a full-width bottom sheet (62vh max, 18 px top radius) |

## tbxJs: runtime

IIFE. State: `sel` (selected box), `ov` (overlay), `panel` (`#tbxMdl`), `pop` (`#tbxPopup`), `raf`, `snap` (cancel snapshot), `pendingOut` (deferred caret target).

**Helpers**: `$` (querySelector), `hexA(hex, alpha)` -> `rgba()` (expands `#abc`), `toast`, `isLocked(b)` = `dataset.locked==='1'`, `rotOf(b)` = `dataset.rot`, `scaleOf(b)` = parent's rendered width / `offsetWidth` (page zoom factor; every pointer delta is divided by it), `pt(e)` unifies mouse/touch.

### Element data model

A text box is `div.tbx[contenteditable][data-tbx="1"]` inside a `.page-content`. State lives in `data-*` and inline style:

| Attribute | Meaning |
| --- | --- |
| `data-bg-t` `bg1` `bg2` `bg-a` `bg-ang` | Background type (`none/solid/grad`), two colors, alpha %, angle |
| `data-bs` `bc` `bw` | Border style, color, width |
| `data-sh` | Shadow size |
| `data-tc` | Text color |
| `data-rot` | Rotation degrees (also `style.transform: rotate()`) |
| `data-locked="1"` | Locked |
| `data-ph` | Placeholder (`Type here…`) |
| `data-sc-overlap` | Set to `0` on insert when `SCHit.defaultAllow` is false (`SCHit`, Source 42) |

Radius, padding, opacity, font size, text-align, width/height, z-index, left/top live in inline style.

### Overlay (`buildOverlay`, `place`, `loop`)

- 8 handles `nw n ne e se s sw w`, positioned by `%` of the overlay, cursors `ns/ew/nwse/nesw-resize`; mouse + touch (`passive:false`). Plus **rotate** (`Rotate (Shift = snap 15°)`) and **move** (`Drag to move`) knobs and a lock icon.
- `place()` runs every animation frame while a box is selected (`loop`). It computes center from `getBoundingClientRect`, size from `offsetWidth/Height * z`, and sets overlay left/top/width/height plus `rotate()`. The overlay **hides** when: the box is disconnected (also clears selection), the legacy panel is open, any `.modal.open` other than `#tbxMdl` is open, or the box center is outside `#editorAreaWrapper`'s rect (scrolled out). Locked: handles hidden, lock icon shown.
- `select(b)`: no-op if already selected; builds overlay once; starts loop; calls `depickImg()` (deselect any image); refreshes the panel if open. `hide()`: clears `sel`, hides overlay, closes popup and panel.

### Drag (`startDrag`, `bindMove`)

Skips if locked. Calls `SCStash.begin(b, e)` (Source 43). Stores pointer offset from box center. On move, finds the page under the pointer with `scPageContentAt(x,y)` (fallback `elementFromPoint().closest('.page-content')`) and **re-parents the box to that page** if different, so a box can be dragged across pages; then `left/top = (pointer - offset - pageRect)/z - size/2`. `bindMove(mv)` attaches mousemove/touchmove and removes them on mouseup/touchend, then calls `checkContent()`.

### Rotate (`startRotate`, `setRot`)

Angle = `atan2(pointer - center) * 180/PI + 90`; Shift rounds to 15; rounded to 0.1, normalized to -180..180. `setRot` writes `data-rot` and `transform`.

### Resize (`startResize`)

Rotation-aware. Converts the pointer delta into the box's local axes (`lx = dx*cos + dy*sin`, `ly = -dx*sin + dy*cos`), applies per-handle signs (`sx`, `sy`), clamps **width >= 40**, **height >= 24**, then recomputes the center shift rotated back to page space so the opposite edge stays fixed. Setting height also sets `overflow:hidden`; edge-only width handles leave height auto.

### Right-click popup (`showPop`)

Lazily builds `#tbxPopup` (`.ctx-popup`) with three tiles: **Lock/Unlock** (`#tbxLockBtn`, icon `lock` / `lock_open`), **Edit** (`#tbxEditBtn`, icon `tune`), **Delete** (`#tbxDelBtn`, red). Delete is faded to 40% and non-clickable when locked. Positioned by `positionPopup(pop,x,y)` (fallback fixed x/y). `toggleLock` toasts `Text box locked` / `unlocked`; `del` refuses with `Text box is locked — unlock first` (error toast), else removes the node, `hide()`, `checkContent()`.

### Edit dialog internals (`buildPanel`, `fillPanel`, `apply`)

- Template helpers: `row(label, inner)`, `rng(id,min,max)` (range + value span `tv_<id>`), `chips(id, [[value,label]...])`, `sw(id,title)` (color swatch button calling `openColorChooser('tp_<id>')` + hidden `input[type=color]`), `sec(title, inner)`. All field ids are `tp_<name>`.
- Value suffixes `UN = {bgA:'%', bgAng:'°', bw:'px', rad:'px', pad:'px', sh:'px', op:'%', rot:'°', fs:'px'}` drive the live value labels (`vals()`).
- Modal is `#tbxMdl.modal > .mbox.split-wide` with header (`Edit Text Box`), tabs (`splitTab('tbxMdl','edit'|'preview')`), two-pane body (controls left, **Live Preview** right), footer **Done**. `SCModal.normalize(panel, {name:'Text Box', icon:'text_fields', primary:'#tp_done', alwaysEdit:true, target, isLocked, toggleLock, del, close:cancelBox, closeAfter:closeBox})` wires the shared header (lock/delete/close).
- Any `input` on `tp_*` updates the swatch fill and calls `apply()`; chip clicks set `active` within their group and call `apply()`. **Bring to front** sets `zIndex = max(900, all .tbx z) + 1`; **Send to back** sets `1`.
- `fillPanel()` reads `dataset` defaults: bg type `none`, colors `#ffffff` / `#bbdefb`, alpha 100, angle 135, border `solid` `#bdbdbd` width 1, radius 0 (from style), padding 8, shadow 0, opacity from style, text `#000000`, size 16, align left; rotation, size from the element. Then `_scRefresh()` and `preview()`.
- `apply()` writes back: background `transparent` / `hexA(bg1, a)` / `linear-gradient(angle, hexA(bg1,a), hexA(bg2,a))`; border `max(1,bw)px style color` or `none`; `box-shadow: 0 <sh/3>px <sh>px rgba(0,0,0,.3)` or `none`; opacity; color; font size; align; rotation; width (if >= 40); height (if >= 24 and changed -> adds `overflow:hidden`). Ends with `vals()`, `preview()`, `checkContent()`.
- `preview()` clones the box's `cssText` into a relative div (width capped at 300, `ids` stripped from inner HTML, fallback `Sample text` at 50% opacity).
- **Cancel semantics**: `openPanel()` snapshots `{css: style.cssText, ds: dataset}`; `cancelBox()` restores both (preserving the current locked flag) then closes; **Done** only closes. Opening with no selection toasts `Select a text box first`.
- `openBox/closeBox` use the standard modal state classes: add `open` + `modal-visible` on next double rAF; closing adds `modal-closing`, removes after **280 ms**.

### Insert (`insert`)

Target page = `getCurrentPageEl()` content (fallback first `#editorArea .page-content`; else `No page found`). New box: class `tbx`, `contenteditable`, `data-ph="Type here…"`, `left:60px; top:60px; width:220px; z-index:900`. Top is placed ~90 px below the viewport top of the editor area (clamped `40` .. `page height - 120`). Then `SCHit.place(b)`, `select`, `focus`, `checkContent()`.

### Event layer

| Hook | Behavior |
| --- | --- |
| `mousedown` (capture) | Ignores `#tbxOv`, `#tbxMdl`, `#tbxPopup`. Closes popup. On a `.tbx`: select; if unlocked and the press is within **8 px of the box edge** (`nearEdge`, rotation-aware) or **Alt** is held -> `startDrag`. Elsewhere while a box is active: clear selection, hide overlay/panel, queue `pendingOut` and call `placeCaret` on `setTimeout 0` |
| `click` (capture) | If `pendingOut` exists and target is not in a box, `placeCaret` then clear |
| `contextmenu` | On `.tbx`: prevent default, select, show popup at cursor |
| `dblclick` | Double-click near an edge opens the edit dialog |
| `focusin` | Selects the box; first time per box binds a keydown that handles Enter (`insertLineBreak`, deletes any selection first, adds a trailing `<br>` at end so the caret shows) and stops propagation of Backspace/Delete/Tab so editor shortcuts don't fire |
| `keydown` Enter (window, capture) | `boxEnter`: inside a box, Enter inserts `<br>` (plus a second `<br>` if none follows) instead of a paragraph; sets `window.__scKeyAt = Date.now()` for other modules |
| `beforeinput` | `insertParagraph` / `insertLineBreak` inside a box are routed to the same `boxEnter` |
| `resize` | Re-places overlay |

**Caret return (`placeCaret`)**: after leaving a box, puts the caret back in the page text. Skips if the click was on input/textarea/select/button/popup/modal, or the selection already sits in plain page text (`inPlainPage`). Finds the `.page-content` from the click target, else from `elementFromPoint`, else the last page. Blurs a focused box, focuses the page. If the page has no plain content, inserts/uses a leading `<br>` and puts the caret before it; otherwise uses `caretRangeFromPoint` and falls back to end of content.

### Public API

`window.SCTextBox = { insert, edit: openPanel, select }`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
