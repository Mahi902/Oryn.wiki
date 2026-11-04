# Source 29: Collaboration Core, Part 4: Mentions, Remote Cursors, Collaborate Dropdown, Chat Widget, Host Config Panel, Public API (lines 36315-36923)

Continues [[Source 28|Sugarcane-Editor-Source-28-Collab-Gates-Chat-PeerJS-Handshake-Moderation]]. This page closes the `SCCollab` IIFE (ends at line 36923 with `})();`). The next source starts with the `SCCtl` control-panel styles.

## @mentions

| Piece | Does |
| --- | --- |
| `lastSeenChatCount` | Chat length already processed. Set to `yChat.length` on first sync so joining a room with history never fires retroactive pings |
| `messageMentionsMe(text)` | Case-insensitive match for `@<full display name>` or `@<first word of name>`. Empty text or empty name = false |
| `checkForNewMentions()` | Slices `yChat` from `lastSeenChatCount`, updates the counter, then bails if no new messages, `mentionNotifsEnabled()` is off, or `SCCtl.chatNotifBlocked()`. For each new message (bad JSON skipped, **own messages skipped**) that mentions me: toast `<name> mentioned you in chat` (`Someone` fallback) |
| `highlightMentions(escapedText)` | Runs on **already HTML-escaped** text. Wraps `@word` (regex `(^|[\s(])@(\w+)`) in `<span class="sc-mention">`. Only wraps existing characters, never adds unescaped markup. Word characters only, so a name with spaces highlights just its first word |

## Local cursor broadcast

`selectionchange` (only while `connected`) is debounced **200 ms** into `broadcastLocalCursor()`:

1. Return if `SCCtl.hideCursor()` is true.
2. Need a selection range whose `startContainer` is a **text node** (type 3) inside `.page-content`, `.page-header-area` or `.page-footer-area`, with a binding (`bindings.get(editable)`) and a Yjs node (`b.nodeMap.get(textNode)`).
3. `Y.createRelativePositionFromTypeIndex(yText, startOffset)`, encoded with `Y.encodeRelativePosition`, then base64.
4. Presence payload `{name, color, pfpUrl, cursor}`. Host updates its own `peers` entry and sends to all open connections; guest sends to `hostConn`.

Only the **caret start** is shared; selections are not (no range highlight). Relative positions keep the caret correct while others edit.

## Remote cursor rendering

`renderRemoteCursors()` runs on a **250 ms interval**. It always clears all `.sc-remote-caret` first, and returns if not connected or `markersEnabled()` is off. For each peer with a `cursor` that is not me: decode relative position, `createAbsolutePositionFromRelativePosition(rel, doc)`, find the DOM text node by searching every binding's `nodeMap` for `abs.type`, skip if not a connected text node. Offset is clamped to text length.

Measuring trick: a collapsed range's `getBoundingClientRect()` is unreliable (WebKit returns zeros), so the range is extended by **one character** (forward if possible, else backward). Caret x = `rect.left` (forward) or `rect.right` (backward). A zero rect aborts.

Rendered as a `position:fixed` 2 px bar, `z-index:9999`, `pointer-events:none`, colored with the peer color, containing a small name label (`top:-18px`, 10 px white text on the peer color, `Guest` fallback). Appended to `body`.

A second interval, every **10 s**: host with at least one connection calls `broadcastRoster()` (self-heals missed roster updates).

## UI helpers

| Helper | Does |
| --- | --- |
| `esc(s)` | Escapes `& < > " '` |
| `pfpHtml(person, size=26)` | `.sc-avatar` with `<img>` (`referrerpolicy=no-referrer`) if `pfpUrl`, else a colored circle with the first letter uppercased (`?` fallback, `#999` default color) |
| `miniToggle(id, checked, onchange)` | `.toggle-switch` checkbox markup |
| `toggleDropdown()` | Toggles `#collabDropdown.open` and `#collabChevron.open`; re-renders on open |
| `toggleConfigDropdown()` | Same for `#collabConfigDropdown`/`#collabConfigChevron`; renders security, approvals, participants on open |
| `updateConfigSectionVisibility()` | `#collabConfigSbSection` shown only for the host. **Auto-opens once** per host session (`__scAutoOpened`) so the host finds it, without reopening it if they closed it; flag resets for non-hosts |
| `pagesForPermPicker()` | `[{uid, label:'Page N'}]` from `#editorArea .page`, skipping pages with no outer/uid |

## Collaborate dropdown: `renderDropdown()`

Always calls `updateCollabBanner()` first, then fills `#collabDropdownInner`. Three states:

