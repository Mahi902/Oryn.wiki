# Sugarcane Editor: Advanced Behaviors

Source: `sceditor.html` script blocks 38502-44782.

## Universal History (`SCHistory`, ~44458)

One undo/redo for everything inside the pages.

- A MutationObserver on `#editorArea` records every change (text, attributes, inserted/removed/moved nodes, whole pages) as reversible operations. New features are covered automatically.
- Live nodes are kept, not re-parsed, so listeners survive undo.
- Sidebar settings (inputs/selects in `.sidebar`) are recorded and replayed through their own input/change events.
- Decorations (spell/grammar marks, rulers, page numbers) never create steps.
- Opt-outs: `data-undo-ignore`, `SCHistory.ignore(sel)`, `SCHistory.decor(className)`, `SCHistory.mute(fn)`.

## Allow Overlapping (hitbox, ~41848)

- Per element, with an Insert-menu switch as default for new items. Key `sc_allow_overlap_v2`, default **on**.
- Off: objects (text boxes, absolutely positioned images, tables, banners, formulas, form fields, shapes) and text cannot overlap. A colliding move/resize is blocked live and snapped back on release.
- Per-element override via `data-sc-overlap="0"`.

## Storage Tray (~42091)

- Drag an element up onto the toolbar to store it with its data intact. Drag it back out onto any page.
- Bar shows "Stored" with a count, a drop zone, item strip, and a Delete button (hold 3 seconds to delete all).
- Held in `sessionStorage` key `sc_stash_v1`, so it lasts for the browser session.

## Unified Insert / Edit modal shell (~41639)

Text Box, Image, Table, Link, Banner, LaTeX, Shape, Icon, Date/Time and Form Field share one layout: header, body, footer `[Lock][Delete] ... [Cancel][Insert|Done]`. **Lock** sets `data-sc-locked="1"` on the element and toggles with a toast.

## Modular Sidebar (~42418)

Hold the sidebar **Collapse** button for 3 seconds to enter edit mode. Per section: move (drag handle), hide, float, open upward. Layout saved in `sc_sb_layout_v1`. Hidden sections show dimmed in edit mode and disappear outside it.

## Sheet docking (`sc-v90-sheets`, 38676)

- The small handle on every bottom sheet is a button: tap to send the sheet off the bottom and drop it in from the top (below toolbar and any banner). Tap again to send it back.
- The choice is sticky: once one sheet is at the top, all open there until toggled back.
- Closing sheets fade down (or up when docked to top).

## Page navigator (`sc-v93-pages`, 38897)

Click the page indicator (top right). Small previews of every page: jump, drag to reorder, multi-select delete, insert a blank page at any position.

## Page Source (`pageSrcMdl`, 7889)

Tabs: **Page HTML**, **.scd**, **.uscd**. Buttons: Reload, Cancel, Apply. Edits the raw source of the document.

## Editor Widgets (`ewScript`, 39516)

Floating counters, tools and buttons from Insert > Editor & Settings > Editor Widgets. Position saved in `sc_editor_widgets_v1`, menu size `sc_ew_menu_size`, word goal `sc_ew_goal`, scratch note `sc_ew_note`.

| Group | Widgets |
| --- | --- |
| Counters | Word Count, Character Count, Selection Count, Page Counter, Reading Time, Count Panel, Word Goal, Writing Timer, Scroll Progress, Clock |
| Text | Alignment, Change Case, Clear Format, Current Font, Font, Font Size, Headings, Lists & Indent, Sub / Superscript, Text Styling, Colors |
| Tools | Clipboard, Find & Replace, Quick Insert, Insert Date, Scratch Note, Collage, Page Tools, Select All, Undo / Redo |
| App | Dictate, Export, Import, Import / Export, Print, Fullscreen, Sidebar, Theme, Top / Bottom, Zoom |

## Companion message API (`sc-companion-api`, 38502)

Lets the Oryn Companion browser extension drive the editor when the editor is framed.

- Request: `{ source:"oryn-companion", id, command, ...args }`
- Reply: `{ source:"sugarcane-editor", id, command, ok, ... }`
- Commands: `ping`, `newdoc {title, html}`, `insert {html}`, `open {docId, mode}`, `getdownload {docId, format}`.
- Security: only when framed, only from `window.parent`, only from a `moz-extension://` origin (then pinned to the first origin that talks). Replies go to the exact sender origin. All HTML passes an allowlist sanitiser that builds a new tree and never assigns input to `innerHTML`.
- Allowed tags: p br div span h1-h6 ul ol li a strong b em i u s sub sup blockquote pre code table thead tbody tfoot tr th td img hr figure figcaption. Dropped: script, style, iframe, object, embed, form, input, textarea, select, button, svg, math, audio, video, canvas, and similar.
- `getdownload` captures blob downloads and returns them to the caller instead of saving.
