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

Continues below (MyMemory helpers and the runner).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