**Identity row (all states).** Avatar plus: Google-signed-in users see name and `Signed in with Google`. Guests get a name input (max 24, `_onGuestNameInput`) and a color swatch button (`openColorChooser`, hidden `<input type=color>`, `_onGuestColorChanged`).

| State | Shows |
| --- | --- |
| **Awaiting approval** | `Waiting for the host to approve your request...` and **Cancel** (`cancelJoin`) |
| **Not connected** | Toggle `Require 4-digit password` (reveals a 4-digit input), toggle `Require approval to join`, **Start a session**, then Room code input (max 5, uppercase) and Password input (max 4) with **Join** |
| **Connected** | Banner `You're in view-only mode.` if role is `view`; banner `The host has limited which pages you can view.` if page mode is not `all`; the big room code; **Copy invite code**; `In this session (N)` peer list; three local toggles; chat; **Leave session** |

Peer list row: avatar, name, `ADMIN` badge if `p.admin`, tags `(host)` / `(you)`, and a `view` badge. Role is read from the shared `yRoles` map (not the presence payload) so guests see the same badges as the host.

Local toggles: `Show collaborator cursors`, `Mention notifications`, `Join and leave notifications` (see Source 28 keys).

Chat section: if chat is disabled for me, **everything** is hidden (no heading, pop button or history), only `Chat is hidden for you.` Otherwise a heading with a pop-out button (`Pop out into a floating window`); if popped, a note plus **Dock it back**; else the `#collabChatDock` mount. After rendering: append the widget into the dock (if not popped and not disabled), `refreshChatWidgetState()`, `renderChatLog()`.

## Chat widget

One **persistent** DOM node (`chatWidgetEl`, class `sc-chat`, children `#collabChatLog` and `#collabChatInputRow`) is **moved**, never recreated, between the sidebar dock and the floating window, so scroll position and the live log survive. `ensureChatWidget()` creates it once.

`refreshChatWidgetState()`: disabled -> `Chat has been disabled for you.`; otherwise an input `#collabChatInput` (placeholder `Message everyone...`, or `You are muted` and disabled if muted) plus send button; **Enter** calls `_sendChatClicked()`.

Floating window (`ensureChatFloat()`, class `sc-chat-float`, header `Collab Chat`, body `#collabChatFloatBody`, resize handle, appended to `body`):

| Function | Behavior |
| --- | --- |
| `wireChatFloatDrag()` | Pointer capture on the header (ignores button presses). Position clamped: x in `[0, innerWidth-60]`, y in `[0, innerHeight-40]`; sets `left/top`, `right:auto` |
| `wireChatFloatResize()` | Pointer capture on the corner handle. **Min 240 x 220** px |
| `popChat()` | `poppedOut = true`, move widget into the float, show it (`display:flex`), refresh, redraw dropdown |
| `dockChat()` | Only if popped: hide float, redraw (widget goes back to the dock) |

`renderChatLog()`: needs the log element and `yChat`. If `SCCtl.chatReadBlocked()`: `Chat is hidden by the host.` Otherwise parses every message (bad JSON dropped) and renders `<name>:` in the sender's color (all values escaped) followed by `highlightMentions(esc(text))`; appends `SCCtl.chatExtra()` HTML if provided; scrolls to bottom.

## Host config panel (`#collabConfigSbSection`)

**Security** (`renderConfigSecurity`, host only): `Require password` toggle plus a 4-digit input (shown only when enabled; digits only, max 4); `Require approval to join`; `Chat cooldown (sec)` (number input, `_setCooldownSeconds`, writes `cooldownMs` to `yChatSettings`); `Allow add-ons` with live status (`On - people running add-ons can join.` / `Off - anyone with add-ons enabled is turned away and asked to disable them.`) and a hint that an unverified add-on is arbitrary JavaScript in the same page, so leave it off unless you know what everyone runs.

**Approvals** (`renderConfigApprovals`): `None pending.` or one row per request with avatar, name, a check button (approve) and a cross button (deny).

**Participants.** Earlier versions stacked every person's settings end to end (taller than the sidebar). Now it shows **one card at a time**:

