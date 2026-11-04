# Sugarcane Editor: Insert Dialogs

Source: `sceditor.html` lines 6443-7753. Every dialog has a live Preview and Cancel/Insert.

## Insert Image (`imageMdl`, 6443)

- Sources: Upload (JPG, PNG, GIF, WebP, SVG; click or drag), URL (direct image link, or a web page to pick from all its images, with Fetch), Generate (low-quality on-device picture, can be slow), Google Drive (Browse Drive, Refresh).
- After choosing: **Insert as is** or **Edit**. Choose another image / Back.
- Edit options:

| Option | Values |
| --- | --- |
| Alt text | Text |
| Caption | Style Plain / Italic / Boxed / Label. Position Below / Above. Numbering No number / Figure N. |
| Opacity | Amount, 100% default |
| Border | None, Line, Dashed, Dotted. Thickness (px, default 2). Colour |
| Corners & Crop | Roundness slider. **Open Crop Tool** (crop is baked in on insert). Reset |
| On Click | Do nothing, Enlarge, Open Link (opens image on its own blank page), URL. Redirection Preview |

- **Open Photo Editor** goes to the Photo Editor (`pedMdl`, 6624): preview, Zoom (100% default), Cancel, Apply. Code in `ped-js` (44783).
- Crop dialog: `fabricCropMdl` (6850), built on fabric.js.

## Insert Table (`tableMdl`, 6868)

| Section | Options |
| --- | --- |
| Dimensions | Rows, Columns |
| Use Custom Table Design | Toggle |
| Table Styles | Remote library. **Set as default for new tables**. Styles colour cells by position (A1-C1, up to column T / row 50); missing cells are skipped |
| Cell Styling | Click cells to select, Shift+click for range. Fill type Solid / Gradient / None, Fill colour, Angle. Border None / Solid / Dashed / Dotted, colour, width. Corner Roundness per corner (TL, TR, BL, BR). Apply to selected cells / Apply to all cells |
| Table Borders | Default, No Border, No Dividers, Custom. Outer colour/width, Divider colour/width |

Table context menu (rows, columns, sort) is in [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]].

## Insert Map (`mapMdl`, 7043)

- Drag to move, scroll or pinch to zoom.
- Find a place (Search).
- Map style: Standard, Topo, Light, Dark, Satellite.
- Pins: Move map mode, Add pins mode, Show pin labels, Delete.
- Size: Small, Medium, Large, Wide, Square, Custom (W x H px).
- On Click: tapping a pin opens Google Maps, Apple Maps, OpenStreetMap, or Phone default.
- Tiles: OpenStreetMap data. Tile provider credit is drawn in the image corner.
- Last view remembered in `sc_map_last`. Code: `scmap-js` (44086).

## Insert Link (`linkMdl`, 7136)

| Section | Options |
| --- | --- |
| Content | Display text. Destination: URL or **Definitive Word** |
| Type | Link or Button |
| Link Style | Colour, Underline Yes/No |
| Button Presets | Design picker, Insert |
| Special links | **Edit** (template link), **View** (viewing-mode link) |
| Redirection Preview | Show a preview page before opening |

## Insert Time / Date (`dateTimeMdl`, 7464)

Preview plus Insert.

## Field Properties (`fieldPropsMdl`, 7492)

Used by form fields (toolbar Forms).

| Section | Options |
| --- | --- |
| Field | Label, Field name (ID), Tooltip, "No label" (answer area only) |
| Content | Placeholder, Default value, Options (one per line), Format |
| Validation | Min/Max value, Min/Max length, Allowed characters (0-9, A-Z, a-z, special), Custom pattern (overrides the options) |
| Button action | Reset form, Print document, Run JavaScript, Go to URL / link, Go to page (with Page / URL field) |
| Appearance | Style Box (bordered) / Underline only / Invisible (no box). Colours: answer text, label, outline, box fill. Bold answer, Bold label. Label size, Answer size (px) |
| Size | Width/height controls |

## Insert Icon (`iconMdl`, 7630)

- Tabs: Recents, Search, Custom, Bootstrap, Tabler, Phosphor, Lucide, Heroicons, Material, Radix.
- Search spans all providers. Source filter: Recents only, Exclude Recents, All. Provider filter.
- **Custom**: paste SVG code, inserted as inline image.
- Colour: Solid or Gradient (gradient colours, angle default 90°).
- Recents stored in `sc_recent_icons`, cache in IndexedDB `sc_icon_cache`.
