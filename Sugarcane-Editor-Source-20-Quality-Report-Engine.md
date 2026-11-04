# Source 20: Quality Report Engine and Check Catalog (lines 31960-32763)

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

## Check catalog (all 150 checks)

Every check with points, trigger conditions and `na` rules, read from lines 31960-32763. Columns: **Pts** = max points. **PEN** = penalty check (can only subtract, never adds to the max). **na when** = condition that removes the check from the maximum.

### Context object `c` (what checks read)

Built by `build()` once per run; never mutates the document.

| Field | Meaning |
| --- | --- |
| `pages` | Every `.page-outer > .page` (fallback `.page`). Each `P`: `el`, `pc` (`.page-content`), `root`, `live`, `blocks`, `idx`, `hd` (header text), `ft` (footer text), `wm` (watermark text), `words` |
| `live` | `true` when `pc._lz == null`; unhydrated lazy pages are parsed from the stashed HTML (`pc._lz`) with `DOMParser`, so their DOM is not measurable |
| `blocks` | Text blocks per page, each `{raw, t, el, tag, pg, w}` plus `h` (visual heading level 0-3, or `H1-H6` tag) and `hTag` (real tag level) |
| `imgs` / `liveImgs` | All `<img>` (ignores watermark and resize handles) / only those on live pages, capped at **400** |
| `tables`, `links`, `lists` | All `<table>`, `<a>`, `<ul>/<ol>` |
| `title`, `hasTitle` | `#docTitle` value; `hasTitle` is false for blank or `untitled`, `untitled document`, `new document`, `document N`, `doc N` |
| `text`, `clean` | All block text joined by `\n`; `clean` = text with e-mail/URL-like tokens removed |
| `nW`, `nPages` | Word count (unicode `WORD_RE`), page count |
| `heads` | Blocks with `h > 0` |
| `prose` | Non-heading blocks, not LI/TD/TH/TR/TABLE/UL/OL, with **6+ words** |
| `proseWords`, `sents` | Words in prose; sentences from `splitSent` (3+ words each, abbreviations protected) |
| `latin`, `en` | Share of Latin letters; `en` = `latin >= .75` and `proseWords >= 100`. English-only checks return `na` otherwise |
| `live` (pages), `page0` | Live pages, capped at **80** (`LAYOUT_PAGES`); first live page |

#### Visual heading detection `headLevel(b)`

A non-`H1-H6` block counts as a heading only if: text <= 100 chars, <= 14 words, no ending `. ! ? , ; :`, not a list/table tag. It walks down up to 5 first-child levels while the child still holds >= 90% of the text, and takes the biggest font size and any bold: **>= 24 pt -> H1, >= 18 pt -> H2, >= 16 pt (or bold and >= 13.5 pt) -> H3**. Else 0.

#### Font size to pt (`fontPt`)

Only inline `style.fontSize`. `pt` as is, `px` x 0.75, `%` x 0.12, `em/rem` x 12. No inline size = 0 (ignored).

### 1. Document Basics (10 checks / 17 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Document has a title | 3 | `hasTitle` | never |
| Title is 5-80 characters long | 1 | length 5-80 | no title |
| Title is not written in all capitals | 1 | fails only if >= 6 letters and title equals its uppercase | no title |
| Title has no file-name junk | 1 | no `\ / : * ? " < > \|` and no ending `.doc/.docx/.pdf/.txt/.scd/.uscd/.htm/.html` | no title |
| Title has at least two words | 1 | 2+ words | no title |
| Title words appear in the body | 2 | at least one title word (4+ letters, not a stop word) occurs in the text | no title, under 30 words, or no distinctive title words |
| Document has real content (50+ words) | 3 | `nW >= 50` | never |
| Document is well developed (250+ words) | 2 | `nW >= 250` | never |
| Opening paragraph is substantial (15+ words) | 1 | first prose block 15+ words | no prose |
| No blank pages | 2 | no page is empty (no blocks and no `img,table,hr,svg,canvas,iframe,.fw-field,.sc-banner`); detail lists up to 5 page numbers | single page |

