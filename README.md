# HSK 3.0 (2025) vs HSK 2.0 Wordlist Mapping & Coverage Dataset

Clean, machine-readable CSV & JSON datasets comparing the **HSK 3.0 (2025) syllabus (10,896 unique words)** against **HSK 2.0 (4,993 unique words)** — including exact cumulative coverage percentages, level-by-level transition counts, 200 notable level jumps, all 300 HSK 3.0 Level 1 words, and all 191 removed HSK 2.0 entries.

> **Interactive Explorer & Tools:** Browse and filter all **10,896** words interactively (with pinyin, audio, stroke order, and personalized HSK 2.0 → 3.0 gap calculation) on **[HanziDock HSK Diff Workbench](https://hanzidock.com/hsk/diff)**.

---

## Key Numbers at a Glance

- **Total HSK 3.0 unique words (Levels 1–9):** `10,896`
- **Total HSK 2.0 unique words (Levels 1–6):** `4,993`
- **Removed HSK 2.0 words (not in HSK 3.0 as standalone entries):** `191`
- **Old HSK 1 → New HSK 1 coverage:** only **`48%`** (`143 / 300`) — `91` are brand new and `66` moved down from higher HSK 2.0 levels.
- **Old HSK 6 → New HSK 6 coverage:** **`59%`** (`3,154 / 5,334`), leaving `2,180` new words; **`1,648`** former HSK 2.0 words moved up into **HSK 7–9**.
- **Old HSK 6 → Full HSK 7–9 coverage:** **`44%`** (`4,802 / 10,896`).

---

## Level-by-Level Comparison (Cumulative & Exclusive)

| Band | HSK 3.0 Exclusive | HSK 3.0 Cumulative | HSK 2.0 Cumulative | Old → New Same-Level Coverage | Brand-New Words in Band | Shifted from Other HSK 2.0 Levels |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **HSK 1** | 300 | 300 | 150 | **48%** (`143 / 300`) | 91 | 66 |
| **HSK 2** | 197 | 497 | 297 | **55%** (`271 / 497`) | 83 | 44 |
| **HSK 3** | 491 | 988 | 595 | **56%** (`550 / 988`) | 186 | 79 |
| **HSK 4** | 990 | 1,978 | 1,193 | **55%** (`1,095 / 1,978`) | 381 | 146 |
| **HSK 5** | 1,579 | 3,557 | 2,493 | **58%** (`2,050 / 3,557`) | 598 | 212 |
| **HSK 6** | 1,777 | 5,334 | 4,993 | **59%** (`3,154 / 5,334`) | 841 | 257 |
| **HSK 7–9** | 5,562 | 10,896 | — | **44%** from HSK 6 (`4,802 / 10,896`) | 3,914 | 1,648 |

---

## Surprising Level Shifts (Real Examples from the Dataset)

| Word | Pinyin | HSK 2.0 | HSK 3.0 | Shift | Meaning |
| --- | --- | --- | --- | --- | --- |
| 小姐 | `xiǎo jie` | Level 1 | Level 5 | **+4** | young lady; miss |
| 白 / 黑 / 红 | `bái / hēi / hóng` | Level 2 | Level 5 | **+3** | white / black / red (single-char form) |
| 包子 | `bāozi` | Level 5 | Level 1 | **-4** | steamed stuffed bun |
| 女士 | `nǚshì` | Level 5 | Level 1 | **-4** | lady; madam |
| 中文 | `Zhōngwén` | Level 4 | Level 1 | **-3** | Chinese language |
| 饺子 | `jiǎozi` | Level 4 | Level 1 | **-3** | dumpling; jiaozi |

And **191 standalone entries** from HSK 2.0 were removed (e.g., `北京` L1, `火车站` L1, `打篮球` L2, `服务员` L2, `公共汽车` L2).

---

## Files Included

| File | Rows | Description |
| --- | ---: | --- |
| [`data/hsk3-vs-hsk2-summary.json`](data/hsk3-vs-hsk2-summary.json) | — | Level counts, cumulative gap stats, and the full HSK 2.0 → 3.0 cross-level coverage matrix (`1–6` × `1–9`). |
| [`data/hsk3-level-1-mapping.csv`](data/hsk3-level-1-mapping.csv) | 300 | All 300 HSK 3.0 Level 1 words with pinyin, previous HSK 2.0 level, status (`same` / `down` / `new`), and English gloss. |
| [`data/hsk2-to-hsk3-notable-shifts.csv`](data/hsk2-to-hsk3-notable-shifts.csv) | 200 | Top 200 largest level shifts between HSK 2.0 and HSK 3.0, sorted by jump magnitude. |
| [`data/hsk2-removed-words.csv`](data/hsk2-removed-words.csv) | 191 | All 191 standalone HSK 2.0 words removed in the HSK 3.0 syllabus. |

### CSV Schema

**`data/hsk3-level-1-mapping.csv`**
`word,pinyin,hsk3_level,hsk2_level,status,english_gloss`

**`data/hsk2-to-hsk3-notable-shifts.csv`**
`word,pinyin,hsk2_level,hsk3_level,level_delta,direction,english_gloss`

**`data/hsk2-removed-words.csv`**
`word,pinyin,hsk2_level,status,english_gloss`

---

## Free Companion Study Tools (HanziDock)

If you are studying or teaching with HSK 3.0, you can use the full dataset online for free (no signup required):

- **[HSK 2.0 vs 3.0 Diff Workbench](https://hanzidock.com/hsk/diff)** — Search and filter all 10,896 words, inspect gaps, and export study lists.
- **[Free Tianzige Writing Worksheets](https://hanzidock.com/worksheets)** — Printable A4 & US Letter Chinese character tracing PDFs with stroke order and pinyin.
- **[HSK 3.0 Practice Tests](https://hanzidock.com/hsk/practice-test)** — Free level diagnostics (Levels 1–6) with Anki CSV / worksheet export for missed words.
- **[214 Kangxi Radicals Chart](https://hanzidock.com/radicals)** — Interactive radical explorer and printable chart.
- **[HSK 3.0 Teacher Lesson Prep](https://hanzidock.com/tools/hsk-lesson-prep)** — Audit any Chinese passage against the HSK 3.0 syllabus and flag 2.0 → 3.0 shifts.

---

## Attribution & License

- Repository structure and summary tables: **MIT License** (see [`LICENSE`](LICENSE)).
- English glosses: derived from **CC-CEDICT** under **CC BY-SA 4.0**.
