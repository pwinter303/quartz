---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line Analysis Pipeline

Scripts for downloading, extracting, analyzing, and scoring stocks using Value Line PDF reports from the Boston Public Library (BPL) ezproxy.

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         DATA ACQUISITION                                │
├─────────────────────────────────────────────────────────────────────────┤
│  downloadBPLValueLinePDFs.py                                            │
│    → Downloads PDFs from Value Line via BPL ezproxy                     │
│    → Output: VL-TICKER-YYYY-MM-DD.pdf                                   │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         PDF EXTRACTION                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  ValueLineExtract_pdfplumber.py                                         │
│    → Coordinate-based extraction of all structured data                 │
│    → Output: MD-Files/VL-TICKER-YYYY-MM-DD.md                           │
│                                                                         │
│  ValueLine_ROIC.py (standalone alternative)                             │
│    → Text-stream extraction, calculates ROIC                            │
│    → Output: vl_roic_report.md, vl_roic_data.csv                        │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         PARSING & ANALYSIS                              │
├─────────────────────────────────────────────────────────────────────────┤
│  ValueLineMDParser.py (library)                                         │
│    → Parses .md files into structured Python dicts                      │
│                                                                         │
│  ValueLineExtractToCSV.py      ** This is awesome! **                   │
│    → Extracts all reports to flat CSV (one row per report/ticker)       │
│    → Output: MD-Files/ValueLineExtract.csv                              │
│    → THIS IS USED BY THE VALUELINEANALYSIS python scripts               │
│                                                                         │
│  ValueLineProjections.py                                                │
│    → Price projections using P/E and Cash Flow multiples                │
│                                                                         │
│  ValueLineExtractToHTML.py                                             │
│    → Reads ticker list, extracts key MD sections, writes Kindle HTML    │
│    → Output: VL-Kindle-Extract.html                                     │
│                                                                         │
│  BuffettNewMethodologyUsingVL.py                                        │
│    → Computes rolling averages (EPS, ROE, ROC, P/E, Debt Payback)       │
│    → Output: ~/Documents/BuffettNewMethodologyStockAnalysis.csv         │
└──────────┬──────────────────────────────────────────┬───────────────────┘
           │                                          │
           ▼                                          ▼
┌──────────────────────────────┐   ┌──────────────────────────────────────┐
│         SCORING              │   │    VL SCREENER & BACKTEST TOOLKIT    │
├──────────────────────────────┤   ├──────────────────────────────────────┤
│  BuffettNewMethodologyScoring│   │  ~/Scripts/ValueLineAnalysis/        │
│    → Buffett-style quality   │   │                                      │
│      metrics                 │   │  screener.py  ← main CLI             │
│    → Output:                 │   │  vlkit/scoring.py  ← composite score │
│      Buffett...SCORING.csv   │   │  vlkit/trends.py   ← revision mom.   │
│                              │   │  vlkit/enrich.py   ← live prices     │
│                              │   │  vlkit/backtest.py ← backtest        │
│                              │   │                                      │
│                              │   │  → output/vl_shortlist.csv           │
│                              │   │  → output/backtest_results.csv       │
└──────────────────────────────┘   └──────────────────────────────────────┘
```

## File Locations

| Content                 | Path                                                                         |
| ----------------------- | ---------------------------------------------------------------------------- |
| Scripts                 | `~/Scripts/`                                                                 |
| PDF files               | `~/TempData/Stocks/WebsiteDownloads/ValueLine/`                              |
| MD extract files        | `~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/`                     |
| Source CSV for screener | `~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ValueLineExtract.csv` |
| Screener project        | `~/Scripts/ValueLineAnalysis/`                                               |
| Screener outputs        | `~/Scripts/ValueLineAnalysis/output/`                                        |
| Analysis CSV            | `~/Documents/BuffettNewMethodologyStockAnalysis.csv`                         |
| Scoring CSV             | `~/Documents/BuffettNewMethodologyStockAnalysisSCORING.csv`                  |

## Filename Convention

- PDFs: `VL-TICKER-YYYY-MM-DD.pdf` (e.g., `VL-MSFT-2026-07-31.pdf`)
- Markdown: `VL-TICKER-YYYY-MM-DD.md` (e.g., `VL-MSFT-2026-07-31.md`)
- The date is the report date (when the analyst wrote the report), not the download date
- Multiple reports per ticker can coexist without overwriting

---

## Scripts

### Bash: Update Ticker File
Cool little script... Run it from the folder with the .md files.  It 1) Writes "Ticker" to the ticker file (as the header of the file) 2) \ls executes LS command WITHOUT the alias so it gets a list of file names 3) awk splits the file names using '-' as the split variable. The files are named VL-AAPL (AAPL is ticker) so print $2 gets the ticker, then sort and uniq -c counts the md files for each ticker. 4) awk only retains the tickers with less than 3 md files and it prints the ticker symbol to the output file
``` bash
(echo "Ticker"; \ls *.md | awk -F'-' '{print $2}' | sort | uniq -c | awk '$1 < 3 {print $2}') > ~/Scripts/Ticker-VL-junk.csv
```


### downloadBPLValueLinePDFs.py

Downloads Value Line one-page PDF reports via the Boston Public Library's ezproxy.

**Dependencies:** `playwright`, `requests`, `plwFunctions`

**Usage:**
```bash
python3 downloadBPLValueLinePDFs.py                                   # newest report, tickers from file
python3 downloadBPLValueLinePDFs.py newest                            # same as above (explicit)
python3 downloadBPLValueLinePDFs.py oldest                            # oldest available report per ticker
python3 downloadBPLValueLinePDFs.py all                               # all available reports per ticker

python3 downloadBPLValueLinePDFs.py --source recent-commentary        # newest report, tickers from VL Recent Commentary page
python3 downloadBPLValueLinePDFs.py --source recent-commentary all    # all reports for recent commentary tickers

