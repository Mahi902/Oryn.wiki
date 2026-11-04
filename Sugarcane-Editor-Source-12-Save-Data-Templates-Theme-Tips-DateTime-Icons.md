# Source 12: Save Data, Load, Template Links, Theme, Tips, Toasts, Date/Time, Icon Library (lines 24800-26300)

## `collectData()` - the `.scd` payload

Returns one object. Every setting is read from its control with a default, so missing controls never break saving.

| Key | Contents (control id, default) |
| --- | --- |
| `title` | `getTitle()` |
| `settings.margin*` | `pageMargin`, `marginTop`, `marginBottom`, `marginLeft`, `marginRight` (all `'2'`), `allowMarginOverride` (`MG.allowOverride`, default true) |
| background | `bgType` (`solid`), `bgColor` (`#ffffff`), `bgColor2` (`#e3f0ff`), `angle` from `gradientAngle` (`135`) |
| typography | `spacing` from `lineSpacing` (`1.5`), `font` (`S.font` or `Default`), `zoom`, `wordSpacing` (`0`) |
| watermark | `watermark` text, `wmColor` (`#000000`), `wmFontSize` (`72`), `wmPosition` (`center`), `wmBold`, `wmFont` |
| page numbers | `pnEnabled`, `pnPages`, `pnStart` (`1`), `pnPosition` (`top-center`), `pnFormats` (array copy), `pnSize` (`11`), `pnColor` (`#888888`), `pnHighlight` (`#ffffff`) |
| custom margins | `customMarginsEnabled`, `activeMargins` (each `{id,name,color,pages,source,svg}`), `customMargins` |
| ruler / pages | `scalingEnabled`, `lazyPagesEnabled`, `lazyPagesManual`, `scaleUnit` (`cm`), `scaleInterval` (`1`), `scaleRulerSize` (`28`) |
| assistive writing | `awSpellCheck`, `awWordPred`, `awSentPred`, `awAutoAssist`, `awGrammarCheck`, `awOffensive`, `awPlaceholder` (all default false) |
| misc | `editorMode` (`VW.mode`, default `editing`), `latexCustomColor` (`#1976d2`), `lockedImageSrcs`, `redirPreview` (default true) |
| `pages` | Each `.page-content` innerHTML, or its stashed `_lz` string if the page is still lazy |
| `headers`, `footers` | innerHTML of each header/footer area |
| `pageSizes` | Per page: `0` for default A4 (21 x 29.7), else `[key, w, h]` |
| `embeddedFonts` | `{name: {type:'file', data: dataURL}}` from `S.fonts`; omitted when empty |
| `importedFontLinks` | From `getImportedFontLinks()`; omitted when empty |
| `meta` | `exportedAt` (ISO), `version: '3.1'`, `app: 'Sugarcane Editor'`, `pageCount`, `lastLoaded: APP_BUILD` |

Selectors are scoped to `#editorArea`. Unscoped queries would also catch page-manager thumbnails and orphaned export clones and duplicate pages in the file.

## Legacy position migration

`migrateLegacyAbsPositions(data)`: free-floating items (dragged images, form fields) used to store `left/top` relative to `.page`; since `MIGRATION_BUILD` they are relative to `.page-content`. Files without `meta.lastLoaded >= MIGRATION_BUILD` are shifted by the content inset (header, margins). Must run after `loadData()` renders and before the next `collectData()`.

## `loadData(data)` / `_loadDataCore(data)`

Order matters:

1. Reset any in-progress multi-snippet selection (old wrappers are about to be discarded).
2. Restore embedded fonts first: inject `@font-face` into `<head>` and register with the `FontFace` API.
3. Restore imported online font links the same way the "load a font" UI does: add to `_fcLoadedOnlineFonts`, call `addFcFontOption`, persist `localStorage['sc_loaded_online_fonts']`. (Bug fix: restoring used to only inject the `<link>`, so the next autosave silently dropped the font.)
4. Restore settings with helpers `set(id,val)` / `chk(id,val)` (skip missing controls and `undefined`/`null` values): margins, background, typography, watermark, page numbering, custom margins, ruler/scaling, assistive writing (only if the `AW` object exists), editor mode, LaTeX color.
5. Background and page numbers applied after all pages exist.
6. Every font used in the document is checked and auto-loaded if missing (covers old files).
7. Autosave triggered (~200 ms later) so restored settings persist, e.g. after a version restore.
8. Per-image locks restored from `lockedImageSrcs`; the legacy global lock flag is still honored.

