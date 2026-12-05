---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line PDF Scripts

Two scripts for automating Value Line research: one downloads PDFs from the BPL library portal, the other extracts key data from those PDFs into a CSV.

---

## Prerequisites

```bash
cd ~/Scripts
source venv/bin/activate
pip install playwright requests pdfplumber pandas
playwright install chromium
```

Dependencies used:
- **playwright** — browser automation for login and page navigation
- **requests** — HTTP download of PDF files
- **pdfplumber** — PDF text and coordinate extraction
- **pandas** — CSV output

---

## Script 1: downloadBPLValueLinePDFs.py

Downloads the most recent Value Line PDF report for each ticker in your holdings list from the Boston Public Library's Value Line subscription via ezproxy.

### How it works

1. Launches a visible Chromium browser (headless=False)
2. Logs in to `login.ezproxy.bpl.org` using your BPL card credentials
3. For each ticker, navigates to the Value Line research page
4. Finds the most recent PDF report link (`a.defaultLink`)
5. Downloads the PDF via `requests` using the authenticated browser session cookies
6. Waits 5 seconds between tickers to avoid hammering the server
7. Saves files as `VL-{TICKER}.pdf` in a dated folder

### Configuration

Edit these constants at the top of the script:

| Constant         | Description                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------- |
| `BPL_USER`       | BPL library card number                                                                   |
| `BPL_PASS`       | BPL PIN                                                                                   |
| `save_directory` | Output folder (defaults to `~/TempData/Stocks/Website/Downloads/VauleLine/Date-YYYY-MM/`) |

Tickers are loaded from your standard holdings CSV via `plwFunctions.getConfig()` → `FileNames.holdingsList`.

### Running

```bash
python downloadBPLValueLinePDFs.py
```

The browser window will open so you can watch the login and navigation happen. Output files are named `VL-AAPL.pdf`, `VL-AMZN.pdf`, etc.

### Sample output

```
Loaded 10 tickers: ['AAPL', 'AMZN', 'NVDA', ...]

Logging in to BPL...
Login complete.

Processing AAPL...
  [AAPL] Navigating to https://research-valueline-com.ezproxy.bpl.org/...
  [AAPL] Report URL: https://research-valueline-com.ezproxy.bpl.org/secure/api/report?documentID=...
  [AAPL] Saved → /Users/paulwinter/Downloads/temp/Date-2026-08-15/VL-AAPL.pdf (74 KB)

  Waiting 5 seconds before next ticker...

==================================================
Done. 10/10 PDFs downloaded.
Saved to: /Users/paulwinter/Downloads/temp/Date-2026-08-15/
```

### Notes

- Ad tracking cookies (AdRoll `anj` cookie) are stripped before the download request — these contain special characters that trigger ASP.NET's request validation and cause a 500 error
- The `documentID` query parameter is the only one sent to the API — extra params like `&format=PDF&symbol=X` also cause 500 errors
- If a ticker fails, it's logged and the script continues with the next one

---

## Script 2: extractValueLinePDF.py

Extracts 35 data fields from Value Line PDF reports and writes them to a CSV. Can process a single PDF or an entire folder.

### How it works

1. Uses `pdfplumber` to extract raw text from the PDF
2. Most fields are extracted via regex against the concatenated text
3. The **Safety rank** requires coordinate-based extraction (it's rendered as a floating graphical element in the PDF, not in normal text flow) — uses `extract_words()` with x/y position filtering
4. Outputs one row per PDF to a CSV

### Running

**Single PDF** (prints to console):
```bash
python extractValueLinePDF.py ~/Downloads/temp/Date-2026-08-15/VL-AMZN.pdf
```

**Entire folder** (writes CSV):
```bash
python extractValueLinePDF.py ~/Downloads/temp/Date-2026-08-15/
```

**Custom output path:**
```bash
python extractValueLinePDF.py ~/Downloads/temp/Date-2026-08-15/ ~/Desktop/my-output.csv
```

The CSV is saved as `ValueLine-Extract-YYYY-MM-DD.csv` in the same folder as the PDFs by default.

### Fields extracted

| Field | Description |
|---|---|
| Ticker | Exchange ticker symbol (e.g. AMZN) |
| Company | Company name |
| Report Date | Date the report was published |
| Recent Price | Stock price at time of report |
| Trailing P/E | Trailing 12-month P/E ratio |
| Relative P/E | P/E relative to market median |
| Dividend | Current annual dividend (or Nil) |
| Timeliness | Value Line Timeliness rank (1–5) |
| Safety | Value Line Safety rank (1–5) |
| Technical | Value Line Technical rank (1–5) |
| Beta | Beta coefficient |
| 18M Target Low | 18-month target price range low |
| 18M Target High | 18-month target price range high |
| 18M Target Mid | 18-month target price midpoint |
| 18M Target % to Mid | % upside/downside to midpoint |
| Proj High Price | 3-5 year high price projection |
| Proj High Gain | % gain at high projection |
| Proj High Ann Return | Annualized return at high projection |
| Proj Low Price | 3-5 year low price projection |
| Proj Low Gain | % gain at low projection |
| Proj Low Ann Return | Annualized return at low projection |
| Revenue Growth 10yr | Revenue annual growth rate, past 10 years |
| Revenue Growth 5yr | Revenue annual growth rate, past 5 years |
| Revenue Growth Est | Revenue annual growth rate, estimated 3-5yr |
| Cash Flow Growth 10yr | Cash flow annual growth rate, past 10 years |
| Cash Flow Growth 5yr | Cash flow annual growth rate, past 5 years |
| Cash Flow Growth Est | Cash flow annual growth rate, estimated 3-5yr |
| EPS Growth 10yr | Earnings per share growth, past 10 years |
| EPS Growth 5yr | Earnings per share growth, past 5 years |
| EPS Growth Est | Earnings per share growth, estimated 3-5yr |
| Dividend Growth 10yr | Dividend growth rate, past 10 years |
| Dividend Growth 5yr | Dividend growth rate, past 5 years |
| Dividend Growth Est | Dividend growth rate, estimated 3-5yr |
| Book Value Growth 10yr | Book value per share growth, past 10 years |
| Book Value Growth 5yr | Book value per share growth, past 5 years |
| Book Value Growth Est | Book value per share growth, estimated 3-5yr |
| Financial Strength | Value Line Financial Strength rating (C to A++) |
| Price Stability | Price Stability score (5–100) |
| Price Growth Persistence | Price Growth Persistence score (5–100) |
| Earnings Predictability | Earnings Predictability score (5–100) |

Values that cannot be found are returned as `N/A`. Dashes (`--`) indicate the metric is not applicable (e.g. dividends for non-dividend-paying stocks).

---

## Full Workflow

```bash
cd ~/Scripts
source venv/bin/activate

# Step 1: Download PDFs
python downloadBPLValueLinePDFs.py

# Step 2: Extract data to CSV
python extractValueLinePDF.py ~/Downloads/temp/Date-$(date +%Y-%m-%d)/
```

The resulting CSV will be at:
```
~/Downloads/temp/Date-YYYY-MM-DD/ValueLine-Extract-YYYY-MM-DD.csv
```
