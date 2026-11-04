# Source 22: inkTrace Engine (lines 33379-33777)

inkTrace redraws each page as a pen animation: it rasterizes the page, finds the "ink" pixels, then walks them with a depth-first crawl and paints each step. Summary: [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]]. Mock selection and the `IT` reset values are in [[Source 21|Sugarcane-Editor-Source-21-View-Mocks-Slides-Mode]].

## State object `IT` (defined at line 32770)

| Field | Meaning |
| --- | --- |
| `running`, `paused`, `animId` | Animation loop flags and `requestAnimationFrame` id |
| `pages` | `[{canvas, imgData}]` captured pages |
| `renderedCanvases` | Finished per-page snapshots for the gallery |
| `grid` | `Uint8Array` W x H, 1 = ink pixel |
| `visited` | `Uint8Array` W x H, 1 = already drawn/claimed |
| `imgData` | RGBA of the current page (native res) |
| `W`, `H` | Native page canvas size |
| `totalBlack`, `drawn` | Ink pixel count and drawn count (drives progress) |
| `taskStack` | DFS stack of `{path: [points]}` |
| `penX`, `penY`, `lastFrameTime` | Smoothed pen position, last frame time |
| `ctx`, `offCanvas` | Native-resolution drawing surface (white-filled, round cap/join) |
| `overlayCanvas`, `overlayCtx` | Full-window display canvas `#inkTraceCanvas` |
| `displayScale`, `ox`, `oy` | Fit scale of offCanvas onto overlay and centering offsets |
| `speed` 8, `penSize` 1.5, `threshold` 128 | Defaults (Source 21 resets them on every launch) |
| `dynamicColor`, `dynamicSize`, `showPen` | true by default |

## `inkTraceLaunch()` (capture)

1. No `#editorArea .page` -> toast `No pages to trace` (error).
2. Toast `Preparing inkTrace…`.
3. Saves zoom, sets `S.zoom = 100`, `applyZoom()`, `hideRulersForExport()`, waits 120 ms.
4. Per page: **clones** the `.page`, positions it at `left:-9999px`, appends to `body`, waits 80 ms, rasterizes with `h2c` at **scale 3** (`useCORS`, `allowTaint`, white background), encodes to **JPEG quality 0.95**, decodes it back into a canvas, reads `getImageData`. The JPEG round-trip matches the JPG exporter so fonts and compression look identical to an exported JPG.
5. A failed page logs `inkTrace capture failed page N` and is skipped. The clone is **always removed** in `finally` (otherwise later `.page` queries such as word count would double count).
6. Restores zoom (`applyZoom`) and rulers (`restoreRulersAfterExport`).
7. No pages captured -> toast `Could not capture pages`.
8. Sizes `#inkTraceCanvas` to the window, opens `#inkTraceOverlay`, shows `#inkTraceFab`, hides `#inkTraceOpenEditorWrap`, `_itSyncPanel()`, starts page 0.

## `_itStartPage(idx)`

- `idx >= pages.length` -> `_itDone()`.
- Builds the ink grid: pixel is ink when luminance `0.299R + 0.587G + 0.114B < threshold`. Counts `totalBlack`.
- Creates the native `offCanvas` filled white; `lineCap` and `lineJoin` round.
- Fit: `ds = min(overlayW / W, overlayH / H)`; `ox`, `oy` center it (rounded).
- Clears overlay to white, resets `taskStack`, `running = true`, `paused = false`.
- `_itFindStart()` scans row by row for the first unvisited ink pixel. **No ink on the page -> skips straight to the next page.**
- Marks the start visited, pushes `{path:[start]}`, positions the pen, starts `requestAnimationFrame(_itTick)`.

## Traversal

| Function | Does |
| --- | --- |
| `_DIRS8` | 8 neighbors, order: right, left, down, up, then 4 diagonals |
| `_itNeighbors(x,y)` | In-bounds, ink, unvisited neighbors, **sorted by pixel index** (`y*W+x`) so the walk is deterministic |
| `_itFindStart()` | First unvisited ink pixel in raster order |

Each tick step, on the top task's last point:

