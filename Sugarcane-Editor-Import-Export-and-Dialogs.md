# Sugarcane Editor: Import, Export and Dialogs

Source: `sceditor.html` lines 6396-8700.

## Modal index

| Modal | ID | Line |
| --- | --- | --- |
| Bullet lists / style | `ulPickerMdl`, `ulCustomMdl` | 6409, 6418 |
| Insert Image | `imageMdl` | 6443 |
| Photo Editor | `pedMdl` | 6624 |
| Insert Banner | `bannerMdl` | 6664 |
| Crop Image | `fabricCropMdl` | 6850 |
| Insert Table | `tableMdl` | 6868 |
| Insert Map | `mapMdl` | 7043 |
| Insert Link | `linkMdl` | 7136 |
| Export Document | `exportMdl` | 7247 |
| Import .scd file | `importMdl` | 7405 |
| Insert Time / Date | `dateTimeMdl` | 7464 |
| Field Properties | `fieldPropsMdl` | 7492 |
| Insert Icon | `iconMdl` | 7630 |
| Insert LaTeX | `latexMdl` | 7753 |
| Insert Shape | `shapeMdl` | 7820 |
| Page Source | `pageSrcMdl` | 7889 |
| PDF progress | `pdfMdl` | 7907 |
| Page Header / Footer | `headerMdl`, `footerMdl` | 7920, 7970 |
| E-Sign | `esignMdl` | 8450 |
| Find in Pages | `findMdl` | 8527 |
| Page Certificate | `certMdl` | 8547 |
| Find and Replace | `findReplaceMdl` | 8567 |
| Warp to Title / Page | `warpTitleMdl`, `warpPageMdl` | 8589, 8599 |
| Pages navigator | `pageNavMdl` | 8614 |
| Font chooser | `fontChooserModal` | 8647 |

## Export formats

| Format | Note |
| --- | --- |
| PDF | Best for sharing |
| SCD | Re-editable |
| DOCX | Word-compatible |
| TXT | Plain text |
| JPG Images | One per page |
| Print Document | Browser print |

### Export options per format

| Format | Options |
| --- | --- |
| PDF | Technology: **Scanned**, **Native**, **Structured**. Image Quality %. Optional password (Show toggle). Imported fonts only work with Scanned PDF. Native PDF is built from real text and vector shapes: smallest, searchable, English-alphabet symbols only |
| SCD | Lock All Images (locked on import, hold to unlock). Global Fonts (embed custom fonts). Export SCD / Export uSCD. Template Sharing: Copy / Open Template Link. Image Quality % |
| DOCX | Image Quality % |
| TXT | Plain TXT or Markdown |
| JPG | Image format JPG / PNG / WebP. Bundle as ZIP |

## Import

- Sources: Upload (drag or click), URL (direct link to a Sugarcane document), Google Drive (Browse Drive, Refresh).
- Accepts `.scd` and `.uscd` (Ultra Compressed Sugarcane Document).
- Older-version files prompt **Update & Import** or **Import Directly**.

## Page Header and Footer

- Size presets 10, 11, 12, 14, 16, 18, 20, 24, 28.
- Fonts: Arial, Georgia, Times New Roman, Courier New, Verdana.
- Buttons: Cancel, Apply, **Apply to all pages**.