### 2. Watermark (3 checks / 4 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Document has a watermark | 2 | any page has watermark text | never |
| Watermark text is short (30 characters max) | 1 | first watermark <= 30 chars | no watermark |
| Watermark appears on every page | 1 | watermarked pages == `nPages` | no watermark or single page |

A watermark is optional in the real world but scored: documents without one lose 2 pts.

### 3. Images (14 checks / 22 pts incl. penalties)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Document has at least one image | 3 | `imgs.length > 0` | never (**text-only documents always lose 3 pts**) |
| All images have alt text | 2 | every image has non-empty `alt` or `aria-label` | no images |
| Alt text is meaningful | 1 | no alt text that is < 3 chars, ends in an image extension, or matches `image/img/photo/picture/screenshot` + optional digits | no images; fails outright if none has alt text |
| No broken images | 2 | every image has a source and (if live and loaded) `naturalWidth > 0` | no images |
| No single image over 3 MB | 1 | no `data:` image whose decoded size (`length x .75`) exceeds 3 MB | no images |
| Total image data is under 20 MB | 2 | summed `data:` sizes < 20 MB (detail shows MB) | no images |
| Images fit inside the page | 1 | no live image wider than its page content + 2 px | no live images |
| No tiny images (under 24 px) | 1 | no visible live image under 24 px in width or height | no visible live images |
| Images keep their proportions | 1 | displayed vs natural aspect ratio within 6% | no measurable live images |
| No duplicated images | 1 | no repeated source (sources under 40 chars ignored) | fewer than 2 images |
| Images use a common format | 1 | `data:image/` png, jpg/jpeg, webp, gif, svg+xml, avif; or URL ending in those; or `blob:`/`http(s):` | no images |
| No images pointing at local files | 2 | no source starting `file:`, `blob:` or a drive path like `C:\` | no images |
| Image density (images per page) | 3 PEN | penalty by ratio images / pages: **> 5 = -3, > 3.5 = -2, > 2.5 = -1** | no images |
| Images outnumber paragraphs | 1 PEN | -1 if `imgs > prose` | fewer than 3 images |

Note: `blob:` sources pass the format check but fail the local-files check.

### 4. Structure (18 checks / 23 pts)

`longDoc(c)` = `nW >= 120`. Checks marked *long* return `na` (`Short document`) below that.

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Has at least one heading | 3 | `heads.length > 0` | not long |
| Has a main heading | 2 | any `h === 1`, or the first block is a heading (`h > 0`) | not long |
| Heading levels never skip a step | 1 | among real `H1-H6` tags, no jump of more than +1 (H1 -> H3 fails; going back up is fine) | fewer than 2 tagged headings |
| Only one top-level heading | 1 | exactly one `h === 1` | none |
| Headings are concise (100 characters max) | 1 | no heading over 100 chars | no headings |
| Headings do not end with a full stop | 1 | no heading text ending `.` | no headings |
| Every heading has content beneath it | 1 | next block exists and is not a heading of same or higher rank | fewer than 2 headings |
| Long documents have enough headings | 2 | `heads >= ceil(nPages / 2)` | fewer than 3 pages |
| Headings are unique | 1 | no repeated heading (case-insensitive) | fewer than 2 headings |
| Opens with a heading or title line | 1 | first block is a heading, or <= 12 words not ending `. ! ?` | no content |
| Uses a list where one helps | 1 | any `ul/ol`, or a block starting with `• ▪ ◦ ‣ - * –` plus space | under 200 words |
| Lists have at least two items | 1 | no list with a single direct `li` | no lists |
| Lists are not nested deeper than 3 levels | 1 | no list with 3+ list ancestors | no lists |
| Table of contents for longer documents | 1 | text matches `table of contents` or a line `contents`, or any element with `toc` in class/id | fewer than 5 pages |
| Average paragraph is 150 words or fewer | 2 | `proseWords / prose.length <= 150` | fewer than 3 paragraphs |
| No paragraph is over 300 words | 1 | no prose block over 300 words | fewer than 3 paragraphs |
| Sections are balanced | 1 | largest heading-to-heading section <= 60% of all words | under 3 headings or under 300 words |
| Mixes content types in longer documents | 1 | at least one of table, list, image, heading exists | under 400 words |

### 5. Typography (17 checks / 21 pts)

Inline-style based (`inlineStats`): it reads `style` attributes, `<font face>`, `<b>/<strong>`, `<i>/<em>`, `<u>`, `<mark>`. Headings/`th` text is excluded from bold counting; underlined text inside `<a>` is excluded from underline counting. Percentages are of total text length.

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Uses three or fewer font families | 2 | <= 3 distinct first families (from `font-family` or `face`) | never |
| Uses six or fewer font sizes | 1 | <= 6 distinct inline `font-size` strings | never |
| Body text size is readable (9-16 pt) | 1 | first connected prose block computed size (px x 0.75) in 9-16 | no visible paragraph or size not measurable |
| Line spacing is between 1.0 and 2.0 | 1 | `#lineSpacing` 1-2 | not set |
| Line spacing is at least 1.15 | 1 | `#lineSpacing >= 1.15` | not set |
| Page margins are 1-4 cm | 1 | `#pageMargin` 1-4 | not set |
| Word spacing is not extreme | 1 | `#wordSpacing` -1 to 3 | not set |
| Uses six or fewer text colours | 1 | <= 6 distinct inline colors | never |
| Text contrast meets 4.5 : 1 | 3 | worst WCAG ratio >= 4.5 (see below) | no page visible / no text |
| No tiny text (under 9 pt) | 2 | no inline run (3+ chars) below 9 pt; detail names smallest | never |
| Bold is not overused (25% max) | 1 | bold <= 25% of text | never |
| Italics are not overused (20% max) | 1 | italic <= 20% | never |
| Underline is kept for links (5% max) | 1 | non-link underline <= 5% | never |
| ALL-CAPS words are rare (8% max) | 1 | words of 4+ letters, all A-Z, <= 8% of words | latin < 60% or under 50 words |
| Text alignment is consistent | 1 | at most 2 alignments each covering > 5% of blocks | no text |
| Highlighting is used sparingly (10% max) | 1 | `<mark>` or non-transparent background on inline elements (not TD/TH/TR/TABLE/DIV/P) <= 10% | never |
| Uses emphasis (bold or italic) at least once | 1 | any emphasis, or the document has headings | under 300 words |

