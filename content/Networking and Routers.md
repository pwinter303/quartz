---
title: Networking and Routers
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## Router

- <http://192.168.68.1/> - Deco
- USE THE DECO APP.... much better than the Web UI... eg: You can set static IP addresses (address reservations) in the App but can't on the web
- Static IP/Address Reservation
  - Yamaha... RX... set it up for 192.168.68.178 -- currently set to 192.168.68.111

## General Home Networking

- [Speed Test](https://i3broadband.com/support/check-connection-speed/) [Better Speed Test](https://www.speedtest.net/) DO THESE! I found several cases where cables were bad within the house resulting in <100Mbs performance...
- 2022-01-26: Currently seeing 400Mbs+ on MOST of the Wifi and Ethernet connections within the house.
  - 400Mbs: Deco M5 in Family Room; ethernet in Family Room; Mac in Den (ethernet or Wifi); Printer (Den); MyBookLive (Den)
  - 260Mbs/160Mbs:WifiPrivate & WifiGuest (from Breakfast Rm) 150Mbs Download/100Mbs Upload: WifiPrivate & WifiGuest (from Family Room).. Replaced cable ends in the Den.. Have NOT replaced Cable end that plugs into Unifi Wifi (in the attic)
- 2022-01-26: I put WHITE electrical tape on any of the CAT6 cables where I replaced the RJ45 connectors with the new ones... So WHITE tape = GOOD... No White Tape = OLD (and should probably be replaced)
- 2022-01-25: Found that some of the CAT6 cables were only delivering <100Mbs. Did some testing and found that the end (rj45 connection) were probably the root cause (the ones I used to do all the initial cabling look like they were from China). I got 100 new Ideal RJ45/CAT6 from Lowes ($50) and a new Ideal crimping tool ($45). Replaced some of the ends and the throughput jumped up to 500Mbs!!!!

## TP-Link Deco M5

- 2022-01-25: Purchased on Amazon... started using when Fios was installed (same day). Great setup.
- Model: M5. version 3
- The app on the iphone has so much more functionality than the webinterface (find the IP address to enter into a browser to access the web interface... by going into Settings/Network/Wifi/Advanced/DNS)

## Ubiquiti Unifi

- Accessing It... on MacBook Pro - NOTE - Use the 2016 MacBook - That was used to "ADOPT" the End Point... In order to use the 2021 MacBook the unit (in the attic) needs the reset button to be pushed to do a Factory Reset, then the unit must be adopted by the 2021 Macbook... - ... Start UniFi application...once it's started.... click manage in browser ...
- Model:UniFi AP-AC-LR - [software download](https://ui.com/download/software/uap-ac-lite)- find Mac
- [Ubiquiti Website](https://www.ui.com/)
- Also referred to as Unifi
- 2026-11: Roku kept having problems. It would connect to the Wifi but would then say unable to reach internet.  I did a factory reset on the unit in the attic. Then "adopted" it to the Unifi software running on 2016 Macbook, then did upgrade, then setup a new Wifi configuration..  and the signal strength is a lot better...
- 2020-12-11: Updated the Unifi Controller that runs on Macbook Pro to version 6.0.41
- 2020-12-11: Network was all messed up... Wifi kept shutting down... MacBook Pro could connect to wifiPrivate and could get to google but nothing else. Found that it was getting IP address of 192.168.10.*. The 10 is WRONG! Found that the Unifi router was setup to assign IP addressed (DHCP enabled).... Shut it off and it seems to have corrected the issue
- 2019-12-01: upgraded firmware to version 4.0.66 which was released Oct 2019 (used steps below)
- Upgrading:
  - go [HERE](https://www.ui.com/download/unifi/unifi-ap-ac-lr) find the latest version, click to download, accept the agreement. you'll then be presented with the direct url
  - Start Unifi on the MAC, launch browser, go to devices, then go to config, then manage device, and enter the URL from step above
  - You MUST!!! change the copied URL from HTTPS to HTTP (if you use https... it'll say upgrading... but then it'll stop and it'll be the old version)
  - When the upgrade is working... it'll stay in upgrading step for 1-2 min, then move to provisioning step
- Installing Unifi Controller
  - Installed on MacBook Pro 2020-03: UniFi Network Controller 5.12.35 for macOS [get it here](https://www.ui.com/download/unifi/unifi-ap-ac-lr/default/unifi-network-controller-51235-macos)
  - Above version requires Java8 to be installed [get it here](https://www.java.com/en/download/mac_download.jsp)

## Arris Cable Modem

- 2022-01-26: Stopped using this when we switched over to Fios (Fios uses ethernet so a Cable Modem isn't required). Arris works fine... although we were getting periodic drops of the internet.... based on the upload/download signal log on the modem... it looked like it was more on the Xfinity side than our side.
- Purchased from Amazon September 2019 (do search in yahoo email for "arris")... Got this when we signed up for XFinity. In Amazon review/question section of SBG10.... SBG10 is not compatible to work with Verizon Fios's services, it is only compatible to work with cable service providers
- Model:Arris SBG10 [Manual](https://www.brandsmartusa.com/pdfs/manuals/20255109.pdf)
- Logging.... you can view event log by clicking on Operation link after logging into the main router page (192.168.0.1)
- Issues:hostnames not recognized from Mac Book Pro, or iMac
  - RESOLUTION: append .local to the hostname --> for example: mybooklive.local resolves fine
- Issue: cannot access it via: 192.168.0.1
  - Resolution: Make sure you're connected to the ARRIS wifi. The wifiPrivate should work too. Wifiguest definitely does NOT work (since it doesn't allow access to devices on the network (since it's a guest wifi)

## DuckDNS

- on OSX...Sets up process that will keep DuckDNS updated with the correct IP address for our external IP

<!-- -->

    brew tap jzelinskie/duckdns
    brew install duckdns
    nano $HOME/.duckdns
    Paste and save:
    DOMAIN="plw"
    TOKEN="e03a69eb-e840-419c-b870-615055221890"
    brew services start duckdns

## Repeater

- TP-LINK TL-WA850RE
  - If it loses connection...
    - Unplug and plug it back in... If that doesn't work... leave it plugged in.. reset it (paper clip in the reset button in the base)... then connect.. options 1) disconnect from wireless on the laptop and plug ethernet cord into extender and into laptop or 2) from laptop connect to tp-link in the list of wireless devices..access <http://tplinkextender.net> enter admin/admin... go through setup
    - [YouTube Good](https://www.youtube.com/watch?v=MpULi2wBjz4)

## Linksys WRT54G

- Trouble Connecting....
  - Go back to default 1st on the router. Start from scratch by pressing the reset button of the router for 20-30 seconds , then power down router for 10 seconds and power it back up.
  - Then go back to the router interface (192.1681.1) and leave it as just Obtain IP Automatically or Automatic Configuration DHCP... then go to MAC Address Clone.. enable... clone... save settings... then go to the status page and tell us what is the Internet IP Address value that you see...
  - i found it on the "internet connection" icon in the network connections windows, i edit it manually and change it to the router ip and i can connect to internet
  - What IP is the computer getting? If the IP starts with the 169 IP, the O/S cannot get an IP from the DHCP server on the router and is timing out assigning the IP to the NIC. The IP will allow the computer to access the machines on the LAN but it will not allow the computer to access the Internet, since it never got an IP from the router. WPA -- WEP keys are not valid, not using B or G, MAC access, bad router and bad card could be some of the issues. One poster had a mis-config card something about duplex-ing was the problem -- I don't know
  - If your unspecified ISP uses the MAC address of the client for authentication, you may need to "clone" the MAC address of the old router (manually). This is common with cable modem setups. Whenever you make changes to the MAC addresses, power cycle everything including the cable/dsl/satellite modem.
  - Hmmm, getting the same behavior on both connections, right? I doubt if you have invalid static IPs assigned on both, so it is more likely that you just have a proxy server set up on your browser or something. Try looking under IE >> Tools >> Internet Options >> Connections >> LAN settings; uncheck all options.
  - Stefoun, ipconfig, netstat output and the router status look good. You should have a normal internet connection with these settings. Please open a command prompt again after verifying that the ipconfig, netstat and router status still look the same (or very similar) and enter
    - ping www.google.com
    - ping 66.249.89.99
    - tracert -d 66.249.89.99
  - Also check the internet options control panel, Connections tab. Make sure your computer is configured not to dial any connection. Press the LAN Settings button on the connections tab and verify that no checkbox is set. All checkboxes must be off! Also make sure to turn off any software firewall you are running on the computer.

## DI-604

- Default Admin user ID and password ==> admin / password (most of the other d-links leave the password blank but this one is different)
- When the router is reset... it's address is: 192.168.1.167

## Router / Networking Setup - Our Gear

- Yamaha: Mac: 00:a0:de:94:6e:a5
- MyBookLive: MAC: 00:90:a9:b3:35:03

## To Daisy Chain Routers

- Set DHCP on the downstream router to OFF, connect the routers by using 2 LAN ports (do not use the WAN port on the downsteam router)
- Set IP address of downstream router to something other than 192.168.0.1 I set ours to 192.168.1.169
