# Source 37: Editor Widgets, Part 1: Styles, Shared Data, Building Blocks, 40-Widget Catalogue (lines 39392-39756)

Follows [[Source 36|Sugarcane-Editor-Source-36-Page-Navigator-v93]]. **Editor Widgets** (Insert menu -> Editor) are small floating tools you place anywhere on screen (counters, formatting buttons, timers, notes...), plus a "Collage" container that groups them. Instance, drag and menu logic is in [[Source 38|Sugarcane-Editor-Source-38-Editor-Widgets-Instances-Collage-Dock]]. The script is the IIFE `EditorWidgets` in `<script id="ewScript">` (starts line 39516); the CSS is `<style id="ewStyles">` (39396-39512).

## CSS (`#ewStyles`)

| Area | Selectors and behavior |
| --- | --- |
| FAB stacking fix | `#pageIndicator, #viewingFab, #inkTraceFab` get `z-index:9050!important`; `#viewingPanel, #inkTracePanel` 9051 |
| Insert menu section | `.ew-sec-lbl` (grid-spanning uppercase label), `.insert-box.ew-sec-box`, `.ew-grp-lbl`, `.ew-seg` (segmented Basic/Icon switch, `button.on` uses the accent), `.insert-box.ew-menu-box` (`.ew-placed` = accent border plus a small dot via `::after` when that widget is already on screen), `.ew-menu-hint` |
| Discard bin | While a widget is dragged, `#insertDdBtn.ew-bin-on` turns **red**, `.ew-bin-hot` scales 1.14 with a glow; `#ewBin` (fixed, bottom center, `z-index:9060`, pill, text **Discard** with a delete icon; `.show` displays, `.hot` scales 1.15) |
| Widget shell | `.ew` (`position:fixed`, `z-index:9050`, flex, gradient from `--ui-shell` to `--ui-shell-2`, border); states `.ew-in` (visible), `.ew-out` (fade and scale .3, 160 ms), `.ew-drag` (scale 1.08, shadow, accent outline), `.ew-drag.ew-hot` (red outline, opacity .75), `.ew-drop` (dashed outline = valid drop target) |
| Parts | `.ew-grip` (drag handle), `.ew-body`, `.ew-sz` (small size-toggle, visible on hover), `.ew-b` (icon button, `.on` accent, `.ew-lbl` text button min 44 px), `.ew-pill` (icon + label button), `.ew-stat` (value + unit), `.ew-grid` (two-column readout), `.ew-bar > i` (progress bar, accent fill), `.ew-goal`, `.ew-note` (200x96 textarea, 170 wide on <=768 px) |
| Icon-size widget | `.ew.ew-icon` (44 px circle), `.ew-fab`, `.ew-badge` (small accent pill at top-right, `.show`), `.ew-pop` (popover, hidden until `.ew.open`; `.up`/`.down`, `.al-l`/`.al-r`), `.ew-pop-foot` |
| Disabled | `.ew button:disabled` opacity .4, no pointer events |
| Collage | `.ew-pop.ew-collage-pop` (210-380 px), `.ew-collage-grid`, `.ew-collage-hint`, `.ew.ew-child` (inside a collage: static, no shadow), `.ew-col-ic`, `.ew-mask` (SVG icon drawn as a CSS mask so it can take any color), `.ew-col-head`, `.ew-col-title`, `.ew-gear` |
| Settings modal | `.ew-mdl` (full-screen overlay, `z-index:9300`), `.ew-mbox` (380 px), `.ew-mhdr`, `.ew-prev` (live preview), `.ew-chip` / `.ew-chip-round` (preview chip), `.ew-f` (field row), `.ew-crow`, `.ew-cval`, `.ew-icon-prev`, `.ew-link`, `.ew-mbtn` (`.ew-primary`), `.ew-mfoot` |

HTML: `<div id="ewBin">` (Discard).

## Constants and tiny helpers

| Name | Value / role |
| --- | --- |
| `LS_POS` | `sc_editor_widgets_v1` (saved placement) |
| `LS_SIZE` | `sc_ew_menu_size` (menu Basic/Icon choice) |
| `LS_GOAL` | `sc_ew_goal` (word goal) |
| `LS_NOTE` | `sc_ew_note` (scratch note text) |
| `Z` | 9050 (widget z-index) |
| `HOLD` | 300 ms (long-press to drag) |
| `SLOP` | 7 px (movement tolerance) |
| `mat(name)` | Material Symbols span; `mic`/`mic_off` get `data-dwi` so the dictation code can swap them |
| `toast`, `call(name, ...args)` | `showToast` wrapper; calls `window[name]` if a function (errors logged as `[widgets]`) |
| `lsGet`, `lsSet` | `localStorage` with try/catch and default |

**FAB hoist (section 0):** `#pageIndicator`, `#viewingFab`, `#inkTraceFab` are moved to `document.body` so no parent stacking context can hide them.

## Shared live data (section 1)

`computeStats()` over all `#editorArea .page-content`:

| Field | How |
| --- | --- |
| `words` | Count of `\S+` runs |
| `chars` | Non-whitespace characters |
| `charsSp` | Characters including spaces (minus the joining space per page, min 0) |
| `sentences` | Split on `.!?` runs, keep pieces with more than 2 non-space characters |
| `paragraphs` | Non-empty `p, div, li, h1-h6` elements (at least 1 if there are words) |
| `pages` | Page count (min 1) |
| `read` | `max(1, round(words / 200))` minutes, 0 when empty |

Also `n(v)` (locale number), `curPage()` (parses `#pageIndicator` text `cur/total`), `zoomNow()` (`S.zoom`, default 100), `isDark()`, and `stats`, `dirty`, `selText` (current selection text).

