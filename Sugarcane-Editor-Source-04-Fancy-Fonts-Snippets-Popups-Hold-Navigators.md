# Source 04: Fancy Fonts, Online Fonts, Snippets, Popups, Hold Navigators (lines 13500-15000)

## Fancy (Unicode) fonts

"Fancy fonts" swap characters for Unicode look-alikes (bold script, fraktur, etc.), not CSS fonts.

- Source list: `https://mahi902.github.io/Oryn/ffonts.json` (array of `{name, base, fancy}`). `base` and `fancy` are comma-separated parallel character lists.
- Custom lists persist in `localStorage` key `sc_custom_fancy_fonts`. Built-in names win over duplicates.
- If the fetch fails: custom fonts only; if none, an error row shows.

| Function | Does |
| --- | --- |
| `loadFcFancyFonts()` | Fetch base list, merge custom (dedupe by `name`), `renderFcFancyFonts()` |
| `_fcBuildFancyMap(fontDef)` | Builds `Map(base -> fancy)`, cached on `fontDef._map` |
| `fcFancyTransform(text, map)` | Per character: exact, then lowercase match, else unchanged |
| `renderFcFancyFonts()` / `filterFcFancyFonts(q)` | List and search |
| `_fcGetBaseForNode(tn)` | Recovers original plain characters of a text node (reverse map) so re-applying another fancy font never stacks |
| `fcApplyFancyFont(fontDef)` | Scope `selection` (non-collapsed `FC.savedRange`): walks every intersecting text node and rewrites it. Scope `document`: all pages |
| `_fcNormalizeFancyList(raw)` | Validates imported JSON |
| `_fcLoadPersistedCustomFonts()` / `_fcAddCustomFonts(newFonts, label)` | Read/merge/save `sc_custom_fancy_fonts` |
| `loadFcFancyCustomUrl()` | Fetch JSON from a URL |
| `handleFcFancyJsonUpload(input)` | Import JSON file |
| `bindFcSwipeReveal(wrapId, frontId, revealSel, handleSel)` | Swipe-left row reveal of a hidden action area (max reveal = `min(scrollWidth+14, 170)` px). Retries binding every 300 ms until the elements exist. `_fcCloseSwipeReveal()` closes it |

## Online (Google) fonts

| Function | Does |
| --- | --- |
| `loadPinnedOnlineFonts()` | Re-injects pinned fonts at startup |
| `extractFontNameFromUrl(url)` | Family name from a Google Fonts URL |
| `injectOnlineFontLink(url, fontName)` | Adds `<link rel=stylesheet id=safeId>` to `<head>` (stable id from name, no duplicates) |
| `renderFcOnlineFonts()` | Online tab list |
| `toggleOnlineFontPin(url, idx)` | Pin/unpin; writes `sc_pinned_fonts` |
| `getImportedFontLinks()` | URLs of fonts the doc uses; saved in the `.scd` so they restore on open |
| `_scKnownFontNames()` | System + loaded font names |
| `_scPrimaryFontName(fontFamilyValue)` | First family of a CSS stack, unquoted |
| `_scCollectDocumentFontNames()` | Every font-family used in the doc |
| `_scAutoLoadFont(name)` | Tries `https://fonts.googleapis.com/css2?family=<Name>:wght@400;500;...`; confirms with `document.fonts.load('16px "<name>"')` and `document.fonts.check`; an unknown name returns a near-empty stylesheet so the check decides success. On success: `addFcFontOption(name)`, writes `sc_loaded_online_fonts` |
| `verifyAndAutoLoadDocumentFonts()` | Safety net after open: tries to load every missing document font; if any recovered, `scheduleAutoSave()` |

localStorage keys: `sc_pinned_fonts`, `sc_loaded_online_fonts`, `sc_custom_fancy_fonts`.

## Selection popup (`#textPopup`)

| Function | Does |
| --- | --- |
| `showTextPopup(x, y)` | Core show plus `aedCheckTextPopup()`. Positions 10 px under the selection rect (fallback `y+18`), fills `#tpSizeInp` from computed size, then runs context checks that show/hide extra buttons: `checkTextPopupForLink`, `checkTextPopupSingleWord`, `ceCheckTextPopup`, `sumCheckTextPopup`, `syncSnippetButtonState` (exact buttons are defined by those functions, see later source pages) |
| `hideTextPopup()` | Removes `open`, `bottom-sheet`, `peek-mode` |
| `continueSelectionMode()` | Mobile only (needs `bottom-sheet`): shrinks the sheet to a pull-tab (`peek-mode`), hides backdrop, so you can make a new selection underneath |
| `resumeFromPeek()` | Tap tab: re-show for current selection, else restore backdrop |
| `textPopupAction(action)` | `cut`, `copy`, `paste` (via `navigator.clipboard.readText()` then `insertText`), `selectAll`, `delete` |
| `textPopupFormat(cmd)` | Calls `applyFormatCmd` |
| `textPopupStepSize(d)` | +/- size, clamped 8..144 (default 12) |
| `textPopupApplySize(size)` | Saves range in `_fsSavedRange`, runs `_doApplyFontSize` |
| `positionPopup(pop, x, y)` | `<=768px`: becomes bottom sheet with backdrop. Else fixed at x,y, then clamped 10 px inside viewport (flips above if overflowing bottom) |
| `showMobileSheetBackdrop()` / `hideMobileSheetBackdrop()` / `hideAllMobileSheets()` | Backdrop for sheets |
| `rgbToHex(rgb)` | Color helper |

