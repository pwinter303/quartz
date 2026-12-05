---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
# Options Analysis System

Complete automated options P&L analysis system that replaces Google Sheets workflow with Python automation and web interface integration.

## Overview

This system automates the entire options analysis workflow:
1. **Options Data Collection** → Uses existing `stockOptionsModular.py`
2. **Filtering** → Delta/days criteria (like stock-options.php)
3. **Historical Analysis** → `find_top_returns.py` with rolling periods
4. **P&L Calculations** → All Excel formulas implemented in Python
5. **Web Interface** → PHP integration for easy use

## Files Created

### Core Analysis Scripts

#### `options_master_analysis.py`
- **Purpose**: Single option P&L analysis
- **Features**: Complete Excel formula implementation, historical backtesting
- **Usage**: 
  ```bash
  python3 options_master_analysis.py --ticker AAPL --strike 255 --premium 2.43 --expiration 2025-10-03 --contracts 3
  ```

#### `options_batch_analysis.py`
- **Purpose**: Batch analysis from CSV input
- **Features**: Process multiple options, export results
- **Usage**:
  ```bash
  # Create sample input
  python3 options_batch_analysis.py --sample
  
  # Run batch analysis
  python3 options_batch_analysis.py --input options.csv --output results.csv
  ```

#### `options_filter_analysis.py`
- **Purpose**: Filter options by delta/days criteria, then analyze
- **Features**: Replicates stock-options.php filtering logic
- **Usage**:
  ```bash
  python3 options_filter_analysis.py --tickers AAPL SPY QQQ --delta-min 0.10 --delta-max 0.50 --days-min 7 --days-max 45
  ```

### Web Integration

#### `options_web_interface.py`
- **Purpose**: JSON API for PHP integration
- **Features**: Accepts JSON parameters, returns structured results
- **Usage**: Called by PHP via stdin/JSON

#### `options-analysis.php`
- **Purpose**: Complete web interface
- **Features**: Form input, Python integration, formatted results display
- **Access**: Deploy to web server and access via browser

## Excel Formulas Implemented

All formulas from your "Option PL Projections" sheet are implemented:

### Basic Calculations
- **Investment Tied Up**: `curr_price * num_options * 100`
- **Days to Expiration**: `NETWORKDAYS(TODAY(), expiration)`
- **Timeliness/Moneyness**: `(strike_price - curr_price) / curr_price`

### P&L Calculations
- **Premium Captured**: `num_options * 100 * premium`
- **Profit to Strike**: `(strike_price - curr_price) * num_options * 100`
- **Total Profit Above Strike**: `profit_to_strike + premium_captured`

### Opportunity Cost Analysis
- **Avg Opportunity Lost**: `(((1 + avg_return) * curr_price) - strike_price) * num_options * 100`
- **Max Opportunity Lost**: `(((1 + max_return) * curr_price) - strike_price) * num_options * 100`

### Net Profit Scenarios
- **Net Profit (Avg)**: `total_profit_above_strike - avg_opportunity_lost`
- **Net Profit (Max)**: `total_profit_above_strike - max_opportunity_lost`

### 100 Rotations Model
- **Premiums (100x)**: `premium_captured * 100`
- **Total Profit Above (100x)**: `total_profit_above_strike * (100 * success_rate)`
- **Net Profit (100x)**: `premiums_100x - opportunity_lost_100x`

## Data Flow

```
User Input (Web/CLI)
    ↓
stockOptionsModular.py (Get Options Data)
    ↓
Filter by Delta/Days Criteria
    ↓
For Each Qualifying Option:
    ↓
find_top_returns.py (Historical Analysis)
    ↓
P&L Calculations (All Excel Formulas)
    ↓
Results Export/Display
```

## Input Formats

### Command Line Parameters
```bash
--tickers AAPL SPY QQQ    # Stock symbols
--delta-min 0.10          # Minimum delta
--delta-max 0.50          # Maximum delta  
--days-min 7              # Minimum days to expiration
--days-max 45             # Maximum days to expiration
--months 24               # Historical data months
```

### CSV Input Format (for batch analysis)
```csv
ticker,strike_price,premium,expiration_date,num_contracts
AAPL,255,2.43,2025-10-03,3
DAL,63,0.25,2025-10-03,13
SPY,671,0.79,2025-10-03,2
```

### JSON Input Format (for web interface)
```json
{
  "tickers": ["AAPL", "SPY", "QQQ"],
  "delta_min": 0.10,
  "delta_max": 0.50,
  "days_min": 7,
  "days_max": 45,
  "months_back": 24
}
```

## Output Data

### Key Metrics Provided
- **Net Profit (Average Scenario)**: Expected profit using average historical returns
- **Net Profit (Maximum Scenario)**: Best-case profit using maximum historical returns
- **Success Rate**: Percentage of time stock exceeded threshold historically
- **Premium Captured**: Total premium income
- **Opportunity Cost**: Potential gains missed when stock performs well
- **100 Rotations Model**: Scaled analysis for multiple option cycles

