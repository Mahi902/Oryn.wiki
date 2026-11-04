# Quality Check Catalog

All **150 checks** of the Quality Report, with points, trigger conditions and `na` rules. Engine, scoring math and UI: [[Source 20: Quality Report Engine|Sugarcane-Editor-Source-20-Quality-Report-Engine]]. Code range: `sceditor.html` lines 31960-32763.

Columns: **Pts** = max points. **PEN** = penalty check (can only subtract, never adds to max). **na when** = condition that removes the check from the maximum.

## Context object `c` (what checks read)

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

### Visual heading detection `headLevel(b)`

A non-`H1-H6` block counts as a heading only if: text <= 100 chars, <= 14 words, no ending `. ! ? , ; :`, not a list/table tag. It walks down up to 5 first-child levels while the child still holds >= 90% of the text, and takes the biggest font size and any bold: **>= 24 pt -> H1, >= 18 pt -> H2, >= 16 pt (or bold and >= 13.5 pt) -> H3**. Else 0.

### Font size to pt (`fontPt`)

Only inline `style.fontSize`. `pt` as is, `px` x 0.75, `%` x 0.12, `em/rem` x 12. No inline size = 0 (ignored).

## 1. Document Basics (10 checks / 17 pts)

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

## 2. Watermark (3 checks / 4 pts)

| Check | Pts | Passes when | na when |
| --- | --- | --- | --- |
| Document has a watermark | 2 | any page has watermark text | never |
| Watermark text is short (30 characters max) | 1 | first watermark <= 30 chars | no watermark |
| Watermark appears on every page | 1 | watermarked pages == `nPages` | no watermark or single page |

A watermark is optional in the real world but scored: documents without one lose 2 pts.

## 3. Images (14 checks / 22 pts incl. penalties)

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

## 4. Structure (18 checks / 23 pts)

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

## 5. Typography (17 checks / 21 pts)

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

## 6. Writing Quality (26 checks / 32 pts)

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

### Misspelling list (`TYPO_SET`, 78 words)

teh, recieve, recieved, definately, seperate, occured, occurence, untill, wich, alot, thier, adress, accomodate, begining, beleive, calender, enviroment, goverment, independant, neccessary, necesary, occassion, publically, refered, succesful, sucessful, tommorow, truely, wierd, freind, foriegn, grammer, harrass, immediatly, knowlege, liason, millenium, noticable, persistant, posession, priviledge, reccomend, recomend, relevent, tendancy, tounge, vaccum, writting, existance, arguement, accross, agressive, apparant, basicly, collegue, comming, concious, dissapoint, embarass, excercise, familar, gaurd, happend, hieght, intresting, lenght, maintainance, mispell, neice, occuring, oppurtunity, paralel, peice, rythm, speach, strenght, suprise, usefull.

Back: [[Sugarcane Editor|Sugarcane-Editor]] | [[Source 20|Sugarcane-Editor-Source-20-Quality-Report-Engine]]
