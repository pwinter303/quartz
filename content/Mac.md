---
title: Mac
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## Fresh Mac
- From KIRO - How to sync environments [[Syncing a Linux Environment Across Machines]] - this takes care of aliases, profiles, etc
- Then you need to clone existing repos (eg: scripts)
	- ```bash
	git clone git@bitbucket.org:pauls_workspace/scripts.git ~/Scripts
	git clone git@bitbucket.org:pauls_workspace/App_Stocks.git ~/Code/app_stocks
	git clone git@bitbucket.org:pauls_workspace/stocktechnicalanalysis.git ~/Code/stocktechnicalanalysis
	git clone git@bitbucket.org:pauls_workspace/stockquotetracker.git ~/Code/stockquotetracker
	git clone git@bitbucket.org:pauls_workspace/todo.git ~/Code/todo
	```
- 2026-10-07: Used these for setting up new MacBook Pro (2021)
- 2025-10-29: Erased disk on MacBook Pro (2015)... and these are the steps I went through to get it back on line.
- [HomeBrew](https://brew.sh) Install this first\...
- `brew install python`
- `brew `brew install --cask obsidian`
- `brew install --cask thinkorswim`
- `brew install --cask google-chrome`
- `brew install --cask visual-studio-code`
- `brew install --cask openoffice`
- `brew install kiro-cli` ---- THE OLDER VERSION:   `brew install amazon-q`
- brew install ollama -- AI/LLM Local
- brew services start ollama
- `brew install --cask kiro-cli` -- This is the GUI version
- `brew install git`
  - [Steps to do after installing Q](https://www.google.com/search?hl=en&q=amazon%20q%20developer%20cli%20zsh%20script%20MAC)
- `brew install awscli`
- `brew install --cask dbeaver-community`
- `brew install --cask keepassxc`
- `brew install --cask spotify`
- `brew install --cask anki`
- MySQL:
	- `brew install mysql`
	- Then: `brew services start mysql` this will start mysql and automatically start it on each reboot
- Ollama Local AI
	- `brew install --cask ollama`
	- `ollama pull qwen2.5:7b`
- Install Filezilla: [Download here](https://filezilla-project.org/download.php?platform=osx)
- Microsoft Office: From MyBookLive (Microsoft Office 2021 for Mac LTSC v16.55 VL.dmg)
  - Double Click: this will mount the image as a drive (I think) and show you a folder with three files
    - Microsoft Office 16.55.21111400 Installer <-- This installs Office\... do this first
    - Microsoft Office ltsc 2021 VIL Serializer <-- This installs License\... do this second
    - Microsoft AutoUpdater  <-- Did this third.. Not sure if it's needed\... but it seems to allow updates to MS Office w/o any problems
- Printer: System Setup, Printer/Devices, Should be able to select/add HP DeskJet 2700
- brew outdated  - to view all the packages that need to be upgraded
- brew upgrade - to upgrade them
---
## Open Core Legacy Patcher

- Upgrading OSX When Apple Won't Allow It
- OCLP = OpenCore Legacy Patcher

### Best Practices

- Create USB (Ideally do this on the Mac that you'll be updating\... If Not.. MAKE SURE!!! that you select the right model number in OCLP
  - Note: MBP - 2015 is: 2.2 GHz Quad-Core Intel Core i7, Intel Iris Pro 1536 MB \-\-- which maps to Model 11,4 (at least that's the one I used)
  - Download Installer
  - Change setting to delay OCLP, and select VERBOSE
  - Install Installer to USB (this takes awhile - 60 minutes for Sonoma)
  - Install Boot to USB
- Before Doing Upgrade
  - NVRAM Reset - TURN OFF, Then\...\... Option + CMD + P + R + POWER = hold for 20 seconds, you'll likely hear multiple chimes
  - SMC Reset - TURN OFF, Then\...\... Left Shift + CNTL + Option + POWER = hold for 10 seconds
  - TimeMachine Backup to External USB Hard Drive
- Do Upgrade
  - TURN OFF, Then\...\... Option + POWER
  - Select EFI with the \"Hamburger\" which I THINK is an orangish color
  - Then select Install Sequoia (or appropriate OS that you installed on USB Stick)
  - If you did the NVRAM/SMC Resets (AND YOU SHOULD), it should ask which language (eg: English)
  - It'll go through, License Agreement\... Then the install will take around 30 minutes.. Then it'll reboot\... it may show a couple options.. if it does, you want the Mac Install - with the gray disk\... that will take another 20 minutes.. WHEN IT FINALLY WORKED FOR ME\.... I didn't get the options the 2nd time\...
  - After upgrade
	  - ### 1. Turn Off Automatic Updates in System Settings
		- 1. Open **System Settings** (from the Apple menu ****) and go to **General > Software Update**.
	    - 2. Click the **Information (`i`)** button next to **Automatic Updates**.
	    - 3. Toggle **OFF** the following options:
		    - **Download new updates when available**
		    - **Install macOS updates**

### Other Notes

- Macbook Pro - 2025-10:
  - Upgraded to Sonoma without any problem
  - Then Tried to Upgrade to Sequoia and it was a disaster\..... Kept looping\... I must have tried to do the install 15 times\... each time was an hour\... See best practices on how I finally got through it\... I ended up Wiping the Disk
- Macbook Pro is from 2015 and Apple Would not allow any upgrade beyond macOS 12 Monterey\....
  - Following these steps in 2025-03, I was able to upgrade MBP to macOS 13 Ventura\...\... [OpenCore Legacy](https://dortania.github.io/OpenCore-Legacy-Patcher/START.html). It was actually pretty easy\... the directions are good\.... install OpenCore Patcher on the Hard Drive of MBP\... Then run it and select the version of Mac OSX that you want to install\.... that gets FLASHED to a 32GB USB\... then reboot MBP and press OPTION during Reboot and select EFI, then USB Install

### Issues

- [OpenCore Legacy Issue](https://www.youtube.com/watch?v=gbMYXwUmmfw) Cannot root patch because the version issue is out of sync\... This to fixed it\... After installing Sequoia Mac automatically downloaded the latest version and staged the install which caused a HUGE performance problem\... I went through this YT video to remove the downloaded install it solved the problem
  - Run OpenCore - if you do root patching and get the mismatch issue\... that is a problem
  - in terminal\... `diskutil apfs listSnapshots /` if you see something like \"com.apple.os.update-MSUPrepareUpdate\" That's the issue
  - in Finder go here and delete the upgrade files\...
    - /System/Library/AssetsV2/com_apple_MobileAsset_MacSoftwareUpdate/System/Library/AssetsV2/com_apple_MobileAsset_MacSoftwareUpdate
  - Start the upgrade (settings, click upgrade) when it starts power off the computer\... or let it restart (it'll restart in 3 or 4 seconds)
  - Once it reboots\.... the entry in terminal should be gone
  - Then rerun the root patcher in OpenCore Legacy\... which I think will also cause reboot

## Recovery/Reset

- Recovery: Power Off (Hold down power until it turns off), CMD+Optn+R+POWER = HOLD UNTIL IT STARTS
- Once in Recovery, you can access TERMINAL (Under Tools)
  - diskutil apfs list \-- to show all the partitions and disks
  - diskutil mount disk2s1 (REPLACE with the actual disk found in the step above) will mount the disk which allows it to be seen under /Volumes
  - USB Sticks will also appear under /Volumes \-- used this to copy the Folders from a MacBook that would not boot over to a USB stick to allow saving data\...

## Remote Access

- from Linux\... Install Remmina, remmina plugin RDP, remmina plugin VNC
- access it using protocol: VNC
- [Connect to Mac from Another Mac](https://www.switchingtomac.com/tutorials/osx/how-to-use-a-mac-to-connect-to-another-mac-remotely/)
  - Summary: System Setting; Sharing; Remote Desktop - enable; Note Computer name; Then on the other Mac; Spotlight; Screen Sharing; Enter remote Computer Name

## Install Run Diff Java Version

- [Mac Java using Brew](https://stackoverflow.com/questions/26252591/mac-os-x-and-multiple-java-versions)
- [Another Option](https://stackoverflow.com/questions/44632292/how-to-install-specific-java-version-using-homebrew)

## See What is Mounted NAS

- from terminal: mount

## Where to Put Binaries

- /usr/local/bin
- /opt/local/bin/ \<\-\-- this is the old place\.... doesn't exist on MacBook Pro

## Moving Pictures from iPhones to Mac

- Use 'image capture' on MAC to pull photos from phone. Very easy and fast

## HomeBrew

- `brew doctor` checks everything and shows you what problems exist and shows how to fix them
- `brew install php`
- `brew services list` Shows Services Running Via Brew (?) shows status and error
- `brew info httpd` shows info for a service (httpd in this case)
- `brew services restart httpd` restart service under brew (httpd in this case)
- `brew info nginx` shows nginx info\... include which config is used\... looking at the config file then points to the valet config which is where the error log is defined
- 

## Perl

- Setup (under programming in Wiki): [[Computer Setup#iMac "Link"|Link]]

## Scheduling

- Access Cronnix from spotlight (command + space bar)

## Indexing / Spotlight

- to index an external drive: sudo mdutil -i on \"/Volumes/Public\" (replace Volumes/Public with the name of your drive)

## Installs

- sudo port install pkg (where pkg is the package name)
- sudo port install gnupg gnupg2 \<\--installs GnuPG (with binary name gpg) is an application used for public key encryption, but also verification of signatures (cryptographic signatures, that also can validate the publisher if used correctly).
- I received an error message about darwin14 not matching darwin13.. this is because when the OS is upgraded it's necessary to install a new port (Macport) version. See here for instructions: [web](https://www.macports.org/install.php)

## File Rename

- In Finder\... select the files\... Right Click.. Select Rename\... You can specify search string and replacement string

## Backups

- Time Machine/TimeMachine:  On Mac's - go into Settings and then select "Time Machine" to do the initial setup. Once that's done, each time the USB External Drive TimeMachine is plugged in, it should start and run automatically. Note - it doesn't pop-up and show status... you have to go into settings to see it. 
- [[Linux commands#Backups on Linux or Mac "Backup Page"|Backup Page]]

## iTunes

- To update library - force manual rescan - File, Add to Library - select top level folder (eg Shared Music on MyBook) and press OK\... Takes about an hour
- If there are problems (eg - duplicate drives mapped which creates duplicates of every song)\... go into iTunes, select Songs, select all, delete (this will not delete the actual songs on MyBook just the reference in iTunes). Then do step 1 above

## mySQL Setup / Starting Stopping

- [Instructions for Setup](http://www.journaldev.com/1456/how-to-install-apache-php-and-mysql-on-mac-os-x)
- sudo /usr/local/mysql/support-files/mysql.server start
- sudo /usr/local/mysql/support-files/mysql.server stop
- sudo /usr/local/mysql/support-files/mysql.server restart

## Show/Hide Hidden Folders in Finder

- In terminal - to hide: defaults write com.apple.Finder AppleShowAllFiles NO
- In terminal - to hide: defaults write com.apple.Finder AppleShowAllFiles YES

## Fix Slow Performance of My Book Live

- caused by connecting as GUEST as opposed to a register user
- create user on MBL that is identical to the user logging into the mac
- Then in System Preferences / Users - Login - Add Public\... This will log you into the drive as part of the login process

## Composer

- 2022-10-14: removed Composer by deleting the files, include the .composer directory\...and then installed Composer using homebrew: `brew install composer`

## Node

- 2022-10-14: removed Node & NPM and then installed node using homebrew: `brew install node`

## Apache, PHP, MySQL

- 2022-10-14: `brew install php` this installed php8
- [Brew Installs of Apache & PHP on Monterrey](https://getgrav.org/blog/macos-monterey-apache-multiple-php-versions). 2022-01
  - `brew tap shivammathur/php`
  - `brew install shivammathur/php/php@7.4`
  - close all terminal windows\...
  - `brew unlink php && brew link --overwrite --force php@7.4` to point to a specific version
  - `php -v` to verify version
  - add this: `LoadModule php_module /usr/local/opt/php/lib/httpd/modules/libphp.so` to: paulwinter-settings.conf
  - `brew reinstall apr-util` had to run this to clear an error in apache config
  - Initially I had run the commands with 7.3 but that was all screwed up\..... I think 7.3 was deprecated so it installed 8.1.1 but I couldn't get that to work with the laravel projects\... I ended up uninstalling 8.1.1. and redoing the above with 7.4 which worked\...\....

<!-- -->

- After Big Sur install on MacBook Pro\... followed the PHP steps in this article [Article](https://tobschall.de/2020/11/01/big-sur-mamp/)
- After yosemite upgrade\.... Need to start MySQL manually (from workbench)
- php.ini is stored in /etc/ default install creates php.ini.default which is NOT read by php\... you must copy that to php.ini and make changes there\....
- 2022-01-14: Mac 12.0 (Monterey) removed PHP from the MAC OS. To make matters worse\.... It also now requires that all applications be \"signed\" and the php install done via homebrew is NOT signed\.... [Instructions on How To Sign](https://www.simplified.guide/macos/apache-php-homebrew-codesign)

## Apache

- 2022-01-14: When I run `sudo apachectl configtest` I get an error about php7 not being able to load\.... BUT\... it refers to this file: /private/etc/apache2/httpd.conf\.... as opposed to the normal location: /etc/apache2/httpd.conf\... Wondering if Apache/Mac upgrade changed the location used for these files?!?! AFTER MORE REVIEW\..... /etc is symbolic link to /private/etc so regardless of which one you go into the contents of the files is the same
- 2021-01-01: Changed default port to 8005 in /etc/apache2/httpd.conf \--\>
      http://localhost:8005/
- to start it
  - sudo apachectl start
- to stop it
  - sudo apachectl stop
- to restart it
  - sudo apachectl restart
- To find the Apache version
  - httpd -v
- /Library/WebServer/Documents is where Apache gets the files for the web\...
- Create Links
  - sudo ln -s \~/WebstormProjects/cs1/app /Library/WebServer/Documents/cs1
- MacBookPro.. was displaying the html content but .php files were coming up as text
  - sudo nano /etc/apache2/httpd.conf
  - ctrl+w; then php (doing a find on php)
  - uncomment LoadModule php7_module libexec/apache2/libphp7.so (or the equivalent)
  - sudo apachectl restart

## Locate

- to enable it:
      sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist
