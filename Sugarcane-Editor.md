# Sugarcane Editor

Reference for `sceditor.html` (the Oryn document editor, Sugarcane Editor). Single HTML file, client-side, no backend.

## Pages

| Page | Covers |
| --- | --- |
| [[Toolbar and Insert Menu|Sugarcane-Editor-Toolbar-and-Insert-Menu]] | Top bar, formatting toolbar, every Insert item |
| [[Sidebar Page and Layout Tools|Sugarcane-Editor-Sidebar-Page-and-Layout-Tools]] | View, zoom, ruler, lazy pages, page list, watermark, spacing, background, page size, margins, page numbers |
| [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]] | Word count, echo finder, spell/grammar, dictation, transcription, Magic Typing, summarize, ask, translate, placeholders, quality report |
| [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]] | Collab rooms, admin controls, slides mode, context menus |
| [[Import, Export and Dialogs|Sugarcane-Editor-Import-Export-and-Dialogs]] | Export formats/options, import sources, modal index, header/footer |
| [[Storage and Internals|Sugarcane-Editor-Storage-and-Internals]] | File map, IndexedDB/localStorage keys, formats, shortcuts, add-ons, libraries |
| [[Insert Dialogs|Sugarcane-Editor-Insert-Dialogs]] | Image, table, map, link, time/date, form field properties, icon |
| [[Math, Shapes, Signature, Find and Page Navigation|Sugarcane-Editor-Navigation-and-Find-Tools]] | LaTeX, shape, e-sign, find/replace, warp, page navigator, certificate, fonts |
| [[Recents, Accounts and Embedded Tools|Sugarcane-Editor-Recents-Accounts-and-Embedded-Tools]] | Recents, recycle bin, Drive backup, ColorLabs iframes, converter |
| [[Document Model and Saving|Sugarcane-Editor-Document-Model-and-Saving]] | Autosave, Drive sync, saved fields, collab per-user controls |
| [[Add-ons (.sca)|Sugarcane-Editor-Add-ons]] | `.sca` format, installing, bundled add-ons |
| [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]] | Universal history, overlap, storage tray, modular sidebar, widgets, page source, companion API |
| [[Text Box, Photo Editor, Forms, Painter and Snippets|Sugarcane-Editor-Text-Box-Photo-Editor-and-Forms]] | Text box styling, photo editor tabs, form field types, format painter, snippets |
| [[AI Engines, Exporters, Banner and Network Calls|Sugarcane-Editor-Engines-Exporters-and-Network]] | Model IDs, worker protocols, services that leave the device, export internals, overflow check, banner |

## Layout

- Header: Recents, theme toggle (dark_mode), Import, Export.
- Toolbar: undo/redo, font size, formatting, lists, Insert row, Editor & Settings.
- Sidebar (`#sidebar`): collapsible `.sb-section` blocks.
- Pages: A4-style page canvas, one or more pages per row.
- Modals: Chart, Mind map, Graph, QR/barcode, Draw, Recents, Auth, Drive backup.