python3 downloadBPLValueLinePDFs.py --populate-index                  # rebuild index.txt from existing PDFs and exit
```

**Arguments:**

| Argument            | Values                      | Default  | Description                                                                                                              |
| ------------------- | --------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------ |
| `mode` (positional) | `newest`, `oldest`, `all`   | `newest` | Which report(s) to download per ticker                                                                                   |
| `--source`          | `file`, `recent-commentary` | `file`   | Where to load the ticker list from                                                                                       |
| `--populate-index`  | flag                        | —        | Scan existing PDFs and rebuild `index.txt`, then exit - This is used to determine if we've already pulled "recent" files |

**Ticker sources:**

| `--source` | Behaviour |
|------------|-----------|
| `file` (default) | Loads tickers from `plwFunctions.getTickers()` / configured CSV |
| `recent-commentary` | Navigates to the Value Line [Recent Commentary](https://research-valueline-com.ezproxy.bpl.org/secure/research#list=recentCommentary&sec=list) page after login, attempts to set the display count to 500 (single page), and if that fails, paginates through all pages to collect every ticker. Returns deduplicated tickers in page order. |

**How it works:**
1. Launches headless Chromium via Playwright
2. Logs into BPL ezproxy with library card credentials
3. Loads ticker list (from file or by scraping the Recent Commentary page)
4. For each ticker:
   - Navigates to the Value Line research page
   - Finds all report links (`a.defaultLink` elements) — the page shows 4 reports by default
   - In **"all" mode**: clicks the "View more reports »" link to open a popup that lists all available reports (typically 6–8). Deduplicates links by `documentID` since the popup repeats the same reports shown on the main page.
   - Parses the report date from link text (e.g., "08/15/2026")
   - Downloads the selected PDF(s) via authenticated `requests` session with a random 5–10 second delay between each PDF download
   - Saves as `VL-TICKER-YYYY-MM-DD.pdf`
5. Skips files that already exist; random 10–25 second delay between tickers

**Key functions:**

| Function | Description |
|----------|-------------|
| `fetch_recent_commentary_tickers(context)` | Navigates to the Recent Commentary list page and extracts all ticker symbols; tries display-count expansion to 500 first, then paginates if needed |
| `parse_report_date(link_text)` | Parses date from link text into YYYY-MM-DD format |
| `download_pdf_for_ticker(context, ticker)` | Downloads PDF(s) for one ticker based on mode |

---

### screenScrapeBPLValueLinePDFs.py

**Status:** Deprecated — replaced by `downloadBPLValueLinePDFs.py`

Original Selenium-based downloader that attempted to screen-scrape Value Line PDFs. Uses Chrome WebDriver and direct file download via browser's PDF plugin. Did not work reliably (noted in the script itself).

---

### ValueLineExtract_pdfplumber.py

Extracts all structured data from Value Line one-page PDF reports into Markdown files using coordinate-based extraction (pdfplumber).

**Dependencies:** `pdfplumber`

**Usage:**
```bash
python3 ValueLineExtract_pdfplumber.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine          # extract all PDFs in directory
python3 ValueLineExtract_pdfplumber.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/VL-MSFT-2026-07-31.pdf  # extract one PDF
python3 ValueLineExtract_pdfplumber.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine --force   # overwrite existing .md files
```

**How it works:**
1. Opens PDF with pdfplumber, extracts all words with coordinates
2. Identifies year columns from headers at y≈203 (year regex handles optional `E` suffix like `2024E` for estimate years)
3. Extracts data by page zone:
   - Header (y 0–55): ticker, company, recent price, **current P/E ratio**, **relative P/E**
   - Ratings (y 55–98): timeliness, safety, technical, beta
   - Projections (y 98–200): 18-month target, 3-5yr projections, total return
   - Per-share data (y 210–293): revenue/sh, EPS, dividends, book value, etc.
   - Annual financials (y 293–416): revenue, margins, debt, equity, ROE, ROC
   - Footnotes (y 425–545): growth rates, index, valuation basis
   - Quarterly data (y 525–760): revenue, EPS, dividends
   - Narrative: business description, analyst name, report date
4. Fills current year P/E and Relative P/E from header values into per-share data (populates blank cells)
5. Formats as Markdown and writes to `MD-Files/` subdirectory
6. Skips PDFs whose `.md` already exists (unless `--force`)

**Key functions:**

| Function | Description |
|----------|-------------|
| `discover_columns(words)` | Finds year header positions to define data columns |
| `extract_per_share_data(words, columns)` | Extracts per-share metrics by row label |
| `extract_annual_financials(words, columns)` | Extracts annual financial data rows |
| `extract_quarterly(words)` | Extracts quarterly revenue, EPS, dividends |
| `extract_growth_rates(words)` | Extracts Annual Growth Rates section |
| `extract_projections(words)` | Extracts 18-month target, 3-5yr range, total return |
| `extract_narrative(words, page_lines)` | Extracts business description, analyst, report date |
| `format_markdown(data)` | Formats the extracted data dict as Markdown |
| `get_ticker_from_filename(filepath)` | Extracts ticker from PDF filename (strips VL- prefix and date suffix) |

**Output format:** Structured Markdown with sections for ratings, valuation, per-share data tables, annual financial tables, quarterly tables, growth rates, and narrative.

---

### ValueLineMDParser.py

Library module that parses the Markdown files produced by `ValueLineExtract_pdfplumber.py` into structured Python dicts. Also works as a standalone script to print data summaries.

**Dependencies:** None (standard library only)

**Usage as module:**
```python
from ValueLineMDParser import parse_md_file, parse_value

