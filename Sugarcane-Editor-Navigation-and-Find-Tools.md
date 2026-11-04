# Sugarcane Editor: Math, Shapes, Signature, Find and Page Navigation

Source: `sceditor.html` lines 7753-8700.

## LaTeX (`latexMdl`, 7753)

- Formula box with Clear, Examples, Symbols palette, Colour (Custom option), Preview.
- Display mode: **Inline** `$ ... $` (sits within a line) or **Block** `$$ ... $$`.
- Rendered with vendored KaTeX.

## Shape (`shapeMdl`, 7820)

Shape library, Preview. Style: Outline (None or color), Fill (None or color). Size. Insert.

## E-Sign (`esignMdl`, 8450)

Placed as a transparent image.

| Mode | Detail |
| --- | --- |
| Draw | Sign pad, Undo, Clear, Pen options |
| Type | Typed signature |
| Upload | PNG or JPG, **Remove white background** automatically |

Ink color. Size on page: Small, Medium, Large. **Insert signature**.

## Find in Pages (`findMdl`, 8527)

Search term + Pages (`1-3` or `1,2,4`, blank = all).

## Find and Replace (`findReplaceMdl`, 8567)

Find, Replace with, Pages range. Options: Match case, Whole word, Regular expression. Buttons Find, **Replace All**.

## Warp

| Tool | Behavior |
| --- | --- |
| Warp to Title (`warpTitleMdl`) | Lists headings, click to scroll |
| Warp to Page (`warpPageMdl`) | Page number input |
| Warp to last edit | Context menu item |

## Pages navigator (`pageNavMdl`, 8614)

- Tap a page to open. Drag the handle to reorder. `+` between pages inserts one.
- **Select** mode: Go to N, All, Earlier, Later, Duplicate, Delete.
- Add page, Done.

## Page Certificate (`certMdl`, 8547)

Per-page "Certified" status with Auth ID and Last Reset. Certificates are re-issued for every page each time the document is freshly loaded.

## Font chooser (`fontChooserModal`, 8647)

Pinned fonts in `sc_pinned_fonts`; online fonts loaded tracked in `sc_loaded_online_fonts`; custom fancy fonts in `sc_custom_fancy_fonts`. Font files live in `vendor/fonts/files/` (Barlow to Ubuntu, incl. Bengali Noto/Hind Siliguri).
