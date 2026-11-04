# Source 41: Unified Modal Shell (`sc-um`), SCF Guided Skeleton CSS, `SCModal` (lines 41266-41776)

Follows [[Source 40|Sugarcane-Editor-Source-40-Motion-Unified-CSS-TextBox-Runtime]]. This range defines the **one shared dialog skeleton** that every insert/edit modal is rebuilt into at boot: shell CSS (`sc-um-style`), the guided-flow skeleton (`scf-*`) with per-modal skins (table, link, LaTeX, icon/shape, banner), and the `SCModal.normalize` script that rewrites each modal's header and footer.

| Lines | Id | Role |
| --- | --- | --- |
| 41266-41289 | `sc-um-style` | Shell: header / body / footer layout |
| 41290-41390 | `scf-style` | SCF skeleton: stages, segmented switch, dropzone, grids, cards, edit layout |
| 41391-41405 | `scf-table-style` | Table modal skin |
| 41406-41417 | `scf-link-style` | Link modal skin |
| 41418-41473 | `scf-latex-style` | LaTeX modal skin |
| 41474-41567 | `scf-iconshape-style` | Icon + Shape modal skin |
| 41568-41622 | `scf-banner-style` | Banner modal skin |
| 41623-41631 | `scf-banner-flow-style` | Banner guided-flow rules |
| 41639-41776 | `sc-um-script` | `SCModal`, per-modal config table |

## sc-um-style: shell

| Selector | Rule |
| --- | --- |
| `.sc-um` | The `.mbox`: no padding, flex column, `overflow:hidden`, `max-height:92vh` |
| `.sc-um>.sc-hdr` | Flex row, padding `18 24 14`, bottom divider, `--ui-shell-2` bg, fixed height |
| `.sc-hdr .mtitle` | 19 px / 600, icon 22 px in accent color |
| `.sc-um>.sc-body` | `flex:1; min-height:0; overflow-y:auto; padding:16 24`. `.latex-body` / `.shape-body` children get no padding |
| `.sc-um>.sc-ftr` | Wrapping flex, gap 9, padding `14 20`, top divider, left-justified |
| `.sc-ftr .sc-sp` | `flex:1` spacer: pushes Cancel + primary to the right |
| `.sc-ftr .mbtn` | Inline-flex, padding `9 20`, icon 17 px; `:disabled` = 40% opacity, no pointer events |
| `.sc-ftr .sc-ov.on` | Overlap button lit with accent gradient; off state 85% opacity |
| `max-width:520px` | Smaller paddings; Lock, Delete and Overlap buttons become **icon-only** (`font-size:0`, padding `9 12`) |

## scf-style: SCF skeleton ("guided modal")

`.mbox.scf-box` defines local tokens `--scf-a` (accent, hue-driven, brighter in dark: `67.8%` lightness), `--scf-a-soft` (13-16% alpha) and `--scf-a-line` (50% alpha), width `min(96vw, 880px)`. `data-stage="edit"` gives `min-height: min(88vh, 620px)`. A modal is a flow of `.scf-stage` elements; only `.on` shows (`scfIn` .26 s fade + 8 px rise). Stage logic itself is `SCFlow` (see Source 6, 19, 23).

| Component | Classes and behavior |
| --- | --- |
| Segmented source switch | `.scf-seg` pill container (radius 15) with `.scf-seg-btn` (flex, 18 px icon); `.on` = raised bg + accent text. Panes `.scf-pane.on` |
| Dropzone | `.scf-drop`: dashed 2 px accent-line border, 18 px radius, soft accent fill, 44 px icon. `.dragover` / `:hover` / `.drag` = solid accent border + 1 px lift |
| Input row | `.scf-row` flex; `.scf-input` (radius 13, focus = accent border + 3 px soft ring) |
| Buttons | `.scf-btn` pill (999 px), `.pri` = accent gradient + shadow, `.wide` = full width; `.scf-icon-btn` 30 px round; `.scf-link` text button; `.scf-status` / `.scf-note` helper lines |
| Thumbnail grid | `.scf-grid` auto-fill `minmax(104px, 1fr)`, max-height `min(46vh, 320px)`, hidden when `:empty`. `.scf-thumb` square, `.on` = accent border + ring, `.ph` = placeholder with truncated caption |
| Thumb delete | `.scf-thumb-del` 26 px chip top-right, hidden until hover; always visible on `(hover:none)`; `.armed` = red `#d93025` (confirm-on-second-tap); `.busy` = 50% + inert |
| Google Picker | `.picker-dialog-bg` z `30000`, `.picker-dialog` z `30001` (must sit over modals at 8000+) |
| Picked strip | `.scf-picked.show` flex row: 44 px thumb, truncated name, action |
| Choose stage | `.scf-hero` preview box (max-height `min(30vh, 220px)`); `.scf-cards` 2-column grid of `.scf-card` (30 px accent icon, bold title, small description; hover lifts 2 px); `.scf-back` text button |
| Edit stage | `.scf-ed` 2-column grid: **controls left (`.scf-ed-panel`, order 1), preview right (`.scf-ed-view`, order 2, sticky)**. `.scf-ed-frame` card (min-height 200, image max `min(58vh, 440px)`), `.scf-ed-label` caption, `.scf-sec` section card (+ `.scf-sec-h` uppercase 12 px heading with accent icon) |
| Control skins inside `.scf-box` | `.sm-row label` muted; `.sm-val` right-aligned 42 px; `.sm-slider` accent; `.sm-btn-row` wrapping flex; `.sm-chip` pill, `.active` = accent border + soft fill; `.finput` forced raise bg |

