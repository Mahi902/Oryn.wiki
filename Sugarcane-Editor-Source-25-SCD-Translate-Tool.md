# Source 25: SCD Translate Tool (lines 34562-34982)

The `translate` mode of the converter (hash `#scd2translatel/d`). Converter shell, file loading and thumbnails: [[Source 24|Sugarcane-Editor-Source-24-Converter-App]]. The in-editor translator it mirrors: [[Source 16|Sugarcane-Editor-Source-16-Translate-ESign-Google-Auth-Drive-API]]. Same backend (MyMemory), but this tool has **no daily-quota tracking, no cancel button and no autosave**.

## Language tables

| Table | Size | Purpose |
| --- | --- | --- |
| `TR_ISO3_TO_DISPLAY` | 85 entries | franc-min ISO 639-3 code -> display name (e.g. `eng` English, `zho` Chinese (Simplified), `nor` Norwegian, `hat` Haitian Creole) |
| `TR_LANG_MAP` | 86 entries | display name -> MyMemory code. One more than the table above because it adds `Chinese (Traditional)` = `zh-TW`. Notable codes: Chinese (Simplified) `zh-CN`, Hebrew `iw`, Norwegian `no` |
| `TR_LANGUAGES` | 86 | `Object.keys(TR_LANG_MAP).sort()`, fills every dropdown |

Detection can never return Traditional Chinese (franc maps `zho` to Simplified), and a detected language missing from `TR_ISO3_TO_DISPLAY` is silently ignored.

## State

`TR = {pairs: [], skipLangs: []}`. A pair is `{from, to}`; `from` may be `Auto-detect`. Flags `_trPanelInited`, `_francLoaded`. Pairs and skip list **persist across files** until the page reloads (`convReset` does not clear them).

## franc-min loader

`trLoadFranc()`: returns at once if loaded or `window.franc` exists; otherwise injects `<script src="vendor/franc-min.min.js">` (local bundled copy, no CDN). Failure: `Could not load franc-min`.

## Settings panel

`trInitPanel()` runs when a translate file loads (first call builds, later calls only re-render):

| Piece | Behavior |
| --- | --- |
| Skip dropdown `#conv-tr-skip-select` | Filled from `TR_LANGUAGES` |
| `+ Add pair` | Pushes `{from:'Auto-detect', to:'English'}` |
| Skip add button | Adds the chosen language unless blank or already present; resets the dropdown |
| `Scan` button | `trScanLanguages` |
| `trRenderPairs()` | Empty state text `No pairs yet — add one or scan.` Each row: From select (`Auto-detect` + all languages), arrow, To select (all languages), remove button. Changes write straight into `TR.pairs[idx]` |
| `trRenderSkipChips()` | One chip per skipped language with a remove button |

## `trScanLanguages()` (Scan)

1. Button disabled and shows `…`; loads franc.
2. For **each page** of the hidden editor: walks text nodes (skipping `SCRIPT/STYLE/NOSCRIPT` parents and blank nodes), concatenating until the chunk exceeds **600 chars**, then passes the first **500 chars** to `franc`. A page's language is therefore judged only by its opening text.
3. Skips `und` and codes not in `TR_ISO3_TO_DISPLAY`. Collects distinct display names.
4. For each detected language that has no pair with that `from` and is not in the skip list, adds a pair `lang -> English`; **English is paired to Bengali**. Counts `added`.
5. Toast `Detected: A, B · +N pair(s)`, or `No languages detected — add pairs manually`. Errors: `Scan failed: <message>`. Button restored in `finally`.

Scan covers **all pages**, not only selected ones.

## MyMemory helpers

| Function | Behavior |
| --- | --- |
| `trMMTranslate(text, langPair)` | Blank text returned unchanged. **Over 490 chars** (after trim) -> `trTranslateLong`. Else GET `https://api.mymemory.translated.net/get?q=<text>&langpair=<pair>`. Errors: `MyMemory HTTP <n>`; status 429 or details containing `LIMIT` -> `Rate limited — please wait a moment`; any other status except 200/0 -> `MyMemory <status>: <details>`; empty text -> details or `Empty MyMemory response`. **Leading and trailing whitespace of the original is preserved** around the result |
| `trTranslateLong(text, langPair)` | Splits into pieces of at most 490 chars. Cut point: the last `. ` `! ` or `? ` before 490 if it is past position 200, else the last space past 200, else a hard cut at 490. Each piece is requested separately with **150 ms** between calls. A piece that errors, or whose result equals the original (case-insensitive), is kept in the source language. Pieces are joined with a space. This path has **no rate-limit or status checks**, so long text fails silently into untranslated pieces |

`langPair` = `<from code>|<to code>`. For `Auto-detect` the from code is empty, giving `|xx`. Unknown names fall back to the first 2 letters, lowercased.

## `trTranslatePage(pageEl, pair, fillEl, subEl, totalNodes, nodesDone)`

Collects every non-blank text node of the page content (skipping SCRIPT/STYLE/NOSCRIPT), then for each node in order:

1. **Skip list:** if `TR.skipLangs` is set and franc is loaded, detects the node's first **200 chars**; if the language is skipped the node is left alone (progress advances, 20 ms pause).
2. Otherwise `node.nodeValue = await trMMTranslate(...)` in place, so inline formatting, links and structure are untouched; only text changes.
3. Error: counted as failed, `subEl` shows `Warning: <message>`, waits **600 ms**, node stays original.
4. Updates progress `nodesDone / totalNodes` and waits **150 ms** between requests.

Returns `{translated, failed, nodesDone}`. One request per text node, so long documents take time (at least 150 ms per node).

## `convRunTranslate()`

Checks, in order:

1. No pairs -> toast `Add at least one translation pair in settings`.
2. Any pair where `from` equals `to` (and `from` is not Auto-detect) -> toast `"X" → "X" is the same language`.
3. If skip languages are set, preloads franc (failure is ignored, skip detection just does not run).

Then view `converting`, title `Translating document`, sub `Preparing…`. Selected page numbers (sorted) map to `#editorArea .page-content` elements of the **hidden editor**. `totalNodes` = text nodes in selected pages x number of pairs.

Loop: **pairs outer, pages inner**. Sub text `Pair i/N: From → To · Page P`; label `k / (pairs x pages)`.

**Pairs are applied cumulatively to the same DOM.** With pairs like `English -> French` then `French -> German`, the second pair sees the text already translated by the first. With `Auto-detect` pairs, every pair re-translates whatever is there. Order matters.

Finish: progress 98%, sub `Saving…`, `collectData()`, title `<original title> (translated)`, output Blob `application/x-sugarcane-document`, file `<fileName>_translated.scd`. Done meta: `N page(s) · From → To, From → To`. Only the **selected pages** were translated; unselected pages are saved unchanged in the same file.

Error: toast `Translation failed: <message>`, back to the select page. Note failed nodes are not an error; the totals `translated` and `failed` are counted but **never shown**.

Ends the converter script at line 34982. Next in the file: the PeerJS-based collaboration script (line 35022).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
