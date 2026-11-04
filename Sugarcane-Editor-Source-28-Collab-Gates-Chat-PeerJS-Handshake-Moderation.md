# Source 28: Collaboration Core, Part 3: Action Gates, Chat, PeerJS Handshake, Roster, Moderation, Banner (lines 35693-36314)

Continues [[Source 27|Sugarcane-Editor-Source-27-Collab-Document-State-Moderation-Enforcement]]. Still inside `SCCollab`. Transport is **PeerJS star topology**: the host is the hub and relays; guests only ever talk to the host.

## Action gates

`gateRules` is a map `name -> [checkFn, deniedMessage]`. `SCHooks.gate(name)` returns `true` if there is no rule, or not connected, or `checkFn()` passes; otherwise it toasts the message (type `error`) and returns `false`. Other code calls `SCHooks.gate('fnName')` at the top of the real entry point. **The host is never gated** (each check is `isHost || ...`).

`installActionGates()` runs once (`gatesInstalled`), registers the rules, then `updateActionButtonStates()`:

| Gated function | Passes when | Denied message |
| --- | --- | --- |
| `addPageAfter`, `addPageBefore`, `addNewPage`, `pgxAddPageAt` | host or `myPagePerm().canAdd` | You don't have permission to add pages |
| `_executeDeletePage`, `deletePageManagerPage`, `pgxDeletePagesExec` | host or `myPagePerm().canDelete` | You don't have permission to delete pages |
| `pgxMovePage` | **never** (even host) | Reordering pages isn't available while collaborating |
| `openExportModal`, `exportSCD`, `exportSCDWithOpts`, `exportUSCD`, `exportImgWithOpts` | `myDownloadAllowed()` | Downloads are disabled by the host |
| `openImportModal` | **never** (even host) | Import is disabled while collaborating |
| `recCreateNew`, `createDocFromPageManagerSelection` | **never** | Can't start a new document while collaborating |

Gates are installed on first sync (guest) or at session start (host).

## Recents suppression

`installRecentsGate()` (once, `recentsGated`): `gateRules.saveLocal = [() => isHost, null]`. Participants never write the host's document to their own Recents; the `null` message means a silent block. The host's copy is never touched.

`clearLocalEditorForParticipant()`: `resetPages()` if it exists, then `#docTitle` = `Untitled Document`. Called on kick, ban, session end, leave and disconnect, so a guest does not keep the host's document.

## Chat

Chat is a `Y.Array` of JSON strings (`yChat`), capped and moderated.

| Piece | Does |
| --- | --- |
| `lastChatSentAt` | Timestamp of my last send (cooldown) |
| `chatCooldownMs()` | `yChatSettings.cooldownMs` or 0 |
| `iAmMuted()` | Not host and `yMuted[myDeviceId]` |
| `iAmChatDisabled()` | Not host and `yChatDisabled[myDeviceId]` |
| `sendChatMessage(text)` | See below |

`sendChatMessage` order: trim, drop if empty or no `yChat` -> optional `SCCtl.chatOut(text)` filter (null/blank result cancels) -> disabled toast `Chat is disabled for you` -> muted toast `You are muted` -> cooldown toast `Wait a moment before sending another message` -> build message `{id: deviceId_timestamp, deviceId, name, color, text (sliced to 500 chars), ts}` -> in one `'local'` transaction push the JSON and **trim the array to the newest 300**. The host is never muted or chat-disabled (both helpers return false for the host); the cooldown applies to everyone.

## Host-side session state (in-memory, cleared per session)

| Variable | Holds |
| --- | --- |
| `bannedDeviceIds` | Set of banned device ids |
| `failedAttempts` | deviceId -> wrong password count |
| `pendingApprovals` | deviceId -> `{conn, name, color, pfpUrl}` awaiting approval |
| `closeReasons` | deviceId -> `'left'`, set just before an expected close |
| `hostSettings` | `{passwordEnabled, password, requireApproval, allowAddons}` (all **off** by default) |
| `admCollabCache` | Last state an admin (non-host) received from the host |

`allowAddons` is off by default because an unverified `.sca` add-on is arbitrary JS running in the same page as the shared document; the host must opt in.

