# Source 35: v90 Small-Screen Sheet Docking (Bottom/Top Handle, Ghost-Out Exit) (lines 38676-38896)

Follows [[Source 34|Sugarcane-Editor-Source-34-Companion-API-Format-Icons]]. One IIFE in `<script id="sc-v90-sheets">`, guarded by `window.__scSheetDock` so it runs once.

## What it does

1. The small **handle ("tab")** at the edge of every mobile bottom sheet is a button: tapping it sends the sheet off the bottom edge and drops it in from the **top** (below the toolbar and any banner). Tap again to send it back down.
2. Sheets that used to just vanish now **fade down** (or up, when docked to the top) as they close.
3. The choice is **sticky**: after one sheet is moved to the top, every sheet opens at the top until a handle is tapped again.

## Constants

| Name | Value / meaning |
| --- | --- |
| `reduced()` | `prefers-reduced-motion: reduce`. All animation paths skip straight to the final state |
| `narrow(n)` | `window.innerWidth <= n` |
| `DOCK_SEL` | Dockable elements: `.mbox`, `.ctx-popup.bottom-sheet`, `#tableCtxMenu.bottom-sheet`, `#insertDropdown.bottom-sheet`, `#formatBlockDropdown.bottom-sheet`, `.hrnav-panel` |
| `WATCH_SEL` | Observed hosts: `.modal`, `.ctx-popup`, `#tableCtxMenu`, `#insertDropdown`, `#formatBlockDropdown`, `#hrNavMenu`, `#imgNavMenu`, `#tableNavMenu`, `#linkNavMenu` |
| `OPTS` | `MutationObserver` options: attributes `class` and `style` with old values |
| `PREF_KEY` | `localStorage['sc-sheet-dock']` = `'top'` when docked at the top. Falls back to `window.__scSheetDockTop` if storage throws |

`setPref(top)` sets `window.__scSheetDockTop`, toggles class `sc-sheets-top` on `<html>`, and stores the preference.

## Top offset

`updateOffset()`: sets CSS variable `--sheet-top-offset` to the lowest bottom edge (rounded up, px) among visible `.toolbar`, `#snippetToolbar`, `#collabBanner` elements. Ignored: `display:none`, `visibility:hidden`, height < 2, fully above the viewport, or starting below **40%** of the viewport height. Recomputed on `resize` and whenever a sheet is docked or shown at the top.

## Kinds

| `kindOf(el)` | Elements | Host (`hostOf`) |
| --- | --- | --- |
| `mbox` | `.mbox` (modal box) | its `.modal` |
| `nav` | `.hrnav-panel` | its parent (`#hrNavMenu` etc.) |
| `sheet` | everything else | none |

`sheetKind(el)` (for observed elements): `popup` (`.ctx-popup`), `inline` (`#tableCtxMenu`, `#insertDropdown`, `#formatBlockDropdown`), `nav` (`hr|img|table|link` + `NavMenu` ids), else `null`.

`isShown(kind, class, style)`: popup = has `open` and `bottom-sheet`; inline = has `bottom-sheet` and style is not `display:none`; nav = inline style `display:flex|block`. `norm()` pads class strings with spaces for whole-word matches.

## Docking animation: `toggleDock(el, kind)`

Flips `sheet-top` on the element. Sets the sticky preference, updates the offset, then:

1. `apply()`: toggles `sheet-top`, adds `sheet-moved`, toggles `sheet-top-host` on the host, and attaches the observer (to the host for `mbox`, and to the element).
2. `nav` panels get `animation:none` first.
3. With reduced motion: apply immediately.
4. Otherwise (`el._scDocking = true` blocks re-entry): **sink out** 150 ms (`translateY(+-44px)`, fade out, cubic-bezier `.4,0,1,1`; sinks the way it was leaving: down when going to the top... sign is `toTop ? 44 : -44`), apply, then **drop in**: to the top = slide down from `-height` with a `clip-path` so it emerges from under the toolbar (340 ms); to the bottom = rise from `translateY(70%)` with fade (300 ms), easing `cubic-bezier(.22,1,.36,1)`. The first animation is cancelled and `_scDocking` cleared on finish or cancel.

## Handle click handler (capture phase on `document`)

A click is treated as a handle tap only when **all** hold:

- The target is inside a `DOCK_SEL` element that is not mid-animation.
- Width gate: `mbox` needs `innerWidth <= 600` **and** an open modal; others need `<= 768`.
- Not in `peek-mode`.
- The target is the element itself or is **not** inside `button, a, input, select, textarea, label, [onclick]`.
- Vertical zone: distance from the docked edge is 0-30 px (`mbox`), 0-22 (`nav`), 0-20 (sheet), measured from the **top** edge when at the bottom, from the **bottom** edge when docked at the top.
- Horizontally within **44 px** of the element's center.
- A bottom-docked `mbox` must not be scrolled (`scrollTop <= 6`).

Then `preventDefault`, `stopPropagation`, `toggleDock`.

## Reset and sticky behavior

`cleanupDock(el, kind)`: strips `sheet-top`/`sheet-moved` (and `sheet-top-host` for nav hosts) when a sheet closes or enters peek.

`window.scUndockIn(modal)` (public, called by modal close code): no-op if the modal is open and the preference is top; else clears `sheet-top`, `sheet-moved` on its `.mbox` and `sheet-top-host` on the modal.

`handle(el, state)` (called from the observer per changed element):

- A `.modal`: when closed, `scUndockIn`; when open, on `<=600` px with the top preference, put its `.mbox` at the top (`sheet-top`, `sheet-moved`, host class).
- Other kinds: compare was-shown vs now-shown using the recorded **old** class/style. Shown -> hidden triggers `ghostOut`. Hidden or peeking sheets get `cleanupDock`. A sheet that appears (or leaves peek) with the top preference and not mid-dock gets `sheet-top`; `nav` panels (`<=768` px only) also get `sheet-top-host` and the `sheetSlideDown .28s` entry animation.

`OBS` coalesces records per target, remembering the **first** old class and old style, then calls `handle` per element.

## Fade-out ghost: `ghostOut(el, kind, oldClass, oldStyle)`

Skipped under reduced motion. Because the real element is already hidden, a **clone** (`.sheet-ghost`, old class and style restored, `aria-hidden`, `autofocus` removed, forced `display:block`/`flex` for inline/nav) is appended to `body` and animated 220 ms (`fill:forwards`): bottom sheets move down 42 px and fade; top-docked sheets slide up and are clipped (`translateY(-100%)`, clip-path); nav ghosts fade while the panel moves 42 px. Removed on finish and by a 500 ms safety timeout.

## Start

`start()` (on `DOMContentLoaded` if still loading): `updateOffset()`, set `sc-sheets-top` from the stored preference, observe every `WATCH_SEL` element.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
