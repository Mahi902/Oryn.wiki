# Source 27: Collaboration Core, Part 2: Page Lifecycle, Shared Document State, Role and Permission Enforcement (lines 35288-35692)

Continues [[Source 26|Sugarcane-Editor-Source-26-Collab-Identity-Yjs-CRDT-Sync]]. All of this lives inside `SCCollab`. A recurring pattern: every shared piece has a **push** (local change to Yjs, inside `doc.transact(..., 'local')`) and an **apply** (Yjs to local, wrapped in `applyingRemote = true` so it is not echoed back).

## Page lifecycle

| Function | Does |
| --- | --- |
| `pageEntry(uid)` | Gets or creates `yPages[uid]` = Map with fresh `XmlFragment`s `content`, `header`, `footer`; appends uid to `pageOrder` if missing |
| `uidFromOuter(outer)` | `outer.id` without the `pageOuter` prefix |
| `bindPageOuter(outer)` | `bindEditable` on `.page-content`, `.page-header-area`, `.page-footer-area` with the matching fragments, then `applyPagePermissionEnforcement()` |
| `unbindPageOuter(outer)` | Unbinds those three regions |
| `scanExistingPages()` | Binds every `#editorArea .page-outer` |
| `buildMissingPagesFromDoc()` | For every uid in `pageOrder` without a DOM page: `_buildPageOuter(uid)`, inserts it before `.add-page-btn` (or appends), `certMintForPage(page)`, binds, finally `_refreshPageState()` |
| `removeExtraPagesFromDoc()` | Removes DOM pages whose uid is not in `pageOrder` (unbind, `certRevokeForPage`, remove). **Never removes all pages** (returns if the removal list is as long as the page list) |
| `watchPageLifecycle()` | `MutationObserver` on direct children of `#editorArea`: an added `.page-outer` is bound; a removed one is unbound and, if connected, its uid is deleted from `pageOrder` and `pages` |

## Global style

All pages share one style. `sanitizeSharedStyle(v)` removes any `visibility:` declaration from a style string (and tidies `;`). It is applied **both outgoing and incoming** so a room already polluted with a hidden value self-heals (see page restriction below).

| Piece | Does |
| --- | --- |
| `currentRepresentativeStyles()` | Samples the **first** `.page-content` style, first `.page` style, first `.watermark` style and text: `{pageContent, page, watermarkStyle, watermarkText}` |
| `pushGlobalStyleIfChanged()` | Compares to `globalStyle` map; writes changed keys in one transaction |
| `applyGlobalStyleLocally()` | Sets the shared style attributes on **every** `.page-content` and `.page`, and style and text on every watermark, only where different |
| `watchGlobalStyle()` | `yGlobal = doc.getMap('globalStyle')`. Remote change applies locally. A `MutationObserver` on `#editorArea` (style attributes, text, child list, subtree) pushes after **150 ms**. If the map is empty it pushes the local style, else it applies the shared one |

## Custom fonts

| Piece | Does |
| --- | --- |
| `pushLocalCustomFonts()` | Adds fonts from `S.fonts` (name -> data URL) missing from the `customFonts` map |
| `applyRemoteFont(name, dataUrl)` | If not already in `S.fonts`: stores it and loads a `FontFace` from the data URL into `document.fonts` (errors ignored) |
| `watchCustomFonts()` | Creates `customFonts` map, applies existing fonts, observes changes, sets `SCHooks.onFontLoaded` to push after 300 ms, pushes now, and **polls every 8 s** |

Fonts are only ever added (never removed) and travel as full data URLs inside the CRDT.

## Title

`watchDocTitle()`: `meta` map key `title` mirrors `#docTitle`. Local `input` pushes immediately. Remote change sets the input (guarded) then `scheduleAutoSave()` and `syncTitleToRecents()` if they exist. First joiner view: pushes local title if none exists, otherwise takes the shared one.

## Page numbering

`pageNumbering` map holds: `enabled`, `position` (default `top-center`), `formats` (JSON of the Set), and the control values `pages`, `start`, `size`, `color`, `highlight` (inputs `pnPages`, `pnStart`, `pnSize`, `pnColor`, `pnHighlight`). `pushPageNumberingState()` writes changed keys; `applyRemotePageNumbering()` updates `PN`, the inputs and calls `renderPageNumbers()`. Hooked through `SCHooks.onPageNumbers`.

## Custom margin designs

`cmarg` map: `enabled`, `active` (JSON), `custom` (JSON). Apply: updates `CMARG`, checkbox `#customMarginsEnabled`, section `.active` class, loads the margin library if enabled and not loaded, `renderCmargActiveList()`, `applyPageMarginDesigns()`. There is no central setter to hook, so local changes are detected by **polling every 2 s**.

## Locked images

`resyncLockedImgsFromDom()` re-adds every `img.img-locked` to `S.lockedImgs` (the lock state travels through the image's class in the synced DOM).

## Moderation helpers

| Function | Does |
| --- | --- |
| `myRole()` | Host is always `edit`; others read `roles[myDeviceId]`, default `edit` |
| `defaultPagePerm()` | `{mode:'all', pages:[], canAdd:true, canDelete:true}` |
| `pagePermFor(deviceId)` | Host id or missing data gets the default; stored as JSON (parse errors fall back to default) |
| `myPagePerm()`, `setPagePerm(id, perm)` | Own permission (host: default) / writes JSON into `pagePerms` |
| `myDownloadAllowed()` | Host true; others need a truthy `downloadPerms[myDeviceId]` (**downloads default to off for guests**) |
| `hostDeviceId()` | Value of `_hostDeviceId` |

## Enforcement

`applyRoleEnforcement()`: `view` = connected and role is `view`. Uses the app's real viewing mode: `setEditorMode('viewing')` if not already viewing; on release, back to `'editing'` only if viewing was forced by collab (`VW.__scForced`). Without `setEditorMode` it toggles body class `sc-view-only`. Then `applyCollabViewLock(view)`.

`applyCollabViewLock(locked)` (on `#viewingPanel`): locked adds body class `sc-collab-view-locked`, hides the Editing/Viewing toggle row (`.vp-mode-row`) and inserts a row `#scViewLockRow` with **Leave** (`SCCollab.leaveSession()`) and **Chat** (`SCCollab.popChat()`, omitted if chat is disabled for me). Unlocked removes all of it. Reason: native viewing mode collapses the sidebar and hides the Collaborate dropdown, so Leave and Chat need a reachable place.

`applyPagePermissionEnforcement()` (connected only): for each page, allowed if `mode === 'all'` or the uid is in `perm.pages`. A restricted page gets class `sc-page-restricted` on `.page-outer` and an overlay `.sc-page-restricted-overlay` with text `You don't have access to view this page.` It deliberately uses a class, not an inline style on `.page-content`, because that style is sampled as the global style and once hid every page for everyone. It also clears any stray inline `visibility` on page content. Ends with `updateActionButtonStates()`.

`updateActionButtonStates()`:

| Control | Rule |
| --- | --- |
| `.add-page-btn` | Disabled unless not connected, host, or `canAdd`; title `You don't have permission to add pages` |
| Export button (`.top-bar .action-btn` with `openExportModal()`) | Disabled unless not connected, host, or download allowed; title `Downloads are disabled by the host` |
| `#importBtn` | **Disabled for everyone, host included, while connected**; title `Import is disabled while collaborating` |

Continues with action gates (add/delete page, download, import, new document) in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
