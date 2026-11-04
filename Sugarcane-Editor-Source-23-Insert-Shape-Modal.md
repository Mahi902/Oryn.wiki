# Source 23: Insert Shape Modal and Link Redirect Interceptor (lines 33778-34111)

Modal markup `shapeMdl` is at line 7820 (summary: [[Math, Shapes, Signature, Find and Page Navigation|Sugarcane-Editor-Navigation-and-Find-Tools]]). This page is the runtime code. Previous: [[Source 22|Sugarcane-Editor-Source-22-inkTrace-Engine]].

## Shape library `SHAPE_DATA` (30 shapes, 5 categories)

Each entry: `{id, l (label), vb (SVG viewBox), fn(stroke, fill, sw) -> SVG markup}`. Shapes are inset by half the stroke width (`h(sw) = sw / 2`) so the outline is never clipped.

| Category | id -> label (viewBox) |
| --- | --- |
| Basic | `rect` Rectangle (96x64), `rect-r` Rounded Rect (96x64, rx 12), `circle` Circle (96x96), `ellipse` Ellipse (96x64), `square` Square (80x80), `diamond` Diamond (96x96) |
| Polygons | `tri-up` Triangle ↑, `tri-dn` Triangle ↓, `penta` Pentagon, `hex` Hexagon, `oct` Octagon (all 96x96), `para` Parallelogram (96x64) |
| Arrows | `arr-r` Arrow →, `arr-l` Arrow ←, `arr-u` Arrow ↑, `arr-d` Arrow ↓, `chev-r` Chevron → (all 96x96), `arr-lr` ← → Double (96x80) |
| Stars | `star4`, `star5`, `star6`, `star8` (Star N), `badge` Badge (12 points), `burst` Burst (16 points); all 96x96 |
| Callouts | `speech-r` Speech → (100x90), `speech-d` Speech ↓ (96x86), `thought` Thought (96x90, ellipse plus trailing circles), `banner` Banner (96x68), `tag` Tag (84x96, with hole), `plaque` Plaque (96x96) |

## Geometry helpers

| Helper | Does |
| --- | --- |
| `h(x)` | `x / 2` |
| `_pp(n, r, cx, cy, a0)` | Regular n-gon points: radius `r`, center, start angle `a0`. Pentagon starts at -90 deg (point up), hexagon at 0, octagon at -22.5 deg |
| `_sp(n, ro, ri, cx, cy, a0)` | Star with `2n` points alternating outer radius `ro` and inner radius `ri` |

Star parameters (outer radius is `44 - sw/2`, center 48,48):

| Shape | Points | Inner radius | Start angle |
| --- | --- | --- | --- |
| star4 | 4 | 18 | -45 deg |
| star5 | 5 | 20 | -90 deg |
| star6 | 6 | 22 | -90 deg |
| star8 | 8 | 24 | -22.5 deg |
| badge | 12 | 34 | -15 deg |
| burst | 16 | 28 | 0 |

| Converter | Does |
| --- | --- |
| `_shapeToSvgString(sh, stroke, fill, sw)` | Full `<svg xmlns viewBox>` string |
| `_shapeToDataUrl(...)` | `data:image/svg+xml;base64,` of that string (UTF-8 safe via `unescape(encodeURIComponent())`) |

## Modal state

`_shapeId` (selected id), `_shapeStrokeNone`, `_shapeFillNone`, `_shapeSavedRange` (caret), `_shapeTargetPage` (`.page-content` to insert into).

## `openShapeModal()`

1. Target page = `S.currentContextPage`'s `.page-content`, else `.page-content:focus`, else first `#editorArea .page-content`.
2. Saves the caret range **only if it lies inside the target page**.
3. Resets: no shape picked, stroke/fill "none" off, both swatches opacity 1, preview placeholder `Select a shape`, label `No shape selected`, search empty, **Insert button disabled**.
4. Builds category tabs (once) and shows the **first category (Basic)**. `SCFlow.togglePreview('shapeMdl', false)` if present. `openMdl('shapeMdl')`. `closeShapeModal()` = `closeMdl`.

