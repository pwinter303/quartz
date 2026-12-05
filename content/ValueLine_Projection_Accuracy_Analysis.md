---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Value Line Projection Accuracy Analysis

**Generated:** August 25, 2026 (Corrected — replaces Aug 24 version)  
**Dataset:** 977 tickers with Next Year projections (oldest VL report) vs Actuals (most recent VL report)  
**Methodology:** For each ticker, projections were computed from the oldest available VL report, then compared against actual values reported in the most recent VL report for the projected year. Reports are ~9 months apart on average.

**Bug Fix:** The prior version (Aug 24) had a bug where tickers with only one report used the same file for both projection and actuals, producing artificially perfect matches. That bug has been fixed — the script now requires a strictly newer report for actuals comparison. Additionally, missing reports have been downloaded, expanding the dataset from 861 to 977 valid comparisons.

---

## 1. Sales/Share Forecast Accuracy

| Metric | New (Corrected) | Old (Buggy) | Change |
|--------|:-:|:-:|:-:|
| Sample Size | 973 | 861 | +112 |
| Mean Error | +1.8% | +1.7% | ≈same |
| Median Error | -2.4% | 0.0% | ▼ |
| Std Dev | 85.2% | 87.3% | ≈same |
| Mean Absolute Error | 12.6% | 8.7% | **▼ worse** |
| Within ±5% | 49% | 68% | **▼ -19pp** |
| Within ±10% | 76% | 84% | **▼ -8pp** |
| Overestimated | 33% | 32% | ≈same |
| Underestimated | 65% | 68% | ≈same |

**Takeaway:** Revenue forecasting is still VL's strongest component, but accuracy is materially lower than previously reported. The ±5% accuracy dropped from 68% to 49%, and ±10% from 84% to 76%. Revenue still tends to come in HIGHER than VL's forecast (stocks grow faster than projected).

---

## 2. Net Profit Margin: VL Forecast vs Historical Averages

| Method | N | Mean Error | Median Error | Mean Abs Error | Within ±10% | Within ±20% |
|--------|---|-----------|-------------|---------------|-------------|-------------|
| **VL Forecast** | 912 | +6.2% | 0.0% | **20.9%** | **53%** | **72%** |
| 3yr Average | 917 | +5.8% | -5.2% | 32.5% | 35% | 56% |
| 5yr Average | 918 | +13.2% | -5.2% | 39.8% | 28% | 52% |
| 10yr Average | 918 | +8.2% | -9.8% | 41.4% | 24% | 45% |

**Comparison to prior analysis:**

| Metric | New | Old | Change |
|--------|:-:|:-:|:-:|
| VL NPM MAE | 20.9% | 13.1% | **▼ +7.8pp worse** |
| VL NPM ±10% | 53% | 70% | **▼ -17pp** |
| VL NPM ±20% | 72% | 83% | **▼ -11pp** |
| 3yr avg MAE | 32.5% | 25.2% | ▼ worse |

**Key Observations:**
- VL's NPM forecast is still the best method — roughly 1.5× more accurate than the best historical average
- But accuracy is significantly lower than previously reported (53% vs 70% within ±10%)
- The relative ranking is unchanged: VL forecast > 3yr > 5yr > 10yr
- Historical averages still have a negative median bias (underestimate NPM)

---

## 3. P/E Ratio: Current Year vs Historical Averages

| Method | N | Mean Error | Median Error | Mean Abs Error | Within ±20% | Within ±30% |
|--------|---|-----------|-------------|---------------|-------------|-------------|
| **Current Year PE** | 854 | +13.0% | +3.7% | **29.9%** | **51%** | **68%** |
| 3yr Average | 881 | +20.1% | +5.8% | 38.7% | 42% | 60% |
| 5yr Average | 883 | +22.5% | +6.2% | 43.7% | 36% | 52% |
| 10yr Average | 889 | +28.7% | +12.6% | 48.3% | 36% | 49% |

**Comparison to prior analysis:**

| Metric | New | Old | Change |
|--------|:-:|:-:|:-:|
| Current PE MAE | 29.9% | 32.1% | **▲ +2pp better** |
| Current PE ±20% | 51% | 50% | ≈same |
| Current PE ±30% | 68% | 65% | ▲ +3pp |
| Overestimate direction | 55% | — | — |

**Key Observations:**
- P/E results are roughly similar to the prior analysis — this component was NOT inflated by the bug
- Current Year PE remains the least-bad option with ~30% MAE
- All PE methods are positively biased (overestimate future PE)
- Directional split is 55/44 overestimate — less extreme than historical averages

---

