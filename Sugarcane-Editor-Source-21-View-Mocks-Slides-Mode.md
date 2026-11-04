# Source 21: View Mocks and Slides Mode (lines 32768-33377)

Feature summary is on [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]]. inkTrace (the other presentation mock, state object `IT` at 32770) continues at line 33379 in the next source page.

## Mock selection

| Piece | Does |
| --- | --- |
| `_selectedMock` | Default `'inktrace'` |
| `selectViewMock(id)` | Marks the matching card `.selected`: ids `mockCard<Id>` and `vpMockCard<Id>` (first letter capitalized) |
| `presentMock()` | Called from the eye (view) panel. `inktrace`: **resets** `IT` to speed 8, pen size 1.5, threshold 128, show pen on, dynamic color on, dynamic size on, then `inkTraceLaunch()`. `slides`: `slidesLaunch()` |

`IT` defaults (before launch): `running/paused false`, `speed 8`, `penSize 1.5`, `threshold 128`, `dynamicColor true`, `dynamicSize true`, `showPen true`, `pages[]` of `{canvas, imgData}`, `renderedCanvases[]`, `currentPage 0`; per-page buffers `grid` (Uint8Array, 1 = ink pixel), `imgData` (RGBA of the rasterized page), `visited`, `totalBlack`, `drawn`, `taskStack`, pen position, off-screen canvas plus overlay canvas with `displayScale` and `ox/oy` centering offsets.

## `SLD` state

`pages` (PNG data URLs), `cur`, `tool` (`null`, `marker`, `highlighter`, `laser`, `eraser`), `zoomLevel 1`.

| Tool | Defaults |
| --- | --- |
| `marker` | `#e53935`, size 5, opacity 1.0 |
| `highlighter` | `#FFD600`, size 24, opacity 0.35 |
| `laser` | color `red` |
| `play` | mode `click`, interval 5 s, `active false` |

Also: `undoStacks` / `redoStacks` (per page index), `laserTrails`, `laserRaf`, `laserHue`, `playTimer`, `holdTimeout`, `progressRaf`, `progressStart`, `thumbsCollapsed`, `thumbsInitDone`.

## Launch and close

`slidesLaunch()`:

1. No `#editorArea .page`: toast `No pages to present`.
2. Toast `Preparing Slides…`; zoom forced to 100% (restored after), rulers hidden via `hideRulersForExport`, 150 ms settle.
3. Each page is cloned off-screen (`left:-9999px`), resize/selection handles stripped, 60 ms wait, rasterized with `h2c` at scale 2 on white, stored as PNG. A page that fails to render is stored as an empty string (shows blank, does not abort). The clone is always detached in `finally` so later unscoped page queries (including the `.scd` exporter) never double-count it.
4. Resets `cur`, undo/redo stacks, tool and zoom; opens `#slidesOverlay`; builds thumbs, shows page 0, initializes the draw canvas. Toast `Slides ready — N page(s)`.

`slidesClose()`: closes overlay, cancels play, cancels laser animation, clears tool options and FAB panel, empties `SLD.pages` and tool.

## Navigation

| Function | Does |
| --- | --- |
| `slidesBuildThumbs()` | Thumbnail strip `#slidesThumbs`, each with number badge |
| `slidesShowPage(idx)` | Bounds-checked; updates active thumb (scrolls into view), `#slidesPageCanvas` source, `#slidesPageInfo` as `N/total`, restores that page's annotations |
| `slidesNav(dir)` | Ignores out-of-range; in timer play mode resets the progress bar |
| `slidesToggleThumbs()` | Collapse/expand strip (`thumbsCollapsed`) |
| `_slidesInitCanvas()`, `_slidesResizeCanvases()` | Size the draw and laser canvases; resize listener |

## Annotation canvas (`#slidesDrawCanvas`)

- Annotations are **per page** and stored as **snapshot stacks of data URLs**, not strokes. `_slidesSaveSnapshot()` pushes `toDataURL()` and clears that page's redo stack.
- `_slidesRestoreCanvas(idx)` clears and redraws the top snapshot.
- `slidesUndo()`: needs at least 2 snapshots; with exactly 1 it moves it to redo and blanks the canvas; with none it does nothing. `slidesRedo()` pops redo back. `slidesClearCanvas()` saves a snapshot, clears, saves again (so Undo restores the drawing).
- Pointer handlers `_sldCanvasPos`, `_sldDown`, `_sldMove`, `_sldUp`, `_sldLeave` (leaving the canvas with the eraser ends the stroke and saves a snapshot).
- `_sldDrawLine(x1,y1,x2,y2)`: round caps/joins, `globalAlpha = tool.opacity`, width `tool.size`, color `tool.color` (highlighter relies on the 0.35 alpha).
- `_sldErase(x, y)`: `destination-out` circle, **radius 20**.

## Laser

- `_sldLaserMoveDot(e)` moves `#slidesLaserDot` to the pointer with a glowing shadow (`color + 88` alpha).
- Trail points live **800 ms**; `_sldLaserTick` redraws them each frame with alpha `(1 - age)^1.5`, width 4, and stops the animation loop when no points remain.
- `_laserColor()`: `black #111`, `white #fff`, `green #4caf50`, `rainbow` (hue +10 degrees per call), default `#f44336`.
- `dc_setMode()` switches canvas cursor classes (`drawing`, `erasing`, `laser-mode`).

## Tool UI

`slidesSetTool(tool)`, `_sldBuildOpts(tool)`, `_sldPreviewUpdate()`, `_sldSwatches(colors, current, onChange)`, `slidesToggleFabPanel()`, `slidesFabZoom(level, btn)` (zoom levels from the floating panel). Clicking outside `#slidesFabPanel`/`#slidesFab` closes the panel; clicking outside the tool options (not on a tool or the play button) closes them unless the play menu is showing.

## Slideshow play modes

`slidesPlayMenu()` toggles a "Slideshow" options panel (`data-mode="play"`), deselects any tool, and offers three modes via chips (`_sldChipSel`, `_sldPlayExtra`):

| Mode | Behavior |
| --- | --- |
| `click` | Toast `Click ▶ or tap Next to advance`; the play button itself advances one slide per press |
| `hold` | Toast `Hold ▶ for 5 seconds to advance`; holding the button for **5 s** triggers `slidesNav(1)`; releasing or cancel clears the timer |
| `timer` | Interval slider (default 5 s). `_slidesProgressReset/Run` fill `#slidesProgressFill` over the interval with a linear CSS transition; after the interval it advances and restarts. On the last slide it stops with toast `Slideshow complete` |

`slidesStartPlay()` closes the panel, cancels any running play, sets `SLD.play.active`, marks `#sldsPlayBtn` `.playing`. `slidesCancelPlay()` clears all timers, hides the progress bar and restores the button's click handler to `slidesPlayMenu`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