**Portrait / narrow (`max-width:720px` or `orientation:portrait`)**: edit grid becomes one column; the preview moves **above** the controls as a sticky bar (`top:-14px; z-index:5`, negative margins to bleed to modal edges, divider below); `.scf-ed-bar` (title strip with collapse toggle) appears; `.scf-ed-view.collapsed` hides the frame and label; cards go single-column; `min-height` of the edit stage removed.

## Per-modal skins

**Table (`scf-table-style`)**: `.scf-ed-frame.tbl` is block with 8 px padding; `.tbl-preview-wrap` max-height `min(56vh, 440px)` (portrait: `min(30vh, 240px)`); `.cell-edit-box` soft-accent card; `.tbl-spin-btn` pill-chip (hover soft accent), `.grad-chip` pills, `.sm-number` and `.cmarg-search` forced raise bg; `.cell-sel-info` accent; corner range accent.

**Link (`scf-link-style`)**: `.frow label` muted; `.link-type-btn` pills (`.active` accent); `.btn-preset-search` raise bg; `.btn-preset-item` 13 px radius cards with accent hover; `.link-preview-box` transparent; `.scf-ed-frame.lnk` min-height 120.

**LaTeX (`scf-latex-style`, `.lx-box`)**
- `.lx-input`: monospace (`JetBrains Mono`, `SF Mono`, `Consolas`), 14 px, `min-height:108px`, vertical resize, `tab-size:2`. `.lx-err`: red 12 px line with 16 px icon, hidden when empty.
- `.lx-chip` pills (`.on` accent). **Display mode** `.lx-modes` 2-column of `.lx-mode` cards (22 px icon, bold label, monospace sub-label showing the delimiter; `.on` accent).
- **Symbols**: `.lx-search` (icon inside input, left padding 38), `.lx-tabs` horizontal scroll with hidden scrollbar, `.lx-grid` auto-fill `minmax(50px, 1fr)` max-height `min(24vh, 184px)`, `.lx-sym` 42 px tiles rendering KaTeX (`.katex{font-size:1em}`), `.lx-empty` message spanning the grid.
- **Colour**: `.lx-sw` 28 px round swatches (`.on` = 2.5 px accent ring); `.lx-sw.none` = white square with a red diagonal strike (gradient); `.lx-sep` 1x22 divider; `.lx-custom` custom picker label.
- **Preview** is always a white "paper": `.lx-paper` (min-height 230, padding `26 18`, `#fff` / `#111`, inset hairline + soft shadow); `#latexPreview` at `1.55em`, centered, `overflow-x:auto`, `.katex-display` margin `.25em 0`; `.lx-ph` placeholder gray `#9aa0a6`. Portrait: paper min-height 96, input min-height 84.