data = parse_md_file('VL-MSFT-2026-07-31.md')
# data['ticker']       → 'MSFT'
# data['per_share']    → {'Revenue/sh': {'2020': 20.6, ...}, ...}
# data['growth_rates'] → {'Sales': {'Past 10 Yr': 12.0, ...}, ...}
```

**Usage as standalone:**
```bash
python3 ValueLineMDParser.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/VL-MSFT-2026-07-31.md
python3 ValueLineMDParser.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files            # summarize all files
```

**Key functions:**

| Function | Description |
|----------|-------------|
| `parse_md_file(filepath)` | Main parser — returns dict with all extracted fields |
| `parse_value(s)` | Converts VL string values to float (handles 'd' prefix, NMF, Nil, %) |
| `parse_table(lines)` | Parses Markdown table lines into list of row lists |

**Returned dict keys:**
`ticker`, `company`, `report_date`, `analyst`, `ratings`, `valuation`, `valuation_basis`, `total_return`, `growth_rates`, `per_share`, `annual_financial`, `quarterly_revenue_mill`, `quarterly_earnings_per_share`, `quarterly_dividends_paid`, `commentary`

---

### ValueLineProjections.py

Computes stock price projections from Value Line data using a Revenue × Margin × Multiple approach. All years are relative (derived from the report date), so the script works across different reporting periods without hardcoding.

**Dependencies:** `ValueLineMDParser`, `openpyxl` (for Excel output)

**Usage:**
```bash
# --- Report selection ---
python3 ValueLineProjections.py /path/to/MD-Files                          # newest report per ticker (default)
python3 ValueLineProjections.py /path/to/MD-Files --oldest                 # oldest report per ticker
python3 ValueLineProjections.py /path/to/MD-Files --prior                  # second-most-recent per ticker
python3 ValueLineProjections.py /path/to/MD-Files/VL-MSFT-2026-07-31.md   # single file

# --- Output control ---
python3 ValueLineProjections.py /path/to/MD-Files --no-csv                 # skip CSV output
python3 ValueLineProjections.py /path/to/MD-Files --excel                  # detailed Excel workbook
python3 ValueLineProjections.py /path/to/MD-Files --simplified             # simplified Low/Mid/High Excel
python3 ValueLineProjections.py /path/to/MD-Files --FullOutput             # all reports × all years (one row per report)

# --- Common combinations ---
python3 ValueLineProjections.py /path/to/MD-Files --prior --excel          # ← BEST for actuals comparison
python3 ValueLineProjections.py /path/to/MD-Files --oldest --simplified --no-csv
python3 ValueLineProjections.py /path/to/MD-Files --oldest --excel --excel-output ~/out.xlsx
python3 ValueLineProjections.py /path/to/MD-Files --FullOutput --FullOutput-output ~/out.xlsx
```

**Report selection flags:**

| Flag | Selects | Best used for |
|------|---------|---------------|
| *(default)* | Newest report per ticker | Current projections / simplified output |
| `--oldest` | Oldest report per ticker | Long-range backtesting |
| `--prior` | Second-most-recent per ticker | **Actuals comparison** — newest report becomes the actuals source |

> **Why `--prior` for actuals?** The `--excel` actuals section works by finding a report that is *newer* than the projection report. When you use the default (newest), there is nothing newer — so actuals are blank for almost all tickers. `--prior` selects the second-newest report as the projection, leaving the newest report available as actuals. Tickers with only one report fall back to newest automatically.

**Projection method — Revenue/sh × NPM × P/E (4×4 matrix, 16 projections per period):**
1. Extract **Revenue/sh** for Next Year (current+1) and Future Years (the `'XX-XX` column)
2. Compute **Net Profit Margin** variants:
   - 3yr, 5yr, 10yr historical averages (ending at current year)
   - **Projected NPM** from VL report (period-specific: next year's NPM for next year, future year's NPM for future years)
