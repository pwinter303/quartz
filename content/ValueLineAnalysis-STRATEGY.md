---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line Investment Toolkit — Strategy & Usage

This toolkit turns your Value Line extracts into a repeatable, quantitative
stock screen. It reads `ValueLineExtract.csv` (2,926 analyst-report rows across
1,304 tickers) plus the raw per-report markdown files, ranks the universe, and
optionally refreshes the picture with live market prices.

**See also:** [[ValueLine_Screener_and_Backtest_2026-08-30]] for the backtest
results and quick-start run instructions.

---

## 1. What's actually in the data (and why it matters)

Each Value Line report is a dense, forward-looking judgment. The columns that
carry the most investment signal:

| Field                                       | Meaning                                                           | How we use it                   |
| ------------------------------------------- | ----------------------------------------------------------------- | ------------------------------- |
| `Earnings_Predictability` (0-100, 100 best) | How **reliably** the company hits its earnings                    | **Top-weighted factor**         |
| `VL_Proj_High/Low_Annl_Return`              | VL's projected **3-5 year annualized return** at the report price | Primary "expected return" input |
| `Timeliness` (1-5, 1 best)                  | VL's proprietary **6-12 month relative-price** rank               | Short-term momentum tilt        |
| `Safety` (1-5, 1 best)                      | Risk / volatility rank                                            | Quality gate                    |
| `Financial_Strength` (C..A++)               | Balance-sheet grade                                               | Quality gate                    |
| `Growth_EPS_EstFuture`, `ROE_Future`        | Forward growth & profitability                                    | Growth factor                   |
| `Target_18Mo_Midpoint`                      | 18-month price target                                             | Near-term upside check          |
| `Dividends_Sh_2026`, `Recent_Price`         | Forward dividend / price                                          | Income tilt                     |

The raw MD files add narrative context and full 2010-2027+ per-share history
tables that aren't all in the CSV — useful for a manual second look at finalists.

### The two data regimes
- **~1,220 tickers with 2 reports** — enough for a current snapshot score.
- **~71 tickers with 6-7 reports** — enough to measure *how VL's estimates are
  changing over time* (estimate-revision momentum), which is a distinct signal.

### Financial Strength grade mapping (used by `--min-fin`)

| Grade | Score (0-100) |
|-------|---------------|
| A++   | 100           |
| A+    | 90            |
| A     | 80            |
| B++   | 65            |
| B+    | 50            |
| B     | 35            |
| C++   | 20            |
| C+    | 10            |
| C     | 5             |

---

## 2. How to use it to invest — the strategy

The screen combines four ideas that each have empirical support:

1. **Expected return** — start from VL's own 3-5yr projected annual return.
   It already embeds their earnings and valuation forecasts.
2. **Timeliness momentum** — VL's Timeliness rank is their most-studied signal;
   rank-1/2 names have historically outperformed rank-4/5 over 6-12 months.
   **Backtest validation: clean monotonic ladder (Rank 1 = +43% vs Rank 5 = +13%).**
3. **Quality gate** — require decent Safety and Financial Strength so the
   "cheap, high-return" names aren't just fragile value traps.
4. **Estimate-revision momentum** *(covered names)* — when VL keeps *raising*
   forward EPS and price targets, that drift tends to persist.

These are blended into a transparent **0-100 composite** (weights in
`vlkit/scoring.py`, tune freely). **Earnings Predictability is the top-weighted
factor** — VL's 0-100 Earnings Predictability rank measures how reliably a
company hits its earnings, so favouring it tilts the whole screen toward steady
compounders and away from boom-bust names:

```
Composite = 0.35 * Predictability(VL Earnings Predictability, 0-100)  ← TOP
          + 0.25 * Appreciation(VL 3-5yr projected annual return)
          + 0.15 * Quality(Safety + Financial Strength)
          + 0.10 * Timeliness
          + 0.10 * Growth(EPS growth + ROE)
          + 0.05 * Income(forward yield)
```

