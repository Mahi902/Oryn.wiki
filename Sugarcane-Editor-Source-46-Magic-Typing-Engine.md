# Source 46: Magic Typing Engine (`SCMagic`): Handwriting to Typed Text (lines 43247-43842)

Follows [[Source 45|Sugarcane-Editor-Source-45-Voice-Dictation-Engine]] (CSS for the canvas and pen controls is there). Toolbar button `tbMagicBtn`, shortcut **Ctrl+Alt+M**.

Header: handwrite on the page, get typed text. Enabled from **Assistive Writing -> Magic Typing** (below Dictation). Ink is recognized by the browser handwriting API when present, otherwise Google Input Tools; text is inserted where it was written. Font matching, ink-colour-to-text-colour, and dynamic items (long horizontal line -> divider, drawn grid -> table). Wide screens get a popup at the bottom, small screens a banner on top. Inserted with `execCommand` so undo, autosave and collab see normal edits.

## Settings (`localStorage` `sc_magic_v1`)

| Key | Default | Control | Meaning |
| --- | --- | --- | --- |
| `enabled` | false | `#awMagic` | Feature on |
| `smart` | true | `#mgSmart` | Smart Correction (below). Turning it on triggers `loadDictionary()` |
| `tb` | true | `#mgTb` | Show toolbar button |
| `font` | true | `#mgFont` | **Match surrounding font** (when off, text is wrapped in a span with the page font family, the estimated size, normal weight/style) |
| `dyn` | true | `#mgDyn` | Dynamic items (divider / table) |
| `lang` | `en` | `#mgLang` | Recognition language: `en` English, `bn` Bangla, `hi` Hindi, `ar` Arabic, `es`, `fr`, `de`. Changing it resets the native recognizer |
| `delay` | 1200 | `#mgDelay` | Pause before recognition: `700` Fast (0.7s), `1200` Normal (1.2s), `2000` Slow (2s) |
| `size` | 4 | pen buttons | Pen width, one of `SIZES = [2, 4, 7, 11]` |
| `color` | `#1a1a1a` | swatches | One of `COLORS = ['#1a1a1a','#e53935','#1e66f5','#2e9d4f','#f59f00','#8e44ad']` or a custom color |

The first color (`#1a1a1a`) is **Auto**: `isAuto(c)` is true for empty or that value, and Auto ink produces text with **no color style** (inherits the surrounding text color). Any other ink color becomes `color:<ink>` on the inserted text.

## Caret memory

`selectionchange` saves `savedRange` when the selection is in an editable host inside `#editorArea`. `rangeAt(x, y)` finds the text position under a screen point (`caretRangeFromPoint`, else `caretPositionFromPoint`); if that is not editable, falls back to the saved range. `placeCaret(range)` focuses the editable host and selects the range. `charBefore()` returns the character before the caret in a text node (used for spacing).

## Ink canvas

`#scMagicCanvas`: full-viewport, device-pixel-ratio aware (`width = innerWidth * dpr`, `setTransform(dpr...)`), resized on window resize. Strokes: `{pts:[{x,y,t}], color, size, page}`. `drawStroke`: a single point = filled dot; otherwise a **quadratic-smoothed** path through midpoints, round caps/joins. `redraw()` clears and draws all strokes plus the in-progress one. `measure(s)` caches `x0,y0,x1,y1,w,h,cx,cy,len` (path length) and `chord` (start-to-end distance).

### Pointer handling (all capture-phase on `document`)

- `drawable(e)`: active, and the target is inside a `.page` within `#editorArea`, **not** inside `#scMagicPanel`, `#scMagicBar`, `.toolbar`, `.modal`, `.mbox`.
- `pointerdown`: left mouse / touch / pen starts a stroke on the page under the pointer; default and propagation are cancelled (so no caret moves or text selects). Ignored while `busy` (recognition running). Clears the pending recognition timer.
- **Two-finger scroll**: touch pointers are tracked in `touches`. With **2+ fingers** `scrolling` is set: the half-drawn first-finger stroke is dropped, and the midpoint movement scrolls the nearest scrollable ancestor of `#editorArea` (`findScroller`). Existing strokes are **shifted by the actual scroll delta** and re-measured so ink stays glued to the page. Single finger / mouse / pen draws.
- `pointermove`: uses `getCoalescedEvents()` for full-resolution points and **clamps every point to the page rect** (`clampTo`), so ink never leaves the page.
- `endStroke` (`pointerup` / `pointercancel`): finalizes (`measure`), pushes to `strokes`, restarts the timer `setTimeout(process, settings.delay)`, status `Reading…soon`.
- `selectstart` is prevented mid-stroke. **Any scroll event** (not caused by the two-finger gesture, not while busy) discards pending strokes (`Ready`) since positions would be stale.

