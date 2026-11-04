# Source 52: Transcription (Text-to-Speech), Image Captions, Warp to Last Edit (lines 45536-45760, end of file)

Follows [[Source 51|Sugarcane-Editor-Source-51-Page-Source-Echo-Rhythm-FindReplace-Sort-Case]]. This is the last section of `sceditor.html`; it ends with `</body></html>` at 45760.

## Transcription (lines 45536-45662): `SCTranscribe`

The reverse of Dictation (Source 45). Enabled from **Assistive Writing -> Transcription**. Uses `speechSynthesis` + `SpeechSynthesisUtterance`. Wide screens get a floating panel, small screens a banner under the toolbar (Snippets styles).

**State**: `LS = 'sc_transcription_v1'` (`{enabled:true|false}`; the only persisted setting), `on`, `speaking`, `paused`, `total`/`idx` (chunk count / current), `live` (current text).

### What gets read (`gather(preferSel)`)

1. A non-empty **selection** -> only that text.
2. Else, if a caret is in a page and `preferSel` is false: from the **caret to the end of that page, plus all following pages** (`innerText`).
3. Else all pages' `innerText` joined.
The toolbar button / sidebar start use the "from the caret" mode; `SCTranscribe.toggle(true)` (selection-preferred) skips step 2.

### Chunking and speaking

`chunks(text)`: whitespace collapsed, split into sentences (`[^.!?]+[.!?]*`), then sentences are packed into chunks of **up to ~200 characters** (a sentence is never split; a longer sentence stays one chunk). The 200-char limit avoids the browser bug where long utterances stall. `start()`: `ss.cancel()`, queues one `SpeechSynthesisUtterance` per chunk with `lang = <html lang> || navigator.language || 'en-US'`; `onstart` updates `idx` and the live text; the **last** chunk's `onend`/`onerror` triggers `sync()` after 50 ms. Errors: `Read aloud isn’t supported on this device.`, `Nothing to read.`

### Controls and UI

- `toggle(sel)`: when off -> `Transcription is off. Turn it on in the sidebar under Assistive Writing first.`; if speaking (or the synth has pending items) -> stop, else start. `stop(quiet)` cancels the queue; toast `Stopped reading` unless quiet. `togglePause()` -> `ss.pause()` / `ss.resume()`.
- **Panel** `#scTransPanel.snippet-panel`: title `Transcription` + status (`Reading… 3/12` or `Paused 3/12`), live row (tap = pause/resume; first **90** characters then `…`), hint `Tap the line to pause or resume.`, footer **Pause/Resume** and **Stop**. **Banner** `#scTransBar` (after `#scDictBar`, else `#snippetToolbar`, else toolbar) with chip, pause and Stop. Mousedown cancelled so the caret stays.
- `layout()`: lifts the panel above an open Dictation panel or Snippets panel (`22 + max height + 12` px) and sets `body.sc-snippet-bar-on` + `--sc-snippet-h` from the open bars (`snippetToolbar`, `scDictBar`, `scTransBar`).
- `sync()` (single source of truth): derives `speaking` from `speechSynthesis.speaking/pending`; hides UI when idle; shows/hides the toolbar button `#tbTranscribeBtn` (icon `volume_up` <-> `stop_circle`, `.active`, `aria-pressed`); syncs `#awTranscription`, `#awTranscriptionPanel`, `#stStartLbl` (`Start Transcription` / `Stop Transcription`), `#stStartBtn`, and the `#tpReadBtn` (read-aloud button in the text popup) visibility. It fires a window `resize` so the toolbar re-flows.
- Wiring: the Assistive Writing switch changes `on` (`setEnabled`; turning off stops reading); `toggleAssistiveWriting` wrapped to re-sync; `pagehide` cancels speech; a hidden tab stops quietly (`visibilitychange`).
- API: `window.SCTranscribe = { toggle, start, stop, pause (=togglePause), setEnabled, isActive }`. There is no keyboard shortcut for it.

## Image caption (lines 45665-45735)

Lives in the **Edit Image** screen under Alt text. Controls: `#imgCapText`, chip groups `#imgCapStyle`, `#imgCapPos`, `#imgCapNum`.

**Styles** (`STY`, inline CSS applied to the caption paragraph):

| Style | Look |
| --- | --- |
| `plain` | Centered, `.85em`, `#555` |
| `italic` | Plain + italic |
| `boxed` | Centered `.85em` `#444`, 1 px `#dcdfe4` border, `#f6f7f9` bg, padding `6px 12px`, radius 8, `width:fit-content`, max 92% |
| `label` | Centered `.72em`, 600, `.08em` letter spacing, uppercase, `#1976d2` |

**Positions**: `below` (default) or `above`: margins `4px 0 12px` / `12px 0 4px` (boxed uses `auto` side margins so it stays centered).

**Data model**: the caption is a sibling `<p class="sc-caption" data-sc-cap="1">` carrying `data-cap-text`, `data-cap-style`, `data-cap-pos`, `data-cap-num` (`off` or `fig`). Host = the image's closest `p, div, li, td, th, figure` (the image itself when its parent is `.page-content`, a cell, or a list item), so the caption lands next to the **block** that contains the image. `capOf(img)` looks at the host's next then previous sibling for `data-sc-cap`.

**Numbering**: with `fig`, a bold non-italic `Figure.` label is prefixed and `renumber()` rewrites every `[data-cap-num="fig"]` caption in document order to `Figure 1.`, `Figure 2.`, ... after each apply (so inserts/deletes keep numbers consistent when captions are edited). Empty text removes the caption.

**Hooks** (wrappers around existing functions): `imgResetControls` -> clears the caption fields; `openEditImgAttrs` -> `fill(_editingImg)` (an existing caption's values; default style `plain`, pos `below`, numbering `off`); `insertImage` -> after the original runs, finds the newly inserted `<img>` (set difference of images before/after) and applies the caption; `applyEditImgAttrs` -> applies to the edited image. New images default the numbering chip to `fig`; edited images with no caption default to `off`... as coded: `fill(null)` selects `fig` for numbering.

## Warp to last edit (lines 45738-45757)

Remembers where you last typed. A capture-phase `input` listener inside `#editorArea` stores a **collapsed clone of the current range** (`last`). `warpToLastEdit()` (global; wired to the toolbar/menu "Warp to last edit" entry): if no stored range, its node is detached, or it is no longer in a page -> toast `No recent edit to jump to`; else focuses the page content (`preventScroll`), restores the selection at that point and smooth-scrolls its element to the **center** of the view.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
