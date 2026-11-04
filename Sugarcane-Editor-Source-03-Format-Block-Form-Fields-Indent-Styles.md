# Source 03: Format Block, Insert Menu, Form Fields, Indent, Text Styles (lines 12000-13500)

## Format block (heading/paragraph dropdown)

| Function | Does |
| --- | --- |
| `toggleFormatBlockDropdown()` / `closeFormatBlockDropdown()` | Opens `#formatBlockDropdown` (fixed, z-index 9100); outside click closes |
| `applyFormatBlock(tag, label)` | Restores saved selection (`_fbSavedRange`, toolbar click blurs editor), runs `execCommand('formatBlock', false, tag)`, sets `#formatBlockLabel`, after 30 ms syncs `#fontSize` to the block's rendered size via `_pxToPt`, then `scheduleAutoSave()` |
| `removeBlockStyle()` | Resets label to `Paragraph`, converts headings/blocks back to `<p>`, resyncs size |
| `_scClearFormatStrip(node)` | Strips inline formatting from one node |
| `clearFormatting()` | Clear formatting. Uses `removeFormat` + `unlink`. Skips protected elements (see below) |

Protected from Clear Formatting (`_SC_CLEAR_FMT_PROTECTED`): `img`, `table`, `.sc-banner`, `.fw-field`, `.katex`, `.katex-display`, `svg`, `canvas`, `.sc-chart` and similar. Inline tags stripped (`_SC_CLEAR_FMT_INLINE_TAGS`): `B STRONG I EM U S STRIKE FONT MARK SUP SUB` and more.

### Selection sync (`selectionchange`)

Keeps `#formatBlockLabel` and `#fontSize` in sync with the caret. Ignored when: focus is in `#fontSize`; `_fsApplying` is true (font-size apply just fired its own async selectionchange); selection is outside `.page-content[contenteditable="true"]`. Moving off the span being resized clears `_fsActiveSpan`. Label map: `H1..H6` to `Heading 1..6`, `P` and others to `Paragraph`. Size shown = computed px of nearest `[style*="font-size"]` ancestor, converted to pt.

## Insert dropdown and Forms submenu

| Function | Does |
| --- | --- |
| `toggleInsertDropdown()` / `closeInsertDropdown()` | `#insertDropdown`. Screens `<=768px` wide use a bottom sheet with backdrop (`hideMobileSheetBackdrop`); larger screens slide down from the Insert button |
| `openFormsMenu()` / `closeFormsMenu()` | Forms submenu listing `FIELD_TYPES` |

`FIELD_TYPES` (id, label, `block` = inserts as block rather than inline chip):

| id | Label | Block |
| --- | --- | --- |
| `text` | Text Field | no |
| `multiline` | Multiline Text | yes |
| `checkbox` | Checkbox | no |
| `radio` | Radio Button | no |
| `dropdown` | Dropdown List | no |
| `combobox` | Combo Box | no |
| `listbox` | List Box | yes |
| `multiselect` | Multi-Select List | yes |
| `date` | Date Field | no |
| `time` | Time Field | no |
| `number` | Number Field | no |
| `currency` | Currency Field | no |
| `percentage` | Percentage Field | no |
| `password` | Password Field | no |
| `richtext` | Rich-Text Field | yes |
| `actionButton` | Action Button | no |

Additional types handled by `_fwWireAdvanced` (inserted from other menu entries): `signature`, `digitalSignature`, `fileAttachment`, `image`, `barcode`.

`SINGLE_USE_TYPES = ['actionButton','checkbox','radio','dropdown','combobox','listbox','multiselect']` get the "Single use" option.

## Field Properties modal (`fp*`)

State: `fpEditTarget` (element being edited, `null` = new), `_lastFwUid` (last built chip id, for post-insert wiring).

| Function | Does |
| --- | --- |
| `openFieldPropsModal(type, editEl)` | Opens modal for new or existing field |
| `fpApplyVisibility(type)` | Shows only controls relevant to the type |
| `fpOnActionChange()` | Action select changes visible value inputs |
| `fpPopulateActionPages(selected)` | Fills page list for the `page` action |
| `fpBuildAutoPattern(checkedFn, valFn)` | Builds a regex from the allow-numbers/upper/lower/special checkboxes |
| `fpGatherConfig(type)` | Reads the form into `cfg` (table below) |
| `fpPreviewText(cfg)` | Preview text |
| `fpUpdateStyleControlState()`, `fpPick(selectId, value)`, `fpSyncControls()` | Control sync |
| `fpRefreshPreview()` | rAF-debounced live preview |
| `fpSave()` | Builds markup with `buildFieldMarkup(cfg)`, inserts or replaces |
| `editFormField(el)` | Reopens modal for existing field |

`cfg` keys: `type`, `label`, `name`, `placeholder`, `defaultValue`, `options` (one per line), `min`, `max`, `maxLen`, `minLen`, `allowNumbers`, `allowUpper`, `allowLower`, `allowSpecial`, `pattern` (auto pattern wins over manual), `format`, `action`, `actionValue`, `actionPage` (int, default 1), `tooltip`, `style`, `textColor`, `labelColor`, `labelBold`, `labelSize`, `answerSize` (last two only for text/multiline/actionButton), `noLabel` (text/multiline only), `borderColor`, `boxBg`, `bold`, `width`, `height`, `lines` (min 1, default 4), `tabIndex`, `required`, `readonly`, `autoFormat`, `singleUse` (only for `SINGLE_USE_TYPES`).

## Field runtime (`_fw*`)

Config is stored on the element as `data-fw` = `encodeURIComponent(JSON.stringify(cfg))`.

