---
title: Hardware Stuff
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## Monitors
- Dell S 27 4K USB-C Monitor S2725QC - purchased Oct 2026: [manuals](https://www.dell.com/support/product-details/en-us/product/s2725qc-monitor/resources/manuals)
- Dell E228WFP - rated 7 (by maximum PC), $600 [Review](http://www.maximumpc.com/article/dell_e228wfp)
- HP W2207 - rated 8 (by maximum PC), $350 [Review](http://www.maximumpc.com/article/hp_w2207)
- Samsung Syncmaster 206BW - rated 9 / Kick Ass (by maximum PC), $250 (New Egg) [Review](http://www.maximumpc.com/article/samsung_syncmaster_206bw)

## Laptops
- Paul's: Apple MacBook Pro 16 Retina 2021 - 18.1 A2485 Apple M1 PRO 32GB RAM 500GB  eBay purchase: Oct 2026... $780
- Katie's: Apple MacBook Air 13" Laptop - A1466 (EMC 3178) - 2017
- Katie's: Apple MacBook Air 13.3" Laptop - MQD32LL/A (June, 2017, Silver); ebay purchase: May 2021.. $615
- Ellen's: Apple MacBook Air 13" A1466 - 1.6GHz Core i5,... eBay purchase: Jun 2018... $495.... Serial Number: fvfw1xcwj1wk lists it as 2017
- Paul's: Apple MacBook Pro 15 Retina 2015 Quad-Core i7-4770HQ 16Gb 512Gb... eBay purchase: Oct 2018... $950

## Storage
- [[MyBook]]
- [[Synology NAS]] 
## MacBook Logic Board
- 2022-04: Used: brickfence on eBay. $95... send them the logic board.. they fix it and return it. Did this and it was very fast.. 2025-04: Looks like it is $75 for 2012 to 2017 board...

## MacBook Diagnosis Steps
- Test voltage of PPBUS_G3H.. Which is done on the large inductor just above Wifi card and/or the tiny fuse right below it [Low Voltage](https://repair.wiki/w/Low_PPBUS_G3H_voltage).. If it's 0 there's a short on the board... If it's 8.1 could be other issues (see link).. It should be 8.6V
- Test PP3V42... Just left of the Wifi Card Generally if the magsafe charger is lit up.. that means this is working...

## OSX
- [Create a Bootable Installer for Monterey](https://support.apple.com/en-us/HT201372) used this on MacBook Air 2017 that we got for Katie in 2022

## Removing Logic Board
- [iFixit Tutorial](https://www.ifixit.com/Guide/MacBook+Air+13-Inch+Early+2015+Logic+Board+Replacement/38529) Fantastic. Detailed pictures and instructions... USED THIS MULTIPLE TIMES... GREAT PICTURES... GREAT COMMENTS

## Replacing Screen/Display
- [YouTube A1466 MacBook Air Screen Replacement](https://www.youtube.com/watch?v=Zl2dtn8kPxA&ab_channel=GRIBSOFT)

## Replacing Keyboard
- [LetsFixIt YT Video](https://www.youtube.com/watch?v=-uaog_BBRso&ab_channel=AdamantIT) Guy is good/thorough

## MacBook Diagnosis Videos
- [Best Overall Links](https://repair.wiki/w/A1466_2015-2017_13%E2%80%9D_MacBook_Air) This shows ALL the symptoms (eg: no charge light, charge light but no boot, etc) and for each shows potential problems.. PPBUS_G3H Low Voltage. This page also links to a ton of you tube videos and the page also explains all the things that can cause low voltage and things to test]
- [BEST!](https://www.youtube.com/watch?v=iD44Brz9OIc) LFC! MBP Bad KeyBoard Test. Thinks Top is Closed
- [BEST!](https://www.youtube.com/watch?v=RWHaHl91M7o) LFC#295 Good basic diagnosis.. PPBUS_G3H.. PP3V42.. Good detail on reassembly for wifi antannae and fan
- [BEST!](https://www.youtube.com/watch?v=H0v4cBs4cX0) LFC#284... PPBUS_G3H only has 3v.. Short on board. Backlight Test resistance... CPU rail test resistance... Removed Logic Board.. Mossfet fried which ended up killing the CPU... but still good diagnostics
- [BEST!](https://www.youtube.com/watch?v=SeIIi-lfUjM) LFC! MBA Bad Capacitor and Fuse.... Slight burned smell... PPBUS_G3H
- [BEST!](https://www.youtube.com/watch?v=eIA7O_xYRls) Lets Fix Computers (LFC!) Bad SMC Reset
- [BEST!](https://www.youtube.com/watch?v=xjxPnrqoH1o) Power supply issue
- [BEST!](https://www.youtube.com/watch?v=dayauNNNIJc) LFC! Uses multi meter... explains what to test... easy to understand...... VERY GOOD!!
- [Troubleshooting](https://www.it-tech.com.au/how-to-fix-macbook-battery-not-charging-issue/)
- [removing battery](https://youtu.be/Oask9x1PAPM)
- [BEST!](https://www.youtube.com/watch?v=mju-bx9s-SI) LFC#212 MBA Blown Capacitor..
- [Really Deep... Resistors Voltage](https://www.youtube.com/watch?v=p18YbmWcFo0&ab_channel=LouisRossmann)
- [SendMacbookRepair](https://www.rossmanngroup.com/not-turning-on/) This is the guy above... free estimates... in NY... see potential pricing... may be worth it]
- [Hard Drive Removal](https://www.youtube.com/watch?v=g9pNZk_0Jbs&ab_channel=SaveAppleDollars)
- [SMC Reset](https://www.youtube.com/watch?v=5JLw2M379rc&ab_channel=SaveAppleDollars)
- [Logic Board Replacement](https://www.youtube.com/watch?v=6uDVhafZZJs&ab_channel=SaveAppleDollars)
- [DC In Replacement](https://www.youtube.com/watch?v=cek8AqTWCaQ&ab_channel=SaveAppleDollars)
- [DC In Testing](https://www.youtube.com/watch?v=b9PCGL0e3pc&ab_channel=LouisRossmann). Louis Rossmann
- [Testing Logic Board](https://www.youtube.com/watch?v=kJoO__wP_9k&ab_channel=REWATechnology) - great video showing how to dismantle and where to test voltate
- [Explains How to Test](https://www.youtube.com/watch?v=iuxpRtojAHw&ab_channel=LouisRossmann)

## Schematics
- [BadCaps](https://www.badcaps.net/forum/showthread.php?t=54530) Seems like this is THE source for schematics...
- Page 62 of the PDF has the list of power rails

## Tutorial
- [Really Amazing Tutorial from Louis Rossmann](https://docs.google.com/presentation/d/1PkeO_lC5WTPScSV3ZzEEjVuDWeQtL2eHK6jEcf7axA0/edit#slide=id.gb813305ed3_143_1167) Overview of electricity, capacitors, resistors, testing.....
