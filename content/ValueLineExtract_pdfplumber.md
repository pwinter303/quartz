---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# ValueLineExtract_pdfplumber.py

## Overview

Extracts all structured data from Value Line one-page stock PDF reports into Markdown files using coordinate-based extraction via `pdfplumber`. This approach reads text elements by their physical (x, y) position on the page, eliminating dependency on PDF content stream ordering.

---

## Usage

```bash
# Single PDF
python3 ValueLineExtract_pdfplumber.py /path/to/VL-MSFT.pdf

# All PDFs in a directory
python3 ValueLineExtract_pdfplumber.py /path/to/directory/

# Relative paths work
python3 Scripts/ValueLineExtract_pdfplumber.py TempData/Stocks/WebsiteDownloads/ValueLine/Date-2026-08/VL-LEN.pdf
```

**Output:** One `.md` file per PDF, placed in the same directory as the source PDF. Filename mirrors the PDF (e.g., `VL-MSFT.pdf` → `VL-MSFT.md`).

**Ticker detection:** Extracted from the filename by stripping the `VL-` prefix and `.pdf` extension.

---

## What Gets Extracted

| Section | Content | Location on Page |
|---------|---------|-----------------|
| Ratings | Timeliness, Safety, Technical ranks + dates | Upper left (y 50-98) |
| Price & Valuation | Recent price, 18-month target range, 3-5yr projections | Upper left (y 98-200) |
| Chart Legend | Valuation multiplier (e.g., "11.5 x Cash Flow per sh") | Upper left (y 65-95) |
| Total Return | 1yr, 3yr, 5yr stock vs VL index | Upper left (y 163-195) |
| Capital Structure | LT Debt, Total Debt, Common Shares | Left column (y 100-200) |
| Annual Growth Rates | Sales, Cash Flow, Earnings, Dividends, Book Value (10yr, 5yr, est) | Left column (y 490-535) |
| Per Share Data | Variable metrics × all historical + recent years + projection | Data grid (y 210-293) |
| Annual Financial Data | Variable metrics × historical + recent years + projection | Data grid (y 293-416) |
| Quarterly Revenue | 5 years of quarterly sales/revenue | Left column (y 525-760) |
| Quarterly EPS | 5 years of quarterly earnings per share | Left column (y 525-760) |
| Quarterly Dividends | 4-5 years of quarterly dividends paid | Left column (y 525-760) |
| Business Description | Full company overview paragraph | Bordered box (y 424-475, x 187-570) |
| Analyst Commentary | Full analyst write-up | Bordered box (y 475-720, x 187-570) |
| Bottom Ratings | Financial Strength, Price Stability, Growth Persistence, Earnings Predictability | Lower area (y 425-545) |

---

## Strategy: Coordinate-Based Extraction

### Core Principle

Value Line uses a **fixed page template** (612 × 792 points). Every report places data in the same physical regions. Rather than parsing PDF content streams (which vary in ordering and encoding across reports), this script:

1. Extracts all text elements with their (x, y) coordinates using `pdfplumber`
2. Discovers the column structure dynamically from year header positions
3. Assigns values to columns by x-position proximity
4. Groups words into rows by y-position proximity
5. Identifies metrics by their label text (which sits next to the data on the same row)

### Why This Works Better Than Stream Parsing

| Problem | Stream-based | Coordinate-based |
|---------|-------------|-----------------|
| Variable year counts (8 vs 14) | Must detect count, default breaks | Reads whatever years exist on page |
| Variable row counts | Must solve mathematical constraints | Reads whatever rows exist |
| Industry-specific metrics | Need hardcoded label patterns | Labels self-identify by position |
| `- -` vs `--` encoding | Token count errors cascade | Position tells you which cell owns it |
| Stream ordering differences | Core source of bugs | Irrelevant — position is truth |
| Cross-stream text splits | Requires join heuristics | Text is complete per word |