> **Backtest caveat:** In the mid-2025 → mid-2026 bull market, over-weighting
> Predictability selected for safety rather than return (Spearman correlation = −0.09).
> Predictability is best used as a hard gate (`--min-predictability 70`) rather
> than the primary ranking signal in trending markets. Timeliness outperformed.

### The critical freshness step (`--live`)
VL's projected return was computed at the report's `Recent_Price`. Prices move.
The `enrich` step pulls the live price and **recomputes** the annualized return
to VL's 3-5yr targets. This matters a lot:

- **APP** fell ~25% since its report → live implied return rose 26% → **36%**,
  with ~70% upside to the 18-month target. More attractive now.
- **PCTY** rallied ~48% → live implied return fell 23% → **12%**, now *above*
  its 18-month target. Less attractive now.

Always run `--live` before acting: it separates "still cheap" from "already ran".

### Suggested workflow
1. Broad quality screen: `--min-safety 3 --min-fin B++ --min-return 12`.
2. Add `--with-revisions` to reward names VL is upgrading.
3. Add `--live` to recompute returns at today's prices and rank by
   `Live_Annl_Return_Mid` / `Upside_to_18mo_Target_Pct`.
4. Deep-dive finalists with `--ticker XXX` and read the matching MD file's
   analyst commentary before buying.
5. Diversify across sectors; treat the score as a *ranking*, not a price target.

---

## 3. Running the toolkit

### Prerequisites

**VENV:** There are two VENVs. The project has its own `.venv` (Python 3.14),
and there is a general-purpose `venv` at `~/Scripts/venv` (Python 3.13). Either
works; use whichever is your default.

```bash
# Activate (choose one)
source ~/Scripts/venv/bin/activate             # Scripts-root venv (Python 3.13)
source ~/Scripts/ValueLineAnalysis/.venv/bin/activate  # project venv (Python 3.14)
```

**Data path:** Scripts read from:
```
/Users/paulwinter/TempData/Stocks/WebsiteDownloads/ValueLine/MD-Files/ValueLineExtract.csv
```
Override with `export VL_DATA_DIR="/alternate/path/to/MD-Files"` if needed.

**Working directory:** All commands below assume you are in the project root:
```bash
cd ~/Scripts/ValueLineAnalysis
```

---

### Core screens (`screener.py`)

```bash
# Top 25 by composite score, writes output/vl_shortlist.csv
python screener.py

# Show more names
python screener.py --top 50

# Quality gates (--min-safety uses VL rank: 1=safest, so --min-safety 2 means rank ≤2)
python screener.py --min-safety 2 --min-fin B++ --min-return 12

# Strict quality + predictability gate
python screener.py --min-predictability 90 --min-safety 2 --min-fin A

# Blend estimate-revision momentum for multi-report names
python screener.py --with-revisions

# Refresh live prices and recompute projected returns
python screener.py --live

# Force re-download (ignore cache in output/live_prices.csv)
python screener.py --live --refresh

# Full kitchen-sink run
python screener.py --min-safety 3 --min-fin B++ --with-revisions --live --top 50

# Deep dive on one ticker: full VL history + revision trend
python screener.py --ticker MSFT

# Save to a specific file
python screener.py --out ~/Desktop/screen_$(date +%F).csv
```

### Backtest (`vlkit/backtest.py`)

```bash
# Run the full backtest (uses cached prices in output/backtest_prices.csv)
python -m vlkit.backtest

# Force a fresh price download (~5-10 min for all 1,300 tickers)
python -c "
from vlkit.backtest import run_backtest, summarise
import pandas as pd
bt = run_backtest(refresh=True)
s = summarise(bt)
print(f'N={s[\"n\"]} | avg hold={s[\"avg_hold_years\"]}yr')
print(f'Avg realised return: {s[\"avg_realised_return\"]}%')
print('By Timeliness:')
print(s['by_timeliness'])
print('By score quintile:')
print(s['by_score_quintile'])
"
```

### Individual module checks