## Dynamic shapes (`detectShapes`, when `dyn`)

`lineKind(s)`: a stroke counts as a straight line when it has 2+ points and `chord/len >= 0.85`; **horizontal** if `w >= 60` and `h <= max(12, w*0.12)`; **vertical** if `h >= 60` and `w <= max(12, h*0.12)`.

| Pattern | Result |
| --- | --- |
| >= 2 horizontal **and** >= 2 vertical lines | **Table**. Bounding box of all lines. `rows` = clustered distinct horizontal-line y positions - 1; `cols` = clustered vertical x positions - 1 (cluster tolerance `max(16, extent*0.06)`). Needs rows >= 1 and cols >= 1; capped **15 rows x 10 cols**. Anchor = bbox top-left + 2 px. Strokes inside the grid are discarded; strokes outside continue as text |
| Only horizontal lines, all strokes are lines | **Divider** if the longest is **>= 120 px** wide; anchor at its left end and its y |

## Handwriting recognition

`recognize(list)`: tries native first, then web.
- **Native** `recogNative`: needs `navigator.createHandwritingRecognizer` and `HandwritingStroke`. Creates (and caches per language) a recognizer, draws strokes with `{x, y, t}` points, takes the top prediction text. Any failure drops the cached recognizer and returns null.
- **Web** `recogWeb`: POST to `https://inputtools.google.com/request?itc=<lang>-t-i0-handwrit&app=demopage` with `{options:'enable_pre_space', requests:[{writing_guide:{area w/h + 20}, ink:[[xs, ys, ts]...], language}]}`; coordinates rounded and offset by 10 px, times relative to the first point. Expects `["SUCCESS", [[ _, [bestText, ...] ]]]`, else throws `recognition failed`. (This is the one place the editor sends handwriting to a third party.)
- Result whitespace collapsed and trimmed.

## Lines and colour segments (`groupLines`)

