# Source 45: Voice Dictation Engine (`SCDictate`) and Magic Typing CSS (lines 42764-43245)

Follows [[Source 44|Sugarcane-Editor-Source-44-Modular-Sidebar-HR-Helpers-Hold-Nav-Extra]]. Toolbar button `tbDictateBtn`, shortcut **Ctrl+Alt+D** (see [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]]).

| Lines | Id | Role |
| --- | --- | --- |
| 42764-42770 | `sc-dictate-style` | Mic icon variables, unsupported state, converter-mode hide |
| 42771-43219 | (anonymous script) | Dictation: Web Speech API, no backend |
| 43221-43245 | `sc-magic-style` | Magic Typing CSS (script in Source 46) |

## sc-dictate-style

`[data-dwi="mic"]` and `[data-dwi="mic_off"]` set `--dwi` to inline SVG data URIs (duotone mic with a 28% offset shadow layer; `mic_off` adds a diagonal slash). These are the custom icon glyphs used by the `DWI` icon system (Source 12/34). `#tbDictateBtn.sdp-unsupported` = 45% opacity. `body.converter-mode #scDictPanel, #scDictBar` hidden.

## Engine overview

Header: Web Speech API, no backend. Enabled from **Assistive Writing -> Dictation**. While dictating: a floating panel on wide screens, a banner under the toolbar on small screens (both reuse the Snippets panel/banner styles). Final phrases are inserted at the caret with `document.execCommand`, so undo, autosave, page overflow and collab see ordinary typing.

`SR = SpeechRecognition || webkitSpeechRecognition`; `IS_ANDROID` from the user agent.

### Languages (`LANGS`, 19)

`en-US` English (US), `en-GB` English (UK), `en-IN` English (India), `bn-BD` Bangla (Bangladesh), `bn-IN` Bangla (India), `hi-IN` Hindi, `ur-PK` Urdu, `ar-SA` Arabic, `es-ES`, `fr-FR`, `de-DE`, `pt-BR`, `it-IT`, `ru-RU`, `tr-TR`, `id-ID`, `ja-JP`, `ko-KR`, `zh-CN`. Labels are the native names. `detectLang()`: exact match of `navigator.language`, else same base language, else `en-US`. A stored language not in the list is prepended to the select.

### Settings (`localStorage` `sc_dictation_v1`)

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | false | Feature on (Assistive Writing switch `#awDictation`) |
| `tb` | true | Show toolbar button (`#sdTb`) |
| `lang` | detected | Recognition language (`#sdLangSel`) |
| `cmds` | true | Voice commands (`#sdCmd`); English only |
| `cap` | true | Auto-capitalize (`#sdCap`) |
| `keep` | true | Keep listening after the service ends (`#sdKeep`) |

Only keys already in the defaults are loaded from storage.

## Caret tracking

The panel/toolbar/sidebar steal focus, so the engine tracks the last editor selection itself.
- `selectionchange` saves `savedRange` / `savedEd` whenever the selection is inside `#editorArea` **and** inside a non-`contenteditable=false` host (`editableOf` = closest `[contenteditable]`). Text boxes therefore work as dictation targets.
- `liveRange()` = current selection if valid, else saved. `target()` = editable element of that range (must still be in the document) else saved editor. `focusTarget()` refocuses (`preventScroll`) and restores the range.
- `caretKey()` = `<anchorNodeId>:<offset>:<collapsed 0|1>` using a `WeakMap` node-id counter (`nid`). Used to detect cursor movement for "scratch".
- `textBefore()` = plain text from the start of the enclosing block (`p, div, li, h1-h6, td, th, blockquote, pre`, else the editable) to the caret, NBSP -> space.
- `viewOnly()` = `body.viewing-mode` or `body.sc-view-only`.

## Voice commands (English only, when `cmds` on)

Normalization `norm(w)`: lowercase, strip `. , ! ? ; : " “ ”`, hyphens -> spaces. Matching is by **two-word then one-word** phrase.