3. Calculate **EPS variants** = Revenue/sh × NPM → 4 EPS estimates per period
4. Compute **Avg Ann'l P/E Ratio** variants:
   - 3yr, 5yr, 10yr historical averages (ending at current year)
   - **Current year P/E** (single value from VL's per-share data grid)
5. Calculate **Projected Prices** = EPS × P/E → **16 combinations** per period (4 NPM × 4 P/E)

**NPM variant details:**
- `3yr`, `5yr`, `10yr` — historical averages of reported NPM ending at current year
- `proj` — VL's own projected NPM for the target year (period-specific: uses `proj_next` for next year period, `proj_future` for future years period)

**P/E variant details:**
- `3yr`, `5yr`, `10yr` — historical averages of Avg Ann'l P/E ending at current year
- `current` — the single current year P/E value from the per-share data grid

**Relative year handling:**
- **Current Year** — parsed from report date (e.g., "July 31, 2026" → 2026)
- **Next Year** — current + 1
- **Future Years** — auto-detected as the apostrophe-prefixed column (e.g., `'29-31`)
- **Historic lookback** — dynamically goes back 3, 5, or 10 years from current year; skips years with no data

**Example output (MSFT, report date July 2026):**
```
Revenue/sh 2027: 51.65       | Future ('29-31): 62.60
NPM:  3yr=36.7%  5yr=35.9%  10yr=32.9%  Proj(2027)=37.5%  Proj('29-31)=38.3%
P/E:  3yr=28.5   5yr=29.0   10yr=26.7   Current(2026)=22.4

Next Year prices:  $380 – $562  (16 variants)
Future prices:     $461 – $695  (16 variants)
VL's own 3-5yr:    $625 – $765
```

**Output formats:**

| Format | Flag | Description |
|--------|------|-------------|
| Console | (default) | Formatted table with all 16 projections per period |
| CSV | (default, `--no-csv` to skip) | Summary with timeliness/safety, avg low/high from bottom-3/top-3 of 16 prices |
| Excel | `--excel` | Detailed workbook with all projections + actuals comparison |
| Simplified | `--simplified` | Clean workbook with Low/Mid/High per ticker (see below) |
| Full Output | `--FullOutput` | One row per report per ticker, all years 2018–present, for trending/backtesting (see below) |

**Excel output (`--excel`):**

Generates a detailed `.xlsx` workbook (default: `ValueLine_Projections.xlsx` in target dir) with:
- One block per ticker, containing both Next Year and Future Years projections
- Each block shows: Sales/Share, NPM variants (4 values with sources), EPS (4 variants), PE variants (4 values with sources), all 16 projected prices with source labels, and Timeliness/Safety ratings
- **Actuals section** — automatically populated from the most recent VL report for the ticker, showing what actually happened for the projected year (Sales/Share, NPM, EPS, P/E, recent stock price)
- Formatted with column headers, blue fill on group headers, green fill on actuals section

The Excel format is designed for backtesting: compare projections from an older report against actuals from a newer report to evaluate forecast accuracy.

**Simplified output (`--simplified`):**

Generates `ValueLine_Simplified.xlsx` (or custom path via `--simplified-output`) with 3 sheets:

| Sheet | Content |
|-------|---------|
| Next Year | One row per ticker — see column layout below |
| Future Years | Same structure for the 3-5yr projection period |
| Methodology | Explains the formula and accuracy rationale |

**Column layout (one row per ticker, colour-coded column groups):**

| Group | Columns | Header colour |
|-------|---------|---------------|
| Stock Info & Projected Prices | Ticker, Rpt Date, Timeliness, Safety, Year, Rev/Sh, NPM%, EPS, Low $, Mid $, High $ | Dark blue |
| Report Price & Projected Returns | Rpt Price, Rpt Low%, Rpt Mid%, Rpt High% | Light blue |
| Live Price & Projected Returns | Live Price, Price Date, Live Low%, Live Mid%, Live High% | Light green |
| Actual Return | Actual Rtn (live vs report price) | Yellow |

- **Low/Mid/High $** are computed once and shared — they don't change with the price base
- **Rpt Low/Mid/High%** — projected return relative to the report price
- **Live Low/Mid/High%** — projected return relative to the local price file close
- **Price Date** — the date of the most recent close from the local `stockPrices` CSV files
- **Actual Rtn** — `(live price − report price) / report price`; green if positive, red if negative
- Live price columns are blank when no local price file exists for the ticker

**Live price source:** Reads from `~/TempData/Stocks/WebsiteDownloads/stockPrices/<TICKER>-multi-day.csv` (last row). No network call required — instant and repeatable across reruns.

**Simplified formula (data-driven from 850+ ticker backtesting study):**
```
EPS  = VL Revenue/sh forecast × VL NPM forecast
Low  = EPS × min(Current PE, 3yr Avg PE) × 0.85
Mid  = EPS × Current PE × 0.95
High = EPS × Current PE × 1.10
```

Rationale:
- Uses VL's revenue and NPM forecasts (proven accurate: 84% and 70% within ±10%)
- Current PE is the least-biased PE input (median overestimate only +5%)
- 0.95 mid-case corrects for the observed +5% median PE bias
- 0.85 low-case reflects PE compression (actual price < projected 67% of the time)
- 1.10 high-case allows for modest PE expansion
- Low case uses `min(Current PE, 3yr avg)` to anchor at the more conservative multiple

**When processing a directory:** Groups files by ticker and selects one report per ticker based on the mode flag (`--oldest` = first, `--prior` = second-newest, default = newest). Exception: `--FullOutput` always processes every report for every ticker regardless of selection mode.

**Full Output (`--FullOutput`):**

Generates `ValueLineDataAndProjections.xlsx` (or custom path via `--FullOutput-output`) with a single `Data` sheet containing **one row per report per ticker**, sorted by ticker then report date. Designed for trending analysis — you can see how VL's estimates evolve across multiple reports for the same stock, and compare projected vs actual values year over year.

| Group | Columns | Header colour |
|-------|---------|---------------|
| Stock Info | Ticker, Report Date, Timeliness, Safety, Rpt Price | Dark blue |
| Rev/Sh | 2018 … latest year + `'27-29`, `'28-30`, `'29-31` | Blue |
| NPM | same years (stored as decimal %) | Green |
| EPS | same years | Orange |
| PE | same years (raw reported P/E) | Red |
| PE Low | historical=raw PE; projected years=`min(curr,3yr)×0.85` | Purple |
| PE Mid | historical=raw PE; projected years=`curr×0.95` | Teal |
| PE High | historical=raw PE; projected years=`curr×1.10` | Green |
| Price Low | `=PE Low × EPS` (Excel formula) | Purple |
| Price Mid | `=PE Mid × EPS` (Excel formula) | Teal |
| Price High | `=PE High × EPS` (Excel formula) | Green |

Key behaviours:
- **Year columns are dynamic** — determined by scanning all reports first; any new year that appears in future reports is included automatically. Minimum year is 2018; data prior to that is excluded.
- **One row per report** (not deduplicated) — all 8,700+ reports across all tickers
- **Excel formulas** for Price Low/Mid/High — editing PE or EPS values recalculates prices live
- **~135 columns** (10 numeric years + 3 future labels × 10 groups + 5 fixed)
- Banks/insurance/REITs (~970 reports) are skipped — VL doesn't use Revenue/sh for those sectors

**Key functions:**

| Function                                         | Description                                                  |
| ------------------------------------------------ | ------------------------------------------------------------ |
| `get_live_price(ticker)`                         | Reads most recent close + date from local stockPrices CSV; returns `(price, date)` or `(None, None)` |
| `get_current_year(data)`                         | Derives current year from report date string                 |
| `get_future_year_key(years)`                     | Finds the `'XX-XX` column key in the years list              |
| `get_historic_years(current_year, n)`            | Returns year strings for the last n years                    |
| `compute_avg(data_dict, year_keys)`              | Averages non-None values for given year keys                 |
| `compute_projections(data)`                      | Full projection: Revenue/sh × NPM avg × P/E avg (4×4 matrix) |
| `compute_simplified_projections(data, proj)`     | Simplified Low/Mid/High using VL forecasts + PE adjustments  |
| `display_projections(data, projections)`         | Prints formatted projection matrix                           |
| `compute_csv_row(data, projections)`             | Computes summary CSV row (avg low/high from 16 prices)       |
| `write_csv(rows, output_path)`                   | Writes summary CSV file                                      |
| `write_excel(results, output_path, md_dir)`      | Writes detailed Excel workbook with projections + actuals    |
| `write_simplified_excel(results, output_path)`   | Writes simplified Low/Mid/High Excel workbook                |
| `write_template_excel(results, output_path)`     | Writes FullOutput Excel — one row per report, all years      |
| `find_most_recent_report(ticker, md_dir)`        | Finds the newest VL report for a ticker (for actuals)        |
| `get_actuals_from_report(filepath, target_year)` | Extracts actual values for a year from a VL report           |
| `process_file(filepath)`                         | End-to-end: parse → project → display                        |


**Accuracy analysis (based on 850+ tickers, projections vs actuals):**

A detailed accuracy study was performed comparing projections from older VL reports against actual values from newer reports. Results saved to `MD-Files/ValueLine_Projection_Accuracy_Analysis.md`. Key findings:

| Component | Best Method | Accuracy |
|-----------|-------------|----------|
| Sales/Share | VL Forecast | 84% within ±10%, median error 0% |
| NPM | VL Forecast | 70% within ±10% (2× better than 3yr avg) |
| P/E | Current Year | 50% within ±20% (best of bad options) |
| Price | Curr PE × VL NPM | 56% within ±20%, lowest MAE (46%) |

The best single projection formula: **Revenue/sh forecast × VL's NPM forecast × Current Year P/E**. Projections tend to be optimistic 67% of the time due to PE compression.

---

### ValueLineExtractToHTML.py

Reads a list of ticker symbols from a CSV file, finds the most recent Value Line MD file for each, extracts key sections, and writes a single Kindle/Fire-friendly HTML file for offline reading.

**Dependencies:** None (standard library only)

**Usage:**
```bash
python3 ValueLineExtractToHTML.py                                         # uses all defaults
python3 ValueLineExtractToHTML.py --csv ~/Scripts/Ticker-VL-junk.csv     # custom ticker list
python3 ValueLineExtractToHTML.py --md-dir ~/path/to/MD-Files             # custom MD directory
python3 ValueLineExtractToHTML.py --output ~/Documents/VL-Reading.html   # custom output path
```

**Defaults:**

| Argument | Default |
|----------|---------|
| `--csv` | `~/Scripts/Ticker-VL-junk.csv` |
| `--md-dir` | `~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files` |
| `--output` | `~/Scripts/VL-Kindle-Extract.html` |

**How it works:**
1. Loads ticker symbols from a CSV (handles `Ticker` header column or plain one-per-line format)
2. For each ticker, finds the most recent `VL-<TICKER>-YYYY-MM-DD.md` file by filename date
3. Extracts these sections from each MD file:
   - **Analyst Commentary** — the narrative/business description
   - **Chart Legend** — footnotes and chart annotation
   - **Price & Valuation** — recent price, targets, P/E, etc.
   - **Ratings & Rankings** — Timeliness, Safety, Financial Strength, etc.
4. Converts Markdown tables and bullet lists to HTML
5. Wraps everything in a styled HTML document with a clickable table of contents

**Output:** A single self-contained `.html` file with a 3-column TOC, per-ticker sections separated by page breaks, and CSS optimised for Kindle Fire / small screens.

**Key functions:**

| Function | Description |
|----------|-------------|
| `load_tickers(csv_path)` | Reads ticker list from CSV; handles header or plain-list format |
| `find_most_recent_md(ticker, md_dir)` | Returns Path to newest `VL-<ticker>-YYYY-MM-DD.md` |
| `extract_section(content, heading)` | Extracts text between two `##` headings |
| `markdown_table_to_html(md_text)` | Converts a Markdown table to an HTML `<table>` |
| `section_to_html(raw)` | Converts mixed Markdown (prose, bullets, tables) to HTML |
| `build_entry_html(ticker, md_file)` | Builds the full HTML block for one ticker |
| `build_html_document(entries, date)` | Wraps all entries in a complete styled HTML document |

---

### ValueLineExtractToCSV.py

**This is great...allows you see Rev/Shr, NPM, etc for each year across each report... which should allow 1) determine accuracy of the projections 2) look at how companies did year over year***