| Function | Does |
| --- | --- |
| `_fwEncodeCfg(el, cfg)` / `_fwGetCfg(el)` | Write/read `data-fw` (`{}` on parse failure) |
| `_fwFieldValue(field)` | Value from `.fw-live-ctrl`. Choice fields: checked values joined `, `. Checkbox: `'1'`/`'0'`. File: `data-fw-file-name`. Multi-select: comma list. No control: `cfg.defaultValue` |
| `_fwAllValues()` | `{name: value}` for every `.fw-field`; also keyed by `label` if not already set |
| `_fwMakeInput(cfg, type)` | Builds `<input>` |
| `_fwChoiceValues(cfg)`, `_fwSelectMarkup(cfg)`, `_fwWireSelect(field,cfg)` | Dropdown/combobox/listbox/multiselect |
| `_fwChoiceMarkup(cfg)`, `_fwWireChoices(field,cfg)` | Checkbox/radio groups |
| `_fwInteractiveMarkup(cfg)` | Live control markup per type |
| `_fwCanvasRestore(field,cfg,canvas)` | Redraws saved signature |
| `_fwWireSignature(field,cfg)` | Pointer/touch drawing on `.fw-sign-canvas`; saves `cfg.signatureData` as PNG data URL on release |
| `_fwWireDigitalSignature(field,cfg)` | Button `.fw-dsig-btn`. Needs `crypto.subtle`. Generates an ephemeral RSA-PSS 2048-bit key (SHA-256, salt 32), signs JSON `{name,label,time,document...}`, verifies it, stores `cfg.digitalSignature = {timestamp, valid}`. Badge `.fw-dsig-badge` shows `Signed ✓` / `Signature invalid` / `Signing unavailable`; button becomes `Re-sign`. The key is not kept, so this is a local timestamp attestation, not an identity-backed signature |
| `_fwBarcodeRender(field,cfg,value)` | `cfg.barcodeType === 'qr'`: 92x92 QR (EC `M`) via `qrcode()`; otherwise a simple SVG bar pattern derived from character codes (7 bits per char, max width 257) |
| `_fwWireInputValidation(field,cfg)` | Enforces char classes, min/max length, numeric types (`number`, `currency`, `percentage`) and, for `multiline`/`richtext`, a hard cap of `lines` lines |
| `_fwWireAdvanced(field,cfg)` | Runs validation, then per type: signature, digital signature, `fileAttachment` (files up to 5 MB stored as data URL in `cfg.fileData`, with a download link), `image` (preview in `.fw-image-holder`), `barcode` |
| `buildFieldMarkup(cfg)` | Complete field HTML |
| `_fwExecuteAction(field)` | Runs on Action Button click (types `actionbutton`, `button`, `submitbutton`, `resetbutton`, `printbutton`) |
| `_fwApplyExactSize(field)`, `_fwApplyAllSizes()`, `_fwStartSizeWatcher()` | Keep answer areas at saved width/height after reflow |
| `wireFormField(field)` | One-time bind (`_fwBound`) |
| `pickField(field)` / `depickField()` | Select / deselect (`S.selField`) |
| `startFieldDrag(e, field)` | Drag-reposition (`.fw-live-ctrl`, canvas, `.fw-mini-btn`, `.fw-dsig-btn` do not start a drag) |
| `showFieldPopup(field,x,y)` / `hideFieldPopup()` | Popup at cursor |
| `toggleFieldLock()` | Adds/removes from `S.lockedFields` |
| `formFieldPopupDelete()` / `formFieldPopupEdit()` | Delete / edit |

Action button `cfg.action` values:

| Action | Behavior |
| --- | --- |
| `page` | Scrolls to page `actionPage` (toast `Page N does not exist` if missing) |
| `url` | `window.open(actionValue, '_blank', 'noopener')` |
| `js` | Runs `Function(actionValue)()`. Errors toast `Button JavaScript error`. **Arbitrary code from the document; only open documents you trust** |
| `reset` | Resets every field in the editor to its `defaultValue` |
| `print` | `window.print()` |

Single-use: first click sets `cfg.usedOnce`, adds `fw-used-locked`, disables `.fw-action-control`.

Wiring details: mousedown starts drag unless field is locked; touch-hold 500 ms or right-click opens the field popup; click on `.fw-action-control` runs the action; any other click selects the field.

## Indent popup

| Function | Does |
| --- | --- |
| `openIndentPopup(e)` | Shows `#indentPopup`, saves range in `_indentSavedRange`, outside click closes |
| `applyIndentStyle(style)` | Clears `textIndent`, `paddingLeft`, `marginLeft` and any previous `_indentMarker`, then applies |

Styles: `firstline` (text-indent `2em`), `hanging` (text-indent `-2em`, padding-left `2em`), `triangle-out`, `circle-out`, `triangle-in` (padding-left `2em` plus a marker element stored in `block._indentMarker`).

## Font chooser tabs

`switchFcTab(tab)`: `fonts`, `styles`, `online`, `fancy`. Upload row shows only on `fonts`. Lists load lazily on first open of each tab.

| Function | Source |
| --- | --- |
| `loadFcStyles()` | `https://mahi902.github.io/Oryn/textstyles.json`; also loads each style's Google Font (`wght@400;700`) |
| `renderFcStyles()` | One `.fc-style-item` per style |
| `applyFcStyle(style)` | Applies `fontFamily` (`'<font>', sans-serif`), `fontSize` (px), bold (700), italic, color from the style object |
| `loadFcOnlineFonts()` | `https://mahi902.github.io/Oryn/textfonts.txt` |
| `loadFcFancyFonts()` | Fancy font list |

Back: [[Sugarcane Editor|Sugarcane-Editor]]
