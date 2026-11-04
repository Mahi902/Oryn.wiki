# Source 19: Import Sources, Promotional Toasts, Offline Compatibility Mode (lines 31737-31959)

Three self-contained IIFEs. Continues [[Source 18|Sugarcane-Editor-Source-18-Open-Live-Backup-Sheet-Recents-Doc-Menu]]; the import core (`handleImport`, `finishImport`) is on [[Source 11|Sugarcane-Editor-Source-11-DOCX-Walker-Print-Import]].

## Import sources (Upload / URL / Google Drive)

Wraps `window.openImportModal`. After the original runs it: shows tab `#impSrcDriveTab` only when `_googleUser` exists, resets the Drive-loaded flag and the URL box, and switches to the `upload` tab silently. A `MutationObserver` on `#importDZ` hides the source switcher `#impSrcWrap` whenever the importer shows its choice/progress panels.

| Function | Does |
| --- | --- |
| `impSrcTab(name, silent)` | Toggles `.on` on `#impSrcSeg .scf-seg-btn` and `#impSrcWrap .scf-pane`. Not silent: `drive` loads the list, `url` focuses `#impUrlInput` after 60 ms |
| `feed(blob, name)` | Adds `.scd` when the name lacks `.scd`/`.uscd`, wraps in a `File`, calls `handleImport` |
| `impFetchUrl()` | Empty: `Paste a link first.` Adds `https://` if no scheme. A `github.com/<user>/<repo>/blob/<path>` URL is rewritten to `raw.githubusercontent.com/<user>/<repo>/<path>`. Plain `fetch` (non-OK throws `HTTP <n>`); file name = last path segment (query/hash stripped, decoded, default `imported`). Failure: `Could not download that link (it may block cross-site access).` Button disabled during the request |
| `impLoadDrive(force)` | Lists up to 60 files matching `(name contains '.scd' or name contains '.uscd') and trashed=false`, filtered again by extension, as buttons. Status `N documents — tap one to import it.` or `No documents yet. Tap Browse Drive to pick one.` / `Could not load Drive documents.` |
| `impImportDriveFile(f)` | Downloads `?alt=media` as a blob, then `feed`. Failure: `Could not download that file.` |
| `impOpenDrivePicker()` | Loads the Google Picker (`_loadPicker`), `DocsView` with folders, OAuth token, developer key, app id from the client id prefix, origin from the page. Only the first picked file is imported. Failure: `Could not open the Drive picker.` + toast |

## Promotional toasts

Optional, off-able easter-egg style toasts triggered by typed words. Privacy design stated in the source: the term list is a plain static GET; matching happens locally; nothing typed leaves the device; when off the file is never requested.

- List URL `https://mahi902.github.io/Oryn/spterm.txt` (repo `spterm.txt`). Settings: `localStorage.sc_promo_toasts` (`'0'` = off, anything else on), cached list `sc_promo_terms` (works offline and via the service worker).
- Line format: `term1,term2:chance:message1|message2` (`#` comments; messages split on `|`, or on `,` if there is no `|`). `chance` > 0, capped at 100.
- `load()`: skipped if disabled, fresh or already loading; uses the stored list immediately; offline with a list does nothing; otherwise `fetch(..., {cache:'no-cache'})`, parses, stores on success. Re-runs on the `online` event.
- `has(text, term, endOnly)`: whole-word match (neighbors must not be letters/digits, Unicode-aware); `endOnly` requires the term at the very end of the text.
- `onInput` (capture phase, only inside `#editorArea`): single typed non-boundary characters are ignored; multi-character input (IME/autocomplete) matches that text; paste/drop checks the last 400 chars before the caret; normal typing checks the last 160 chars with trailing punctuation removed and requires the term at the end (so it fires when a word is completed).
- Throttle: at most one toast per **5 s**; a match rolls `Math.random()*100 < chance`; message picked at random; duration `clamp(len*70, 3300, 12000)` ms.
- Settings checkbox `#awPromoToasts`: turning off clears the in-memory entries and deletes `sc_promo_terms`.

## Offline Compatibility Mode

Triggered by the browser `offline` event (or already offline at load). Adds `body.sc-offline` and the style for `#scOfflineMsg`.

- Toasts: `Offline Compatibility Mode enabled` on going offline, `Back online` on return. Blocked actions say `Not available in Offline Compatibility Mode`.
- While offline, these wrapped functions refuse to run: `imgFetchUrl`, `craftBanner`, `loadFcCustomUrl`, `loadFcFancyCustomUrl`, `impFetchUrl`, `openCollabLandingScreen`, `collabLandingCreate`, `collabLandingJoin` and the other collab entry points in the list; `recSwitchTab('live')` (Drive tab); `SCMagic` and `SCDictate` `start`/`toggle`; clicks on `#tbMagicBtn`, `#mgStartBtn`, `#tbDictateBtn`, `#sdStartBtn` (blocked in the capture phase with `stopImmediatePropagation`).
- CSS hides or dims online-only controls (image "URL" source tab, link-banner starter, the font URL input).
- Going offline also stops an active Magic Typing or dictation session and, if the Recents screen is on the Drive tab, switches it back to `local`.

Next: the Quality Report engine ([[Source 20|Sugarcane-Editor-Source-20-Quality-Report-Engine]]).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