Extracts key data from all Value Line MD files into a single flat CSV — one row per report/ticker. Designed for trending analysis (graphing Timeliness, Sales/Sh, NPM, etc. over time across multiple reports per ticker).

**Dependencies:** `ValueLineMDParser`

**Usage:**
```bash
python3 ValueLineExtractToCSV.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/
python3 ValueLineExtractToCSV.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ --output ~/Documents/ValueLineData.csv
python3 ValueLineExtractToCSV.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/VL-DAL-2026-08-14.md   # single file
```

**Output:** `ValueLineExtract.csv` in the target directory (or custom path via `--output`)

**How it works:**
1. Finds all `VL-*.md` files in the target directory (or processes a single file)
2. Parses each with `ValueLineMDParser.parse_md_file()`
3. Extracts ~65 fields per report into a flat row
4. Sorts by Ticker then Report Date
5. Writes CSV with headers

**Key difference from other scripts:** Processes ALL reports (not just newest per ticker), since each report is its own record. This enables tracking how VL's estimates change over time for the same ticker.

**CSV columns (65 fields):**

| Group | Columns |
|-------|---------|
| Identity | Ticker, Report_Date, Analyst |
| Ratings | Timeliness, Safety, Technical, Financial_Strength, Beta, Price_Stability, Earnings_Predictability |
| Valuation | Recent_Price, VL_Proj_Price_High, VL_Proj_Price_Low, VL_Proj_High_Annl_Return, VL_Proj_Low_Annl_Return, Target_18Mo_Midpoint |
| Revenue/sh | Revenue_Sh_2025, Revenue_Sh_2026, Revenue_Sh_2027, Revenue_Sh_Future |
| NPM | NPM_2025, NPM_2026, NPM_2027, NPM_Future |
| EPS | EPS_2025, EPS_2026, EPS_2027, EPS_Future |
| P/E | PE_2025, PE_2026, PE_2027, PE_Future |
| Cash Flow/sh | CashFlow_Sh_2025, CashFlow_Sh_2026, CashFlow_Sh_2027, CashFlow_Sh_Future |
| Book Value | Book_Value_2025, Book_Value_2026, Book_Value_2027, Book_Value_Future |
| Dividends/sh | Dividends_Sh_2025, Dividends_Sh_2026, Dividends_Sh_2027 |
| ROE | ROE_2025, ROE_2026, ROE_2027, ROE_Future |
| ROC | ROC_2025, ROC_2026, ROC_2027, ROC_Future |
| Revenue ($mill) | Revenue_Mill_2025, Revenue_Mill_2026, Revenue_Mill_2027 |
| Operating Margin | Operating_Margin_2025, Operating_Margin_2026, Operating_Margin_2027 |
| Growth Rates | Growth_Sales_Past10/Past5/EstFuture, Growth_EPS_Past10/Past5/EstFuture, Growth_Dividends_Past10/Past5/EstFuture, Growth_BookValue_Past10/Past5/EstFuture |
| Total Return | Total_Return_1Yr, Total_Return_3Yr, Total_Return_5Yr |
| Meta | Future_Year_Label |