**Contrast check:** background = first live page's computed background (forced to white if alpha < 0.9). Compares the page's default text color, plus every inline color covering 12+ characters, and reports the worst ratio and which color caused it. Thresholds use WCAG relative luminance.

### 6. Writing Quality (26 checks / 32 pts)

Text category: the whole group is `na` for a thin document (< 20 words). Many checks use `c.text` (block text joined with `\n`); spacing checks use each block's `raw` text (before whitespace collapse).

| Check | Pts | Passes when | Extra na |
| --- | --- | --- | --- |
| No repeated words in a row | 2 | no `word word` (2+ letters, same word twice) per block; `had had` and `that that` allowed. Detail gives first example | under 20 words |
| No double spaces between words | 1 | no block raw text matching non-space + 2 or more spaces + non-space | under 20 words |
| No space before punctuation | 1 | no letter/digit, space, then `, . ; : ! ?` followed by space or end | under 20 words |
| A space follows commas and full stops | 1 | on `clean` text (URLs/e-mails removed): no two lowercase letters + `, ; :` + letter, and no two lowercase + `.` + Capital+lowercase | under 20 words |
| No stray repeated punctuation | 1 | no `!! ?? ,, ;; ::` runs (full stop runs allowed) | none |
| Exclamation marks are used sparingly | 1 | `!` count per 100 words <= 1 | under 50 words |
| Ellipses are used sparingly | 1 | `...` or `…` count <= 3 | none |
| Quotation marks are consistent | 1 | not both straight `"` and curly `“ ”` | no quotation marks |
| Brackets and quotation marks are balanced | 1 | counts equal for `( )`, `[ ]`, `{ }`, `“ ”`; straight `"` count even. Lists which pairs are unbalanced | none |
| No duplicated paragraphs | 2 | no repeated prose block of 8+ words (case-insensitive) | fewer than 2 paragraphs |
| No duplicated sentences | 1 | no repeated sentence of 6+ words | fewer than 4 sentences |
| Paragraphs hold a sensible number of sentences | 1 | sentences / paragraphs between 1.5 and 10 | fewer than 3 paragraphs |
| No "Lorem ipsum" filler text | 2 | none of `lorem ipsum`, `dolor sit amet`, `consectetur adipiscing` | none |
| No unfilled [placeholders] or {{template}} markers | 2 | none of `[Word...]` (letter start, up to 30 chars), `{{...}}`, `<<...>>`, `%UPPER_CASE%` (3+ chars). Detail shows one example | none |
| No TODO / TBD / FIXME left in the text | 1 | none of `TODO TBD FIXME XXX WIP` (whole words, case-sensitive) | none |
| No stray "undefined" or "NaN" text | 1 | none of `undefined`, `NaN`, `[object Object]` | none |
| No visible HTML entities | 1 | none of `&amp; &nbsp; &lt; &gt; &quot; &#NN;` | none |
| No common spelling slip-ups | 2 | none of the **78-word** misspelling list (below) | Latin < 50% or under 20 words |
| No "could of / should of / would of" | 1 | none of `could/should/would/must of` | none |
| No misplaced apostrophes | 1 | none of `its'`, `your's`, `their's`, `her's`, `our's`, `hers'` | none |
| Sentences start with a capital letter | 2 | >= 90% of Latin-initial sentences start uppercase (leading quotes/brackets skipped) | Latin < 75% or under 5 sentences |
| Paragraphs start with a capital letter | 1 | <= 10% of Latin-initial paragraphs start lowercase | Latin < 75% or under 3 paragraphs |
| Paragraphs end with punctuation | 1 | >= 80% of 8+ word paragraphs end with `. ! ? : ; … ।` or a closing quote/bracket | under 3 full paragraphs |
| The word "I" is capitalised | 1 | no standalone lowercase `i` | not Latin script |
| Spacing after full stops is consistent | 1 | does not mix one-space and two-space (`a. B` vs `a.  B`) | fewer than 2 sentence breaks |
| Date formats are consistent | 1 | only one style among numeric `d/m/y`, ISO `yyyy-mm-dd`, US `Mon d, yyyy`, EU `d Mon yyyy` | fewer than 2 dates |

