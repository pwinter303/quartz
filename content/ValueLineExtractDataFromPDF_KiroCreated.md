---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
### NOTE
ended up giving up on this because EVERY stock required significant tweaks to the code. Instead had Kiro rewite the whole script using plumber which seems a lot more resilient. see [[ValueLineExtract_pdfplumber]]


## Overview

Extracts all structured data from Value Line one-page stock PDF reports into Markdown files suitable for further analysis or programmatic parsing.

---

## Usage

```bash
# Single PDF
python3 ValueLineExtractDataFromPDF_KiroCreated.py /path/to/VL-MSFT.pdf

# All PDFs in a directory
python3 ValueLineExtractDataFromPDF_KiroCreated.py /path/to/directory/

# Relative paths work
python3 Scripts/ValueLineExtractDataFromPDF_KiroCreated.py TempData/Stocks/WebsiteDownloads/ValueLine/Date-2026-08/VL-SCHW.pdf
```

**Output:** One `.md` file per PDF, placed in the same directory as the source PDF. Filename mirrors the PDF (e.g., `VL-MSFT.pdf` → `VL-MSFT.md`).

**Ticker detection:** Extracted from the filename by stripping the `VL-` prefix and `.pdf` extension.

---

## What Gets Extracted

| Section | Content | Source Stream |
|---------|---------|--------------|
| Ratings | Timeliness, Safety, Technical ranks | Header |
| Projections | 2029-31 Price High/Low, % Gain, Annual Return | Header |
| Chart Legend | Valuation multiplier (e.g., "25.0 x Cash Flow per sh") | Header |
| Total Return | 1yr, 3yr, 5yr performance | Header |
| Capital Structure | LT Debt, Equity, Leases, Pension | Header |
| Quarterly Data | Revenue & Dividends per quarter | Header |
| Per Share Data | 10 metrics × 14 historical years + 4 recent + projection | Header + Financial |
| Annual Financial Data | 13+ metrics × 8 historical years + 4 recent + projection | Financial |
| Bottom Ratings | Financial Strength, Price Stability, Earnings Predictability | Financial |
| Business Description | Company summary paragraph | Financial + Narrative |
| Analyst Commentary | Full analyst write-up, name, and report date | Narrative |

---

## Architecture & Logic

### PDF Structure

Value Line PDFs contain multiple compressed content streams, each holding different sections of the one-page report:

```
PDF
├── Chart streams (obj ~28-34): mostly empty graphical data
├── Header stream (obj ~46+48/53): ratings, quarterly data, per-share historical
├── Financial stream (obj ~63/68): hist_block + recent values + labels + business desc
└── Narrative stream (obj ~65): analyst commentary, institutional holders
```

### Stream Identification

The `identify_streams()` function classifies streams by content signatures:
- **Header**: contains "TIMELINESS" or "SAFETY"
- **Financial**: contains the year marker pattern `YYYY YYYY YYYY YYYY ©`
- **Narrative**: contains "BUSINESS:" (company description)

### The Hist Block Problem

The most complex extraction challenge. The financial stream starts with a **hist_block** — a wall of numbers with NO labels, NO row separators, and NO column headers. It contains two sections concatenated:

1. **Per-share rows**: N rows × 14 columns (years 2010-2023)
2. **$mill rows**: M rows × 8 columns (years 2016-2023)

The script must determine where to split these sections using:
- **Uniform path** (total tokens divisible by 14): scan for the first row where values exceed 1000 (indicating $mill data)
- **Non-uniform path** (remainder ≠ 0): try mathematical combinations of `ps_rows × 14 + mill_rows × 8 = total_tokens`, validated by checking the first $mill token is > 1000

### Recent Values + Labels

After the year header (`2024 2025 2026 2027 © VALUE LINE...`), each metric appears as:
```
[4 recent values] [LABEL TEXT] [projection value]
```
The `find_values_before_label()` function locates each label and extracts the numeric values preceding it.

### Historical Year Extraction

The header stream contains a sequence of 14 consecutive years (e.g., `2010 2011 ... 2023`). Some per-share historical data also appears in the header stream after this year list. The remaining per-share and all $mill data comes from the financial stream's hist_block.

