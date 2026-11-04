# Sugarcane Editor: Storage and Internals

Source: `sceditor.html` (45,760 lines, ~2.9 MB).

## File anatomy

| Lines | Content |
| --- | --- |
| 8-72 | `dwi-*` icon CSS (Oryn line-icon replacements for Material Symbols) |
| 73-81 | Script includes: KaTeX, jsPDF, pdf-lib, html2canvas, fabric, qrcode, Google Sign-In, Google API |
| 91-3497 | Main design tokens and UI CSS |
| 3511-4218 | Feature CSS: toolbar redesign, `sc-v90`, `sc-v93`, `ped-css` |
| 4220 | `<body>` |
| 4414 | `<main class="c-app">`: converter pages, modals, recents, auth |
| 5039-5160 | Header and toolbar |
| 5178-6050 | Sidebar |
| 6396-8700 | Modals |
| 9072-26277 | Main script |
| 35021-36924 | Collaboration (PeerJS) |
| 38502 | `sc-companion-api` |
| 38676 | `sc-v90-sheets` |
| 38897 | `sc-v93-pages` |
| 39516 | `ewScript` (editor widgets) |
| 40908 | `tbxJs` |
| 41639 | `sc-um-script` |
| 41848 | `sc-hit-script` |
| 42091 | `sc-stash-script` |
| 44086 | `scmap-js` |
| 44783 | `ped-js` (photo editor) |

## Local storage

| Store | Name | Holds |
| --- | --- | --- |
| IndexedDB | `SCEditorDB` v2 | Stores `documents`, `recycleBin` |
| IndexedDB | `sc_icon_cache` v1 | Icon cache |
| localStorage | `sc_pinned`, `sc_live_index` | Pinned docs, live doc index |
| localStorage | `sc_default_save`, `sc_dont_save_empty` | Save behavior |
| localStorage | `sc_page_layout` | Pages per row |
| localStorage | `sc_pinned_fonts`, `sc_loaded_online_fonts`, `sc_custom_fancy_fonts` | Fonts |
| localStorage | `sc_recent_icons`, `sc_map_last`, `sc_ctab_default` | Insert dialog memory |
| localStorage | `sc_translate_usage` | Daily translation budget |
| localStorage | `sc_auth_change` | Auth sync across tabs |
| localStorage | `ce_*` | Context Expansion: `ce_enabled`, `ce_accuracy`, `ce_creativity`, `ce_context_words`, `ce_rounds`, `ce_expand_percent`, `ce_full_selection`, `ce_require_change` |
| localStorage | `sum_enabled`, `sum_style` | Summarize |
| localStorage | `scSentModelCtl` | Sentence prediction model |

## File formats

| Ext | Meaning |
| --- | --- |
| `.scd` | Sugarcane Document, re-editable |
| `.uscd` | Ultra Compressed Sugarcane Document |
| `.sca` | Add-on package (see `sca/` folder) |

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Alt+D` | Voice dictation |
| `Ctrl+Alt+M` | Magic Typing |

## Add-ons (`sca/`)

`auto-zoom`, `connect-with-bytez`, `connect-with-pollinations`, `github-token`, `soundbox`, `timelapse`, `touch-cursor`, `typetone`, `vurminal`. Each folder has a `.sca` manifest plus `.js`, `.css`, optional `.html`, `icon.svg`.

## Vendored libraries

`vendor/`: KaTeX, jsPDF, pdf-lib, html2canvas, fabric, qrcode, PeerJS, yjs, marked, harper.js (grammar), franc-min (language detection), transformers + ONNX runtime (on-device AI), Chart.js, PDF.js (`conv/`), JSZip, PapaParse, CryptoJS.