#### Misspelling list (`TYPO_SET`, 78 words)

teh, recieve, recieved, definately, seperate, occured, occurence, untill, wich, alot, thier, adress, accomodate, begining, beleive, calender, enviroment, goverment, independant, neccessary, necesary, occassion, publically, refered, succesful, sucessful, tommorow, truely, wierd, freind, foriegn, grammer, harrass, immediatly, knowlege, liason, millenium, noticable, persistant, posession, priviledge, reccomend, recomend, relevent, tendancy, tounge, vaccum, writting, existance, arguement, accross, agressive, apparant, basicly, collegue, comming, concious, dissapoint, embarass, excercise, familar, gaurd, happend, hieght, intresting, lenght, maintainance, mispell, neice, occuring, oppurtunity, paralel, peice, rythm, speach, strenght, suprise, usefull.

### 7. Readability (23 checks / 25 pts)

All 23 are written with the helper `rd(label, pts, minSentences, fn)`. Before each runs, `needEn(c, n)` returns `na` unless **`c.en`** (Latin letters >= 75% **and** 100+ prose words). Message: `Needs mostly Latin-script text` or `Needs 100+ words of prose`. If a minimum sentence count is set and not met: `Needs N+ sentences`. Computed once per run by `stats(c)`.

#### Formulas (`stats`)

