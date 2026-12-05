---
title: MyBook
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
# Info

- Mac Address: 00-90-A9-B3-35-03
- with Deco router (192.168.68.1) it MBL will typically show in the list of clients as: MyBookLive
- You can get the IP from the Deco router and then access it via browser... eg: 192.168.68.100/UI - UI is case sensitive.. should also work without it.

# MAC/Performance

- Connect using: cifs://mybooklive.local \-- used this on MacBook Pro and it seems faster
- SMB seems to be a mess - creates duplicate entries\... doesnt connect. Use AFP!
- Kill Twonky\.... I ssh'd into MBL and did 'top' twonky was at the top\... I think it spends a lot of cycles indexing\.... did 'ps aux' to identify the pid\... then did kill \#### (where \# is the pid)\... did this 2021-01-15 while running backups and it sped up the responsiveness of backups, and general copy/directory listings on MBL

# Backups
- on MacBookPro 2015 (should also be on MBP 2021): ~/Scripts - run command: ./backupMyBookLiveToWDElements.sh
- NOTE - The Backup Folder is encrypted on the WD Elements drive. It was originally setup using TrueCrypt but that product was discontinued in 2014.  veracrypt is a replacement to it.  You can install it using this command:   brew install --cask veracrypt
- NOTE see [[Linux commands#Backups on Linux or Mac - MyBookLive]]


# Issues

- 2022-12: DVD player in the Family Room couldn't reach it\... even after rebooting the DVD player multiple times. MBL was accessible via laptop and was visible on the list of clients shown on the router\... Rebooted MBL and the issue was fixed..
- 2022-03-07: Same issues as below\... Fixed with same solution\... Hold Reset for 5 sec\... Unplug for 10 seconds.. Replug it\...
- 2019-10-11: Unreachable from the Mac via browser\... Green light blinking
  - Went to Arris Router.. and found list of devices (LAN Tab). Found IP (192.168.0.9).. was able to ping it and get a return
  - SSH (see other area in this page) and was able to get on the server and verify data files were there
  - Ended up having to setup a fixed entry on the router to map \"mybooklive\" to the IP and MAC address
- Disk is constantly spinning\... found mediacrawler is constantly running
  - used this post [Article](https://community.wd.com/t/runaway-mediacrawler-the-ultimate-solution/58817) to shutdown mediacrawler
    - shutdown: ssh into MBL\... enter: chmod 644 /usr/local/mediacrawler/bin/mediacrawler then reboot
- Did the above and found the MioCrawlerP was still running
  - Ran this to ultimately kill it: /etc/init.d/orion stop
- Permissions Issue: 2017-11-02 Mac can connect to the drive but cant see anything. Msg: [See this link](https://community.wd.com/t/how-to-change-permissions-on-the-whole-drive/56571/15)
  - ssh into MBL
  - navigate into shares then get into Public
  - Run this command: chown -R nobody.share \*
  - Reboot Mac
  - Go into Finder and Connect to Server (use afp)..
  - The Above fixed the problem on 2017-11-02
  - the command from 2016 (below) is wrong is CHOWN changes the owner and o+w are CHMOD paramaters\... the link above has the correct syntax
- Permissions Issue: 2016-12-06 - Found Mac was not able to write to certain folders.
  - ssh'd into MBL, found some folders did not have write enabled for Other user group
  - chown o+w -R Public \-\-\-- to grant access to write on all folders under Public\... Has to be done on MBL and not on the mac

# Multiple Ghost Connections

- NOTE NOTE WARNING WARNING!!!!
  - I did this and it DELETED!!! a ton of stuff from MyBookLive.. make sure the file is EMPTY!!!
- If multiple Public appear in terminal
  - sudo rm -rf Public-1

# Accessing

- Access MBL within the house: [<http://mybooklive.local/>](http://mybooklive.local/)
- within the house:
  - <http://mybooklive.local:9000/> \<\<\-\-\-\-- This allows access to Twonky which allows you to view Music, Photos via web browser\...you can play music too
- from outside the house:
  - <https://www.wd2go.com> \<\-- standard password\... but 1st letter is capitalized to get into it\... then standard password at 2nd screen

# Twonky

- DLNA
- Cleaning up the files\... Go to Setup\... Go to Sharing.. Point Videos to explicit folder. Do same for Pictures and Music.. Make sure the ALL CONTENT checkbox is not checked. Then go to maintenance and select REBUILD DATABASE

# OS on MyBook Live

- A lot of people refer to it as Debian

# Installing Transmission

- NOTE: any changes to the config file must be done while the daemon is stopped (the daemon overwrites the config file each time it stops)
  - to stop/start: /etc/init.d/transmission-daemon stop (or start)
- config file is: /etc/transmission-daemon/settings.json
- USED 2016-11-18: apt-get install transmission-daemon
- good instructions here: [Click](https://forum.transmissionbt.com/viewtopic.php?t=8361)
- to get around the error \"Unauthorized IP Address\" when accessing it:
  - in the config file: Change \"rpc-whitelist\": \"127.0.0.1\", to \"rpc-whitelist\": \"\*.\*.\*.\*\",
- to disable authorization
  - in the config file: change: the authentication to this: \"rpc-authentication-required\": false,
- Used this in 2010 (or so): : [Click](http://208.74.204.62/t5/My-Book-Live/GUIDE-Install-Transmission-2-77/td-p/558638)

# Start Torrent/Transmission within MyBook

- 2026: http://192.168.68.109:9091
- [<http://192.168.0.57:9091/>](http://192.168.0.57:9091/) Access transmission by IP address
- [<http://mybooklive.local:9091/transmission/web/>](http://mybooklive.local:9091/transmission/web/)
- Verify server by going to <http://mybooklive/UI/> settings and then network)
- SSH into MyBook
  - From Windows: start putty\... connect to 192.168.1.9 (or IP found in step 1)\....welcome\... change letter
  - From Mac:
  - 2025-11 had to use this since the MBL has a very old signature\....

    ssh -oHostKeyAlgorithms=+ssh-rsa  root@192.168.68.115

    ssh root@mybooklive.local

    ssh root@2601:18E:4101:1570:290:A9FF:FEB3:3503 (you can also ssh to ipv6 address)

- Commands after SSH into MBL

    killall transmission-daemon
    /etc/init.d/transmission-daemon start -a 192.168.*.* 

- /opt/bin/transmission-daemon -a 192.168.\*.\* TRY THIS AFTER THE UPGRADE\... /etc/init.d/transmission-daemon start -a 192.168.\*.\*
- the -a 192.168.\*.\* is really important because without it you get 403 errors
- Another option for killing transmission\....
  - ps -A\|grep tra
  - Above will return a PID
  - then: kill 3433 (replace 3433 with the PID from above)

# Transmission Config

- you can do command line changes but it's much easier to go to the UI and select settings (gears in the lower left corner of the web page)
- blocklist url: <http://list.iblocklist.com/?list=bt_level1&fileformat=p2p&archiveformat=gz>

# Transmission Sources

- [1337](https://www.1337x.tw/) [1337x](https://www.1337x.am/)
- [YTS](https://yts.lt/)
- [ThePirateBay](https://thepiratebay.org/) [PirateBay Bypassing ISP Block](https://proxybay.bz/)
- [LimeTorrents](https://www.limetorrents.info/home/)
- [TorLock](https://www.torlock.com/)

# Feature Pack

- [URL To FeaturePack](http://192.168.1.9/fpkmgr)
- Click third icon to add features

# Recovery

- Open the drive case and install the drive in the Shuttle (black one) that allows SATA connection
- Try and mount the partition
- If that doesn't work:
  - sudo debugfs
  - open -b 65536 /dev/sdb4 (use ls to check if you are in the correct system)
  - cd /shares/Public
  - ls
  - // look in the listing for the dir you want to backup (i wanted my music back so i chose: Shared Music)
  - // Press Q to exit the listing
  - // for example: dumping shared music to my destkop
  - rdump \"Shared Music\" /home/realbase/Desktop/musicbackup
  - I used rdump \"Shared Pictures\" /media/PLWDATA1/TEMP which dumped all my pictures to a directory on the USB drive
