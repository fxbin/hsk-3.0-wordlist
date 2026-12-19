# HSK 3.0 (2025) Complete Wordlist, Characters & HSK 2.0 Diff Dataset

Clean, machine-readable **CSV & JSON** datasets for the complete **HSK 3.0 (2025) syllabus**:
- **10,896 unique words** across Levels 1–9 (with tone-marked pinyin, HSK 2.0 origin level, transition status, and English definitions)
- **3,088 characters** across Levels 1–9 (with recognition vs writing level, stroke counts, Kangxi radicals, pinyin, and meanings)
- **Complete HSK 2.0 → 3.0 diff** (`2,452` level shifts, `6,094` brand-new words, `191` removed words, and full cumulative coverage matrix)

> **Interactive Tools & Audio:** Browse all 10,896 words with Mandarin neural audio, animated stroke order, and printable Tianzige PDF worksheets (no signup required) on **[HanziDock](https://hanzidock.com)** — **[HSK 2.0 → 3.0 Diff Workbench](https://hanzidock.com/hsk/diff)**.

---

## Quick Download by HSK 3.0 Level

| Level | Words | Words CSV | Characters (Recognition / Writing) | Characters CSV | Interactive Study & Audio |
| --- | ---: | --- | --- | --- | --- |
| **HSK 1** | 300 | [`words/hsk3-level-1.csv`](words/hsk3-level-1.csv) | 248 / 246 | [`characters/hsk3-level-1.csv`](characters/hsk3-level-1.csv) | [HSK 1 Explorer →](https://hanzidock.com/hsk/vocabulary/level/1) |
| **HSK 2** | 197 | [`words/hsk3-level-2.csv`](words/hsk3-level-2.csv) | 123 / 125 | [`characters/hsk3-level-2.csv`](characters/hsk3-level-2.csv) | [HSK 2 Explorer →](https://hanzidock.com/hsk/vocabulary/level/2) |
| **HSK 3** | 491 | [`words/hsk3-level-3.csv`](words/hsk3-level-3.csv) | 284 / 284 | [`characters/hsk3-level-3.csv`](characters/hsk3-level-3.csv) | [HSK 3 Explorer →](https://hanzidock.com/hsk/vocabulary/level/3) |
| **HSK 4** | 990 | [`words/hsk3-level-4.csv`](words/hsk3-level-4.csv) | 441 / 441 | [`characters/hsk3-level-4.csv`](characters/hsk3-level-4.csv) | [HSK 4 Explorer →](https://hanzidock.com/hsk/vocabulary/level/4) |
| **HSK 5** | 1,579 | [`words/hsk3-level-5.csv`](words/hsk3-level-5.csv) | 431 / 431 | [`characters/hsk3-level-5.csv`](characters/hsk3-level-5.csv) | [HSK 5 Explorer →](https://hanzidock.com/hsk/vocabulary/level/5) |
| **HSK 6** | 1,777 | [`words/hsk3-level-6.csv`](words/hsk3-level-6.csv) | 413 / 413 | [`characters/hsk3-level-6.csv`](characters/hsk3-level-6.csv) | [HSK 6 Explorer →](https://hanzidock.com/hsk/vocabulary/level/6) |
| **HSK 7–9** | 5,562 | [`words/hsk3-level-7-9.csv`](words/hsk3-level-7-9.csv) | 1,148 / — | [`characters/hsk3-level-7-9.csv`](characters/hsk3-level-7-9.csv) | [HSK 7–9 Explorer →](https://hanzidock.com/hsk/vocabulary/level/7-9) |
| **All Levels** | **10,896** | [`hsk3-all-words.csv`](words/hsk3-all-words.csv) · [`JSON`](words/hsk3-all-words.json) | **3,088** | [`hsk3-all-characters.csv`](characters/hsk3-all-characters.csv) | [Full 10,896-Word Diff →](https://hanzidock.com/hsk/diff) |

---

## HSK 2.0 vs HSK 3.0 Coverage & Transition Summary

| Band | HSK 3.0 Cumulative | HSK 2.0 Cumulative | Old → New Same-Level Coverage | Remaining Gap | Brand-New Words | Shifted from Other HSK 2.0 Levels |
| --- | ---: | ---: | --- | ---: | ---: | ---: |
| **HSK 1** | 300 | 150 | **48%** (`143 / 300`) | 157 | 91 | 66 |
| **HSK 2** | 497 | 297 | **55%** (`271 / 497`) | 226 | 174 | 52 |
| **HSK 3** | 988 | 595 | **56%** (`550 / 988`) | 438 | 360 | 78 |
| **HSK 4** | 1,978 | 1,193 | **55%** (`1,095 / 1,978`) | 883 | 741 | 142 |
| **HSK 5** | 3,557 | 2,493 | **58%** (`2,050 / 3,557`) | 1,507 | 1,339 | 168 |
| **HSK 6** | 5,334 | 4,993 | **59%** (`3,154 / 5,334`) | 2,180 | 2,180 | — |
| **HSK 7–9** | 10,896 | — | **44%** from HSK 6 (`4,802 / 10,896`) | 6,094 | 3,914 | 1,648 pushed up |

### Notable Single-Word Shifts & Removals
- **Moved Up (+3 to +4 levels):** `小姐` (HSK 2.0 L1 → HSK 3.0 L5), `白` / `黑` / `红` (L2 → L5), `黄` (L3 → L6), `孤单` / `湿润` (L4 → L7–9).
- **Moved Down (-3 to -4 levels):** `包子` / `女士` (HSK 2.0 L5 → HSK 3.0 L1), `中文` / `饺子` / `对` (L4 → L1).
- **Removed (191 standalone HSK 2.0 words):** `北京` (L1), `火车站` (L1), `没` (L1), `打篮球` (L2), `服务员` (L2), `公共汽车` (L2), etc.

Full diff files in [`diff/`](diff/):
- [`diff/hsk2-vs-hsk3-summary.json`](diff/hsk2-vs-hsk3-summary.json) — Level totals, gap summaries, and cross-level matrix
- [`diff/moved-words.csv`](diff/moved-words.csv) — All **2,452** words that changed levels between HSK 2.0 and HSK 3.0
- [`diff/new-words.csv`](diff/new-words.csv) — All **6,094** brand-new HSK 3.0 words not in HSK 2.0
- [`diff/removed-words.csv`](diff/removed-words.csv) — All **191** standalone HSK 2.0 words removed in HSK 3.0

---

## Repository Structure & Schemas

```text
.
├── words/
│   ├── hsk3-all-words.csv         # 10,896 words across Levels 1–9
│   ├── hsk3-all-words.json        # Same 10,896 words as JSON
│   ├── hsk3-level-1.csv ... 6.csv # Per-level exclusive wordlists
│   └── hsk3-level-7-9.csv         # 5,562 advanced words
├── characters/
│   ├── hsk3-all-characters.csv    # 3,088 HSK 3.0 characters
│   ├── hsk3-level-1.csv ... 6.csv # Per-level character lists
│   └── hsk3-level-7-9.csv         # 1,148 advanced recognition characters
├── diff/
│   ├── hsk2-vs-hsk3-summary.json  # Summary & HSK 2.0 -> 3.0 coverage matrix
│   ├── moved-words.csv            # 2,452 level-shifted words
│   ├── new-words.csv              # 6,094 brand-new HSK 3.0 words
│   └── removed-words.csv          # 191 removed HSK 2.0 words
├── LICENSE
└── README.md
```

- **`words/*.csv`**: `word,pinyin,hsk3_level,hsk2_level,status,english_gloss` (`status`: `same` | `up` | `down` | `new`)
- **`characters/*.csv`**: `char,pinyin,hsk3_level,hsk3_writing_level,hsk2_level,strokes,radical_num,radical,english_gloss`
- **`diff/moved-words.csv`**: `word,pinyin,hsk2_level,hsk3_level,level_delta,direction,english_gloss`
- **`diff/new-words.csv`**: `word,pinyin,hsk3_level,english_gloss`
- **`diff/removed-words.csv`**: `word,pinyin,hsk2_level,english_gloss`

---

## Free Online Study & Teacher Tools (HanziDock)

- **[HSK 2.0 vs 3.0 Diff Workbench](https://hanzidock.com/hsk/diff)** — Interactive gap calculator and filterable 10,896-word explorer
- **[Free Tianzige Writing Worksheets](https://hanzidock.com/worksheets)** — Printable A4 & US Letter Chinese character tracing PDFs (up to 10 unique characters per custom sheet plus unlimited blank Tianzige/Mizige paper free, no signup)
- **[HSK 3.0 Practice Tests](https://hanzidock.com/hsk/practice-test)** — Free diagnostic quizzes (Levels 1–6) with Anki CSV / worksheet export for missed words
- **[214 Kangxi Radicals Chart](https://hanzidock.com/radicals)** — Complete radical explorer and printable reference chart
- **[HSK 3.0 Teacher Lesson Prep](https://hanzidock.com/tools/hsk-lesson-prep)** — Browser-local HSK 1–9 lexicon scanning (no passage upload) to flag out-of-syllabus words and 2.0 → 3.0 shifts

---

## Guides, Comparisons & Privacy (HanziDock)

- **[Printable Chinese Writing Worksheet Generators Compared (2026)](https://hanzidock.com/guides/chinese-writing-worksheet-generators-comparison)** — Free character caps, watermarks, A4/US Letter PDF support, and stroke-order strips across Arch Chinese, Purple Culture, Skritter, and newer free tools
- **[One-Time Payment Alternatives to Skritter & Hack Chinese](https://hanzidock.com/guides/skritter-hack-chinese-one-time-alternatives)** — Comparing recurring subscriptions vs complete HSK 1–6 writing workbooks (1,940 chars), gap-word Anki decks, and free DIY setups
- **[Fix Missing Chinese Fonts, Garbled Pinyin Tones & Cut-Off A4 Grids](https://hanzidock.com/guides/fix-chinese-worksheet-pdf-fonts-pinyin-safari-ipad)** — Troubleshooting CJK glyph boxes, combining diacritics, and Safari/iPad worksheet PDF export issues
- **[Browser Chinese Tools: School Safety & Local Privacy Guide](https://hanzidock.com/guides/browser-chinese-tools-student-privacy-guide)** — Zero-account classroom checklist and offline verification test for local dictionary-based HSK analyzers
- **[Classroom & Student Privacy Policy](https://hanzidock.com/privacy#classroom-privacy)** — Transparent breakdown of local browser storage, default local Lesson Prep scanning, and opt-in AI boundaries

---

## Attribution & License

- Repository structure and summary tables: **MIT License** (see [`LICENSE`](LICENSE)).
- English glosses: derived from **CC-CEDICT** under **CC BY-SA 4.0**.
