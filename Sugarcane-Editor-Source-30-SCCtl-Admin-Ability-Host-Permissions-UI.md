# Source 30: SCCtl, Part 1: "Admin Ability" Per-User Remote Control, Permission Catalog and Host UI (lines 36924-37249)

Follows [[Source 29|Sugarcane-Editor-Source-29-Collab-Cursors-Dropdown-Chat-UI-Config-Panel-API]]. Lines 36924-36969 are CSS for the SCCtl modal; the script is `window.SCCtl` (lines 36970-37656, IIFE). It lets a **host or verified admin** push per-user rules and one-shot commands to a collaborator over the collab connection. Guest-side enforcement is in [[Source 31|Sugarcane-Editor-Source-31-SCCtl-Guest-Enforcement-Commands]].

## CSS (36925-36969)

| Selector | Role |
| --- | --- |
| `#scCtlModal` | Fixed full-screen overlay, `z-index:2147483000`, hidden until `.open` (flex-centered) |
| `#scCtlBox` | Dialog `min(880px,96vw)` x `min(86vh,760px)`, rounded; `body.dark` variant |
| `#scCtlHead`, `.nm`, `#scCtlSearch` | Header with user name and a permission search box (wraps on <=640px) |
| `#scCtlBody`, `#scCtlTabs` (170 px, left), `.scctl-tab(.on)`, `#scCtlPane` | Two-column layout: tab list and scrolling pane |
| `.scctl-row`, `.scctl-area`, `.scctl-sec`, `.scctl-grid` | Setting row, monospace textarea, small uppercase section label, wrapping button grid |
| `.scctl-btn` (`.pri`, `.dng`), `#scCtlLog` | Buttons and the result log |
| `.scctl-search-result` (+ `.label`, `.group`), `.scctl-search-empty` | Search result buttons |
| `.scctl-banner`, `.scctl-overlay`, `.scctl-dialog` | Guest-side elements (see Source 31) |
| `.sc-cfg-editperm` | Style for the host's per-user "edit permissions" button |

All colors use the app's HSL theme variables (`--sc-h`, `--sc-s`, `--sc-l`, `--sc-th`...), so the panel follows the accent.

## State model (host side)

| Name | Holds |
| --- | --- |
| `C()` | `window.SCCollab` |
| `_si` | `setInterval` bound **before** guest-side patching, so SCCtl's own timers are never blocked by `noTimers` |
| `store` | `deviceId -> settings` object |
| `logs` | `deviceId -> [last 60 lines]` (timestamped) |
| `curId`, `curTab`, `searchQuery` | Open user, active tab, search text |
| `lastOp[id]` | Last operation `{type:'cmd'/'set'/'state'}` for **Redo** |
| `DEFAULTS` | Built from every control's default, plus `blockedFns`, `blockedCmds`, `hideSelectors`, `onLoadJs` (all `''`) |
| `E(s)` | HTML escape |

`get(id)` = `DEFAULTS` merged with `store[id]`. Control tuples: `B(key,label,default)` bool, `T` text, `N` number, `S(key,label,options,default)` select.

## Feature catalog (`FEATURES`)

Each `FEATURE(key, label, fns, cmds)` names the **global functions** and **`execCommand` commands** a block stops (setting `f_<key>`):

| Key | Label | Blocks |
| --- | --- | --- |
| `typing` | Typing / text input | `insertText`, `insertParagraph`, `insertLineBreak`, `delete`, `forwardDelete` |
| `bold` `italic` `underline` `strike` | Basic marks | `bold`, `italic`, `underline`, `strikeThrough` |
| `sub` | Sub/superscript | `subscript`, `superscript` |
| `fontname` `fontsize` | Font | `fontName`, `fontSize` |
| `forecolor` `hilite` | Colors | `foreColor`; `hiliteColor`, `backColor` |
| `align` | Alignment | `justifyLeft/Right/Center/Full` |
| `lists` `indent` `heading` | Structure | `insertOrderedList`, `insertUnorderedList`; `indent`, `outdent`; `formatBlock` |
| `undo` `redo` `clear` | History/clear | `undo`; `redo`; `removeFormat` |
| `cut` `copy` `paste` `selall` | Clipboard/select | `cut`, `copy`, `paste`, `selectAll` |
| `table` `image` `link` | Insert (functions) | `insertTable`; `insertImage`; `insertLink` |
| `hr` `html` | Insert (commands) | `insertHorizontalRule`; `insertHTML` |
| `print` | Print | `printDoc` |
| `export` | Export (all formats) | `EXPORT_FNS` |
| `share` | Share template | `shareTemplate` |
| `sidebar` | Toggle sidebar | `toggleSidebar` |
| `mode` | Switch editor mode | `setEditorMode` |

