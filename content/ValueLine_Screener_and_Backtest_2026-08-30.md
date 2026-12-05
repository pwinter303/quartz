---
title: Value Line Screener & Backtest
date: 2026-08-30
updated: 2026-09-05
tags:
- investing
- valueline
- python
- backtest
- yfinance
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line Screener & Backtest — Summary (2026-08-30)

Built a Python toolkit that turns the Value Line extracts into an investment
screen **and backtests whether Value Line's early calls actually worked** using
real prices from yfinance.

- **Data:** `~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/`
  - `ValueLineExtract.csv` — 2,926 analyst-report rows, 73 columns, **1,304 tickers**
  - 3,866 raw markdown reports (rich narrative + full history tables)
  - Report dates span **Jan 2025 → Aug 2026** (most tickers have 2 reports; ~71 have 6–7)
- **Code:** `/Users/paulwinter/Scripts/ValueLineAnalysis/`
- **See also:** `ValueLineAnalysis-STRATEGY.md` for full strategy write-up.

---

## Quick-start: how to run the scripts

There are **two VENVs** in play — make sure you use the right one.

| VENV | Python | Location | Purpose |
|------|--------|----------|---------|
| `.venv` (project) | 3.14 | `~/Scripts/ValueLineAnalysis/.venv/` | Ships with this project; packages already installed |
| `venv` (Scripts root) | 3.13 | `~/Scripts/venv/` | General-purpose Scripts venv |

**The ValueLineAnalysis project has its own `.venv` inside the project folder.**
Both should work (packages were installed in `.venv`); use whichever you prefer.
Paul's preference: use the Scripts-root `venv`.

### Step 1 — Activate the VENV

From any starting directory:

```bash
# Option A: use the Scripts-root venv (Paul's preference)
source ~/Scripts/venv/bin/activate

# Option B: use the project-local venv
source ~/Scripts/ValueLineAnalysis/.venv/bin/activate
```

Your prompt will change to show `(venv)` or `(.venv)` when active.

To deactivate when done: `deactivate`

### Step 2 — Navigate to the project directory

```bash
cd ~/Scripts/ValueLineAnalysis
```

> **Note:** The data is read from a hardcoded path:
> `/Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ValueLineExtract.csv`
> You can override this with the environment variable `VL_DATA_DIR` if needed:
> `export VL_DATA_DIR="/path/to/your/MD-Files"`
> The input data set is created by the script: ValueLineExtractToCSV.py  See:[[ValueLineAnalysisPipeline]]

### Step 3 — Run the scripts

#### The main screener (`screener.py`)

```bash
# Basic run: score all names, show top 25, write output/vl_shortlist.csv
python screener.py

# Show more names
python screener.py --top 50

# Filter by quality gates
python screener.py --min-safety 2 --min-fin B++ --min-return 12

# Add strict quality: Safety ≤2, Financial Strength ≥ A, Predictability ≥ 90
python screener.py --min-predictability 90 --min-safety 2 --min-fin A

# Reward names where VL has been raising estimates (multi-report tickers)
python screener.py --with-revisions

# Pull live prices and recompute projected returns at today's price
python screener.py --live

# Force a fresh live price download (ignore cache)
python screener.py --live --refresh

# Kitchen-sink: quality filter + revisions + live prices
python screener.py --min-safety 3 --min-fin B++ --with-revisions --live

# Deep dive on a single ticker (shows full VL history + revision trend)
python screener.py --ticker MSFT
python screener.py --ticker AAPL

# Save output to a custom CSV
python screener.py --out ~/Desktop/my_screen.csv
```

**All flags for `screener.py`:**

| Flag                     | Type  | Description                                                             |
| ------------------------ | ----- | ----------------------------------------------------------------------- |
| `--top N`                | int   | Number of names to display (default: 25)                                |
| `--live`                 | flag  | Pull live prices via yfinance; recompute returns                        |
| `--refresh`              | flag  | Ignore the live-price cache; re-download                                |
| `--with-revisions`       | flag  | Blend estimate-revision momentum into the rank                          |
| `--min-predictability N` | float | Min VL Earnings Predictability (0–100)                                  |
| `--min-safety N`         | int   | Max Safety rank (1 = safest; e.g. `--min-safety 2` means Safety 1 or 2) |
| `--max-timeliness N`     | int   | Max Timeliness rank (1 = best)                                          |
| `--min-fin GRADE`        | str   | Min Financial Strength grade (e.g. `B++`, `A`, `A+`)                    |
| `--min-reports N`        | int   | Min number of VL reports covering the name                              |
| `--min-return N`         | float | Min VL projected 3–5yr annual return (mid, %)                           |
| `--ticker SYMBOL`        | str   | Deep dive: show full VL history for one ticker                          |
| `--out PATH`             | str   | Output CSV path (default: `output/vl_shortlist.csv`)                    |

#### The backtest (`vlkit/backtest.py`)

This runs as a module (not a script) because it lives in the `vlkit` package:

```bash
# Run from ~/Scripts/ValueLineAnalysis with VENV active
python -m vlkit.backtest

# Force a fresh price download (takes several minutes for ~1,300 tickers)
# Edit backtest.py and pass refresh=True, or:
python -c "from vlkit.backtest import run_backtest, summarise; bt = run_backtest(refresh=True); s = summarise(bt); print(s)"
```

Output:
- Prints signal-efficacy stats to the terminal (Timeliness ranking, quintile analysis, Spearman correlation)
- Writes `output/backtest_results.csv` — per-ticker detail

#### Other modules (run standalone for quick checks)

