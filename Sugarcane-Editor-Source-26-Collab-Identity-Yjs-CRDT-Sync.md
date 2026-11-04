# Source 26: Collaboration Core, Part 1: Identity, Yjs Setup, DOM-CRDT Sync (lines 34984-35287)

Start of `window.SCCollab` (script 35022-36924, loads `vendor/peerjs.min.js`). Feature summary: [[Collaboration and Presentation|Sugarcane-Editor-Collaboration-and-Presentation]]. Landing screen: [[Source 02|Sugarcane-Editor-Source-02-Collab-Landing-Init-Embedded-Tools-Fonts]]. Previous: [[Source 25|Sugarcane-Editor-Source-25-SCD-Translate-Tool]].

## Module map (header comment, lines 34984-35020)

| # | Section | Status noted in the source |
| --- | --- | --- |
| 1 | Identity: `deviceId` plus name/picture | |
| 2 | Handshake: join-request / denied / pending / approved **before** the joiner gets any Yjs state, over plain PeerJS messages | gating must happen before access |
| 3 | CRDT content sync (`domNodeToYType` ... `applyYjsToDom`) | unit-tested against 19 scenarios earlier |
| 4 | Document-wide state sync: page lifecycle, global style, fonts, title, page numbering, locked images | built in a previous update |
| 5 | Moderation state: roles, page permissions, download permission, mute/chat-disable, cooldown, chat log | plain Yjs Maps/Arrays, last-write-wins |
| 6 | Enforcement: where each flag changes what the app allows | |
| 7 | UI: "Collaborate" dropdown (everyone) and Configuration sidebar (host only) | |

**Honest limits stated in the code:** it is client-side JS relayed through another person's browser. Passwords, bans and page restrictions are enforced by cooperating code, not cryptography; anyone with devtools on the host or a participant tab can see everything that browser holds. Treat restrictions as workflow guardrails, not security. Sections 5-7 were **not tested multi-person** by the author.

## Module state

`Y` (Yjs module), `doc`, `yPages`, `yOrder`, `peer`, `isHost`, `roomCode`, `hostConn`, `peerConns` (host: deviceId -> DataConnection), `peers` (presence: deviceId -> `{id,name,color,pfpUrl,cursor?,role,online}`), `bindings` (element -> `{yFrag, nodeMap, observer}`), `applyingRemote` (re-entrancy guard), `connected`, `awaitingApproval`, `receivedInitialSync`, `bannerDismissed`.

## Identity

| Piece | Behavior |
| --- | --- |
| `loadOrCreateDeviceId()` | Id `d` + random base36 + time base36, stored in **`sessionStorage`** key `scDeviceId`. Per tab on purpose: with `localStorage` two tabs of one browser would share an id, the host would filter the joiner out as itself, and each tab would treat the other's cursor as its own. Survives reload in the same tab. Bans and permissions key on this id. If storage throws, a throwaway id is returned |
| `PALETTE` | 10 colors: `#e53935 #8e24aa #3949ab #039be5 #00897b #7cb342 #f4511e #6d4c41 #546e7a #d81b60` |
| Color | `localStorage` `scGuestColor`, else a random palette color |
| `currentIdentity()` | Signed in (`_googleUser.name`): `{name, pfpUrl: picture, color, source:'google'}`. Else `{name: scGuestName or 'Guest' + 3 chars of the id, pfpUrl:null, color, source:'guest'}`. Passed through `SCCtl.ident(r)` if the controller exists (can override) |
| `setGuestName(name)` | Blocked if `SCCtl.idLocked('name')`. Saves `scGuestName`; presence rebroadcast after **500 ms** debounce if connected |
| `setGuestColor(hex)` | Blocked if `SCCtl.idLocked('color')`. Saves `scGuestColor`, rebroadcasts presence immediately, `renderDropdown()`, calls `window._collabLandingOnIdentityChange()` if defined |
| `u8ToB64` / `b64ToU8` | Binary <-> base64 for sending Yjs updates in messages |

## `ensureYjs()`

Dynamic `import('./vendor/yjs.mjs')`, once. Creates `doc = new Y.Doc()` and these shared types:

