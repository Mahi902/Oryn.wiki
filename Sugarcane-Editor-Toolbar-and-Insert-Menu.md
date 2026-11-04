# Sugarcane Editor: Toolbar and Insert Menu

Source: `sceditor.html` lines ~5039-5160.

## Header

| Control | Action |
| --- | --- |
| Recents | Opens the recents screen (local + live docs) |
| dark_mode | Light/dark theme toggle |
| Import | Import a file |
| Export | Export the document |

## Formatting toolbar

| Control | Action |
| --- | --- |
| Undo / Redo | `document.execCommand` undo/redo |
| Font size − / + | `stepFont` |
| Bold / Italic / Underline / Strikethrough | `applyFormatCmd` |
| Align left / center / right / justify | `execCommand` |
| Indent decrease / increase | `execCommand` |
| Bulleted list | Hold to customise (`tbUlBtn`) |
| Numbered list | Hold to customise (`tbOlBtn`) |
| Horizontal line | Hold to navigate existing lines (`tbHrBtn`) |
| Voice dictation | `Ctrl+Alt+D` (`tbDictateBtn`) |
| Read aloud | Transcription (`tbTranscribeBtn`) |
| Magic Typing | Write by hand, `Ctrl+Alt+M` (`tbMagicBtn`) |
| Text color / Highlight color | Color pickers (`textColor_btn`, `highlightColor_btn`) |
| Format Painter | Click = copy once, double-click = keep painting (`tbPainterBtn`) |
| Clear formatting | `clearFormatting` |

## Insert row

"Hold to browse existing" = long-press lists the items of that type already in the document.

| Item | ID | Notes |
| --- | --- | --- |
| Text box | `tbTextBoxBtn` | Hold to browse |
| Image | `tbImgBtn` | Hold to browse |
| Table | `tbTableBtn` | Hold to browse |
| Link | `tbLinkBtn` | Hold to browse |
| LaTeX | `tbLatexBtn` | Formula; KaTeX is vendored |
| Chart | - | Chart modal (`chartOverlay`) |
| Mind map | - | `mindmapOverlay`: node editor |
| Graph | - | `graphMdl`: plot points, grid, axes |
| Icon | - | Icon picker |
| Shape | - | Shape inserter |
| Draw | - | `drawOverlay`: freehand canvas |
| Map | `tbMapBtn` | Map embed |
| QR / barcode | `tbQrBtn` | `qrMdl` |
| Banner | `tbBannerBtn` | Hold to browse |
| E-Sign | `tbESignBtn` | Signature field |
| Forms | `tbFormsBtn` | Form fields; hold to browse |

## Editor and Settings group

| Item | Action |
| --- | --- |
| Editor Widgets | Floating counters, tools, buttons (`openEditorWidgetsMenu`) |
| Page Source | Edit the `.scd`, `.uscd`, or raw page HTML (`scPageSrcBtn`) |

## Mind map modal

Undo, Redo, Auto layout, Fit, Zoom ±, Start over. Node tools: add child, add sibling, edit text, link nodes (tap a linked node to unlink), color, delete. Insert / Cancel.

## Graph modal

- Zoom ±, fit to points.
- Add point by X/Y (`gmX`, `gmY`), invert, clear.
- Aspect ratios: Auto, 1:1, 4:3, 3:2, 16:9, 2:1, Custom (`gmRw`, `gmRh`).
- Styling: connect points, fill, point labels, line/point/fill colors, line width, point size, axis labels, grid, numbers, ±X/±Y axis toggles, per-axis max, tick frequency.

## QR / barcode modal

- Kind: QR code, Code 128, Code 39, EAN-13, EAN-8, UPC-A, ITF, Codabar.
- QR content types: Text/URL, Wi-Fi, Email, Phone, SMS, Contact, Location.
- Shapes: Square, Rounded, Dots, Diamond, V-bars, H-bars, Classy, Corner frame.
- Fill: Solid, Linear, Radial; second color; custom corner color.
- Logo: upload, remove, size, color (center-placed).
- Barcode: module width, height, margin, text.
