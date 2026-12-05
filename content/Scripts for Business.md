---
title: Scripts for Business
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Stock Technical Analysis

- `python3 screenScrapeBPLValueLine.py` This will get info from ValueLine at BPL
- `python3 screenScrapeExtractDataFromVL.py` This consolidates all the files downloaded from ValueLine
- `./valueLineFTP.sh` OR\.... FTP (using FileZilla) to AWS (HOME folder).. file: ValueLineFinalResults-FINAL.csv
- ssh to AWS\...
- `cd /var/www/html/stockTechnicalAnalysis/`
- `php artisan db:seed --class=StocksTableSeederValueLine` this takes the file and applies it to database
- next file\... back on the mac book\....
- `python3 screenScrapeYahoo.py --forceReload True` 2026-01: Moved this to the Code/app_stock/app folder
- `python3 screenScrapeExtractDataFromYahoo.py` this extracts data from the pages downloaded from yahoo
- `./yahooFTP.sh` OR\.... FTP file to AWS\.... file: yahoo_stock_data.csv
- ssh to AWS\...
- `cd /var/www/html/stockTechnicalAnalysis/`
- `php artisan db:seed --class=StocksTableSeederYahoo`

## Screen Scraping Error

- selenium.common.exceptions.SessionNotCreatedException: Message: session not created: This version of ChromeDriver only supports Chrome version 92

Current browser version is 94.0.4606.71 with binary path /Applications/Google Chrome.app/Contents/MacOS/Google Chrome

- [[Python#Selenium "Fix... See Selenium section in Python Page of this wiki"|Fix\... See Selenium section in Python Page of this wiki]]

## Adding a New Ticker

- get into MySQL\... `insert into stocks (ticker,company_name) values ('PAGP','Plains GP Holdings, L.P.');`
- add ticker to the Ticker file\...DOUBLE CHECK THE FILE NAME!
  - `nano /efs/stocks/tickers/Ticker-VL-V05-Final.csv`
- run split ticker `./splitFileIntoMultipleFiles.py` this will take ticker file and create 10 separate ticker files (these ticker files are used by the chart script)
- get prices `./getStockPricesSaveAsCSV.py --forceRefresh True --ticker PAGP`
- generate technicals `./stockTechnicalAnalysis.py --ticker PAGP`
- save the results to database: `./stocksCSVtoMySQL_StockDetails.py`
- generate ValueLine and Yahoo files (see above)
- Optional Steps (these aren't necessary\.... but if you want to see results immediately)
- generate chart `./stockChartsWithTrend1.py --ticker PAGP`
- synch chart files to the web directory `./runStockSyncCharts.sh`