`EXPORT_FNS`: `exportUSCD`, `openExportModal`, `doExport`, `doExportWithOpts`, `exportDOCX`, `exportPDF`, `exportJPG`, `exportTXT`, `exportPDFNative`, `exportPDFStructured`, `exportTXTWithOpts`. `ZOOM_FNS`: `adjustZoom`, `resetZoom`. `THEME_FNS`: empty.

`UIHIDE` (`ui_<key>` toggles, each a CSS selector): sidebar `.sidebar`, collab banner, page indicator, toolbar, chat widget (dock/float), other users' cursors, ruler, status bar/zoom display, all images, all tables, all links, page numbers `.page-num-stamp`, headers, footers, scrollbars.

## Tab catalog (`TABS`)

Every row is one setting key. Tabs, with their notable keys:

**General** (20): `readOnly`, `freeze`, `blur`, `grayscale`, `invert`, `hideDoc`, `noSelect`, `noContext`, `noDrag`, `noDrop`, `noKeys`, `noMouse`, `noScroll`, `noWheelZoom`, `noF12`, `noClose`, `noLeave`, `noReload`, `noTabSwitch`, `noFullscreen`.

**Editing**: `Block:` toggles for the first 24 features; `maxCharsOn`+`maxChars` (5000), `noPasteRich`, `noAutoCorrect`, `upper`, `lower`, `noEnter`, `noBackspace`, `noTab`, `slowType`+`slowMs` (150), `noShortcuts`.

**Features**: `Block:` toggles for the remaining features; `noZoom`, `noDark`, `noDownload`, `noNewTab`, `noClipboard`, `noPrompt`, `noConfirm`, `noAlertBlock`, `noFetch`, `noXHR`, `noWS`, `noLS`, `noTimers`, `noEval`.

**Interface**: `Hide:` toggles for each `UIHIDE` item; `compact`, `bigText`, `rtl`, `noAnim`, `slowAnim`, `forceDark`, `forceLight`, `flip`, `mirror`, `rotate`, `shake`, `rainbow`, `lowOpacity`, `bigCursor`, `hideCursor`, `showGrid`, `watermark`+`watermarkText` (`Host-controlled`), `font` (select: default, Arial, Georgia, Courier New, Comic Sans MS, Times New Roman, Verdana, Impact), `zoomPct`, `accent`, `bgColor`, `customCss`.

**Pages**: `pgNoAdd`, `pgNoDelete`, `pgNoReorder`, `pgNoDup`, `pgNoRename`, `pgNoMargins`, `pgNoSize`, `pgNoOrient`, `pgNoBg`, `pgNoNumbering`, `pgNoHeader`, `pgOnlyFirst`, `pgHideOdd`, `pgHideEven`, `pgLockScroll`, `pgReadFirst`, `pgMax` (0 = all).

**Chat**: `chNoSend`, `chNoRead`, `chNoMention`, `chNoLinks`, `chNoEmoji`, `chCaps`, `chProfanity`+`chBadWords` (comma list, default `badword`), `chMaxLen`, `chCooldown`, `chNoSound`, `chNoNotif`, `chPrefix`+`chPrefixText` (`[Guest]`).

**Identity**: `idLockName`, `idForceName`, `idLockColor`, `idForceColor`, `idLockPfp`, `idNoCursor`, `idNoPresence`, `idBadge`+`idBadgeText` (`VIP`), `idNoJoinNotif`.

**Notify**: `ntMuteAll`, `ntNoPeerEvt`, `ntNoErrors`, `ntNoMention`, `ntSound`, `ntVibrate`, `ntDesktop`, `ntTitleFlash`, `ntTitlePrefix`, `ntPersistBanner`+`ntBannerText` (`Message from host`)+`ntBannerColor` (`#1976d2`).

**Limits**: idle freeze `lmIdle`/`lmIdleSec` (300), session cap `lmSession`/`lmSessionMin` (30), key rate `lmRate`/`lmKeysPerSec` (8), click rate `lmClicks`/`lmClicksPerSec` (6), `lmPaste`/`lmPasteChars` (500), `lmImgSize`/`lmImgKb` (500), `lmUndo`/`lmUndoMax` (10), `lmEditsOn`/`lmEdits` (1000), `lmBlurPause`.

**Advanced**: `adLog`, `adBeacon`, `adShareUA`, `adNoInspect`, `adSelfHeal`, `adHideCmd`, `adAllowReport` (**default true**), `adBlockSw`, `adBlockGeo`, `adBlockNotif`.

