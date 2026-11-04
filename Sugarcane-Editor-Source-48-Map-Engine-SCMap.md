# Source 48: Map Engine (`scmap-js`): Tiles, Pins, Search, Insert (lines 44086-44397)

Follows [[Source 47|Sugarcane-Editor-Source-47-Format-Painter]]. Dialog controls are listed in [[Insert Dialogs|Sugarcane-Editor-Insert-Dialogs]]; this is the engine. No Leaflet or API keys: a hand-written Web Mercator renderer on a `<canvas>`, baked into a PNG/JPEG image on insert.

## Tile providers and styles

`PROV` (each `{u: URL template, a: attribution, max: max zoom}`): Esri `esrist` (World Street, 19), `esritopo` (19), `esrigray` (Light Gray, 16), `esridark` (Dark Gray, 16), `esrisat` (World Imagery, 19); `osm` (tile.openstreetmap.org, 19); CARTO `voyager`, `light`, `dark` (19, `{s}` = `abcd[(x+y)%4]`).

Each **map style** is an ordered fallback chain; the first provider that answers wins:

| Style | Chain | Max zoom |
| --- | --- | --- |
| `osm` (Standard) | esrist, osm, voyager | 19 |
| `voyager` (Topo) | esritopo, voyager, esrist, osm | 19 |
| `light` | esrigray, light, esrist, osm | 16 |
| `dark` | esridark, dark, esrisat | 16 |
| `sat` | esrisat, esrist, osm | 19 |

**Provider health**: `provFail(p)` counts load errors; at **6 failures** the provider is `dead` for **90 s** (`provOk`). A tile request filters the chain to providers supporting that zoom, prefers live ones (falls back to the full chain if all are dead), and walks it on `onerror`. Images use `crossOrigin='anonymous'` and `referrerPolicy='strict-origin-when-cross-origin'` so the canvas stays exportable.

**Tile cache** `Map` keyed `style/z/x/y`; a failed tile is retried after **20 s**; when over **700** entries the oldest **200** are dropped. `pending` counts in-flight tiles.

## State `M`

`{lat:20, lon:10, z:2, w:720, h:480, style:'osm', pins:[], sel:-1, tool:'pan', labels:true, link:true, prov:'google'}`. Pin = `{lat, lon, label, color}`. `COLORS = ['#e53935','#1e88e5','#43a047','#fb8c00','#8e24aa','#212121']`; new pins cycle through them. Zoom is fractional, clamped `1..maxZ()` of the style.

## Projection and drawing

- `proj(lat, lon, z)` / `unproj(x, y, z)`: spherical Mercator on a `256 * 2^z` world; latitude clamped to +/-85.0511.
- `draw(g, exporting)`: background `#e6eaee` (dark `#1d1f24`); integer tile zoom `tz = floor(z)`, scale `2^(z - tz)`; draws every visible tile (horizontal wrap with modulo, vertical out-of-range skipped) rounded and over-sized by 1 px to avoid seams; then pins, labels, attribution.
- `pinH()` = `max(28, round(min(w,h)/12))`. `drawPin`: teardrop path with shadow, white 2 px outline, white center dot; the **selected** pin (not when exporting) gets a translucent blue halo. `drawLabel`: white rounded pill with 600-weight text to the right of the pin (flips left if it would exit the canvas).
- **Attribution** is mandatory and always drawn: unique credits of the providers actually used for visible tiles, joined with ` · `, on a translucent white strip at the bottom-right (font `max(10, min(w,h)/48)`).
- `sched()` coalesces redraws via `requestAnimationFrame` and updates `#mpStatus`: `Loading map…` while tiles are pending, else `Drag to move · scroll or pinch to zoom`.

## View helpers

`zoomAt(px, py, z)` keeps the point under the cursor fixed. `pan(dx, dy)`. `fitBounds(s, n, w, e)` picks the zoom so the box fills ~80% of the canvas (max 16, min 2). `layout()`: preview width = stage width - 16; max height = 30% of the window on small/portrait screens, else 50% (cap 520); `dispScale = min(aw/w, ah/h, 1)` scales the canvas via CSS only (real canvas stays `w x h`). `setSize(w,h)`: each clamped **200-2000**, syncs `#mpW`/`#mpH` and highlights the matching `[data-mpsz="WxH"]` preset.

## Interaction (pointer events with capture)

