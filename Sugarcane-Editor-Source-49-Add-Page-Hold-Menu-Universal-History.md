# Source 49: Map Double-Click, Add Page Hold Menu, Universal History (`SCHistory`) (lines 44399-44782)

Follows [[Source 48|Sugarcane-Editor-Source-48-Map-Engine-SCMap]]. The short user-level history summary is at the top of [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]].

## Map double-click (44399)

Capture-phase `dblclick`: on an `<img>` with `data-map-state`, cancels the event and calls `openMapModal(img)` (edit mode, Source 48).

## Add Page button: hold or right-click (44402-44457)

Selector `.add-page-btn`. Constants `DELAY = 500` ms (tap vs hold), `FILL = 1500` ms. State: `btn`, `fill`, timers `dT`/`fT`, `holding`, `done`, `menu`, `lastType` (last `pointerType`).

- **Hold**: `pointerdown` (primary button, not disabled) adds `apb-hold` and ensures the button's DOM is wrapped as `span.apb-clip > span.apb-fill` plus `span.apb-content` (rebuilds if missing). After 500 ms adds `filling` and animates `.apb-fill` width 0 -> 100% over 1.5 s; when full: `done=true`, reset, **`openMenu()`**. `pointerup` / `pointercancel` / `pointerleave` (leave only if on the button) reset the fill (`width .15s`). The click that follows a completed hold is swallowed.
- **Right-click** (`contextmenu`): opens the same menu, except for **touch/pen** (long press there would double-fire).
- **Menu** `div.apb-choose` replaces the button (same width, height >= 48 px; the button is hidden): three buttons **Before** (`note_add`), **Cancel** (`close`, class `apb-cancel`), **After** (`post_add`). An outside `pointerdown` (capture) closes it. On close the button reappears with a short `apb-back` animation.
- **After** = the normal `addNewPage()`. **Before** = `insertBeforeLast()`: gate `_scGate('addPageBefore')` (permission check, Source 30/31), builds a page via `_buildPageOuter(<timestamp>_<random>)`, inserts it **before the last `.page-outer`**, mints its certificate (`certMintForPage`), `_refreshPageState()`, focuses its `.page-content`, scrolls it to center, `DOC.schedule()`, toast `Page added before last` (success).

## Universal History

One undo/redo for everything in the pages. A `MutationObserver` on `#editorArea` records **every** change as reversible operations, so new features are covered with no registration. Live nodes are kept (never re-parsed) so listeners survive. Sidebar inputs are recorded too. Exits if `SCHistory` exists or `#editorArea` is missing.

### Constants

`MAX_STEPS = 400`, `TYPE_MS = 1000` (typing merge window), `GAP_MS = 150` (non-typing merge window), `SETTLE_MS = 250` (post-apply quiet time), `HUGE = 4000` (a mutation batch larger than this **clears history** instead of recording: bulk loads). `ROOT_SEL = '.page-content,.page-header-area,.page-footer-area'`.

**Ignored subtrees** (`ignoreSels`): `.add-page-btn`, `.apb-choose`, `.page-num-stamp`, `.page-margin-overlay`, `.page-scale-ruler`, `.ruler-corner`, `.watermark`, `[data-undo-ignore]`.
**Decoration classes** (`decorCls`): `spell-error`, `spell-corrected`, `grammar-error`, `offensive-word`, `sc-hit-bad`.
**Transient class** regex: any class segment among `selected active hover hovering focus focused dragging dragover drag-over resizing highlight highlighted holding filling flash flashing picked img-active`, and `pi-drag`.
**Transient style props**: `cursor outline outline-offset transition pointer-events user-select -webkit-user-select will-change caret-color animation touch-action`.
**Sidebar controls skipped** (`ctrlIgnore`): class/id containing `chat`, `search`, `find`, `replace`, `prompt`, or `data-undo-ignore`. **Input types skipped**: `button submit reset file password image hidden`.

### State `H`

`undo[]`, `redo[]`, `mute` (counter), `applying`, `settle` (timestamp), `lastSel`, `lastBI` (last `beforeinput`), `textBase` (WeakMap root -> text snapshot), `pendCtrl[]` (pending sidebar-control changes), `ctrlTimer`, `gesture`, `lastKnown` (WeakMap control -> value), `radioPrev` (Map name -> checked radio).

### Classification of a mutation record (`classify`)

