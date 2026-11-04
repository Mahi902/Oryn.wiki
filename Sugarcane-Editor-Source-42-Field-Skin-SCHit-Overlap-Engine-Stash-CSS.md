# Source 42: Form-Field Skin, `SCHit` Overlap Engine, Storage-Tray CSS and Dark-Skin Patch (lines 41777-42090)

Follows [[Source 41|Sugarcane-Editor-Source-41-Unified-Modal-Shell-SCF-Skeleton-SCModal]]. The user-facing summary of overlap and the tray is in [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]]; this page is the code-level detail.

| Lines | Id | Role |
| --- | --- | --- |
| 41777-41833 | `scf-field-style` | Form Field modal skin (`.fp-*`) |
| 41834-41847 | `sc-hit-style` | Insert-menu "Allow overlapping" row, collision outline |
| 41848-41942 | `sc-hit-script` | `SCHit` engine |
| 41943-42090 | `sc-stash-style` | Tray, chips, ghost, radial menu CSS; dark-skin patch; Editor Widgets list fixes |

## scf-field-style (`.fp-box`, Field Properties modal)

| Class | Rule |
| --- | --- |
| `.fp-box .scf-sec` | Section is a flex column, gap 10; heading margin 0 |
| `.fp-two` | 2-column grid, gap 10 |
| `.fp-f` | One labelled field. `label`: 11 px / 700 uppercase muted, with a `small` hint in normal case. `textarea.scf-input` min-height 84, vertical resize |
| `.fp-hidden` | `display:none` (options hidden per field type) |
| `.fp-unit` | Input with trailing unit `em` (absolute right 13, input padding-right 34) |
| `.fp-togs` / `.fp-tog` | Toggle chips: real `input` is invisible; the `span` is a pill, `:hover` soft accent, `input:checked+span` accent border + soft fill, `:focus-visible` 3 px ring |
| `.fp-switch` | Row with `.fp-sw-t` (bold 13 px title + 11.5 px muted subtitle) and `.fp-knob` 38x22 switch (knob 16 px, translates 16 px, checked = `--scf-a`) |
| `.fp-styles` / `.fp-style-card` | 3-column appearance cards (`.on` accent). `.fp-demo` 72% wide, 22 px tall sample: `.box` (1.5 px border, radius 5), `.underline` (2 px bottom border), `.none` (dashed, 35% opacity) |
| `.fp-colors` / `.fp-color` | 2-column tiles with a `.cc-swatch-btn` |
| Preview | `.scf-ed-frame.fp` is block, padding 0; `.fp-paper` white page (`#fff`, `#333`, `Segoe UI`/Arial, min-height 230, padding `26 18`); `#fpPreview` centered, **all children `pointer-events:none; user-select:none`**. Portrait: paper min-height 84, no frame chrome |

## sc-hit-style

- `.sc-ov-row`: the Insert-menu switch row. Flex, padding `6 8`, radius 12, 11 px / 600, chip bg; layout-locked with `contain:inline-size layout paint`, `overflow:hidden`, `grid-column:auto!important` so a long label cannot widen the Insert menu. Its label `.sc-ov-t` is a fixed 16 px high clipped box with a right-edge fade mask; the inner `span` runs `scOvMq` (9 s linear infinite, pauses on hover; 0-12% hold, then translate -50%): a **marquee** (the text is duplicated with `&emsp;&emsp;` so the loop is seamless).
- `.sc-ov-sw`: 30x18 pill switch (knob 14 px, +12 px when checked, accent bg). The real checkbox is hidden.
- `.sc-hit-bad`: red 2 px outline + 4 px red halo (`rgba(211,47,47,.25)`), `!important`, offset 1 px. Applied live while a drag would collide.

## sc-hit-script: `SCHit`

IIFE. Header: when overlap is OFF, objects and text cannot overlap; a colliding move/resize is blocked live and snapped back on release.

**State**: `KEY = 'sc_allow_overlap_v2'` (new key so any earlier saved "off" resets to default ON), `allow` (global default for **new** items; true unless the stored value is `'0'`).

**`OBJ` selector** (what counts as an object): `.tbx, img, table, .latex-block, .sc-banner, .sc-banner-shield, .fw-field, .sc-shape, svg.sc-shape, [data-sc-overlap]`.