`localAddonsState()` -> `{active, count, names}` from `window.SugarcaneAddons` (needs `enabled()`; counts enabled add-ons or the `applied` list; first 6 names, `Untitled` fallback). All errors yield the inactive state. Sent in the join request and presence.

## Broadcast, roster and presence

| Function | Does |
| --- | --- |
| `broadcastUpdate(update)` | Wraps a Yjs update as `{t:'y', d: base64}`. Host sends to every open peer connection; guest sends to `hostConn` |
| `rosterSnapshot()` | List of `{id, name, color, pfpUrl, addons, role}` from `peers`; host's role is always `edit`, others `myRoleFor(id)` |
| `broadcastRoster()` | Host only, connected only. Sends `{t:'roster', list}` to each peer. The list is filtered per recipient: a peer always sees itself, and others only if `SCCtl.hiddenFromOthers(id)` is false (hidden admins) |
| `applyRoster(list)` | Merges each entry over the existing `peers` entry (so live cursor data survives), forces `online:true`, deletes peers missing from the list, `renderDropdown()` |
| `broadcastPresence()` | Builds `{name, color, pfpUrl, admin: SCAdmin.badgePublic()}`; `cursor:null` if `SCCtl.hideCursor()`. **Host and guests both insert themselves into `peers`** (with `addons`), which is what makes every roster identical (earlier, guests only learned about others, so counts were one short). Host fans the presence out and rebroadcasts the roster; guest sends to host |

The roster is host-owned and mirrored verbatim by everyone else.

## `handleMessage(fromDeviceId, msg)`: message types

| `msg.t` | Handling |
| --- | --- |
| `y` | `Y.applyUpdate(doc, bytes, 'remote')`. On the **first** one (`receivedInitialSync`): start `watchPageLifecycle`, `watchGlobalStyle`, `watchCustomFonts`, `watchDocTitle`, `watchPageNumbering`, `watchCustomMargins`, `scanExistingPages`, `installActionGates`, `installRecentsGate`; set `lastSeenChatCount = yChat.length` so existing history does not fire mention notifications. Every time: `buildMissingPagesFromDoc`, `removeExtraPagesFromDoc`, `applyGlobalStyleLocally`, `resyncLockedImgsFromDom`, `applyRoleEnforcement`, `applyPagePermissionEnforcement`. Host relays the same message to every peer **except the sender** |
| `presence` | `d.removed`: delete peer and toast left/disconnected (not for me). Otherwise merge into `peers` (`online` default true); a brand-new peer that is not me and not `d.initial` toasts `joined`. Then `renderDropdown`, `renderConfigParticipants`. Host forwards to others (skipped when the sender is hidden by `SCCtl`) and calls `broadcastRoster()` **unless the message carries a cursor** (cursor ticks arrive several times a second and must not trigger roster resends) |
| `roster` | Guests only: `applyRoster` |
| `chat` | Legacy no-op (chat really travels through `yChat`) |
| `ctl-reply` | Host only: `SCCtl.onReply(from, msg)` |
| `adm-relay` | Host only, for inner types `ctl-state`, `ctl-cmd`, `adm-collab`: verify `SCAdmin.checkEmail(msg.email)`; fail replies `adm-deny: host-verify`. `adm-collab`: run `admExec(c, p)` unless `c === 'state'`, then reply `adm-collab-state` with `admState()`. Otherwise deliver to me (`msg.to === myDeviceId`) or forward to the target connection, or reply `adm-deny: offline` |
| `adm-collab-state` | Cache into `admCollabCache`, `SCAdmin.renderCollab()` |
| `adm-deny` | Toast `That user is no longer connected.` or `Host could not verify your admin status.` |
| `ctl-state`, `ctl-cmd` | Guests: `SCCtl.onMessage(msg)` |
| `kicked` / `banned` / `session-ended` | `handleForcedDisconnect` with `You were removed from this session by the host.` / `You were banned from this session.` / `The host ended this session.` |

## Disconnect and teardown

`handleForcedDisconnect(message)`: error toast, `clearLocalEditorForParticipant()`, `teardownConnection()`, `renderDropdown()`.

