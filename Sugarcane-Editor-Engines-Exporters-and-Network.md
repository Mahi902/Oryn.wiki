# Sugarcane Editor: AI Engines, Exporters, Banner and Network Calls

Source: `sceditor.html` lines 11726-11790, 20066-24500, 27170-28300, 29190, 43251-43700, `vendor/ai/*`.

## On-device AI models (`vendor/ai/`)

Nothing loads and no network request is made until the user clicks the matching **Download** button. Models are cached in the browser Cache API. The runtime (transformers.js + ONNX Runtime) is self-hosted in `vendor/ai/`.

| Feature | Model | Notes |
| --- | --- | --- |
| Word / Sentence prediction | `onnx-community/SmolLM2-135M-ONNX` (base). Fallback `HuggingFaceTB/SmolLM-135M` | Helper `aimodel.js`, worker `sentworker.js`, dtype `q8`. Download ~130 MB. Cache name `transformers-cache` |
| Summarize + Ask Document | `HuggingFaceTB/SmolLM2-360M-Instruct`, int8 | ~365 MB. Helper `aisum3.js`, worker `sumworker3.js`, dtype `q8`. Streams tokens |
| Image Generate (Insert Image > Generate) | SDXS-512 (`Fcouprie/sdxs-512-texte-image`), one diffusion step, 3 ONNX models + CLIP BPE tokenizer | Helper `aiimage.js`, worker `imgworker2.js`. Cache `dwp-ai-imggen-v1`. Sessions are created one at a time and released to cap memory. Output is "fun, low-quality" |

Worker messages:
- `sentworker`: in `init | predict {id,text,regen?,temperature?,avoid?} | cancel | status`; out `progress | ready {backend} | result | error | status`.
- `sumworker3`: in `init {modelId, download?} | summarize {id,text,style} | ask {id,question,context,history} | cancel`; out `progress | ready | stage | token | result | error`.
- `imgworker2`: in `generate {id,prompt,seed?} | cancel`; out `stage | result {w,h,rgba,backend} | error`.

## Services that leave the device

| Feature | Service |
| --- | --- |
| Translate Document | MyMemory (`api.mymemory.translated.net`). Text over 490 chars is chunked. Daily limit constant `TR_DAILY_LIMIT = 45000` (MyMemory allows 50,000/day with an email on file) |
| Magic Typing recognition | Browser handwriting API when present, otherwise Google Input Tools (`inputtools.google.com`, `itc=<lang>-t-i0-handwrit`). Ink strokes are sent. Error toast if unreachable |
| Dictation | Browser Web Speech `SpeechRecognition` / `webkitSpeechRecognition` |
| Transcription (read aloud) | Browser `speechSynthesis` |
| Map tiles | OpenStreetMap-based providers |
| Google sign-in, Drive | `accounts.google.com`, `apis.google.com` |
| Online fonts | Loaded on demand (`sc_loaded_online_fonts`) |

## Magic Typing pipeline (~43251-43700)

Ink is collected, stray taps/dots away from writing are dropped before recognition, strokes are grouped into jobs and sent to the recognizer. Smart Correction, font matching and dynamic items (line = divider, grid = table) apply afterward.

## Exporters (~20066-24500)

| Export | Function | Method |
| --- | --- | --- |
| Options router | `doExportWithOpts(fmt)` (20066) | Reads Export Options, dispatches |
| PDF Scanned | `exportPDF` (23772) | Rasterizes pages |
| PDF Native | `exportPDFNative` (20567) | jsPDF from real text and vector shapes. Measures each fillable field first, then blanks its preview text. Page format and orientation follow the first page |
| PDF Structured | `exportPDFStructured` (20986) | Structured/tagged variant |
| SCD | `exportSCDWithOpts` (21384) | Embeds uploaded fonts when Global Fonts is on, compresses images in page HTML, syncs the periodic-save cache, triggers a save so Recents matches the exported file |
| uSCD | `exportUSCD` (21934) | Custom integer-only **context-mixing compressor** (orders 1-4 and 6, word model, match model, mixer, 2 APMs). Deterministic across browsers |
| JPG/PNG/WebP | `exportImgWithOpts` (22048), `exportJPG` (24474) | One image per page, optional ZIP |
| DOCX | `exportDOCX` (24420) | Builds through the `DX.build` writer with a quality percentage. Transparent-capable images (PNG) keep transparency; JPEG-safe ones are flattened on white |
| TXT / Markdown | in `doExportWithOpts` | Basic HTML-to-Markdown conversion |

## Overflow detection (11726)

- `startOverflowCheck()` runs every **900 ms**.
- A page overflows when `.page-content` `scrollHeight` exceeds `clientHeight` by more than 6 px (only checked for pages loaded under lazy pages).
- Overflow shows the "Content exceeds page" alert, fills the **Overlapping Pages** sidebar badge/list (`opSection`, `opBadge`, `opPageList`) with the overflow amount per page, and refreshes page stats.

## Banner (`bannerMdl`, 6664)

| Step | Detail |
| --- | --- |
| Craft | **Craft it yourself** (layout, image, text) or **Craft from a link** (pulls title, description, image; "Fill it in manually instead") |
| Next | **Insert as is** or **Edit** |
| Layout | Image Top / Left / Right / Bottom |
| Image | Upload (JPG, PNG, GIF, WebP, SVG) |
| Style | Extra border, Text background, Image <-> text transition Solid / Fade |
| Click behaviour | Separately for Image, Title, Description: Do nothing, Open Link, Copy on Click. Redirection Preview |
| Limits | Title 1500 chars, Description 1500 chars |