| Neighbors | Action |
| --- | --- |
| 0 | Pop the task (backtrack) |
| 1 | Draw it, append to path |
| 2+ | For every neighbor except the first: mark visited, push a new task `[cur, branch]` and draw `cur -> branch`. Then draw `cur -> first` and continue the current path with it |

When the stack empties it looks for a new start (a new disconnected stroke). When none remain: `running = false`, final blit, `_itSnapshotPage()`, then **500 ms** later starts the next page.

## Drawing

| Piece | Does |
| --- | --- |
| `_itColor(x,y)` | `dynamicColor` on: the page pixel's own `rgb(r,g,b)`; off: `#1a1a2e` |
| `_itDensity(x,y)` | Ink share in an 11 x 11 window (r = 5). **Recomputed only every 32nd call**, otherwise returns the cached value |
| `_itMarkDraw(from,to)` | Skips visited targets. Marks visited, `drawn++`. Size = `penSize`; with `dynamicSize`: `clamp(penSize * (0.55 + density * 1.3), 0.4, penSize * 2)`. Draws a line from `from + 0.5` to `to + 0.5` at native resolution, alpha 1 |
| `BLIT_EVERY` | **120** steps between offCanvas -> overlay copies (performance at high speed) |
| `_itBlit()` | Clears overlay, draws offCanvas at `ox, oy` scaled by `displayScale` |

## `_itTick(now)`

- Stops if not running or paused.
- `dt = min(now - lastFrameTime, 50)`; **steps this frame = max(1, round(speed * dt / 16))**. So `speed` is roughly pixels per 16 ms frame.
- Blits when `_blitCount >= 120`.
- Pen tip `#inkTracePenTip`: eased toward the last path point by factor **0.25** per frame (`left/top` in px), class `visible`.
- Progress `#inkTraceProgressFill` width = `drawn / totalBlack` (capped 100%, 100% for a blank page).

## Finish and gallery

- `_itSnapshotPage()` copies `offCanvas` into `renderedCanvases`.
- `_itDone()`: stops, fills in a missing last snapshot, hides pen tip, progress 100%, then after **350 ms** closes the overlay, hides the FAB and panel, opens the gallery.
- `_itShowGallery()`: `#inkTraceGallery`, subtitle `N page(s) traced`. Each page is a canvas thumbnail (max width `min(540, window - 48)`) labeled `Page N`. **Clicking a thumbnail opens the full native-resolution PNG blob in a new tab.** Toast `inkTrace complete ✓`.
- `inkTraceGalleryClose()` removes the `open` class.

## Floating panel (`#inkTracePanel`, opened by `#inkTraceFab`)

| Function | Does |
| --- | --- |
| `toggleInkTracePanel()` | Open: `display:flex`, then two nested `requestAnimationFrame`s add `.open` (so the CSS transition runs). Close: remove `.open`, set `display:none` after **280 ms** unless reopened |
| `_itSyncPanel()` | Copies `IT.speed` / `IT.penSize` into sliders `#itPanelSpeed`, `#itPanelPen` and labels `#itPanelSpeedVal`, `#itPanelPenVal` (called on launch) |
| `itPanelApply()` | Reads sliders live: `IT.speed = parseInt`, `IT.penSize = parseFloat`. Takes effect on the next frame mid-trace |
| Outside click | Clicking outside `#inkTracePanel` and `#inkTraceFab` closes the panel (same 280 ms hide) |

Threshold, dynamic color, dynamic size and show-pen have no panel control; they only change through `IT` (defaults reset at launch).

## Pause / Resume

`inkTracePauseResume()` on button `#itPauseBtn`:

| State | Action |
| --- | --- |
| Pause | `paused = true`, `cancelAnimationFrame`, button becomes `Resume inkTrace` with `play_arrow` icon, class `itp-btn resume` |
| Resume | `paused = false`, label back to `Pause inkTrace` with `pause` icon (`itp-btn pause`), `lastFrameTime = now`, restarts `_itTick` |

## Close

`inkTraceClose()`: `running = false`, `paused = false`, cancels the frame, removes `.open` from overlay and gallery, hides the FAB, closes and hides the panel, hides pen tip, toast `inkTrace closed`. Pages already traced are discarded (the gallery is closed too).

Next: [[Source 23: Insert Shape Modal|Sugarcane-Editor-Source-23-Insert-Shape-Modal]] (line 33778).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