`W` = words in prose blocks, `S` = sentences, `syl(w)` = syllable estimate (0 for no letters, 1 for words <= 3 letters; strips trailing `es/ed/e`, leading `y`, counts vowel groups of 1-2). `complex` = words with 3+ syllables, `chars` = letters only.

| Index | Formula |
| --- | --- |
| Flesch reading ease | `206.835 - 1.015(W/S) - 84.6(syl/W)` |
| Flesch-Kincaid grade | `0.39(W/S) + 11.8(syl/W) - 15.59` |
| Gunning Fog | `0.4((W/S) + 100(complex/W))` |
| Coleman-Liau | `0.0588(chars/W x 100) - 0.296(S/W x 100) - 15.8` |
| ARI | `4.71(chars/W) + 0.5(W/S) - 21.43` |

#### Word classes (case-insensitive)

| Class | Matches |
| --- | --- |
| Filler | very really just quite basically actually literally simply totally definitely extremely honestly truly absolutely essentially |
| Hedge | maybe perhaps might somewhat seems apparently probably possibly presumably arguably, plus phrases `sort of`, `kind of` |
| Vague | stuff somehow whatever somewhat something anything thing(s), plus phrases `a lot`, `etc` |
| Adverb | word of 5+ letters ending `-ly` |
| Long word | more than 12 letters |
| Transition (per sentence) | however therefore moreover furthermore additionally consequently meanwhile for example/instance in addition as a result in contrast similarly finally firstly secondly thus hence nevertheless otherwise likewise in conclusion on the other hand because although while |
| Passive (per sentence) | `is/are/was/were/been/being/be/am` + optional `-ly` word + a `-ed` word or one of made done given shown taken known seen built written found held kept left paid sold told brought chosen driven spoken |
| Jargon | synergy/synergies, paradigm, circle back, low-hanging fruit, think outside the box, move the needle, touch base, deep dive, game changer, win-win, bleeding edge, leverage(s/d), ideate, best of breed |
| Wordy phrase | in order to, due to the fact that, at this point in time, each and every, for the purpose of, in the event that, with regard to, a large number of, it is important to note that, needless to say, in spite of the fact that |

#### Checks

| Check | Pts | Min sentences | Passes when |
| --- | --- | --- | --- |
| Average sentence is 25 words or fewer | 2 | 3 | mean <= 25 |
| Few very long sentences | 1 | 5 | sentences over 35 words are <= 10% |
| Sentence length varies | 1 | 8 | standard deviation of sentence length >= 4 |
| Flesch reading ease is 45 or higher | 2 | 3 | score >= 45 |
| Flesch-Kincaid grade is 12 or lower | 1 | 3 | grade <= 12 |
| Gunning Fog index is 14 or lower | 1 | 3 | index <= 14 |
| Coleman-Liau index is 14 or lower | 1 | 3 | index <= 14 |
| Automated Readability Index is 14 or lower | 1 | 3 | index <= 14 |
| Vocabulary is varied | 1 | - | root type-token ratio (unique words / sqrt N, first 3,000 words) >= 6 |
| Words are not overly long | 1 | - | average letters per word <= 6.2 |
| Few very long words | 1 | - | words over 12 letters <= 4% |
| Passive voice is limited | 1 | 5 | passive sentences <= 25% |
| Adverbs are limited | 1 | - | `-ly` words <= 5% |
| Filler words are limited | 1 | - | <= 2% |
| Hedging words are limited | 1 | - | <= 2% |
| Vague words are limited | 1 | - | <= 1.5% |
| Business jargon is avoided | 1 | - | <= 1 buzzword |
| Wordy phrases are avoided | 1 | - | <= 2 phrases |
| Transition words connect the ideas | 1 | 10 | sentences with a transition >= 8% |
| Sentences do not all start the same way | 1 | 8 | no run of 4 sentences with the same first word, and most common opener <= 30% |
| Few sentences start with And / But / So | 1 | 8 | <= 10% |
| Content words are not repeated within a few words | 1 | - | words of 5+ letters (not stop words) repeating within the next 6 words: <= 8 per 1,000 words |
| No phrase is repeated over and over | 1 | - | no 3-word phrase (first 20,000 words, skipping all-stop-word trigrams) appears 5+ times |