`teardownConnection()` resets everything: closes `hostConn`, all peer conns, destroys `peer`; unbinds all bindings; disconnects `pageObserver` and `globalStyleObserver`; clears `fontPollTimer` and `cmargPollTimer`; removes `sc-view-only` and, if viewing was forced by collab (`VW.__scForced`), returns to `editing`; `applyCollabViewLock(false)`; removes restriction overlays/classes and inline `visibility`; clears `peers`, `peerConns`, `pendingApprovals`, `bannedDeviceIds`, `failedAttempts`; resets flags (`connected`, `isHost`, `receivedInitialSync`, `awaitingApproval`, `bannerDismissed`); nulls `Y`, `doc` and every shared type (`yPages`, `yOrder`, `yGlobal`, `yFonts`, `yMeta`, `yPageNum`, `yCmarg`, `yRoles`, `yPagePerms`, `yDownloadPerms`, `yMuted`, `yChatDisabled`, `yChatSettings`, `yChat`); `_hostDeviceId = null`; removes `.sc-remote-caret`; removes `sc-collab-banner-on`; `resetConfigParticipantShell()`, `updateConfigSectionVisibility()`, `updateActionButtonStates()`; `poppedOut = false`; hides the floating chat.

`genCode()`: 5 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `I`, `O`, `0`, `1`).

## `startSession(opts)` (host)

1. `await ensureYjs()`, new `roomCode`, `hostSettings` from `opts` (`passwordEnabled`, `password`, `requireApproval`, `allowAddons`).
2. `new Peer('sc-' + roomCode + '-host', {debug:0})`. The room code **is** the host's PeerJS id suffix.
3. On `open`: capture the existing document into the shared doc **first**, then flip to active: `isHost = true`, `_hostDeviceId`, `receivedInitialSync = true`, add self to `peers` with role `edit`, start all watchers, `scanExistingPages`, `installActionGates`, `connected = true`, refresh config/dropdown, call `window._collabLandingOnConnected({isHost:true, roomCode})`. (So a host starting collab on an existing document never has a joinable room with uncaptured content.)
4. On `connection`: per-connection `joinerDeviceId`.

### Join-request validation order (host)

| # | Check | Result |
| --- | --- | --- |
| 1 | Device in `bannedDeviceIds` | `join-denied: banned` |
| 2 | Add-ons off for the room and joiner has active add-ons | `join-denied: addons` (checked **before** the password so the joiner learns something actionable; it leaks nothing about the code) |
| 3 | Password enabled | **Fail-closed**: empty host password or mismatch counts as wrong. Wrong attempt n: `bad-password` with `attemptsLeft: 5-n`; at **5** failures the device is **banned** |
| 4 | `requireApproval` | Stored in `pendingApprovals`, joiner gets `join-pending`, `renderConfigApprovals()` |
| 5 | Otherwise | `admitJoiner(info)` |

`leaving` message sets `closeReasons[id] = 'left'`. Any other message from a not-yet-admitted connection is ignored. On `close` of an admitted peer: drop from `peerConns`/`peers`, broadcast presence `{removed:true, reason}` (`left` or `disconnected`), `broadcastRoster()`, toast; also clears pending entry and `closeReasons`. PeerJS errors toast `Collab error: <type>`.

## Admit, approve, deny

`admitJoiner(info)`: register connection and peer (role from `myRoleFor`, addons), send `join-approved` with `yUpdate` = full `Y.encodeStateAsUpdate(doc)` (base64) and `hostDeviceId`. **Order matters**: first tell existing peers about the newcomer (their `joined` toast needs the newcomer absent from their roster), then `broadcastRoster()` (so the newcomer is included), `notifyPeerEvent`, redraw, and after **400 ms** `SCCtl.pushState(newDevice)`.

`myRoleFor(id)`: `yRoles[id]` or `edit`. `approveJoinRequest(id)`: remove from pending, `admitJoiner`. `denyJoinRequest(id)`: send `join-rejected`, close, refresh.

## Admin Collab Options (host side)

`admState()` -> `{pending:[{id,name}], people:[{id,name,admin}] (excludes me and host, sorted by name), st:{pw, code, appr, addons, cd (cooldown in seconds)}}`.

`admExec(cmd, p)`:

