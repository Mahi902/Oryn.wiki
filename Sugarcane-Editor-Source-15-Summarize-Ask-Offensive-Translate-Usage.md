# Source 15: Summarize, Ask Document, AED Manage Flow, Offensive Check, Translate Usage (lines 28200-29030)

Engines, model IDs and limits are on [[AI Engines, Exporters, Banner and Network Calls|Sugarcane-Editor-Engines-Exporters-and-Network]] and [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]]. This page is the code flow.

## Summarize (28241-28494)

Shared helper: `window.AISum` loaded lazily by `sumLoadHelper()` from `SP_AI + 'aisum3.js?v=225'`; a failed load clears the cached promise and rejects with `Could not load vendor/ai/aisum3.js`, so the next attempt retries. `sumGatingOk()` = `ceGatingOk()` (cookies `ai_features_enabled` and `ai_usecase_sugarcane` both `'true'`).

State: `_sumRange` (saved selection), `_sumMode` (`selection` | `document`), `_sumBusy`, `_sumAbort` (`AbortController`), `_sumInstalled`, `_sumPages` (1-based page numbers for "Specific pages"), `_sumTargetEl`, `_sumText`.

| Function | Does |
| --- | --- |
| `sumEnabled()` | `localStorage.sum_enabled === 'true'` |
| `toggleSummarize(on)` | Turning on requires gate **and** installed model. Else toast: gate off = `Enable AI Features and the Sugarcane usecase in Settings → AI first.`; not installed = `Install the summarization model in the app first (Settings → AI → Data Sources).`; then re-syncs the sidebar. Otherwise writes `sum_enabled` |
| `sumSyncSidebar()` | Toggle usable only when unlocked and model installed; Summarize buttons show only while on |
| `sumRefreshInstalled()` | Re-checks install state. Runs on `DOMContentLoaded`, window `focus` and `visibilitychange` (when not busy) because the model is managed in the app Settings |
| `sumCheckTextPopup()` | Shows/hides the Summarize button in the selection popup |
| `sumDocText`, `sumPageEls()`, `sumScopeText()`, `sumUpdateSource()` | Source text from selection, whole document or chosen pages (`#sumScope`) |
| `sumBuildPageChips`, `sumScopeChanged`, `sumTogglePage(n)`, `sumSelectAllPages(all)` | Page chip picker |
| `sumEsc(s)`, `sumWords(t)` | Escape `& < >`; whitespace word count |
| `openSummarize(mode)`, `sumSyncButtons()`, `sumClose()` | Modal `sumMdl`; Close aborts any run |
| `sumStop()` | Aborts the controller |
| `sumRun()` | If busy: stop (status `Stopping…`). Document mode: needs at least one page when scope is `pages` (`Pick at least one page first.`) and >= 30 words (`That is too short to summarize (at least 30 words needed).`). Calls `AISum.summarize(text, {style, signal, onLoading, onStage, onToken})` with `style` from `#sumStyle`; tokens stream into `#sumOut`. Status strings: `Loading the model (first run takes a moment)…`, stage names, `Writing the summary…`, `Done`. Aborted returns `null`: `Stopped — partial summary kept.` or `Stopped.` Empty result: `The model returned nothing. Try again or choose another length.` Error: `Could not summarize: <msg>` |
| `sumBuildNode(text)` | Real list for bullet output, otherwise paragraphs |
| `sumBlockOf(node)` | Top-level block (direct child of the page) containing a node |
| `sumInsert()` | Document mode: inserts at the **top of the first page** (or the target page if still connected). Selection mode: inserts after the block holding the selection end; if gone: `The selection moved. Select the text again.` Dispatches `input`, `scheduleAutoSave()`, closes, toast `Summary inserted` |
| `sumReplace()` | Restores `_sumRange`, replaces with `<br>`-joined lines (leading `- `/`* ` becomes `• `), toast `Selection replaced with the summary` (error `Could not replace the selection.`) |
| `sumCopy()` | Copies output |

## Ask Document (28500-28717)

State: `_askMsgs`, `_askBusy`, `_askAbort`, `_askPages`. Reuses `sumLoadHelper()` and `sumPageEls()`.

- `ASK_STOP`: English stop-word set (articles, auxiliaries, pronouns, question words, "please", "tell" ...) removed from the question before ranking.
- `ASK_BUDGET` = words of excerpts sent to the model: `smart` 800, `all` 1400, `pages` 1200.

