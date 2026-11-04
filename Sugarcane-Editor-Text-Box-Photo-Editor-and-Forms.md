# Sugarcane Editor: Text Box, Photo Editor, Forms, Painter and Snippets

Source: `sceditor.html` lines 12236-12380 (form fields), 14185-14312 (snippets), 40908-41264 (text box), 43844+ (painter), 44783-45208 (photo editor).

## Text Box (`tbxMdl`, "Edit Text Box")

Opened from Insert > Text, or hold to browse existing boxes. Tabs: Edit, Preview (live).

| Section | Controls |
| --- | --- |
| Background | None / Solid / Gradient. Colour, gradient end, Opacity, Angle (0-360) |
| Border Style | None, Line, Dashed, Dotted, Double. Thickness (1-16), Colour |
| Corner Roundness | Radius (0-200) |
| Spacing & Effects | Padding (0-80), Shadow (0-60), Opacity (5-100) |
| Text | Colour, Size (8-120), Align Left / Center / Right / Justify |
| Position & Size | Rotation (-180 to 180), width x height, Bring to front, Send to back |

On the page: drag handle ("Drag to move"), rotate handle (**Shift** snaps to 15 degrees), Edit, Lock and Delete buttons (`tbxEditBtn`, `tbxLockBtn`, `tbxDelBtn`). Locked boxes show a lock state.

## Photo Editor (`pedMdl`, 6624; code ~44783)

Full canvas editor stacked on the image modal. **Apply** bakes the result into the image on insert (`_croppedImgData`). **Undo/Redo** keep 30 steps. Holding Reset restores the original. Zoom slider.

| Tab | Controls |
| --- | --- |
| Adjust | Light: Brightness, Exposure, Contrast. Colour: Saturation, Hue, Temperature, Tint, Grayscale, Sepia. Detail: Blur, Vignette. Invert. Reset adjustments. Presets |
| Filters | Preset thumbnails |
| Effects | Auto enhance, Sharpen, Smooth, Pixelate, Posterize, Add noise, Emboss, Edges, Black & white, Sketch |
| Transform | Rotate Left 90, Right 90, 180. Flip horizontal / vertical. Straighten (apply). Crop with ratio chips (Original and presets), Apply crop, Reset box. Resize width/height (scale buttons, Apply size). Frame (thickness, Add frame) |
| Draw | Brush, Highlighter, Eraser, Blur, Pixelate. Size, Opacity |
| Shapes | Rectangle, Ellipse, Line, Arrow. Line width, Opacity, colors |
| Text | Size, Outline, color; placed on the image |

Adjustment keys: `bri con sat exp hue tmp tnt blr vig gry sep inv` (all default 0).

## Form fields (Insert > Forms, `FIELD_TYPES`)

Text Field, Multiline Text, Checkbox, Radio Button, Dropdown List, Combo Box, List Box, Multi-Select List, Date Field, Time Field, Number Field, Currency Field, Percentage Field, Password Field, Rich-Text Field, Action Button.

Field options, validation and button actions are in [[Insert Dialogs|Sugarcane-Editor-Insert-Dialogs]] (Field Properties). Multiline and rich-text default to 4 lines. Hold the Forms button to browse existing fields.

## Format Painter (`tbPainterBtn`, ~43844)

- Click once to copy formatting and apply to the next selection. Double-click to keep painting.
- Paint steps: reads source formatting, strips the target's own inline formatting (only if it has any), flips only the toggles that differ (bold, italic, etc.), then applies font family and size through the editor's span helpers.

## Snippets (`snippetPanel`, 8797; logic ~14185)

- Select text, then add more with **Select another snippet**. Up to **5** snippets (`n/5` counter).
- Each is highlighted (`sc-snippet-mark`); clicking one flashes and reselects it.
- **Copy all** combines them. **Finish / Done** clears every highlight (it sweeps leftovers from undo, overlapping selections or collaborator edits).
- Narrow screens use a third toolbar row (Add, Finish). Wide screens use a floating panel.
