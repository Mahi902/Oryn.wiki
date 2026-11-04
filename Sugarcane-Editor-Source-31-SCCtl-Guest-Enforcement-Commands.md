# Source 31: SCCtl, Part 2: Guest-Side Enforcement, Command Runner, Chat/Identity Hooks (lines 37250-37656)

Continues [[Source 30|Sugarcane-Editor-Source-30-SCCtl-Admin-Ability-Host-Permissions-UI]]. This is the code that runs on the **controlled user's** device. `S0` is the latest settings object received (`ctl-state`); `G` is guest runtime state (original functions, wrapped set, timers, listeners, counters, overlay/banner/watermark nodes).

## Receiving

`onMessage(msg)`: `ctl-state` -> `S0 = msg.s`, `applyAll()`. `ctl-cmd` -> `runCmd(c, p)`. `hostSend(msg)` replies to the host via `SCCollab._replyHost`, **unless** `S0.adAllowReport === false`.

`applyAll(heal)`: `patchGlobals()`, `installGuardsOnce(heal)`, `applyDom()`; then runs `S0.onLoadJs` once per distinct value (not during a heal pass). A comment records a past bug: `applyAll` once called a missing `applyDom()`, so state arrived but nothing was enforced. `installGuardsOnce` re-installs only if `JSON.stringify(S0)` changed (or not a heal).

`applyDom()` creates/updates `<style id="scctlStyle">` with `css()`, then `applyEditable()`.

## `css()`: settings to stylesheet

| Setting | Rule |
| --- | --- |
| `blur` | `#editorArea{filter:blur(6px)}` |
| `grayscale` / `invert` / `rainbow` | `html` filter / hue-rotate animation 6 s |
| `hideDoc` | `.page-content{visibility:hidden}` |
| `noSelect`, `noDrag` | `user-select:none`; `-webkit-user-drag:none` |
| `noMouse`, `freeze` | `body{pointer-events:none}` |
| `noScroll` | `overflow:hidden` on html, body, `#editorArea` |
| `compact` / `bigText` | Sidebar and toolbar font 11 px / 17 px |
| `rtl`, `noAnim`, `slowAnim` | `direction:rtl`; kill animations; 3 s animations, 1.5 s transitions |
| `flip`, `mirror`, `rotate` | Combined `transform`: `rotate(180deg)`, `scaleX(-1)`, `rotate(1.5deg)` |
| `shake` | Keyframe translate animation |
| `lowOpacity` | Sidebar and toolbar 50% |
| `bigCursor` / `hideCursor` | 48 px SVG cursor / `cursor:none` |
| `showGrid` | Fixed `body::after` grid overlay |
| `font` | Forces font family everywhere (unless `(default)`) |
| `zoomPct` | `#editorArea{zoom}` |
| `accent`, `bgColor`, `customCss` | `--ui-accent`, body background, raw CSS |
| `ui_*` | Hides each `UIHIDE` selector (`scrollHide` is a full rule, not a selector) |
| `hideSelectors` | Each valid line hidden (validated with `querySelector` on a fragment) |

It also **hides buttons** whose `onclick` contains a blocked function name: feature `fns`, `blockedFns` (identifier-checked), `pgNoAdd` (`addNewPage`, `addPageAfter`, `addPageBefore`), `pgNoDelete` (`deletePage*`), `pgNoDup`, `pgNoReorder`, `pgNoMargins`, `pgNoBg`, `pgNoNumbering`, `noLeave` (`leaveSession`), `noDownload` (download buttons, export format buttons, `EXPORT_FNS`), `noZoom` (`#zoomDisplay`), `noDark` (`#themeBtn`). Also hides `.page-outer[data-scctl-hide]` and `.sb-section[data-scctl-pglock]`.

## Function and API patching

`wrapFn(path)`: replaces `window.<path>` (dotted paths allowed) once (tracked in `G.wrapped`, original in `G.origFns`) with a wrapper that toasts `Blocked by host: <key>` and returns undefined when `blockedNow(key)`.

`blockedNow(key)` is true if the key is in `blockedFns`, or `noDownload` + export fn, `noZoom` + zoom fn, `noLeave` + `SCCollab.leaveSession`, the `pgNo*` rules (`pgxMovePage`, `pgxDuplicatePages`/`pgxDuplicateSelected`, `toggleMarginsExpand`, `toggleBgExpand`, `togglePageNumberingExpand`), or any enabled feature whose `fns` include it.