## 4. EPS Accuracy (Revenue × NPM vs Actual EPS)

| Method | N | Mean Error | Median Error | Mean Abs Error | Within ±20% | Within ±30% |
|--------|---|-----------|-------------|---------------|-------------|-------------|
| **VL Forecast (Rev×NPM_fcst)** | 911 | +12.1% | -2.4% | **31.7%** | **66%** | **78%** |
| Rev × NPM_3yr | 915 | +14.8% | -7.5% | 45.6% | 52% | 66% |
| Rev × NPM_5yr | 916 | +26.2% | -7.3% | 56.6% | 47% | 63% |
| Rev × NPM_10yr | 916 | +21.6% | -11.9% | 58.4% | 42% | 57% |

**Comparison to prior analysis:**

| Metric | New | Old | Change |
|--------|:-:|:-:|:-:|
| VL EPS MAE | 31.7% | 23.1% | **▼ +8.6pp worse** |
| VL EPS ±20% | 66% | 78% | **▼ -12pp** |
| VL EPS ±30% | 78% | 86% | **▼ -8pp** |

**Takeaway:** EPS accuracy dropped meaningfully. Using VL's forecasts still gives 66% within ±20%, which is significantly better than historical averages (52% for 3yr). The relative advantage of VL's forecasts over naive averages is preserved.

---

## 5. Price Projection Accuracy by Method

All 16 projection methods ranked by Mean Absolute Error:

| Method | N | Mean Err | Med Err | MAE | ±20% | ±30% |
|--------|---|----------|---------|-----|------|------|
| **Curr PE × EPS (Rpt NPM)** | 836 | +30.0% | +0.5% | **53.1%** | **44%** | **62%** |
| Curr PE × EPS (3yr NPM) | 836 | +25.4% | -4.2% | 56.5% | 40% | 56% |
| 3yr PE × EPS (3yr NPM) | 884 | +26.3% | -3.6% | 57.6% | 37% | 54% |
| 3yr PE × EPS (Rpt NPM) | 881 | +31.7% | +2.0% | 58.3% | 38% | 53% |
| 5yr PE × EPS (3yr NPM) | 886 | +27.3% | -4.3% | 60.8% | 34% | 50% |
| Curr PE × EPS (5yr NPM) | 836 | +31.9% | -2.6% | 62.6% | 37% | 53% |
| 5yr PE × EPS (Rpt NPM) | 884 | +33.0% | +1.0% | 62.9% | 33% | 47% |
| Curr PE × EPS (10yr NPM) | 836 | +27.7% | -8.0% | 64.0% | 35% | 49% |
| 5yr PE × EPS (5yr NPM) | 888 | +33.5% | -1.4% | 64.9% | 33% | 49% |
| 10yr PE × EPS (3yr NPM) | 897 | +32.5% | -0.6% | 65.3% | 32% | 46% |
| 3yr PE × EPS (5yr NPM) | 884 | +35.4% | +0.0% | 65.9% | 33% | 49% |
| 10yr PE × EPS (Rpt NPM) | 894 | +37.7% | +6.4% | 66.1% | 32% | 47% |
| 5yr PE × EPS (10yr NPM) | 888 | +31.5% | -6.0% | 68.9% | 30% | 44% |
| 10yr PE × EPS (5yr NPM) | 899 | +38.6% | +4.2% | 69.0% | 30% | 44% |
| 3yr PE × EPS (10yr NPM) | 884 | +33.1% | -5.6% | 69.1% | 32% | 46% |
| 10yr PE × EPS (10yr NPM) | 899 | +35.2% | -2.5% | 70.0% | 30% | 43% |

**Comparison to prior analysis (best method):**

| Metric | New | Old | Change |
|--------|:-:|:-:|:-:|
| Best MAE | 53.1% | 46.0% | **▼ +7pp worse** |
| Best ±20% | 44% | 56% | **▼ -12pp** |
| Best ±30% | 62% | 73% | **▼ -11pp** |
| Best median error | +0.5% | +9.1% | **▲ less biased** |

---

## 6. How Often Each Method is the "Closest" to Actual Price

