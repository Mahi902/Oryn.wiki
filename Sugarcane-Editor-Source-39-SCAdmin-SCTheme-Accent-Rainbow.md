# Source 39: SCAdmin (Admin Gate), SCTheme (Theme Panel, Accents, Rainbow Bloom) (lines 40308-40725)

Follows [[Source 38|Sugarcane-Editor-Source-38-Editor-Widgets-Instances-Collage-Dock-Drag-Menu]]. Two role-gated systems that both read the **same public list**, `https://mahi902.github.io/Oryn/su.json`, keyed by the signed-in Google email (`_googleUser.email`): `SCAdmin` needs role `admin`, `SCTheme` needs tag `verified`. See [[Source 30|Sugarcane-Editor-Source-30-SCCtl-Admin-Ability-Host-Permissions-UI]] for what Admin Ability unlocks.

## Small CSS blocks (40309-40334)

| Block | Rules |
| --- | --- |
| `sc-v101-style` | While any `.modal.open` or `.ew-mdl` exists, floating widgets (`.ew`, `#pageIndicator`, `#viewingFab`, `#inkTraceFab`, `#viewingPanel`, `#inkTracePanel`, `#ewBin`) get `blur(3px)` and `pointer-events:none`; `.ew-mdl` gets a 3 px backdrop blur; `.ew-menu-hint{contain:inline-size}` and `#ewDdList{max-width:300px}` so the long hint cannot stretch the Insert menu |
| `sc-v105-style` | `.sc-admin-badge` (tiny accent pill `ADMIN`), `.sc-admin-box` buttons and status, `.sc-admin-pick`, `.sc-acx` (admin collab options rows: `.sc-acx-h` heading, `.sc-acx-row`, `.sc-acx-name`, small buttons, `.d` = red danger, text inputs) |

## SCAdmin (v150): Google login + `su.json` "Admin" role gates Admin Ability

State `{status, msg}`, `status` in `nologin`, `checking`, `admin`, `denied`, `error`. Other vars: `busy` (in-flight verify promise), `sel` (chosen user id), `open`, `colOpen`, `lastEmail`, `wasAdmin`, `lastTry`.

**Roles lookup.** `rolesOf(entry)` reads `roles` (or `role`), array or comma string, lowercased. `findEntry(data, email)` accepts: an array of `{email, ...}`, an object with a `users` array, or an object keyed by email (value an object, or a plain roles string). Fetches always use `?t=<now>` with `cache:'no-store'`.

| Function | Does |
| --- | --- |
| `checkEmail(email)` | Boolean: entry exists and has `admin`. Used by the **host** to verify a relayed admin command (see Source 28). Any failure = false |
| `verify(force)` | Returns true immediately if already admin (unless forced); shares one in-flight promise. Messages: `Sign in with Google to use Admin Ability.`, `Verifying...`, `Your email is not listed.`, `Your account does not have the Admin role.`, `Verified admin: <email>`, `Could not verify admin list (<reason>).`. On success calls `SCCollab.refreshPresence()` (so the ADMIN badge can show) |
| `require()` | `verify(false)`; toasts the failure message |
| `autoVerify()` | Verifies when logged in and status is `nologin`, or `error` more than **15 s** after the last try, or the signed-in email changed |
| `badgePublic()` | True when admin **and** the stored `scAdminBadge` = `public` (default hidden) |
| `setBadge(v)` | Admin only; stores the choice, refreshes presence, toast says the badge is visible to everyone or hidden |

**UI.** The sidebar sections `#adminAbilitySbSection` and `#adminCollabSbSection` show only while verified (also during a re-check if previously admin, to avoid flicker). `#scPageSrcBtn` (page source button) is shown only to admins (`syncPageSrcBtn`).

Admin Ability box (`#scAdminBox`): colored status line, **Verify admin / Re-verify**, a `Show permanent Admin badge` toggle, a **User** picker (disabled until a collab room has people: `Join a Collab session first`), **Edit permissions** (needs a chosen user; calls `require()` then `SCCtl.open(id)`).

User chooser (`#scAdminChooser`, a standard `.modal` with a search box): lists `SCCollab._peerList()` sorted with yourself first then by name; `choose(id)`, `filter(q)`.

Admin Collab Options (`renderCollab`, dropdown `#scAdminColDropdown`): only inside a session; shows `Host or join a Collab session to use these options.` otherwise; `Loading...` while it asks for state (`_admCollab('state')`). Sections: **Join requests** (approve/deny), **People** (kick/ban with ADMIN badges), **Session settings** (password toggle and 4-digit code, require approval, allow add-ons, chat cooldown seconds). It does not re-render while one of its inputs has focus. `cx(cmd, value)`: `require()` first; **ban asks `confirm('Ban this user from the session?')`**; booleans become `{v}`; toast `Not connected to the session` if sending fails; re-render after 150 ms.

Timers: `autoVerify` 1.5 s after load, then every **4 s** with `render()`; a separate interval refreshes the admin collab panel (guest admins re-request state when it is open).

## `window._scAcc()` (v155)

Returns the live accent color by measuring the computed color of a hidden span styled `color:var(--ui-link)`, because canvas and fabric drawing cannot read CSS variables.

## SCTheme (v152): Theme Panel for users tagged "verified"