**Primitives**: `allowOf(el)` = not `data-sc-overlap="0"`; `R` = `getBoundingClientRect`; `hit(a,b)` = rectangle intersection with a **1 px tolerance** on every side (touching edges don't collide); `pageOf(el)` = closest `.page-content`. Collision is page-local (never across pages).

### `collides(m)`

1. False if `m` is detached, has no page, or has zero size.
2. Fast exit: if `m` allows overlap **and** the page has no `[data-sc-overlap="0"]` elements -> false.
3. Candidates: all `OBJ` elements on the page if `m` itself forbids overlap, otherwise only the elements that forbid it.
4. Skips: `m` itself, ancestors/descendants of `m`, pairs where both allow overlap, and children nested inside a different `.tbx` (only the text box as a whole counts).
5. If `m` allows overlap, stop here. Otherwise also test **page text**: a `TreeWalker` over text nodes (non-empty, excluding anything inside `.tbx, .latex-block, .latex-inline, .fw-field, .sc-banner, table`) and each node's client rects against `m`.

### `place(b)`: free-spot finder for new boxes

If `b` does not collide, done. Otherwise: (1) slide down from the current top in **16 px** steps to the page bottom (`pc.offsetHeight - b.offsetHeight`); (2) grid search `left` from 20 in **40 px** steps (while `< page width - box width`), `top` from 20 in **24 px** steps; (3) failing all, restore the original `left/top` and toast `No free space on this page for it` (error). Used by Text Box insert (Source 40).

### Live blocking during drag/resize

- `abs()` = all `.page-content` text boxes, images and `[data-sc-overlap]` elements that are `.tbx` or have `style.position === 'absolute'` (inline images are excluded).
- `down` (capture, mouse + touch): only reacts when the press starts inside `#tbxOv`, `.image-resize-handle`, `.tbx`, `img` or `#imgResizeOverlay`. Snapshots each element's `style.cssText` (`snaps`), then runs an rAF loop toggling `.sc-hit-bad` on whichever now collides.
- `up` (capture): stops the loop; after **30 ms** removes `.sc-hit-bad`, and any element still colliding gets its **`cssText` restored** (snap-back). If any were restored: error toast `Overlapping is off — move or resize blocked`.

### `markNext(on)`: tagging newly inserted elements

Called by `SCModal` when the primary is clicked with no edit target. Installs a `MutationObserver` on `#editorArea` (childList + subtree) collecting added elements that sit in a `.page-content` and are not `.sc-hit-bad`; after **150 ms** disconnects, keeps only top-most added nodes (drops any contained in another added node), and sets `data-sc-overlap="0"` when the modal's Overlap button was off, or deletes the attribute when on.

### Default switch

`sync()` sets every `.sc-ov-def` checkbox to `allow`. `set(v)` stores `1`/`0` and toasts `New items: overlapping allowed` / `New items: overlapping off`. A document `change` listener on `.sc-ov-def` calls `set`.

The row (`label.sc-ov-row`, title `Allow overlapping (default for new items)`, icon `layers`) is built and inserted into the Insert dropdown **before `.ew-sec-lbl`** (else before `.ew-sec-box`); its `mousedown` stops propagation so the dropdown stays open.

### Enter / Insert guard

`SCTextBox.insert` is wrapped: ignored if `window.__scKeyAt` (set by text box Enter handling, Source 40) is under **700 ms** old, so Enter or Insert inside a text box never spawns a new box. A window `keydown` for the `Insert` key inside a `.tbx` is cancelled (`stopImmediatePropagation`) and stamps `__scKeyAt`.

### API

`window.SCHit = { collides, place, sync, set, markNext, get defaultAllow }`.

## sc-stash-style

Tray behavior is Source 43; this block is its CSS plus a patch for several unrelated modules.

**Tray** (`.sc-stash`, shown with `.show`, min-height 44):
- `.toolbar.sc-tb-hide` hides the toolbar while the tray replaces it.
- Parts: `.sc-st-title` (icon + `Stored`), `.sc-st-n` / `.sc-st-badge` count pill (accent gradient, 16 px), `.sc-st-drop` dashed drop target (hidden unless `.drag`; `.hot` = soft fill + solid border), `.sc-st-items` horizontal scroller (gap 8, `touch-action:pan-x`, `overscroll-behavior-x:contain`), `.sc-st-exp` expand button with badge, `.sc-st-col`, `.sc-st-clr` (Delete: red outline, hover/holding red tint).
- While `.drag`: title, items, collapse and clear are hidden so only the drop zone shows.
- `.sc-chip`: draggable stored item (grab cursor, max-width 200, `touch-action:pan-x` so vertical drags pull it out), 28 px thumbnail for images, accent icon otherwise; `.sc-chip-x` remove button (55% opacity, 100% on hover).
- **Hold-to-delete visual**: `.sc-clr-fill` is a red layer growing `width 0 -> 100%` behind `.sc-clr-content` while `.holding`.
- `#scStashGhost`: fixed (z `99999`, no pointer events) drag ghost chip, accent bg, white 16 px icon.

**Dark-skin patch** (comment: "Missing dark-skin rules for SCEditor"), grouped:
- Borders `#2a2a2a` / `#3a3a3c` for `.fc-*`, `.snippet-panel-*`, `.icon-lib-rail`, latex/shape swatches, `.cpp-color-inp`, `.ctab-swatch`, `.scale-chip`, `.cmarg-*`, `.crop-zone`, `.tbl-spin-btn`, `.fw-mini-btn`, `.bnr-mtsize`. Spinners (`.spinner`, `.aed-spin`) use the accent top border. Separators/dots (`.hf-sep`, `.aed-step-dot`, `.aed-step-line`) `#333`.
- Hover/tint backgrounds: accent-dark tint (`38.1%` / `37%` / `21.2%` lightness) for upload buttons, `.dt-item`, latex blocks, spin buttons, `.hf-color-wrap`, `.forms-dd-back`; red-dark tint for `.snippet-row-x`, `.cmarg-remove-btn`, `.rec-grid-overlay-btn.del`, `.aed-error`; `#2a2a2a` chips for `.snippet-chip-num`, `.tip-bar`, `.tip-next`; `.ruler-corner`, `.itg-page-label` (`#1e1e1e`), `.fw-dsig-badge` (`.signed` = green `#123a1a` / `#81c995`), `#textPopup .cpp-size-row` `#252525`, `.olcust-preview-box` `#111`.
- Text `#aaa` for latex labels, slides thumbnail number/info, header/footer areas, `#wordCount`, `#pageCount`, `#uscdStatus`, `#importStatus`; `.tbl-spin-val` bright; error text red-light (`#latexPreviewError`, `.cmarg-remove-btn`, `.bnr-charcount.warn`).
- **Why a separate tray/overlap dark block**: `--ui-accent` is a **gradient**, which is invalid for `color` / `border-color`. The patch gives the tray (`.sc-st-drop`, `.sc-chip`, `.sc-st-exp`, `.sc-ov-row` icons/switch) and `.sc-hit-bad` **solid** HSL colors for both skins (light: same hue as `--scf-a`; dark: `67.8%` / `77.1%` lightness), plus `.sc-ov-row` dark bg `#2a2a2e`, switch off `#4a4a52`, knob `#e6e6ea`.

**Editor Widgets list (`#ewDdList`) fixes**: the back row `.forms-dd-back` is `position:sticky; top:0; z-index:4; height:38px` with opaque shell bg; the Basic/Icon switch `.ew-seg` sticks at `top:38px` (`z-index:3`) with box-shadow rings so nothing bleeds through while the list scrolls. **Small screens** (`max-width:768px`) inside `#insertDropdown.bottom-sheet`: the list drops its 300 px cap (`width:100%`), scrolls (`max-height: min(68vh, 100dvh - 130px)`, `overscroll-behavior:contain`, `touch-action:pan-y`), uses `repeat(auto-fill, minmax(104px,1fr))`, smaller hint (11.5 px), tighter `.insert-box` padding, wrapping centered labels; when the sheet is docked to the top (`.sheet-top`) max-height = `100dvh - var(--sheet-top-offset) - 110px`.

**Radial storage menu**: `#scRad` full-screen overlay (z `99980`, 16% black + 1.5 px blur, no text selection). `.sc-rad-x` 44 px round close button (hover red border). `.sc-rad-it` 46 px rounded items (`.sm` 38 px) with image thumbnail or accent icon, `b` count badge bottom-right; hover scales 1.2 with accent border (not for `.stack`); `.pop` plays `scRadPop .16s` (scale .3 -> 1); `.stack` items are inert (`.dim` 30%); `.sc-rad-lbl` centered pill label (max 300). `.wcm-item .sc-wcm-n` count pill reuses the accent badge. Dark: icons/badges re-tinted, overlay 35% black.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