### Page Zone Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Company Name | Price | P/E | Div Yld     (y 0-55)          │
├─────────────────────────────────────────────────────────────┤
│  TIMELINESS / SAFETY / TECHNICAL / BETA   (y 55-98)          │
├─────────────────────────────────────────────────────────────┤
│  18-Month Target | Projections | Returns  (y 98-200)         │
├────────────────────────────────────────────────────┬────────┤
│  Year Headers: 2010...2023 | 2024...2027 | Labels  | '29-31 │  y≈203
├────────────────────────────────────────────────────┤        │
│  Per-Share Data Grid (variable rows)               │  Proj  │  y 210-293
├────────────────────────────────────────────────────┤  Col   │
│  Annual Financial Data Grid (variable rows)        │        │  y 293-416
├──────────────┬─────────────────────────────────────┴────────┤
│  Current     │  BUSINESS: description (bordered)             │  y 424-475
│  Position    ├───────────────────────────────────────────────┤
│  Table       │  Analyst Commentary (bordered)                │  y 475-720
│              │                                               │
│  Annual      ├───────────────────────────────────────────────┤
│  Rates       │  Footnotes / Bottom Ratings                   │  y 720+
│              │                                               │
│  Quarterly   │                                               │
│  Tables      │                                               │
│  (x < 185)  │  (x ≥ 187)                                    │
└──────────────┴───────────────────────────────────────────────┘
```

---

## Modules Used

| Module | Purpose |
|--------|---------|
| `pdfplumber` | PDF parsing — extracts text elements with (x, y) coordinates, page lines/rectangles |
| `re` | Regex for label classification, value parsing, section detection |
| `sys`, `os`, `glob` | CLI argument handling, file path operations, directory globbing |

### Why pdfplumber?

- Provides word-level extraction with precise bounding box coordinates
- Exposes page geometry (lines, rectangles) used to detect section borders
- Handles various PDF encodings transparently
- No external dependencies beyond Python packages (no Tesseract, no Java)

---

## Module Structure

```
ValueLineExtract_pdfplumber.py (1224 lines)
│
├── Constants / Zone Definitions (lines 20-47)
│   └── Y-boundaries, X-boundaries, column tolerance
│
├── Core Extraction Logic (lines 49-200)
│   ├── get_words(page)
│   ├── get_ticker_from_filename(filepath)
│   ├── discover_columns(words)         — finds year headers → column positions
│   ├── assign_value_to_column(x, cols) — maps x-position to column
│   └── extract_data_rows(words, columns, y_top, y_bottom)
│
├── Label Classification (lines 221-264)
│   └── classify_label(label_text)      — regex-based metric identification
│
├── Section Extractors (lines 266-803)
│   ├── extract_ratings(words)
│   ├── extract_header_info(words)
│   ├── extract_projections(words)       — 18-month target + 3-5yr projections
│   ├── extract_bottom_ratings(words)
│   ├── extract_quarterly_data(words)
│   ├── extract_growth_rates(words)
│   ├── extract_business_description(words, page_lines)
│   ├── extract_narrative(words, page_lines)
│   ├── extract_capital_structure(words)
│   └── extract_legend(words)
│
├── Main Pipeline (lines 805-967)
│   └── extract_all_data(filepath)       — orchestrates all extraction
│
├── Markdown Formatter (lines 969-1166)
│   └── format_markdown(data)
│
└── CLI Entry Point (lines 1168-1224)
    └── main()
```

---

## Challenges and Solutions

### 1. Dynamic Column Boundaries

**Problem:** The label text (metric names) and the rightmost data column (2027) overlap in x-position for stocks with fewer historical years (e.g., AAL with only 8 years starting at 2016). A fixed x-boundary between "data" and "label" zones would misclassify data values as label text.

**Solution:** The `extract_data_rows` function computes the label boundary dynamically from the discovered column positions. The boundary is set to `rightmost_data_column_x + 16pt`, ensuring all data values (even in the last column) are correctly captured regardless of how many historical years exist.

### 2. Text Overlay from Capital Structure & Current Position

**Problem:** The "CAPITAL STRUCTURE" and "CURRENT POSITION" text blocks physically overlap with the Annual Financial data grid in the x < 185 region. Stray values like year numbers ("2024", "2025") or dollar amounts from these tables land in historical year columns where the AF metric has no data.

**Solution:** Two-stage post-processing:
1. Remove values in historical columns that match recent year patterns (regex `^20[2-3]\d$`)
2. Type-consistency check: if a row is predominantly percentages/NMF/Nil, remove outlier large integers (>100) from early columns
3. Contiguous-block detection: find the main data block (walking from the right) and remove isolated values before it

### 3. Business Description & Analyst Commentary Interleaving

**Problem:** The business description and analyst commentary flow in two sub-columns within bordered boxes at x ≥ 187. Meanwhile, unrelated content (Current Position table, quarterly data) occupies x < 185 at the same y-levels. Simply filtering by x-range captures mixed content.

**Solution:** Use `page.lines` to detect horizontal border lines that define the exact y-boundaries of the BUSINESS and analyst boxes. These borders span x ≈ 187-570 and appear at consistent y-positions (~424, ~475). Text between these borders at x ≥ 187 is read as the business description (box 1) and analyst commentary (box 2). Within each box, text flows in two sub-columns split at x ≈ 380.

### 4. "QUARTERLY REVENUES" vs "QUARTERLY SALES"

**Problem:** Most stocks use "QUARTERLY REVENUES ($mill.)" but some (e.g., ORCL) use "QUARTERLY SALES ($mill.)" as the section header.

**Solution:** Section detection checks for either "REVENUE" OR "SALES" in the header text when combined with "QUARTERLY".

### 5. Analyst Commentary Column Bleeding into Quarterly Zone

**Problem:** Words from the analyst commentary (x ≈ 187-570) occasionally have x-coordinates that overlap with the quarterly data zone (x < 250), contaminating data lines.

**Solution:** Narrowed the quarterly extraction zone to `x < 185`, matching the actual boundary of the left column. This cleanly separates quarterly data from the right-column narrative.

### 6. Rating Rank Digits at Different Y-Position

**Problem:** The numeric rank (1-5) for TIMELINESS/SAFETY/TECHNICAL is positioned ~3 points ABOVE the label text, at x ≈ 87. Standard "same line" word grouping misses it.

**Solution:** `extract_ratings` looks for a standalone digit at x ≈ 87 that is 0-5pt above the label word's y-position, using a targeted spatial search rather than same-line grouping.

### 7. pdfplumber Word Joining Artifacts

**Problem:** `pdfplumber` joins adjacent characters into words based on x-proximity. This sometimes produces concatenated text like "QUARTERLYREVENUES($mill.)" or "Long-TermDebt($mill)" where spaces are missing.

**Solution:** Label classification uses regex patterns that tolerate missing spaces (e.g., `r'Long-?\s*T\s*erm\s*Debt'`). The concatenation doesn't affect numeric data extraction since numbers are always properly separated.

---

## Future Improvements

### Robustness
- **Word splitting heuristics**: Post-process pdfplumber words to split concatenated tokens (e.g., split "Miami,FL33126.Tel.:305-559-4000" into proper segments based on case transitions and punctuation patterns)
- **Sub-column reading order**: The two-column business/narrative sections currently read left-column-then-right-column per line. A more robust approach would identify column boundaries and read each column top-to-bottom independently
- **Footnote letter stripping**: Remove embedded footnote markers (A, B, C, D, E) from data rows cleanly

### Validation
- **Cross-check Revenue/sh × Shares ≈ Revenue ($mill)** for overlapping years
- **Continuity checks**: Flag large discontinuities between last historical value and first recent value
- **Expected row counts**: Warn when fewer PS or AF rows than typical (may indicate extraction gaps)

### Output
- **JSON output option**: Structured data for programmatic consumption
- **CSV export**: Flat format for spreadsheet import
- **Configurable sections**: Allow user to select which sections to extract

### Performance
- **Batch processing**: Process multiple PDFs in parallel with `multiprocessing`
- **Incremental extraction**: Skip PDFs that already have up-to-date .md files

### Testing
- **Regression suite**: Store expected output for reference PDFs, diff against actual after changes
- **Coverage tracking**: Report which metrics were found vs expected for each stock type

---

## Tested Stocks

| Ticker | Years | PS Rows | AF Rows | Notes |
|--------|-------|---------|---------|-------|
| LEN | 2010-2027 (18) | 9 | 14 | Homebuilder, industry-specific rows (Homes/Land Inventory) |
| MSFT | 2010-2027 (18) | 10 | 13 | Standard tech company |
| AAL | 2016-2027 (12) | 10 | 13 | 8-year history (bankruptcy 2013), "Gross Equipment per sh" |
| UAL | 2010-2027 (18) | 10 | 14 | Airline with Load Factor, no dividends |
| ORCL | 2010-2027 (18) | 10 | 13 | Uses "Sales" instead of "Revenue" in headers |
| WMT | 2010-2027 (18) | 9 | 14 | Standard retail |

---

## Dependencies

```
pdfplumber >= 0.11.0
```

Install:
```bash
pip3 install pdfplumber
```