Storage: `sc-theme-prefs` (JSON `{accent, css, bloom, palette}`, default `{accent:'blueberry', css:'', bloom:false, palette:'default'}`) and `sc-theme-verified` (`'1'`). Panel image `.../img/verifiedonlybottomright.png`. A user is verified if their entry's `tags`, `tag`, `roles` or `role` includes `verified`.

### Accents (`ACC`)

Each: name, subtitle, two swatch colors, hue `h`, saturation multiplier `sat`, lightness shift for light/dark (`l`, `ld`), text-on-accent color `on`, panel image filter `img`, and text tint `tx` (`l`/`d` = `[hue, saturation %, dark-text shift, light-text shift]`).

| Key | Name | Look |
| --- | --- | --- |
| `cherry` | Cherry | Red, hue 355 |
| `blueberry` | Blueberry | Blue (**default**, no overrides) |
| `pineapple` | Pineapple | Yellow, hue 46, dark text `#2b2200` |
| `grape` | Grape | Green, hue 130, saturation .75 |
| `blackberry` | Blackberry | Special black (saturation 0, lightness -32/-14), panel image grayscale |
| `coconut` | Coconut | Special white (lightness +24/+36), text `#1c2a33` |
| `rainbow` | Rainbow | Animated (below) |

The theme works by setting CSS variables on `<html>`: `--sc-h`, `--sc-s`, `--sc-l`, `--sc-on-a` (accent), `--sc-th/ts/tld/tll` (text tint), and for "other UI colors" (file badges, delete icons, status) `--sc-hk`, `--sc-rb`, `--sc-rs`, `--sc-rl`: non-special skins compress those hues toward the accent (`k = .35`), special skins keep hues but mute them (`k = 1`, saturation `.42`). `body[data-sc-accent]` marks an active skin. `VARS` lists every variable that `clearVars()` removes.

### Rainbow and palettes

`PAL`: `default`, `soft` (saturation .62), `dark` (lightness -14), `light`, `creamy` (.36), `vibrant` (1.3), each with saturation `s`, lightness `l`/`ld`, and `on` text color. `startRainbow()` advances hue by **3 every 100 ms**, updating `--sc-rb`, `--sc-h`, `--sc-th` and the panel image `hue-rotate`.

### Rainbow bloom

Optional (verified users, any non-rainbow accent): UI elements **near the pointer** turn rainbow, nothing else. Radius `BL_R = 135 px`. Scans points at rings `[20,6] [44,8] [70,10] [98,12] [128,14]` (radius, count) with `elementsFromPoint` (top 4 per point), picks interactive components (`BL_COMP`, hoisting to an outer button-like parent `BL_OUTER`, never inside `#editorArea`), small text-only elements qualify too (<= 360x140, < 4 children). Each picked element gets class `sc-bl` and per-element variables: hue from phase + angle from the pointer + distance, strength `f` = smoothstep(`1 - dist/135`), blending saturation/lightness from the accent base toward the palette. Runs every **70 ms** while the pointer is active, ends 4 s after the last mouse move (touch/pen: 1.1 s, 0.7 s after release) or when the mouse leaves the window. Elements outside the radius are cleared.

`markDel()` tags delete-type icons (`DELI`: `delete`, `delete_forever`, `delete_outline`, `delete_sweep`, `auto_delete`, `delete_history`, `remove_circle`, `remove_circle_outline`, `playlist_remove`, `folder_delete`, `backspace`) outside the editor so Rainbow can rotate their red (400 ms debounce; a `MutationObserver` re-triggers it).

### Panel and API

`ensureStyle()` injects `#scThemeCss` (panel overlay `z-index:9300`, 340 px box, swatch grid, segmented Light/Dark, `Rainbow` button, palette chips, custom CSS buttons) plus per-accent selectors that recolor accent-filled controls. `build()`, `renderBody()`, `open()` (verified only; closes other overlays via `_closeAllOverlays`), `close()` (also Escape).

Panel sections: **Main theme** (Light / Dark), **Accent** (6 swatches + Rainbow), **Rainbow bloom** toggle (`Rainbow glow around your cursor or touch`), **Rainbow palette** (shown for rainbow or bloom), **Custom CSS** (`Upload CSS` / `Replace CSS`, clear; note `Overrides the theme and accent.` or `Custom CSS is overriding everything.`).

`SCTheme` API: `verified()`, `open`, `close`, `mode(dark)` (toggles `dark` on body and `<html>`, sets cookie `toolsuite_theme` for 1 year, calls `vhFixSelectStyle`, reapplies), `accent(k)` (clears custom CSS), `pick()` (file input `.css`), `clearCss()`, `bloom()`, `palette(k)`, `check()`.

`apply()`: clears variables, applies custom CSS (`<style id="sc-theme-custom-css">`), and **only for verified users** applies accent/rainbow/bloom; custom CSS (when set) overrides accents. `reset()` restores defaults and clears verification. `check()` (1.5 s after boot, then every **5 s**): not signed in -> reset after 8 s if it was verified; signed in -> verified iff the entry has the tag; losing the tag resets prefs.

## Start of next section (40726)

`<style id="scMotion">` begins with root defaults `--sc-rb:0; --sc-h:210; --sc-s:1; --sc-l:0%; --sc-on-a:#fff; --sc-th:0; --sc-ts:0%; --sc-tld:0%; --sc-tll:0%` and a layout-picker rule (`#vwLayoutRow .vw-mode-btn` uses the neutral text color).

Back: [[Sugarcane Editor|Sugarcane-Editor]]