| Function | Does |
| --- | --- |
| `askStem(w)`, `askTokens(t)` | Light stemming and tokenization minus stop words |
| `askPassages(pageNums)` | Splits pages into passages with `{page, idx, text, words}` |
| `askRank(ps, q)` | Scores passages against question tokens |
| `askBuildContext(question, scope)` | No passages: `{empty:true}`. `all` and whole doc fits the budget: send everything. No usable question words: take passages from the top until the budget. Else rank, take positive-score passages by descending score until the budget; none positive: `{none:true}`. Chosen passages re-sorted into document order; adjacent passages merge, each block prefixed `[Page N]`. Returns `{context, pages, words}` |
| `askScopeValue`, `askBuildPageChips`, `askScopeChanged`, `askTogglePage`, `askSelectAllPages` | Scope picker (`#askScope`: smart / all / pages) |
| `askRender`, `askSyncUI`, `askKey(e)` | Chat view, button states, Enter handling |
| `askStop`, `askClose` (stops then closes `askMdl`), `askClear` (stops, empties history) | |
| `askCopy(i, btn)`, `askGoPage(n)` | Copy an answer; jump to a cited page |
| `openAskDocument()` | Opens `askMdl` |
| `askSend()` | Busy = stop. Empty question ignored. `pages` scope with none picked: `Pick at least one page first.` Sends only the **last 2 completed Q/A pairs** (`history.slice(-4)`), skipping errored or local messages. Local replies: `There is no text to search yet` (+ ` on the pages you chose.`) or `I could not find any passage that matches the words in your question. Try different words, or choose another place to look.` Status `Reading N page(s)…`, then `Writing the answer…`; calls `AISum.ask(q, context, {history, signal, onLoading, onToken})`. Stopped with no text shows `(Stopped)`; empty result `The model returned nothing. Try rephrasing your question.`; error `Could not answer: <msg>` |

Answers carry the list of pages used so the UI can link to them.

## AED manage flow (28726-28882)

Whole-document counterpart of the selection flow in [[Source 14|Sugarcane-Editor-Source-14-Header-Footer-Format-Sentence-Prediction-Assist-AED]]: `aedStepIndicator(active)`, `aedRenderManageStep1()` (page buttons), `aedTogglePage(n)`, `aedSelectAllPages(all)`, `aedManageStep2()` (choose a value per found key), `aedManageInsert()` (counts `replaced`). `applyPlaceholders(container)` (28856) applies the user's `AW.placeholders` map to a container.

## Offensive content check (28883-28978)

- `OFFENSIVE_WORDS`: built-in list of about 21 English profanities and slurs (full list in source).
- `toggleOffensiveCheck(on)`: sets `AW.offensiveEnabled`. Off: unwraps every `.offensive-word` span to plain text, `normalize()`, and calls `updateExportBtnOffensive(false)` to re-enable export. On: runs a check and toasts `Offensive content detection enabled`.
- `runOffensiveCheck()`: no-op unless enabled; clears old marks first, then wraps matches in `.offensive-word` and counts `found`.
- `updateExportBtnOffensive(hasOffensive)`: blocks or restores the Export button depending on whether any match remains.

## Translate usage meter (28979-29030)

| Item | Behavior |
| --- | --- |
| State | `_translateActive`, `_translateCancelled`, `_translateProgress {seg, segTotal, page, pageTotal}` |
| `_trToday()` | Local date `YYYY-MM-DD` |
| `getTranslateUsage()` | Reads `localStorage.sc_translate_usage` = `{date, used}`; a missing/corrupt entry or a different date **resets to `{today, 0}`** and saves it, so the quota is per local day |
| `addTranslateUsage(chars)` | `used = max(0, used + chars)`, saves, returns data |
| `_trResolvePageIdxs()` | Parses `#translatePages` (empty = all). Comma list, ranges `a-b`, 1-based, clamped to page count; invalid entries ignored |
| `_trCollectNodes(pageEl)` | Text nodes to translate, skipping `SCRIPT`, `STYLE`, `NOSCRIPT` |
| `_trCountCharsForPages(pageIdxs)` | Total characters, used for the usage check before translating |

Continues at ~29050 in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
