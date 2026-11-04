# Source 17: Auth Flow, `DOC` Save Engine, Drive "Live" Documents (lines 29860-30530)

Continues [[Source 16|Sugarcane-Editor-Source-16-Translate-ESign-Google-Auth-Drive-API]]. Feature-level description of saving is on [[Document Model and Saving|Sugarcane-Editor-Document-Model-and-Saving]].

## Sign-in flow

| Function | Behavior |
| --- | --- |
| `authInitFromCookie()` | `sc_user` cookie present: restores profile only, shows the authenticating state. Cached token valid: use it, then `driveFetchAll(false)` after 200 ms. No token and **offline**: never re-authenticates; waits for a one-shot `online` event, then refreshes 800 ms later. Online: silent `refreshAccessToken()` after 600 ms; success loads Drive; failure sets `_showOneTapOnModalOpen`, opens the auth modal and calls `showOneTapRelogin()`. No cookie: just updates button and folder tabs |
| `showOneTapRelogin()` | Title `Session expired. Re-authenticate:`, hides spinner, shows `#authOneTapArea`; renders the Google button into `#g_id_signin_inline` with `auto_select: true`, with `#authReloginBtn` as fallback |
| `handleOneTapCredential(response)` | Callback for Google Identity (One Tap) credentials |
| `triggerGoogleOneTap()` | `google.accounts.id.initialize({auto_select:true, cancel_on_tap_outside:false, hint: email})` + `prompt()`; falls back to `triggerGoogleLogin()` when GIS is missing |
| `triggerGoogleLogin()` | Interactive token client (same scope as Source 16). Error toast `Sign-in failed: <error>`. Success: caches token, fetches `oauth2/v3/userinfo`, builds `_googleUser {name,email,picture,accessToken,tokenExpiry}`, writes cookie, sets `localStorage.sc_auth_change = Date.now()` (signals `app.html`), `_driveLoaded=false`, closes modal, toast `Signed in as <name>`, `driveFetchAll()`. Profile failure: `Could not fetch profile info`. GIS not ready: `Google Sign-In is loading, try again shortly.` |
| `signOutGoogle()` | Clears user, live list, `_driveLoaded`, token cache, cookies; signals `sc_auth_change`; forces Recents tab `local`; toast `Signed out` |
| `storage` listener | Cross-page sync on key `sc_auth_change`: cookie exists but no user = restore profile and silent-refresh (300 ms) then load Drive; cookie gone but user set = sign out locally |
| `updateUserBtnUI()`, `updateFolderTabsVisibility()`, `openAuthModal()`, `closeAuthModal()` | Account button, Drive tab visibility, `#authModalOverlay` |

## Live-doc bookkeeping

- State: `_liveDocsList`, `_currentDocIsLive`, `_currentDocDriveId`, `_recActiveTab` (`local` default), `_driveFetching`.
- `localStorage.sc_live_index` = `{driveFileId: {driveFileId, title}}` via `getLiveIndex()` / `saveLiveIndex(obj)`; `isDocLive(docId)`.
- `recSwitchTab(tab)` switches Recents between local and Drive.
- `driveFetchAll(silent)`: no-op without a user or while already fetching. Shows `#recSyncBar` (`Syncing with Drive…`), skeleton on first Drive-tab load. Query: files whose name contains `.scd`, not trashed, ordered by `modifiedTime desc`, fields `id,name,modifiedTime,size`. Title = name minus `.scd`; rebuilds `sc_live_index` from the result. Bar text: `N Drive document(s) loaded` or `No Drive documents yet`, hidden after 2 s; failure `Sync failed — check connection` for 3 s.

## `DOC` - the save engine (30225-30379)

| Member | Purpose |
| --- | --- |
| `opening` | True while any document loads; blocks concurrent opens and scheduling |
| `lockedTitle` | Title at open/create time; prevents silent auto-rename |
| `_saveTimer`, `_tickTimer`, `_tickBusy` | Debounce handle, 10 s ticker, overlap guard |
| `_lastJson`, `_lastTitle` | Last successfully serialized state, used as fallback |
| `_serialize()` | `collectData()`; if `S.fonts` has entries but `embeddedFonts` is missing they are added; returns JSON string and caches it |
| `saveLocal(jsonOverride)` | Gated by `_scGate('saveLocal')`. Skips live docs and docs with no `_currentDocId`. Title = `#docTitle` value, else `lockedTitle`, else `Untitled Document`. Serialize failure falls back to `_lastJson`. Writes IndexedDB record `{id, title, data, modified, lastOpened (kept from existing), size = json.length, docId (kept)}`; errors only warn |
| `saveDrive(jsonOverride)` | Needs live doc + Drive id + signed-in user. `driveUpdateFile`, updates the list entry's `modified`/`size`. Failure toast `Drive save failed — check connection` |
| `save()` | Routes to Drive or IDB by `_currentDocIsLive` |
| `flush()` | Cancels the pending timer, saves now |
| `schedule()` | Ignored while `opening` or without identity; otherwise **1500 ms debounce** |
| `_tick()` / `startTick()` / `stopTick()` | Every **10 s** `save()`; if it throws, writes `_lastJson` to IDB (non-live only). `DOC.startTick()` runs when the script loads |

Aliases: `scheduleAutoSave()`, `dbSaveCurrent()`, `driveSaveCurrent()`.

## Moving documents between local and Drive

| Function | Behavior |
| --- | --- |
| `animateCard(docId, type)` | Card animation: `migrate-to-drive`, `migrate-to-local`, `success`, `fail` |
| `isDocEmpty()` | Empty-document test |
| `makeDocLive(docId)` | Not signed in: toast `Sign in with Google first` and opens the auth modal. Creates `<title>.scd` on Drive, adds it to the live index and list, **deletes the IDB record**, switches the open document to live mode if it was the current one, toast `"<title>" moved to Drive`; failure `Failed to move to Drive: <msg>` |
| `driveUnliveDoc(fileId, deleteFromDrive=true)` | Optionally deletes the Drive file, removes it from index and list, resets editor identity if it was open |
| `removeDocLive(fileId)` | Delete + toast `Removed from Drive` + re-render |
| `moveDocToLocal(fileId)` | Downloads content (unparsable: `Could not read Drive document`), saves a new IDB record under `genId()`, retargets the open doc, **then deletes the Drive file** and index entry, toast `"<title>" moved to local storage`; failure `Move to local failed: <msg>` |
| `recOpenLiveDoc(fileId)` | Opens a Drive document (next page) |

Moves are real moves, not copies: the source copy is removed after the destination is written.

Continues at 30530 (open live doc, backup sheet, combined picker, per-document menu).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
