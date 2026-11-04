# Source 16: Document Translation, E-Sign Engine, Google Auth, Drive API (lines 29030-29860)

Continues [[Source 15|Sugarcane-Editor-Source-15-Summarize-Ask-Offensive-Translate-Usage]].

## Translation (29031-29352)

Backend: **MyMemory** (`https://api.mymemory.translated.net/get`). Quota constant `TR_DAILY_LIMIT = 45000` characters/day (MyMemory grants 50,000/day to requests carrying an email, so the app stays under it).

| Function | Does |
| --- | --- |
| `_trCollectNodes`, `_trCountCharsForPages` | See Source 15 |
| `updateTranslateUsageBar()` | Hidden when not signed in (and re-enables the button). Signed in: available = `TR_DAILY_LIMIT - used`; needed = chars of selected pages. Blue bar = available %, yellow bar = `min(needed, available)` %, `.over` class when needed exceeds available. Text: `N characters remaining today  ·  this document needs M characters (~P% of what's left)`; over budget adds `This exceeds your remaining daily budget by X characters — select fewer pages.` and **disables** the Translate button |
| `resetTranslateCancelBtn`, `openTranslateModal`, `showTranslateBgNotice`, `hideTranslateBgNotice`, `updateTranslateBgNoticeText`, `cancelTranslation` | Modal and background-run notice, cancel button (sets `_translateCancelled`) |
| `doTranslateDocument()` | Same From and To (not `auto`): toast `Source and target languages are the same`. Language names map to MyMemory ISO codes (English `en`, Bengali `bn`, Spanish, French, German, Arabic, Hindi, Chinese, Japanese, Portuguese, Russian, Turkish, Korean, Italian ...). `langPair = from|to`. When signed in, appends `&de=<email>` to raise the free quota |
| `mmTranslate(text)` | Empty returns as-is. Over 490 chars goes to `translateLong`. Errors: network = `Network error — check internet connection`; non-OK = `MyMemory HTTP <n>`; status 429 or details containing `LIMIT` = `You have sent way too many requests in a short period of time. Please try again later.`; other non-200/0 = `MyMemory error <code>: <details>`; empty = `Empty response from MyMemory`. Leading/trailing whitespace of the original is preserved |
| `translateLong(text)` | Splits into pieces of at most 490 chars, cutting at the last `. `, `! ` or `? ` after char 200, else the last space after 200. 150 ms pause between requests. A piece that fails (or comes back identical, case-insensitive) is kept untranslated; on cancel the remaining pieces pass through unchanged |
| `translatePage(pageEl, pageNum, pageCount, total, done)` | Per-node translation, returns `{count, translated, failed}` |

Run loop: per page `Translating Page N…`, a failing page is logged and skipped. Ending: progress 100%, usage bar refreshed, `scheduleAutoSave()`, then status by outcome: cancelled (`Cancelled — N segment(s) translated before stopping.`, toast `Translation cancelled`), all failed (`Failed — no segments translated. Check language pair or internet.`), partial (`Done — N translated, M failed.`, toast `Partial translation: N/total segments`), success (`Done — N segment(s) translated to <lang>.`, toast `Translated to <lang>`). Modal closes and resets after 3 s. A second MyMemory call path with its own `langPair` exists near line 34855 (selection translate).

## E-Sign engine (29354-29633)

Three modes in one canvas `#esignCanvas`: `draw`, `type`, `upload`.

- `ESX_FONTS`: Dancing Script (700), Great Vibes (400), Caveat (600), Homemade Apple (400), Sacramento (400); all with `cursive` fallback. `esxLoadFonts()` requests them once (`fontsReq`).
- `ESX` state: `mode`, `strokes`, `cur`, `ink '#111111'`, `pen 3`, `width 180` (inserted width px), `text`, `font` index, `upImg`, `upClean true`, `bound`, `fontKey`.