**Year handling:** Uses literal year columns (2025, 2026, 2027). If a report doesn't have data for a year (e.g., an older report without 2027), the cell is left blank. The "Future" column corresponds to VL's 3-5 year forecast (e.g., `'29-31`); the actual label is stored in `Future_Year_Label`.

**Key functions:**

| Function                        | Description                                              |
| ------------------------------- | -------------------------------------------------------- |
| `safe_get(d, *keys)`            | Safely traverse nested dict, returns None if key missing |
| `get_future_key(data, section)` | Finds the apostrophe-prefixed future year column         |
| `extract_row(data)`             | Extracts flat dict of ~65 fields from parsed VL data     |

---

### BuffettNewMethodologyUsingVL.py

Produces a CSV with rolling-average financial metrics for each stock, sourced from Value Line data. Replicates the output format of the ROIC.AI-based version but uses VL data.

**Dependencies:** `pandas`, `ValueLineMDParser`

**Usage:**
```bash
python3 BuffettNewMethodologyUsingVL.py /Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/        
# newest report per ticker
python3 BuffettNewMethodologyUsingVL.py /path/to/MD-Files/ --oldest  # oldest report per ticker
```

**Output:** `~/Documents/BuffettNewMethodologyStockAnalysis.csv`

**Computed metrics (rolling 10/5/3/1 year averages):**
- EPS averages
- ROE averages
- ROC (Return on Capital) averages
- ROIC averages (blank — not available from VL)
- P/E averages
- Outstanding shares change %
- EPS change %
- Debt payback years
- Retained earnings return over 10 years
- EPS CAGR over 10 years
- Projected EPS and stock price 10 years out

**Key functions:**

| Function | Description |
|----------|-------------|
| `get_historical_values(metric_dict, last_actual_year)` | Extracts sorted historical values |
| `avg_last_n(values_list, n)` | Computes average of last n values |
| `calculate_averages(values_list, field_name, periods)` | Rolling averages for multiple periods |
| `process_ticker(filepath)` | Full analysis for one ticker → dict of output columns |
| `select_files_per_ticker(md_files, mode)` | Groups by ticker, picks newest or oldest |

---

### BuffettNewMethodologyScoring.py

Scores each stock based on the CSV output from `BuffettNewMethodologyUsingVL.py`. Applies Buffett-style quality criteria.

**Dependencies:** `pandas`

**Usage:**
```bash
python3 BuffettNewMethodologyScoring.py
```

**Input:** `~/Documents/BuffettNewMethodologyStockAnalysis.csv`
**Output:** `~/Documents/BuffettNewMethodologyStockAnalysisSCORING.csv`

**Scoring criteria:**

| Score | What it measures | Logic |
|-------|-----------------|-------|
| `EPSAvgsScore` | EPS trend improving | +1 if 5yr > 10yr, +2 if 3yr > 5yr, +3 if 1yr > 3yr (max 6) |
| `ROEOver12PCTScore` | ROE above 12% | +4 if 10yr > 12%, +3 if 5yr, +2 if 3yr, +1 if 1yr (max 10) |
| `ROCOver20PCTScore` | ROC above 20% | +4 if 10yr > 20%, +3 if 5yr, +2 if 3yr, +1 if 1yr (max 10) |
| `DebtPaybackUnder5YrScore` | Debt payback < 5 years | +4 if 10yr < 5, +3 if 5yr, +2 if 3yr, +1 if 1yr (max 10) |
| `DebtPaybackYrOverYrScore` | Debt payback trending down | +1 if 5yr < 10yr, +2 if 3yr < 5yr, +3 if 1yr < 3yr (max 6) |

**Key functions:**

| Function | Description |
|----------|-------------|
| `scoreYearOverYearIncreasing(srsData, ...)` | Scores improving trend across periods |
| `scoreYearOverYearDecreasing(srsData, ...)` | Scores declining trend (good for debt) |
| `scoreOverThreshold(srsData, ..., threshold)` | Scores periods above a threshold |
| `scoreUnderThreshold(srsData, ..., threshold)` | Scores periods below a threshold |
| `main1(ticker, dfS)` | Computes all scores for one ticker |