| Name | Type | Holds |
| --- | --- | --- |
| `pages` | Map | page uid -> Map `{content, header, footer}` XmlFragments |
| `pageOrder` | Array | ordered page uids |
| `roles` | Map | deviceId -> role |
| `pagePerms` | Map | per-user page permissions |
| `downloadPerms` | Map | download permission |
| `muted` | Map | muted users |
| `chatDisabled` | Map | users with chat disabled |
| `chatSettings` | Map | chat settings (cooldown etc.) |
| `chat` | Array | chat log |

(`yGlobal`, `yFonts`, `yMeta`, `yPageNum`, `yCmarg` are declared here and created later.)

`doc.on('update')` sends every update to peers **unless its origin is `'remote'`** (no echo). Observers (all skipped while `applyingRemote`):

| Map | On change |
| --- | --- |
| `roles` | `applyRoleEnforcement()`, `renderConfigParticipants()` |
| `pagePerms` | `applyPagePermissionEnforcement()`, `renderConfigParticipants()` |
| `downloadPerms` | `renderConfigParticipants()`, `updateActionButtonStates()` |
| `muted` | `renderConfigParticipants()`, `refreshChatWidgetState()` |
| `chatDisabled` | If I am disabled and the chat is popped out, closes the floating chat; if the body has `sc-collab-view-locked`, removes `#scViewLockRow` and re-applies `applyCollabViewLock(true)`; refreshes chat log, participants, widget, dropdown |
| `chatSettings` | `renderChatLog()` |
| `chat` | `renderChatLog()`, `checkForNewMentions()` |

## DOM to Yjs (CRDT content sync)

Each editable region (page content, header, footer) maps to a `Y.XmlFragment`. A per-region `nodeMap` links every DOM node to its Yjs node both ways.

| Function | Does |
| --- | --- |
| `domNodeToYType(node, nodeMap)` | Text node -> `Y.XmlText`; element -> `Y.XmlElement(tagName lowercase)` with all attributes and recursively converted children |
| `seedFragmentFromDom(el, yFrag, nodeMap)` | Inserts all of an element's children into an empty fragment |
| `yTypeToDomNode(yType, nodeMap)` | Inverse: builds text nodes / elements with attributes and children |
| `patchYText(yt, oldT, newT)` | Minimal edit: finds common prefix and suffix, deletes and inserts only the changed middle |
| `syncAttributes(domEl, yEl)` | Sets changed attributes on the Yjs element and removes ones the DOM no longer has |
| `diffChildren(domParent, yParent, nodeMap)` | For each DOM child: unseen -> converted; text -> `patchYText` if changed; known element -> sync attributes and recurse. Then `patchArrayMinimal` |
| `patchArrayMinimal(...)` | Longest-common-subsequence over the Yjs child list vs the live list; emits only the needed deletes and inserts. Inserting a node that already belongs to a doc re-converts it from the DOM |
| `pushDomToYjs(el, yFrag, nodeMap)` | Skipped while `applyingRemote`; runs `diffChildren` in one transaction with origin `'local'` |
| `reconcileDomFromY(domParent, yParent, nodeMap)` | Makes the DOM match Yjs: reuses mapped nodes (updates text/attributes, recurses), builds new ones, removes extras, fixes order |
| `saveCaretRel` / `restoreCaretRel` | Caret saved as a Yjs **relative position** inside a text node (only if the selection starts in a text node in this element) and restored after remote changes (offset clamped to the text length). Failures are ignored |
| `applyYjsToDom(el, yFrag, nodeMap)` | Sets `applyingRemote`, saves caret, reconciles, restores caret, always clears the flag |

### `bindEditable(el, yFrag)`

Idempotent per element. If the fragment is **empty and the element has content**, the DOM seeds the fragment (origin `'local'`); otherwise the DOM is reconciled from Yjs. Then:

- A `MutationObserver` (childList, subtree, characterData, attributes) pushes DOM changes to Yjs after a **120 ms** debounce (`el.__scCollabTimer`), ignored while `applyingRemote`.
- `yFrag.observeDeep` applies remote changes to the DOM unless `applyingRemote`.

`unbindEditable(el)` disconnects the observer and drops the binding (the Yjs observer is not removed).

Continues in the next source page (page lifecycle, global style, fonts, title and more).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
