# Sugarcane Editor: Writing and AI Tools

Source: `sceditor.html` lines ~5616-5972 (sidebar), modals 8019-8450.
Summarize, Ask Document, and the prediction models run on-device. Translation uses a daily budget.

## Word Count

- Header: words, pages.
- Stats: Characters, Chars w/ spaces, Sentences, Paragraphs, Read time (~min).
- Top words, Top letters.
- **Extended analysis**
  - Echo finder: repeated words within 15 / 40 / 100 words. Reports Echoed words, Total repeats, Repeated openers, openers used 3+ times. **Clear highlights** button.
  - Sentence rhythm: clickable bar chart. Reports Average length, Longest, Long (30+ words).

## Assistive Writing

| Tool | What it does |
| --- | --- |
| Auto Assist | Auto-fix grammar + spelling after each sentence |
| Spell Check | Underlines misspelled words |
| Auto Correct | **Fix All** mistakes at once |
| Grammar Check | Highlights grammar and style issues |
| Repair Grammar | **Fix All** grammar issues |
| Dictation | Voice typing. Start, Settings, History |
| Transcription | Reads selection aloud, or from cursor onward. Also in toolbar and selection menu |
| Magic Typing | Handwriting to typed text. Start, Settings |
| Context Expansion | Fills gaps in selected text using your sources. Options modal |
| Summarize | Condense document, pages, or selection |
| Ask Document | Chat with your document |
| Word Prediction | Suggests words as you type |
| Sentence Prediction | Phrasal suggestions. Needs model download (~130 MB), removable |
| Translate Document | Translate pages to another language |
| Placeholder Blocks | `[key]` auto-replacement |
| Avoid Offensive Content | Highlights offensive words in red |
| Promotional Toasts | Occasional tips/support messages |
| Quality Report | Scores document out of 100 from 150 checks |

## Dictation settings (`dictationMdl`)

| Setting | Detail |
| --- | --- |
| Toolbar button | Show Dictate button on toolbar |
| Language | Spoken language |
| Voice commands | Say "period", "new line"... English only |
| Auto-capitalize | Capital at sentence start |
| Keep listening | Restart automatically after pauses |
| Microphone access | **Request Microphone Permission** |

`dictationHistMdl` stores history with Clear.

## Magic Typing settings (`magicMdl`)

| Setting | Detail |
| --- | --- |
| Smart Correction | Removes stray dots and accidental spaces inside words |
| Font matching | Matches font, size, style of nearby text |
| Dynamic items | Draw a line = divider, a grid = table |
| Toolbar button | Show icon beside Dictate |
| Language | Handwriting language |
| Recognition delay | Pause before reading ink |

Shortcut: `Ctrl+Alt+M`. Dictation: `Ctrl+Alt+D`.

## Context Expansion options (`ceOptionsMdl`)

Scans enabled sources, then fills gaps round by round.

| Option | Detail |
| --- | --- |
| Accuracy | Default 70%. Higher favors closest source match |
| Creativity | Default 30%. Higher picks more varied words |
| Words Before/After to Match | Context window |
| Use full selection as context | Toggle |
| Rounds | Up to 200 |
| Expand by | Growth per round |
| Require a change every round | Off = word left alone if no change needed |

## Summarize (`sumMdl`)

- Scope: Full document, Specific pages (All/None), Selected text.
- Length: Short (1-2 sentences), Paragraph, Bullet points.
- Output: Insert below, Replace selection, Copy.

## Ask Document (`askMdl`)

- Where to look: Smart (best-matching passages), All pages, Specific pages.
- Chat with Send, Clear chat. Answers come only from retrieved passages. Source chips and Copy on each reply.

## Translate Document (`translateMdl`)

- Pages: `1-3` or blank for all.
- Source: Auto-detect or a language. Target: a language.
- Languages: English, Bengali, Spanish, French, German, Arabic, Hindi, Chinese, Japanese, Portuguese, Russian, Turkish, Korean, Italian, Dutch, Swedish.
- Daily translation budget: 45,000 total, resets daily. Shows Available / Will use.

## Placeholder Blocks (`placeholderMdl`)

- Type `[key]` then Space or Enter and it is replaced.
- Multiple outputs = random pick each time.
- Example: key `name`, outputs `Mahi, Rafi`.
- Manage Placeholders, Autofill With Example Data.

## Quality Report (`qrReportMdl`, `qrSettingsMdl`)

- **Check Quality** runs the report, **Open Report** shows it.
- **Auto Report** re-checks whenever the sidebar is open and the document changes. Disables manual Check Quality while on.
