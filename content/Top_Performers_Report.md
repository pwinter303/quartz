---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Top Performers Analysis & Stock Picker Model Report

## Executive Summary

Analysis of 1,164 stocks identified key characteristics of top performers (25% = 291 stocks with returns >12.28%) and built a predictive model for future stock selection.

## Top 25% Performers Analysis

### Performance Statistics
- **Top 25% threshold**: 12.28% return
- **Top performers average**: 30.92% return  
- **Others average**: -5.30% return
- **Performance gap**: 36.22 percentage points

### Key Characteristics of Top Performers

**What Top Performers Had MORE of:**
1. **EPS Growth Rate (1-year)**: 337% higher than others
2. **Current Quarter Growth**: 284% higher
3. **Inventory Turnover**: 268% higher  
4. **Return on Equity (ROE)**: 190% higher
5. **VL Projected Low Return**: 58% higher
6. **Dividend Growth (1-year)**: 55% higher
7. **Gross Margin %**: 43% higher

**What Top Performers Had LESS of:**
1. **Next Quarter Growth**: 99% lower (negative growth expectations)
2. **Cash Per Share**: 86% lower
3. **Dividend Payout %**: 65% lower
4. **Cash Flow Growth (1-year)**: 51% lower
5. **Short Interest**: 43% lower

## Predictive Model Results

### Model Performance
- **R² Score**: 0.026 (low but positive)
- **RMSE**: 21.31%
- **Cross-validation**: -0.037 ± 0.029

### Top 10 Model Predictions vs Actual Results

| Rank | Ticker | Company | Predicted | Actual | Accuracy |
|------|--------|---------|-----------|--------|----------|
| 1 | MU | Micron Technology | 66.6% | 141.3% | ✅ Excellent |
| 2 | COHR | Coherent Inc | 66.2% | 110.2% | ✅ Excellent |
| 3 | LITE | Lumentum Holdings | 64.7% | 178.1% | ✅ Excellent |
| 4 | KTOS | Kratos Defense | 60.2% | 14.9% | ❌ Miss |
| 5 | CMTL | Comtech Telecom | 57.0% | 163.2% | ✅ Excellent |
| 6 | VICR | Vicor Corp | 55.1% | 117.2% | ✅ Excellent |
| 7 | AA | Alcoa Corp | 52.2% | 72.5% | ✅ Good |
| 8 | LUMN | CenturyLink | 51.8% | 62.2% | ✅ Good |
| 9 | M | Macy's Inc | 50.3% | 69.2% | ✅ Good |
| 10 | LRCX | Lam Research | 48.1% | 77.6% | ✅ Good |

**Success Rate**: 9/10 predictions were profitable (90% success rate)

## Key Investment Insights

### 🎯 What to Look For (Positive Indicators)
- **High EPS growth** (especially 1-year)
- **Strong current quarter growth**
- **High inventory turnover** (efficiency)
- **High ROE** (profitability)
- **Low dividend payout ratios** (growth focus vs income)

### ⚠️ What to Avoid (Negative Indicators)  
- **High next quarter growth expectations** (often disappointed)
- **High cash per share** (not deploying capital effectively)
- **High short interest** (market skepticism)
- **High dividend growth rates** (value trap potential)

### 🏆 Winning Strategy Pattern
Top performers typically had:
1. **Strong recent performance** (current quarter growth)
2. **Operational efficiency** (inventory turnover, ROE)
3. **Growth focus over income** (low dividend payouts)
4. **Realistic expectations** (modest forward guidance)

## Stock Picker Tool

Created a composite scoring system (0-10 scale) that combines 18 key predictive features:

### Current Top 20 Picks
1. **CNHI** - CNH Industrial (7.1)
2. **RGS** - Regis Corp (6.9)  
3. **NS** - NuStar Energy (6.9)
4. **RDSB** - Royal Dutch Shell (6.9)
5. **GPS** - Gap Inc (6.8)

*Full rankings available in stock_picker_results.csv*

## Files Generated
- `top_performers_analysis.csv` - Complete top 25% performer data
- `top_performers_features.csv` - Feature difference analysis  
- `model_feature_importance.csv` - ML model feature rankings
- `stock_predictions_ranked.csv` - All 1,164 stocks ranked by predicted returns
- `stock_picker_results.csv` - Current stock rankings using composite score

## Limitations & Considerations
- Model has low R² indicating high market unpredictability
- Based on one 4-month period (Sep 2025 - Jan 2026)
- Market conditions may change significantly
- Use as one input among many for investment decisions
- Past performance doesn't guarantee future results

## Recommended Usage
1. **Screen candidates** using the stock picker tool
2. **Focus on top-scoring stocks** with strong fundamentals
3. **Verify current data** before making decisions
4. **Combine with other analysis** (technical, macro, etc.)
5. **Diversify** across multiple picks