## Building blocks (section 2)

| Helper | Does |
| --- | --- |
| `cmd(icon, title, command, value)` | Button running `document.execCommand`; `active()` reads `queryCommandState` |
| `fn(icon, title, name, ...args)` | Button calling a global function |
| `txt(text, title, run, active)` | Text-labeled button |
| `xform(f)` | Replaces the selection with `f(selectedText)` via `insertText`; toast `Select some text first` when empty |
| `title(s)` | Title Case |
| `scrollPages(top)` | Smooth scroll `#editorAreaWrapper` to top or bottom |
| `gotoPage(i)` | Clamped, smooth scroll to page `i` |
| `fontStep(d)` | `#fontSize` +/- d, clamped **8-144**, `saveFsRange`, `applyFontSizeInstant` |
| `TM` / `tmMs()` / `tmFmt()` | Timer state `{run, t0, acc}` kept **outside** the widget so it survives re-inserting; formats `mm:ss` or `h:mm:ss` |
| `impDis()` / `impWhy()` | Mirrors the real `#importBtn`: disabled while the document has content or while collaborating; reason from its `title` |
| `deferAct(btn, f)` | Runs a single-click action after **230 ms** so a double-click (size switch) never triggers it |

## Catalogue `CAT` (40 widgets)

Each entry: `id`, `group`, `label`, `icon`, `type`: **`action`** (one pill button), **`set`** (row of buttons), **`stat`** (live readout or mini tool built by `build(body)` returning an updater), **`collage`**. Optional `badge()` (text for the icon-size badge), `iconNow()`, `disabled()`, `tick` (refresh on a timer), `live`, `tap`.

**Organize:** `collage` (Collage container).

**Counters:**

| id | Widget |
| --- | --- |
| `pages` | Page Counter: previous, `cur/total` (opens the page navigator), next |
| `words` | Word Count |
| `chars` | Character Count (with spaces) |
| `counts` | Count Panel: Words, Characters, Chars w/ spaces, Sentences, Paragraphs, Pages, Reading time `~N min` |
| `readtime` | Reading Time `~N min read` |
| `selcount` | Selection Count: words and chars of the selection |
| `goal` | Word Goal: progress bar, percent, number input stored in `LS_GOAL` (default 500) |
| `scroll` | Scroll Progress (`live`): percent of `#editorAreaWrapper` scrolled |

**Formatting:** `textstyle` (bold, italic, underline, strikethrough...), `align` (left, center, right, justify), `lists` (bullets, numbers, outdent, indent), `scripts` (subscript, superscript), `case` (UPPERCASE `AA`, lowercase `aa`, Title Case `Aa`...), `headings` (H1, H2, H3, normal paragraph via `formatBlock`), `fontsize` (minus, current size, plus), `colors` (text color and highlight via `openColorChooser`), `clearfmt` (`clearFormatting`), `fontbtn` (`openFontChooser('document')`), `fontname` (shows the current font name, 22 chars, click opens the chooser).

**Document:** `importbtn` (`openImportModal`, disabled when import is unavailable), `exportbtn` (`openExportModal`), `printbtn` (`printDoc`), `iobtn` (import/export/print set), `undoredo`, `clipboard` (cut, copy, paste via `navigator.clipboard.readText`), `find` (`openFindModal`, `openFindReplaceModal`), `pageset` (`addNewPage`, `openPageNavigator`), `insertquick` (image, table, link, horizontal line...), `selectall`, `insertdate` (inserts the locale date).

**Display:** `theme` (clicks `#themeBtn`, icon follows dark mode), `zoom` (`adjustZoom(+-10)`, `resetZoom`, badge shows percent), `sidebar` (`toggleSidebar`), `fullscreen` (toggle, icon follows state), `scrollnav` (scroll to top/bottom).

**Tools:** `clock` (`tick`, hh:mm), `timer` (Writing Timer: play/pause and reset, uses `TM`), `notes` (Scratch Note textarea persisted to `LS_NOTE`), `dictate` (`SCDictate.toggle()`).

`BYID` maps ids to definitions.

## Collage constants and helpers

`MAXCOL = 5`, `COLIDS = ['collage','collage2',...,'collage5']`. `isCol`, `defOf(id)` (collage ids resolve to the `collage` definition), `defCfg(id)` = `{label:'Collage' | 'Collage N', icon:'dashboard_customize', svg:null, bg:null, iconColor:null, textColor:null}`.

`fgFor(bg)`: black-ish `#1f2937` on light backgrounds, white on dark (luminance `0.299R + 0.587G + 0.114B > 150`). `cfgColors(cfg)` -> `{bg, icon, text}` (explicit colors win over the automatic contrast color).

`svgUrl(raw)`: strips `<script>` blocks, adds the `xmlns` if missing, returns a `data:image/svg+xml;base64,` URL. `paintIcon(host, cfg, color)`: custom SVG is drawn through `.ew-mask` (CSS mask, tinted by `color`), else a Material Symbols icon. `collages()` lists instances of type collage; `createCollage(size)` takes the first free collage id, or toasts `You can have up to 5 collages`.

## Instances overview (section 4 begins at line 39757)

`inst` = `{id -> {def, size, el, update, ...}}`; `menuSize` is `'icon'` or `'basic'` from `LS_SIZE`. `buildSet(def, body)` makes one `.ew-b` per item (label, text or icon; `active()` toggles `on`; `disabled()` sets the disabled state and title from `impWhy()`), returning an updater. `buildAction(def, body)` makes one `.ew-pill` (icon + label, `deferAct` click) and updates `iconNow`/`disabled`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
