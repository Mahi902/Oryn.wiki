# Source 51: Page Source, Echo and Rhythm Analysis, Find and Replace, Table Sort, Shift+F3 Case (lines 45209-45535)

Follows [[Source 50|Sugarcane-Editor-Source-50-Photo-Editor-Engine]]. Small independent scripts, in file order.

## Page Source (v218, lines 45209-45283)

Edit pages / `.scd` / `.uscd` as text and apply in place. Modal `pageSrcMdl`; global `psCur` (`pages`, `scd`, `uscd`). **Admin only**: `openPageSource()` requires `SCAdmin.require()` (Source 39), then opens the modal in `pages` mode.

| Mode | Text shown | Hint shown |
| --- | --- | --- |
| `pages` | Raw HTML of every page, each preceded by `<!-- ===== PAGE n ===== -->` | Pages are separated by the PAGE n comment lines: keep them to add/remove pages; headers, footers and settings are kept |
| `scd` | `JSON.stringify(collectData(), null, 2)`: title, settings, pages, headers, footers, meta | Paste a whole generated document |
| `uscd` | Base64 of `USCD.encode(data)` (progress `uSCD: <stage> NN%`); status `Current document: N KB` | Paste Base64 of a `.uscd` to load it |

`psMode(m)` first runs `lazyHydrateAll(false)` (so lazy pages are real DOM) and `collectData()`; errors show `Could not read the document: <msg>` in `#psStatus` (red).

**`psApply()`** (button disabled during work):
- `scd`: `JSON.parse`.
- `uscd`: strips an optional `data:...,` prefix and whitespace, base64-decodes, `USCD.decode` then `USCD.unpack`.
- `pages`: re-collects the current data, splits the text with `parsePages` (regex for the PAGE marker lines; no markers = a single page), replaces `data.pages`, **fits `headers` and `footers` to the new page count** (truncate or pad with `''`), updates `meta.pageCount`.
- Validation: empty text `Nothing to apply`; no pages `No pages found`. Then `loadData(data)`, sets `#docTitle`, `DOC.schedule()`, closes, toast `Page source applied`. Errors appear as `Error: <msg>` in the status line.

## Echo finder (lines 45285-45354)

Part of **Extended Analysis** in the Word Count dropdown (`#wcDropdown`, shown when the toggle `#wcExtToggle` is on). Finds repeated words close together and repeated sentence openers.

- `STOP` set of common words (`that this with from have they been were will would there their what when which about ...`).
- **Tokens**: letters (Latin incl. accents) and apostrophes across all `.page-content`, lowercased, outer apostrophes trimmed; each with its text node and offsets.
- **Echo rule**: a word of **>= 4 letters**, not a stop word, that reappears within **N tokens** of its previous use flags both occurrences. `N` default **40**, chosen with `#echoRange .wc-pill[data-n]`.
- **Openers**: first word after `.`, `!`, `?` or newline (words > 1 letter); those used **>= 3 times**, top **8**.
- Output: counts in `#echo-words` (distinct words), `#echo-total` (occurrences), `#echo-openers`; `#echo-list` shows the top **24** words as pills (`word` + count, or `Nothing repeated nearby`); `#echo-open-list` shows openers (or `None`).
- **Highlighting** uses the CSS Custom Highlight API (`CSS.highlights`): `echo-all` (yellow `rgba(250,204,21,.35)`) for every flagged occurrence, `echo-pick` (orange `rgba(249,115,22,.55)`) for the selected one. Clicking a word pill cycles through its occurrences (same word again = next) and smooth-scrolls it to center. Nothing is highlighted without API support.
- Triggers: dropdown open (`toggleWordCountExpand` wrapped), typing in the editor (debounced **900 ms**, only while the panel is open and extended analysis is on). `echoClear()` removes highlights.

## Sentence rhythm (lines 45356-45401)

Same panel. Splits text per page into sentences (`[^.!?\n]+[.!?]*`) with word counts (letters, digits, apostrophes), keeping DOM start/end positions. Shows `#rhy-avg` (`N.N words`), `#rhy-max`, `#rhy-long` (sentences **>= 30 words**), and a bar chart `#rhy-bars` of the first **240** sentences: bar height = `words/40` of the chart (min 8%, max 100%); long sentences are orange `#f97316`, others accent-tinted; tooltip `<n> words`. Clicking a bar highlights that sentence (`rhy-pick`, orange 40%) and scrolls to it. Debounce **1000 ms** on typing.

## Extended-analysis toggle (lines 45403-45417)

`localStorage` `sc-ext-analysis` (`'1'` = on). `#wcExtended` shows only when on; turning on while the dropdown is open scans immediately; turning off clears both highlights.

## Find and Replace engine (lines 45420-45457)

`doFindReplace(doReplace)` (modal inputs `#frFindInput`, `#frReplaceInput`, options `#frRegex`, `#frCase`, `#frWord`, page range `#frPages`, result `#frCount`):
- `lazyHydrateAll(false)` first. Empty search -> toast `Enter a search term`. Pattern: regex as typed, else escaped literal; **whole word** wraps `\b(?:...)\b`; flags `g` plus `i` unless case-sensitive. Invalid regex: `Invalid regular expression`.
- Pages from `getPagesForSearch(#frPages)`; each page's **text nodes** (skipping `script`/`style`) are processed one by one: matches counted (zero-length ignored). In regex mode the replacement supports `$1`-style groups and `$&`; literal mode inserts the text as is. Because it works per text node, **matches never span formatting boundaries**.
- Replace mode writes `nodeValue` and dispatches `input` on the page content (autosave, history, collab). Messages: `Replaced N occurrence(s).` (+ success toast) or `Found N occurrence(s) across pages 1, 2, ...` / `Not found.`

## Table sort (lines 45459-45487)

Wraps `tableAction`; handles `sortAsc` / `sortDesc` for the **column of the right-clicked cell** (`S.ctxTable`, `S.ctxCell`), everything else goes to the original.
- Refuses tables with merged cells (`Sorting isn’t available for tables with merged cells`); a first row made only of `TH` (without a `<thead>`) is kept as a header; fewer than 2 body rows -> `Nothing to sort`.
- Key: trimmed text (NBSP -> space); **numeric** when both cells parse after removing `, $ %` and spaces, else `localeCompare` with `numeric:true, sensitivity:'base'`. **Empty cells always sort last** regardless of direction; ties keep original order (stable). Rows are re-appended, `checkContent()`, toast `Sorted N rows`.

## Shift+F3 case cycling (lines 45489-45527)

Word-style: with a non-collapsed selection inside an editable `.page-content`, **Shift+F3** cycles **Title Case -> UPPERCASE -> lowercase**. The next mode is decided from the current text: all caps -> lower; all lower -> title; otherwise -> upper... (mixed text goes to UPPERCASE first).
- Title case capitalizes a letter when the previous character is empty, whitespace, `- – — ( " " ' /`, else lowercases it. Characters whose case change alters length (e.g. `ß`) are kept as they are.
- Selection offsets are computed over the page's text nodes, the affected pieces are replaced **last to first** with `execCommand('insertText')` (so each is an undo-able, collab-visible edit and formatting boundaries survive), then the original selection is restored. Toast shows the mode (`Title Case` / `UPPERCASE` / `lowercase`).

## Transcribe button styles (45530-45535)

`[data-dwi="volume_up"]` and `[data-dwi="stop_circle"]` define the duotone SVG icon variables used by the text-to-speech / transcribe toolbar button; `#tbTranscribeBtn.active` has no background or shadow and tints its icon with the accent. (The script is Source 52.)

Back: [[Sugarcane Editor|Sugarcane-Editor]]
