# Sugarcane Editor: Sidebar Page and Layout Tools

Source: `sceditor.html` lines ~5178-5615. Each block is a collapsible `.sb-section`.

## Viewing

| Setting | Options |
| --- | --- |
| Zoom | Out / In / Reset to 100% |
| Mode | Editing, Viewing |
| Enable Scaling | Ruler on/off |
| Unit | cm, mm, inch, px |
| Tick Interval | 1, 2, 5, 10 |
| Ruler Size (px) | 16-60, step 2, default 28 (`scaleRulerSize`) |
| Enable Lazy Pages | Loads only pages near the viewport. Auto-on above 50 pages |
| Lazy stats | pages loaded/total, % loaded in memory, near count, MB, **Load all** |
| Layout | 1, 2, 3 or 4 pages per row (`setPageLayout`) |

## Pages panel

- Page list with counters: Words, Images, Tables, Links.
- **Warp to Page** - jump to a page.
- **Delete This Page**.
- **View Certificate**.
- Multi-select pages, then **Create New Document with These Pages**.
- **Overlapping Pages** warning: moves excess content of exceeding pages to a new page.
- **Add New Page** button with `current/total` indicator.

## Watermark

| Field | Detail |
| --- | --- |
| Text | `watermarkText` |
| Color | Picker (`wmColor_btn`) |
| Font size (px) | Number |
| Position | Center (Diagonal), Top Left/Center/Right, Bottom Left/Center/Right |
| Bold | Toggle |
| Font | Default or Choose Font |

## Line Spacing

Presets: Single, 1.15, 1.5, Double, 2.5, Triple. Plus **Word Spacing (px)**.

## Page Background

Type: Solid Color or Gradient. Color, Second Color, Angle (°).

## Page Size

- **Page Size Library** (loaded remotely) with **Apply Selected**.
- Custom Width / Height (cm).
- **Pages** target and **Apply to Pages**.
- **Page Sizes in Document** list.

## Page Margins

| Setting | Detail |
| --- | --- |
| All sides / Top / Bottom / Left / Right (cm) | Numeric |
| Allow Margin Override | Off = text, pastes, images and elements cannot enter margins |
| Show Margin Border | Temporary outline; a side turns red when something overlaps it |
| Enable Custom Margins | Per-page margins |
| Margin Library | Apply Selected presets |
| Colour | Margin color (`cmargColor_btn`) |
| Pages / Add to Document | Choose target pages |
| Active Margins | List of applied margins |

## Page Numbering

| Field | Detail |
| --- | --- |
| Enable numbering | Toggle |
| Pages | Range syntax: `1-5` or `1,3,5` |
| Start number | Number |
| Position | TL, TC, TR, BL, BC, BR (`setPnPos`) |
| Style | B, I, U, S (`togglePnFmt`) |
| Size (pt) | Number |
| Color / Highlight | Pickers |