- Hit test `pinAt`: pin body +/-6 px horizontally, from 6 px above its height to 6 px below its tip; later pins win.
- **Press on a pin** selects it and drags it (coordinates recomputed through `unproj`); **press on map** pans (after a **4 px** threshold, otherwise it is a click). A click on the map in **pin tool** adds a pin at that point; in pan tool it deselects.
- **Two pointers** = pinch zoom around their midpoint (`z + log2(distance ratio)`). Wheel zoom: `-deltaY * 0.0025` (non-passive). Double-click zooms in one level unless it hit a pin.
- Tools `#mpToolPan` / `#mpToolPin` (pin tool adds class `pin` = pin cursor). Zoom buttons `#mpZin` / `#mpZout` round to whole levels.
- Pin panel `#mpPinPanel`: label input (live), 6 color swatches `#mpSw`, delete `#mpPinDel`.

## Search (`doSearch`, `#mpSearch`, Enter or `#mpSearchBtn`)

- Input matching `lat, lon` (comma, semicolon or space; |lat| <= 90, |lon| <= 180) jumps there at zoom 15 and adds a pin, no network.
- Otherwise **geocoders tried in order**, first non-empty result wins: **Nominatim** (`nominatim.openstreetmap.org`, 6 results, browser language), **Photon** (`photon.komoot.io`, lang `en/de/fr/it` else `en`), **Open-Meteo geocoding**. Each request has an **8 s** abort timeout. Messages: `Searching…`, `No places found. Try a different spelling or add the city.`, `Search is unavailable right now (check your connection). You can still paste coordinates like 23.81, 90.41.`
- Picking a result: centers it, fits its bounding box if larger than 0.0005 deg else zoom 16, and adds a pin labeled with the first comma-part (40 chars) unless a pin already sits within 1e-5 deg.

## Locate (`#mpLocate`)

Checks `navigator.geolocation`, secure context (`Location needs a secure (https) page`), then the permission state (denied -> instructions to allow Location in the address bar). `getCurrentPosition` (low accuracy, **20 s** timeout, **60 s** max age); success centers at zoom 15 and adds a pin; errors: code 1 blocked, 3 `Finding your location timed out. Try again.`, else `Your location is unavailable right now.`

## Pin links and export

- `pinURL(prov, lat, lon, label)`: `apple` -> `maps.apple.com/?ll=..&q=..`; `osm` -> `openstreetmap.org/?mlat=&mlon=#map=17/..`; `geo` (Phone default) -> `geo:lat,lon?q=lat,lon(label)`; default (`google`) -> `google.com/maps/search/?api=1&query=lat,lon`. Coordinates to 6 decimals. `geo:` links open through a temporary anchor click; others `window.open(..., '_blank', 'noopener,noreferrer')`.
- **Clickable pins on a flat image**: `apply(img)` stores on the `<img>`: `data-map-state` (full JSON: view, size, style, pins, labels, link, prov) for re-editing, and, when `link` is on and pins exist, `data-img-onclick="map"` plus `data-map-pins` = per-pin hit boxes in **fractions of the image** `{x, y, hw, hh, u}` (`hw = pinH*0.36 + 6`, `hh = pinH + 6`). It clears `imgLink` / `imgRedir`. With link off the pins data is removed and a `map` click action reset to `none`. `alt` = `Map: <first pin label>` or `Map`.
- `window.scMapImgClick(img, e)`: reads the click point (touch or mouse) as a fraction of the image, finds the pin whose box contains it, and opens its URL; otherwise selects the image (`pickImg`) unless in viewing mode.
- `window.scMapExportAnchors(img)`: returns `[{href, l, t, w, h}]` in percent for exporters (PDF/HTML) to recreate pin links.

## Insert / edit

`buildImage()` renders with `exporting=true` (no selection halo): **JPEG 0.92** for satellite, **PNG** otherwise; a tainted canvas gives `Could not render the map image (a tile provider blocked it). Try another style.` New map: restores the saved range, `makeImg`, width = `M.w` px, `insertAtCursor`. Edit (`editImg`, found via `data-map-state`): replaces `src` and width in place. Saves `sc_map_last` `{lat, lon, z, style, w, h, prov}`; `scheduleAutoSave()`. Title/primary read `Insert Map` / `Edit Map` / `Update Map`.

`openMapModal(img)` (idempotent `init()` on first call): resets pins/tool; state comes from the image (edit) else `sc_map_last` else the defaults; only **edit** restores pins, labels and link flags (a new map starts with labels and link on). Sets chips (`#mpStyle`, `#mpProv`), toggles `#mpLabels`, `#mpLink` (turning link off dims the provider chips via `.mp-off`), closes the preview (`SCFlow.togglePreview`), opens `mapMdl`, then `setSize` after 60 ms. `window.scMapEditing()` returns the image being edited (used by `SCModal`, Source 41).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
