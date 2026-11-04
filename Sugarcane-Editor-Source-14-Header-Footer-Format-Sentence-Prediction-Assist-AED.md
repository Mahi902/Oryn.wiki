# Source 14: Header/Footer Formatting, Sentence Prediction Runtime, Auto Assist, Placeholders, AED, Context Expansion Options (lines 27076-28200)

Model IDs, worker message protocol and the `ce_*` key list are already on [[AI Engines, Exporters, Banner and Network Calls|Sugarcane-Editor-Engines-Exporters-and-Network]] and [[Storage and Internals|Sugarcane-Editor-Storage-and-Internals]]. This page covers the code-level behavior only.

## Header / footer rich formatting (27077-27146)

Toolbar logic for the header/footer modal editors `#headerEditable` and `#footerEditable`. The toolbar steals focus, so the last selection is cached per type in `_hfLastRange = {header, footer}`.

| Function | Does |
| --- | --- |
| `hfGetEditable(type)` | `type` is `header` or `footer`; returns the matching editable |
| `hfFocusRestore(type)` | Focuses the editable and re-applies the cached range |
| `hfFormat(type, cmd, value)` | `hfFocusRestore`, `execCommand(cmd, false, value\|\|null)`, re-caches the range, `hfSyncToolbar` |
| `hfApplyFontSize(type, size)` | Size in **pt**. Wraps the selection with `range.surroundContents(<span style="font-size:Npt">)`; if the range crosses elements (throws), falls back to `execCommand('fontSize','7')` and rewrites each `font[size="7"]` into inline `font-size:Npt` |
| `hfApplyFont(type, family)` | `execCommand('fontName')` |
| `hfSyncToolbar(type)` | Focuses editable, caches current range (errors ignored) |
| `hfPopulateFonts()` | Adds every key of `S.fonts` (embedded/custom fonts) to selects `#hfFont-header` and `#hfFont-footer`, skipping duplicates |

## Sentence Prediction runtime (27159-27500)

State object `SP`: `on, worker, ready, id, timer, sug, anchor, composing, skip, dl`.

- **Gate** `spGatingOk()`: cookies `ai_features_enabled === 'true'` **and** `ai_usecase_sugarcane === 'true'` (shared across the site; same gate as Context Expansion, `ceGatingOk()`). Locked message: `Locked – turn on AI Features and AI Usecases › Sugarcane in the app Settings › AI.` `spRecheckGate()` re-locks/unlocks live when settings change in another tab.
- **Asset base** `SP_AI`: `vendor/ai/` relative to the page on http(s); otherwise `https://mahi902.github.io/Oryn/vendor/ai/` (blob/file contexts).
- **Offline cache**: `SP_AI_CACHE = 'dwp-ai-runtime-v1'` (must equal `AI_CACHE` in `sw.js`). `SP_AI_FILES`: `aimodel.js`, `sentworker.js`, `transformers.min.js`, `ort-wasm-simd-threaded.asyncify.mjs`, `ort-wasm-simd-threaded.asyncify.wasm` (~30 MB runtime). `spCacheRuntime(onStep)` stores them, skips files already stored, never throws.

| Group | Functions |
| --- | --- |
| Model management | `spLoadHelper()`, `spApplyModelCtl()` (shows model controls when `localStorage.scSentModelCtl === '1'`), `spRefreshUI(msg)`, `spDownload()`, `spVerifyThree()`, `spRemove()`, `spRecheckGate()` |
| Worker | `spStartWorker()`, `spStatus(t)` (writes `#awStatus`, hides when empty), `spStop()` (clears `on`/`ready`, hides popup, terminates worker) |
| Toggle | `toggleSentencePrediction(on)`; `spRestore()` re-enables a saved `awSentPred=true` **only if the model is actually installed** |
| Panel UI | `spIc(name, size)` (icon span with `data-dwi`), `spBuild()`, `spSyncLayout()`, `spPanelsClose()`, `spHide()`, `spCaret()`, `spSame(a)`, `spUi(text, canAct, busy)`, `spIdle(msg)`, `spRender()` |
| Request cycle | `spSchedule()` (debounced trigger), `spPromptFor(c)`, `spAsk(regen)`, `spRegenerate()`, `spOnResult(m)`, `spRestoreCaret()` (a tap may move the caret; put it back at the anchor) |
| Accept | `spAccept()`: if the text before the caret ends in whitespace and the suggestion starts with whitespace, leading whitespace is trimmed so no double space is inserted |

## Auto Assist (27504-27530)