## Selection, search, preview

| Function | Does |
| --- | --- |
| `_buildShapeCatTabs()` | One `.shape-cat-tab` button per category; skipped if tabs already exist. Clicking clears the search box and shows that category |
| `_buildShapeGrid(cat)` | Marks the active tab, renders the category |
| `_renderShapeCells(list)` | Grid of buttons (SVG thumbnail + label, `title` = label). Empty list shows `No matching shapes`. Click selects, enables Insert, refreshes preview |
| `shapeSearch(q)` | Case-insensitive substring over **label and id across all categories**; deactivates all tabs. Empty query returns to the active (or first) category |
| `_shapeStyleNow()` | `stroke` = `none` or `#shapeStrokeInp` (default `#1976d2`); `fill` = `none` or `#shapeFillInp` (default `#e3f2fd`); `sw` = 0 if stroke none else **2** |
| `shapeSizeSync(v, fromRange)` | Keeps number box and range slider in sync; slider clamps to **16-600**, fallback 120 |
| `updateShapePreview()` | Re-renders every grid thumbnail with the chosen colors, then the large preview `<img>` (width = `min(size, 230)` px) and label `<name> · <size> px` |
| `toggleShapeStrokeNone()` / `toggleShapeFillNone()` | Toggle the "none" state: button `.active`, label shown, swatch opacity 0.3, preview refreshed |

Stroke width is fixed at 2; there is no width control in this modal.

## `insertShape()`

Does nothing if no shape is selected. Size clamps to 16-600 (default 120). Shapes are inserted as **square images** (width = height = size).

1. Closes the modal.
2. Builds the SVG data URL, loads it into an `Image`.
3. **Rasterizes to PNG at 3x** (`size * 3`) on a transparent canvas. Reason (from code comment): html2canvas skips SVG data-URL images, plain PNG data URLs export fine.
4. `makeImg(png)` then: `alt` = shape label, `data-shape-id` = id, `width/height = size px`, `max-width:none`, `cursor:move`, `display:inline-block`, `vertical-align:middle`.
5. Next animation frame: if a caret was saved, restores it, deletes the selection, inserts the image and places the caret after it; otherwise appends to the target page. Toast `Shape inserted`.
6. **Fallback** if rasterizing fails: inserts the SVG data-URL image directly (same size/style, no `data-shape-id`, always appended, no toast).

Because `data-shape-id` is on the image, shapes are excluded from the image navigator and get their own popups (see [[Source 04|Sugarcane-Editor-Source-04-Fancy-Fonts-Snippets-Popups-Hold-Navigators]] and [[Source 05|Sugarcane-Editor-Source-05-Navigators-Lists-Context-Menu-Font-Size-HR-Banner]]).

## Redirection preview interceptor

Global capture-phase `click` listener (runs before other handlers).

| Constant | Value |
| --- | --- |
| `REDIR.enabled` | `true` (default) |
| `REDIR_BASE` | `https://mahi902.github.io/Oryn/red.html` |

Rules, in order:

1. Ignores clicks that are not on an `a[href]`.
2. Ignores empty hrefs, `javascript...`, `#`, or any href starting with `#` (in-page anchors).
3. Ignores links **outside** `.page-content`, `.page-header-area`, `.page-footer-area`.
4. Otherwise `preventDefault` + `stopPropagation`, `dest = _normalizeUrl(href)`:
   - `data-no-redir="true"` on the link -> opens `dest` directly in a new tab.
   - `REDIR.enabled` -> opens `red.html#to=<encodeURIComponent(dest)>`.
   - else opens `dest` directly.
5. All opens use `_blank` with `noopener,noreferrer`.

`_normalizeUrl(u)` (line 18297): empty stays empty; keeps URLs starting `http://`, `https://`, `ftp://`, `mailto://`, `tel://` (case-insensitive, **requires `://`**); `//host` becomes `https://host`; anything else gets `https://` prepended. So a plain `mailto:name@x.com` href is treated as a web address and becomes `https://mailto:name@x.com`.

Next in the file: the converter tool script (line 34112), continuing in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
