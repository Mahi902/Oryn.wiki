# Source 09: .scd and .uscd Formats, TXT/Image Export, Page Sizes, Lazy Pages (lines 21000-22500)

## Rest of the native PDF engine (21000-21384)

Continuation of `exportPDFNative`: `safeStr(s)` replaces control characters `\x00-\x08 \x0b \x0c \x0e-\x1f \x7f` with spaces; `getWordFragments(textNode, start, end)` measures each word's rect (via `topAt`) so wrapped text lands at the right line; `drawWords(node)`, `drawBgAndBorder(el, cs)` (backgrounds and borders), `walk(node)` (DOM traversal).

## `.scd` export (`exportSCDWithOpts`)

Plain **JSON** (pretty-printed, 2 spaces), MIME `application/x-sugarcane-document`, filename `safeFile(getTitle()) + '.scd'`.

1. `lazyHydrateAll(false)`; gate `_scGate('exportSCDWithOpts')`.
2. `data = collectData()`.
3. `data.meta.lockImages` = checkbox `#scdLockImages`.
4. If `#scdGlobalFonts` is checked and fonts were uploaded: `data.embeddedFonts = { name: {type:'file', data} }`.
5. Every `<img>` in every page's HTML is re-encoded with `compressImgToDataUrl(src, EXP.scdQuality/100)`.
6. Syncs the autosave cache (`DOC._lastJson`, `DOC._lastTitle`), `DOC.schedule()` so Recents matches the file.
7. Toast `Exported as .scd`; errors `Export failed: <msg>`.

Top-level keys seen across the code: `title`, `settings`, `pages[]`, `headers[]`, `footers[]`, `embeddedFonts`, `importedFontLinks`, `meta` (`exportedAt`, `version` (`3.1`), `app` (`Sugarcane Editor`), `pageCount`, `lastLoaded` = `APP_BUILD`, `lockImages`).

## `.uscd` (Ultra Compressed Sugarcane Document)

Binary container, exported by `exportUSCD()`, imported by `handleUSCDImport(file)`. MIME `application/x-sugarcane-uscd`.

```
"USCD" | fmtVer(1 byte) | flags(1 byte; bit0 = deflate) | crc32(4) | rawLen(4) | payload
```

`fmtVer` (byte 4) selects the codec: `1` plain/deflate JSON, `>=4` context-mixing `CM2`, older CM versions use `CM`. Decoder: `decode(buf, onStage)`.

Payload = UTF-8 JSON of a **packed** document:
- Short keys from the **append-only** lists `SK` (settings with defaults, e.g. `margin '2'`, `bgColor '#ffffff'`, `spacing '1.5'`, `wmFontSize '72'`, `pnPosition 'top-center'`...), `META`, and `TOP` (`title:'t'`, `settings:'s'`, `embeddedFonts:'ef'`, `importedFontLinks:'fl'`, `meta:'m'`). Order must never change or old files break.
- Settings equal to their default are omitted. Unknown keys are kept with a `~` prefix.
- Repeated strings are replaced by a single private-use Unicode character (U+E000-U+F8FF); real occurrences of those characters and of `\0 \2 \3` are escaped with `U+E000` (`esc`).
- Embedded data URLs (`data:<mime>;base64,...`) are lifted out into a blob table (`pack` / `extract`), referenced in text as `\u0002<id base36>\u0003`; identical blobs are deduplicated by `mime|b64`.
- Decoding reverses it (`unpack`, `decStr`, `deserialize`).

Compression (v3+): context-mixing on the text part (about 25% smaller than deflate), deflate on already-compressed binary blobs (`isP`: png, jpeg, webp, gif, avif, heic, woff, video, audio, zip, mp4, webm). `CM`/`CM2` are tiny **integer-only** context mixers (orders 1-4 and 6, word model, match model, mixer, two APMs), so output is deterministic across browsers. The encoder decompresses and checks `crc32` for texts under 6 MB before accepting CM output. Progress labels shown in `#uscdExpLbl` (`Squeezing...`, `Unsqueezing...`), toast reports KB and percent saved.

Helpers: `crc32(b)`, `b64ToBytes`, `bytesToB64`, `tokenize`, `streamBytes(bytes, Ctor, fmt)` (CompressionStream/DecompressionStream), `u32`, `serialize(o, blobs)`, `headLen(raw)`, `_uscdProgUI(label, pct)`, `J0(d)` (pretty JSON).

`handleUSCDImport(file)` shows a details table (`row(k, v)`, sizes via `kb`: MB if >= 1,048,576 bytes) before loading.

## TXT / Markdown / image export

| Function | Does |
| --- | --- |
| `exportTXTWithOpts()` | `EXP.txtFmt === 'md'`: each `.page-content` through `htmlToMarkdown(el)`, joined by `\n\n---\n\n`, `.md`, `text/markdown;charset=utf-8`. Else `exportTXT()` |
| `htmlToMarkdown(el)` / `processNode` | Basic HTML to Markdown converter |
| `exportImgWithOpts()` | Format `EXP.jpgFmt` (`jpg`, `png`, `webp`), bundle option `#jpgBundle` (zip). Quality 1 for png, else **0.92**. Honors `S.exportPageFilter`. Each page cloned off-screen and rendered with `html2canvas(scale:3, useCORS, allowTaint, background #fff)`; clone always removed in `finally`. Files named `<title>_page<N>.<ext>`. With `S.exportSilent` the result is stored in `S.lastImgExport = {blobs, bundle, ext, title}` instead of downloading (used by converters) |