---

### ValueLine_ROIC.py

Standalone script that extracts financial data directly from PDF binary streams (no pdfplumber) and calculates Return on Invested Capital (ROIC).

**Dependencies:** None (standard library only — uses `zlib` for PDF stream decompression)

**Usage:**
```bash
python3 ValueLine_ROIC.py /path/to/VL-MSFT.pdf
python3 ValueLine_ROIC.py /path/to/pdf_directory/
```

**Output:**
- `vl_roic_report.md` — Full ROIC report with tables
- `vl_roic_data.csv` — ROIC and VL ROTC by company and year

**ROIC formula:**
```
NOPAT = (Revenue × Operating Margin - Depreciation) × (1 - Tax Rate)
Invested Capital = Shareholders' Equity + Long-Term Debt
ROIC = NOPAT / Invested Capital
```

**Notes:**
- VL's "Operating Margin" is EBITDA-style (before D&A); script subtracts depreciation for GAAP OI
- Cash not available on VL one-pagers, so Invested Capital is NOT net of cash
- Compares calculated ROIC against VL's own Return on Total Capital (ROTC)

**Key functions:**
| Function | Description |
|----------|-------------|
| `extract_text_from_pdf(filepath)` | Decompresses PDF streams, extracts text fragments |
| `find_values_before_label(full_text, label, count)` | Finds numeric values around a label in VL layout |
| `extract_financial_data(full_text)` | Extracts all financial metrics from text |
| `calculate_roic(data, ...)` | Computes ROIC for each year, generates report |

---

---

## VL Screener & Backtest Toolkit

**Code:** `~/Scripts/ValueLineAnalysis/`  
**Full docs:** `ValueLine_Screener_and_Backtest_2026-08-30.md` · `ValueLineAnalysis-STRATEGY.md`

This is a separate Python project that consumes `ValueLineExtract.csv` (produced by `ValueLineExtractToCSV.py`) and turns it into a quantitative investment screen with live-price enrichment and a backtest of VL's early calls against realised prices.

### Quick start

```bash
# Activate venv (use either)
source ~/Scripts/venv/bin/activate                          # Scripts-root venv (Python 3.13)
source ~/Scripts/ValueLineAnalysis/.venv/bin/activate       # project venv (Python 3.14)

cd ~/Scripts/ValueLineAnalysis

# Screen: top 25 by composite score, writes output/vl_shortlist.csv
python screener.py

# Common filters
python screener.py --min-safety 2 --min-fin B++ --min-return 12
python screener.py --min-predictability 90 --min-safety 2 --min-fin A
python screener.py --with-revisions --live          # + estimate upgrades + fresh prices
python screener.py --ticker MSFT                    # deep dive: full VL history + trend

# Backtest (uses cached prices; add refresh=True arg to re-download)
python -m vlkit.backtest
```

### Module map
 see [[ValueLine_Screener_and_Backtest_2026-08-30]] and [[ValueLineAnalysis-STRATEGY]]

| Module                                          | Purpose                                                       |
| ----------------------------------------------- | ------------------------------------------------------------- |
| `screener.py`                                   | CLI entry point — filters, ranks, writes CSV                  |
| `vlkit/config.py`                               | Paths (`VL_DATA_DIR`), grade→score maps, numeric column list  |
| `vlkit/loader.py`                               | Parses CSV; `load_latest()` (1 row/ticker) · `load_history()` |
| `vlkit/scoring.py`                              | Composite factor model — edit `WEIGHTS` dict to retune        |
| `vlkit/trendstrendstrendstrendstrendstrends.py` | Estimate-revision momentum for multi-report tickers           |
| `vlkit/enrich.py`                               | yfinance live prices + recomputed forward returns (cached)    |
| `vlkit/backtest.py`                             | Backtest earliest VL calls vs realised yfinance prices        |

### Composite scoring model

```
Score = 0.35 × Predictability  (VL Earnings Predictability 0-100)  ← TOP WEIGHT
      + 0.25 × Appreciation    (VL 3-5yr projected annual return)
      + 0.15 × Quality         (Safety rank + Financial Strength)
      + 0.10 × Timeliness      (VL Timeliness rank, 1=best)
      + 0.10 × Growth          (est. future EPS growth + ROE)
      + 0.05 × Income          (forward dividend yield)
```

Weights are in `vlkit/scoring.py` (`WEIGHTS` dict) and are easy to retune.

### screener.py flags

| Flag | Description |
|------|-------------|
| `--top N` | Names to display (default 25) |
| `--live` | Pull live prices via yfinance; recompute returns |
| `--refresh` | Ignore live-price cache |
| `--with-revisions` | Blend estimate-revision momentum into rank |
| `--min-predictability N` | Min VL Earnings Predictability (0–100) |
| `--min-safety N` | Max Safety rank (1 = safest; e.g. `2` → Safety 1 or 2 only) |
| `--max-timeliness N` | Max Timeliness rank (1 = best) |
| `--min-fin GRADE` | Min Financial Strength grade (e.g. `B++`, `A`) |
| `--min-reports N` | Min number of VL reports covering the name |
| `--min-return N` | Min VL projected 3–5yr annual return (%, mid) |
| `--ticker SYMBOL` | Deep dive: full VL history + revision trend for one ticker |
| `--out PATH` | Output CSV path (default `output/vl_shortlist.csv`) |

### Outputs

| File | Description |
|------|-------------|
| `output/vl_shortlist.csv` | Full ranked universe (written every screener run) |
| `output/backtest_results.csv` | Per-ticker: entry price, latest price, realised return, VL signals |
| `output/backtest_prices.csv` | Cached yfinance daily price history (~15 MB) |
| `output/live_prices.csv` | Cached latest close per ticker |

