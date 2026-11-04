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

Next section continues below.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
