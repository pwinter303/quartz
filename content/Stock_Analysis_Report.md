---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Stock Performance Predictor Analysis Report

## Overview
This analysis examined 1,164 stocks with 58 numeric features to identify the best predictors of stock returns from September 1, 2025 to January 1, 2026.

## Key Findings

### Stock Return Statistics
- **Average Return**: 3.75%
- **Standard Deviation**: 22.58%
- **Range**: -96.64% to +178.07%

### Top Predictors by Correlation Analysis

**Strongest Negative Correlations** (higher values = lower returns):
1. **Price Stability** (-0.111) - More stable stocks had lower returns
2. **Earnings Predictability** (-0.108) - More predictable earnings = lower returns
3. **Dividend Growth Rate (5-year)** (-0.087) - Higher dividend growth = lower returns

**Strongest Positive Correlations** (higher values = higher returns):
1. **Shares Short (Current Month)** (0.107) - More heavily shorted stocks performed better
2. **Shares Short (Prior Month)** (0.104) - Similar pattern
3. **VL Projected EPS Growth (3-5 years)** (0.085) - Higher projected growth = better returns

### Top Predictors by Random Forest Importance

1. **Cash Flow Growth Rate (5-year)** (0.091)
2. **VL Projected Return (18-month)** (0.083)
3. **Growth Current Quarter** (0.049)
4. **Inventory Turnover** (0.045)
5. **Growth Next Quarter** (0.041)

## Key Insights

### Counterintuitive Findings
- **Stability Paradox**: Stocks with higher price stability and earnings predictability actually had *lower* returns during this period
- **Short Interest Signal**: Heavily shorted stocks outperformed, suggesting potential short squeezes or contrarian opportunities
- **Dividend Growth**: Companies with higher dividend growth rates had lower stock returns, possibly due to value vs. growth dynamics

### Growth Metrics Matter
- Multiple growth-related metrics (EPS growth, cash flow growth, quarterly growth) appear as important predictors
- Forward-looking projections (18-month returns, projected EPS growth) show predictive power

### Model Performance
- Random Forest R² of -0.021 indicates the features have limited predictive power overall
- This suggests stock returns during this period were largely driven by factors not captured in fundamental metrics
- Market conditions, sentiment, and external factors likely dominated

## Recommendations

1. **Focus on Growth Metrics**: Pay attention to cash flow growth rates and earnings projections
2. **Monitor Short Interest**: High short interest may signal opportunity rather than risk
3. **Be Cautious of "Safe" Stocks**: During this period, stable, predictable stocks underperformed
4. **Combine Multiple Factors**: No single metric is strongly predictive; use combinations
5. **Consider Market Context**: The low predictive power suggests this was a period where fundamentals mattered less than market dynamics

## Files Generated
- `correlation_results.csv`: Detailed correlation analysis for all features
- `feature_importance_results.csv`: Random Forest feature importance rankings