| Method | Times Closest | Pct |
|--------|:------------:|:---:|
| **Curr PE × EPS (Rpt NPM)** | 137 | **15.2%** |
| 3yr PE × EPS (Rpt NPM) | 86 | 9.6% |
| Curr PE × EPS (10yr NPM) | 80 | 8.9% |
| Curr PE × EPS (5yr NPM) | 70 | 7.8% |
| Curr PE × EPS (3yr NPM) | 67 | 7.5% |
| 10yr PE × EPS (Rpt NPM) | 65 | 7.2% |
| 3yr PE × EPS (5yr NPM) | 51 | 5.7% |
| 3yr PE × EPS (10yr NPM) | 49 | 5.5% |
| 3yr PE × EPS (3yr NPM) | 47 | 5.2% |
| 5yr PE × EPS (Rpt NPM) | 45 | 5.0% |
| 5yr PE × EPS (3yr NPM) | 40 | 4.4% |
| 10yr PE × EPS (3yr NPM) | 39 | 4.3% |
| 10yr PE × EPS (5yr NPM) | 38 | 4.2% |
| 10yr PE × EPS (10yr NPM) | 35 | 3.9% |
| 5yr PE × EPS (10yr NPM) | 27 | 3.0% |
| 5yr PE × EPS (5yr NPM) | 23 | 2.6% |

**Pattern:** Current PE dominates at 39.4% of wins (all Current PE rows combined). VL's NPM forecast ("Rpt NPM") is the best NPM input at 37.0% of wins. The top combination (Curr PE × Rpt NPM) is closest 15.2% of the time — similar to the old analysis (16.5%).

---

## 7. Overall Price Range Capture

| Metric | New (Corrected) | Old (Buggy) | Change |
|--------|:-:|:-:|:-:|
| Actual within range (16 projections) | **53%** | 62% | **▼ -9pp** |
| Below all (too optimistic) | 22% | 22% | same |
| Above all (too conservative) | 25% | 16% | **▼ +9pp** |

Using the median of all 16 projections:

| Metric | New | Old | Change |
|--------|:-:|:-:|:-:|
| Mean Error | +32.4% | +30.5% | ≈same |
| Median Error | -0.4% | +3.4% | **▲ less biased** |
| Mean Abs Error | 61.2% | 52.9% | ▼ worse |
| Within ±20% | 35% | 43% | ▼ -8pp |
| Within ±30% | 53% | 60% | ▼ -7pp |

---

## 8. Error Decomposition

| Scenario | New | Old | Change |
|----------|:-:|:-:|:-:|
| Perfect Revenue, VL's NPM forecast → EPS error | 24.5% | 13.6% | **▼ much worse** |
| VL's Revenue forecast, Perfect NPM → EPS error | 13.6% | 9.6% | ▼ slightly worse |

**Interpretation:**
- Revenue forecasting contributes ~13.6% error to EPS (was 9.6%)
- NPM forecasting contributes ~24.5% error to EPS (was 13.6%)
- P/E adds ~30% error on top (the dominant factor — unchanged)
- **Order of predictability: Revenue > NPM > P/E** (same as before)
- NPM forecast error contribution nearly doubled — this was the component most inflated by the bug

---

## 9. Directional Bias

| Component | New: Over/Under | Old: Over/Under | Interpretation |
|-----------|:-:|:-:|------|
| Revenue/Share | 33% / 65% | 32% / 68% | Revenue tends to come in HIGHER than forecast (same) |
| NPM (VL Forecast) | 48% / 52% | 50% / 50% | Balanced (same) |
| Price (Curr PE × Rpt NPM) | **51% / 49%** | **67% / 33%** | **MAJOR CHANGE: now nearly balanced** |

**This is the most significant finding.** The old analysis concluded projections overestimate price 67% of the time (implying consistent PE compression). The corrected analysis shows it's nearly 50/50 — **there is no systematic optimistic bias in price projections.**

The prior finding of "67% overestimate" was an artifact of the self-matching bug: tickers that perfectly matched pulled the actuals toward lower recent prices (since stocks tend to rise over time, the "actual" recent price from the same report date was lower than what a truly newer report would show).

---

## 10. Summary & What Changed Materially

### Changes that are MATERIAL:

1. **Price directional bias disappeared** — The most actionable finding from the old analysis (67% overestimate → adjust downward) is WRONG. Projections are actually nearly balanced (51/49). There is no systematic reason to discount projections.

2. **Sales accuracy dropped** — From 84% to 76% within ±10%. Still good, but not as exceptional as previously claimed.

3. **NPM accuracy dropped** — From 70% to 53% within ±10%. VL's forecast is still much better than historical averages, but the gap has narrowed.

4. **EPS accuracy dropped** — From 78% to 66% within ±20%. VL forecasts still beat naive averages by ~14pp.

5. **Price range capture dropped** — From 62% to 53%. The 16-projection range is less reliable as a bounding box.

6. **Best price method MAE rose** — From 46% to 53%. Less precise than originally reported.

### Changes that are NOT material:

