# Source 13: Context Paste, Grammar Check, LaTeX Engine, Harper (lines 26280-27100)

## Context-menu paste (`performPaste`)

`performPaste(asPlainText=false)` reads `navigator.clipboard.readText()` (empty = silent return).

1. Target = `S.currentContextPage`'s `.page-content`, else the first page; focuses it.
2. Restores `S.savedPasteRange` (caret saved when the right-click menu opened).
3. Plain: `execCommand('insertText')`. Normal: newlines become `<br>`, then `execCommand('insertHTML')`.
4. Toasts: `Pasted as plain text` / `Pasted from clipboard`. On failure: `Clipboard access denied. Use Ctrl+V`.

Wiring: every `.wcm-item` / `.wcm-sub-item` whose label contains "paste" (without "plain") gets paste; with "plain" gets plain paste. Both call `closeWinMenu()` first and `stopPropagation()`.

## Grammar check (Harper)

| Piece | Behavior |
| --- | --- |
| `window.HarperEngine` (module script) | Imports `binaryInlined`, `WorkerLinter` from `./vendor/harper.js`. State `linter`, `isLoaded`, `isLoading`. `init()` is idempotent and creates `new WorkerLinter({binary: binaryInlined})`; load failure only logs `Harper load failed:` |
| `toggleGrammarCheck(on)` | Sets `AW.grammarCheck`. On: Fix All button shows spinner `Loading engine...`, awaits `init()`, re-enables as `Fix All`, runs a check. Off: `clearGrammarHighlights()` and disables the button |
| `runGrammarCheck()` | No-op unless `AW.grammarCheck` and engine loaded. `AW.autoAssist` = auto-fix right after highlighting. Per page: saves cursor (`saveCursorPosition`), unwraps old `.grammar-error` spans and `normalize()`s (prevents infinite re-wrapping), walks only text nodes (rejects `SCRIPT`/`STYLE` parents) so HTML structure is never rewritten, sorts lints by `span().start` |
| `showGrammarSuggestions(spanEl, x, y)` | Floating `#grammarSugBox` at the click point; suggestions come from `span.dataset.suggestions` (JSON) |
| `hideGrammarSugBox()` | Hides it |
| `runGrammarFixAll()` | Needs loaded engine. None found: toast `No grammar issues found`. Otherwise replaces each `.grammar-error` span with its first suggestion as a text node; suggestion `(Remove)` deletes the text |
| Poll | `setInterval(..., 5000)` re-runs `runGrammarCheck()` while `AW.grammarCheck` is on |

## LaTeX engine (KaTeX)

Shortcut: **Ctrl/Cmd+Shift+L** opens the modal (`preventDefault`). **Ctrl/Cmd+Enter** inside the input inserts. Backdrop click closes.

State: `_latexMode` (`inline`|`block`), `_latexEditEl` (formula being edited), `_latexSavedRange`, `_latexCurrentPalCat` (`Greek`), `_latexColor` (null = inherit).

| Piece | Behavior |
| --- | --- |
| `LATEX_SYMBOLS` | Categorized palette `{category: [[command, glyph], ...]}`: includes `Greek`, font commands (`\mathcal`, `\mathbf`, `\mathit`, `\mathrm`, `\text`, `\boldsymbol`) and `Misc` (`\ldots`, `\cdots`, `\vdots`, `\ddots`, `\prime`, `\dagger`, `\therefore`, `\because`, `\angle`, `\triangle`, `\langle`, `\rangle`, `\ell`, `\wp`, `\Re`, `\Im`, `\LaTeX`, `\TeX` ...) |
| `LATEX_COLOR_PRESETS` | `null` (inherit), `#000000`, `#1976d2`, `#d32f2f`, `#388e3c`, `#f57c00`, `#7b1fa2`, `#0097a7`, `#c2185b` |
| `LATEX_TEMPLATES` | Fraction, Quadratic, Integral, Sum, Limit, Matrix (`pmatrix`), Euler |
| `latexSaveRange()` / `latexRestoreRange()` | Caret save/restore around the modal |
| `openLatexModal(editEl)` | New formula: saves caret, resets input, mode `inline`, color null. Edit: loads `data-latex-src`, mode from `.latex-block`, color from `data-latex-color`. Palette, color presets and templates are built once. Clears the symbol search, shows the current palette category, hides `SCFlow` preview, focuses the input after 50 ms |
| `closeLatexModal()` | Closes `latexMdl` |
| `setLatexMode(mode)` / `setLatexColor(color, customInputVal)` | Mode and color controls |
| `_buildLatexPalette`, `_renderLatexSyms`, `_showLatexPalCat(cat)`, `latexSymSearch(q)`, `_insertLatexSymbol(cmd)` | Category tabs, search across all categories, insert command text into the input |
| `latexClearInput()` | Clears input |
| `renderLatexPreview()` | Label `Block · centred on its own line` or `Inline · sits within a line of text`. Empty input: placeholder `Your formula will appear here`. No `window.katex`: shows raw source and `KaTeX not yet loaded — preview unavailable.` Else `katex.render(src, el, {throwOnError:true, displayMode: isBlock, macros:{"\\RR":"\\mathbb{R}"}})`. Parse error: `Invalid formula` plus message with `KaTeX parse error: ` stripped and cut to 140 chars |
| `insertLatexFormula()` | Empty: just closes. No KaTeX: toast `KaTeX not loaded yet — please wait a moment`. Builds `div.latex-block` or `span.latex-inline` with `data-latex-src`, `data-latex-color`, inline `color`, `contenteditable=false`, title `Click to edit formula`, click handler reopening the modal in edit mode. Rendered with `throwOnError:false` (falls back to raw source). Edit mode replaces the old node; otherwise restores the caret and inserts there |
| `latexRenderAll()` | Auto-render of raw `\( \)` / `$$` in pasted content; re-run after the auto-render library finishes loading |

The `\RR` macro (= `\mathbb{R}`) is available in preview and in inserted formulas.

Continues at line 27076 with header/footer formatting helpers (`hfGetEditable`, `hfFocusRestore`, `hfFormat`) in the next source page.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