| Table | Phrases -> result |
| --- | --- |
| `PUNCT` | `period`, `full stop`, `fullstop` -> `.`; `comma` -> `,`; `question mark`, `question` -> `?`; `exclamation mark`, `exclamation point`, `exclamation` -> `!`; `colon` -> `:`; `semicolon`, `semi colon` -> `;`; `hyphen` -> `-`; `ellipsis`, `dot dot dot` -> `…`; `close parenthesis`, `closed parenthesis`, `close bracket`, `close brackets`, `right parenthesis` -> `)` |
| `OPEN` | `open parenthesis`, `open bracket`, `open brackets`, `left parenthesis` -> `(` |
| `BREAKS` | `new paragraph`, `next paragraph`, `newparagraph` -> paragraph; `new line`, `next line`, `newline`, `line break`, `new lines` -> line break |
| `CTRL` | `scratch that`, `delete that`, `undo that` -> scratch; `stop dictation`, `stop listening`, `stop dictating`, `end dictation` -> stop |

`parse(text)` builds ops `{t:'text', s}` / `{t:'para'}` / `{t:'br'}`: punctuation commands are glued to the previous word (trailing space trimmed); open-parenthesis words attach to the next word without a space.

## Insertion pipeline

1. **Recognition result** -> `dedupe(t)`: normalizes (lowercase, no punctuation, single spaces); within **4 s** of the previous final, an exact repeat returns empty; a result that *starts with* the previous one (cumulative result on some browsers) returns only the new tail words.
2. **`handleFinal(t)`**: in view-only mode toasts `Switch to Editing mode to dictate.` and stops. With commands on, scans the phrase for control phrases anywhere: **stop** inserts any text before it, then stops; **scratch** (nothing before it) undoes the last inserted phrase, any words after it are processed as a normal phrase. Otherwise `histPush(t)` and `applyOps(parse(t))` (or plain text when commands are off or the language is not English).
3. **`insertChunk(s)`**: adds a leading space unless just after a break, at line start, after whitespace, after `( [`, or when the chunk starts with `, . ; : ! ? ) ] % …`. With `cap` on: capitalizes the first letter at a sentence start (just after a break, empty text, or after `. ! ? …` plus optional closing quotes/brackets) and any letter following `.!?…` + whitespace inside the chunk. Inserts with `execCommand('insertText')`; remembers `lastIns = {len, key: caretKey()}`.
4. `para` = `insertParagraph`, `br` = `insertLineBreak`; both set `justBroke` and clear `lastIns`.
5. **`scratch()`**: only if `lastIns` exists **and** the caret is exactly where the last insert ended; then runs `execCommand('delete')` `len` times. Else toasts `Nothing to scratch.` or `The cursor moved, so there’s nothing to scratch.`

## Session history

`sessionStorage` `sc_dictation_hist`: array of `{t: timestamp, s: text}`, capped at **200** (oldest dropped). `histRender()` fills `#sdHistList` newest first (text, time `HH:MM:SS`, Copy button -> clipboard + `Copied.` toast; empty state `Nothing dictated yet.`). `openHistory()` opens modal `dictationHistMdl`; `clearHistory()` removes the key.

## UI (`build`, `render`, `syncLayout`)

- **Panel** `#scDictPanel.snippet-panel` (`role=status`, `aria-live=polite`): header `Dictation` + status (`Starting…`, `Listening…`, `Paused`, `Stopped`) + close; live row `#sdRow` (mic icon + live text, `unicode-bidi:plaintext` for RTL languages), hint, footer **Pause/Resume** and **Stop**. Hint: with commands `Say “period”, “new line”, “scratch that” or “stop dictation”.`, else `Speak to type at the cursor.`
- **Bar** `#scDictBar.snippet-toolbar`: label, chip `#sdChip` with live text, pause button, **Stop**. Inserted after `#snippetToolbar` (else after `.toolbar`, else body).
- `mousedown` is cancelled on both so clicks never move the caret. Clicking the live row/chip toggles pause. Live text shows the last **90** characters with a leading `…`; paused shows `Paused — tap to resume`.
- `syncLayout()`: raises the panel above an open `#snippetPanel` (`bottom: height + 34 px`); sets `body.sc-snippet-bar-on` and `--sc-snippet-h` to the combined height of open bars (so layout leaves room); removes the class when none is open.

## Recognition lifecycle