`toggleAutoAssist(on)` sets `AW.autoAssist`. On: dims and disables the sub-toggle groups `#awSubToggles` and `#awSubToggles2` (opacity .45, pointer-events none), force-enables **Grammar Check** (`toggleGrammarCheck(true)`), **Spell Check** (`toggleSpellCheck(true)`), **Word Prediction** (`toggleWordPrediction(true)`), toast `Auto Assist on – grammar & spelling auto-fixed after each sentence`. Off: toast `Auto Assist disabled`. Always ends with `updateAwIndicators()`. Sentence prediction is not forced on.

`updateAwIndicators()` (27531) and the auto-fix pass after it use `BLOCK_TAGS` = `P H1-H6 LI BLOCKQUOTE DIV TD TH` to find the sentence's enclosing block and count fixes (`fixCount`).

## Placeholder blocks (27631-27676)

State: `AW.placeholders = {key: [values]}`, `AW.placeholderEnabled`.

| Function | Does |
| --- | --- |
| `togglePlaceholderBlocks(on)` | Shows/hides `#awPlaceholderPanel` |
| `awAddPlaceholder()` | Key from `#awPhInput`: trimmed, lowercased, whitespace to `_`. Values from `#awPhOutput`, comma-separated, trimmed, empties dropped. Missing either: toast `Enter a placeholder name and output value(s)`. Success: `Placeholder [key] added` |
| `renderPlaceholderList()` | Rows `[key] → v1, v2` with a delete button; empty state `No placeholders yet. Add one above.` (HTML-escaped) |
| `awDeletePlaceholder(key)` | Toast `Placeholder [key] removed` |

## Autofill Example Data (AED) (27678-27960)

Fills `[bracket]` tokens in text with sample values.

- Source: `https://mahi902.github.io/Oryn/aed.txt` (repo file `aed.txt`). Line format `fieldname="val1","val2","val3"`.
- `AED.parse(raw)`: per line, key = text before first `=`, trimmed and lowercased; values = every `"..."` match; lines with no `=` or no values are dropped.
- `AED.load()`: cached in `AED.data`; concurrent callers wait (80 ms poll) on `AED.loading`; fetched with `cache:'no-cache'`; non-OK throws `HTTP <status>`; on error `AED.error` is set and `data` is `null`.

| Function | Does |
| --- | --- |
| `aedScanText(text)` | Unique bracket keys found in a text |
| `aedApplyToContainer(container, assignments)` | Writes chosen values into a container |
| `aedBuildChoiceUI(keys, aedData, onInsert)` | Per-key choice dropdowns |
| `aedResolveAssignments(knownKeys, aedData)` | Picks values for known keys |
| `aedOnSelectChange(k)` | Choice handler |
| `aedCheckTextPopup()` | Shows/hides the AED button in the text popup depending on the selection |
| `openAedFromPopup()` / `aedInsertFromPopup()` | Selection-based flow; caret kept in `_aedSavedRange` |
| `openAedFromManage()` | Whole-document flow using `_aedManageStep` (1), `_aedSelectedPages`, `_aedFoundKeys` |

## Context Expansion options (27966-28200)

`CE_DEFAULTS`: accuracy 70, creativity 30, rounds 4, expandPercent 20, contextWords 8, fullSelection false, requireChange false.

`ceGetOptions()` reads `localStorage` and clamps: `rounds` 1-200, `expandPercent` 0-100 (0 allowed), `contextWords` 1-50; `accuracy`/`creativity` fall back to defaults when 0 or missing (`parseInt(...) || default`, so a stored `0` becomes the default); booleans are `=== 'true'`.

| Function | Does |
| --- | --- |
| `ceGatingOk()` | Same cookie gate as Sentence Prediction |
| `ceFullSelectionOn()` | `#ceFullSelection` checkbox state |
| `ceInit()`, `toggleContextExpansion(on)`, `openCeOptions()`, `saveCeOptions()`, `ceCheckTextPopup()` | Setup, toggle, options modal, persistence, popup button visibility |
| `ceStripHtml(html)`, `ceTokenize(text)`, `ceNormWord(w)` | Text prep: whitespace-collapsed split; normalization lowercases and trims non `a-z0-9'-` edges |
| `ceGatherCorpus()` | Builds the training text from the document plus `external` sources |
| `ceBuildModel(corpusText)` | Word n-gram count model |
| `ceChooseFromCounts(counts, accuracy, creativity, avoidWord)` | Weighted pick from candidate counts |
| `cePredictWord(model, beforeWords, afterWords, accuracy, creativity, currentWord)` | Next-word choice using words on both sides |
| `ceRunRoundsSync(words, model, options)` | Replacement rounds |
| `ceExpandWords(words, model, options)` | Insertion pass with `inserted` counter and a `guard` against runaway loops |

Continues at ~28200 in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