`patchGlobals()` (once for the heavy parts): wraps every possibly-blocked function; patches `document.execCommand` (checks `cmdBlocked(c)`; enforces `lmUndo`); wraps `alert`, `prompt`, `confirm` (`noAlertBlock`, `noPrompt`, `noConfirm`), `window.open` (`noNewTab`), `fetch` (`noFetch`, rejects `Blocked by host`), `XMLHttpRequest.open` (`noXHR`), `setInterval` (`noTimers`, returns 0), `Function` and `eval` (`noEval`, throws `EvalError`), `WebSocket` (`noWS`), `Storage.setItem` (`noLS`), `navigator.clipboard.writeText/readText` (`noClipboard`). Saves `G.nativeAlert`, `G.nativeConfirm`, `G.OrigFunction`, `G.OrigNotif`. Also wraps `showToast` once to apply `ntMuteAll`, `ntNoErrors`, `ntNoPeerEvt` (matches `joined|left|disconnected`), mention suppression, always letting **host toasts** through (`G.hostToast`).

`cmdBlocked(c)`: in `blockedCmds`; or `readOnly`/`freeze` (everything except `copy`, `selectAll`); or an enabled feature whose `cmds` include it.

## `installGuards()`: listeners and timers

Clears old listeners/timers first (`on()` registers capture-phase document listeners tracked in `G.listeners`; `G.timers` use the pre-patch `_si`).

| Guard | Effect |
| --- | --- |
| `noDark` | Cancels clicks on `#themeBtn` |
| `noContext` | Cancels `contextmenu` |
| `noDrop`/`noDrag` | Cancels `drop`, `dragover`, (`dragstart`) |
| `noWheelZoom` | Cancels Ctrl+wheel (non-passive) |
| **keydown** (installed if any related setting) | `noKeys`/`freeze` block all keys except in the host dialog input `#scctlInp`; `noF12` blocks F12 and Ctrl/Cmd+Shift+I/J/C; `adNoInspect` blocks Ctrl+U/S/P; `noFullscreen` blocks F11. Inside `#editorArea`: `readOnly` blocks everything except Ctrl+C/A and navigation keys; `noEnter`, `noBackspace` (also Delete), `noTab`, `noShortcuts` (any Ctrl/Cmd); per-feature shortcut blocks (B, I, U, Z, Y/Shift+Z, A, C, X, V, P); `f_typing`; `lmUndo`; `lmRate` (sliding 1 s window); `lmEditsOn` (total keystroke cap); `maxCharsOn` (per `.page-content` text length); `slowType` (re-inserts the key via `insertText` after `slowMs`); `upper`/`lower` (cancel and insert case-forced text) |
| **beforeinput** | Blocks by `inputType`: typing, paste/drop, bold/italic/underline, undo/redo; counts `lmUndo` and `lmEditsOn` (toasts `Undo limit reached`, `Edit limit reached`) |
| **paste** | `f_paste` blocks; `lmPaste` blocks over-size (`Paste too large`); `noPasteRich` forces plain-text `insertText` |
| `f_copy`, `f_cut` | Cancel those events |
| `lmClicks` | Sliding 1 s click cap |
| `adLog` | Counts clicks/keys and periodically sends a `log` reply |
| `noClose`/`noReload`/`noLeave` | One `beforeunload` handler that prompts |
| `lmBlurPause` | Freeze while tab hidden |
| `noTabSwitch` | Flashes the tab title with a warning prefix while hidden |
| `lmIdle` | Freeze after `lmIdleSec` of no activity (mouse, down, touch update `lastAct`) |
| `lmSession` | After `lmSessionMin` minutes shows an overlay `Your session time limit has been reached.` |
| `pgLockScroll`/`pgReadFirst` | Resets `#editorArea.scrollTop` to 0 every 500 ms |
| `noFullscreen` | Exits fullscreen every 800 ms |
| `adBeacon` | Sends a `beat` reply every 5 s |
| `adSelfHeal` | `applyAll(true)` every 3 s (re-applies rules if tampered with) |

## Chat and identity hooks (used by `SCCollab`)

| Hook | Behavior |
| --- | --- |
| `chatExtra()` | Renders host chat lines (`G.hostChat`, last 50) as chat messages |
| `hiddenFromOthers(id)` | Host: `store[id].idNoPresence` (roster filtering) |
| `joinSilenced(name)` | True if any stored user with `idNoJoinNotif` has that display name |
| `chatOut(text)` | Returns `null` (cancel, with toast) or transformed text. Order: `chNoSend` -> `Chat is disabled by the host`; `chMaxLen` -> `Message too long (max N)`; `chCooldown` -> `Wait Ns before sending again`; `chNoMention` -> `@mentions are disabled`; strip links to `[link removed]` (`chNoLinks`); strip emoji (`chNoEmoji`); mask `chBadWords` with `*` (`chProfanity`); uppercase (`chCaps`); prepend `chPrefixText` |
| `chatReadBlocked()` | `chNoRead` |
| `chatNotifBlocked()` | `chNoNotif` or `ntNoMention` |
| `idLocked('name'/'color')` | Lock or forced value present |
| `ident(r)` | Applies `idForceName` (24 chars), `idForceColor` (validated hex, `#` added), `idLockPfp` (null picture), `idBadge` (appends ` [text]`, 12 chars) |
| `hideCursorNow()` | `idNoCursor` |