**Icon + Shape (`scf-iconshape-style`)**
- Icon: `.ic-search` (icon in input), `.ic-status`, `.ic-hint`, `.ic-svg-input` (170 px monospace textarea for pasted SVG), `.ic-libbar` + `.ic-count`. **Source rail** `.icon-lib-rail` horizontal scroll of `.icon-lib-chip` (icon + label, `.active` accent). **Filters**: `.icon-search-filter-row` with 62 px uppercase label + `.icon-search-chip-group` of `.icon-search-chip` pills. **Grid** `.icon-grid` auto-fill `minmax(66px, 1fr)`, max-height `min(44vh, 370px)`; `.icon-grid-item` (24 px SVG in text color, 9.5 px truncated name; `.selected` ring). `.icon-reload-btn` 38 px round; `.spinning` runs `spin .8s linear infinite`.
- Side column `.scf-side` (sticky; on portrait `display:contents` so preview goes on top and `.scf-side-opts` after the grid). Preview frames `.scf-ed-frame.ic` / `.sh` use a **checkerboard** (`repeating-conic-gradient`, 16 px cells) to show transparency; `#iconStylePreview svg` 104 px (portrait 60); empty state text `Pick an icon to preview`. Style options: `.icon-mode-toggle` / `.icon-mode-btn` (pill pair), `.icon-color-row`, `.icon-angle-row` (range + readout).
- Shape: `.shape-cat-tabs` / `.shape-cat-tab`, `.shape-grid` auto-fill `minmax(80px, 1fr)` max-height `min(48vh, 400px)`, `.shape-cell` (40 px SVG, 10.5 px label; `.selected` = accent label bold), `.shape-empty`. `#shapePreviewWrap img` max-height 230 (portrait 110). Option rows `.sh-row` (54 px label), `.shape-color-row`, `.shape-none-btn` (30 px round "no fill" with red strike, `.active` ring), `.shape-size-row` (range + 70 px number box `.shape-size-inp` + unit).

**Banner (`scf-banner-style`, `.bn-box`)**
- Wider box `min(96vw, 980px)`; edit grid `.92fr / 1.08fr` (portrait: 1 column). `.bn-drop` compact dropzone.
- **Layout picker** `.bnr-layout-row` 4 columns of `.bnr-layout-chip` (icon + label, `.active` accent). `.bnr-layout-icon` is a 32x24 mini diagram: `.top` / `.bottom` (column / column-reverse, image bar 45%), `.left` / `.right` (row / row-reverse, 40%).
- Style rows `.bn-line` (label basis 112 px, portrait 96). **Click behaviour**: `.bn-zone` cards (`.bn-zone-h` bold 12 px with accent icon, `.bnr-sub .scf-input` full width), `.bn-switch-row` label + toggle.
- **Preview toolbar** `.bn-tools` pill: `.bn-tb` 32x30 round buttons, `.bn-tsep` dividers, `.bn-size` 52 px number input. Preview `.bn-paper` is a white page (`#fff` / `#111`), max-height `min(56vh, 460px)`, `overscroll-behavior:contain`, thin scrollbar `#c4c9d0`, `touch-action:pan-x pan-y`. Banner blocks inside override their usual `touch-action:none` so the preview stays scrollable; `.sc-banner` `flex-shrink:0`. `.bn-counts` row with `.bnr-charcount` (`.warn` = red). While collapsed, tools and counts hide.
- **Flow rules** (`scf-banner-flow-style`): footer primary button is **hidden in `start` and `link` stages** (`.mbox.bn-box:is([data-stage="start"],[data-stage="link"]) .sc-ftr .sc-primary`); `.bn-hero` is a scrollable block (max-height `min(46vh, 380px)`), `#bnrChoosePreview` non-interactive, max-width 620, hidden when empty; link-stage `.scf-link` inline-block.

## sc-um-script: `SCModal`

Header comment: one header, one body, one footer `[Lock][Delete] ... [Cancel][Insert|Done]` for Text Box, Image, Table, Link, Banner, LaTeX, Shape, Icon, Date/Time, Form Field.

**Helpers**: `ic(name)` returns a `material-symbols-outlined` span, except `photo_editor` which returns an inline stroked SVG (`PHOTO_ED_SVG`, an image-frame glyph); `mk(cls, html)` builds a `type=button` button; `E = window.__scEdit` (shared edit-target bag, `E.table`); `flag(el)` = `dataset.scLocked==='1'`; `flip(el, label)` toggles it with toast `<label> locked` / `unlocked`.

### `normalize(modal, cfg)` (also `window.SCModal = {normalize}`)

Runs once per modal (`modal._scUM`). Needs `.mbox` child with a header (`.mhdr` or `.split-modal-header`) and footer (`.mfooter` or `.split-modal-footer`); otherwise returns silently.

