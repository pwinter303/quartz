---
title: OpenOffice
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Macros

- Can do: Basic, Python, Javascript

<!-- -->

    sub getStockPrices
    '   Gets tickers from active sheet (leftmost column) and gets stock prices from yahoo.....

        Dim Doc As Object
        Dim Sheet As Object
        Dim Cell As Object   
         
        Doc = ThisComponent
        
        sSheetName = "GetWebData"
        Sheet = Doc.Sheets.getByName(sSheetName)

        dim opts(0) As New com.sun.star.beans.PropertyValue
        opts(0).Name = "Hidden"
        opts(0).Value = True
      

        iCol = 0
        iColForPrice = 1
        For iRow = 1 To 50
            ticker = Sheet.getCellByPosition(iCol,iRow).string
            Sheet.getCellByPosition(3,iRow).string = cellValue 
            
            iTickerLength = len(ticker)
            
            If iTickerLength > 0 Then
                sWebAddr = "https://query1.finance.yahoo.com/v7/finance/quote?lang=en-US®ion=US&corsDomain=finance.yahoo.com&fields=regularMarketPrice&symbols=" & ticker
                oDocWeb = StarDesktop.loadComponentFromURL(sWebAddr, "_blank", 0, opts)
                sWebString = oDocWeb.Text.String
                sRegularMarketPriceStringRoughCut = Mid(sWebString, InStr(sWebString, "regularMarketPrice"), 40)
                iRegularMarketPriceStringRoughCutCommaPosition = InStr(sRegularMarketPriceStringRoughCut, ",")
                sRegularMarketPriceBTCString = Mid(sRegularMarketPriceStringRoughCut, 21, iRegularMarketPriceStringRoughCutCommaPosition - 21)
                Sheet.getCellByPosition(iColForPrice,iRow).string = sRegularMarketPriceBTCString
            End  If
                    
        Next iRow

    end sub
