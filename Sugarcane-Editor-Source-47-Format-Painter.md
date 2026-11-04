# Source 47: Format Painter (`SCFormatPainter`) and Service Worker Registration (lines 43844-44085)

Follows [[Source 46|Sugarcane-Editor-Source-46-Magic-Typing-Engine]]. Toolbar button `tbPainterBtn`.

## CSS (`sc-painter-style`)

- `body.sc-fp-armed #editorArea .page-content, .page-content *`: cursor becomes an inline SVG **paintbrush** (26 px) while armed.
- `#tbPainterBtn` is `position:relative`; `.sdp-locked::after` draws a 6 px white dot (1 px dark ring) at bottom-right = **locked-on** indicator.

## Behavior (header)

Click: copy the formatting at the caret/selection, then select text to paint it (**one-shot**). Double-click: stays on until Esc or another click on the button. **Ctrl+Alt+C** copies, **Ctrl+Alt+V** pastes onto the current selection.

**Copied**: bold, italic, underline, strikethrough, font family, size, text colour, highlight. **Left alone**: links, sub/superscript, paragraph styles, widgets (images, tables, banners, form fields).

## State

`stored` (copied format), `armed`, `sticky` (locked on), `lastClick`, `painting` (re-entrancy guard), `touchTimer`.

`liveRange()` returns the selection only if it is inside `#editorArea` **and** an editable host (text boxes count). `viewOnly()` = `body.viewing-mode` or `body.sc-view-only`.

## Reading a format (`readFormat`)

`firstTextEl(range)`: collapsed -> the caret's element; else the parent of the **first non-blank text node intersecting the range** (TreeWalker), falling back to the range start. Returns:

| Field | Source |
| --- | --- |
| `bold`, `italic`, `underline`, `strikeThrough` | `document.queryCommandState` |
| `family` | computed `font-family` |
| `sizePx` | computed `font-size` (default 16) |
| `color` | computed color -> `#rrggbb` (`parseRGBA` accepts comma and space syntax, `toHex` drops alpha) |
| `bg` | `highlightOf`: walks up from the element to the editable and takes the first ancestor whose computed background alpha > 0.01 |

## Stripping the target (`strip`)

Before painting, existing inline formatting on the target is removed so the copied format wins cleanly. Unwraps: `B STRONG I EM U S STRIKE FONT MARK BIG SMALL INS`, and any **plain `<span>`** (no class, no id, no `data-*`). Skips protected nodes: `_SC_CLEAR_FMT_PROTECTED` (the Clear Formatting selector) or default `img,table,svg,canvas,[contenteditable]`. Recursion goes children first; returns the count removed (a **dry run** counts without changing).

## Painting (`paint(range)`)

Guards: stored format exists, not already `painting`, target is editable; view-only toasts `Switch to Editing mode to paint formatting.` and disarms. Steps:
1. **Strip** (only if the dry run finds something): extract contents, strip wrappers, reinsert, re-select the nodes (`selectNodes`).
2. **Toggles**: for each of bold/italic/underline/strikeThrough, compare the current `queryCommandState` with the stored one and run the command **only if they differ** (via `applyFormatCmd` when defined, else `execCommand`).
3. **Font**: if the computed family differs, `_applyStyleToRange(range,'fontFamily',family)` (the editor's span helper; also `syncSnippetStyle`); re-read. **Size**: if the difference > **0.4 px**, apply `fontSize` in **pt** = `round(px * 0.75 * 2) / 2` (half-point steps).
4. **Colours**: `foreColor` if the text color differs; `hiliteColor` if a stored highlight exists and differs (no stored highlight does **not** clear an existing one, but step 1 already removed `MARK`/background spans).
5. Dispatches `input` on the host and `scheduleAutoSave()`. Any error: console + toast `Couldn’t paint that selection.` `painting` resets after **60 ms**.

## Arming and triggers

- `capture()`: needs a live range, else `Click in the text you want to copy formatting from first.`
- `arm()`: view-only guard (`Switch to Editing mode to use Format Painter.`), capture, `armed=true`, toast `Format copied. Select text to paint it. Double-click the button to keep painting.`
- Button: a second click within **400 ms** while armed = **sticky** (`Format Painter is locked on. Press Esc or click the button to stop.`); a click while armed otherwise disarms.
- `syncUI()` toggles `body.sc-fp-armed`, button `.active`, `.sdp-locked`, `aria-pressed`.
- **Mouse**: `mouseup` inside `#editorArea` while armed -> `tryPaintSelection` on the next tick. **Touch**: `touchend` starts a **450 ms** settle timer, restarted by every `selectionchange` (selection handles keep moving), then paints.
- `tryPaintSelection`: needs a non-collapsed selection; paints; **disarms unless sticky**.
- Keyboard (capture): **Esc** disarms; **Ctrl+Alt+C** copies (`Format copied.`); **Ctrl+Alt+V** pastes onto the selection, with toasts `Nothing copied yet. Press Ctrl+Alt+C on formatted text first.` and `Select the text to paint the format onto.`.

API: `window.SCFormatPainter = { arm, disarm, isArmed, paintSelection }`.

## Service worker registration (line 44085)

On `window load`, `navigator.serviceWorker.register("./sw.js")` (errors swallowed). The worker itself is the repo file `sw.js`; offline behavior is in [[Source 19|Sugarcane-Editor-Source-19-Import-Sources-Promo-Toasts-Offline-Mode]].

Back: [[Sugarcane Editor|Sugarcane-Editor]]
