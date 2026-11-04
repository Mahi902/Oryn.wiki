# Source 44: Modular Sidebar, HR Popup Helpers (`hrx*`), Hold-Navigators for Text/Banner/Form/Formula (lines 42418-42763)

Follows [[Source 43|Sugarcane-Editor-Source-43-Storage-Tray-Script-Radial-Menu]]. User-level summary of the sidebar editor is in [[Advanced Behaviors|Sugarcane-Editor-Advanced-Behaviors]]; the generic hold gesture `bindInsertHoldNav` is in [[Source 4|Sugarcane-Editor-Source-04-Fancy-Fonts-Snippets-Popups-Hold-Navigators]].

| Lines | Id | Role |
| --- | --- | --- |
| 42418-42578 | (anonymous script) | Modular Sidebar |
| 42579-42651 | `hrxHelpers` | HR popup sync helpers |
| 42652-42666 | `hrxStyles3` | Skin shared by the four navigator sheets |
| 42667-42763 | `insertHoldNavExtra` | `makeNav` factory + four navigators |

## Modular Sidebar

Header: hold **Collapse** for 3 s -> edit mode (move / hide / float / open upward). Exits silently without `#sidebar` or its direct `.collapse-btn` child. Layout key: **`localStorage` `sc_sb_layout_v1`**, shape `{order:[keys], hidden:[keys], up:[keys], float:{key:{x,y}}, right:bool, ctop:bool}`.

### Section registry

`register(sec, late)` runs for every direct `.sb-section` child (and later for any section added dynamically; a `MutationObserver` on `#sidebar` childList). Key = slug of the section's `.aw-header-label` / `.sb-title` text (lowercase, non-alphanumerics removed; duplicates get `2`, `3`...; fallback `section`), stored as `data-sb-key`. Each section gets an **edit bar** `.sb-edit-bar` inserted as its first child: drag handle `.sb-eb-h` (`drag_indicator`, title `Drag to move`), name `.sb-eb-n`, visibility `.sb-eb-v`, direction `.sb-eb-u`. Late sections that were saved as floating are re-floated immediately.

`paint(sec)` applies state: `.sb-hidden` (on the section, or on its floating host), `.sb-up`, and updates button icon/tooltips: eye `visibility` / `visibility_off` (`Visible — tap to hide` / `Hidden — tap to show`), `vertical_align_bottom` / `vertical_align_top` (`Opens downward — tap to open upward` / `Opens upward — tap to open downward`).

### CSS behavior

| Rule | Effect |
| --- | --- |
| `.sb-edit-bar` | Hidden normally; in `body.sb-editing`: dashed edge-hover border, chip bg, 26 px round buttons, no text selection |
| `body.sb-editing .sb-section>*:not(.sb-edit-bar)` | `pointer-events:none`: section contents are inert while editing |
| `body:not(.sb-editing) .sb-hidden` | `display:none!important`. While editing: 40% opacity + grayscale (visible so it can be un-hidden) |
| `.sb-section.sb-up` | Flex column; the header (`.aw-header`) gets `order:99` (moves to the **bottom**, margin-top 6) and the chevron flips 180 deg (back to 0 when `.open`); edit bar `order:-1` |
| `.sidebar.sb-fw` | **Floating section**: `position:fixed; z-index:7400; width/min-width:258px; max-height:78vh;` card style with `--ui-shadow-lg`, own scroll. `.sb-lift` (while dragging) z `9100` + stronger shadow |
| `.sb-ph` | Drop placeholder: dashed link border, chip bg, 70% opacity, height = section height |
| `.sidebar.sb-drop` | Dashed outline on the sidebar while a drag is over it |
| `body.sb-cbtn-top #sidebar` | Flex column; Collapse button `order:-1` (above all sections), hint `order:-2` |
| `body.sb-right` | `.main-content` becomes `row-reverse`; sidebar shadow flips to the left; collapsed sidebar slides `translateX(255px)`; expand button moves to `right:10px`; both arrow icons mirrored (`scaleX(-1)`); `.page-indicator` right offset `255px + 20px` (20 px when collapsed, via `:has(#sidebar.collapsed)`) |
| `.collapse-btn` | No text selection / touch callout, `touch-action:none`. `.sb-holding::after` is a 25% accent fill animating `width 0 -> 100%` over **2.5 s** (`sbHold`) |