```bash
# Verify CSV loads correctly + see column/ticker counts
python -m vlkit.loader

# Preview top 20 by composite score
python -m vlkit.scoring

# Show estimate-revision momentum table (≥6 reports)
python -m vlkit.trends
# use this version to control the number of companies shown
python3 -m vlkit.trends --top 25 --bottom 20 
# or even better... use this to only output the tickers with top trends 
python3 -m vlkit.trends --top 100 --bottom 0| awk 'NR>2 {print $1}'

# Show top 25 with live prices (calls yfinance)
python -m vlkit.enrich
```

---

## 4. Module map (`vlkit/`)

| Module | Key exports | Notes |
|--------|-------------|-------|
| `config.py` | `DATA_DIR`, `EXTRACT_CSV`, `OUTPUT_DIR`, `FINANCIAL_STRENGTH_MAP`, `NUMERIC_COLUMNS` | Edit `DATA_DIR` here or set `VL_DATA_DIR` env var |
| `loader.py` | `load_latest()`, `load_history(ticker=None)`, `load_raw()` | `load_latest()` = 1 row/ticker (most recent report). `load_history()` = all rows |
| `scoring.py` | `compute_scores(df)`, `rank_universe(df)`, `WEIGHTS`, `DISPLAY_COLS` | Edit `WEIGHTS` dict to change factor blend |
| `trends.py` | `revision_scores(min_reports)`, `ticker_trend(ticker)` | Only meaningful for tickers with ≥4 reports |
| `enrich.py` | `enrich_with_live(df)`, `fetch_prices(tickers)` | Caches to `output/live_prices.csv` |
| `backtest.py` | `run_backtest()`, `summarise(bt)` | Caches to `output/backtest_prices.csv` |

### Output columns added by each stage

**`scoring.py` → `compute_scores()`** adds:
- `Proj_Annl_Return_Mid` — midpoint of VL high/low projected annual return
- `Score_Appreciation`, `Score_Predictability`, `Score_Timeliness`, `Score_Quality`, `Score_Growth`, `Score_Income` — component scores (0-100)
- `Forward_Yield_Pct` — computed forward dividend yield
- `VL_Composite_Score` — blended score (0-100)
- `VL_Rank` — rank within the universe (1 = best)

**`enrich.py` → `enrich_with_live()`** adds (requires `--live`):
- `Live_Price` — latest close from yfinance
- `Price_vs_VL_Recent_Pct` — % price move since the VL report
- `Live_Annl_Return_High/Low/Mid` — recomputed annual return to VL 3-5yr targets
- `Upside_to_18mo_Target_Pct` — upside to VL's 18-month price target

**`trends.py` → `revision_scores()`** adds (requires `--with-revisions`):
- `Revision_Momentum` — composite z-score: rising EPS + rising targets + improving Timeliness

---

## 5. Tuning the composite score

The weights live in `vlkit/scoring.py` at the top of the file:

```python
WEIGHTS = {
    "predictability": 0.35,  # VL Earnings Predictability (0-100)
    "appreciation":   0.25,  # 3-5 yr projected annual return
    "timeliness":     0.10,  # VL Timeliness rank
    "quality":        0.15,  # Safety + Financial Strength
    "growth":         0.10,  # est. future EPS growth + projected ROE
    "income":         0.05,  # forward dividend yield
}
```

**To make Timeliness the primary signal** (more consistent with backtest results):
```python
WEIGHTS = {
    "timeliness":     0.35,
    "appreciation":   0.25,
    "predictability": 0.15,
    "quality":        0.15,
    "growth":         0.07,
    "income":         0.03,
}
```

Weights are normalised internally — they just need to be *proportional*, not
sum to 1.

---

## 6. Caveats
- Value Line projections are **forecasts**, not guarantees; the screen ranks
  relative attractiveness, it does not predict prices.
- A few foreign/renamed tickers (`.TO` suffixes, delisted names) won't resolve
  in yfinance; they're skipped gracefully.
- `Report_Date` is missing on a small number of rows; those still score but are
  excluded from time-trend math.
- The backtest covers one ~1-year bull-market window (2025–2026). The Timeliness
  result is encouraging but needs testing across a full cycle, including a down
  market, before sizing real money to it.
- This is a research tool, **not investment advice**. Do your own due diligence.
