# Source 38: Editor Widgets, Part 2: Instances, Collages, Toolbar Dock, Dragging, Persistence, Insert Menu (lines 39757-40307)

Continues [[Source 37|Sugarcane-Editor-Source-37-Editor-Widgets-Styles-Helpers-Catalogue]]. Still inside the `EditorWidgets` IIFE (ends at line 40307 with `})();`). Public handle: `window.EditorWidgets = {create, createCollage, remove, catalog: CAT, instances: inst}`.

## `create(id, size, pos, cfg)`

1. Looks up the definition (`defOf`). **One of each**: an existing instance with the same id is removed first (silently).
2. `size` is `'icon'` or `'basic'`. Stats are computed if needed.
3. Builds `div.ew.ew-<size>` (`data-ew=id`, `z-index:9050`, `role=group`, `aria-label`), with `.ew-body`.
4. Content by type/size:
   - **Collage**: `buildCollage(o)`.
   - **Basic**: the body (set buttons, action pill or stat readout) is the widget.
   - **Icon**: a 44 px round `.ew-fab` button with the icon and a `.ew-badge` (from `def.badge()`); non-action widgets also get a popover `.ew-pop.up.al-l` holding the body. Click: action types run (via `deferAct`), `def.tap()` if defined, else toggle the popover (`closePops`, `o.update()`, `placePop(el, pop)`).
5. Appended to `body`. `mousedown` is `preventDefault`ed (except on textarea/input) so the **text selection in the document is kept**; keydown does not bubble to the editor. `attachDrag(o)`.
6. **Double-click** switches basic and icon size (ignored when docked, on buttons/inputs, inside a collage popover; cancels a pending single-click action).
7. Placement: given `pos` clamped, else `defaultSlot`. Fades in on the next frame (`ew-in`). `save()`, `syncMenu()`.

## Removing, resizing, collage membership

| Function | Does |
| --- | --- |
| `remove(id, silent, keepKids)` | Deletes the instance; a collage releases its children (`releaseKids`) unless `keepKids`; a widget inside a collage is removed immediately and the collage updated; otherwise fades out (`ew-out`, removed after 180 ms) and `syncDock()` |
| `releaseKids(collage)` | Children return to the screen, each at its default slot |
| `absorb(id, before, collage)` | Moves a floating widget into a collage grid (collages cannot nest); `inCollage`, `parent`; updates and saves |
| `eject(o)` | Pulls a child out to where it was on screen, closes the collage popover |
| `swapSize(id, size)` | Rebuilds the widget at the new size in the same place; keeps its slot inside a collage; a collage rebuilds and carries its children over |
| `closePops(except)` | Closes every open icon-size popover except the given one |

## Toolbar dock

Expanded (basic-size) widgets can live at the **end of the main toolbar** in `#ewDock` (`.ew-dock`, `.has` when non-empty).

| Function | Does |
| --- | --- |
| `getDock()` | Creates `#ewDock` in `.toolbar` on demand and observes it with a `ResizeObserver` |
| `syncDock()` | Toggles `.has`, refreshes arrows |
| `dock(o, before)` | Only non-collage basic widgets. Ejects from a collage, marks `ew-docked`, clears position, inserts before the given sibling or at the end, saves |
| `undock(o)` | Back to floating at its current screen position |
| `dockHit(x, y)` | True when the point is within the visible toolbar rect (4 px tolerance) |
| `dockSlot(x)` | Where a drop at `x` would land: the first docked child whose midpoint is right of `x`, else after the last; returns `{before, x, top, h}` for the marker |
| `showMark(slot)` | `#ewDockMark` vertical drop marker (`.ew-dock-mark`) |

**Toolbar scrolling** (`tbArrows`): once, creates two edge buttons `.ew-tbarrow l/r` (chevrons) on `body`. Click scrolls 60% of the toolbar width smoothly; **press and hold** scrolls continuously (13 px/frame). The mouse **wheel** scrolls the toolbar horizontally when it overflows (vertical wheel movement dominant, not over a textarea). Arrows show only when there is content to scroll and the toolbar is visible; repositioned on scroll, resize (`ResizeObserver`) and every 1.5 s. `tbAuto(dir)` auto-scrolls 14 px per 16 ms while dragging near the toolbar edges (within **56 px**).

## Collages (`buildCollage`)

Up to **5**. A collage is a trigger (basic: pill with icon and label `Name · N`; icon: FAB with a count badge) plus a popover `.ew-collage-pop` holding a header (title and a gear button `Collage settings`), a grid of child widgets, and the hint `Drag widgets onto the collage to keep them here` (shown while empty). `o.paint()` applies `cfg` (background color, icon color or custom SVG, text color, name). `o.update()` refreshes the count and repositions an open popover.

### Settings modal (`openColSettings`)

