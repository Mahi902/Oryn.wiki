# Sugarcane Editor: Collaboration and Presentation

Source: `sceditor.html` lines 4975-5030 (collab landing), 5973-6030 (sidebar), 35021-36924 (PeerJS), 36970+ (permission control), 6060-6165 (slides).

## Collaboration

Peer-to-peer over WebRTC using `vendor/peerjs.min.js`. No document server.

### Create room
- Optional **base .scd** to start from.
- **Require a 4-digit password**.
- **Require approval to join**.
- Host peer ID: `sc-<roomCode>-host`. Guests use auto-generated peer IDs.

### Join room
- Enter room code. If approval is required: "Waiting for the host to approve your request…" with Cancel.

### Session protocol messages
`presence`, `roster`, `join-request`, `join-pending`, `join-approved`, `join-rejected`, `join-denied`, `banned`, `kicked`, `leaving`, `session-ended`, `adm-collab`, `adm-collab-state`, `adm-relay`, `adm-deny`.

### Sidebar blocks

| Block | Content |
| --- | --- |
| Collaborate | Session controls |
| Collab Configuration | Session security, Join requests (pending list), Participants |
| Admin Ability | Admin-only abilities |
| Admin Collab Options | Admin collab settings |

- Banner "In a room" (swipe to dismiss) shows while connected.
- Per-user permission modal (`scCtlModal`) with search; **Reset** restores default permissions for that user.

### Local settings (localStorage)
`scGuestName`, `scGuestColor`, `scDeviceId`, `scAdminBadge`, `scMentionNotifs`, `scJoinLeaveNotifs`, `scShowMarkers`.

## Slides mode

- Enter from the document, exit with **Exit Slides**.
- Prev / next with `n/total` counter.
- Zoom: 100%, 150%, 200%, 250%, Fit.
- Annotation tools: Marker, Highlighter, Laser, Eraser. Undo, Redo, Clear all. Pen Size.
- Play button, Settings, **Open in Editor**.

## inkTrace

Animated trace of the document pages. Options: Speed, Pen Size. Pause, Close. Ends with "All pages traced".

## Context menus

### Table menu
Edit Attributes. Row: add above, add below, delete. Column: add left, add right, delete. Sort by this column A→Z / Z→A. Delete table.

### Selection / right-click menus
Paste, **Paste preserving formatting**, Select All.

| Group | Items |
| --- | --- |
| Cursor | Locate Cursor, Summon Cursor |
| Insert | Image, Table, Link, Map, Banner, Horizontal Line, Time / Date, Icons, E-Sign |
| Add | Page header, Page footer, New page after, New page before |
| Find | Find in pages, Find and Replace |
| Warp | Warp to title, Warp to page, Warp to last edit |
| Delete | Delete current page |

### Other UI
- Snippet bar: third scrollable toolbar row, Finish button.
- Overflow notice: "Content exceeds page, add a new page".
- Popup collapse toggle.