### Entering and leaving edit mode

- **Hold gesture** on Collapse (`pointerdown`, ignored if already editing or non-primary button): at **500 ms** `sb-holding` starts the fill (the first half second distinguishes a tap from a hold), at **3000 ms** `enter()` fires. Moving the pointer **> 14 px**, release, cancel, or mouse leave aborts. After a successful hold the following click is swallowed.
- `enter()`: `body.sb-editing`, inserts `#sbEditHint` at the top of the sidebar, turns the Collapse button into `check` + `Done`, vibrates 30 ms where supported. `exit()` (click on Done in capture phase, or **Escape**): removes mode and hint, restores the original button HTML, **saves**.
- **`#sbEditHint`**: text `Edit mode: drag ⠿ to move a section, or pull it out into the editor. Eye hides it, arrow sets which way it opens.`, a **Reset** pill, and two toggle rows: `Sidebar on the right` (`right`, toggles `sb-right`) and `Collapse button on the top` (`ctop`, toggles `sb-cbtn-top`). Both apply and save on change.
- **Reset**: clears hidden/up, `right`, `ctop`; moves every floating section back into the sidebar (before the Collapse button) and removes the float wrappers; repaints; saves.

### Drag to reorder / float

`pointerdown` on `.sb-eb-h` while editing (primary button): if the section is still docked, a placeholder of equal height is inserted and the section is moved into a new floating wrapper `div.sidebar.sb-fw` (`mkWrap`) at its current screen position (offset -13 px for padding); pointer is captured. On `pointermove` the wrapper follows the pointer; `over` = pointer inside the (non-collapsed) sidebar rect: shows `.sb-drop`, moves the placeholder before the first section whose vertical midpoint is below the pointer (else before the Collapse button) and **auto-scrolls the sidebar** 10 px per event within 40 px of its top/bottom edge; leaving the sidebar removes the placeholder. On release (`drop`): over the sidebar -> section is inserted at the placeholder and the wrapper is deleted (docked); otherwise it stays floating (wrapper de-lifted, `clampW` keeps it at least 4 px inside the viewport and at most `innerHeight - 60` from top). Always repaints and saves.

### Restore on load

`order` re-inserts docked sections before the Collapse button; every `float` entry wraps its section in a `.sb-fw` at the saved `x, y` (clamped). `resize` re-clamps all floating wrappers. `save()` rebuilds `order` from the live DOM and `float` from wrapper positions.

## hrxHelpers: HR popup sync

`HRX_COLORS = ["#cccccc","#888888","#1f2937","#e53935","#fb8c00","#43a047","#1976d2","#8e24aa"]` (swatch palette used by the HR style sheet, Source 5).

| Function | Does |
| --- | --- |
| `hrxPaint(el, sp)` | Renders a preview line from spec `sp`: resets `cssText` to `width:100%; opacity`; **gradient** = height = width px, radius = width, `linear-gradient(angle, from, to)`; **solid** = height 0 + `border-top: <w>px <style> <color>`. Width min 1, default 2 |
| `hrxAccentHex()` | Resolves `var(--ui-link)` through a hidden probe span's computed color and converts `rgb()` to `#rrggbb` (fallback `#1976d2`): the default gradient start |
| `hrxSpecFromHr(hr)` | Reads an `<hr>` into a spec: type from `data-hr-color-type`, color from `borderTopColor` / `borderColor` (via `rgbToHex` when present), gradient `data-hr-grad-from/to/angle` (defaults accent, `#cccccc`, 90), style from `data-hr-line-style` or `borderTopStyle`, width from `borderTopWidth` (default 2), opacity (default 1) |
| `hrxSyncPopup()` | For the current `_hrPopupTarget`: updates `#hrWidthSlider` / `#hrWidthLbl` (`<n>px`), takes the live color from `#hrColorInp`, toggles `.active` on matching `.hrx-sw` swatches, updates the swatch fill of `#hrColorInp_btn`, reads gradient inputs `#hrGradFrom`, `#hrGradTo`, `#hrGradAngle`, sets pill `#hrxPill` (`Gradient` or capitalized line style) and repaints `#hrxPrevLine` |
| `hrxPickColor(c)` | Writes the swatch color into `#hrColorInp`, calls `hrPopupApplyColor()` then `hrxSyncPopup()` |
| `hrxApplyWidth(v)` | Updates the label; if the HR has no border-top-style (or `none`) restores its stored line style (default `solid`); sets `borderTopWidth`; `scheduleAutoSave()`; sync |