1. **Method rankings unchanged** — Curr PE × Rpt NPM is still the best single method
2. **Current PE is still the best PE input** — Relative advantage over historical averages unchanged
3. **VL's NPM forecast still beats historical averages** — by ~1.5× (was 2×)
4. **Error source ordering unchanged** — Revenue > NPM > P/E
5. **Revenue still underestimates actual** — VL is slightly conservative on growth

### Revised Practical Takeaways:

1. **Use VL's revenue and NPM forecasts** — they still beat naive averages, just by a smaller margin
2. **Use Current Year PE** — still the best PE input
3. **Do NOT systematically discount projections** — the old "lean toward bottom third" advice was based on a phantom bias that doesn't exist in clean data
4. **Expect ~50% accuracy at ±30%** for the best price method — not great for point estimates
5. **The 16-projection range captures actual price ~53% of the time** — useful as a rough bounding box
6. **Price projections are unbiased on average** (median error near 0%) but very noisy (MAE 53%)

### The single best projection formula (still):
> **Projected Price = VL's Revenue/sh forecast × VL's NPM forecast × Current Year P/E**
>
> This has the lowest MAE (53.1%), is most often closest (15.2% of the time), and has near-zero median bias (+0.5%)

### What was wrong about the old analysis:
> The old conclusion that "projections overestimate price 67% of the time" and "treat the bottom third of the range as more realistic" was an artifact of the self-matching bug. With clean data, projections are essentially unbiased — equally likely to over- or under-estimate the actual price.

---

## 11. Stock Selection: What Predicts Positive Returns?

Beyond projection accuracy, the key question is: can we filter for stocks likely to produce positive returns?

### Baseline (833 tickers with full data):
- 61% had positive returns over the ~9-month period
- 49% met their Curr PE × Rpt NPM projection

---

### 11a. Actual Returns by Safety Rating

| Safety | N | Mean Return | Median Return | % Positive |
|--------|---|:-----------:|:-------------:|:----------:|
| 1 | 49 | +3.0% | +4.7% | 59% |
| 2 | 119 | +1.3% | +1.9% | 51% |
| 3 | 581 | +23.1% | +13.8% | 62% |
| 4 | 50 | +35.5% | +17.4% | 66% |
| 5 | 7 | +26.6% | +52.4% | 71% |

**Safety 1-2 stocks actually UNDERPERFORM.** They're priced to perfection — the market already pays a premium for safety, leaving little upside.

---

### 11b. Actual Returns by Timeliness Rating

| Timeliness | N | Mean Return | Median Return | % Positive |
|------------|---|:-----------:|:-------------:|:----------:|
| 1 | 74 | +27.9% | +20.2% | 72% |
| 2 | 199 | +20.3% | +10.7% | 58% |
| 3 | 390 | +18.0% | +9.0% | 60% |
| 4 | 131 | +19.1% | +7.8% | 60% |
| 5 | 12 | +7.6% | -10.0% | 42% |

**Timeliness 1 is the single best predictor of positive returns** — 72% positive rate with +20% median return. It captures momentum: stocks the market is already bidding up.

---

### 11c. Actual Returns by P/E Level

| PE Quartile | PE Range | N | Mean Return | Median Return | % Positive | Met Proj |
|-------------|----------|---|:-----------:|:-------------:|:----------:|:--------:|
| Q1 (Low) | 2–13 | 208 | +18.3% | +12.7% | 63% | 54% |
| Q2 | 13–19 | 208 | +18.4% | +13.7% | 64% | 53% |
| Q3 | 19–26 | 208 | +20.3% | +7.4% | 59% | 48% |
| Q4 (High) | 26–49 | 209 | +20.1% | +4.8% | 56% | 41% |

Lower PE stocks are more likely to produce positive returns AND more likely to meet projections.

---

### 11d. The Value Trap: Why "Safety 1-2 + Best Projected Returns" Fails

Filtering for Safety 1-2 and sorting by highest projected return selects **falling knives**:

| Ticker | Projected | Actual | PE | Timeliness |
|--------|:---------:|:------:|:--:|:----------:|
| JJSF | +113% | -23% | 38 | 4 |
| ACN | +44% | -40% | 25 | 3 |
| T | +29% | -12% | 14 | 4 |
| CTAS | +24% | +12% | 45 | 2 |
| MDLZ | +23% | -4% | 23 | 3 |
| PAYX | +23% | -24% | 30 | 3 |
| PCAR | +23% | +32% | 21 | 3 |
| MZTI | +22% | -33% | 30 | 4 |
| REYN | +22% | -8% | 14 | 3 |
| CAG | +21% | -23% | 12 | 4 |
| CPB | +21% | -25% | 14 | 4 |
| RPM | +19% | +7% | 22 | 3 |