### 8. Proofing (3 checks / 7 pts)

Depends on the Assistive Writing object `AW`; `awOn()` is `typeof AW !== 'undefined'`. Off settings make the check `na` (not a failure). Proofing is a text category (thin documents -> all `na`).

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Spelling matches the dictionary (2% unknown max) | 3 | of words matching `/^[a-z]{3,}$/` (lowercase 3+ letters only), unknown to `AW.dictionary` <= 2% | `AW` missing, dictionary not loaded (`Turn on Spell Check to load the dictionary`), or under 30 such words |
| No offensive words flagged | 2 | zero `.offensive-word` elements in `#editorArea` | Avoid Offensive Content off (neither `AW.offensiveEnabled` nor `#awOffensive` checked) |
| No spelling or grammar underlines pending | 2 | zero `.spell-error,.grammar-error` elements | neither `AW.spellCheck` nor `#awGrammarCheck` on |

### 9. Links (6 checks / 8 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Links have valid targets | 2 | no `<a>` whose `href` is empty, `#` or `javascript:` | no links |
| Links use HTTPS | 1 | no `http:` (non-secure) web link | no `http(s):` links |
| Link text is descriptive | 1 | no link text under 3 chars, equal to `click here / here / link / this / read more / more / url`, or a raw URL over 70 chars | no links |
| No bare web addresses in plain text | 1 | `https?://` occurrences in text <= links whose text is itself a URL | no URLs in text |
| Email links are well formed | 1 | every `mailto:` matches `mailto:x@y.z` | no mailto links |
| Link density (links per 100 words) | 2 PEN | penalty by links/100 words: **> 6 = -2, > 4 = -1** | under 100 words or no links |

### 10. Tables (7 checks / 9 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Tables have header cells | 2 | each table has a `<th>`, or its first row is entirely bold | no tables (a table with no rows fails) |
| Tables have few empty cells (25% max) | 1 | for tables with 4+ cells, empty cells (no text, no img) <= 25% | no tables |
| Tables fit inside the page | 2 | live table width <= page content width + 2 px | no visible tables |
| Table rows have consistent column counts | 1 | sum of `colSpan` is equal across all rows | no tables |
| Table borders are visible | 1 | live: first cell computed `border-top-style` not `none` or `border` attribute > 0; unhydrated: inline `border`/`border-top` present or `border` attribute | no tables |
| No completely empty tables | 1 | every table has text or an image | no tables |
| Tables have 10 columns or fewer | 1 | first row column span total <= 10 | no tables |

### 11. Page Layout (9 checks / 11 pts)

Layout checks only measure **live** pages (capped at 80). `hasLetters(s)` = at least 2 letters.

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Page numbers are switched on | 2 | `S.pageNumbering.enabled` | single page |
| A header is present | 1 | at least one page header with letters | single page |
| A footer is present | 1 | at least one page footer with letters | single page |
| Header and footer text are brief (120 characters) | 1 | no header or footer text over 120 chars | no header/footer text |
| Content stays inside the page | 2 | no live page with `scrollHeight > clientHeight + 4`; detail lists up to 5 page numbers | no visible pages |
| No heading stranded at the bottom of a page | 1 | no page whose last block is a heading while a following page has content | single page |
| Pages are reasonably filled (40% on average) | 1 | average of (lowest content bottom / page height, capped at 1) over live pages **except the last** >= 40% | fewer than 2 such pages (`Needs 3+ visible pages`) |
| Words per page are between 100 and 900 | 1 | `nW / nPages` in 100-900 | single page, or images >= pages (image-led) |
| Page background is print-friendly (light) | 1 | page background luminance >= 0.6; transparent or alpha < 0.9 always passes | no visible page |