## Page sizes (`PG_*`)

Each `.page` stores its own size in CSS vars `--pg-w` and `--pg-h` (cm) plus `data-pg-key`. No vars = A4 portrait.

| Key | Label | w x h (cm) |
| --- | --- | --- |
| `a3` | A3 | 29.7 x 42 |
| `a4` | A4 | 21 x 29.7 |
| `a5` | A5 | 14.8 x 21 |
| `a6` | A6 | 10.5 x 14.8 |
| `b5` | B5 | 17.6 x 25 |
| `letter` | Letter | 21.59 x 27.94 |
| `legal` | Legal | 21.59 x 35.56 |
| `tabloid` | Tabloid | 27.94 x 43.18 |
| `executive` | Executive | 18.41 x 26.67 |
| `custom` | Custom | 5-100 each (clamped; orientation derived from w vs h) |

`PG_PX = 37.7953` px per cm. Scaling/ruler settings object: `unit` (`cm|mm|inch|px`), `interval` (default 1), `rulerSize` (28 px).

| Function | Does |
| --- | --- |
| `pgOf(el)` | Read a page's size record `{key, orient, w, h}` |
| `pgPdfFormat(d)` | jsPDF format `[short*10, long*10]` mm |
| `pgCompute(key, orient, cw, ch)` | Normalize; unknown key falls back to `a4` |
| `pgApplyEl(el, d)` | Write vars (A4 portrait removes them) |
| `pgInherit(page, ref)` | New pages copy the previous page's size |
| `pgAllPages()`, `pgTargets()` | All pages / selected targets |
| `pgLabel(d)` | `W x H cm` for custom, else size label |
| `pgRuns(onlyCustomised)`, `pgSummaryText()`, `pgItems()` | Group consecutive same-size pages for the list |
| `pgThumb(w, h)` | Mini thumbnail |
| `pgFilter(q)`, `pgRenderList()`, `pgSelect(id)`, `pgRenderActive()`, `pgRefreshUI()`, `pgAfter()` | Page-size panel UI (`PGUI = {sel, q}`) |
| `setPageSize(key, orient, cw, ch)` | Apply to targets |
| `pgApplyChosen()`, `pgResetRange(from, to)` | Apply/reset |
| `togglePageSizeExpand()` | Sidebar section |
| `togglePageScaling(enabled)` | Shows `#scaleOptions` (rulers) |

## Lazy pages (`LAZY`)

Large documents only keep pages near the viewport populated; other pages stay in the DOM as empty shells, so find, save, export, collab and undo still see every page.

| Field | Meaning |
| --- | --- |
| `enabled`, `manual` | On/off; `manual` = user flipped the switch |
| `threshold` | **50** pages: auto-enabled above this |
| `near` / `keep` | Sets of `.page-content` currently loaded / protected from unloading |
| `pinned` | All pages loaded for export/find (Load all) |
| `total`, `pend`, `totalBytes`, `pendBytes`, `queue`, `_qi`, `_gen`, `_pumping` | Background hydration progress |
| `_pageH` | Page pitch (first page height + 20) |
| `rulerIO`, `panelIO`, `viewIO`, `keepIO` | IntersectionObservers: rulers only near viewport, thumbnails when scrolled into view, hydration, keep-alive |

Other optimizations listed in the source: page indicator uses O(1) math, word count deferred to idle time.

| Function | Does |
| --- | --- |
| `pageCount()` | Count of `:scope > .page-outer` |
| `_lazyStatus(auto)` | Updates card: `lzSub` ("auto-enabled - loads as you scroll" / "all pages pinned for export/find"), `lzNear`, `lzMB` (`loaded / total`), button text `Load all` or `Unload far` |
| `_lazyCardBtn()` | Toggles pin |
| `_lazyDrawMap()` | Canvas page map; click scrolls to `idx * pageH` |
| `_lazyStatusSoon()` | Debounce 150 ms |
| `_lazyCheck(pc)` | True if lazy off, view not ready, or page is in `near` (used by overflow check) |
| `_lazyWirePc(pc)` | Observe a page |
| `_lazyHydrate(pc)` | Restore `pc.innerHTML` from stash `pc._lz` |
| `_lazyUnload(pc)` | Stash HTML in `pc._lz`, empty the node, image handling for locked sources (`_lockSrcs`) |
| `_lazyTrim()` / `_lazyTrimSoon(ms)` | Unload everything not kept (default 600 ms) |
| `lazyUnpin()`, `lazyHydrateAll(toast)` | Release / load everything (**called before find, replace, every export**) |
| `_lazyDone(toast)`, `_lazyPump()` | Background loading in idle callbacks (`requestIdleCallback`, timeout 300 ms, else 16 ms) |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