### Output Formats
- **CSV**: Detailed spreadsheet with all calculations
- **JSON**: Structured data for web integration
- **Console**: Formatted summary for command line use

## Web Interface Features

### Input Form
- Ticker symbols (comma-separated)
- Delta range (min/max)
- Days to expiration range (min/max)
- Historical data period

### Results Display
- **Summary Statistics**: Total options, average profit, best option
- **Individual Option Details**: All P&L metrics with color-coded profits
- **Sorting**: Results sorted by net profit (highest first)
- **Error Handling**: Clear error messages for failed analyses

## Setup Instructions

### Prerequisites
- Python 3.6+ with virtual environment
- Required packages: pandas, numpy, openpyxl
- Existing scripts: `stockOptionsModular.py`, `find_top_returns.py`, `stock_utils.py`

### Installation
1. All scripts are in `/Users/paulwinter/Code/app_stocks/app/`
2. Virtual environment activation is handled automatically
3. Required packages installed: `openpyxl` for Excel file reading

### Web Deployment
1. Copy `options-analysis.php` to web server
2. Ensure Python scripts are accessible from PHP
3. Update file paths in PHP script if needed
4. Test with sample data

## Usage Examples

### Single Option Analysis
```bash
python3 options_master_analysis.py \
  --ticker AAPL \
  --strike 255 \
  --premium 2.43 \
  --expiration 2025-10-03 \
  --contracts 3
```

### Filtered Analysis (Multiple Tickers)
```bash
python3 options_filter_analysis.py \
  --tickers AAPL SPY QQQ TSLA \
  --delta-min 0.15 \
  --delta-max 0.45 \
  --days-min 10 \
  --days-max 30 \
  --months 18
```

### Batch Analysis from CSV
```bash
# Create sample file
python3 options_batch_analysis.py --sample

# Run analysis
python3 options_batch_analysis.py \
  --input my_options.csv \
  --output detailed_results.csv
```

### Web Interface
1. Open `options-analysis.php` in browser
2. Enter filtering criteria
3. Click "Analyze Options"
4. View results with profit/loss analysis

## Integration with Existing Scripts

### Dependencies
- **stockOptionsModular.py**: Gets options data for tickers
- **find_top_returns.py**: Historical return analysis with rolling periods
- **stock_utils.py**: Price data and utility functions

### Data Requirements
The system expects `stockOptionsModular.py` to output options data including:
- Strike prices
- Premiums (ask prices)
- Expiration dates
- Delta values
- Option types (calls/puts)

### Customization Points
- **Field mapping**: Adjust field names in `parse_options_output()` to match your data
- **Filtering logic**: Modify criteria in `filter_options()` as needed
- **Output format**: Customize result structure in export functions
- **Web styling**: Update CSS in PHP file to match your site design

## Troubleshooting

### Common Issues
1. **Virtual environment**: Scripts auto-activate venv, but ensure it exists
2. **Module imports**: Check that all required packages are installed
3. **File paths**: Verify paths to Python scripts in PHP integration
4. **Data format**: Ensure `stockOptionsModular.py` output matches expected format

### Error Messages
- **"No qualifying options found"**: Adjust delta/days criteria
- **"Analysis failed"**: Check that `find_top_returns.py` is working
- **"Invalid JSON input"**: Verify parameter format for web interface
- **"Python script failed"**: Check Python environment and dependencies

## Performance Notes

- Analysis time depends on number of qualifying options and historical data period
- Web interface includes loading message for user feedback
- Results are sorted by profitability for easy review
- Top 20 results returned to web interface to manage response size

## Future Enhancements

### Potential Additions
- **Real-time data**: Integration with live options data feeds
- **Advanced filtering**: Additional criteria (volume, open interest, etc.)
- **Visualization**: Charts and graphs for results
- **Alerts**: Notification system for profitable opportunities
- **Portfolio analysis**: Multiple position modeling
- **Risk metrics**: VaR, Greeks analysis, etc.

### Database Integration
- Store historical analysis results
- Track option performance over time
- Build predictive models from accumulated data

---

## Quick Start

1. **Test single option**:
   ```bash
   python3 options_master_analysis.py --ticker AAPL --strike 250 --premium 2.50 --expiration 2025-11-01
   ```

2. **Test filtering system**:
   ```bash
   python3 options_filter_analysis.py --tickers AAPL --delta-min 0.20 --delta-max 0.40 --days-min 14 --days-max 28
   ```

3. **Deploy web interface**:
   - Copy `options-analysis.php` to web server
   - Test with sample parameters
   - Customize styling as needed

This system completely replaces your Google Sheets workflow with automated Python analysis and provides a web interface for easy access to the filtering and analysis capabilities.