## Page locks and DOM extras (`applyPageLocks`, `applyEditable`)

`applyPageLocks()`: for each `.sb-section`, reads its `.aw-header-label` text and sets `data-scctl-pglock` when a matching rule is on: `pgNoBg` (background), `pgNoMargins` (margin), `pgNoNumbering` (numbering), `pgNoSize` (size), `pgNoOrient` (orient). `pgNoRename` makes `#docTitle` read-only (and restores it when turned off).

`applyEditable()` also handles: identity refresh when identity rules change, the **watermark** overlay (fixed, `z-index:2147479000`, text `watermarkText`), the persistent **banner** (`ntBannerText`, `ntBannerColor`), tab **title prefix** (`[prefix] title`, original remembered), the **frozen overlay** (`You have been frozen by the host.` or `Editing is paused.` if `adHideCmd`), `adBlockGeo` (no-op geolocation), `adBlockNotif` (removes/restores `Notification`), `adBlockSw` (rejects service worker registration), `adShareUA` (sends user agent, viewport and language once).

`showOverlay(text, persist)` / `removeOverlay()` manage `#scctlOverlay` (non-persistent ones are dismissible by click). `execJs(code, reply)` runs code with the **original** `Function`, supports promises, and replies `ERROR: ...` on failure.

## Command runner `runCmd(c, p)`

Every command first calls `side()` (host-notification side effects: `ntSound` beep, `ntVibrate`, `ntTitleFlash`, `ntDesktop` notification).

| Command | Effect |
| --- | --- |
| `alert` | Native alert (original), title + text |
| `toast` | Host toast (bypasses muting), level from `p.level` |
| `dialog`, `confirm` (Yes/No), `prompt` (input, `Send`) | `dialog()`; confirm/prompt reply to the host |
| `banner` | Persistent banner for **12 s** |
| `overlay` | Full-screen message |
| `notify` | Desktop Notification if granted; if denied, unsupported or permission refused it **falls back to a toast/alert** (a remote command is not a user gesture, which silently failed in an earlier version) |
| `speak` | Speech synthesis |
| `hostchat` | Adds a line to the chat as "Host" plus a toast, `_renderChat()` |
| `title`, `console`, `sticky`, `confetti` | Tab title; styled console log; floating note; 80 falling pieces |
| `eval` | `execJs(code, reply)` |
| `clearAll` | Reset `S0`, `applyAll`, remove dialogs/overlays/banners |
| `action` | `doAction(a)` |

`doAction(a)`: `reload`, `scrollTop`, `scrollBottom`, `focusEditor`, `blurEditor`, `selectAll`, `clearSel`, `undo`, `redo`, **`clearDoc`** (resets every page's content to an empty paragraph and fires `input`), `darkOn`/`darkOff`, `fullscreenOn`/`Off`, `print`, `copyDoc`, `shakeNow`, `flashNow`, `beep`, `vibrate`, `clearStorage` (`localStorage.clear()`), `ping` (replies `pong`), `screenshotInfo` (viewport, DPR, scroll), `getDoc` (first 4000 chars of text), `getPage` (current page index), `toggleChat`, `openSidebar`/`closeSidebar`.

## Host receiving replies: `onReply(from, msg)`

Ignored unless the user's `adAllowReport` is on. `beat` is silent. Everything else is logged (`◀ kind: value`, 300 chars) and for `eval`, `confirm`, `prompt`, `doc`, `page`, `viewport`, `pong`, `ua` also toasted as `<name> -> kind: value`.

## Exported API

`open`, `close`, `tab`, `set`, `renderPane`, `send`, `quick`, `runJs`, `saveOnLoad`, `snip`, `saveBlocks`, `addBlocks`, `action`, `copyToAll`, `exportJson`, `importJson`, `broadcast`, `preset`, `resetAll`, `onMessage`, `onReply`, `pushState`, `chatExtra`, `redo`, `chatOut`, `chatReadBlocked`, `chatNotifBlocked`, `idLocked`, `ident`, `hideCursor`, `hiddenFromOthers`, `joinSilenced`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