| cmd | Effect |
| --- | --- |
| `kick`, `ban` | `kickUser`/`banUser` (never on myself) |
| `approve`, `deny` | Handle a pending join |
| `pwOn` | Toggle password; if enabling with none set, generates a random **4-digit** code (1000-9999) |
| `pwVal` | Digits only, max 4 characters |
| `appr` | Require approval toggle |
| `addons` | Allow add-ons toggle |
| `cd` | Chat cooldown seconds (>= 0), written to `yChatSettings.cooldownMs` |

Then re-renders security, approvals, participants.

`kickUser(id)`: send `kicked`, close after **150 ms**, remove peer, tell others (`removed`, reason `disconnected`), toast, `broadcastRoster()`. `banUser(id)`: same but adds to `bannedDeviceIds` and sends `banned`. Bans are **in-memory only** and clear with the session.

## `joinSession(code, password)` (guest)

`ensureYjs()`, code trimmed and uppercased, `new Peer(undefined)` (random id), connect reliably to `sc-<CODE>-host`, on open send `join-request` `{deviceId, name, color, pfpUrl, password, addons}`. Reply handling:

| Reply | Guest does |
| --- | --- |
| `join-denied: addons` | Toast explaining to turn add-ons off in **Library -> Add-ons**, reload, rejoin; destroy peer; landing `onJoinError` (or `onAwaitingCancelled`) |
| `join-denied: banned` / wrong code | Toast `You are banned from this room` / `Wrong code - N try/tries left`; destroy peer; cancel landing wait |
| `join-pending` | `awaitingApproval = true`, landing `onAwaitingApproval` |
| `join-rejected` | Toast `The host declined your request to join`, close |
| `join-approved` | `connected = true`, store `_hostDeviceId`, feed `yUpdate` through `handleMessage` as a `y`, `broadcastPresence()`, landing `onConnected({isHost:false})` |
| anything else | `handleMessage('host', data)` |

Connection close while connected = forced disconnect (`Disconnected from the collab session.`); before connect it cancels the wait. Peer error `peer-unavailable` toasts `Room not found - check the code`.

`leaveSession()`: host sends `session-ended` to all then tears down. Guest sends `leaving`, clears the editor immediately, and tears down after **120 ms** so the message flushes (otherwise the host could not tell a leave from a drop). Not connected: clear and tear down.

## Live cursor and notification preferences

All **local** `localStorage` preferences, default on (stored `'0'` = off):

| Getter / setter | Key | Controls |
| --- | --- | --- |
| `markersEnabled` / `setMarkersEnabled` | `scShowMarkers` | Seeing others' cursors (turning off removes `.sc-remote-caret`) |
| `mentionNotifsEnabled` / `set...` | `scMentionNotifs` | @mention notifications |
| `joinLeaveNotifsEnabled` / `set...` | `scJoinLeaveNotifs` | Join/leave toasts |

`notifyPeerEvent(name, kind)`: skipped if `SCCtl.joinSilenced(name)` or the pref is off; toasts `<name> joined` / `left` / `disconnected` (`Someone` if no name).

## Collab banner

`updateCollabBanner()` (`#collabBanner`): hidden and `sc-collab-banner-on` removed when not connected or dismissed. Else text in `#collabBannerText` = `In a room with N other(s)` where N = `peers.size - 1` (same number as the roster). Adds `visible` and `sc-collab-banner-on`, sets CSS var `--sc-banner-h` from the banner height (fallback 32 px).

`wireBannerSwipe()` (once, `__scSwipeWired`): pointer-based swipe to dismiss. Ignores presses on `#collabBannerClose`. Direction is decided after **6 px** movement (horizontal only). While dragging: `translateX(dx)` with opacity `max(0.15, 1 - |dx|/240)`. Release past **70 px** slides it off-screen (210 ms) then sets `bannerDismissed = true`; otherwise snaps back with an `.18s` transition set *before* resetting the transform (else it jumps).

Continues with @mentions, cursors, the Collaborate dropdown and the host config panel in [[Source 29|Sugarcane-Editor-Source-29-Collab-Cursors-Dropdown-Chat-UI-Config-Panel-API]].

Back: [[Sugarcane Editor|Sugarcane-Editor]]