| Piece | Does |
| --- | --- |
| `cfgPartIndex`, `cfgPartQuery` | Current card index and search text |
| `configParticipantList()` | All peers except the host, sorted by name, filtered by name substring |
| `ensureConfigParticipantShell()` | Builds search box (with clear button), prev/next arrows, counter and `#collabPartCard` **once** (`__scShell`), so typing survives the frequent re-renders that Yjs observers trigger |
| `resetConfigParticipantShell()` | Resets index and query, restores `No one else has joined yet.` |
| `renderConfigParticipants()` | Schedules `SCAdmin.render()` (0 ms). Non-host: reset shell and stop. Host: clamp index, set counter `<name> - N of M`, disable arrows when fewer than 2, show hint `No one here matches that name.` / `No one else has joined yet.`, or the card |
| `_stepParticipant(dir)` | Wraps in both directions |

`participantCardHtml(p)` controls (all call host-only API, see below):

| Control | Backing store |
| --- | --- |
| Role: `Can edit` / `View only` | `yRoles` |
| Page access: `All pages` / `Specific pages...` (reveals a checklist of `Page N`, styled pick items with check icon) | `pagePerms.mode`, `pagePerms.pages` |
| `Can add pages` | `pagePerms.canAdd` |
| `Can delete pages` | `pagePerms.canDelete` |
| `Can download` | `downloadPerms` |
| `Muted (can't send chat)` | `muted` |
| `Chat hidden entirely` | `chatDisabled` |
| **Kick** / **Ban** buttons | `kickUser` / `banUser` |

The card also shows an `ADMIN` badge and whether the person runs add-ons (`p.addons.active`).

The dropdown and config sidebar are static HTML inside `.sidebar` and `.main-content`; nothing is relocated at runtime. `renderDropdown()` runs once on `DOMContentLoaded` (or immediately).

## Public API: `window.SCCollab`

Returned object, grouped:

| Group | Members |
| --- | --- |
| UI and session | `toggleDropdown`, `toggleConfigDropdown`, `leaveSession`, `setMarkersEnabled`, `setMentionNotifsEnabled`, `setJoinLeaveNotifsEnabled`, `popChat`, `dockChat`, `startSession`, `joinSession`, `cancelJoin`, `dismissBanner`, `getIdentity`, `pfpHtml`, `addonsActive`, `refreshPresence` |
| Moderation (host) | `approveJoinRequest`, `denyJoinRequest`, `kickUser`, `banUser`, `setRole(id, 'edit'/'view')`, `setCanAdd`, `setCanDelete`, `setPageAccessMode`, `togglePageAccessPage(id, uid, checked)`, `setDownloadAllowed`, `setMuted`, `setChatDisabled`. Each starts with `if (!isHost) return;` and writes inside a `'local'` transaction (page perms through `pagePermFor`/`setPagePerm`) |
| Internal handlers (`_` prefix, used by inline `onclick`) | `_startClicked`, `_joinClicked`, `_copyCode`, `_sendChatClicked`, `_onGuestNameInput`, `_onGuestColorChanged`, `_setPasswordEnabled`, `_setPasswordValue`, `_setRequireApproval`, `_setAllowAddons`, `_setCooldownSeconds`, `_onPartSearch`, `_clearPartSearch`, `_stepParticipant` |
| Hooks for `SCCtl` and `SCAdmin` | `_isHost`, `_inSession`, `_myId`, `_peer(id)`, `_peerList()`, `_allPeerIds()`, `_peerIds()` (open connections), `_sendTo(id, msg)` (host, returns bool), `_broadcastAll(msg)` (returns count sent), `_replyHost(msg)`, `_relay(id, msg)` (guest to host as `adm-relay` carrying the admin's email), `_rebroadcast()`, `_renderChat()`, `_admCollabState()`, `_admCollab(cmd, p)` |

Validation in the click handlers:

| Handler | Rule |
| --- | --- |
| `_startClicked` | With the password toggle on, the code must be **exactly 4 digits** (non-digits stripped) else toast `Enter a 4-digit password, or turn the password toggle off`. Starts with `passwordEnabled`, `password`, `requireApproval`. **`allowAddons` is not passed from here, so it starts off** |
| `_joinClicked` | Empty code: toast `Enter a room code first`. Otherwise `joinSession(code, password)` |
| `cancelJoin` | Closes `hostConn`, destroys `peer`, clears `awaitingApproval` and `connected`, redraws |
| `_copyCode` | Clipboard write, toast `Room code copied` |
| `_setPasswordEnabled(v)` | Sets the flag and re-renders security (note: unlike `admExec('pwOn')` it does **not** auto-generate a code) |
| `_admCollab(c, p)` | Host runs `admExec` directly (except `state`); a guest admin sends `adm-relay` to the host. `_admCollabState()` returns host state, `null` when disconnected (and clears the cache), else `admCollabCache` |

Duplicate keys: `_myId` is defined twice in the returned object (same behavior).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