1. Adds `sc-um` to the box, `sc-hdr` / `sc-ftr` to header/footer. If there is no `.split-modal-body`, wraps every other child in a new `div.sc-body` inserted before the footer.
2. Close button: removes inline `onclick`, sets `onclick = cfg.close` (default `closeMdl(modal.id)`), title `Close`.
3. Pulls out the modal's existing primary button (`cfg.primary` selector or element), then **empties the footer** and rebuilds: `Lock` (`.sc-lock`), `Delete` (`.sc-del`, danger), `Overlap` (`.sc-ov`, inserted before the spacer), spacer, `Cancel` (`.sc-cancel`), then the original primary (inline style stripped, class `sc-primary`).
4. **Overlap button**: state `pend` (default `SCHit.defaultAllow`, else true) applies to **new** objects. With an edit target it flips `data-sc-overlap="0"` on that element (toasts `It currently overlaps something — move it` if `SCHit.collides(t)`); off -> deletes the attribute. Without a target it flips `pend`. A capture-phase click on the primary calls `SCHit.markNext(pend)` when inserting new. Title text: `Overlapping allowed — click to forbid` / `Overlapping forbidden — click to allow`; icon `layers` / `layers_clear`.
5. **Lock**: `cfg.toggleLock(target)` then refresh. **Delete**: refuses if locked (`<name> is locked — unlock first`), else `cfg.del(target)` and `(cfg.closeAfter || close)()`. **Cancel**: `close`.
6. `refresh()` recomputes: edit mode = `!!target` (`alwaysEdit` forces true); title `Edit <name>` or `Insert <name>` (with `keepTitle` it keeps the modal's own existing title text, stored in `.sc-tt`, falling back to `Edit <name>`); primary label from `cfg.label(edit)` (`{icon,text}`) else `check` + `Done` (edit) or `add` + `cfg.insertLabel || 'Insert'`; `cfg.gate()` disables the primary; Overlap button state; Lock button text/icon `lock` / `lock_open`, disabled with no target (tooltip `Available when editing an existing <name>`); Delete disabled with no target or when locked.
7. Wiring: `modal._scRefresh = refresh`; a `MutationObserver` on the modal's `class` resets `pend` and refreshes each time it goes from closed to `open`; optional `cfg.gateEl` observes that element's `style` and refreshes.

### Table / link target tracking

`openTableModal` is wrapped to set `E.table = null` (new table); `openEditTableAttrs` sets `E.table = S.ctxTable`; `tableAction('deleteTable')` is wrapped to refuse with `Table is locked — unlock first` when the context table has the lock flag.

### Modal config table (`CFG`)

| Modal id | Name / icon | Target (edit element) | Lock store | Special |
| --- | --- | --- | --- | --- |
| `imageMdl` | Image / `image` | `_editingImg` | `S.lockedImgs` (class `img-locked`, `draggable=false`) | Gate: stage must not be `source` or `S.imgData` set. Label: stage `source` -> `Next` (`chevron_right`); `choose` -> `Insert as is` (`add`) |
| `pedMdl` | Photo Editor / `photo_editor` | none | none | `keepTitle`, `alwaysEdit`, close = `pedCancel()`, label `Apply` (`check`) |
| `mapMdl` | Map / `map` | `scMapEditing()` | `S.lockedImgs` | Primary `#mpInsert`, `keepTitle` |
| `bannerMdl` | Banner / `view_carousel` | `_editingBanner` | `isBannerLocked` / `setBannerLocked` | Label `Insert as is` in `choose` stage; delete via `bannerPopupDelete()` |
| `tableMdl` | Table / `table` | `E.table` (if connected) | `data-sc-locked` flag | Delete removes table, clears `S.ctxTable` |
| `linkMdl` | Link / `link` | `_linkEditTarget` (if connected) | flag | Delete **unwraps** the anchor (children moved out), then removes it |
| `latexMdl` | LaTeX Formula / `functions` | `_latexEditEl` | flag (`Formula`) | close = `closeLatexModal()` |
| `shapeMdl` | Shape / `category` | none | none | close = `closeShapeModal()` |
| `iconMdl` | Icon / `interests` | none | none | |
| `mindmapOverlay` | Mind map / `mindmap` | none | none | close = `closeMindmapOverlay()` |
| `graphMdl` | Graph / `graph` | none | none | close = `closeGraphModal()` |
| `qrMdl` | QR / `qrcode` | none | none | close = `closeQrModal()` |
| `dateTimeMdl` | Time / Date / `schedule` | none | none | |
| `fieldPropsMdl` | Form Field / `dynamic_form` | `fpEditTarget` (if connected) | `S.lockedFields` (class `fw-locked`) | `keepTitle`; delete also calls `depickField()` |

All primaries use `checkContent()` after delete. Each `normalize` call is wrapped in try/catch and logs `SCModal <id>` on failure. The Text Box dialog (Source 40) calls `SCModal.normalize` itself when first built.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
