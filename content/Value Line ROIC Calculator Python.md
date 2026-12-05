---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line ROIC Calculator

A Python script that extracts financial data from Value Line one-page PDF reports and calculates Return on Invested Capital (ROIC).

## Requirements

- Python 3.6+
- No external dependencies (uses only standard library: `zlib`, `re`, `csv`, `os`, `glob`, `sys`, `io`)

## Usage

```bash
# Process all PDFs in a directory
python ValueLine_ROIC.py "C:\tmp\ValueLine"

# Process a single PDF
python ValueLine_ROIC.py "C:\tmp\ValueLine\VL-NOW.pdf"
```

## Input

Place Value Line PDF files in a directory. The script expects filenames in the format:

```
VL-<TICKER>.pdf
```

Examples: `VL-MSFT.pdf`, `VL-NOW.pdf`, `VL-NVDA.pdf`

The ticker symbol is derived from the filename by stripping the `VL-` prefix.

## Output

The script produces three outputs:

| Output | Description |
|--------|-------------|
| Console | Full report printed to terminal |
| `vl_roic_report.md` | Markdown file with full report (same directory as input) |
| `vl_roic_data.csv` | CSV with ROIC & VL ROTC pivoted by company and year |

### CSV Format

```csv
Ticker,Company,Metric,2024,2025,2026,2027,'29-31
MSFT,Microsoft Corp.,ROIC,28.7%,27.6%,27.7%,25.0%,23.3%
MSFT,Microsoft Corp.,VL ROTC,28.8%,26.9%,26.0%,23.0%,21.0%
```

## Calculations

### ROIC Formula

```
ROIC = NOPAT / Invested Capital
```

Where:

- **NOPAT** (Net Operating Profit After Tax) = Operating Income × (1 − Tax Rate)
- **Invested Capital** = Shareholders' Equity + Long-Term Debt

### Deriving Operating Income from Value Line Data

Value Line's reported "Operating Margin" is an **EBITDA-style margin** — it represents operating income *before* Depreciation & Amortization. This was confirmed by cross-referencing with GAAP filings:

```
VL "Operating Income" = Revenue × VL Operating Margin
                      = GAAP Operating Income + Depreciation

Therefore:
GAAP Operating Income = (Revenue × VL Operating Margin) − Depreciation
```

**Proof (ServiceNow 2024):**
- Revenue × VL Op Margin: $10,984M × 17.6% = $1,933M
- Minus Depreciation: $1,933M − $564M = $1,369M
- GAAP Operating Income (Yahoo Finance): $1,360M ✓ (within rounding)

### Full Calculation Steps

```
1. Operating Income = Revenue × Operating Margin − Depreciation
2. NOPAT = Operating Income × (1 − Income Tax Rate)
3. Invested Capital = Shareholders' Equity + Long-Term Debt
4. ROIC = NOPAT / Invested Capital × 100
```

### What About Cash?

Value Line one-pagers do not include a cash & equivalents balance sheet line item. The "correct" ROIC formula would subtract excess cash from Invested Capital:

```
Invested Capital (ideal) = Equity + LT Debt − Cash
```

**For cross-company comparison using VL data only, omitting cash is acceptable** because:

1. The bias is consistent — every company's ROIC is slightly understated
2. Relative rankings remain valid
3. Cash-heavy companies get mildly penalized, which is actually conservative

If precision matters (e.g., two companies are close), pull cash from Yahoo Finance or SEC filings.

### Comparison to Value Line's "Return on Total Capital"

Value Line publishes its own "Return on Total Cap'l" metric. Their formula differs slightly:

```
VL ROTC = (Net Profit + ½ Long-Term Interest) / (Equity + LT Debt)
```

Our ROIC uses operating income (before interest), so it runs ~1-3% higher than VL's figure. Both are shown in the output for comparison.

## Data Extraction

The script reads PDF streams directly (no external PDF library needed) by:

1. Finding compressed streams in the PDF binary
2. Decompressing with zlib
3. Extracting text from PDF text objects (parenthesized strings)
4. Parsing the Value Line layout where data values appear **before** their labels and projections appear **after**

### Extracted Metrics

| Metric | VL Label | Unit |
|--------|----------|------|
| Revenue | `Revenues ($mill)` or `Sales ($mill)` | $M |
| Operating Margin | `Operating Margin` | % (EBITDA-style) |
| Depreciation | `Depreciation ($mill)` | $M |
| Income Tax Rate | `Income Tax Rate` | % |
| Long-Term Debt | `Long-Term Debt ($mill)` | $M |
| Shareholders' Equity | `Shr. Equity ($mill)` | $M |
| VL Return on Total Capital | `Return on Total Cap'l` | % |

## Limitations

- PDF text extraction is heuristic-based; some VL PDFs with unusual formatting may not parse correctly
- The ticker is derived from the filename, not the PDF content
- Cash is not subtracted from invested capital (not available in VL)
- Companies with negative equity or "NMF" (Not Meaningful) values will show as "Insufficient data"
- Value Line's Operating Margin includes D&A — this script accounts for that, but it's a common gotcha
