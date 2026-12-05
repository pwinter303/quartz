---
title: Python
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Tips

- See \@Python-Examples in the Script folder

## Git

- [Adding Git to Atom](https://stackoverflow.com/questions/52608185/add-git-remote-to-atom)

## bpython

- found in 2022-12: pretty cool\... all command line\... but it shows you the methods available\... eg: if you're using yfinance and create Ticker object.. it will show you all the properties/methods

- to run: bpython
- ctrl + r = rewind

- F8 - writes the session to pastebin

- F7 open editor showing all your code..
  - do F7\... at the bottom of the page will be the file that was generated\... cp \<file\> \~/Scripts/junk.py this will give you all the code all the output appears as comments\...
  - to remove comments.. In Visual Code\... Command + Shift + P (to open extension)\... select \"Remove All Comments\" (extension that I previously installed)

- 

  :   qa to quit\... or :q!

- exit() to end

- ctrl + l = clear screen\....

- when doing a \"FOR\" loop\... once you're done entering the code within the for loop\.... hit ENTER two times to exit the loop\...

- Module Not Found Error\....
	- I searched using KIRO... and the easiest solution is just to run bpython from the folder that contains the script
	- Another option (within bpython) run:
		- import sys
		- sys.path.insert(0, '/Users/paulwinter/Scripts')
	- OLDER NOTES - I did this a couple years ago but then noticed that "export" statement was commented out... I think it was causing issues with KIRO
	- bpython uses PYTHONPATH to search for modules
	- nano .bashrc
	- ADD this to be able to import scripts from the Scripts folder\... for example plwFunctions: export PYTHONPATH=\"\$HOME/Scripts\"
	- then.. do this to reload the bashrc file: source \~/.bashrc
	- after this should be able to run this command and see the Scripts folder: echo \$PYTHONPATH

- not sure if bpython runs under a different id.. but I've found it's necessary to fully qualify paths in modules\...
  - for example in plwFunctions\... I had to change the config file like it's spelled out below\...
  - FROM: def getConfig(fName ='stockConfigFile.txt'):
  - TO: def getConfig(fName ='/Users/paulwinter/Scripts/stockConfigFile.txt'):

## MU Editor

- Installed on the MBP\... interactive Python IDE and debugging\... allows you to step through the code\...
- Installing 3rd party modules\...
  - click on the settings icon (at the bottom right) on the mu-editor
  - click on the \"Third Party Packages\" tab
  - on a new line in the text box, write the name of the package you wish to install and then click OK

## CodeCommit

- versioning\... AWS git solution\.... see commands on separate page within this wiki

## Learning Python

- [Interactive Python](https://www.w3schools.com/python/trypython.asp?filename=demo_json) great for quickly building code and seeing the results in the browser
- [DeftStack](https://www.delftstack.com/howto/python/) This is really good to learn python.. not just syntax\... but how to do things
- Best GitHub Repositories\....
- [TheAlgorithms](https://github.com/TheAlgorithms/Python)
- [vinta](https://github.com/vinta/awesome-python)
- [TensorFlow](https://github.com/tensorflow/tensorflow)
- [tuvtran](https://github.com/tuvtran/project-based-learning#python)

## yfinance

- Great package..
- import yfinance as yf
- to get option price history: yf.Ticker('F250912P00011500').history('max')

## AWS Spot/Fargate

- [Running Python Selenium on AWS Fargate](https://medium.com/@sshevlyagin/run-a-python-selenium-web-scraper-on-aws-fargate-5a84a54d042e)
- [Same as above but Not the Medium Version](https://blog.shevlyagin.com/2019/08/09/run-a-python-selenium-web-scraper-on-aws-fargate/)

## BOTO3

- use this to access S3 buckets\.... an alternative to this is to install s3cmd which is used in shell scripts or just the command line.. I think boto3 will be nice because it's integrated within python\... so you can pull down a file from s3 and immediately put it in a data frame\...
- boto3 will use credentials stored in \~/.aws/credentials (note .aws is a directory)\... copy the settings from ec2

## Sudo / Root

- Issue: when running sudo python3 script.py \-- it would NOT find the modules installed under ec2-user
- this shows paths used by different users: python3 -c \"import sys; print(sys.path)\" or sudo python3 -c \"import sys; print(sys.path)\" run both to see the differences..
- To resolve the issue: ???

## Python Bash Script

- [READ THIS](https://www.google.com/search?hl=en&q=simple%20cron.d%20example%20to%20run%20a%20bash%20shell%20that%20runs%20python)

## AWS/EC2

- 2025-08: Installing 3.9 on AWS
  - `cd /tmp`
  - `sudo yum install sqlite-devel`
  - `wget `[`https://www.python.org/ftp/python/3.9.19/Python-3.9.19.tgz`](https://www.python.org/ftp/python/3.9.19/Python-3.9.19.tgz)
  - `tar -zxvf Python-3.9.19.tgz`
  - `cd Python-3.9.19`
  - `sudo ./configure --enable-optimizations`
  - `sudo make altinstall`
  - Had a ton of problems with sqlite3 not being found/installed\.... and once I installed this it resolved it: `sudo yum install sqlite-devel`
  - 
  - cd /usr/bin
  - sudo ln -sf /usr/local/bin/python3.9 python3
  - The above step updates the symbolic link used by ALL USERS (INCLUDING SUDO) to point the new Python Version!
  - ALL OF THE STUFF BELOW ALLOWS Python3 to point to the new version\.... but I think it's all unnecessary as long as long as you do the above step\....
  - 
  - echo \"alias python3='/usr/local/bin/python3.9'\" \>\> \~/.bash_profile
  - echo \"alias pip3='/usr/local/bin/pip3.9'\" \>\> \~/.bash_profile
  - source \~/.bash_profile
  - echo \"alias python3='/usr/local/bin/python3.9'\" \>\> \~/.bashrc
  - echo \"alias pip3='/usr/local/bin/pip3.9'\" \>\> \~/.bashrc
  - source \~/.bashrc
  - Check it.. python3 -V
  - Check it.. pip3 -V
  - sudo su -
  - echo \"alias python3='/usr/local/bin/python3.9'\" \>\> \~/.bash_profile
  - echo \"alias python3='/usr/local/bin/python3.9'\" \>\> \~/.bashrc
  - source \~/.bash_profile
  - source \~/.bashrc
  - If you don't do the sudo and echos then when cron tries to run it\... it'll likely fail\...
- OLDER INSTALLS\....
- `sudo yum install python3`
- `sudo yum install python3-devel`
- 2021-03-22: Installed python38\... to use pip it is: pip-3.8 (instead of the normal pip)
- tried to install the requirements file but hit this error: \"Python.h: No such file or directory compilation terminated.\"
  - Solved by installing the development libraries:
    - `sudo yum install python-devel`\# for python2.x installs
    - `sudo yum install python3-devel`\# for python3.x installs
- ran into this error\... ta_defs.h: No such file or directory\.... have to install the ta lib binaries\... See link in the section below for how to install
- TALIB Error: ImportError: libta_lib.so.0: cannot open shared object file: No such file or directory
  - created this file: /etc/ld.so.conf.d/talib.conf and added this contents to it: `/usr/lib/libta_lib.a`
  - Then ran `sudo ldconfig`
  - got the idea from:[Here](https://stackoverflow.com/questions/45406361/importerror-libta-lib-so-0-cannot-open-shared-object-file-no-such-file-or-dir) the ldconfig links libraries\... so by adding the that conf file.. when ldconfig is executed\... it links the libta_lib.a and makes it available to python\...
- trying to run talib function\... error: \"ValueError: numpy.ndarray size changed, may indicate binary incompatibility. Expected 88 from C header, got 80 from PyObject\"
  - [credit goes here\....](https://stackoverflow.com/questions/66060487/valueerror-numpy-ndarray-size-changed-may-indicate-binary-incompatibility-exp)
  - sudo pip3 uninstall numpy
  - sudo pip3 install numpy

## Google Spreadsheet

- Good How To without using API (view page in Incognito to get around Medium paywall: [Article](https://medium.com/geekculture/2-easy-ways-to-read-google-sheets-data-using-python-9e7ef366c775) also see googleSheet.py in Scripts folder on MBP

## TA-LIB or TALIB

- 2025-08-27: copied the installed talib over to the venv for app_stocks
- 2025-08:
  - MUST install TA-LIB first\.... [TA-Lib Instructions](https://ta-lib.org/install/#linux-debian-packages)
  - These were the instructions in 2025-08\... but check the LINK above to make sure it has not changed\....
  - `cd /tmpwget `[`https://github.com/ta-lib/ta-lib/releases/download/v0.6.4/ta-lib-0.6.4-src.tar.gz`](https://github.com/ta-lib/ta-lib/releases/download/v0.6.4/ta-lib-0.6.4-src.tar.gz)
  - `tar -xzf ta-lib-0.6.4-src.tar.gz`
  - `cd ta-lib-0.6.4`
  - `./configure`
  - `make`
  - `sudo make install`
  - `pip3 install TA-LIB`
- Older Info
  - TA-Lib/TALIB\..... [1](https://artiya4u.medium.com/installing-ta-lib-on-ubuntu-944d8ca24eae) Before you install it for Python you have install the TA-Lib software (instructions in the link)

## Info

- no gcc compiler \"no acceptable C compiler found in \$PATH\" `sudo yum groups install "Development Tools"`
- When Python is upgraded\.... all the modules that were imported are no longer valid and have to be imported again\... the command below will do an import using a list of modules that is in the requirements.txt file

<!-- -->

    pip3 install -r requirements.txt

ON LINUX!!! / AWS \-\-\--\>\>\>\>

    sudo pip3 install -r requirements.txt

(if you don't do sudo it has issues and gets installed on the home directory

- To get a list of installed modules

`pip3 freeze` or `pip3 list`

- Export modules to a requirements file to use on other systems.. or after an upgrade `pip freeze > requirements.txt`
- Macbook Pro has Python 2 and 3 installed\.... Use 3 (Python 2 is going away after 2020\... or at least unsupported)
- [Python TA-Lib Candlestick Pattern Matching](https://www.youtube.com/watch?v=QGkf2-caXmc&ab_channel=PartTimeLarry) You Tube\...
- to list the type of variable:
      print('macd type: ',type(macd))
- [Great Article on DataFrame Index](https://www.datacamp.com/community/tutorials/pandas-multi-index) Also covers multiple indices\.... and explains group by\... and how to generate charts with a couple lines of code\.... Very good

## WebScraping

- [[Web Scraping#Playwright "Playwright"|Playwright]]
- Selenium: Using xPath [Looping through Groups of Elements](https://stackoverflow.com/questions/27006698/selenium-iterating-through-groups-of-elements) [Great Overall Article on xPath - VERY GOOD](https://www.lambdatest.com/blog/complete-guide-for-using-xpath-in-selenium-with-examples/)
- 403 Error During Selenium Login (happened for BJs site): [Solution](https://stackoverflow.com/questions/66989755/getting-403-when-using-selenium-to-automate-checkout-process) used in this script: bjsCouponsSelenium.py
- Downloading Files: [Great Article](https://scripteverything.com/download-pdf-selenium-python/) How to set up preferences in ChromeDriver/Selenium so instead of opening a pdf in a new tab the file is automatically downloaded\... used this in the script to download value line pdfs: screenScrapeBPLValueLinePDFs.py
- Selenium is best for simulating browser activity\...\... Login Buttons, Clicking, etc
- Beautiful Soup4 is great for screen scraping\...
- Best idea\... use Selenium to login and clicks to get to page that you want\.... Then use Beautiful Soup to extract
- [StackOveflow](https://stackoverflow.com/questions/50633050/scrape-tables-into-dataframe-with-beautifulsoup) Extract Tables with Soup, Convert to Pandas DataFrame\... 2 lines of code!!!
- 2021-10-08: Yahoo calls were acting very strange\... paste URL into browser and the info would be find\... try and do it via Python script and it'd get a 404\.... found user-agent is required

<code> headers = {

`   "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"`\
`                 "(KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19582"`

} req = requests.get(url, headers=headers) </code>

## Extracting Data from PDF

- [PyPDF2 Tutorial](https://wellsr.com/python/read-pdf-files-with-python-using-pypdf2/)
- [StackOVerflow](https://stackoverflow.com/questions/57939472/what-is-the-best-way-to-extract-data-from-pdf)
- Seems like Camelot is the way to go\... to get tabular data
  - [Documentation](https://camelot-py.readthedocs.io/en/master/)
  - `pip3 install "camelot-py[base]"`
  - `pip3 install opencv-python`
  - Camelot requires Ghostscript: `brew install ghostscript tcl-tk` ACTUALLY.. DO THIS: `pip3 install ghostscript`
  - flavor: stream looks for spaces\.... lattice looks for lines\....

## Beautiful Soup

- `pip3 install beautifulsoup4` installing\.... note the \"4\" to get the latest version
- [Beautiful Soup](https://www.tutorialspoint.com/beautiful_soup/index.htm)
- [Login](https://izziswift.com/how-to-scrape-a-website-which-requires-login-using-python-and-beautifulsoup/) Gives 5 different options for getting through login pages\... Selenium, BeautifulSoup, Straight Python, etc
- Good Code: screenScrapeExtractDataFromYahoo.py, screenScrapeExtractDataFromVL.py
- See \"WebScraping\" in section above on getting data from tables and other beautiful soup stuff\.....
- BS is great for getting tags and tables (if they're coded as table in the HTML)\... it gets a little trickier as sites start to use DIV to define tables\... I used BS in the ROIC.AI screen scraper script (that site uses DIVs for tables). I went into the ROIC.AI page and then did INSPECT (Chrome Tools) and found the HTML that started the section that held the table. I printed that out\... and then traced through the HTML and developed the BS/Python script\... basically using tag.children and listIter.\_\_next\_\_() to move to the code that holds the rows and columns of the table\.... see that script for more detail\...

## Selenium

- `pip3 install -U selenium` -U means upgrade to the latest version
- BEST\.... Use the Selenium IDE to record keystrokes in Chrome\... Then export the test case (right click) and select Python\... That'll create a file with all the commands that can be run in a python script
- NOTE, NOTE, NOTE\..... Do this to get new version of chromedriver\.....
  - TRY RUNNING ./updateChromeDriver.sh (from the scripts folder)\.... This should download the current stable version\... unzip it\... move it to the right folder\... and make it executable\...
  - [Go to this site](https://sites.google.com/chromium.org/driver/) and find the version of chrome that you're using (in the browser) and download that version\... want CHROMEDRIVER (not Chrome, or Headless) and you want the Mac-x64 version
  - Download it and Extract it\... Copy chromedriver to /Downloads folder (manually)
  - and move the file to: /usr/local/bin\.... command: `mv ~/Downloads/chromedriver /usr/local/bin/`
  - also need go into finder and open the chromedriver file or you'll get the pop up about the file can't be trusted because it came from untrusted site
  - [Old Site for Chrome Drivers\... this will be deprecated soon](https://sites.google.com/a/chromium.org/chromedriver/downloads)
- [Documentation on Selenium](https://selenium-python.readthedocs.io/locating-elements.html)
- [[Programming#Selenium Documentation "Selenium Info on This Wiki"|Selenium Info on This Wiki]] it's from 2018 but probably still relevant

## Pandas to Get WebPage

- Using Pandas

<!-- -->

    #Data about Cricket World cup
    URL = "https://en.wikipedia.org/wiki/Cricket_World_Cup"
    tables = pd.read_html(URL)
    print("There are : ",len(tables)," tables")
    print("Take look at table 0")
    print(tables[0])

## Pandas DataFrames

- [Applying IF condition to dataframes](https://datatofish.com/if-condition-in-pandas-dataframe/)
- dateindex [Select Dataframe rows between two dates](https://stackoverflow.com/questions/29370057/select-dataframe-rows-between-two-dates) selecting rows using the date in the index of the dataframe `stockPrices = stockPrices.loc['2020-12-10':'2021-6-10']`
- `dfTemp.iloc[endRec].name` this returns the index value for the record \# endRec
- get index position for a given index value`base = df.index.get_loc("2021-11-22")`
- grab the record before and after the one that you found `mask = pd.Index(base).union(pd.Index(base - 1)).union(pd.Index(base + 1))`
- Keep these columns\... drop all the others\.... `dfMerged = dfMerged`[[`'RetentionRate', 'vl_projected_eps_growth_3to5_years', 'roc_current', 'roc_projected', 'dividend_growth_rate_1year', 'average annual dividend yield est'`]]
- Drop columns\... drop columns 'col3' and 'col4' \-- `df[df.columns[~df.columns.isin(['col3', 'col4'])]]`
- Rename Column/Heading: `rankings_pd.rename(columns = {'test':'TEST'}, inplace = True)`
- Read in csv from website.. skip 3 rows\... no headers\...`df = pd.read_csv(url,skiprows = 3,header=None)`
- Add column names/headers\...pdColumnHeadings.columns is panda series\... but array of names should work too.. `df.columns = pdColumnHeadings.columns`
- Merge DataFrame`dfMerged = pd.merge(dfRetentionRate, dfValueLineInfo, on = "ticker", how = "left")` very similar to sql\... how is left, right, inner etc\...
- set index `dfStocks = dfStocks.set_index('ticker')`
- `df = pd.read_csv('~/Documents/stocks-FCF-results-full-population.csv', index_col= [0])` - read csv set index to the 1st column
- `df = pd.DataFrame(dictResult, index = [ticker])`
- `df.set_index('ticker')`
- Convert a dictionary of Key/Value into DataFrame and make the keys the Index\...
  - `INFO = pd.DataFrame(list(INFO.items()))`
  - `INFO = INFO.set_index([0])`
- Reverse Order of Pandas DF and Iterate through it
  - for ix, val in depreciation.iloc\[::-1\].items():
  - print(ix, val)
- [Percentage Change](https://www.statology.org/pandas-percent-change/) LOOK INTO THIS MORE\.... You can do SOOO many things with a column of data in a DF\... diff(), sum(), mean(), etc

## Pandas Series

- Filter series\... in the case below\.... include records where x does NOT equal 1\... 2 ways to do it\...
- option 1:

`test = { 383: 3.000000, 663: 1.000000, 726: 1.000000, 737: 9.000000, 833: 8.166667 } pd.Series(test).where(lambda x : x!=1).dropna()`

- option 2:

<code> test = { 383: 3.000000, 663: 1.000000, 726: 1.000000, 737: 9.000000, 833: 8.166667 }

s = pd.Series(test) s = s\[s != 1\] </code>

## Pandas Info

- where d is series or data frame
- d.index
- d.columns
- d.keys
- d.info
- d.values

## Pandas Stuff

- `d.diff()` - calculates the difference between each of the records
- `d.count()` - count records
- `d[d.values>0]` - get records where values is GT 0\... this works when there's just an index and a column of data
- `d.values>0` returns true or false array based on whether the record value is GT 0
- `d['ColumnName']>0` same as above but uses column name..
- `df[(df['ProjEarnings']>11) & (df['vl_safety']<3)]` Filtering with multiple columns\... Each criteria needs to be wrapped with ()
- `df`[[`'ProjEarnings','vl_safety','Div Yield','Chowder Number'`]]`.loc['AAPL']` retrieve columns names were the index equals 'AAPL'
- `df`[[`'ProjEarnings','vl_safety','Div Yield','Chowder Number'`]]`[(df['ProjEarnings']>25) & (df['vl_safety']<3) & (df['Chowder Number']>8)]` Combination of selecting columns\... and providing filters..
- Selecting Certain Columns of Data Frame based on Values\...
  - In this case\..... df.loc\['periodType'\].values == '12M' .. returns an array of True or False depending on whether the column has 12M in it for the index of 'PeriodType'\... You can actually just pass True/False for each of the column\... but this does it dynamically\...
  - I think the \":\" says take ALL rows\...
  - df.loc\[: ,df.loc\['periodType'\].values == '12M'\]

## Pandas Group By

- where d is a dataframe or a series.. and the index is a datetime\... you can also do count() instead of sum
- dG = d.groupby(d.index.year).sum()
- get Max Closing Price by Year\... and return Closing Price.. Index is a DateTimeIndex :df.groupby(df.index.year).max('Close')\['Close'\]

## Dictionaries

- merge \-- dictOne = dictOne \| dictTwo
- merge \-- dictOne = dictOne \| This can be a function that returns a dictionary\....

## Installing Modules/Packages

- 2023-03-01: On AWS found that getStockPricesSaveAsCSV.py would fail when running under cron (root/sudo) but work when I ran it as the regular ec2-user. Did sudo su (to get to root) and ran: pip3 freeze and found the version of yFinance was really old\... then ran the same command as ec2-user and found yFinance was the new version\.... under sudo su\... ran `pip3 install --upgrade yfinance` to install new version under root\.... NOT SURE IF THIS IS RIGHT\... feels like maybe the Cron jobs should be running under ec2-user instead ??????

-  pip3 install pandas 

  or on AWS pip-3.8 install pandas

- on the mac tried to do pip3 install mysql and got an error\... xcrun not found\.... just had to install xcode command line tools by doing:`xcode-select --install`

- upgrade a module / package: `pip3 install --upgrade yfinance`

- To get a list of installed modules

`pip3 freeze` or `pip3 list`

- Export modules to a req

## Errors

- on AWS\... yfinance errors\... \"json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)\"
  - [upgrade yfinance](https://github.com/ranaroussi/yfinance/issues/783)
- 2022-12-22: AWS\... Error below\... when running the get stock prices\... solved it by removing the without rowid
  - File \"/home/ec2-user/.local/lib/python3.7/site-packages/yfinance/utils.py\", line 705, in \_\_init\_\_
  - self.conn.execute('create table if not exists \"kv\" (key TEXT primary key, value TEXT) without rowid')

## MySQL

- You can take the data from a dataframe and write it directly to MySQL [Article of how to do it](https://opentechguides.com/how-to/article/pandas/195/pandas-to-mysql.html) it's very simple\... Relies on: SQLAlchemy
- see code below\... hostname, dbname, uname and pwd are set prior to these statements

<!-- -->

    #Create SQLAlchemy engine to connect to MySQL Database
    engine = create_engine("mysql+pymysql://{user}:{pw}@{host}/{db}"
                    .format(host=hostname, db=dbname, user=uname, pw=pwd))
    # Convert dataframe to sql table
    df.to_sql('stocks', engine, index=False, if_exists='append')

- Using SQLAlchemy is really easy to get data from mySql into Data Frame\....

<!-- -->

    ###Create SQLAlchemy engine to connect to MySQL Database
    engine = create_engine("mysql+pymysql://{user}:{pw}@{host}/{db}"
                    .format(host=hostname, db=dbname, user=uname, pw=pwd))
    dfStocks = pd.read_sql('SELECT * FROM stocks', con=engine)
    dfStocks = dfStocks.set_index('ticker')

- [mysql connector](https://www.w3schools.com/python/python_mysql_select.asp) if you want to get data from mysql\... most recommend this\...

## Technical Analysis

- TA-Lib (this is the best) [Documentation](https://mrjbq7.github.io/ta-lib/)
  - Candlestick Pattern Recognition
  - [ThePatternSite](http://thepatternsite.com/rank.html) Ranks effectiveness of different Candlestick Patterns
- [TA-Lib](https://blog.evianzhow.com/explanation-of-candlesticks-pattern-recognization-in-ta-lib/) CandleStick Patterns Described\.... Bullish vs Bearish
- use in code:
      import talib as ta
- [MACD Getting Signals Out](https://stackoverflow.com/questions/47000495/python-finance-how-to-use-macd-indicator-for-signals-strategy)
- Z Score / Z_Score - See Script folder on MBP\... Looks at Mean price vs Current Price\... and Buy/Sell when it's 2 standard deviations away

## Charting

- [mplfinance](https://pypi.org/project/mplfinance/) All sorts of charts\.... CandleStick, OHLC
- [Styling Charts](https://github.com/matplotlib/mplfinance/blob/master/markdown/customization_and_styles.md)
- [Adding Studies - Charts to Candlestick](https://github.com/matplotlib/mplfinance/blob/master/examples/addplot.ipynb) READ THIS\... VERY POWERFUL! Could add MACD\... Could Add Candlestick Pattern Signals\.... Etc\... Etc
- [Plotting Multiple Charts Using Same X Axis](https://github.com/matplotlib/mplfinance/blob/master/markdown/subplots.md) See Panel
- [Adding Lines and Trendlines to Chart](https://github.com/matplotlib/mplfinance/blob/master/examples/using_lines.ipynb)
- [Save Chart to File](https://github.com/matplotlib/mplfinance/blob/master/examples/savefig.ipynb)
- [MACD Stacked with 2 other Example](https://github.com/matplotlib/mplfinance/blob/master/examples/panels.ipynb)
- [Colors](https://matplotlib.org/3.1.0/gallery/color/named_colors.html)
- [How to Edit The Fig](https://stackoverflow.com/questions/61547880/how-to-edit-the-fig-with-the-new-mplfinance-package)
  - This is a really good link showing/explaining Panels/Axes/Plots\...
  - fig, axlist = mpf.plot(data,\...,returnfig=True,\...)
  - axlist will be a list of axes corresponding to the panels from top to bottom, two axes per panel where the first is the primary axes and the next is the \_secondary axes. For example, if you have 3 panels then returnfig=True will return 6 Axes objects. axlist\[0\] and axlist\[1\] will be the primary and secondary axes, respectively, for panel 0. axlist\[2\] and axlist\[3\] will be the primary and secondary axes, respectively, for panel 1, etc.

## Geolocation

- Amazing how easy this is in python\.... and actually\... I guess the real easy part is the Open Street Map API that can be called in any language
- [Geolocation](https://www.geeksforgeeks.org/how-to-get-geolocation-in-python/) Get Lat/Lon for any address\... city\... etc\...
- [Open Street Map](http://project-osrm.org/docs/v5.5.1/api/#requests) API Documentation
- [Driving Distances](https://towardsdatascience.com/driving-distance-between-two-or-more-places-in-python-89779d691def#1c17) Using OSM API

## Predicting Stock Prices

- [LSTM Python Stock](https://www.datacamp.com/community/tutorials/lstm-python-stock-market)

## Backtesting BEST

- [BackTesting](https://kernc.github.io/backtesting.py/) 2020-12\..... Downloaded installed\... This is GREAT!
  - [Quick Start](https://kernc.github.io/backtesting.py/doc/examples/Quick%20Start%20User%20Guide.html)
  - [Examples](https://kernc.github.io/backtesting.py/doc/examples/Multiple%20Time%20Frames.html)
  - [Great Article Explaining how the above works](https://techflare.blog/simple-backtesting-for-trading-in-python/)
  - [Passing Parameters](https://github.com/kernc/backtesting.py/issues/90)
  - [Good](https://github.com/kernc/backtesting.py/discussions/202)
  - [Good](https://github.com/kernc/backtesting.py/issues/378)

## Backtesting Alternative

- [vectorbt Candlestick Pattern](https://candlestick-patterns.herokuapp.com/) This is a live website where you can run tests on any stock and can select different candlestick patterns to Buy and Sell\... and it runs the test and tells you how the strategy did vs buy and hold\....
- [VectorBT](https://polakowo.io/vectorbt/docs/index.html#example) [VectorBT Candlestick](https://github.com/polakowo/vectorbt/tree/master/apps/candlestick-patterns)
- [Clairvoyant](https://github.com/anfederico/Clairvoyant) This does backtesting\... but also seems like it has a Machine Learning component!
- [BackTrader](https://www.backtrader.com/docu/quickstart/quickstart/) Looks very powerful\... I think it can actually trade with online brokers\.... looks like it requires quite a bit of coding\.... but the documentation is very thorough
- [FastQuant](https://github.com/enzoampil/fastquant) - Wrapper around Backtrader that lets you run tests with as little as 3 lines of code\... supports SMA, MACD and others
