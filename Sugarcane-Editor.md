# Sugarcane Editor

> **Navigating the wiki:** the [[Source Map|Sugarcane-Editor-Source-Map]] maps every `sceditor.html` line range to its page, with summaries, keywords and all code snippets; the [[Symbol Index|Sugarcane-Editor-Source-Map-Symbol-Index]] looks up a function, id, class or key by name.


> **Source version:** everything under this page was written from **Sugarcane Editor v226** (`SC_EDITOR_VERSION = 226`), `sceditor.html` as of commit [`28687cd`](https://github.com/Mahi902/Oryn/commit/28687cdc2a7e7147116111911228a75a39f30e26) (full hash `28687cdc2a7e7147116111911228a75a39f30e26`), committed 2026-11-04 14:07:54 +06:00 (08:07:54 UTC). Line numbers in the Source pages refer to that file. Saved-file format build (`APP_BUILD`) at that commit: 71.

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

## Source reference (by code region)

Function-level definitions of `sceditor.html`, in file order.

| Page | Lines |
| --- | --- |
| [[Source 01: State, Spell Check, Recents DB|Sugarcane-Editor-Source-01-State-Spellcheck-and-Recents-DB]] | 9072-10500 |
| [[Source 02: Collab Landing, initEditor, Insert Tools, Fonts|Sugarcane-Editor-Source-02-Collab-Landing-Init-Embedded-Tools-Fonts]] | 10500-12000 |
| [[Source 03: Format Block, Insert Menu, Form Fields, Indent, Text Styles|Sugarcane-Editor-Source-03-Format-Block-Form-Fields-Indent-Styles]] | 12000-13500 |
| [[Source 04: Fancy Fonts, Online Fonts, Snippets, Popups, Hold Navigators|Sugarcane-Editor-Source-04-Fancy-Fonts-Snippets-Popups-Hold-Navigators]] | 13500-15000 |
| [[Source 05: Navigators, List Styles, Context Menu, Font Size, HR Insert, Banner|Sugarcane-Editor-Source-05-Navigators-Lists-Context-Menu-Font-Size-HR-Banner]] | 15000-16500 |
| [[Source 06: Banner Runtime, Image System, Resize and Drag|Sugarcane-Editor-Source-06-Banner-Runtime-Image-System-Resize-Drag]] | 16500-17740 |
| [[Source 07: Tables, Links, Sidebar, Watermark, Page Numbers, Page Certificates|Sugarcane-Editor-Source-07-Tables-Links-Sidebar-Pages-Certificates]] | 17740-19500 |
| [[Source 08: Find, Warp, Zoom, View Modes, Modal System, PDF Export|Sugarcane-Editor-Source-08-Find-Zoom-Modes-Modals-PDF-Export]] | 19500-21000 |
| [[Source 09: .scd and .uscd Formats, TXT/Image Export, Page Sizes, Lazy Pages|Sugarcane-Editor-Source-09-SCD-USCD-Formats-Page-Sizes-Lazy-Pages]] | 21000-22500 |
| [[Source 10: Lazy Build, Page Manager, Rulers, Margin and Table Designs|Sugarcane-Editor-Source-10-Lazy-Build-Page-Manager-Rulers-Designs-DOCX-Start]] | 22500-24000 |
| [[Source 11: DOCX Walker, TXT/JPG/Print Export, Import Flow|Sugarcane-Editor-Source-11-DOCX-Walker-Print-Import]] | 24000-24800 |
| [[Source 12: Save Data, Load, Templates, Theme, Tips, Date/Time, Icons|Sugarcane-Editor-Source-12-Save-Data-Templates-Theme-Tips-DateTime-Icons]] | 24800-26300 |
| [[Source 13: Context Paste, Grammar Check, LaTeX, Harper|Sugarcane-Editor-Source-13-Paste-Grammar-LaTeX-Harper]] | 26280-27100 |
| [[Source 14: Header/Footer Formatting, Sentence Prediction, Auto Assist, AED, Context Expansion|Sugarcane-Editor-Source-14-Header-Footer-Format-Sentence-Prediction-Assist-AED]] | 27076-28200 |
| [[Source 15: Summarize, Ask Document, Offensive Check, Translate Usage|Sugarcane-Editor-Source-15-Summarize-Ask-Offensive-Translate-Usage]] | 28200-29030 |
| [[Source 16: Translation, E-Sign, Google Auth, Drive API|Sugarcane-Editor-Source-16-Translate-ESign-Google-Auth-Drive-API]] | 29030-29860 |
| [[Source 17: Auth Flow, DOC Save Engine, Drive Live Docs|Sugarcane-Editor-Source-17-Auth-Flow-DOC-Save-Engine-Drive-Live-Docs]] | 29860-30530 |
| [[Source 18: Open Drive Doc, Backup Sheet, Recents Picker, Document Menu|Sugarcane-Editor-Source-18-Open-Live-Backup-Sheet-Recents-Doc-Menu]] | 30530-31735 |
| [[Source 19: Import Sources, Promo Toasts, Offline Mode|Sugarcane-Editor-Source-19-Import-Sources-Promo-Toasts-Offline-Mode]] | 31737-31959 |
| [[Source 20: Quality Report Engine and Check Catalog|Sugarcane-Editor-Source-20-Quality-Report-Engine]] | 31960-32763 |
| [[Source 21: View Mocks and Slides Mode|Sugarcane-Editor-Source-21-View-Mocks-Slides-Mode]] | 32768-33377 |
| [[Source 22: inkTrace Engine|Sugarcane-Editor-Source-22-inkTrace-Engine]] | 33379-33777 |
| [[Source 23: Insert Shape Modal, Link Redirect Interceptor|Sugarcane-Editor-Source-23-Insert-Shape-Modal]] | 33778-34111 |
| [[Source 24: Converter App Runtime|Sugarcane-Editor-Source-24-Converter-App]] | 34112-34561 |
| [[Source 25: SCD Translate Tool|Sugarcane-Editor-Source-25-SCD-Translate-Tool]] | 34562-34982 |
| [[Source 26: Collab Identity, Yjs Setup, DOM-CRDT Sync|Sugarcane-Editor-Source-26-Collab-Identity-Yjs-CRDT-Sync]] | 34984-35287 |
| [[Source 27: Collab Document State, Roles, Page Permissions|Sugarcane-Editor-Source-27-Collab-Document-State-Moderation-Enforcement]] | 35288-35692 |
| [[Source 28: Collab Gates, Chat, PeerJS Handshake, Moderation, Banner|Sugarcane-Editor-Source-28-Collab-Gates-Chat-PeerJS-Handshake-Moderation]] | 35693-36314 |
| [[Source 29: Collab Cursors, Dropdown, Chat UI, Host Config Panel, API|Sugarcane-Editor-Source-29-Collab-Cursors-Dropdown-Chat-UI-Config-Panel-API]] | 36315-36923 |
| [[Source 30: SCCtl Admin Ability, Permission Catalog, Host UI|Sugarcane-Editor-Source-30-SCCtl-Admin-Ability-Host-Permissions-UI]] | 36924-37249 |
| [[Source 31: SCCtl Guest Enforcement, Commands, Chat/Identity Hooks|Sugarcane-Editor-Source-31-SCCtl-Guest-Enforcement-Commands]] | 37250-37656 |
| [[Source 32: Margin Barrier, Manage/Import Screen Markup|Sugarcane-Editor-Source-32-Margin-Barrier-Manage-Import-Screens]] | 37657-37959 |
| [[Source 33: Document IDs, #manage Hash, #import, JSON API|Sugarcane-Editor-Source-33-DocIDs-Manage-Hash-Import-JSON-API]] | 37960-38501 |
| [[Source 34: Companion Message API, Format Icons|Sugarcane-Editor-Source-34-Companion-API-Format-Icons]] | 38502-38675 |
| [[Source 35: Small-Screen Sheet Docking (v90)|Sugarcane-Editor-Source-35-Sheet-Dock-Top-Bottom-Handles]] | 38676-38896 |
| [[Source 36: Page Navigator (v93)|Sugarcane-Editor-Source-36-Page-Navigator-v93]] | 38897-39391 |
| [[Source 37: Editor Widgets: Styles, Helpers, 40-Widget Catalogue|Sugarcane-Editor-Source-37-Editor-Widgets-Styles-Helpers-Catalogue]] | 39392-39756 |
| [[Source 38: Editor Widgets: Instances, Collages, Dock, Drag, Menu|Sugarcane-Editor-Source-38-Editor-Widgets-Instances-Collage-Dock-Drag-Menu]] | 39757-40307 |
| [[Source 39: SCAdmin Gate, SCTheme Accents and Rainbow|Sugarcane-Editor-Source-39-SCAdmin-SCTheme-Accent-Rainbow]] | 40308-40725 |
| [[Source 40: scMotion, unifyCss, Text Box Runtime|Sugarcane-Editor-Source-40-Motion-Unified-CSS-TextBox-Runtime]] | 40726-41264 |
| [[Source 41: Unified Modal Shell (sc-um), SCF Skeleton CSS, SCModal|Sugarcane-Editor-Source-41-Unified-Modal-Shell-SCF-Skeleton-SCModal]] | 41266-41776 |
| [[Source 42: Form-Field Skin, SCHit Overlap Engine, Stash CSS + Dark Patch|Sugarcane-Editor-Source-42-Field-Skin-SCHit-Overlap-Engine-Stash-CSS]] | 41777-42090 |
| [[Source 43: Storage Tray (SCStash) Script, Radial Menu|Sugarcane-Editor-Source-43-Storage-Tray-Script-Radial-Menu]] | 42091-42417 |
| [[Source 44: Modular Sidebar, HR Popup Helpers, Hold-Navigators (text/banner/form/formula)|Sugarcane-Editor-Source-44-Modular-Sidebar-HR-Helpers-Hold-Nav-Extra]] | 42418-42763 |
| [[Source 45: Voice Dictation Engine (SCDictate), Magic Typing CSS|Sugarcane-Editor-Source-45-Voice-Dictation-Engine]] | 42764-43245 |
| [[Source 46: Magic Typing Engine (SCMagic)|Sugarcane-Editor-Source-46-Magic-Typing-Engine]] | 43247-43842 |
| [[Source 47: Format Painter (SCFormatPainter), SW Registration|Sugarcane-Editor-Source-47-Format-Painter]] | 43844-44085 |
| [[Source 48: Map Engine (tiles, pins, search, insert)|Sugarcane-Editor-Source-48-Map-Engine-SCMap]] | 44086-44397 |
| [[Source 49: Map Dblclick, Add Page Hold Menu, Universal History (SCHistory)|Sugarcane-Editor-Source-49-Add-Page-Hold-Menu-Universal-History]] | 44399-44782 |
| [[Source 50: Photo Editor Engine (ped-js)|Sugarcane-Editor-Source-50-Photo-Editor-Engine]] | 44783-45208 |
| [[Source 51: Page Source, Echo and Rhythm, Find and Replace, Table Sort, Shift+F3|Sugarcane-Editor-Source-51-Page-Source-Echo-Rhythm-FindReplace-Sort-Case]] | 45209-45535 |
| [[Source 52: Transcription (TTS), Image Captions, Warp to Last Edit|Sugarcane-Editor-Source-52-Transcription-Image-Captions-Warp-To-Edit]] | 45536-45760 |

## Layout

- Header: Recents, theme toggle (dark_mode), Import, Export.
- Toolbar: undo/redo, font size, formatting, lists, Insert row, Editor & Settings.
- Sidebar (`#sidebar`): collapsible `.sb-section` blocks.
- Pages: A4-style page canvas, one or more pages per row.
- Modals: Chart, Mind map, Graph, QR/barcode, Draw, Recents, Auth, Drive backup.
