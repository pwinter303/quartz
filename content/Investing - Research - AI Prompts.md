---
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
###   Bank of America 
- Go into a stock, then Go to Ratings and Reports
- AI Prompt:
	Extract the following data from this page and output as a CSV in a code snippet. Use labels as column headings with the values in the row below. If any data point is not available, enter "N/A":
	- BofA: Rating
	- Morningstar: Star Rating (count the colored stars in the graphic only), Rating, Fair Value Estimate, Consider Buying, Consider Selling, Economic Moat
	- CFRA: Rating, 12 Mo Target Price, Fair Value Rank, Fair Value Calculation
	Respond using ONLY a raw Markdown code block. Do not include any introductory or concluding remarks.




### VALUE LINE 
in 2026-08: Used Kiro to create Python scripts that download VL PDF and Extract data [[ValueLine-Scripts]]
- AI Prompt:
	Extract the following data from this Value Line PDF and output as a CSV in a code snippet. Use labels as column headings with the values in the row below. If a data point is not available, enter "N/A":
	- Ratings: Timeliness, Safety, Company Financial Strength
	- Price Targets: 18-Month Target Price (Low, High, and Midpoint)
	- Valuation: Relative P/E
	- Annual Rates (Past 10 Yrs to Est'd '28-30): Revenues, Cash Flow, Earnings, Dividends, Book Value
	- Projections (2028-30): High Price, Low Price
	- Report Date (found in the lower right corner of the main box)
	Respond using ONLY a raw Markdown code block. Do not include any introductory or concluding remarks.


### BASIC DATA 
You can paste this into https://gemini.google.com/ - just update the list of tickers, once the results are returned paste them into a separate tab on the Investment-Holding-AnalystRating spreadsheet, and then copy/paste the columns you want into the final tab

AI Prompt: 

Extract the latest data for these tickers:  SMR, ORCL, NOW, PAGP

Output only a clean CSV code block with these exact columns and rules:
- Ticker,Current_Price,Yield_(%),Next_Earnings_Date
- Current_Price = most recent closing price (use two decimals)
- Yield_ (%) = dividend yield to exactly two decimal places (use 0.00 if none)
- Next_Earnings_Date = clean YYYY-MM-DD format only (no "est", AMC, BMO, etc.)

After the CSV, add a very short note about the data date.