### Backtest results summary (Jan 2025 → Aug 2026, 1,104 tickers)

**Timeliness works — clean monotonic ladder:**

| VL Timeliness (1=best) | Avg realised return | # names |
|------------------------|--------------------:|--------:|
| **1** | **+43.3%** | 36 |
| 2 | +24.6% | 269 |
| 3 | +20.4% | 538 |
| 4 | +18.5% | 194 |
| 5 | +13.1% | 35 |

- VL projected ~11–12% annualised; stocks delivered ~23.6% annualised (strong bull market window).
- **Predictability** is a risk/quality gate, not a return maximiser — high-predictability names lagged in this bull run. Use as a hard filter (`--min-predictability 70`), not the primary ranking signal.
- **Estimate-revision momentum** (`--with-revisions`) adds value for the ~1,000 well-covered names.
- Notable Timeliness-1 winners: FIX +290%, CLS +211%, CAT +124%, THC +111%, IBKR +110%.

> One ~1-year bull-market window. Encouraging, but test across a full cycle before sizing real money to it. **Not investment advice.**



## Typical Workflow

```bash
# 1. Download latest reports
python3 downloadBPLValueLinePDFs.py newest

# 1-alt. Download reports for all tickers on the Value Line Recent Commentary page
python3 downloadBPLValueLinePDFs.py --source recent-commentary newest

# 2. Extract to Markdown
python3 ValueLineExtract_pdfplumber.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/

# 3. Rebuild the flat CSV (feeds both Projections and the Screener)
python3 ValueLineExtractToCSV.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/

# 4a. Compute price projections (optional — console output / Excel)
python3 ValueLineProjections.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/

# 4a-alt. Projections with actuals comparison (use --prior so newest report = actuals source)
python3 ValueLineProjections.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ --prior --excel

# 4a-alt2. Full output for trending/backtesting (all reports × all years)
python3 ValueLineProjections.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ --FullOutput --no-csv

# 4b. Build Kindle-friendly HTML for offline reading (uses Ticker-VL-junk.csv)
python3 ValueLineExtractToHTML.py

# 4c. Buffett-style rolling averages + scoring
python3 BuffettNewMethodologyUsingVL.py ~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/
python3 BuffettNewMethodologyScoring.py

# 4d. VL Screener (uses ValueLineExtract.csv produced in step 3)
source ~/Scripts/venv/bin/activate
cd ~/Scripts/ValueLineAnalysis
python screener.py --min-safety 3 --min-fin B++ --with-revisions --live
```

## Shared Dependencies

- **plwFunctions** (`plwFunctions.py`) — Utility module providing `getConfig()` and `getTickers()` for loading ticker lists from config/CSV files.
- **ValueLineMDParser** — Used as an import by `ValueLineProjections.py` and `BuffettNewMethodologyUsingVL.py`.
- **openpyxl** — Required for Excel export in `ValueLineProjections.py`. Install: `pip3 install openpyxl`

---

## Generated Analysis Files

**NOTE** - The VL Screener (`screener.py --live`) still requires the venv for yfinance. `ValueLineProjections.py` reads live prices from the local `stockPrices` CSV files and does not require the venv or network access.

| File | Location | Description |
|------|----------|-------------|
| `ValueLineExtract.csv` | `MD-Files/` | Flat CSV: one row per report/ticker with ~65 fields (ratings, per-share data, financials, growth rates) |
| `ValueLineProjections.csv` | `MD-Files/` | Summary CSV: ticker, timeliness, safety, avg low/high price from bottom-3/top-3 of 16 projections |
| `ValueLine_Projections.xlsx` | `MD-Files/` | Detailed Excel: all 16 projections per ticker + actuals comparison + timeliness/safety ratings |
| `ValueLine_Simplified.xlsx` | `MD-Files/` | Simplified Excel: Low/Mid/High price per ticker + timeliness/safety ratings |
| `ValueLineDataAndProjections.xlsx` | `MD-Files/` | Full Output Excel: one row per report per ticker, all years 2018+, Rev/Sh · NPM · EPS · PE variants · calculated prices |
| `ValueLine_Projection_Accuracy_Analysis.md` | `MD-Files/` | Statistical analysis of VL projection accuracy (see below) |

---

## Projection Accuracy Study (August 2026)

A backtesting study was performed using 850+ tickers that had both an older VL report (used for projections) and a newer VL report (used for actuals). The analysis compared Next Year projections against what actually happened.

**Key findings (see full report in `ValueLine_Projection_Accuracy_Analysis.md`):**

### VL's Strengths
- **Sales/Share forecasting** — 84% within ±10%, essentially zero bias
- **NPM forecasting** — 70% within ±10%, roughly 2× better than any historical average method
- **The 16-projection range** captures actual price 62% of the time

### VL's Weaknesses
- **P/E is unpredictable** — even the best method (current year PE) has 32% MAE
- **Systematic optimistic bias** — projections overestimate price 67% of the time due to PE compression
- **Historical PE averages are worse** than simply using the current year's PE

### Best Projection Formula
The single most accurate projection: **VL Revenue/sh × VL NPM forecast × Current Year P/E**
- Lowest MAE (46%), highest ±20% accuracy (56%)
- Most often the closest single estimate (16.5% of the time)

### Error Source Breakdown
- Revenue forecasting contributes ~9.6% of EPS error
- NPM forecasting contributes ~13.6% of EPS error
- P/E uncertainty adds ~32% on top → **P/E is the dominant error source**

### Practical Guidance
1. Trust VL's revenue and NPM forecasts — they beat naive averages significantly
2. Use Current Year PE as primary multiple (lower bias than historical averages)
3. For conservative estimates, lean toward projections using Current PE
4. Treat the bottom third of the 16-projection range as more realistic
5. The full range works as a sanity-check band, not a precise target
