# Source 50: Photo Editor Engine (`ped-js`) (lines 44783-45208)

Follows [[Source 49|Sugarcane-Editor-Source-49-Add-Page-Hold-Menu-Universal-History]]. Tab and control lists are in [[Text Box, Photo Editor, Forms|Sugarcane-Editor-Text-Box-Photo-Editor-and-Forms]] (modal `pedMdl`); this page documents the engine behind them. Everything is canvas-based and client-side.

Header: a full canvas editor stacked on the image modal; **Apply** bakes the result into `_croppedImgData`.

## State `PED`

| Field | Meaning |
| --- | --- |
| `open`, `built` | Modal visible; UI built once (`pedBuild`) |
| `base` | The **working canvas** (committed pixels) |
| `orig` | Pristine copy for Reset and hold-to-compare |
| `hist` / `redo` | Canvas snapshot stacks (max **30** history entries, oldest dropped) |
| `adj` | Non-destructive adjustment values (not yet baked) |
| `tool` | `adjust`, `filters`, `effects`, `transform`, `draw`, `shapes`, `text` |
| `zoom`, `fit` | View zoom (slider) and fit-to-frame scale |
| `crop` | `{x,y,w,h}` in image pixels while on Transform |
| `ratio` | Crop aspect (0 = free) |
| `drag`, `stroke` | Pointer gesture; live brush stroke layer `{cv, alpha, mode}` |
| `showOrig`, `hover`, `raf` | Hold-to-compare, cursor position for previews, render queue |
| `fmt`, `q` | Export format (default `image/png`) and quality (90) |
| `o` | Tool options: brush (`brush`, size 24, opacity 100, `#e53935`), shape (`rect`, line 6, `#e53935`, fill off `#ffeb3b`, opacity 100), text (`Your text`, Arial, 48, bold, white, outline 4 black), `lock` (keep ratio), `frame` 20 `#ffffff`, `ang` 0 |

`PED_DEF` adjustments, all default 0: `bri con sat exp hue tmp tnt blr vig gry sep inv`. `PED_FILTER_OK` = the browser supports `CanvasRenderingContext2D.filter`; when false a per-pixel fallback runs and the blur brush is unavailable (`Blur brush is not supported in this browser`).

Icons come from `PED_IC` / `PED_MAP`: custom inline stroke SVGs replacing Material Symbols names (`pedIc`). UI helpers `pedRow`, `pedOptRow`, `pedChipRow`, `pedColor`, `pedSec`, `pedBtn` emit the SCF markup (Source 41); slider ids are `ped_<key>` (adjustments) and `pedo_<key>` (tool options), color inputs `pedc_<key>`.

## Opening, applying, cancelling

- `pedOpen()`: source = `_croppedImgData` or `S.imgData`, else toast `Choose an image first`. Loads via `_imgLoadEl`; **downscales so the longest side is <= 4096 px**; reads one pixel to detect a **tainted canvas** (`This image is protected by its site and cannot be edited`). Initializes `orig`, `base`, history, zoom 1 (`100%`), resets adjustments, closes the SCFlow preview, opens `pedMdl` with `{stack:true}` (stacked over the image modal), selects Adjust, and after **90 ms** lays out, renders, builds preset thumbs and syncs size fields.
- `pedCancel()`: if there are edits (history > 1 or non-default adjustments) asks `confirm('Discard your edits?')`.
- `pedApply()`: `pedCommit()` (bake pending adjustments); no edits -> just close; else `pedExport()` -> `_croppedImgData`, refreshes the image preview (`imgSetPreview`, `imgCtrlPreview`), shows the note `Edits applied — they are baked in when you insert.`, toast `Edits applied`. Export: PNG directly; other formats are drawn onto a **white background** first (JPEG has no alpha) at quality `q/100`. Format chips (`pedPick(...,'fmt')`) show the quality row `#pedQRow` only for non-PNG.
- **Reset**: `#pedResetBtn` is hold-to-confirm (**3 s**, fill animation) -> `pedResetAll()` (restores `orig`, clears history, toast `All edits reset`). Undo/redo buttons `#pedUndo` / `#pedRedo`; keyboard **Ctrl/Cmd+Z**, **Ctrl/Cmd+Shift+Z**, **Ctrl/Cmd+Y** while open (not in text/number fields; stops propagation so Universal History does not also fire).