Special-purpose tabs with no key list (`ALLTABS` order): General, Editing, Features, Interface, Pages, Chat, Identity, Notify, Limits, Advanced, **Messages**, **Remote JS**, **Block JS**, **Actions**, **Sync**.

## Sending: core functions

| Function | Does |
| --- | --- |
| `ctlSend(id, msg)` | Self-target: calls `onMessage` locally. Host: `SCCollab._sendTo`. Guest admin: `SCCollab._relay` (host verifies email and forwards) |
| `set(id, k, v)` | Updates `store`, records `lastOp`, `pushState` |
| `pushState(id)` | Sends `{t:'ctl-state', s: get(id)}` (full settings object each time) |
| `cmd(id, c, p)` | Records `lastOp`, sends `{t:'ctl-cmd', c, p}`, logs `▶ c` or `✖ (offline) c` |
| `log(id, s)` | Timestamped line, max 60, mirrored into `#scCtlLog` |
| `redo()` | Replays `lastOp` (cmd, set or whole preset state); toast `Nothing to redo yet` if none |
| `toast(m,t)` | `showToast` wrapper |

## Modal UI

`ensureModal()` builds `#scCtlModal` once (click on the backdrop closes). `open(id)` first requires `SCAdmin.require()` (admin gate) if present, then `openRaw`. `close()`, `resetAll()` (confirm `Reset every permission for this user to default?`, clears store, pushes state, sends `clearAll`).

`renderTabs()`, `tab(t)`, `search(q)`, `findSetting(tab,key)` (jump to a tab and locate the row by `data-scctl-key`). Search matches `key + label + tab name`, case-insensitively, across **all** `TABS`, showing `N matching permission(s)` with a button per hit.

`ctlHtml(control, values)` renders by type: bool = toggle switch, num = number input (`parseFloat || 0`), sel = select, else text input; every row carries `data-scctl-key` and `data-scctl-label`.

`renderPane()` special tabs:

| Tab | Content |
| --- | --- |
| **Messages** | Title + text fields. Buttons: Alert (blocking), Toast info/success/error, Modal dialog, Confirm (reply to me), Ask a question (reply to me), Banner (top), Full-screen overlay, Desktop notification, Speak aloud (TTS), Insert as chat message from "Host", Set tab title, Console message, Floating sticky note, Confetti. Quick presets: `Please stop editing.`, `Check page 1.`, `Take a break!`, `Great work!`, `Pay attention please.`, `I am about to end the session.` |
| **Remote JS** | Textarea; **Run now**, **Run & show result to me**, **Save as "run on every load"**, clear onload; snippet buttons (page title, count chars, word count...); result log |
| **Block JS** | Three textareas: blocked global functions (comma/newline), blocked `execCommand` commands, CSS selectors to hide. **Apply** plus quick-add sets (print/export/share; insert image/table/link) |
| **Actions** | One-shot actions grid (see list in Source 31) and a **Danger zone** with Kick and Ban |
| **Sync** | Apply to ALL users, Export JSON, Import JSON, Broadcast message to everyone; **Presets** |

Helpers: `send(kind, sub)` (needs title or text, else `Write a message first`; sends `{text,title,level}`), `quick(q)` (info toast), `runJs(show)` (`eval` command, `reply` flag), `saveOnLoad()`, `snip`, `saveBlocks()` (three `set` calls), `addBlocks(list)`, `action(a)`, `copyToAll()` (copies the current user's store to every other peer), `exportJson()` (clipboard, else `prompt`), `importJson()` (`Invalid JSON` on parse failure), `broadcast()` (toast to everyone, reports count).

### Presets (replace, not merge, the user's settings)

| Preset | Sets |
| --- | --- |
| `lockdown` | `readOnly`, `noContext`, `noKeys`, `chNoSend`, `noClose`, block print and export |
| `typing` | Blocks formatting/insert features, leaves typing |
| `noformat` | Blocks marks, fonts, colors, alignment; `noPasteRich` |
| `quiet` | `chNoSend`, `chNoRead`, `ntMuteAll`, `ntNoPeerEvt`, `ntNoMention`, `chNoNotif`, `chNoSound` |
| `exam` | `noPasteRich`, block paste/copy/cut, `noContext`, `noF12`, `noTabSwitch`, `chNoSend`, `adNoInspect`, `lmBlurPause` |
| `prank` | `upper`, `rainbow`, `bigCursor`, `watermark` (`Hello from the host!`) |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