`resetPages()`: removes every `.page-outer` except the first, removes bare `.page` elements, re-creates one `.page-outer` if page 1 was deleted, and clears page 1 via DOM-order accessors (no hard-coded ids).

## Template sharing (URL hash)

| Function / hash | Does |
| --- | --- |
| `shareTemplate(mode)` | `btoa(unescape(encodeURIComponent(JSON)))` of `collectData()` into `#TMP=<b64>`. URL over 8000 chars warns `Warning: link may be too large for some browsers`. `mode 'open'` opens a tab; otherwise copies (`Link copied!` / `Could not copy link`) |
| `getTemplateLinks()` | Returns `{edit: base#TMP=..., view: base#VIEW=...}` |
| `refreshSpecialBtns()` | Rewrites every anchor containing `#TMP=` or `#VIEW=` in page content, headers and footers to the current document state. Called before export/print. No-op if none exist |
| `loadTemplateFromHash()` | `#TMP=` decodes and loads after 300 ms, clears the hash with `history.replaceState`, toast `Template loaded!` (failure: `Failed to load template`). `#VIEW=<payload>`: an `http(s)://` payload is fetched like `#SRC=<url>` but forced read-only; otherwise decoded like `#TMP=`, then `setEditorMode('viewing')`, toast `Opened in viewing mode`. Title falls back `data.title` then `data.meta.title` then `Untitled Document`. Also handles `#OPENLOCAL=`, `#SRC=<url>` and Drive-stamped opens (identity stamped before `loadData`; a Viewer's save is rejected by Drive with 403) |

## Theme

`initTheme()`: dark state from cookie `toolsuite_theme` (`dark`/`light`, path `/`, 1 year, `SameSite=Lax`). Toggles `dark` on `body` and `html`. If `SCTheme.verified()` the button becomes a **Theme panel** (`brush` icon) and opens `SCTheme.open()` instead of toggling. `window._scThemeIcon()` re-syncs icon and title.

## Tips

`TIPS` is an 11-entry array shown by `initTips()` (skipped in `converter-mode`). Shown 1.5 s after load until finished; **Got it** on the last tip writes `localStorage['sc-tips-v3']='1'` and removes the box after 350 ms. `window.tipNav(dir)` steps; progress bar width = `(idx+1)/TIPS.length`; Prev hidden on tip 1.

## Toast and utilities

| Function | Does |
| --- | --- |
| `showToast(msg, type='info', ms)` | Types `success` (check_circle), `error` (error), `info` (info); `warning` maps to `info`. Max 3 stacked (oldest removed). Lifetime `ms` or 3300 ms, fade 350 ms. Message is HTML-escaped |
| `getTitle()` | `#docTitle` value or `Untitled` |
| `safeFile(n)` | Replaces `< > " / \ | ? *` with `_`, whitespace runs with `_`, truncates to 80 chars |
| `esc(s)` | Escapes `& < > "` |
| `delay(ms)` | Promise timeout |
| `dlBlob(blob, name)` | Download helper |

## Insert Time / Date

`DT_FORMATS` groups: 12-Hour Time, 24-Hour Time, Extra Time, Day-Month-Year, Month-Day-Year, Year-Month-Day (ISO), Week, Ordinal, Full Date-Time, With Timezone, Named Weekdays, Machine Formats, Weird Formats.

`formatDateWithPattern(pattern, now)`:

| Token | Output |
| --- | --- |
| `EEEE` / `EEE` | Weekday long / short |
| `MMMM` / `MMM` / `MM` / `M` | Month name / short / padded / plain |
| `yyyy`, `YYYY` / `yy` | Year / 2-digit |
| `dd` / `d` | Day padded / plain |
| `HH` / `H`, `hh` / `h` | 24-hour, 12-hour |
| `mm`, `ss`, `SSS` | Minutes, seconds, milliseconds (3 digits) |
| `A` / `a` | `AM`/`PM` / `am`/`pm` |
| `Z` / `z` | `+HH:MM` offset; `ZZ` = `+HHMM` |
| `G` | `AD` |
| `ww` | Week number (Jan 1 based) |
| `e` | Day of week 0-6 (Sun=0) |
| `DDD` / `DDDD` | Day of year padded to 3 / 4 |
| `'text'` | Literal (extracted first, restored last) |

Special patterns bypass tokens: `Unix timestamp seconds`, `Unix timestamp ms`, `ISO 8601` (`toISOString`), `RFC 3339` (`YYYY-MM-DD HH:mm:ss+00:00`). `openDateTimeModal()`, `renderDtList(query)`, `dtFilter(q)`, `insertDateTime()` drive the modal; selection kept in `dtSelectedFmt`.

## Icon library

`ICON_LIBS` (names loaded from each repo's file tree on GitHub):

| Prefix | Label | Repo | Dir |
| --- | --- | --- | --- |
| `bi` | Bootstrap | `twbs/icons` (main) | `icons/` |
| `tabler` | Tabler | `tabler/tabler-icons` (main) | `icons/outline/` |
| `ph` | Phosphor | `phosphor-icons/core` (main) | `assets/regular/` |
| `lucide` | Lucide | `lucide-icons/lucide` (main) | `icons/` |
| `heroicons` | Heroicons | `tailwindlabs/heroicons` (master) | `src/24/outline/` |
| `radix-icons` | Radix | `radix-ui/icons` (master) | `packages/radix-icons/icons/` |

`material-symbols` is special: the repo is too large for a recursive tree, so it uses the GitHub Contents API on `symbols/web` only.

State: `iconLibState[prefix]` (`allNames, filtered, loaded, loading, error, renderOffset, rawUrl(name)`), `iconSvgCache` (url to normalized SVG), `activeIconTab` (default `recents`), `iconSelected` (`{source:'custom'|'recent'|prefix, name, raw}`), `iconColorMode` (`solid`).

| Function | Does |
| --- | --- |
| `openIconModal()` / `switchIconTab(tab)` | Tabs: recents, search, custom SVG, one per library |
| `ensureLibLoaded(prefix)` | Deduplicated by `_libLoadPromises`. Tries saved copy first (no network, no API quota), then GitHub |
| `iconDbOpen/Get/Put` | IndexedDB `sc_icon_cache` v1 persists name lists |
| `iconRawUrlBuilder`, `githubHttpError`, `fetchIconNamesFromGitHub(prefix)` | Pure fetch of `git/trees/<branch>?recursive=1`; retries the other common default branch on failure; returns `{names, branch}` with no UI/state side effects |
| `applyLibData`, `showIconLibError`, `loadIconLibrary`, `reloadIconLibrary` | Apply, error + Retry, reload button |
| `showLibraryGrid`, `iconLibFilter`, `renderLibraryGrid`, `iconAppendBatch`, `iconObsCallback`, `lazyLoadIconThumb` | Virtual grid: names rendered in batches, thumbnails fetched when scrolled into view (`IntersectionObserver` `_iconGridObs`); one failed icon never breaks the grid |
| `fetchIconSvg(url)`, `normalizeSvgColor(svg)` | Fetch SVG; swap fixed fills/strokes for `currentColor` so styling works |
| `selectLibraryIcon(prefix, name, el)` | Select and preview |
| `getRecentIcons()` / `saveRecentIcon(entry)` | `localStorage['sc_recent_icons']` JSON list |
| Search tab | `setIconSearchSource`, `toggleIconSearchProvider`, `iconSearchDebounced`, `runIconSearch` (token `_iconSearchToken` discards stale runs; Recents always included; providers only searched once a query exists), `renderIconSearchGrid`, `iconSearchAppendBatch`, `iconSearchObsCallback`, `selectSearchResult` |
| `previewCustomSvg()` | Paste-your-own SVG tab |
| Style panel | `openIconStylePanel`, `setIconColorMode(mode, silent)` (solid/gradient), `angleToGradCoords(deg)` (`(deg-90)` rad to x/y coords), `applyIconColor(rawSvg)`, `updateIconStylePreview()` |
| `insertSelectedIcon()` | Restores the saved caret via `saveRange`/`restoreRange`/`insertAtCursor`, so the icon lands on the page where the cursor was |
| `focusActivePageContent()` | Focuses the active page's content area |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