## Two kinds of change

1. **Adjustments** (`adj`): non-destructive, rendered live on top of `base`. Switching to any tool other than Adjust/Filters **commits** them (`pedCommit` draws adjustments into a new canvas and pushes history).
2. **Pixel edits** (rotate, flip, crop, resize, frame, effects, draw, shapes, text): modify `base` and `pedPush()` a snapshot.

`pedUndo()`: if adjustments are non-default, undo first just resets them; otherwise pops history (needs >= 2). `pedBtns()` enables Undo when history > 1 or adjustments exist.

## Adjustment math (`pedDrawAdj`)

- Brightness factor `bri = (1 + bri/100) * 2^(exp/100)` (exposure in stops). With filter support one CSS filter chain is applied: `brightness()`, `contrast(1+con/100)`, `saturate(1+sat/100)`, optional `hue-rotate(deg)`, `blur(blr * max(w,h)/1000 px)` (blur scales with image size), `grayscale()`, `sepia()`, `invert(100%)`.
- **Fallback** (`pedPixelAdj`): per pixel brightness, contrast around 128, saturation via luma (`.299/.587/.114`), grayscale and sepia mixes, invert, clamped.
- Then three **overlays** with `source-atop`: **Temperature** (warm `rgba(255,150,30)` / cool `rgba(40,140,255)`, alpha `|tmp|/100 * 0.3`), **Tint** (magenta `rgba(255,50,200)` / green `rgba(50,220,90)`, alpha `* 0.25`), **Vignette** (radial gradient from 25% of the short side to the corner, black alpha `vig/100 * 0.9`).
- `pedRender()`: clears, draws `orig` if hold-to-compare (`#pedBefore` pointerdown), else `pedDrawAdj` plus the in-progress brush stroke layer. Renders coalesce through `pedQueue` (rAF).

Slider ranges: brightness/exposure/contrast/saturation/temperature/tint -100..100, hue -180..180, grayscale/sepia/vignette 0..100, blur 0..20. Value labels get `°` (hue) or `%` (gry/sep/vig).

## Presets (14, `PED_PRE`) -> sets adjustment sliders

| Name | Values |
| --- | --- |
| Original | none |
| B&W | gry 100, con 10 |
| Sepia | sep 85, con 5 |
| Vivid | sat 45, con 15 |
| Warm | tmp 55, sat 10, bri 3 |
| Cool | tmp -55, sat 5 |
| Fade | con -25, bri 10, sat -20 |
| Noir | gry 100, con 45, bri -8, vig 55 |
| Vintage | sep 45, con -10, tmp 25, vig 35, sat -15 |
| Dramatic | con 40, sat -15, vig 45, bri -5 |
| Bright | bri 22, con 8 |
| Sunset | tmp 70, tnt 20, sat 25 |
| Cyber | hue -60, sat 50, con 15 |
| Invert | inv 1 |

`pedPresetThumbs()` renders each preset on a **76 px** thumbnail of the current image (rebuilt after every base change).

## Transform tools

