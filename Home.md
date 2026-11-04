# Oryn Wiki

Oryn is a client-side, browser-based document editor. The editor (Sugarcane Editor, `sceditor.html`) is a single HTML file with no backend. Documents are saved in the browser (IndexedDB) and optionally backed up to Google Drive.

Repo: https://github.com/Mahi902/Oryn

## Documentation

Start at **[[Sugarcane Editor|Sugarcane-Editor]]**.

| Page | Covers |
| --- | --- |
| [[Source Map|Sugarcane-Editor-Source-Map]] | **Navigation file**: line number -> source page, summaries, keywords, every code snippet per source |
| [[Symbol Index|Sugarcane-Editor-Source-Map-Symbol-Index]] | Alphabetical function/id/class/key -> source numbers |
| [[Toolbar and Insert Menu|Sugarcane-Editor-Toolbar-and-Insert-Menu]] | Header, formatting toolbar, Insert items |
| [[Sidebar Page and Layout Tools|Sugarcane-Editor-Sidebar-Page-and-Layout-Tools]] | View, pages, watermark, spacing, background, size, margins, numbering |
| [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]] | Word count, spell/grammar, dictation, Magic Typing, summarize, ask, translate, quality report |
| [[Insert Dialogs|Sugarcane-Editor-Insert-Dialogs]] | Image, table, map, link, form fields, icons |
| [[Math, Shapes, Signature, Find and Page Navigation|Sugarcane-Editor-Navigation-and-Find-Tools]] | LaTeX, shapes, e-sign, find/replace, warp, page navigator |
| [[Import, Export and Dialogs|Sugarcane-Editor-Import-Export-and-Dialogs]] | Export formats, import sources, header/footer, modal index |
| [[Recents, Accounts and Embedded Tools|Sugarcane-Editor-Recents-Accounts-and-Embedded-Tools]] | Recents, recycle bin, Drive backup, ColorLabs tools |
| [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]] | Live rooms, slides mode, context menus |
| [[Document Model and Saving|Sugarcane-Editor-Document-Model-and-Saving]] | Autosave, Drive sync, saved fields |
| [[Storage and Internals|Sugarcane-Editor-Storage-and-Internals]] | File map, storage keys, formats, add-ons, libraries |
| [[Add-ons (.sca)|Sugarcane-Editor-Add-ons]] | `.sca` format, installing, bundled add-ons |
| [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]] | Universal history, overlap, storage tray, modular sidebar, widgets, page source, companion API |
| [[Text Box, Photo Editor, Forms, Painter and Snippets|Sugarcane-Editor-Text-Box-Photo-Editor-and-Forms]] | Text box styling, photo editor tabs, form field types, format painter, snippets |
| [[AI Engines, Exporters, Banner and Network Calls|Sugarcane-Editor-Engines-Exporters-and-Network]] | Model IDs, worker protocols, services that leave the device, export internals, overflow check, banner |

## Quick facts

- File formats: `.scd` (re-editable), `.uscd` (ultra compressed), `.sca` (add-ons).
- Export: PDF, SCD/uSCD, DOCX, TXT/Markdown, JPG/PNG/WebP images.
- Collaboration: peer-to-peer (WebRTC via PeerJS), optional 4-digit password and join approval.
- Assistive tools run on-device: spell/grammar, summarize, ask document, word and sentence prediction. Translation uses a daily budget.
- Shortcuts: `Ctrl+Alt+D` dictation, `Ctrl+Alt+M` Magic Typing.

Maintained by mahi902.