```bash
# List all tickers and their most recent report
python -m vlkit.loader

# Show top 20 by composite score (no filters)
python -m vlkit.scoring

# Show estimate-revision momentum for well-covered names (≥6 reports)
# HANDY for finding top 15 trending in the right direction and those that arent
python -m vlkit.trends

# Show top 25 enriched with live prices
python -m vlkit.enrich
```

### Outputs

All output files land in `~/Scripts/ValueLineAnalysis/output/`:

| File | Contents |
|------|---------|
| `vl_shortlist.csv` | Full ranked universe (written every screener run) |
| `backtest_results.csv` | Per-ticker: entry price, latest price, realised return, VL signal |
| `backtest_prices.csv` | Cached daily price history from yfinance (~15 MB) |
| `live_prices.csv` | Cached latest close per ticker |

---

## The headline experiment: does Value Line predict returns?

**Method (exactly what you asked for):**
1. Take each ticker's **earliest** Value Line report (mostly early-mid 2025).
2. Record what VL projected then — Timeliness rank, 3‑5yr targets, projected
   annual return, Earnings Predictability, and the composite score.
3. Pull actual daily prices from **yfinance** from the report date to today.
4. Measure realised return over the holding period (avg **0.92 years**) and see
   which VL signals actually sorted the winners from the losers.

**Backtest universe:** 1,104 tickers with usable prices.

### Result 1 — Timeliness works. Cleanly. ✅
Average realised return grouped by the Timeliness rank recorded on the *early* report:

| Timeliness (1=best) | Avg realised return | # names |
| ------------------- | -------------------: | ------: |
| **1** | **+43.3%** | 36 |
| 2 | +24.6% | 269 |
| 3 | +20.4% | 538 |
| 4 | +18.5% | 194 |
| 5 | +13.1% | 35 |

A perfect monotonic ladder — the higher VL's Timeliness rank on the early
report, the better the stock actually did. This held on an annualised basis too
(rank‑1 = +28% annualised vs rank‑5 = +18%). **Timeliness is the signal to lean on.**

### Result 2 — Value Line's price projections were conservative
- VL projected on average **~11–12%** annualised.
- Stocks actually delivered **~23.6%** annualised.
- **54%** of stocks beat VL's projected annualised return.

Caveat: this window (mid‑2025 → mid‑2026) was a strong bull market (avg
+21.4%), so beating conservative targets was easier than normal. The *ranking*
matters more than the absolute hit rate.

### Result 3 — "Predictability first" lagged in this bull run ⚠️
You asked to weight **Earnings Predictability** as the top factor. In a rising
market it worked *against* raw returns:

| Earnings Predictability | Avg realised return |
| ----------------------- | -------------------: |
| 0–25 (erratic) | +24.1% |
| 25–50 | +25.4% |
| 50–75 | +26.6% |
| **75–100 (steadiest)** | **+12.4%** |

Interpretation: predictability is a **risk-reduction / drawdown-protection**
tilt, not a return-maximiser. The steadiest earners (utilities, staples,
mature tech) trailed the more cyclical names in a risk-on year. Keep it as a
*quality gate*, but know it costs upside in bull markets. The composite (which
now over-weights predictability) had a rank correlation of only **−0.09** with
realised returns this window — i.e. it selected for safety, not for return.

### Notable winners the early signal caught
Top Timeliness‑1 names from early‑2025 reports and their realised returns:
FIX **+290%**, CLS **+211%**, CAT **+124%**, THC **+111%**, IBKR **+110%**,
JBL **+108%**, EME **+98%**, GM **+85%**.
(FIX is the same name whose VL 3‑5yr EPS estimate was raised from ~$23 → $85 across
its reports — Timeliness *and* estimate-revision momentum both flagged it early.)

---

## How to use the data to invest (practical takeaways)
1. **Lead with Timeliness** (rank 1–2). It's the empirically strongest sorter here.
2. **Use Earnings Predictability as a gate, not the driver** — filter to it when you
   want lower volatility, but don't expect it to maximise return in bull markets.
3. **Recompute returns at today's price** (`--live`): VL's projected return was struck
   at the report price; after a stock moves, the real opportunity changes
   (e.g. APP fell 25% post-report → implied return rose from 26% → 36%).
4. **Watch estimate-revision momentum** on multi-report names — VL repeatedly
   raising EPS/targets tends to persist (FIX, CLS, STRL).
5. Value Line's targets are conservative — treat them as a floor, and diversify.

---

## File map

```
~/Scripts/ValueLineAnalysis/
├── screener.py             ← Main CLI entry point (run this)
├── requirements.txt        ← numpy, pandas, yfinance (already installed in .venv)
├── .venv/                  ← Project-local Python 3.14 venv (packages installed)
├── output/
│   ├── vl_shortlist.csv        ← Written by every screener run
│   ├── backtest_results.csv    ← Per-ticker backtest detail
│   ├── backtest_prices.csv     ← Cached yfinance daily prices (~15 MB)
│   └── live_prices.csv         ← Cached latest closes
└── vlkit/                  ← Internal library (do not run directly except as -m)
    ├── __init__.py
    ├── config.py           ← Paths, grade→score maps, numeric column list
    ├── loader.py           ← CSV parser; load_latest() and load_history()
    ├── scoring.py          ← Composite factor model
    ├── trends.py           ← Estimate-revision momentum
    ├── enrich.py           ← yfinance live prices + recomputed returns
    └── backtest.py         ← Backtest of early VL calls vs realised prices

~/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/
├── ValueLineExtract.csv    ← Source data (read by all scripts)
└── *.md                    ← Raw per-report markdown files (narrative + history)
```

