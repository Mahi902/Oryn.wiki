# Oryn

Client-side online document editor.

***

## Table of contents

[[Home]]

* ⤷ [[Sugarcane Editor|Sugarcane-Editor]]
  * [[Toolbar and Insert Menu|Sugarcane-Editor-Toolbar-and-Insert-Menu]]
  * [[Sidebar Page and Layout Tools|Sugarcane-Editor-Sidebar-Page-and-Layout-Tools]]
  * [[Writing and AI Tools|Sugarcane-Editor-Writing-and-AI-Tools]]
  * [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]]
  * [[Import, Export and Dialogs|Sugarcane-Editor-Import-Export-and-Dialogs]]
  * [[Storage and Internals|Sugarcane-Editor-Storage-and-Internals]]
  * [[Insert Dialogs|Sugarcane-Editor-Insert-Dialogs]]
  * [[Math, Shapes, Signature, Find and Page Navigation|Sugarcane-Editor-Navigation-and-Find-Tools]]
  * [[Recents, Accounts and Embedded Tools|Sugarcane-Editor-Recents-Accounts-and-Embedded-Tools]]
  * [[Document Model and Saving|Sugarcane-Editor-Document-Model-and-Saving]]
  * [[Add-ons (.sca)|Sugarcane-Editor-Add-ons]]
  * [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]]
  * [[Text Box, Photo Editor, Forms, Painter and Snippets|Sugarcane-Editor-Text-Box-Photo-Editor-and-Forms]]
  * [[AI Engines, Exporters, Banner and Network Calls|Sugarcane-Editor-Engines-Exporters-and-Network]]
  * **Source reference (by code region)**
    * [[Source 01: State, Spell Check, Recents DB|Sugarcane-Editor-Source-01-State-Spellcheck-and-Recents-DB]]
    * [[Source 02: Collab Landing, initEditor, Insert Tools, Fonts|Sugarcane-Editor-Source-02-Collab-Landing-Init-Embedded-Tools-Fonts]]
    * [[Source 03: Format Block, Insert Menu, Form Fields, Indent, Text Styles|Sugarcane-Editor-Source-03-Format-Block-Form-Fields-Indent-Styles]]
    * [[Source 04: Fancy Fonts, Online Fonts, Snippets, Popups, Hold Navigators|Sugarcane-Editor-Source-04-Fancy-Fonts-Snippets-Popups-Hold-Navigators]]
    * [[Source 05: Navigators, List Styles, Context Menu, Font Size, HR Insert, Banner|Sugarcane-Editor-Source-05-Navigators-Lists-Context-Menu-Font-Size-HR-Banner]]
    * [[Source 06: Banner Runtime, Image System, Resize and Drag|Sugarcane-Editor-Source-06-Banner-Runtime-Image-System-Resize-Drag]]
    * [[Source 07: Tables, Links, Sidebar, Watermark, Page Numbers, Page Certificates|Sugarcane-Editor-Source-07-Tables-Links-Sidebar-Pages-Certificates]]
    * [[Source 08: Find, Warp, Zoom, View Modes, Modal System, PDF Export|Sugarcane-Editor-Source-08-Find-Zoom-Modes-Modals-PDF-Export]]
    * [[Source 09: .scd and .uscd Formats, TXT/Image Export, Page Sizes, Lazy Pages|Sugarcane-Editor-Source-09-SCD-USCD-Formats-Page-Sizes-Lazy-Pages]]
    * [[Source 10: Lazy Build, Page Manager, Rulers, Margin and Table Designs|Sugarcane-Editor-Source-10-Lazy-Build-Page-Manager-Rulers-Designs-DOCX-Start]]
    * [[Source 11: DOCX Walker, TXT/JPG/Print Export, Import Flow|Sugarcane-Editor-Source-11-DOCX-Walker-Print-Import]]
    * [[Source 12: Save Data, Load, Templates, Theme, Tips, Date/Time, Icons|Sugarcane-Editor-Source-12-Save-Data-Templates-Theme-Tips-DateTime-Icons]]
    * [[Source 13: Context Paste, Grammar Check, LaTeX, Harper|Sugarcane-Editor-Source-13-Paste-Grammar-LaTeX-Harper]]
    * [[Source 14: Header/Footer Formatting, Sentence Prediction, Auto Assist, AED, Context Expansion|Sugarcane-Editor-Source-14-Header-Footer-Format-Sentence-Prediction-Assist-AED]]
    * [[Source 15: Summarize, Ask Document, Offensive Check, Translate Usage|Sugarcane-Editor-Source-15-Summarize-Ask-Offensive-Translate-Usage]]
    * [[Source 16: Translation, E-Sign, Google Auth, Drive API|Sugarcane-Editor-Source-16-Translate-ESign-Google-Auth-Drive-API]]
    * [[Source 17: Auth Flow, DOC Save Engine, Drive Live Docs|Sugarcane-Editor-Source-17-Auth-Flow-DOC-Save-Engine-Drive-Live-Docs]]
    * [[Source 18: Open Drive Doc, Backup Sheet, Recents Picker, Document Menu|Sugarcane-Editor-Source-18-Open-Live-Backup-Sheet-Recents-Doc-Menu]]
    * [[Source 19: Import Sources, Promo Toasts, Offline Mode|Sugarcane-Editor-Source-19-Import-Sources-Promo-Toasts-Offline-Mode]]
    * [[Source 20: Quality Report Engine and Check Catalog|Sugarcane-Editor-Source-20-Quality-Report-Engine]]
    * [[Source 21: View Mocks and Slides Mode|Sugarcane-Editor-Source-21-View-Mocks-Slides-Mode]]
    * [[Source 22: inkTrace Engine|Sugarcane-Editor-Source-22-inkTrace-Engine]]
    * [[Source 23: Insert Shape Modal, Link Redirect Interceptor|Sugarcane-Editor-Source-23-Insert-Shape-Modal]]
    * [[Source 24: Converter App Runtime|Sugarcane-Editor-Source-24-Converter-App]]
    * [[Source 25: SCD Translate Tool|Sugarcane-Editor-Source-25-SCD-Translate-Tool]]
    * [[Source 26: Collab Identity, Yjs Setup, DOM-CRDT Sync|Sugarcane-Editor-Source-26-Collab-Identity-Yjs-CRDT-Sync]]
    * [[Source 27: Collab Document State, Roles, Page Permissions|Sugarcane-Editor-Source-27-Collab-Document-State-Moderation-Enforcement]]
    * [[Source 28: Collab Gates, Chat, PeerJS Handshake, Moderation, Banner|Sugarcane-Editor-Source-28-Collab-Gates-Chat-PeerJS-Handshake-Moderation]]
    * [[Source 29: Collab Cursors, Dropdown, Chat UI, Host Config Panel, API|Sugarcane-Editor-Source-29-Collab-Cursors-Dropdown-Chat-UI-Config-Panel-API]]
    * [[Source 30: SCCtl Admin Ability, Permission Catalog, Host UI|Sugarcane-Editor-Source-30-SCCtl-Admin-Ability-Host-Permissions-UI]]
    * [[Source 31: SCCtl Guest Enforcement, Commands, Chat/Identity Hooks|Sugarcane-Editor-Source-31-SCCtl-Guest-Enforcement-Commands]]
    * [[Source 32: Margin Barrier, Manage/Import Screen Markup|Sugarcane-Editor-Source-32-Margin-Barrier-Manage-Import-Screens]]
    * [[Source 33: Document IDs, #manage Hash, #import, JSON API|Sugarcane-Editor-Source-33-DocIDs-Manage-Hash-Import-JSON-API]]
    * [[Source 34: Companion Message API, Format Icons|Sugarcane-Editor-Source-34-Companion-API-Format-Icons]]
    * [[Source 35: Small-Screen Sheet Docking (v90)|Sugarcane-Editor-Source-35-Sheet-Dock-Top-Bottom-Handles]]
    * [[Source 36: Page Navigator (v93)|Sugarcane-Editor-Source-36-Page-Navigator-v93]]
    * [[Source 37: Editor Widgets: Styles, Helpers, 40-Widget Catalogue|Sugarcane-Editor-Source-37-Editor-Widgets-Styles-Helpers-Catalogue]]
    * [[Source 38: Editor Widgets: Instances, Collages, Dock, Drag, Menu|Sugarcane-Editor-Source-38-Editor-Widgets-Instances-Collage-Dock-Drag-Menu]]
    * [[Source 39: SCAdmin Gate, SCTheme Accents and Rainbow|Sugarcane-Editor-Source-39-SCAdmin-SCTheme-Accent-Rainbow]]
    * [[Source 40: Motion/Unified CSS, Text Box Runtime|Sugarcane-Editor-Source-40-Motion-Unified-CSS-TextBox-Runtime]]
    * [[Source 41: Unified Modal Shell, SCF Skeleton, SCModal|Sugarcane-Editor-Source-41-Unified-Modal-Shell-SCF-Skeleton-SCModal]]
    * [[Source 42: Field Skin, SCHit Overlap Engine, Tray CSS|Sugarcane-Editor-Source-42-Field-Skin-SCHit-Overlap-Engine-Stash-CSS]]
    * [[Source 43: Storage Tray Script, Radial Menu|Sugarcane-Editor-Source-43-Storage-Tray-Script-Radial-Menu]]
    * [[Source 44: Modular Sidebar, HR Helpers, Hold-Navigators|Sugarcane-Editor-Source-44-Modular-Sidebar-HR-Helpers-Hold-Nav-Extra]]

***

Maintained by mahi902.
