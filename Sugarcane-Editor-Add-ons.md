# Sugarcane Editor: Add-ons (.sca)

Source: `scaguide.md`, `sca/*/*.sca`, `sceditor.html` ~35785.

## Format

A `.sca` file is plain text. Each record starts with a `name:` line; fields belong to it until the next `name:`.

| Field | Required | Purpose |
| --- | --- | --- |
| `name` | Yes | Display name. Also identifies the add-on for update checks |
| `icon` | No | Icon URL |
| `version` | Yes | Shown in the library. Semver recommended |
| `creator` | No | Author |
| `description` | No | Markdown |
| `p/html` | No | HTML asset, inserted into the editor document on load |
| `p/css` | No | Stylesheet, loaded automatically |
| `p/js` | No | Script, loaded after the HTML and CSS of that add-on |

- Multiple add-ons per file: start another `name:` line. Blank lines allowed. Never put `name:` inside a description.
- Use absolute HTTPS URLs. Relative URLs are not recommended.
- Add-on JS runs inside the editor page. Only install add-ons you trust.

## Installing and updating

- Enable: **Oryn > Settings > Add-ons > Apply Add-ons**, then **Library** to toggle each add-on.
- Turning off Apply Add-ons stops all add-ons from loading.
- Library changes reload the editor so scripts, styles and markup revert cleanly.
- Source: upload a `.sca`, or load a link ending in `.sca` or `.txt`.
- Updates: only linked (hosted) add-ons are re-fetched and compared by `version`. Uploaded files have no update source.

## Add-ons in collab

Host setting `allowAddons` is **off by default**. An unverified add-on is arbitrary JS in the same page as the shared document, so the host must opt in before guests carrying add-ons can join.

## Bundled add-ons (`sca/`)

| Add-on | Version | What it does |
| --- | --- | --- |
| Auto Zoom | 1.0.3 | Fits the document to screen on size/shape/orientation change. Optional Auto Focus (zoom to where you write) and Auto Cursor Align |
| Connect with Bytez | 1.2.0 | Bytez AI model wired in. Config sidebar section (API key, model, scoped page/element permissions, auto-execute, Explore Mode, gated UI-click) and dockable chat. AI controls the editor through an 80+ command slash protocol |
| Connect with Pollinations | 1.5.0 | Same design using gen.pollinations.ai (OpenAI-compatible). API key optional on the free tier |
| GitHub Token | 1.0.2 | One token for every GitHub API request in the editor, including other add-ons. Live requests-remaining, reset countdown, per-source counts, recent-request log. Matches by host |
| Soundbox | 1.0.3 | Music while writing: now-playing disc, audio visualizer, transport, playlist search, side panel (left/right, 20-50% width, themes), optional ambient lighting |
| Timelapse | 1.0.1 | Records periodic snapshots of the editor or current page, exports speed-adjustable video (0.5x to 16x). ● REC badge |
| Touch Cursor | 1.0.3 | Virtual desktop-style cursor on touch devices via on-screen pad: click, right-click, hold, hover, tap/hold gestures, custom look |
| Typetone | 1.0.1 | Typewriter sounds for 22 editor events, each toggleable, multiple keyboard styles, per-keystroke variation |
| Vurminal | 1.5.0 | Connects to a Vurminal terminal receiver over PeerJS. Receiver sends slash commands, the add-on runs them in the editor and returns results. Scope/element permissions and Explore Mode live in the receiver |

Each folder holds the `.sca` plus `.js`, `.css`, optional `.html`, `icon.svg`.