---

## Challenges & Solutions

### 1. No Structural Markers in Hist Block

**Problem:** The hist_block is a flat sequence of numbers — no row labels, no year headers, no delimiters.

**Solution:** Mathematical constraint solving. Count total tokens, try combinations where `ps × 14 + mill × 8 = total`, validate by checking the $mill boundary token exceeds 1000 and verifying against the count of recognized labels in the recent-values section.

### 2. `\x92` Embedded Characters

**Problem:** Value Line PDFs use Windows-1252 encoding. Apostrophes in labels like `Div'ds`, `Ann'l`, `Cap'l`, `Outst'g` are stored as `\x92` bytes, which are invisible in most contexts but break exact-match regex.

**Solution:** All label patterns use `.{0,2}` wildcards at apostrophe positions. The `PS_LABEL_DEFS` and `MILL_LABEL_DEFS` include multiple variants of each label (with `\x92`, without, with proper apostrophe).

### 3. Space Insertions in PDF Text

**Problem:** PDF text rendering inserts spaces within words: `T otal`, `V alue`, `A v g`, `Y ield`, `T a x`.

**Solution:** Label patterns include both spaced and unspaced variants (e.g., `'T otal Revenues|Total Revenues'`).

### 4. Split Year Artifacts

**Problem:** Some PDFs store the year `2011` as `201 1` (with an internal space).

**Solution:** Year-matching regex uses `20\d\s?\d` pattern, and results are cleaned with `.replace(' ', '')`.

### 5. Single-Dash "No Data" Encoding

**Problem:** Some stocks (e.g., UAL) store "no data" cells as two individual `-` text items instead of a single `--` item. This throws off token counts for the hist_block split.

**Solution:** Normalize `- -` → `--` in the hist_block before tokenizing: `re.sub(r'(?<=\s)- -(?=\s)', '--', hist_block)`.

### 6. Year Header False Matches

**Problem:** Header streams can contain stray year numbers from unrelated text (e.g., "NO CASH DIVIDENDS 2024 BEING PAID 2025 2026") before the actual historical year list.

**Solution:** Anchor the year-list regex to require the first year starts with `201` (the 2010s decade), since Value Line historical data always begins at 2010.

### 7. Industry-Specific Labels

**Problem:** Different industries have unique metrics (airlines: "Load Factor", "Gross Equipment per sh"; financials: "Commissions", "Interest Income") that aren't in the standard label set.

**Solution:** Two-pass approach for the split calculation:
1. Try strict match (`candidate_mill_rows <= n_mill_labels`)
2. If strict fails, allow up to 3 extra rows (fallback tolerance)

Unmapped rows are reported to console. Historical data is still correctly split even when labels are unknown.

### 8. Negative Projection Returns

**Problem:** Some stocks have negative projected returns (e.g., UAL Low: `-6%`).

**Solution:** Projection regex uses `-?\d+%` instead of `\d+%`.

### 9. Variable Per-Share Row Counts

**Problem:** The header stream contains a variable number of per-share rows (2-5 depending on the stock). The financial stream's hist_block contains the remaining rows. The count differs by company type.

**Solution:** The script counts PS labels found in the recent-values section and uses this as the upper bound for `try_ps` in the split calculation. The header extraction handles whatever subset appears there.

### 10. Stream Boundary Breaks

**Problem:** Business descriptions and other text can span multiple PDF streams, breaking mid-word or mid-sentence.

**Solution:** `clean_narrative()` joins text across streams, handles hyphenated line breaks, and removes PDF artifacts.

---

## Validation Checks

The script runs automatic validation after extraction and prints warnings (never fails):

| Check | What It Catches |
|-------|----------------|
| **Continuity** | hist[-1] vs recent[0] >50% difference (misaligned rows) |
| **Column Count** | `ps_rows × 14 + mill_rows × mill_cols ≠ total_tokens` |
| **Revenue Cross-Check** | `revenue_per_sh × shares ≈ revenue_mill` for overlapping years |
| **Year Sanity** | 4 recent years should be sequential |
| **Unmapped Rows** | Console note when hist_block has rows without matching labels |

