# Source 20: Quality Report Engine (lines 31960-32763)

`window.SCQuality`: scores the open document out of 100 from roughly 150 checks. Local only; nothing is sent anywhere. Lazy-loaded pages are read **without hydrating** them. UI-level summary is on [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]].

## Scoring model

- Each check is worth **1-3 points**. Result states: `pass`, `fail`, `na` (not applicable, skipped from the maximum).
- **Penalty checks** (`neg`) can only subtract: on fail they subtract `min(penalty, pts)` and never add to the maximum.
- `pct = clamp(round(total / max * 100), 0, 100)`; `max` counts only applicable non-penalty checks.
- A **thin** document (fewer than 20 words) marks every text-based category `na` (`Needs some text to check`) so an empty document cannot earn "nothing wrong" points. Text categories: Writing Quality, Readability, Privacy & Safety, Cleanliness, Accessibility, Links, Tables, Typography, Proofing.
- A check that throws becomes `na` (`Could not be evaluated`).
- Tone: >= 75 `ok`, >= 50 `mid`, else `bad`. Grade: >= 90 Excellent, >= 75 Good, >= 60 Fair, >= 40 Needs work, else Poor.
- Sidebar meta line: `<earned> of <max> points · N checks scored` plus `· live` in auto mode.

## Categories (check count / points counted from the plain definitions)

| Category | Examples |
| --- | --- |
| Document Basics (10 / 17) | Has a title; title 5-80 chars; not all caps; no file-name junk |
| Watermark (3 / 4) | Present; <= 30 chars; on every page |
| Images (14 / 22) | At least one; alt text present and meaningful; none broken |
| Structure (18 / 23) | Has headings and a main heading; levels never skip; single top-level heading |
| Typography (17 / 21) | <= 3 font families; <= 6 sizes; body 9-16 pt; line spacing 1.0-2.0 |
| Writing Quality (26 / 32) | No repeated words, double spaces, space before punctuation; space after commas/full stops |
| Readability | Sentence/word statistics, syllable-based scoring, filler words, transitions, passive voice |
| Proofing (3 / 7) | Spelling vs dictionary (<= 2% unknown); no offensive words flagged; no pending underlines |
| Links (6 / 8) | Valid targets; HTTPS; descriptive text; no bare URLs |
| Tables (7 / 9) | Header cells; few empty cells (<= 25%); fit in page; consistent columns |
| Page Layout (9 / 11) | Page numbers on; header/footer present and brief (<= 120 chars) |
| Accessibility (2 / 2) | Language declared; text not almost entirely justified |
| Privacy & Safety (7 / 13) | No payment-card numbers (Luhn check `luhn(d)`), ID-style numbers, API keys/secrets, visible passwords |
| Cleanliness (5 / 5) | No long empty-line runs, space indenting, character-drawn lines, stray control/replacement characters |

(Counts cover checks written in the plain `chk(cat, label, pts, fn)` form; Readability checks use a different pattern, and the total is about 150.) Pure `fn`s return `[ok, detail]` via `pass(ok, d)` or `NA(why)`.

## Machinery

| Piece | Does |
| --- | --- |
| Constants | `LS_AUTO = 'sc_qr_auto'`, `LAYOUT_PAGES = 80`, `DEBOUNCE = 1800` ms |
| Color helpers | `rgbOf` (hex 3/6/8, `rgb()/rgba()`, named colors), `lum`, `contrast` (WCAG relative luminance) |
| Text helpers | Unicode `WORD_RE`, `wl`, `txt`, `STOP` words, `syl(w)` syllable estimate, `ABBR` (Mr, Dr, etc.) protected in `splitSent` |
| DOM reading | `BLK` block tags, `SKIP_CLS` (watermark, resize handle, page-break UI, remote caret, restricted overlay), `skipEl`, `blocksOf(root, pi)`, `parseHTML` (stashed lazy HTML via `DOMParser`), `fontPt`, `headLevel` |
| `build()` | Gathers one context `c`: pages, blocks, word count `nW`, `nPages`, title info |
| `inlineStats`, `stats` | Regex sets for filler words, transitions, passive voice |
| `evaluate()` | Runs all checks, tallies per category (`earned`, `max`, pass/fail/na), returns `{at, pct, total, max, items, cats, counts, pages, words}` |
| `FIX` / `fixOf(label)` | Fix-suggestion text per check; `PRIV` names privacy findings without echoing the data |
| `summarize(res)`, `paintReport()`, `paintSidebar(res)` | Report modal `qrReportMdl` (filter `FILTER`, collapsible categories `COLLAPSED`) and sidebar block |
| `run(manual)` | One run at a time; manual clicks ignored in auto mode; 40 ms deferral for manual runs; error toast `Quality check failed: <msg>`; records duration `QR.ms` |
| `schedule(ms)` | Auto mode only; skips when the tab is hidden or the sidebar is closed; delay = `max(ms, QR.ms * 6)` so slow documents back off; uses `requestIdleCallback` (timeout 2.5 s) |
| `setAuto(on)` | Persists `sc_qr_auto`; first auto report runs immediately |
| Observers | Sidebar open/close (120 ms), editor content changes (debounced 1800 ms), sidebar/title inputs (ignores the report's own block `#qrBlock`) |

Public API: `SCQuality.total`, `run`, `setAuto`, `last()`, `openReport()` (needs a result; resets filter to `all`), `openSettings()` (`qrSettingsMdl`), `filter(f)`, `fold(node, name)`.

Every individual check (trigger, points, na rule): [[Quality Check Catalog|Sugarcane-Editor-Quality-Check-Catalog]].

Continues at line 32763.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
