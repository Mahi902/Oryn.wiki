# Source 34: Oryn Companion Message API and Format Icon System (lines 38502-38675)

Follows [[Source 33|Sugarcane-Editor-Source-33-DocIDs-Manage-Hash-Import-JSON-API]]. Two scripts: `<script id="sc-companion-api">` (38502-38633) and an icon script (38634-38675).

## Companion message API (inbound)

Used by the **Oryn Companion** browser add-on. The whole block exits immediately unless the page is **framed** (`window.parent !== window`).

Contract: parent -> app `{source:"oryn-companion", id, command, ...args}`; reply app -> sender `{source:"sugarcane-editor", id, command, ok, ...}`.

### Security rules

| Rule | Detail |
| --- | --- |
| Framed only | No handling in a top-level window |
| Sender | `ev.source` must be `window.parent` (never `window.opener`) |
| Origin | Must start with `moz-extension://` |
| Origin pinning | After the first accepted message, only that **same origin** is accepted (`pinnedOrigin`) |
| Message shape | Object, `source === 'oryn-companion'`, string `id` (max 64 chars), string `command`; unknown commands reply `ok:false, error:'unknown_command'` |
| Replies | Posted to the exact sender origin; errors truncated to 200 chars |
| HTML | Always allowlist-sanitised before use |

### Sanitiser (builds a new tree, never assigns input to `innerHTML`)

`clean(html)` parses with `DOMParser` and rebuilds via `build()`:

- **Kept tags**: `p br div span h1-h6 ul ol li a strong b em i u s sub sup blockquote pre code table thead tbody tfoot tr th td img hr figure figcaption`.
- **Dropped with contents**: `script style iframe frame frameset object embed applet link meta base form input textarea select button option noscript template svg math audio video canvas head title`.
- Any other tag is **unwrapped** (children kept).
- **Attributes**: `a` -> `href`, `title`; `img` -> `src`, `alt`, `title`; `td`/`th` -> `colspan`, `rowspan`. Everything else (styles, classes, event handlers) is dropped.
- **URL rules**: links must be `https:` or `mailto:`; images must be `https://` or `data:image/(png|jpeg|gif|webp);base64,...`. An `img` whose `src` is rejected is dropped. Links get `rel="noopener noreferrer"`.
- Cap of **20000** elements.

### Commands

| Command | Args | Behavior |
| --- | --- | --- |
| `ping` | none | `{app:'sugarcane-editor', build: APP_BUILD, docId}` (docId of the open document or `null`) |
| `newdoc` | `title`, `html` | Sanitise; empty -> `empty`. Builds a one-page document (title max 120, default `Clip`, margins 2 cm, `allowMarginOverride:true`), saves via `impSave`, opens it in the editor, returns `{docId}` |
| `insert` | `html` | Errors `no_open_document`, `document_is_read_only` (viewing mode), `empty`, `no_page`. Inserts at the cursor if it is inside a page (`insertAtCursor`), else appends to the **last page**; fires `input`. Returns `{where}` |
| `open` | `docId`, `mode` | `not_found`, `in_recycle_bin`; opens in `viewing` if requested, else editing |
| `getdownload` | `docId`, `format` | See below |

### Download capture (`getdownload`)

`docId` must match the 8-char id pattern and `format` be one of `scd`, `txt`, `md`, `docx`, `png`, `webp`, `pdfscanned`, `pdfstructured`, `pdfnative` (maps to the `#manage` export commands), else `bad_args`; missing or binned docs give `not_found`.

While a capture is active, clicks on `<a download href="blob:...">` are **intercepted** (patches `HTMLAnchorElement.prototype.click` and `EventTarget.prototype.dispatchEvent`): the blob is fetched, base64-encoded in 32 KB chunks, and returned `{name, mime, base64}` **instead of saving a file**. It runs the normal export through `mngRun`; times out after **85 s** with `no_download_captured`.

## Format icon system (38634-38675)

Every document format gets the same "page with a colored badge" icon that PDF used. Use any of these ligature names in a `.material-symbols-outlined` span: **`fmt_pdf`** (or `picture_as_pdf`), `fmt_scd`, `fmt_docx`, `fmt_txt`, `fmt_jpg`, `fmt_png`, `fmt_webp`, `fmt_md`, `fmt_uscd`.

Each has a label and an HSL badge color (red for PDF, green for SCD, orange for JPG, teal for PNG, and so on, expressed with the app's hue variables so the **theme/rainbow settings recolor them**). `svg(k)` draws a 24x24 inline SVG: white page with folded corner, a colored rounded badge, and the format label in 800-weight Arial (font size 6.6 for labels under 3 chars, 5.8 for 3, 4.5 for 4+).

`fix(el)` replaces a span's content when its text is a known token, sets `data-pdf-ico`, `data-fmt-ico`, classes `pdf-ico fmt-ico`. `scan(node)` handles text nodes, elements and descendants. `start()` scans the body and installs a `MutationObserver` (childList, subtree, characterData) so dynamically added icons are converted too; runs on `DOMContentLoaded` if the document is still loading.

Back: [[Sugarcane Editor|Sugarcane-Editor]]