## Multi-snippet selection

`SNIP = { items: [{num, wrapper, text}], max: 10 }`. "Select another snippet" wraps the current selection in `span.sc-snippet-mark` (`data-snippet-num`), because the Selection API only holds one live range. Limit toast: `You can select up to 10 snippets at once`.

| Function | Does |
| --- | --- |
| `syncSnippetButtonState()` | `#tpSnippetBtn` disabled at max |
| `addSnippetFromSelection()` | Wrap, push, collapse range after the wrapper; on mobile sheets with room left, enters peek mode |
| `_scFlashSnippet(wrapper)` | Highlight pulse |
| `renderSnippetPanel()` | `#snippetPanel`, `#snippetPanelList`, `#snippetPanelCount`, `#snippetPanelHint`, `#snippetToolbar`, `#snippetToolbarChips` |
| `removeSnippetItem(idx)` | Cross one out |
| `_scUnwrapSnippet(wrapper)` | Removes mark, keeps text |
| `snippetPanelDone()` | Close and unwrap |
| `snippetPanelCopyAll()` | Clipboard: texts joined with `\n\n` |
| `_scSnippetWrapperOf(node)`, `_scActiveSnippetWrapper()` | Lookup |
| `_scSyncToOtherSnippets(sourceWrapper, applyFn)` | Replays an action on every other snippet |
| `applyFormatCmd(cmd, value)` | `execCommand` on the active snippet, then mirrored to all others |
| `syncSnippetStyle(range, cssProp, cssVal)` | Mirrors font family/size style via `_applyStyleToRange` |
| `syncSnippetClearFormat(sourceWrapper)` | Mirrors Clear Formatting |

Net effect: select up to 10 separate pieces of text, then bold, resize, change font or clear format on all of them at once.

## Horizontal rule popup (`#hrPopup`)

| Function | Does |
| --- | --- |
| `showHrPopup(hr, x, y)` | Reads `borderTopColor`/`borderColor` (default `#cccccc`), opacity (`style.opacity`, to 0-100), syncs `#hrColorInp`, `#hrColorInpCollapsed`, `#hrOpacitySlider`, `#hrOpacityLbl` |
| `hideHrPopup()` | Skipped while `_hrPopupSuppressHide` |
| `setHrColorType(type, silent)` | `solid` or gradient (`data-hr-color-type`) |
| `hrPopupApplyColor()`, `hrPopupSetColor(color)`, `hrPopupApplyOpacity()` | Apply |
| `setHrLineStyle(style)` | `solid`, `dotted`, `dashed` (buttons `hrStyleSolid/Dotted/Dashed`). Non-solid clears `border-image` and forces solid color type, since gradients cannot render on dotted/dashed borders |
| `hrPopupAction(action)` | `delete`, `cursorAbove`, `cursorBelow`, `moveAbove`, `moveBelow` |
| `wireHr(hr)` | Once per `<hr>` (`_hrBound`): pointer cursor, right-click opens popup, 500 ms touch hold opens popup. Called on every page input |

## Image popup (`#imgPopup`)

| Function | Does |
| --- | --- |
| `showImgPopup(img, x, y)` | Lock button label reflects `S.lockedImgs` |
| `hideImgPopup()` | Close |
| `toggleImgLock()` | Toggles `img-locked` class and `S.lockedImgs`; toasts `Image locked` / `Image unlocked` |
| `imgPopupDelete()` | Remove image |

## Touch hold detection and hold-navigators

- `initHoldDetection()` (once per page, `_holdBound`): touch-hold **500 ms** opens the matching popup: on `<hr>` the HR popup; on `<img>`, `<svg>` or `svg[data-shape-type]` the image popup; elsewhere the text popup if a selection exists (skipped in peek mode). `touchend`/`touchmove` cancel. On desktop, `mouseup` after 10 ms shows the text popup when a non-empty selection exists, otherwise hides it. Also wires all `<hr>`.
- `bindInsertHoldNav(btnId, openFn)`: hold an Insert button: after `DELAY = 500` ms a `.hold-fill` bar animates over `FILL = 1500` ms; completing it calls `openFn` (the navigator). Releasing early cancels. Retries binding every 300 ms until the button exists. Tip text: "Hold Insert Table to browse existing tables".
- HR toolbar button `#tbHrBtn` has its own hold handler: mouse hold **600 ms** (or touch) opens the HR navigator; a hold suppresses the following click. State: `_hrNavHoldTimer`, `_hrNavSelectedHr`, `_hrNavFlashTimer`.

| Navigator | Functions | Lists |
| --- | --- | --- |
| HR | `openHrNavigator()`, `previewHrNavigate(hr,num)`, `closeHrNavigator()`, `confirmHrSelect()`, `cancelHrConfirm()` | Every `hr` in pages, with its color swatch. Previewing scrolls to it and flashes; Confirm selects it and opens its popup |
| Image | `openImgNavigator()`, `previewImgNavigate(img,num)` | Every `<img>` except shape images (`data-shape*`) |

IDs: `#hrNavList`, `#hrNavConfirm`, `#imgNavList`, `#imgNavConfirm`.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