| Function | Does |
| --- | --- |
| `esxCv()` | The canvas |
| `esxStroke(ctx, s)` | Draws one stroke |
| `esxRenderType(ctx, c)` | Typed signature at base size 170 px in the chosen font |
| `esxRenderUpload(ctx, c)` | Uploaded image; `upClean` toggles background clean-up |
| `esxRender()`, `esxQueue()` | Redraw now / throttle via `requestAnimationFrame` |
| `esxHas()` | Whether anything is drawn |
| `esxSyncUI()`, `esxBuildFonts()` | Controls; font preview tiles |
| `esxBind()` | Pointer events once (`bound`) |
| `esxReset()`, `openESignModal()` | Reset state and open `esignMdl` |
| `initESignCanvas()` | Legacy entry kept for add-ons and old callers |
| `esignSwitchTab(tab)`, `esignUndo()` (pops last stroke), `esignClear()`, `esignUpdateBrush()` | UI actions |
| `esxSetInk(hex)` | Recolors **all existing strokes** too |
| `esxSetWidth(w)`, `esxSetText(v)`, `esxToggleClean()` | Settings |
| `esxLoadFile(file)` / `esignLoadFile(input)` | Upload |
| `esxExport()` | Scans alpha > 10, crops to the ink bounding box + 8 px pad, returns `{url (PNG), w, h}` or `null` when empty |
| `doInsertESign()` | Nothing drawn: toast `Nothing to insert yet`. Display width = `ESX.width`, reduced so height stays within `0.6 * width`, min 40 px. Inserts `<img alt="E-Signature">` (inline-block, `max-width:100%`) at `S.lastRange` (fallback: end of the page content), runs `wireImg(img)`, closes, toast `E-Signature inserted`, autosaves |

## Google auth and cookies (29635-29700)

`GOOGLE_CLIENT_ID` and a restricted public `GOOGLE_API_KEY` are hard-coded (client-side values; the key is used only for anonymous reads of link-shared Drive files and is meant to be referrer-restricted; not repeated here).

| Item | Behavior |
| --- | --- |
| State | `_googleUser`, `_driveLoaded` (set after the first successful `driveFetchAll`), `_isAuthenticating` (silent refresh during page load) |
| Cookies | `sc_user` = JSON `{name, email, picture}` and `sc_signed_in=1`, 30 days, `path=/`, `SameSite=Lax`. **No token** is stored in cookies. `authReadCookie/WriteCookie/ClearCookie` |
| Token cache | `sessionStorage['sc_token_cache']` = `{token, expiry}`. TTL = `min(expires_in - 60, 59*60)` seconds. Read returns null (and removes the entry) once less than 60 s remain. `tokenCacheRead/Write/Clear` |
| `setAuthenticatingUI(on)` | Toggles `.authenticating` on `#recUserBtn` |
| `refreshAccessToken()` | Offline: rejects `offline`. Valid cache: returns it. Single in-flight promise `_tokenRefreshPromise`. Waits for Google Identity Services (retry every 500 ms, 10 tries, then `Google not loaded`). `initTokenClient` scope `openid profile email https://www.googleapis.com/auth/drive.file`, `prompt:''` (silent), `hint` = last email |
| `_getToken()` | Throws `Not signed in` without a user; else cache or refresh |

## Drive API wrappers (29760-29860)

All files use MIME `application/x-sugarcane-document` and the `drive.file` scope (app-created files only).

| Function | Does |
| --- | --- |
| `driveRequest(path, options, _retry)` | Authorized call to the Drive v3 API with one retry |
| `driveCreateFile(name, content)` | Multipart upload (`fields=id,name,modifiedTime,size`); on 401 clears cache and retries once; error `Drive create <status>` |
| `driveUpdateFile(fileId, content)` | `PATCH ...?uploadType=media`; same 401 retry; error `Drive update <status>` |
| `driveDeleteFile(fileId)` | Failure only warns |
| `driveGetContent(fileId)` | `?alt=media` text |
| `driveSetPublic(fileId)` | Permission `{role:'reader', type:'anyone'}` |
| `driveGetPublicPermissionId`, `driveIsPublic`, `driveRemovePublic` | Find / test / delete the `anyone` permission |
| `driveFetchPublicContent(fileId)` | Anonymous fetch with the API key (no OAuth). Missing key: `This app is missing a Google API key, so shared links can’t be opened yet.` 404: `This document is no longer shared or was deleted`. 403: `Access denied (<reason>) — check API key restrictions & sharing` |

Link sharing flips the original file's permission between "Anyone with the link: Viewer" and private; the share link only encodes the Drive id as `#SRC=drive:<id>`.

Continues with `updateUserBtnUI`, auth modal and One Tap at ~29867.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