Remaining strokes sorted by vertical center and grouped into **text lines** (a stroke joins the previous line if its center lies within the line's vertical span +/- 10% of its height). Within a line, strokes are sorted left to right and split into **segments of consecutive same-color strokes**, each recognized separately so mixed-color writing keeps its colors. Per line: `x0` (left edge), `cy`, `h`. Estimated font size per line = `round(h * 0.7)` clamped **11-36 px**. `baseFont()` = computed `font-family` of the first `.page-content`.

## Smart Correction (when `smart`)

**1. Stray-ink filter `cleanStrokes`**: reference size = median of stroke extents >= 10 px. A stroke is "tiny" if its extent <= `max(5, ref*0.14)` and path length <= `max(10, ref*0.4)`. If only tiny strokes exist: nothing is read (status `Ignored a stray mark`, ink cleared). A tiny stroke is kept only if a non-tiny stroke is within `max(ref*1.2, 24)` px (dots of "i", full stops).

**2. Text repair `smartFix = fixPunct(fixSpaces(fixDots(text)))`** (errors return the input unchanged). Word test `isWord(w)`: words <= 2 letters must be in a short list (`a i am an as at be by do go he if in is it me my no of oh ok on or so to up us we`); longer words must be in a built-in common-word set **or** the Assistive Writing dictionary (`AW.dictionary`, loaded on demand via `loadDictionary()` when not loaded/loading).
- `fixDots`: up to 6 passes of `word.word` -> joined word when the join is a known word (>= 3 chars) ("hel.lo" -> "hello"); with no dictionary loaded, also when neither half is a word and the join is >= 4 chars. Protected: single-letter pairs (`a.m`, `e.g`), a capital single letter first (`J.Smith`), abbreviations (`mr mrs ms dr prof vs etc approx inc ltd st no fig eq vol p pp sr jr www`), and TLD/file extensions (`com org net edu gov io co bd uk us in app dev ai me html css js py md pdf txt doc(x) xls(x) ppt(x) png jpg jpeg gif svg json xml zip`).
- `fixSpaces`: tries to merge up to **20** consecutive tokens (letters only, no inner punctuation) into one word when the join is a known word and at least one part is not ("he llo" -> "hello"), or (no dictionary) 4+ single letters ("h e l l o"). All-capital single letters stay an acronym ("U S A"). Case of the merged word follows the first fragment; punctuation of the first leading / last trailing token is preserved.
- `fixPunct`: removes space before `. , ; : ! ?`; `....` -> `...`; `..` -> `.`; `!.` / `.!` / `?.` / `.?` -> the first mark; `,.` / `.,` / `;.` / `:.` etc. -> the first mark; removes leading stray punctuation; collapses double spaces.

## Pipeline (`process`)

Runs after the pause. Guards: not busy, strokes exist, still active. Sets `busy`, status `Recognising…`.
1. Smart on: preloads the dictionary, runs `cleanStrokes`.
2. `dyn` on: `detectShapes` -> actions (table / divider, each with `range = rangeAt(x, y)`); the rest is text.
3. Text: first line's left edge and center give the **insertion range** (`rangeAt(x0 + 1, cy)`); each color segment is recognized and `smartFix`ed; empty results skipped. If nothing is read, `failed = true`.
4. Errors (network etc.): console error + toast `Couldn’t reach the handwriting service. Check your connection and try again.`
5. Ink cleared, `busy` false. Jobs executed in order; a job with no range toasts `Click in the document first so Magic Typing knows where to write.`. If everything failed: `Couldn’t read that. Try writing a little larger or more slowly.`
6. Status shows the result (`“<first 40 chars>…”`, `Divider added`, or `Table r×c added`), else `Ready`.

## Insertion

- `insertText(range, segs)`: places the caret; for each segment adds a **leading space** if the previous character is non-space, not `(` / `[`, and the new text does not start with `, . ; : ! ? ) ] % …`. Non-Auto color or `font:false` -> `insertHTML` of a `<span style>` (HTML-escaped text); else plain `insertText`.
- `insertHr`: `insertHTML` of `<hr style="border:none;border-top:2px solid #ccc;margin:12px 0">`, then re-runs `wireHr` on all page HRs.
- `insertTable(range, rows, cols)`: `border-collapse` table, 100% wide, `1px solid #ccc` cells, padding `6px 8px`, `min-width:40px`, white bg, `&nbsp;` content, followed by an empty `<p>`.
- `afterInsert`: dispatches `input` on the editable host and calls `scheduleAutoSave()`.

## UI

- **Popup** `#scMagicPanel.snippet-panel`: `Magic Typing` + status, rows **Pen** (4 size buttons) and **Colour** (6 swatches + custom `input[type=color]`, default `#ff5722`), hint (`Write anywhere. Draw a long line for a divider, or a grid for a table.` or, with `dyn` off, `Write anywhere on the page. It’s typed in where you wrote.`), footer **Undo stroke**, **Clear**, **Done**. **Banner** `#scMagicBar` (after `#scDictBar`, else `#snippetToolbar`, else toolbar): `Magic` label, pen/color controls, status, undo, Done. Mousedown cancelled (except on the color input) so the caret stays.
- `syncPen()` marks the active pen size and swatch. `setStatus(t)`: `Ready` clears the panel status.
- `syncLayout()`: stacks the panel above an open Snippets panel and/or Dictation panel (`+12 px` each, then `+22`); sets `body.sc-snippet-bar-on` and `--sc-snippet-h` to the summed open-bar heights (snippet, dictation and magic bars).
- `undoStroke`: ignored when busy; removes the last stroke and restarts the timer if strokes remain. `clearInk`: clears all.

## Lifecycle and API

- `start()`: guards `Magic Typing is off. Turn it on in the sidebar under Assistive Writing first.` and (view-only) `Switch to Editing mode to use Magic Typing.`; builds panel/canvas once; adds `body.sc-magic-on`, opens panel + bar, marks the button `.active`.
- `stop()`: clears timers, ink, touch state; removes the class; hides UI. **`finish()`** (Done / toggle off): if strokes are pending and not busy, runs `process()` once and then stops, so Done never loses ink. `toggle()` = start, or finish when active.
- Sidebar: `#mgStartBtn` toggles; `#mgStartLbl` reads `Start Magic Typing` / `Stop Magic Typing`; `#awMagicPanel` shown only when enabled; `toggleAssistiveWriting` wrapped to re-sync.
- Shortcuts: **Ctrl+Alt+M** toggles (when enabled); **Escape** stops while active and not busy. `visibilitychange` hides -> stop.
- `window.SCMagic = { openSettings (opens modal magicMdl), toggle, start, stop, isActive, setEnabled }`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