**Wrapping**: `showHrPopup`, `hrPopupApplyColor`, `hrPopupApplyOpacity`, `setHrLineStyle`, `setHrColorType` are each wrapped so that `hrxSyncPopup()` runs after them. In addition, `showHrPopup` on an HR **with no `data-hr-grad-from`** seeds `#hrGradFrom` and its swatch with the current accent color first.

## hrxStyles3: shared navigator-sheet skin

Applies to `#textNavMenu`, `#bannerNavMenu`, `#formNavMenu`, `#latexNavMenu` (same selectors as the existing `#hrNavMenu`). `.hrnav-panel` white (`#1e1e1e` dark, `!important`); header bottom border `rgba(128,128,128,.18)`; title/label text color `--ui-text`, hints `--ui-muted`; `.hrnav-confirm` bar tinted with the accent hue (98.6% light; dark `hsl(h+4.3, 24.1%, 11.4%)`), top border; confirm text normal; **Cancel** (`.hrnav-cancel`) = chip bg pill (padding `8 20`, 13 px / 600); **close** = 30 px round chip with muted icon. The first button in the confirm row (Edit) is also restyled (accent pill).

## insertHoldNavExtra: `makeNav(o)` factory

Builds one bottom-sheet "navigator" per object type and binds it to an Insert button with `bindInsertHoldNav(o.btn, open)` (hold to open; see Source 4). Option object: `id`, `btn`, `title`, `icon`, `selector`, `empty`, `confirm`, `yesLabel`, `describe(el,i) -> {label, sub}`, `onConfirm(el)`.

**Sheet**: `div#<id>NavMenu` fixed full-screen (z **9600**, bottom-aligned): backdrop `[data-bk]` (35% black), panel `.hrnav-panel` (max 560 wide, max-height 70vh, radius `18 18 0 0`, scrolling list `#<id>NavList`), header with grab handle, title and close, confirm bar `#<id>NavConfirm` with `Edit` (`data-yes`) and `Cancel` (`data-no`). Helpers: `esc2` (HTML-escape `& < > "`), `snip(t, n)` (collapse whitespace, trim, ellipsis at `n`).

**`open()`**: closes the Insert dropdown (`closeInsertDropdown`), lists every element matching `selector` (document order); empty list shows `o.empty`. Each row: 32 px tinted icon tile, label (max 220 px, ellipsized), optional sub-label, trailing hint `↕ scroll`; hover tint (dark `#2a2a2a`). Calls `_closeAllOverlays(menuId)`, shows the sheet with `sheetSlideUp .22s`.

**`preview(el)` (tap a row)**: hides the sheet, smooth-scrolls the element to the viewport center, **flashes** a 3 px link-colored outline (offset 4 px) 3 times at 220 ms intervals (restoring the original outline), then after **2 s** reshows the sheet with the confirm bar (`Edit this ...?`). **Edit** closes the sheet and calls `onConfirm(el)`; **Cancel** returns to the list; backdrop / close just close and clear the selection.

| Navigator | Button | Selector | Row label / sub | Edit action |
| --- | --- | --- | --- | --- |
| Text boxes | `tbTextBoxBtn` | `#editorArea .page-content .tbx` | first 40 chars of text, else `Text box n` / `Text box n` | `SCTextBox.select(el)` then `SCTextBox.edit()` |
| Banners | `tbBannerBtn` | `.sc-banner` | `.sc-banner-title` (40) else `Banner n` / `.sc-banner-desc` (50) | `_bannerPopupTarget = el; openEditBanner()` |
| Form fields | `tbFormsBtn` | `.fw-field` | `.fw-label` (40) else `Field n` / field `type` parsed from URI-encoded JSON in `data-fw` | `editFormField(el)` |
| Formulas | `tbLatexBtn` | `.latex-inline, .latex-block` | `data-latex-src` (48) else `Formula n` / `Block formula` or `Inline formula` | `openLatexModal(el)` |

Empty messages: `No text boxes in this document.`, `No banners in this document.`, `No form fields in this document.`, `No formulas in this document.`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