### 12. Accessibility (2 checks / 2 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Document language is declared | 1 | `<html lang>` non-empty (detail shows the code) | never |
| Text is not almost entirely justified | 1 | justified blocks <= 80% of aligned blocks | under 5 text blocks |

Contrast, alt text and heading order are scored under Typography, Images and Structure.

### 13. Privacy & Safety (7 checks / 13 pts, all PEN)

Every check here is a penalty: it never adds to the maximum, it only subtracts its full points on a hit. The report names the finding type but **never echoes the matched data** (`PRIV`). Text category: `na` on thin documents.

| Check | Penalty | Fires when |
| --- | --- | --- |
| No payment-card numbers | 3 | a 13-19 digit run (spaces/dashes allowed) that is not all one repeated digit and passes the **Luhn** test (`luhn(d)`) |
| No national-ID-style numbers | 2 | pattern `NNN-NN-NNNN` |
| No API keys or secrets | 3 | `sk-` + 20+ alphanumerics, `AKIA` + 16 uppercase/digits, `ghp_` + 30+, `AIza` + 30+, `xoxa-/xoxb-/xoxp-` + 10+, or a `-----BEGIN ... PRIVATE KEY-----` header |
| No visible passwords | 2 | `password`, `passwd`, `pwd` or `passcode` followed by `:` or `=` and a value |
| No local file-system paths | 1 | `C:\Users`, `\Documents`, `\Windows`, `\Program...` or `/home/name/`, `/Users/name/` |
| No insecure (http) image sources | 1 | any image source starting `http:` (na with no images) |
| Email addresses are not over-exposed (5 max) | 1 | more than 5 e-mail addresses |

### 14. Cleanliness (5 checks / 5 pts)

| Check | Pts | Passes when |
| --- | --- | --- |
| No long runs of empty lines | 1 | no page has 4+ consecutive empty top-level elements (empty = no text and no img/table/hr/svg/canvas/iframe/form-field/banner; the watermark and header/footer areas are not counted) |
| No indenting with spaces | 1 | at most 2 blocks starting with 4+ spaces/nbsp before text |
| No lines drawn with characters | 1 | no block containing 6+ of `_ = ~ * -` in a row (markdown table separator lines like `\|---\|` excluded) |
| No stray control or replacement characters | 1 | none of `U+FFFD` or control characters `U+0000-0008, 000B, 000C, 000E-001F` |
| Emoji are used in moderation | 1 | `Extended_Pictographic` count <= `max(5, words / 50)` |

### Totals check

| Category | Checks | Pts (all) | Penalty-only pts |
| --- | --- | --- | --- |
| Document Basics | 10 | 17 | 0 |
| Watermark | 3 | 4 | 0 |
| Images | 14 | 22 | 4 |
| Structure | 18 | 23 | 0 |
| Typography | 17 | 21 | 0 |
| Writing Quality | 26 | 32 | 0 |
| Readability | 23 | 25 | 0 |
| Proofing | 3 | 7 | 0 |
| Links | 6 | 8 | 2 |
| Tables | 7 | 9 | 0 |
| Page Layout | 9 | 11 | 0 |
| Accessibility | 2 | 2 | 0 |
| Privacy & Safety | 7 | 13 | 13 |
| Cleanliness | 5 | 5 | 0 |
| **Total** | **150** | **199** | **19** |

Maximum scorable points = 199 - 19 = **180** (before `na` removals).

Continues at line 32763 (next: [[Source 21|Sugarcane-Editor-Source-21-View-Mocks-Slides-Mode]]).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