---

## Module Structure

```
ValueLineExtractDataFromPDF_KiroCreated.py (1524 lines)
│
├── Label Definitions (lines 22-156)
│   ├── make_tolerant_pattern()
│   ├── PS_LABEL_DEFS, MILL_LABEL_DEFS
│   ├── PS_HIST_PATTERNS, MILL_HIST_PATTERNS
│   └── PS_METRIC_MAP, MILL_METRIC_MAP
│
├── PDF Text Extraction (lines 159-237)
│   ├── get_content_streams(filepath)
│   ├── get_ticker_from_filename(filepath)
│   └── identify_streams(streams)
│
├── Utility Functions (lines 239-276)
│   ├── find_values_before_label(text, label, count)
│   ├── try_labels(text, labels, count)
│   └── clean_narrative(text)
│
├── Section Extractors (lines 278-652)
│   ├── extract_ratings(header_text, ticker)
│   ├── extract_projections(header_text)
│   ├── extract_legend(legend_text)
│   ├── extract_total_return(header_text)
│   ├── extract_capital_structure(header_text)
│   ├── extract_quarterly_data(header_text)
│   ├── extract_per_share_data(financial_text)
│   ├── extract_annual_financials(financial_text)
│   ├── extract_bottom_ratings(financial_text)
│   └── extract_narrative_data(narrative_text, biz_text)
│
├── Validation (lines 654-806)
│   └── run_validation_checks(data, ticker)
│
├── Main Extraction Pipeline (lines 808-987)
│   └── extract_all_data(filepath)
│
├── Historical Data Parser (lines 989-1187)
│   └── extract_historical_data(financial_text, data)
│
├── Markdown Formatter (lines 1189-1477)
│   └── format_markdown(data)
│
└── CLI Entry Point (lines 1479-1524)
    └── main()
```

---

## Future Considerations / Refactoring Options

### Robustness
- **Dynamic label discovery**: Instead of maintaining a hardcoded label list, scan the `after_year` section for ALL text labels (non-numeric segments between value clusters) and map them positionally. This would handle any industry without code changes.
- **Confidence scoring**: When multiple split solutions exist, score each by how many known labels align with row data types (% rows map to margin metrics, large numbers map to $mill metrics).
- **PDF object model**: Replace regex-based stream discovery with a proper PDF parser (e.g., `pypdf` or `pdfplumber`) for more reliable stream identification across different PDF generators.

### Display / Output
- **Show all extracted rows**: Currently, rows only appear in the markdown if both historical AND recent data are found for that metric. Could fall back to showing historical-only rows with empty recent columns.
- **Configurable output format**: Support JSON or CSV output in addition to Markdown.
- **Label normalization for display**: Map industry-specific labels to their generic display name (e.g., "Gross Equipment per sh" → "Cap Spending/sh (Gross Equipment)").

### Testing
- **Regression test suite**: Store expected output for each test PDF and diff against actual output after changes.
- **Per-stock configuration**: Allow a YAML/JSON file mapping ticker → expected row counts, industry-specific labels, and known exceptions.

### Code Quality
- **Type hints**: Add Python type annotations throughout for IDE support and static analysis.
- **Dataclass for results**: Replace the nested dict structure with typed dataclasses for better introspection.
- **The `make_tolerant_pattern()` helper**: Currently defined but underutilized. Could replace the manual `.{0,2}` patterns in `PS_HIST_PATTERNS` and `MILL_HIST_PATTERNS` with auto-generated tolerant versions.

### Performance
- **Batch processing**: Currently processes one PDF at a time. Could parallelize with `multiprocessing` for large directories.
- **Caching**: Cache decompressed stream text to avoid re-parsing when debugging or re-running.

---

## Companion Script

`ValueLinePDF_Dumper.py` — Dumps all PDF content streams to console for debugging. Useful for inspecting raw text when extraction fails for a new stock.

```bash
python3 ValueLinePDF_Dumper.py /path/to/VL-TICKER.pdf
```