| Result | When |
| --- | --- |
| `drop` | Target or all changed nodes are inside an ignored subtree; attribute value unchanged |
| `attr-t` (transient) | `spellcheck` attribute; `class` change where every added/removed class is transient or decoration; `style` change where every changed property is transient |
| `struct-d` (decorative) | Text-node changes; child list changes where all nodes are text or decoration elements |
| `real` | Everything else |

Records become ops: `{k:'a', t, n, ov, nv}` (attribute), `{k:'c', t, ov, nv}` (character data), `{k:'l', t, add[], rem[], prev, next}` (child list). `inv`/`fwd` apply them (child ops re-insert before a reference sibling found via `refFor`, falling back to the previous sibling's next). Errors swallowed.

### Recording (`obs` callback)

Skipped while applying, muted, inside the 250 ms settle window, during document loading (`_isLoadingData` or `DOC.opening`), or **while collaboration is on** (`#collabBanner.visible`; Yjs owns history then). Over 4000 records: `clear()`. Otherwise each record is classified; `drop`s removed; kept records' root (`.page-content` etc.) text is compared to `textBase` to detect real text change. A batch is **decorative** when all kept records are decorative/transient, no text changed and no control change is pending.

`commit(ops, typing, root, decorative)`:
- **Decorative**: never its own step. If a redo stack exists the marks are **reverted** (so redo is not destroyed); otherwise appended to the previous step.
- **Merge** into the last step (when redo is empty) if: a slider/color **gesture** is active; or both are typing in the same root within **1 s**; or both non-typing within **150 ms**; or the last step was control-only within 150 ms. Merged steps update `selA` and timestamp.
- Otherwise push `{ops, ctrl, typing, root, t, selB: H.lastSel, selA}`, clear redo, trim to 400 (oldest dropped).
- **Typing** = a `beforeinput` of type `insertText`, `insertCompositionText`, `deleteContent`, `deleteWord`, `insertReplacementText`, `deleteSoftLine` or `deleteHardLine` within **120 ms**.

### Sidebar settings

Tracked: `input/select/textarea` inside `.sidebar` that pass the skip lists. Values known on `pointerdown` / `focusin` / `keydown` (`lastKnown`; radios via `radioPrev`); sliders and color pickers set `gesture` on pointerdown (cleared 300 ms after release) so a drag is **one step**. On `change`: records `{kind:'radio'|'checkbox'|'value', el, prev/old, nw}` into `pendCtrl`, flushed after **60 ms** into a control-only step (`ctrlOnly`) unless it merges into a DOM step. Replay (`setCtrl`) sets the value/checked state and dispatches `input` then `change`, so the app re-applies the setting itself.

### Applying (`run`, `undo`, `redo`)

`run(entry, dir)`: sets `applying`; undo = inverse ops in **reverse** order then controls reversed; redo = forward in order. `afterApply`: if page-level nodes (area, `.page-outer`, `.page`) were touched, rebuilds `CERT.list` from `data-auth`, `S.pageCount`, clears a stale `S.currentContextPage`, `_refreshPageState()`, `renderPageManagerList()`; else `updateWordCount()`; always `DOC.schedule()` and re-seeds text snapshots. In `finally`: `obs.takeRecords()` (discard own mutations), `applying=false`, settle +250 ms. Selection restored from `selB` (undo) / `selA` (redo) with clamped offsets, focusing the editable host and scrolling into view; falls back to scrolling the last op's node.

`undo()` / `redo()`: with collab on they call the **native** command; flush pending control changes first; empty stack toasts `Nothing to undo` / `Nothing to redo`.

### Routing every trigger

- `document.execCommand` is **overridden**: `'undo'` / `'redo'` call this engine, everything else passes to the native command (`nativeExec`). So toolbar buttons and other modules calling `execCommand('undo')` all hit it.
- **Ctrl/Cmd+Z**, **Ctrl/Cmd+Y**, **Ctrl/Cmd+Shift+Z** (no Alt) intercepted in capture phase, except inside `input/textarea/select` (they keep their own undo) and contenteditables outside `#editorArea`.
- `beforeinput` `historyUndo` / `historyRedo` inside the editor are cancelled and rerouted.

### Fresh history

`loadData` and `resetPages` are wrapped (promise-aware): muted during the call, then `clear()` (empties stacks, re-seeds text, snapshots selection) and a **1.5 s** settle window.

### API

`window.SCHistory = { undo, redo, clear, canUndo, canRedo, mute(fn), ignore(selector), decor(className), _state }`. `mute(fn)` runs `fn` unrecorded (discards its mutations, re-seeds text). `ignore` / `decor` extend the ignore and decoration lists for future transient UI.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