- `pedRotate(+-90/180)`: new canvas (dimensions swap for 90), rotated about the center. `pedFlip('h'|'v')`: mirrored copy.
- `pedStraighten()`: rotation by `ang` (-45..45) into an **enlarged canvas** (`w*|cos| + h*|sin|` by `w*|sin| + h*|cos|`), slider reset.
- `pedResize()`: width/height 1-8000 (`Enter a size between 1 and 8000 px`), `imageSmoothingQuality='high'`. `pedSizeIn` keeps the ratio when `Keep ratio` is on; `pedScaleBy(.25/.5/.75/2)` preset buttons; `pedSizeSync` mirrors the current size.
- `pedFrame()`: adds a border of `frame * max(1, longestSide/800)` px in the chosen color.
- **Crop**: on entering Transform, `crop` = full image. Ratio chips: Free, 1:1, 4:3, 3:2, 16:9, 3:4, 9:16, Original (`pedCropFit` centers the largest box of that ratio). Handles: 8 handles + move; hit radius `16 / (fit*zoom)` image px; `pedHit` returns `nw n ne w e sw s se` / `move` / null (null = start a **new** box). `pedCropDrag`: moves clamp inside the image; resizes clamp to bounds, enforce the ratio anchored on the opposite corner, and reject boxes smaller than **8 px**. Overlay: 55% dark mask with even-odd cutout, white border, rule-of-thirds lines, 10 px handles with accent stroke. `pedApplyCrop()`: errors `Crop area is empty` (< 2 px) and `Drag the box on the image first` (box covers everything).

## Effects (`pedFx`, one click each, committed immediately)

Order of buttons: Auto enhance, Sharpen, Smooth, Pixelate, Posterize, Add noise, Emboss, Edges, Black & white, Sketch. Implementations:

| Effect | Algorithm |
| --- | --- |
| Auto enhance | Per channel histogram stretch: trims the darkest/brightest **1%**, rescales; skips channels with range < 10 |
| Sharpen | 3x3 kernel `[0,-1,0,-1,5,-1,0,-1,0]` |
| Smooth | 3x3 box blur (`/9`) |
| Emboss | `[-2,-1,0,-1,1,1,0,1,2]` bias 128 |
| Edges | `[-1,-1,-1,-1,8,-1,-1,-1,-1]` |
| Sketch | Edge kernel, then inverted luma x3 as grayscale |
| Posterize | 4 levels per channel (`round(v/255*3)/3*255`) |
| Add noise | +/-30 random offset per pixel (shared across RGB) |
| Black & white (`threshold`) | Luma > 128 -> white else black |
| Pixelate | Downscale to blocks of `max(4, longestSide/60)` px, upscale without smoothing |

`pedConv(d, w, h, kernel, div, bias)` convolves interior pixels (1 px border untouched) from a copy.

## Draw, shapes, text

Pointer coordinates map from the overlay canvas to image pixels (`pedPt`). **Tool scale** `pedScale() = max(0.25, longestSide/800)` multiplies sizes so a given brush looks the same on any resolution.

- **Draw** (committing pending adjustments first): `brush` and `hl` (highlighter, `multiply` blend, alpha x0.6, width x1.6) paint onto a separate **stroke layer** composited at the tool opacity (so overlapping segments don't build up), then merged on pointer-up. `eraser`: `destination-out` straight on `base`. `blur`: circular clip + `blur(max(2, size/6)px)` stamps; `pix`: pixelates square stamps of `size` with block `max(3, size/4)`. Stamps interpolate every `max(2, size/3)` px along the segment. Cursor ring preview (white + dark outline) at the hover point.
- **Shapes**: rectangle, ellipse, line, arrow; line width 0-40 (`* scale`; 0 = no outline), line colour, optional fill, opacity. Arrowhead length `max(14*scale, width*scale*3.5)`, half-angle 0.45 rad. Drawn on release only if dragged > **3 px**; live preview on the overlay.
- **Text**: click places (preview at 55% alpha follows the cursor). Multi-line (`\n`), centered, line height 1.2, bold/italic, font list (Arial, Georgia, Times New Roman, Courier New, Verdana, Trebuchet MS, Impact, Comic Sans MS, system-ui, ...), size 8-300 (`* scale`), fill colour, outline width 0-30 with outline colour (stroked first, round joins).

## Layout and zoom

`pedLayout()`: `fit = min((frameW-28)/w, (frameH-28)/h, 1)`; displayed size = `w * fit * zoom`. Re-runs on window resize and via a `ResizeObserver` on `#pedFrame`. Zoom slider `#pedZoom` shows `NNN%`. The overlay canvas `#pedOv` (same pixel size as `base`) carries crop box, shape preview, hover previews. Tool switch sets the cursor (`default` on Transform, else `crosshair`).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
