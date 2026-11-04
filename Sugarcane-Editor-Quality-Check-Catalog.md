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

Back: [[Sugarcane Editor|Sugarcane-Editor]] | [[Source 20|Sugarcane-Editor-Source-20-Quality-Report-Engine]]
