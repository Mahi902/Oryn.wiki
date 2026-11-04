# Sugarcane Editor: Recents, Accounts and Embedded Tools

Source: `sceditor.html` lines 4571-4960, 9550+.

## Recents screen (`recentsScreen`, 4738)

- Search box, Sort & Options, Account button.
- Tabs: **On this device** (local) and **Drive** (live).
- Sync bar: "Syncing with Drive…".
- Card menu: Pin, Move to Drive (make live), Remove.

### Options menu

| Item | Behavior |
| --- | --- |
| Manage Pinned | Pin manager list |
| Recycle Bin | Documents deleted in the last 7 days, restorable |
| Bulk Export | Pick documents, format SCD or TXT, **Export Files** or **Export as ZIP** |
| Bulk Delete | Select documents. Pinned documents cannot be deleted. Select All, Delete Selected |

## Storage

IndexedDB `SCEditorDB` v2 (line 9550): store `documents`, store `recycleBin`.

## Accounts and Drive backup

- Sign-in modal: "Sign in to Oryn". Back up documents to Google Drive and open them anywhere. **Continue with Google**, Google One Tap area, re-login button.
- Profile state: name, email, **Manage Drive Backups**, Sign Out.
- Drive Backups list: documents made "live" are backed up to the user's Google Drive; only the signed-in user can access them.
- Script includes: `accounts.google.com/gsi/client`, `apis.google.com/js/api.js`.
- Local keys: `sc_live_index`, `sc_pinned`, `sc_auth_change`.

## Embedded ColorLabs tools

Loaded in iframes from the repo's `ColorLabs/` folder.

| Overlay | Frame | Page |
| --- | --- | --- |
| `chartOverlay` | `chartFrame` | `ColorLabs/chartmaker1.html` (Insert > Chart) |
| `drawOverlay` | `drawFrame` | `ColorLabs/draw1.html` (Insert > Draw) |
| `ccOverlay` | `ccFrame` | `ColorLabs/colorchooser1.html` (color picker popup) |
| `acOverlay` | `acFrame` | `ColorLabs/actionconfirmation1.html` (confirmation popup) |

## Converter pages (`#conv-*`, 4417-4570)

Built-in file converter UI with four views: upload (drop zone, Browse), select pages (grid, Select all, Convert), converting (progress bar), done (filename, Download, Done).

Settings FAB with panels:

| Panel | Options |
| --- | --- |
| PDF | Type, Quality |
| JPG | Zip toggle |
| Translate | Scan document for languages, language pairs (+ Add pair), skip-language chips |