- `begin()` configures `lang`, `continuous = !IS_ANDROID` (Android restarts each phrase), `interimResults`, `maxAlternatives=1`, and starts (already-started errors ignored).
- `makeRec()` handlers: `onstart` resets the per-session `_done` map; `onresult` ignores stale recognizers/paused state, sends **final** results (once each by index) through `dedupe` -> `handleFinal`, shows interim text live; `onend` clears live text and, if still active and not paused: stops when `keep` is off; otherwise auto-restarts after **200 ms**, but if it restarts **6 times within 3 s** it stops with `Dictation stopped because the speech service keeps disconnecting.`
- **Errors**: `no-speech` / `aborted` ignored. `not-allowed` / `service-not-allowed`: one retry after querying the microphone permission: denied -> `Microphone access is blocked. Allow it in your browser’s site settings.`; otherwise recreate and retry after 250 ms. Other messages: `Dictation couldn’t start. Reload the page and try again.`; `audio-capture` -> `No microphone was found.`; `network` -> `Couldn’t reach the browser’s speech service. Check your connection.`; `language-not-supported` -> `This browser can’t dictate in the selected language.`; anything else `Dictation error: <code>`. Every error stops dictation.
- **`start()` guards, in order**: not enabled (`Dictation is off. Turn it on in the sidebar under Assistive Writing first.`), offline (`Dictation needs an internet connection.`), no `SR` (`Voice dictation isn’t supported in this browser. Try Chrome, Edge or Safari.`), already active (no-op), view-only, no target (`Click in the document where the words should go, then start dictation.`). Then builds UI once, focuses the target, resets state, opens panel + bar, marks the toolbar button `.active` + `aria-pressed`.
- `pause()` stops the recognizer and sets `paused`; `resume()` clears restart history and restarts. `stop(isError)` aborts, hides UI, clears state. `toggle()` flips.

## Sidebar integration (Assistive Writing -> Dictation)

`syncUi()` mirrors settings into `#awDictation`, `#sdTb`, `#sdCmd`, `#sdCap`, `#sdKeep`, shows `#awDictationPanel` only when enabled, sets `#sdLangSel`, hides `#sdCmdRow` for non-English languages. `syncStart()` updates `#sdStartBtn` (`Start Dictation` / `Stop Dictation` in `#sdStartLbl`, icon `mic` / `mic_off`). `applyToolbar()` shows/hides `tbDictateBtn` (enabled and `tb`) and fires a window `resize`. `setEnabled(false)` also stops. Changing language mid-session aborts the recognizer so `onend` restarts with the new language.

Microphone: `micStatus()` writes `#sdMicSub` (`Microphone access is allowed` / `Blocked — allow it in your browser’s site settings` / `Not allowed yet`, live via `permissions.query` `onchange`; fallback `Ask the browser for microphone access`). `requestMic()` calls `getUserMedia({audio:true})`, immediately stops the tracks, toasts `Microphone access allowed.`, or `No microphone was found.` / `Microphone access was blocked...`.

`window.toggleAssistiveWriting` is wrapped to re-sync the UI each time the section opens.

## Wiring and API

- `tbDictateBtn` gets `.sdp-unsupported` when `SR` is missing.
- Shortcut: **Ctrl+Alt+D** (no Shift/Meta, capture phase, only when enabled).
- `visibilitychange`: dictation **stops when the tab is hidden**.
- `window.SCDictate = { toggle, start, stop, isActive, setEnabled, requestMic, openHistory, clearHistory, openSettings }` (`openSettings` syncs UI + mic status and opens modal `dictationMdl`).

## sc-magic-style (Magic Typing CSS)

Script and behavior are in Source 46.

| Selector | Rule |
| --- | --- |
| `#scMagicCanvas` | Fixed full-viewport canvas (z `9500`, `pointer-events:none`), shown only under `body.sc-magic-on` |
| `body.sc-magic-on #editorArea .page, .page *` | `cursor:crosshair`, `touch-action:none`, no text selection (the page becomes a drawing surface) |
| `#tbMagicBtn.sdp-unsupported` | 60% opacity |
| `body.converter-mode #scMagicPanel, #scMagicBar` | Hidden |
| `.mg-group`, `.mg-body`, `.mg-row`, `.mg-lbl` | Panel layout; label 38 px wide, 11 px bold, 75% opacity |
| `.mg-pen` | 28 px round pen-size button holding a `<i>` dot (`currentColor`); `.on` = accent border + inset ring |
| `.mg-sw` | 24 px color swatch; `.on` = text-colored border + inset ring; `.mg-sw.auto::after` shows a white **A** (automatic color) |
| `.mg-custom` | 24 px round custom-color picker |
| `#scMagicBar ...` | Banner variant: pens translucent white (`.on` white border), swatches white borders, `.mg-stat` white 11 px status with ellipsis, chips centered with gap 10 |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