Dialog `#ewColMdl` with a **live preview** (pill and round chip), fields: **Name** (max 24; blank falls back to the default name), **Icon** (a "pick" button reuses the app's icon chooser, see below), colors **Collage color** (default `#1976d2`), **Icon color** (`#ffffff`), **Text color** (`#ffffff`) each with a reset to automatic, **Reset all**, Cancel, **Save**. Custom icons over **80000 characters** are rejected (`That icon is too large`). Escape closes it (unless the icon chooser is open). Save is ignored if the collage no longer exists.

### Icon pick mode

`window.openIconModal` and `window.insertSelectedIcon` are **wrapped**: normal use is unchanged. `pickIcon(cb)` opens the chooser at `z-index:9400` with the button relabeled `Use icon` and title `Choose collage icon`; the selected icon's raw SVG goes to the callback instead of being inserted into the document. `resetIconMdl()` restores the normal label, title and z-index. If the chooser is missing, toast `Icon chooser unavailable`.

## Positions and persistence

| Function | Does |
| --- | --- |
| `clampPos(el, x, y)` | Keeps the widget within the window with a 4 px margin |
| `hit(a, b, margin)` | Rect overlap test |
| `defaultSlot(el)` | Starts at the right edge below the editor top (at least 60 px), scans columns leftward (step 200 px, up to 8) and rows downward (step 50 px) for the first spot that avoids other floating widgets and the page indicator (6 px gap); otherwise a cascade offset of 14 px per existing widget |
| `save()` | `localStorage['sc_editor_widgets_v1']` = JSON list. Docked: `{id, size:'basic', dock:index}`. In a collage: `{id, size, col: collageId}`. Floating: `{id, size, x, y}` as **fractions of the window** (x/innerWidth, y/innerHeight), plus `cfg` for collages |
| `restore()` | Recreates widgets (valid definitions with a position, dock index or collage), then docks by order, then moves collage children in; orphans get a default slot |

A window `resize` re-clamps floating widgets.

## Dragging and the discard bin

Press and **hold 300 ms** (or grab `.ew-grip` and move more than 7 px) to start dragging; moving more than 7 px before the hold ends cancels it. Inputs and textareas never start a drag. On start: ejects from collage / undocks, closes the open popover, adds `ew-drag`, captures the pointer, vibrates 15 ms, closes the Insert dropdown, and shows the bin.

- **Bin**: if `#insertDdBtn` is on screen it **turns into a red "Discard" button** (original HTML restored afterward); otherwise the floating `#ewBin` pill appears at the bottom. `overBin` uses a 14 px margin and toggles the hot state. Dropping on the bin removes the widget with toast `<label> removed`.
- **Collage drop**: hovering a collage (or its open popover, 8 px margin) shows `ew-drop`; dropping absorbs the widget.
- **Toolbar drop**: over the toolbar (not for collages) shows a drop marker and highlights `.toolbar.ew-dock-hot`; dropping docks it (an icon-size widget is first switched to basic) at the marked position; if docking fails it falls back to the clamped floating position. A canceled pointer just clamps.
- After a drag, clicks are suppressed for 350 ms so the drop does not trigger a button. Touch `touchmove` is prevented only while dragging, so docked widgets can still swipe-scroll the toolbar. Context menu is blocked during a hold.
- Clicking anywhere outside widgets closes popovers.

## Refresh loop

`refresh()`: recomputes stats if dirty, captures the selection text, calls every widget's `update()`. `queue(setDirty)` debounces **140 ms**. Triggers: `input` (marks dirty), `selectionchange`, `fullscreenchange`, any click, editor wrapper scroll. Timers: every **2 s** forced dirty refresh (catches imports, undo, programmatic edits); every **1 s** update of widgets flagged `tick` (clock, timer).

## Insert menu: Editor section

`openEditorWidgetsMenu()` (called by the Insert dropdown) builds `#ewDdList` once, hides the main and Forms lists and shows this grid. `closeFormsMenu` is wrapped to also hide it.

`buildMenu()`: a **Basic / Icon** segmented switch (stored in `sc_ew_menu_size`), a hint (`Tap to place. Hold to move. Drop on the bin to remove. Double-click a widget to switch between basic and icon size. Drag an expanded widget onto the toolbar...`), then one group label per catalogue group (Organize, Counters, Formatting, Document, Display, Tools) with one button per widget. Clicking closes the Insert dropdown and creates the widget at the chosen size (collages via `createCollage`). `syncMenu()` marks placed widgets (`ew-placed`) and labels the collage button `Collage (n/5)`.

Startup: `tbArrows()`, expose `window.EditorWidgets`, `restore()`, `queue(true)`.

## Next section (line 40308 on)

`<style id="sc-v101-style">`: while any popup is open, floating editor widgets blur along with the backdrop.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