- Average Timeliness: 3.3 (5 of 12 rated Timeliness 4-5)
- Only 3 of 12 had positive returns
- **Why:** High projected return + high safety = stock recently DROPPED (hence the "bargain" look). But the market dropped it for a reason.

---

### 11e. What Actually Works: Filter Comparison

| Filter | N | Mean | Median | % Positive | % Lost >10% |
|--------|---|:----:|:------:|:----------:|:-----------:|
| **Baseline (all stocks)** | 833 | +19.6% | +10.4% | 61% | — |
| Safety 1-2 only | 168 | +1.8% | +2.4% | 54% | — |
| **Timeliness 1 + PE < 20 + Safety 1-3** | **39** | **+32.6%** | **+25.5%** | **77%** | **5%** |
| Timeliness 1-2 + Safety 1-3 + EPS growing 3+ + PE < 25 | 94 | +17.9% | +8.4% | 62% | 27% |
| Timeliness 1-2 + Safety 1-3 + Rev growth >8%/yr + PE < 25 | 91 | +18.1% | +11.5% | 64% | 24% |
| Timeliness 1 + Earn Pred ≥75 + Est Growth ≥10% | 20 | +25.5% | +13.7% | 70% | — |

**Winner: Timeliness 1 + PE < 20 + Safety 1-3** — 77% positive rate, only 5% big losses, +25.5% median return.

---

### 11f. Counterintuitive Findings

**1. High Earnings Predictability HURTS returns:**

| Earnings Predictability | N | Mean Return | % Positive |
|------------------------|---|:-----------:|:----------:|
| Low (5–40) | 266 | +30.0% | 69% |
| Mid (40–75) | 266 | +22.9% | 67% |
| High (75–100) | 267 | +6.3% | 48% |

Highly predictable earnings stocks are already priced to perfection. The market misprices volatile/cyclical stocks more, creating opportunity.

**2. PE relative to own history is NOT predictive:**

| PE vs Own 5yr Avg | N | Mean Return | % Positive |
|-------------------|---|:-----------:|:----------:|
| Below own avg (cheap) | 277 | +11.6% | 57% |
| Near own avg | 277 | +20.8% | 63% |
| Above own avg (expensive) | 279 | +25.4% | 62% |

Stocks trading ABOVE their own historical PE actually did better. "Cheap for itself" is not a good signal — it often means something deteriorated.

**3. VL's "undervalued" stocks don't outperform:**

Stocks priced below VL's own 3-5yr low projection range had only 40-59% positive rates — no better than average. The market often knows something that VL's mechanical projection doesn't.

---

### 11g. The Recommended Filter

> **Timeliness 1 + PE < 20 + Safety 1-3**

Why it works:
1. **Timeliness 1** = stock has positive momentum; market is already bidding it up
2. **PE < 20** = you're not overpaying for that momentum (valuation floor)
3. **Safety 1-3** = reasonable financial quality without being so restrictive you filter out winners

What it avoids:
- Falling knives (Timeliness 4-5 stocks that look cheap but keep dropping)
- Overvalued momentum stocks (PE > 25 can snap back hard)
- Junk (Safety 4-5)

---

## 12. Additional Data Sources That Could Improve Stock Selection

### Already available in VL data (partially used):
1. **Timeliness** — best single predictor (captures momentum)
2. **PE level** — lower PE → higher probability of positive return
3. **VL's 18-month target upside %** — weakly predictive
4. **VL's estimated future earnings growth rate** — useful in combination

### Not currently captured but potentially impactful:
1. **Relative strength vs S&P 500** (3-month, 6-month price momentum) — quantifies what Timeliness captures qualitatively. Available free via Yahoo Finance API.
2. **Insider buying/selling** — strong 6-12 month signal, especially cluster buys by multiple insiders. Free via SEC EDGAR Form 4 filings.
3. **Free cash flow yield** (FCF/Market Cap) — more reliable than P/E for many sectors. Computable from VL data: Cash Flow/sh ÷ Price.
4. **Buyback yield** (shares outstanding change) — companies shrinking share count tend to outperform. Already in VL data (Common Shs Outst'g).
5. **Short interest ratio** — high short interest = risk factor OR squeeze opportunity. Available from FINRA.
6. **Analyst estimate revisions** — upward revisions are a strong signal. Partially captured by VL's Timeliness rating but stale.

### Most impactful additions (in priority order):
1. Price momentum / relative strength (free, easy to compute)
2. Insider buying (free via SEC, strong signal)
3. Free cash flow yield (already computable from existing VL data)
