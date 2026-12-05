---
title: Investing
tags: []
category: Money and Career
subcategory: Investing & Market Research
publish: true
---
## Miscellaneous
[[Kitty Condo Sale - Proceeds - Investing]]
[[Kitty Accounts]]

## Scripts / Getting Data / Analysis
- [[Investing - Research - AI Prompts]] - Use this to extract data using Gemini while look at the websites: ValueLine, Bank of America, Merrill Lynch Edge 
- [[ValueLineAnalysisPipeline]] -- **Excellent** Kiro generated... Covers all the scripts, order to run them, details about each script 
- [[ValueLine_Projection_Accuracy_Analysis]] - Amazing analysis... Used the projection script to project stock prices using 2025 reports, then collected the 2026 actual data, and had KIRO do analysis on how Value Line did.... Bottom line... VL crushes the Sales Forecast, and Net Profit Margin forecast... so the EPS is fairly accurate... But VL is over optimistic about the PE, which causes the stock projections to be overly optimistic.
- [[ValueLine_Screener_and_Backtest_2026-08-30]] - I had 700 credits that were expiring with KIRO at the end of August.  I gave it all the ValueLine scripts and the 2k of Value Line MD files and told it to come up with a model, back test it and then summarize the results.  It ran for several hours. I haven't dug into this too far to know if this is better or the same as the "Accuracy Analysis" done above.  The KIRO process also generated this which has more details about the Strategy [[ValueLineAnalysis-STRATEGY]]
- OLDER VERSIONS (Still applicable but haven't been updated with recent changes):
	- [[ValueLine-Scripts]]: Python scripts that download VL PDF and Extract data
	- [[Value Line ROIC Calculator Python]] - Reads VL PDFs, Extracts Data, Calculates ROIC, writes to CSV and md file 
	- [[ValueLineExtract_pdfplumber]] - Current solution for extracting data from Value Line PDFs
	- [[ValueLineExtractDataFromPDF_KiroCreated]] - Ditched this one... too complex and fragile
- [[Python#yfinance "yfinance on this wiki"|yfinance on this wiki]] - Also see Mac Book Pro - Scripts and Code/app_stock
- [[Top_Performers_Report]] - AI (I think KIRO) was used to look at 1,000 stocks and try and create a model  - scripts are on macbook in paulwinter/ folder
- [[Stock_Analysis_Report]] - AI looking at 1,000+ stocks - scripts are on macbook in paulwinter/ folder
- [[OPTIONS_ANALYSIS_README]]

## Free Cash Flow

- 2022-12... "FCF The only thing that matters......"
- [Twitter Post about Bill Miller](https://twitter.com/marketplunger1/status/1604140066519097344?s=43&t=vikJ2CTiJcXSxiM8iS6gFg) FCF is key.. Bill Miller is one of the greatest investors of our generation. He beat the S&P 500 for 15 straight years
  - [Related Article](https://macro-ops.com/cash-flow-its-all-that-matters/)
- [FCF and FCF Yield Seeking Alpha](https://seekingalpha.com/instablog/753641-david-trainer/1981752-free-cash-flow-fcf-and-fcf-yield) Shows how to calculate FCF Yield (FCF/Enterprise Value)... Also warns against using the traditional FCF calculation (or what's found on the cash flow statement)... has 3 alternative ways to calculate it... each one is more complex... but they argue more accurate.
- Net Operating Profit After Tax (NOPAT) [Calculation](https://www.omnicalculator.com/finance/nopat#nopat-calculation-examples)

## Do This

- [[#Investment Ideas - Q3-2016 "Do THIS!"|Do THIS!]]

## Analyst/Research/WebSites Info

- Morningstar: Boston Public Library has this..... I think Schwab and Merrill do too
- Value Line: Boston Public Library
- Argus:
- Standard & Poors:
- [ROIC.AI](https://roic.ai/) found this on 2022-12... Looks very cool... basically the Value Line data/format as a webpage and downloadable...
- MSN... is REALLY good... 10 years of financial....
- [Market Chameleon](https://marketchameleon.com/) All the key ratios... and has IMPLIED VOLATILITY historically for option trading..

## Materials to Read

- placeholder....

## Overall Market Indicators

- Buffett likes to look at Total Market Cap / GDP - As of 8/22/2016 the ratio is at 122 (greater than 115 is considered significantly overvalued). See this [Current Ratio](http://www.gurufocus.com/stock-market-valuations.php) As of 11/25/2020 it's 178!!! 2024-11-15: 201!!! 2026-01-03: 220!!!!! 2026-08: 235%
- [Read This! Same as above but has historic values... AND..](http://www.gurufocus.com/stock-market-valuations.php) Compares it to actual returns... looks fascinating...
- [More Analysis](https://www.currentmarketvaluation.com/models/buffett-indicator.php) This also shows some of the criticisms over the model
- [Morningstar: Market Fair Value](https://www.morningstar.com/markets/fair-value) Overall Fair Value on the Market Over Time. Also show it by Sector which is helpful to identify undervalued sectors
- [CNN Fear and Greed](http://money.cnn.com/data/fear-and-greed/)

## ROIC-Projecting/Estimating/Valuing

- ROIC.AI website has ROIC.. Return on Invested Capital (in the Ratios page)
- ROIC...key to this formula... TONS of variations on how it is calculated...
	- [Seeking Alpha](https://seekingalpha.com/article/4486058-return-on-invested-capital) - I like this -- straightforward...
	- [NYU Stern School](http://people.stern.nyu.edu/adamodar/pdfiles/papers/returnmeasures.pdf) Covers Return measurement. ROE. ROIC. Very detailed.
	- [Morgan Stanley ROIC](https://www.morganstanley.com/im/publication/insights/articles/article_returnoninvestedcapital.pdf?1671832627910) 44 pages!
	- [NewConstructs](https://www.newconstructs.com/make-roic-great/) Highlights how complicated it is to calculate ROIC and the fact that Morningstar and GuruFocus get it wrong according to NewConstructs
	- Feel like it may be best... easiest to just use the value pulled from Value Line.. Don't think I can come close to calculating this... OR... use a simplified formula to get prior year calculations... and try and get as close as possible.... but use VL for current values...
- Good article about estimating EPS [USE THIS LINK](https://www.businessinsider.com/how-should-investors-forecast-earnings-growth-2012-4) [Old Link - Now Paywall](http://www.stockopedia.com/content/how-should-investors-forecast-earnings-growth-64044/)
- Excerpt/summary of the above article:
	- Using historical data to project EPS is crazy and there is very little to no correlation
	- Using Analyst's Numbers: In the US, the average 24-month forecast error is 93%, and the average 12-month forecast error is 47% over the period 2001-2006. The data for Europe are no less disconcerting. The average 24-month forecast error is 95%, and the average 12-month forecast error is 43%. To put it mildly, analysts don't have a clue about future earnings.
	- the general consensus is that analyst forecasts are better than extrapolating from historical growth over the very short-term (up to 1 year) but not over longer time frames
  - Recommended Alternative/ Proposal:
    - Expected growth in EBIT = retention rate * ROIC. (return on invested capital)... believe this is also ROTC (rtn on TOTAL capital) and this is provided on Value Line... ROTC is one of the fields downloaded from VL and loaded into MySQL... it is roc_current in the table....
      - Retention Rate is the proportion of after-tax operating income that is reinvested back into new assets
        - (net income - dividends) / net income
        - using yahoo finance/python (b is returned from yfinance.Ticker("AAPL")... (b.financials.loc['Net Income']+b.cashflow.loc['Dividends Paid'])/b.financials.loc['Net Income']
      - ROC and ROE were also mentioned instead of Return on Invested Capital... ROIC or ROTC are supposed to be better than ROE... because ROE only includes Shareholder Equity where the other two also include debt...
    - Expected growth in Earnings = Reinvestment Rate * ROE.
  - Comment.. But I Like it!: When forecasting earnings growth I have usually used the lower of: 10 year CAGR earnings, 5 year CAGR earnings, 10 year CAGR sales or 5 year CAGR sales. I also use the above method as an alternative with ROE being chosen as the lower 10 year or 5 year average ROE.
- [Gordon Growth Model](https://towardsdatascience.com/gordon-growth-model-with-python-c2670c8022a9) Works with dividend companies... but this also shows how to get some of the above data (ROE, Retained Earnings) via Python
- [Yahoo Finance Calculating ROIC](https://finance.yahoo.com/news/return-invested-capital-2-easy-150401124.html) Great article.... Ton of excerpts from Warren Buffet Letters on the importance of ROIC.... Has formula... and examples of how to calculate ROIC for a number of companies.


## Non Equity Investing
- [[Bonds and Money Market Funds]]




## BackTesting Sites

- 2026: Dual Momentum BackTest: /Users/paulwinter/Code/app_stocks/app/stockBackTest-DualMomentum.py
- [TestFol](https://testfol.io/?utm_source=chatgpt.com) - 2026 Recommendation by ChatGPT - Seems very powerful; but only supports daily rebalances
- [portfoliovisualizer](https://www.portfoliovisualizer.com/backtest-portfolio#analysisResults) - 2026 ChatGPT (and I had found it previously)
- [ExtraDash](https://extradash.com/en/strategies/models/10/dual-momentum/) - This shows Backtesting Results; but doesn't let you actively build a backtest on Dual Momentum (at least I'm not seeing it)
- [AllocateSmartly](https://allocatesmartly.com/members/my-portfolio-allocation/?model=1)
- 

## Calculating Returns

- See: Investment - Rate of Return Research spreadsheet on T430 Linux Laptop (in documents folder)
- My Take: Purchase Price / (Ending Price + Dividends Paid)
- Prices: alphavantage
- Dividends:
- Sites that provide returns:
	- [Market Beat](https://www.marketbeat.com/compare-stocks/) Shows 3, 6, 9, 12 Month Returns for Multiple Stocks/ETFs... eg: Compare VOO to VB and VO
	- [Ycharts](https://ycharts.com/companies/VTI/one_year_return) Return is just based on price and not dividends. BUT has price returns for 1 year for the past 2 months
	- [CNN](http://money.cnn.com/quote/etf/etf.html?symb=VTI) This includes dividends. BUT seems overstated
	- [FinViz](https://finviz.com/quote.ashx?t=Vti) Doesnt seem to include dividends
	- [Yahoo](https://finance.yahoo.com/quote/VTI/performance/) Seems way under
	- [Morningstar](http://performance.morningstar.com/funds/etf/total-returns.action?t=VTI®ion=USA&culture=en_US) Includes Divs. A Tiny bit overstated 22.9 for VTI.. MATCHES exactly when dividends are reinvested. So, start with 1 share. as dividends are paid, calculate the shares purchased (on ex date) at the end take 1 (starting shares) + Any shares purchased using dividends = total shares. Multiple total shares x closing price.
	- [ETFScreen](https://www.etfscreen.com/price-chart.php?s=VTI) Includes Divs.
- Dividend History
	- [Nasdaq](http://www.nasdaq.com/symbol/vti/dividend-history)

## Dual Momentum Investing

- See this section within this page for more info: [[Investing#Investment Ideas - Q4-2017]]
- [[Dual Momentum Insights]] - READ THIS
- 2026: Dual Momentum BackTest: /Users/paulwinter/Code/app_stocks/app/stockBackTest-DualMomentum.py & /Users/paulwinter/Code/app_stocks/app/DualMomentum_BackTest_Results.csv  **Interesting Findings:**   On a Period from 2010 to 2026 Buy and Hold S&P 500 is Is 5X better than Dual Momentum.  Where Dual Momentum shines is avoiding getting crucified during the down markets (Financial Crisis)
- 1x a month use: [PerfCharts at StockCharts.com](http://stockcharts.com/freecharts/perf.php?BIL) to get returns for the last 12 months (adjust the slider until it's 12 months) of US Indices, Non US Indices, T-Bills. ENTER multiple symbols separated by a comma to see performance of multiple investments
- Select best return of US vs Non-US Indices
- If the above is higher than TBill Return invest in the stock indices that is higher... If TBill is higher invest in that
  - [VEU Return](http://stockcharts.com/freecharts/perf.php?VEU) [BIL Return](http://stockcharts.com/freecharts/perf.php?BIL) [VOO Return](http://stockcharts.com/freecharts/perf.php?VOO) NOTE! - You must double click in the slider and change the days from 200 to 260 (5 biz days a week x 52 weeks)
    - USE THIS!!! - [USE THIS](https://stockcharts.com/freecharts/perf.php?BIL,VOO,VEA) --- Must change days to 260
- Author uses:
  - US Indices: IVV, VOO
  - Non-US: VEU, VXUS
  - TBill: BIL - If BIL is higher, then use relative momentum to select AGG, BND or SCHZ

## Investment Ideas - Q4-2026
- UAL and DAL had dipped, sold PUT options on both and ended up getting the shares, which I'm happy about.  DAL has earnings in a week (10/9)
## Investment Ideas - Q3-2026
- SpaceX Consideration: $135 IPO, went up to $225, as of 2026-08-06 it's at $110 and today employees can start selling, which you think would put pressure on stock prices [[SpaceX Stock]] - Sold PUT Options each week.  Did this for a number of weeks until the stock climbed to 150; and then stopped
- See [[ValueLineAnalysisPipeline]] - Did EXTENSIVE data collection on Value Line reports going back to 2015 Q3/Q4 (that was as far back as BPL had).  Then used the oldest reports and compared how they did. See [[ValueLine_Projection_Accuracy_Analysis]] - Bottom line... VL does good at revenue/share calculation; but not much else.  When I look at their price projections from the 2025 reports to how the stocks actually did; it was pretty pathetic when it came to individual stocks. Overall, the stocks with timeliness of 1 and 2 did better than the rest ; but they had a 50/50 shot of their projected stock price matching what actually happened.  SO.... VL isn't a great source to pick individual stocks.   I think it's a much better validation of a stock.  For example, if I like Delta airlines because their service is great and their bookings are up, it's worth looking at VL commentary and price projections.   If VL says the stock has a safety rating of 5 (worst) and is expected to lose 50% of it's value..  I'd rethink the investment.   Versus, looking at all of the VL reports and picking on the stock with the highest projected return (because in most cases, those ended up losing money)
- So... I still think:  VOO, VEA, VEU are tough to beat and using those under the DUAL MOMENTUM strategy...   To invest in individual stocks, come up with a thesis, eg: Oil Prices are high because of the IRAN war, and airline stocks have crashed, invest in best airline stocks and wait for oil to drop.  Use Value Line, Morningstar to find what they think are the best airline stocks.   Or AI data centers will require power, find good power companies.   Versus trying to find individual stock winners by just using VL projected gains..

## Investment Ideas - Q2-2026
- War started in March with IRAN, Bought UAL and DAL when Oil prices spiked. Did great - 25% to 30% return
- Option Wheel and Covered Calls - doing this less since stocks are all up 10% and down 10% each day... need to wait until things settle down
## Investment Ideas - Q1-2026
- Index Funds - dual momentum (although in BULL markets this does NOT perform as well as buy-and-hold)
- Also doing Options Wheel, and Covered Calls
## Investment Ideas - Q4-2025

- The Option Wheel/Covered Call has been great over the last 8 to 10 weeks... basically $2k a week in premiums...
- [Vanguard Time Varying Asset Allocation](https://corporate.vanguard.com/content/corporatesite/us/en/corp/vemo/bonds-remain-favor-time-varying-model-portfolio.html) Says... 30% in STOCK, 70% in BONDS... and 50% of stock investment should be international!

## Investment Ideas - Q3-2025

- [Reddit Thetagang Wiki](https://old.reddit.com/r/thetagang/wiki/index) - great overview of option trading, the greeks, strategy, volatility

## Investment Ideas - Q4-2024

- Still feel like 80% SP500 Index ETF (VOO) or more is the way to go.... Recently started adding VB and VO (small and mid-cap ETF Index Funds)
  - [Performance Results of VOO VB and VO](https://stockcharts.com/freecharts/perf.php?VOO,VB,VO) adjust the days to check 90, 180, 270

## Investment Ideas - Q1-2024

- SOO Many Ideas on this page... but which ones are worth pursuing?!?!?
- Agree with Q4 2022: 60% or 80% in SP500, Some Cash, Some Individual. I've done so much research and individual stock picking over the past and VERY RARELY do any of them beat the SP500!
- SP500/VOO Vs Stocks
	- Compared returns from stocks purchased on 3/27/2023 to SP500 purchased on that same day for 30, 60, 90, 180, 210 business days... eg: what return did you get if you held for 180 business days
	- Compared 1242 individual stocks..... roughly 35% beat the SP500... 70% did not... so you are 2x as likely to pick a loser stock and get worse returns than SP500.... BOTTOM LINE... BUY SP500!
	- NOTE!!!! Need to apply criteria below to see if FCF/ROIC/Buffet picked stocks would have had better returns that SP500!!!

- WORTH CONSIDERING (to pick individual).... MUST BE TESTED (See Above)
  - Free Cash Flow (See section).
    - /Users/paulwinter/Scripts/yFinanceFCF.py -- 2024-01: This uses 4 years of CashFlow/IncomeStatement from YahooFinance
  - ROIC [[#ROIC-Projecting/Estimating/Valuing "Section in this Page"|Section in this Page]]
    - - 
  - Buffet
    - BuffetNewMethodologyUsingROIC.AI.py & BuffettNewMethodologyScoring.py in Scripts folder. Relies on ROIC.AI website for Data

## Investment Ideas - Q4-2022

- Read through all the different Investment Ideas on the page below.... Bottom Line.... Buy S&P500.... Feels like 80% should be sitting in SP500 and the other 20% can be invested in individual picks... or put 60% in SP500... Leave 20% in Cash (use this to buy on dips) and put 20% in other picks...

## Investment Ideas - Q3-2021

- Bought LVS and WYNN.. Casino stocks... Threats of Pandemic re-emerging have sent them tumbling... but long term good companies. Stephanie Link tweeted today that she's buying them...

## Investment Ideas - Q3-2021

- Bought UAL and DAL.. Airline stocks... Assumption... everyone will want to travel once the pandemic is over... 7/20/21.... Delta Variant is causing a lot more infections... Stocks have come down.... May want to buy more if they go lower.
- Bought QCOM... Chip shortage... pent up demand... US investing in chips....
- Bought F... Huge drop over chip shortage concerns... but feel like that will get addressed.... also company is pushing HARD into electric vehicles

## Investment Ideas - Q4-2020

- Still think it's tough to beat SP500 ETFs.... eg: VOO - Vangard...
- Recently thinking of identifying good stocks to own.... based on selection criteria below.....
- THEN... watch those stocks from a technical perspective.... MACD... TrendLines.... and buy when they look attractive....
- My thinking if you're starting with a great batch of companies... worst case you get into one and it falls... it's bound to come back....
- Using Value Line from Boston Public Library bpl.org...... criteria.... - Tickers V05
  - Combines V03 and V04.... V03 already was included in V04... but there were a couple random stocks that I had added to V03
- Using Value Line from Boston Public Library bpl.org...... criteria.... - Tickers V04
  - No filtering... just added the columns on Value Line Screen for Safety, 3-5 Year EPS & Sales Growth, High/Low Price Projections... 1350 stocks
- Using Value Line from Boston Public Library bpl.org...... criteria.... - Tickers V03
  - Safety - 1 or 2... 402 stocks....
  - Then just include the next couple.... but do NOT filter... including them will reduce some stocks that don't have projections...
  - Project 3-5 Annual Return... High and Low..... 327 stocks
  - Project 3-5 Annual Growth: Sales and EPS...... 308 stocks
- Using Value Line from Boston Public Library bpl.org...... criteria.... BUT... only including dividend stocks eliminates AMZN, GOOG - V02
  - Safety - 1 or 2
  - Projected 3-5 year dividend growth rate: 2% min
  - Dividend Yield .5% min
  - The above produced 270 stocks in Dec 2020

## Investment Ideas - Q1-2020

- see [[Investing#Investment_Ideas\_-\_Q3-2016]]
- Screen based on the buffet, chowder, graham rules.... and see whats available.
- Dividend stocks are appealing.. even if the dividend is 2% today.. if you buy the stock for $100... and the dividend keeps growing (even if the stock price is flat) you can still end up making $15 (or more) each year on your $100 investment... 15%!!!!
- Create process that gathers all the info to be able to apply the screens above.....
- Quick and dirty: ValueLine Screen: Safety: 1 or 2; Div Yield: 4% or higher
- Quick and dirty: E*Trade Screener: Morningstar: 5-STARS; Payout Ratio Below Industry Average; Dividend Growth 5 Year: 5 - 10, 10 - 15, \> 15; Dividend Yield: 4 - 6, 6 - 8, \> 8 - this yields 3 companies: BTI, ET, M; doing MS: 4 and 5 star increases the # of companies to 3 dozen
- Or... 10 stocks for the next 10 years.... [Seeking Alpha](https://seekingalpha.com/article/4291022-10-stocks-for-next-10-years).. READ THIS... justification of why each is the best
- After doing all of the above... Here are the stocks worth a closer look: Domtar, Fastenal, Atria, Alaska Air, Bristol Myers, Capital Product Partners,
- I also like ET and some of the other MLPs but taxation might be a problem.

## Investment Ideas - Q4-2019

- Bought Tenneco (TEN) for $13/share. Earnings next year are expected to be $4 (increasing to $6 in coming years). Has 3% dividend. 5 star rating by Morningstar. MS fair value is $70!. Value line has safety of 4 but expects high returns... so speculative. Could get hurt by electric cars (one of Tenneco's products is exhaust) but think that's at least a ways off... Impact of GM strike could hurt EPS next quarter... so I only put a small amount into it... BUY more on the dips... If the EPS comes through the stock should trade in the 40's if not higher...
- Identify potential stocks...
  - Dividend Champions, Contenders, Challengers
  - ETrade Screen: Top Rated (eg: Morningstar 5 Star Stocks)
  - Russell 2000 (or similar) stock listing, filtered by those paying dividends, etc
- Extract Yahoo Analysis (see script folder in Macbook Pro) and summarize.. look for stocks from list above that have strong growth expected in the next 5 years but are selling at a discount (current price < next years estimated EPS * anticipated 5 year growth rate)
- Also use this rating of stocks [dividend ranking system](http://www.dividendempire.com/dividend-growth-stock-ranking-system/) and/or the Graham/Buffett rating/ranking system
- ALL THAT SAID.... continue to invest mainly in the SP500 or similar index funds.... but use the above to pick a handful of stocks to put 1 or 2% into

## Investment Ideas - Q2-2019

- 2019-04-05: Walgreen/CVS down big over disappointing guidance. Think these could be long term stocks (aging populations). Concerns: generic drug competition has increased. Amazon bought PillPack to try and get into pharmacy business
- 2019-04-04: Airlines stocks are rallying big... but still look like they have a way to go (based on Earning estimates for DAL over the next 3 years). PE if DAL is incredibly low (10) but maybe that's because they don't grow fast. Concerns: Oil prices going higher?

## Investment Ideas - Q3-2018

- 2018-08-12: Read "Dividend Investing Made Easy" - Great book that can be read in under an hour. [US Dividend Spreadsheet - Champions, Challengers, Contenders](http://www.dripinvesting.org/Tools/Tools.asp). Book makes a lot of sense. Invest in Dividend Aristocrats (Definition: companies that have paid increasing dividends for 25 years or more). Invest using RobinHood brokerage which offers $0 commission trades. Don't sell unless company cuts dividend (then sell immediately). If there is a bear market, buy more. Don't buy if the companies are overvalued (uses dividend yield of less than 2.5% as a gauge). The spreadsheet above Dividend Champions which are companies that have 25 years of higher dividends. Q: How does this compare to aristocrats?? A: Aristocrats must belong to the S&P500 and have certain size and liquidity (not sure how restricting the latter is)
- 2018-07-26: Haven't changed my portfolios in quite awhile. Purchased some VEU with cash on hand in Q1 and Q2. Also bought AT&T and FB. AT&T because of the 5% yield and the merger. FB after 20% plunge on bad earnings. I should have been following the dual momentum strategy and looking at VOO vs VEU each month and investing. VEU has done a lot worse than VOO over the past 12 months, and (unfortunately) most of my money was in VEU.

## Investment Ideas - Q4-2017

- 2017-10-18: Stumbled on to Dual Momentum Investing article on seeking alpha [Article](https://seekingalpha.com/article/4113956-inexpensive-approach-dual-momentum-investing). Good book on Amazon [Link to Book](http://a.co/3AhZdVc) fantastic reviews. Blog article summarizing Dual Momentum [Good Blog](http://awealthofcommonsense.com/2015/07/my-thoughts-on-gary-antonaccis-dual-momentum/) [Video by Author of the book](https://vimeo.com/164047189). The video is EXCELLENT! Very compelling. Spreadsheet [link](http://www.scottsinvestments.com/dual-etf-momentum/) [This is GREAT recap of Dual Momentum and has good specifics and back tests](https://robotwealth.com/dual-momentum-review/)
- 2017-10-17: Still doing the Betterment approach and investing a portion of my overall savings in the Betterment recommendations.

## Investment Ideas - Q3-2017

- 2017-09-11: Looked at performance of my ETrade Roth & Rollover IRA from Aug 2016 to Aug 2017 vs SP500. Roth was up 20%, Rollover was up 2%. Overall 4% compared to SP500 which was up 22% over the same period. Comparison isn't 100% fair since the Rollover account was only 50% to 60% invested over the period. BUT, even if it was the returns wouldn't have been much better. TAKE-AWAY: after researching on seekingalpha, morningstar, value line, looking at analyst's estimates, etc.. I would have been MUCH MUCH better just investing in SP500. New thinking is using a robo advisor, or investing in recommended ETFs that Betterment or Wealthfront recommends would be a much better approach, and would require less effort.

## Investment Ideas - Q2-2017

- 2017-06-07 - RoboAdvisors- Rami and Scott Snowiss put a portion of their money in Betterment [<https://www.betterment.com>](https://www.betterment.com) Use this to get 3 months free (and Scott gets 1 free): [betterment.com/invite/scottsnowiss betterment.com/invite/scottsnowiss]
- 2017-06-06 - Quick and dirty method to identify good dividend stocks. Download spreadsheet of dividend champions from [HERE](http://www.dripinvesting.org/tools/tools.asp). Go into All CCC tab. Filter stocks with dividend yield of over 4%. Then filter by dividend confidence of 50% or greater. Finally look at FastGraph or similar to confirm that the payout ratio (percent of EPS that is paid out in dividend) isn't projected to be super high (60% over the next 5 years). This quickly identifies out of favor stocks and industries. BUT, they may be out of favor for a reason! Need to identify items that have long term positive prospects but that are beaten up. For example, I think Oil Stocks will be good in the long term once price of oil rebounds BUT need to consider if the renewable energy (Sun, Wind, Water Power) will dominate and keep oil in low demand.
- 2017-04-29 - Market has been on fire lately... DOW topped 21000, Nasdaq topped 6000.... may be time to sell out of some of SP500 Index funds and buy back on the next pull back.

## Investment Ideas - Q1-2017

- Don't lose sight of the Warren Buffet criteria!!!! How best factor this into the equation? Absolute: Meaning, do not invest in anything that doesn't meet WB criteria. Magnitude: Allow for different size portfolio holdings. So if it meets all WB criteria max position is $20k, if it doesnt max is $10k (or something like that). Holdings: Same as previous but limit the number of non-WB stocks held
- ValueLine Screen - More aggressive than the one below: 
	- DivYield: 2.1+
	- RelPE: <2.5
	- Projected 3-5yr DivGrowth: 10+
	- Projected 3-5yr CashFlowGrowth: 5+
	- Projected 3-5yr EPS Growth: 8+
	- Projected 3-5yr SalesGrowth: 5+
	- Projected 3-5yr BookValueGrowth: 5+
	- SafetyRanking: 1 or 2
	- ABOVE WILL YIELD around 10 investments
- ValueLine Screen - This is very conservative but these companies are dependable: 
	- DivYield: 2.1
	- RelPE: <1.1
	- Projected 3-5yr DivGrowth: 8
	- Projected 3-5yr CashFlowGrowth: 5
	- Projected 3-5yr EPS Growth: 5
	- Projected 3-5yr SalesGrowth: 5
	- Projected 3-5yr BookValueGrowth: 5
	- SafetyRanking: 1 or 2
	- This will yield around 10 investments
- Take investments and look them up on Morningstar; e*Trade ; and FastGraphs; Look at Earning and Cash Flow estimates on E*Trade and compare to ValueLine and FastGraphs
- Focus on Chowder # (Div Growth + Div Yield) and Payout Ratio, or Dividend Confidence. Don't lose sight of this... Stay focused on this! The annual return on the stock is important but should be in the 2nd tier of consideration.
- If you can buy a stock for $100 that pays a 3% dividend today and that dividend grows 10% a year, then at the end of 20 years the dividend will have grown to over $18.. so even if the stock price is still $100 at the end of 20 years.. you're now making 18%+ a year on a $100 investment!
- So, what is critical is that the company continues to grow in order to continuously raise the dividend each year by 10%.
- Great screen: 
	- ValueLine Safety:1
	- Chowder: DivGrowthRate (3Yr): 8+ 
	- DivConfidence: 80+ 
	- This takes the 1000 stocks down to a dozen or so.. Then look at Rates of Return, Ratings, etc.
- Articles to read! [Chowder: A DGI Mindset](http://seekingalpha.com/article/2899796-the-dividend-growth-investing-mindset) [Chowder: Chowder Rule. Importance of Dividend Growth](http://seekingalpha.com/article/2742425-valuations-goals-and-the-stock-selection-process)

## Investment Ideas - Q3-2016

- Dividend Stocks.. Triggered by New Nifty Fifty Articles (see section below)
- Optimistic: Research showing dividend stocks that have paid dividends for 15+ years have solid returns.
- Concerns: As interest rates rise, dividend stocks can get pushed down (given the choice between 3% treasury bond yield and 3% dividend yield.. people choose the safer treasury bond)
- My criteria:
  - ABSOLUTE REQUIREMENTS (stocks are eliminated if they don't meet these):
    - 5 or more years of increased dividends. Challengers in the US Dividend spreadsheet
    - 1 or 2 safety rating in Value Line (from Chowder Seeking Alpha). He will do a 3 but only if it's considered Speculative. I'm sticking to 1 or 2
    - Strong or Strongest in these categories: 1) Earnings Quality 2) Cash Flow Quality 3) Operating Efficiency 4) Balance Sheet This comes from Jefferson Research (which Fidelity provides). this comes from Chowder. It sounded like it was an absolute requirement but then later in his Drug article it sounded like it wasn't 100% absolute. Chowder will overlook a weak rating if there is a reason for it. For example, Stryker had weak ratings for Cash Flow and Balance Sheet but he bought because he felt those were a result of recent aquisitions and his thought is aquisitions are a good thing and those ratings will improve.
    - S&P Rating of BBB or better
    - Chowder Rule (5 Yr Div Growth Rate DGR + Div Yield) of 12%
    - ROE: 12% or Better (Warren Buffett)
    - ROC: 12% or Better (Warren Buffett)
    - Long-term debt Less Than Net Current Assets (Graham)
    - Dividend yield of at least 2/3 the AAA bond yield (Graham)
    - Current ratio Greater Than 2 (others say 1.5 or better)
    - No earnings deficits in the last 5 years (Graham)
    - Price/Book of 1.2 or smaller
    - Long Term Debt less than 5 x Earnings (Buffett)
    - Buy businesses that fulfill a repetitive consumer need. Produce products or services that a consumer buys over and over and over. Fast food, Advertising, Cleaning Services, Pest Control, Security Services, Low cost producers of products that consumers must buy at least once in their lifetime (jewelry, furniture, insurance, carpets) (Buffett)
  - RANKING CRITERIA (used to determine which stocks to buy, and/or how much of a position to enter):
    - Payout Ratio - Smaller the Better
    - Chowder Ratio - Higher then Better
    - EPS Yield (EPS/Price). Graham used this as a criteria. EPS Yield had to be 2x AAA Bond (as of 8/2016 - AAA bond yield was 3.4%)

## Misc

- VIX: VIX Futures are not as volatile as the VIX itself; solutions (e.g., like VXX) that hold unleveraged positions in VIX futures only move about 45% as much as the VIX. This shortfall leaves volatility junkies clamoring for more---hence the 2X leveraged UVXY and TVIX. UVXY is ProShares, TVIX is Velocity Shares

## Nifty 50

- DO THIS!!! But Only By The Companies if the Value is Good. OR.. maybe get into all of them with the free trades and add to positions over time
- Investing idea that started in the 60s and 70s. Buy they "best" 50 stocks. $50k invested in them would be worth $3.7M in 2014 (even though 2/3 of them went belly up). [Article Showing $3.7M](http://seekingalpha.com/article/2522175-lets-talk-about-the-nifty-fifty-and-dividend-growth-investing)
- Seeking Alpha Writer resurrected the idea and had 10 of the top contributors on SA pick their top 50 stocks. Then he took all the votes and came up with a Nifty 50 List. It is geared towards dividend growth. Articles also went back and had the contributors pick their top 10 and came up with a 'best of the best' list
- [Part 1](http://seekingalpha.com/article/2564785-the-new-nifty-fifty-part-1-dividend-growth-style) - Actual Top 50
- [Part 2](http://seekingalpha.com/article/2585895-the-new-nifty-fifty-part-2-dividend-growth-investings-greatest-hits) - top 10 picks
- [Part 3](http://seekingalpha.com/article/2620385-the-new-nifty-fifty-part-3-dividend-growth-ideas-and-valuations) Authors picks
- Chowder's explanation of Chowder Rule AND Dividend Growth Investing in General: This is a GREAT article [Read It](http://seekingalpha.com/instablog/728729-chowder/2360292-the-chowder-rule)
- Chowder's Version: [3 Million Dollar Project](http://seekingalpha.com/article/2842626-project-3-million-dividend-results-objectives)
- Chowder's Notion of Core vs Supporting vs Speculative: [Article](http://seekingalpha.com/article/3069586-project-3-million-portfolio-management-new-purchase) Core are typically @fair market or even 5% above it. For Support and Speculative need 'double digit' discount to fair market. They use Morningstar and S&P Capital IQ to determine Fair Market

## Investment Ideas - Q3-2016

- See spreadsheet of "Stocks To Hold for Next 10 Plus Years". Collection of articles and their recommendations.
- Leading Indicators - Look into leading indicators as a means to see where the economy and market is going. Eg: Building Permits to lead the investment in home building, jobs, etc
- Idea: invest in the worst performing sector each quarter. if it's bad the next quarter continue to make small(er) investments. Sell when it becomes a good sector (whatever that means).

## Investment Ideas - Q4-2015/Q1-2016

- 2016-02-24: Oil is down to $31 a barrel. It was $36 a barrel in December. "Buffett plowed nearly $400 million into Kinder Morgan" in December. Buffett has increased his stake in oil refiner Phillips 66 (PSX). He has bought over $1 billion more of the stock just since the start of 2016. He now holds 5B+ [CNN Article](http://money.cnn.com/2016/02/23/investing/stocks-oil/index.html?iid=EL) [Reasons to Like PSX](http://investorplace.com/2016/02/phillips-66-buy-psx-stock/#.Vs3BLPkrKVM) Bought KMI and PSX
- 2015-12-11: Oil is at $36/barrel. Buy ETF that will benefit on the comeback. Challenge: Contango. USO is the best candidate but it invest in futures and because oil is in contango as the near-term future contracts are sold to be reinvested in longer term contracts you lose money (selling low, buying high.. not good)... Buy USO when oil hits low 30s

## My Investments

- 2015-12-11 - Purchased Metals ETF & Energy ETF in TD Ameritrade. My Thesis: Metals and Energy have been clobbered this year but will come back as China and the world economy recover. Bought 1/2 positions with and expect to continue to add to them over the coming months.
- Chicago Bridge and Iron (CBI) - Stephanie Link recommendation - CBI is a big player in the Liquid Natural Gas space (helping with the distribution)
- Apple (APPL) - Seemed cheap to buy
- General Electric (GE) - Several of the liquification plants are using GE turbines to cool the Natural Gas. They are moving to get into energy sector. See Stock Selection Guide (SSG) in excel

## Thesis - Natural Gas

- 2016-07-29: NG got clobbered when oil prices dropped. As Oil prices have started to recover, NG stocks are recovering.
- These notes are from 2013-08-29
  - LNG Export Play: 3 export facilities are approved. Dozens more under review. FERC has been approving 1 every 3 months. Where is the LNG going to come from? Obviously a lot of NG being found in the area of shale. For example, Bakken is flaring $100M a month! (29% of all found as of March 2013... down from 36%)... So although a lot if being is being found.. most of it is being wasted. There are so many wells and in order to ship it I think it needs to be turned from NG to LNG by chilling it to -160 degrees celcius. Which companies make this equipment? Are there pipelines from Bakken or other shale areas that can carry the LNG? Will those pipelines be used to carry it? or, since the oil is more expensive/profitable, will the pipelines just carry oil? Which countries want the LNG? Definitely China and Japan. If that's the case, how important is a LNG export facility on the East Coast (eg - Dominion's proposed site). For the companies that are proposing export capabilities.... how long will it take once approved? Dominion already has an import facility that will be converted to export... But with that said.. they plan on having to spend $3 BILLION... That seems like it could take quite awhile. West coast would be good to ship to Asia (eg - Oregon)... BUT... Not clear if there are pipelines from Bakken to West Coast... Texas has a fairly quick shot to Asia via the Panama canal AND they have a lot of Gas production.... So companies proposing to export from Texas may be the way to go. Which companies make the gear to liquify the natural gas?
- These notes are from 2013-08-13
- Power plants are converting from coal to natural gas
- Large fleets (eg - FedEx) converting from diesel to natural gas
  - If fleets convert from diesel... do you need less Platinum/Palladium for Catalytic converters??? what does natural gas use for catalytic?
- Building facilities to export natural gas
- Investment Ideas:
  - Truck fleets need filling stations - Clean Energy (CLNE)
  - Trucks need natural gas engines - Westport Innovations (WPRT).... WPRT supplies engines to Ford F-150!
  - Price of Natural Gas will go up as demand increases... WPX... I would think this is going to fall as prices stay low.. then go up once exporting starts
  - Teekay LNG Partners (TGP) (TK) (TNK)- Owns LNG tankers.. Stansberry Recommendation Dec 2012 and full write-up in Nov 2011
  - Targa Resources Corp. (TRGP) - Processor of NGLs... focus on propane which can be exported now... Targa has export capabilities in Texas... buying underdeveloped land on east coast... speculation they're setting up export capabilities on east coast. Warburg Pincus Private Equity heavily invested
  - Short Coal Stocks in Appalachians that do not create Metallurgical Coal (which is used to make steel, and cannot be replaced with Natural Gas). Consol Engergy NYSE: CNX recommended in June 2012 in S&A short above $25
- Considerations/Risks:
  - Supply could grow faster than demand if more wells are found
  - If natural gas prices do stay low..... I would think demand to convert fleets, power plants, and export will be huge
  - If natural gas prices spike.... do companies like Westport, Clean Energy get crushed because demand falls?

## Thesis - Platinum Metal Group

- 70% of platinum metal group (PMG) comes from south america... Strikes, Aids, Energy prices spiking, political unrest... Any of these could trigger a cutback in the supply of PMG.
- Natural Gas engines typically do not use PMG for catalytic converters
- Rick Rule on S&A Radio in March 2013. Platinum used in catalytic converters. China only has 10% usage of them and has BIG smog problems. Push will be to start using them. Suppliers - Russia, South Africa, Zimbabwe. S. Africa is the largest (2/3rds of all production happens here).. They NEED the price of platinum to increase to cover increased energy costs, workers need higher wages (lots of unrest), government needs to make money. A doubling of platinum prices only results in a $200 increase in the price of a car. ETF of Platinum (like GLD for Gold): PPLT, Impala - South African Mining Co (ADRs) IMPUY, North American Palladium (NYSE: PAL), Stillwater Mining Company (NYSE: SWC)... PLTM is a Miner ETF for Platinum Metal Group... Down much more than the price of Platinum but as Platinum rises.... BEWARE.... South Africa Unrest... could really screw up South African companies... BUT... if that happens the price of platinum would rise significantly (since S.A. produces so much) and the other companies would benefit... In general... do NOT invest in companies where the country is in turmoil... BEWARE.... Gas engine producers are shifting from Platinum to Palidium... Diesel and heavy diesel have been slower to make the change but they are starting to shift as well. CONSIDER... PLPT holds bullion so it is taxed as a collectible.. Short-term: ordinary income (which is the same for all short-term holdings).. Long-term.. Ordinary income capped at 28%.... Palladium ETF: PALL.... If auto makers shift to putting smaller engines in cars then they need less palladium... BUT... if auto makers make more hybrids... more palladium is required for rapid "light-off", as the engine turns on/off more frequently
- Stillwater Mining Company(SWC ): 5.00% <-------------- Recommended by Stansberry in Feb 2013.... S&A bought it and lost 27% as the price of PMG tanked in May and June...

## Thesis - Gold

- 2018-02-28 Note: Beware of rising interest rates.... which will likely cause gold prices to fall (if Treasury Bonds are yielding 4% just invest in those instead of Gold)
- If inflation takes off in the US, gold will skyrocket
- Inflation (Aug '13) is currently very low but if they economy takes off and/or banks relax lending and flood market with cash, inflation will pick up. Where did the $85B a month that the fed issued end up... hard to believe that there was no increase in inflation as a result
- Demand for gold by China and India could increase as those countries become more wealthy and westernized
- If gold prices go up, miners and producers will rally. If gold prices don't go up, miners may be out of business soon

## Thesis - Rising Interest Rates

- ProShares Short 20+ Year Treasury (ARCA:TBF)
- ProShares Short 7-10 Year Treasury (ARCA:TBX)
- ProShares UltraShort 7-10 Year Treasury (PST) 2x leveraged ETF
- iPath US Treasury 10-year Bear ETN (ARCA:DTYS).
- Direxion Daily 20+ Year Treasury Bear 3x ETF (ARCA:TMV)
- Direxion Daily 20+ Treasury Bear 1 X Shares (TYBS)

## Buy These

- Corning - SSG projection 16% a year over the next 5 years. See other notes about smart phone glass and bendable fiber optics. LOOK AT TECHNICALS BEFORE BUYING... ALSO Apple May not use Gorilla Glass anymore... .Look into this before buying.

## Investment Ideas That I've Researched

### Halliburton

- HAL - Curzio (July/Aug 2013)- shale play - takeover target potential by GE
- My research
- Competitors - Schlumberger
- Risks - Drop in Oil and or Natural Gas prices; Political/Legislative crackdown on Fracking

### Westport Innovations

- Westport Innovations WPRT - Curzio - LNG engine maker
- My take (2013-08-09) - Company is losing money. Expected to make a profit in 2016... 77 cents per share... Trades as 27 so PE is north of 30... Seeking Alpha: Oil becoming so plentiful that it may relieve some of the pressure to switch to Natural Gas in cars. Westport's business is principally driven by the adoption of natural gas by rail, bus and industry... Company has been in business for decade(s) and hasnt made a profit.. Company is issuing more shares each year to stay afloat... This would be a very speculative bet... Since the company is not making money need to be concerned with how long until the company runs out of working cash. Woman on SeekingAlpha said 13 months is all they have.

### Dominion (D)

- S&A recommendation
- Power producer

LNG export terminal play

- My research
  - They have a lot of natural gas lines but a lot of the power plants are coal and/or uranium. They are proposing to export LNG from Maryland and take gas from Marcellus and Utica shale. The project (if approved) will cost $3.8B. The government has approved 3 export facilities so far and there are dozens pending. They seem to approve 1 every 2 months.

## Miscellaneous Stocks and Ideas

- National Fuel Gas (NFG) - Natural Gas Exploration and Distribution. in Marcellus. Sells to PA and NY. Regulated but steady grower and increased Gross Profit Margins and solid balance sheet. 8x EV/EBITDA (S&A looks for 10 or less). S&A Recommendation - Sept 2013 Newsletter.
- Elliot Gue - S&A (Curzio) Sep 2013: [Web](http://www.Energyandincomeadvisor.com). Refiners: will crater by the end of the year. Why? Look to buy them on the huge dip. Valero. Tsaro(tso). TSO rail from bakken to west coast. Barge it to CA. Today CA must get oil from middle east and pay big bucks for it. That's why CA gas is so high. Because no pipelines to ca. TSO solves this.
- Dril-Quip [Barclay](http://phx.corporate-ir.net/External.File?item=UGFyZW50SUQ9MjAxMTMzfENoaWxkSUQ9LTF8VHlwZT0z&t=1). Priced right @ 105 so would need to pull back to buy. 20% growth. Supplies offshore drilling equipment
- Forum Energy (FET) - Makes everything for oil companies (Subs for offshore, pipe etc). 11% ROE, Growing earnings at 20%, Upside down 3.5 to 1. 3x upside potential.
- C&J Energy Services (CJES) - Growing at 20% a year. Supplies all the materials for Fracking. ROE 22%. PE 9. . Found by screen: 21% ROE in Oil* Industry. SSG is a triple.. Upside Down is 3 to 1
- OilTanking Partners - LP (OILT) Growing earnings ~29% (Yahoo and Zacks). SSG price projection - triple. ROE 27%. Forward PE 17. Found by screen: 21% ROE in Oil* Industry
- Tim O'Brian (Sep '13) - Favorite Stock - RPC (RES) - Oil supply - He likes it for high ROE. Brothers that started it also ran Orkin. Want businesses with high ROE - 2013-09-14
- 2013-09-10 - Curzio - big oil companies are finding it harder to find oil, US is finding it but that only amounts to 7% of worlds total. Big oil companies will pursue offshore oil drilling more and more. GS said offshore will increase by 40% a year until '16. The offshore companies are very cheap since they havent fully recovered from the BP Big Horizon (?) spill 3 years ago. Companies to investigate: Noble, Transocean... Fosters wheeler, Floor?
- Pioneer (PXD) - oil - cactus S&A Aug Premium Radio - Pioneer has come out and said that the Klein reserves are 10x eagle ford and that they are likely the 2nd largest field in the world (behind Saudi Arabia).
- Devon DVN) same as above - Cactus said this is more reasonable. They basically invented horizontal drilling (for natural gas) 10 years ago.
- Laredo (LPI) same as above
- Who makes horizintal drilling equip? [Article](http://seekingalpha.com/article/296626-investing-in-the-supplier-side-of-shale)PDS, NR, HP, HAL, CAT, SLB, NBR, BHI
- OKE (or OKS which is a MLP) - OneOK - Midstream NG and NGL
- ENB - Oil and Natural Gas Transportation - Pipelines, Rail, 5 Star MorningStar
- SRE - Sempra - LNG Export (Pending Approval)
- ADP - Air Products and Chemicals - Makes Liquification Trains for LNG - (Not sure what % those are of total revenue)
- LNG - Cheneire - Export LNG
- TGP - S&A - shipping firm .. LNG
- EMC - S&A - incr in storage, big data. EMC owns 80% of VMWare
- CF - S&A - fertilizer, incr demand as world pop grows, lower costs since Nat Gas is a key compnent
- PAAS - S&A - Silver, play on inflation
- ERIC - S&A - play on 4G LTE rollout
- GLW - S&A - bendable fiber optics and screens/glass for iphone, ipad, etc
- CPN - S&A - Nat Gas Power
- DLB S&A - 3D sound and TV viewing w/o glasses
- COS S&A - sell short can oil sands
- diebold - DBD - frank Curzio - incr div longer than any other company
- LPI- curzio - shale oil
- deVry - porter stansberry -capital efficient - dividend grower - beat up sector - strong compamy - pick for aroron 100k april 2013
- WVVI - Winery - looks promising
- Clean Energy is building "America's Natural Gas Highway"
- Enterprise Products Partners (NYSE: EPD) transports and processes natural gas
- Cheniere Energy Inc. (NYSE: LNG) - 100% play on LNG exporting
- Uranium - Rick Rule on S&A Radio in March - After Fukishima Japan abandoned Nuclear power. New regime in Japan appears to be pro nuclear. Germany also said they abandon it but they can't survive on solar (not sunny enough) so they'll import electricity from Poland. Poland uses nuclear.
- Gold Stocks - Gold dropped from 1900 to 1200... Gold Miners have gotten killed. If inflation takes off and gold prices go back up the miners will take off
- WPX Energy - Porter Stansbury - May 2013 - Investment Advisory - 10th largest Natural Gas Producer

## Dividend Stocks

- [DripInvesting - U.S. Dividend Champions](http://www.dripinvesting.org/tools/tools.asp) Download the spreadsheet of top dividend companies: "U.S. Dividend Champions"
- [Dividend Stock Analysis](http://www.dividendempire.com/dividend-growth-stock-ranking-system/) I like this guys article. He takes the "US Dividend Champions" and applies a rating on top of it to filter the list from 700 to 20 [Another Article by this Guy](http://www.dividendempire.com/cmi-dividend-stock-analysis/)

## Research Sources to Use

- Value Line - access via OCLN.ORG then go to Boston Public Library, Business
- Morningstar - Also available through OCLN.ORG/ and BPL... but Etrade has a better consolidated PDF
- SeekingAlpha - really good write-ups and comments
- [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs/financial-statements-list-api/#Python) Site with Open API that has TONS of easily accessible data!
- MarketBeat has good info....
- [Dividend Spreadsheet](https://docs.google.com/spreadsheets/d/1D4H2OoHOFVPmCoyKBVCjxIl0Bt3RLYSz/edit?usp=sharing&ouid=118360047487323406404&rtpof=true&sd=true)

## Stock Research Checklist

- How many of the Warren Buffett criteria are met
- What is the projected annual return using: book method; eps methond; BI method
- Collect; READ; these: Morningstar, ValueLine, ADD MORE HERE....

## Quant Stuff

- Z Score / Z_Score - See Script folder on MBP... Looks at Mean price vs Current Price... and Buy/Sell when it's 2 standard deviations away

## Stock Research Process

- Evaluate it from Peter Lynch perspective
- Evaluate Analyst Ranking: Check Schwab, Schwab's Partner Analysts, E*Trades Partner Analysts
- Evaluate ValueLine
- Evaluate Morningstar - Access via OCLN, select Reference, Business, Morningstar
- Complete BetterInvesting - Stock Selection Guide (MS-Word), Stock Selection Guide - Excel
- Evaluate Financials
  - Current Ratio -
  - Quick Ratio -
  - Are operating margins expanding (or contracting)
  - Is cash flow positive, and growing
  - Are they making profit
- Evaluate Insider Buying/Selling
- Evaluate Technicals (see below)
- Dan Ferris (S&A) Criteria: 1) Lots of Free Cash Flow 2) Reward Shareholders:Dividend, Increasing Dividends, Share Buyback 3) Great Balance Sheet: Lots of Cash, More Cash than Debt... OR Net Income 5x+ the interest expense 4) Consistent Profit Margins: Dont have to be huge... but consistent (ok if they decrease during recession)
- Chowder: Sector Categories: Late in a bull market the objective is to have 60% of the equity portion of the portfolio in the Defensive sector (defensive are consumer defensive, healthcare and utilities.) , 20% in Sensitive which includes Energy, Technology and Industrial's. I also look for 20% exposure to Cyclical's which include Consumer Discretionary, Financial's and REIT's.
- PitStock: This was the old site I used to use and they did the cool trendlines called: KiwiLines

## Graham Investing

- [Review This!](http://www.serenitystocks.com/article/how-build-complete-benjamin-graham-portfolio) This has 5 different Graham strategies.. Recap
- Strategy 1: Just buy SP500 Index
- Strategy 2: DEFENSIVE STOCKS... Summarized from Chapter 14 of The Intelligent Investor - Stock Selection for the Defensive Investor:
  - Not less than $100 million of annual sales. Note: This works out to $500 million today based on the difference in CPI/Inflation from 1973]
  - Current assets should be at least twice current liabilities.
  - Long-term debt should not exceed the net current assets.
  - Some earnings for the common stock in each of the past 10 years.
  - Uninterrupted [dividend] payments for at least the past 20 years.
  - A minimum increase of at least one-third in per-share earnings in the past 10 years.
  - Current price should not be more than 15 times average earnings.
  - Current price should not be more than 1-1⁄2 times the book value.... As a rule of thumb, we suggest that the product of the multiplier times the ratio of price to book value should not exceed 22.5.
  - Graham's recommended price for Defensive stocks can be calculated from criteria #6 and #7 as the square root of (22.5 x EPS x BVPS). This price is popularly known as the Graham number. NOTE: EPS must be the average of EPS for the last three years
  - [Classic Graham Screener](http://www.serenitystocks.com/screener)
- Strategy 3: Enterprising Grade Stocks... Summarized from Chapter 15 of The Intelligent Investor - Stock Selection for the Enterprising Investor:
  - [Note: For issues selling at P/E multipliers under 10]
  - 1-A. Current assets at least 1 1⁄2 times current liabilities.
  - 1-B. Debt not more than 110% of net current assets.
  - 2. Earnings stability: No deficit in the last five years covered in the Stock Guide.
  - 3. Dividend record: Some current dividend.
  - 4. Earnings growth: Last year's earnings more than those of 1966.. [Note: This corresponds approximately to the earnings of 2007 today]
  - 5. Price: Less than 120% net tangible assets
  - Graham price for a stock meeting Enterprising conditions: the lower of 120% net tangible assets (book value), or 10 times current earnings. Combine the two - as Graham did for the Defensive Price - to yield a price calculation similar to the Graham Number. Let's call this the Serenity Number. Square root of 10 x 1.2 x EPS x BVPS (Book Value Per Share)... NOTE: EPS must be the average of EPS for the last three years

## Graham Stock Investing Checklist

- An earnings-to-price yield at least twice the AAA bond rate
- P/E ratio less than 40% of the highest P/E ratio the stock had over the past 5 years
- Dividend yield of at least 2/3 the AAA bond yield
- Stock price below 2/3 of tangible book value per share
- Stock price below 2/3 of Net Current Asset Value (NCAV)
- Total debt less than book value
- Current ratio great than 2
- Total debt less than 2 times Net Current Asset Value (NCAV)
- Earnings growth of prior 10 years at least at a 7% annual compound rate
- Stability of growth of earnings in that no more than 2 declines of 5% or more in year end earnings in the prior 10 years are permissible.

## Graham Value Investing (from Cabot)

Here are Benjamin Graham's seven time-tested criteria to identify strong value stocks:

- Criteria #1: I look for a quality rating that is average or better. You don't need to find the best quality companies--average or better is fine. Graham recommended using Standard & Poor's rating system and required companies to have an S&P Earnings and Dividend Rating of B or better. The S&P rating system ranges from D to A+. I try to recommend stocks with ratings of B+ or better, just to be on the safe side.
- Criteria #2: Graham advised buying companies with Total Debt to Current Asset ratios of less than 1.10. In value investing it is important at all times to invest in companies with a low debt load, especially now with tight lending in a weak economy. Total Debt to Current Asset ratios can be found in data supplied by Standard & Poor's, Value Line, and many other services.
- Criteria #3: I check the Current Ratio (current assets divided by current liabilities) to find companies with ratios over 1.50. This is a common ratio provided by many investment services and is especially important now, because you want to make sure a company has enough cash and other current assets to weather any further declines in the economy.
- Criteria #4: Criteria four is simple. Find companies with positive earnings per share growth during the past five years with no earnings deficits. Earnings need to be higher in the most recent year than five years ago. Avoiding companies with earnings deficits during the past five years will help you stay clear of high-risk companies.
- Criteria #5: Invest in companies with price to earnings per share (P/E) ratios of 9.0 or less. I am looking for companies that are selling at bargain prices. Finding companies with low P/Es usually eliminates high growth companies, which should be evaluated using growth investing techniques.
- Criteria #6: Find companies with price to book value (P/BV) ratios less than 1.20. P/E ratios, mentioned in rule 5, can sometimes be misleading. P/BV ratios are calculated by dividing the current price by the most recent book value per share for a company. Book value provides a good indication of the underlying value of a company. Investing in stocks selling near or below their book value makes sense.
- Criteria #7: Invest in companies that are currently paying dividends. Investing in undervalued companies requires waiting for other investors to discover the bargains you have already found. Sometimes your wait period will be long and tedious, but if the company pays a decent dividend, you can sit back and collect dividends while you wait patiently for your stock to go from undervalued to overvalued.

## Warren Buffett Investing

- From The New Buffettology
- Buy businesses that fulfill a repetitive consumer need. Produce products or services that a consumer buys over and over and over. Fast food, Advertising, Cleaning Services, Pest Control, Security Services, Low cost producers of products that consumers must buy at least once in their lifetime (jewelry, furniture, insurance, carpets)
- ROE - Above 12% and consistent (1 down year is ok but avoid the whipsaw all over)
- Return on Capital - ROE can be propped up by buying back shares. ROC cannot. Net Earnings/Total Capital. Consistency is key. 12% or better
- Historical EPS - Consistent. Increasing.
- Debt - Relatively low Long Term Debt. Long Term Debt less than 5 x Earnings.
- Right Product/Service (See above)
- Stay away from companies with organized labor
- Ability to raise prices to match inflation of raw materials. Horrible to be a in a business where materials are increasing but the competition is so fierce that the company can't raise prices. (Airlines)
- Right Operational Costs: Want companies that do NOT have to spend a large portion of retained earnings to maintain their operations. Calculation: Determine total EPS over 10 year period. Then subtract total dividends paid out over same period. Total EPS - Total Div = Retained Earnings. Then calculate the difference in EPS between year 1 and year 10. Divide. Diff in EPS / Retained Earnings = RETURN ON RETAINED CAPITAL. Looking for numbers of 15% or better (he didnt specify an exact number but two clients he toughted as being good had 17%)
- Look for companies that are buying back shares.
- Increases in price and book value over the last 10 years.
- EXCELLENT Article on Valuing Stocks using Warren Buffett Approach [Read This](https://gbr.pepperdine.edu/2010/08/the-buffett-approach-to-valuing-stocks/)

## Dividend Investing

- from Sure Dividend - 8 Rules of Dividend Investing [Site](http://www.suredividend.com/8-rules-dividend-investing/)
- Quality Rule: 25 Years of Paying Dividend
- Bargain Rule: Rank Stocks by Dividend Yield
- Safety Rule: Rank Stocks by Payout Ratio (smaller is better)
- Growth Rule: Rank stocks by the lower of long-term earnings-per-share growth or dividend growth
- Peace of Mind Rule: Rank stocks by their long-term volatility and beta. See: [Site](https://us.spindices.com/documents/education/practice-essentials-sp-500-low-volatility-index.pdf%3Fforce_download%3Dtrue+&cd=1&hl=en&ct=clnk&gl=us) [Motley Fool Explanation and Calc](http://www.fool.com/knowledge-center/how-to-calculate-annualized-volatility.aspx)
- Overpriced Rule: Sell when the normalized P/E ratio is over 40.
- Survival of the Fittest Rule: Sell when the dividend payment is reduced or eliminated.
- Hedge Your Bets Rule (Diversify): Build a diversified portfolio over time. Use The 8 Rules of Dividend Investing to rank high quality dividend growth stocks. Buy the highest ranked stock of which you own the least each month to build your diversified portfolio over time
- Fidelity
  - Jefferson Research
  - ValueEngine
  - Ford Equity Research
  - McLean Capital Management
  - GMI - ESG Analysis - Seems to be related to executive comp (?)
  - GMI - AGR Analysis - Accounting and Governance Risk

## MACD

- My Notes from Articles below....
- MACD Line is the EMA 26 - EMA 12
- MACD Signal: Simple... These basically happen when EMA 26 and 12 Cross... I call these "simple" because a lot of people just watch for crosses of Moving Averages so I don't see how this is much of an improvement.... It uses EMA vs MA... and the timeframes are different.... Nothing wrong with this but it may "get you into the trade later than other signals"
  - MACD Crosses above zero line... BUY
  - MACD Crosses below zero line... SELL
- MACD Signal: Using MACD and Signal (Signal is 9 day EMA of MACD)
  - When MACD crosses above Signal.... Potential BUY
  - When MACD crosses below Signal.... Potential SELL
- MACD Signal: Histogram: MACD Histogram is simply the difference between the MACD line (blue line) and the MACD signal line (red line)
  - When the MACD Histogram is increasing.... It means the investment is moving strongly in a direction
  - When the MACD Histogram is decreasing or staying flat.... the market is slowing down and might be warning of a possible reversal
  - Finding the Peak of Histogram and Trough (Bottom) of Histogram are good ways to identify the Peak of Investment Price and Bottom of Investment Price
- The Histogram is the earliest Potential Trigger, Followed by MACD/Signal Crossovers, Followed by MACD Line crossing above/below Zero!!!!
- Other Indicators... If the Investment Prices is going Higher but MACD line isn't that's called a divergence and can be a sign that things are about to falter.. Similarly, if the Investment is making "Higher Lows" that is generally considered positive... BUT... if MACD line is heading lower... bad sign

Read more at: <https://commodity.com/technical-analysis/macd/> Read more at: <https://commodity.com/technical-analysis/macd/>

- [Good Explanation of How to Use It](https://www.tradeciety.com/tips-how-to-use-the-macd/)
- [How to trade using MACD](https://tradingsim.com/blog/macd/)
- [Really Good Explanation of MACD Signals and Potential Signal](https://commodity.com/technical-analysis/macd/)
- [MACD RESULTS!!!!](https://chrischow.github.io/dataandstuff/2018-10-28-how-not-to-invest-macd/) This guy traded 80 different MACD strategies (changing frequency of signals and hold time) for each hundreds of stocks.... Basically says MACD doesn't work....

## Investment Research

- [StockCharts PerfCharts](http://stockcharts.com/freecharts/perf.php?BIL) shows performance of an investment over a period of time.... to see multiple investments compared... just enter tickers separated by comma.... Use for Dual Momentum
- S&P Global NetAdvantage - TONS of INFORMATION.... Financial Statements... Income, Balance, Cash Flow... Access via Boston Public Library bpl.org
- [RapidAPI](https://rapidapi.com/category/Finance) "Hub" for all of the APIs that exist... good way to find other sources for Financial Statements (eg: Balance Sheet, Income Statement, Cash Flow Statement)
- [[Python#Technical_Analysis]] Python Technical Analysis - Candlestick Recognition..... MACD Graph.... etc
- [AlphaVantage](https://www.alphavantage.co/documentation/) API for prices and everything else.... LOTS recommend it!
  - There is a python package alpha_advantage... gets prices.. up to minute by minute... does technical indicators...
  - I have an API key for this.... Have 10+ years of earning... Does not have Free Cash Flow.... 500 requests a day... 5 requests per minute....
- [Creating Kiwi Trendline](https://stackoverflow.com/questions/43769906/how-to-calculate-the-trendline-for-stock-price) Uses Python
- Historical Prices
  - [Stock and ETF Data](https://www.kaggle.com/borismarjanovic/price-volume-data-for-all-us-stocks-etfs) 700MB... data from Inception through 2017
- Downloadable Tickers Ticker Stock Files
  - [EODData](https://eoddata.com/symbols.aspx) USE THIS! I registered.. Able to download all the symbols by exchange
  - [ADVFN](https://www.advfn.com/amex/americanstockexchange.asp?companies=A) This has the listing for each exchange.. Dont see download but could write a script..
  - [Finviz](https://finviz.com/screener.ashx) This has all 7800 stock.. Export Button at the bottom of the screen.... BUT.. costs $25 per month. You could write a script to go through each page and download
  - [Russell 2000](https://www.suredividend.com/russell-2000-stocks/#excel) enter fake email
  - [[ftp://ftp.nasdaqtrader.com/symboldirectory/|Nasdaq Listings]] . 3500 Nasdaq Listing
  - [<https://bsym.bloomberg.com/search#>!?page=1&sort=EXCH_CODE&filters=ID_BB_SEC_NUM_DES:..HCR~SECURITY_TYP:..STOCK&marketSector=Equity&facets= Open Figi] didnt spend a lot of time on it... but looks like you can get every symbol from every exchange around the world.. You can download 5000... need to figure out how to filter so you see first 5000.. Write a script
  - [8000 Stocks](https://www.kaggle.com/tsaustin/us-historical-stock-prices-with-earnings-data/version/8)
  - [NYSE Listing](https://www.nyse.com/listings_directory/stock) but cant seem to download
  - 
- Place to get dividend rates and payout ratios
  - [seeking alpha](https://seekingalpha.com/symbol/MCK/dividends/dividend-safety)
  - [StockRow](https://stockrow.com/ZTS/financials/metrics/annual)great data... historical info
  - [Yahoo](https://finance.yahoo.com/quote/ZTS/key-statistics)
  - [Morningstar](https://financials.morningstar.com/ratios/r.html?t=0P000003HQ&culture=en&platform=sal) but doesnt use ticker
- [FastGraphs](https://app.fastgraphs.com/): Most on SeekingAlpha use it. Paid site $150 (?) for basic for the year. Has 20 years of dividend information.
- Estimize: [Site](https://www.estimize.com) earnings numbers.. Crowd Sourced
- AOL has 10 years of financial from Morningstar! [Click Here](http://www.aol.com/stock-quotes/)
- Boston Public Library - Access via OCLN - Has Morningstar and ValueLine!
- Gale Business Business Insights (Access via Reference in OCLN.org).
  - They have SWOT analysis on 1000 different companies
  - Full history on companies.. Changes under different management. Aquisitions.
  - 6 Years of Financial Data. Ability to compare companies. Very detailed. Tons of Ratios.
  - Marketshare and Industry Reports have write-up of the industry. Leaders.
- [Low Risk Investing](http://low-risk-investing.com/) Enter 12 symbols and it'll tell how your portfolio compares to SP500
- AmigoBulls - 10 years of financial data. Free. Just register. Seems very good.
- Jitta - financial site. Jitta score.
- YChart - 10 years of financial data. 7 day trial. cannot download as part of the trial. Cost of plans is not listed.
- Standard And Poors - For Credit Ratings: [WebSite](https://www.standardandpoors.com/en_US/web/guest/ratings/ratings-actions)
- Value Line is excellent
  - They also have free reports of the Dow 30 (eg Disney, Alcoa) on their site [Click](http://www.valueline.com/Dow30/index.aspx)
  - Stock screener is also very good (although somewhat limited): [Click](https://research.valueline.com/screener/stock)
- [gurufocus](http://www.gurufocus.com/) Must subscribe ($350/yr) to get 15 year and 20 year Financial Data downloads. Site displays 4 years of annual data but blurs out the rest.
- [StockRow](https://stockrow.com/ROP/financials?d=y&s=income) Has 10 year financial data. Excellent info. Red Flags. Snapshot with graphics of key info
- [ADVFN](http://www.advfn.com) Incredible Data. 10 Year Financials. They show 5 years at a time but you can go back 20+ Years. TOTALLY Free. IncSmt, BalSheet, CashFlow and Ratios are all on a single page.
- [MSDN](http://investing.money.msn.com/investments/financial-statements?symbol=AAPL) Only shows 4 years of financial data
- Schwab has Morningstar Reports for each Stock.
- Morningstar: Best 10 year information. Best Financial Statements. Full Narratives/Write-ups on Stocks. 10y High/Low Prices by Year (Under Performance). $199 for 1 year. $349 for 3 years.
- [Yahoo Analyst Estimates - Rev, EPS](http://finance.yahoo.com/q/ae?s=ge+Analyst+Estimates)
- [SeekingAlpha](http://seekingalpha.com/)
- Technicals
  - MACD
  - StockTa [Link](http://www.stockta.com/cgi-bin/analysis.pl?symb=RIO&cobrand=&mode=stock)
  - StockCharts [Link](http://stockcharts.com/h-sc/ui)
- Fidelity
  - Jefferson Research.... <http://research2.fidelity.com/fidelity/research/reports/pdf/getReport.asp?feedID=277&docTag=SBUX>
  - ValueEngine
  - Ford Equity Research
  - McLean Capital Management
  - GMI - ESG Analysis - Seems to be related to executive comp (?)
  - GMI - AGR Analysis - Accounting and Governance Risk
- E*Trade
  - S&P is pretty good and includes commentary around their rating
  - Reuters has a lot of different ratings (eg - operational, fundamental). Does not offer a lot of commentary
  - Credit Suisse - Includes price targets. The ratings is in the PDF a lot of times so even if the link on the page doesn't look like they ranked it they probably have.
- Schwab
  - Morningstar Equity Analyst Report
  - Credit Suisse
  - Ned Davis Research Report
  - S&P Capital IQ's Stock Report
  - Market Edge Second Opinion® Weekly

## Signals

- ADX above 30 strong trend exists (can be up or down)
- DI+ crosses above DI- = Buy.. ADX must be above both. Mark high stock price of the day of the cross. Once stock moves above that price.. BUY. Others say that the DI crosses can happen in advance of the ADX move above 30
- Moving averages - look for layering (stacking) on top of each other (fastest on top, slowest on the bottom)
- MACD - See MACD section on this page
