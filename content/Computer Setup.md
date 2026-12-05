---
title: Computer Setup
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## LAMP

- Linux/Apache/MySQL/PHP
- [Shell Script LAMP on GitHub](https://github.com/teddysun/lamp#installation) - Used this 2021-01 on the Shuttle XPC that was running Ubuntu\... Installs everything and also adds a ton of other modules (eg: OpenSSL, Perl) Configures everything\... Took 1 hour to run! THIS IS GREAT!!! It installs a bunch of modules\... sets up the Apache Web Server\... adds phpinfo()\... has monitoring software that reports stats of the PC/Server via the web page.
- `./lamp.sh -h` This shows a list of all the options\.....
- One liner to install everything\.... VERIFY THE OPTIONS ARE CORRECT WITH THE LATEST VERSION OF THE SCRIPT! Also change pwd from XXXXX to actual pwd
- `sudo ./lamp.sh --apache_option 1 --db_option 3 --db_root_pwd XXXXX --php_option 7 --kodexplorer_option 1`

## T430 Linux

- 2015-12-12: Installed LinuxMint 17.3: Downloaded on Mac, Copied to USB, Copied to LinuxMint Laptop, Used Image to USB (standard install) to create bootable USB, Rebooted (press ENTER during boot), select USB drive, Go through setup. Select Custom Install, Select \"-\" on the existing Linux Drive, then install Linux on the Free Space, Everything on the laptop is LOST. TODO: Map Documents/Etc to it's own drive that would be preserved with upgrade.
- Memory (from Lenovo site) PC3-12800 Non-Parity (NP) Double Data Rate Three (DDR3) Technology, Two SO-DIMM Slots, The use of 1600 MHz SO-DIMM memory is recommended for this system. System automatically clocks down for processors with 1333MHz DDR3 memory controller
- Setup
  - BATTERY LIFE: I installed this 4/8/16: [TLP](http://www.makeuseof.com/tag/easily-increase-battery-life-tlp-linux/)
  - To add item to the \"start\" menu [See Here](http://xmodulo.com/create-desktop-shortcut-launcher-linux.html)
  - Downloaded LinuxMint and installed it alongside of windows 7 (see note from 2015 above)
  - From Synaptec Program Manager: tasksel (to do installs)
  - from terminal: sudo apt-get install lamp-server\^ or to use the graphical installer (not needed in my opinion): sudo tasksel install lamp-server
  - [[Programming#Installing WebStorm.2C YeoMan and Stuff on Linux "Webstorm and other Programming Installs"|Webstorm and other Programming Installs]]
  - sudo apt-get install php5-json then sudo service apache2 restart
  - Filezilla (from package manager)
  - Putty (from package manager)
  - CHROME Step 1: wget <https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb>
  - CHROME Step 2: sudo gdebi google-chrome-stable_current_amd64.deb
  - sudo apt-get install thinkfan then do: sudo thinkfan -n (make sure you get no errors)
    - Config file is here: /etc/thinkfan.conf
    - /etc/init.d/thinkfan start
    - cat /proc/acpi/ibm/fan \<\-\-\-\-\-\-\-\-\-\-\-- shows the level the fan is running at and speed
    - sensors \<\-\-\-\-\-\-\-\-- shows the different temps and what speed the fan is running
    - I also read that there is a new BIOS for the T430 that is supposed to address the fan issue

<!-- -->

- - SchemaSynch: [Link](http://schemasync.org/) Used to generate differences between 2 databases\... Also had to download the egg file from this location and put it in the folder [Egg File](https://pypi.python.org/packages/2.7/s/setuptools/)
  - python-mysqldb (use package manager)
  - MySQL Diff.. Two Compare 2 Schema Files: from terminal: perl -MCPANPLUS -e 'install MySQL::Diff'
  - Sendmail. Install from package manager.. or click install link here: [Link](http://community.linuxmint.com/software/view/sendmail)
  - MailUtilities: sudo apt-get install mailutils
    - NOTE with base install you can send emails to accounts on the server but cannot send to internet accounts\... so paul-winter@localhost will work pwinter303@yahoo.com will not

## Linux Research

- [ArchLinux Tweaks. Fan tweak for SSD](http://blog.burntsushi.net/lenovo-thinkpad-t430-archlinux)
- [T420 setup for ArchLinux Everyone Says this is applicable to T430](https://wiki.archlinux.org/index.php/Lenovo_ThinkPad_T420)
- [Rave Review for Ubuntu. Plug and Play Detection. Triple Monitors](http://arstechnica.com/civis/viewtopic.php?f=16&t=1208007)
- [Linux Mint. Poor Battery Life. May be tied to nVidia](http://forum.notebookreview.com/lenovo/730814-linux-mint-t430.html)
- [Ubuntu Install Tweaks](http://janneinosaka.blogspot.com/2012/08/t430-and-ubuntu.html)
- [Detail on Kubuntu. Extreme Battery Life. Shows Tweaks](http://www.totalnetsolutions.net/2012/12/09/lenovo-t430-running-kubuntu-12-10-for-extreme-battery-life/)
- [Top 10 Linux Distro. Quick Summary of Each](http://www.tecmint.com/10-linux-distributions-and-their-targeted-users/)
- [7 Best Distros](http://www.linux.com/news/software/applications/752221-the-top-7-best-linux-distros-for-2014)
- [Best Distro for Web Dev](http://www.reddit.com/r/webdev/comments/1qlru5/which_linux_distro_is_best_for_web_development/)
- Arch Linux is lightweight, flexible, simple and aims to be very UNIX-like. A minimal environment (no GUI) compiled for i686/x86-64 architectures is provided upon installation
- [Elementary OS Looks Cool\... Not sure how it'll work with T430](http://elementaryos.org/)
- \"Run whatever distro is going to be used on your production servers\" This makes sense..
- Problem with Linux Mint: My experience (Linux Mint Maya 64 bits) on the T430: I have problems shutting down the laptop (it reboots instead) and then I get a random total lockup (I mean total as in the only solution is a hard reboot).
- Fixing Linux Fan Issues: [Post1](http://mastergenius.net/wordpress/2012/07/20/control-your-thinkpad-t430-fan-speed-in-ubuntu-12-04/) [Post2](http://ubuntuforums.org/showthread.php?t=1749186&p=10866947#post10866947)
- There are a lot of problems listed on the Linux Mint forums when it comes to T430.. Fan Noise, Excessive Heat, Freezing, Rebooting when shut down is attempted\... It may still be worth a try since many posts are a year old or so\...
- Installing a Debian on this computer was nice and without problems, because in my configuration I've choosed 's Intel VGA. The problem \*really is\* Nvidia
- Linux Compatibility for the T430 [Post](http://www.linlap.com/lenovo_thinkpad_t430)
- Ubuntu officially certifies T430 [Certification](http://www.ubuntu.com/certification/hardware/201112-10223/)
- Ubuntu vs Kubuntu vs Xubuntu [Differences](https://www.udemy.com/blog/kubuntu-vs-ubuntu-vs-xubuntu/) In a nutshell. Get KDE version
- Dual Boot with Ubuntu [What Not To Do](http://ubuntuforums.org/showthread.php?t=2219637) \| [HowTo](http://www.linuxbsdos.com/2012/05/17/how-to-dual-boot-ubuntu-12-04-and-windows-7/2/) \| [Ubuntu Directions](https://help.ubuntu.com/community/DualBoot/WindowsFirst)

## Scanner

- SnapScan e20 AGFA Scanner\.... Stopped support in 2001\... [Agfa Site](https://www.agfa.com/printing/links/scanner-drivers/) They have recommendations on scanner driver applications\.... \"Most popular is VueScan\"
- VueScan also works on MacBook Pro\... attach scan to the USB port on the right hand side (left doesn't seem to work)
- on MAC: Hookup USB. Start VueScan from Spotlight
- Hook up USB to the top USB port in the T41
- Drivers:
- VueScan: [Click](http://www.hamrick.com/) This definitely works. Free version has watermark. Purchase for \$39\... MyBookLive (software folder) has software and patch
- To Get high quality you MUST set the preview DPI to a high number
- in \~/ there is a file .vuescanrc

<!-- -->

    [VueScan]
    SerialNumber=100772357
    CustomerNumber=400913794
    EmailAddress=tabletka@yahoo.com

## ASUS Transformer T700T

- Info: Android 4.2.1
- Factory Reset/Restore: Aug 1 2014: Wipes everything (did it because it was slow and locking up)\... Results: It is MUCH faster and it's not freezing any more\...
- Apps to install: eBay, Amazon, Flipboard, ES File Explorer File Manager, ES Task Manager, Weatherbug, Skyscanner, Booking, TripAdvisor

## VNCViewer for iMac

- Setup sharing
- on PC VNCview - you MUST select \"Full Color\" under options or it will start up and shut down

## MacBook Pro

- [Chrome Install](https://support.google.com/chrome/answer/95346?co=GENIE.Platform%3DDesktop&hl=en-GB)
- [Do This](https://johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/) Brew Install, Node Removal, etc, Node install without SUDU! NPM install
- See programming: setup of bower-away (to migrate away from bower), and yarn (replacement to bower)

## iMac

- iTunes - Drag and drop not working - Plug in the device. Select device in iTunes and make sure that \"Manage my music manually\" is checked
- Install Xcode from Apple Store
- Then open Xcode, go into preferences, downloads and download command line tools
- perl - CPAN
  - open a Terminal session - to confirm Perl is installed, use: mac\$ perl -v
  - mac\$ sudo su
  - Password: AdminPassword
  - mac# cpan
  - cpan\>i /TableExtract/ finds all modules with TableExtract
  - cpan\[n\]\> install ModuleName
    - If you get flaky results\... eg: Cant install without force because dependency\.... Try doing install CPAN.. then close the session (q) and get back into CPAN (this worked for me in Aug 2015)
  - cpan\[n\]\> q \# ends the CPAN session
  - mac# exit \# exits sudo and returns Terminal session normal user permissions
- See programming section of wiki for list of perl modules
- setup cron entry to run Quotes2.pl\.... use Cronnix
- enable locate,, necessary to build the database. the command is: sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist
- Enable Indexing on external drive\... So Spotlight can search: sudo mdutil -i on /Volumes/\"Drive name\"
- Install MacPorts (provides command line install similar to YUM, APT-GET). [MacPorts](http://guide.macports.org/)
- Install Python Package Manager: sudo easy_install pip
- Install MySQLdb (python connection to mysql).. Uses PIP so need to do the step above
  - Edit \~/.profile\.... type: nano \~/.profile
  - Copy and paste the following two line

    export PATH=/usr/local/mysql/bin:$PATH
    export DYLD_LIBRARY_PATH=/usr/local/mysql/lib/

- - Save and exit. Afterwords execute the following command

    source  ~/.profile

- - sudo pip install -Iv <http://sourceforge.net/projects/mysql-python/files/latest/download?source=files>
  - NOTE THIS WAS THE RECOMMENDED ENTRY BUT It installed 1.2.5 which doesnt work\.... so use the above and verify its 1.2.4\...\... Install MySQLdb: sudo pip install MySQL-python
  - To test if everything works fine just try: python -c \"import MySQLdb\" should not show any errors
- Install schemasync.. [Link](http://schemasync.org/)

## Older Shuttle

- SS51G (XPC)
- [Shuttle Site for Model](http://www.shuttle.eu/_archive/older/en/ss51g_faq.htm)

## Newer Shuttle

- SHUTTLE XPC - SN25P (see setup section on this page)
- [Specification](http://global.shuttle.com/news/productsSpec?productId=89)
- AMD AthlonTM 64/Athlon64 FX / Socket 939 CPUs / 1 GHz system bus with 2000MT/s Hyper- Transport link
- [enable SSH on Ubuntu](https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-20-04/)

## Shuttle Information

- Hard Drive - Model Number: WDC WD10EARS-00Y5B1, Unit Serial Number: WD-WMAV51351594, Firmware Number: 80.00A80, 1TB - retrieved info on Nov 2011

## Shuttle XPC Linux 2021

- Installed 1TB drive and ubuntu
- Everything works great\... had to fool around a little to get wireless/wifi to work but that was it\....
- Installed DVGRAB to capture MiniDV video from camcorder and FFMPEG to convert AVI to MKV
- `sudo nmcli general logging level WARN domain SUPPLICANT` Change logging level for Supplicant Messages to Warning or Higher\... Did this to stop the INFO status messages that were getting generated to syslog on Ubuntu 2021-02

## Shuttle XPC Linux (Old - did this around 2015)

- Install Ubuntu - use sda partition.. 20gb root, 6gb swap
- Install pyNeighborhood
- Do Updates.. There will be 100+
- update fstab to mount to NAS
- Install Kino to capture video from the video camera\...
- Preferences, Screen Saver, PictureViewer, Also select dont lock
- Install adobe flash pluging (applications, software center, search adobe flash)
- System, Admin, Printer, Search Network Printer, HP should be found
- System Admin, Hardware Drivers\... nVidia - Do Recommended\..... QUIETED DOWN THE FAN!!!
- Optical S/PDIF not working
  - Installed gnome-alsamixer\... and ran \" gnome-alsamixer\" in terminal to bring up mixer and enabled iec958
  - Tried a bunch of things\... Finally went into System, Preference, Sound\... Changed profile to DIGITAL\... Got no sound in fact analog stopped\... Then did Test Speakers and the Receiver started working\.... Still trying to get the analog to work\...

## Getting Sound to Output on both Analog and Digital on Ubuntu

- from this web page: [CLick](http://ubuntuforums.org/showthread.php?t=875268&page=3)
- based on information from this web page [Click](http://www.randomwalking.com/project.php?project=mediapc)

<!-- -->

- Step 1 - Sudo Edit: /usr/share/pulseaudio/alsa-mixer/profile-sets/default.conf
  - uncomment the bottom example definition (remove the \# sign before each of the lines below)
  - \[Profile output:analog-stereo+output:iec958-stereo+input:analog-stereo\]
  - description = Foobar
  - output-mappings = analog-stereo iec958-stereo
  - input-mappings = analog-stereo
  - I didn't even change the description even though it would probably be a good idea.

<!-- -->

- Step 2 - install paprefs using apt-get or whatever you like (this is a pulse audio pref gui)
- Reboot
- Step 3 - I opened the paprefs System \> Preferences \> Pulse Audio Preferences, Navigate to the \"Simultaneous Output\" tab and select \"Add virtual output\...\"., reboot machine again (this time very necessary)
- Step 4 - open normal sound preferences: System \> Preferences \> Sound\.... In the \"Hardware\" tab select the Profile named \"Foobar\" or whatever you used for your description in step 1. Then select the \"Output\" tab and choose the device labeled \"Simultaneous output to Internal Audio Digital Stereo (IEC985), Internal Audio Analog Stereo\" or whatever matches what you are trying to do.

## Computer Problems

- Delayed Write Failure on Shuttle PC - April 2010
  - Tried registry change - no change\... Jiggled cable and took off case.. Happening less frequently but it is still a problem. Hard Drive was failing\... replaced

<!-- -->

- Norton Ghost / .Net Framework Crash - April 2010
  - configuration system failed to initialize
  - Select DETAILS on the dialog box.. find the name of the user Config file that caused the problem. Delete the config file

## Dual Monitor Setup T400 IBM Laptop

- Click Intel Graphics Driver (in system tray)
- select Graphics Options \--\> Output\... select MONITOR
- this will shut down the laptop display and will display everything on the monitor
- now go into desktop setup and select the laptop monitor and choose to extend the desktop

## Ubunutu Errors

- In the /var/log/syslog file I was seeing: \"My unqualified host name (pwinter-linux) unknown; sleeping for retry\"
- website suggested changing hosts file (/etc/hosts)

/etc/hosts

------------------------------------------------------------------------

127.0.0.1 localhost.localdomain localhost myhostname \<\-\-- order matters!!!

- My host file was:

127.0.0.1 localhost 127.0.1.1 pwinter-linux

- I changed it to:

127.0.0.1 localhost.localdomain localhost pwinter-linux 127.0.1.1 pwinter-linux

## Handy Commands - Windows

- go to Start \> Run, and type: sfc /scannow This scans your whole computer and makes sure there aren't critical windows files missing

## Shuttle PC - BSOD Errors

- USE BLUESCREENVIEW to see the details behind BSOD
- 12/1/09 - An Attempt was made to write to read-only memory
- 12/4/09 - IRQL_NOT_LESS_OR_EQUAL - DirectX Graphics Driver, dxg.sys dxg.sys+3e91
- 04/17/10 - IRQL_NOT_LESS_OR_EQUAL - DirectX Graphics Driver, dxg.sys dxg.sys+3e91

## Work Laptop - Dell Latitude E7450

- Perl: Added to Path: C:\\Perl\\bin\\ To Update: Computer, Properties, System Properties, Advanced, Environment Variables
- Request to install - These are Packaged and Ara was able to install them: KeyPass, Access, Visio, Project, Firefox, Chrome, Notepad++, BeyondCompare, FileZilla, Reflections, Perl
- Installed myself -

## Work Laptop - T430

- Do this before\....
  - Move everything to MyDocuments 1) Outlook archives
  - Copy Outlook Macros to Templates (within MyDocuments)
  - Backup FireFox bookmarks and toolbars to MyDocuments\\Bookmarks
  - MS-Access setup config\.... ODBC Connections for RPM - Screenshot in the MyDocuments\\Databases folder
  - One Note files
  - Favorites backup
  - TnsNames and .Ora files store in the MyDocuments\\Databases folder
- Do this once on the new laptop\....
  - Right click START and select properties
  - Monitor L2440p (4420)
    - Required files should be here: C:\\Documents and Settings\\paul-winter\\My Documents\\Drivers\\Lenova Thinkvision L2440p Drivers
    - If not\... you can download them here: [ICC](http://support.lenovo.com/en_US/downloads/detail.page?&LegacyDocID=MIGR-72474)
    - Go into MyComputer, Hardware, Device, Monitors, Right Click Plug and Play, Update Driver, Not This Time, Install From Specific Location, Dont Search \"I will install\"
  - install printers
    - Big one: \\\\usnwd11fp03cn\\NOR-N4C-13
    - Color near lauren: \\\\usnwd11fp03cn\\NOR-N3F-02
    - Color near mazie: \\\\usnwd11fp03cn\\NOR-N4C-10
  - oracle
    - Install Oracle Client.. NOTE: It may already be installed\... Check C:\\Oracle\\
    - Install TNSNAMES.ORA (get it from the DBA). Also, see OneNote for SBAPROD entry (its in the Oracle page, under DataBases, Under systems)
    - Configure ODBC
  - Instant Search (Do this after the Office 2007 Install)
    - Get it here: [Click](http://www.microsoft.com/en-us/download/confirmation.aspx?id=23)
  - Excel - Copy Templates and Personal.xslb to C:\\Program Files\\Microsoft Office\\Office12\\XLSTART
  - Outlook - Go into VBA and Import Outlook Macros
  - Run Apps that Require More Downloads and Configuration
    - Webtime - installs Java JRE
  - Add Favorites to the My Places toolbar. [Click here](http://office.microsoft.com/en-us/word-help/organize-quick-file-access-by-using-the-my-places-bar-HA001233043.aspx#BM10)
  - Show extensions - registry edit: [Regedit](http://www.howtofixcomputers.com/forums/windows-xp/need-registry-setting-show-file-extensions-252226.html)
  - In explorer map Q drive to \\\\hou-rpm-01\\d\$
  - Copy Remote Desktop (Start, Programs, Accessories) out to the main start menu\...
  - Verify Remote Desktop works: RPM Server: hou-rpm-01.aacus.synhrgy.com aacus is the domain

### Apps - Request Install

- Project 2003
- OnDemand
- Office with MS Access and Visio
- Quickconnect VPN
- 3270
- Remote Desktop
- Admin Rights
- OneNote (Is this part of Office)
- CITRIX (base install?)
- Crash Plan
- OmniStation (I can probably install this)

### Apps - I will install

- Erwin
- MWSnap
- Firefox
- Oracle Client -- 10g -- download from Oracle or Dan Collins has CD
- SourceCop
- Crimson Editor
- Perl
- PHP
- Informatica
- Keepass
- TrueCrypt
- StarTeam
- Locate32
- Visual Studio 2010
- Putty
- FileZilla
- PitStock
- XML Spy
- DBComparer

### T400

- Firefox wouldnt recognize the scroll button on the Lenovo mouse\.... Go into Control Panel, Mouse, Wheel (tab), Select \"Enable Universal Scrolling\", Select \"Exceptions\", Browse to Firefox.exe (mozilla folder) and add it\.... solved problem April 2010

## Laptop T41

- New Wifi card: Panda Wireless. lsusb gives: 5370 Ralink Technology, Corp. RT5370 Wireless Adapter
  - Installation: [Instructions](http://ubuntuforums.org/showthread.php?t=1949996)
  - NOTE!!! CRITICAL!!! in the above instructions enter this: modprobe rt5572sta instead of whats in the instructions
- OLD wifi card: Linksys WPC600N\... WI1 chip1: Broadcom BCM4321
- Linux Mint - Installed Jan 2014 (The WiFi on XFCE got corrupt and would not work anymore)
  - Instructions for Install\...
  - GParted to format the whole drive as Fat16 (or Fat32). If you dont do this you get grub_errors\... and/or 'end of disk' errors
  - Installed Linux Mint Version 13 (Long Term Support) KDE\... The newer versions all seemed to hang when booting from USB
  - Used following instructions for getting files on to USB using the Mac [Click](http://blog.tinned-software.net/create-bootable-usb-stick-from-iso-in-mac-os-x/) NOTE - I think dropping ISO to USB is easier if done on Linux
  - Wifi - once linux-mint is installed.. go into additional drivers and activate the broadcom item. that's it
  - LAMP - MySql, PHP, Apache - sudo tasksel install lamp-server
  - WebStorm, Yeoman, etc [[Programming#Installing WebStorm.2C YeoMan and Stuff on Linux " Link"|Link]]
- XFCE/Ubuntu install Dec 2013
  - \* Wireless was not working after xfce install\... installed Wicd and that fixed it. I ran this command before the wicd install but I'm not sure if it was necessary (sudo apt-get install ndisgtk)
- Dec 2013 - Hard drive crashed and was dead.. reinstalled the old one (that was previously getting write errors)
- for WebStorm, Yeoman, Node, etc see Programming page of this wiki
- MySql Workbench (Data Modeling) - Install via Synaptic Package Manager

## Kitty Laptop R40

- XP Pro Install
- DRIVERS\... This is critical\... Until these are installed the PCMCIA card will not be recognized
  - Download from Lenova
    - Display
    - Network
    - Wireless Network
  - Put them on R40.. Extract them to C: Driver
  - Go to Computer, Profile, Hardware, Devices
  - Select Network Controller.. select install drivers\... navigate to driver folder install
  - Select Ethernet Controller.. select install drivers\... navigate to driver folder install
  - Go into Drivers folder select Display, find setup and run
- Linksys Card download [http://homesupport.cisco.com/en-us/wireless/lbc/WPC54G Here](http://homesupport.cisco.com/en-us/wireless/lbc/WPC54G_Here "http://homesupport.cisco.com/en-us/wireless/lbc/WPC54G Here")

## Shuttle PC - Restore Back to 2008

- !!!!!!!!!!!!!! Things to do before doing the restore: !!!!!!!!!!!! 1) Backup FireFox Bookmarks

<!-- -->

- Done on Nov 30th 2009 using Norton Ghost
- Done on April 26th 2010 using Norton Ghost

:   April 2010 - After I restored to the 2008 Norton Ghost back up and did everything on the list I did a new backup and put it in: E:\\Norton Backups\\SHUTTLE-NEW_C_Drive001

- Setup password on the Admin Account: Paul Winter
- Stop prompting for password at logon [http://www.computerhope.com/issues/ch000536.htm Click](http://www.computerhope.com/issues/ch000536.htm_Click "http://www.computerhope.com/issues/ch000536.htm Click"). Cmd Prompt: Control Userpasswords2, Uncheck the box for \"Users must enter a user name and password to use this computer.\" Must enter Paul Winter and associated password

<!-- -->

- Remove Unwanted Programs:
  - ZoneAlarm, Deduction Pro, TaxCut 2007, Nero, PDF creation,

<!-- -->

- Drivers
  - Run Microsoft Update (Start, Programs, Microsoft Update). This will take a long time (10 to 15 minutes to scan the PC\... Then 45 minutes to install everything). A reboot is usually required
  - Run Microsoft Update AGAIN\... Look at hardware updates that are recommended. I think they are optional\... but it's CRITICAL that the nVIDIA display drivers and nVIDIA network drivers are installed\... This seems to have a HUGE impact on the performance of the system.

<!-- -->

- Additional Drivers (I've had to do these on prior restores but I think if you do the above (microsoft update) it may not be necessary
  - Install Dell 2005fpw driver (download from dell) [http://support.dell.com/support/downloads/download.aspx?releaseid=R86087&formatcnt=1&libid=0&fileid=112691 Dell Driver Download Page](http://support.dell.com/support/downloads/download.aspx?releaseid=R86087&formatcnt=1&libid=0&fileid=112691_Dell_Driver_Download_Page "http://support.dell.com/support/downloads/download.aspx?releaseid=R86087&formatcnt=1&libid=0&fileid=112691 Dell Driver Download Page")
  - Install nVidia Display Drivers - Run Automatic Scan (Must be done in IE) to identify correct display driver [http://www.nvidia.com/Download/Scan.aspx?lang=en-us Click for Scan](http://www.nvidia.com/Download/Scan.aspx?lang=en-us_Click_for_Scan "http://www.nvidia.com/Download/Scan.aspx?lang=en-us Click for Scan")

<!-- -->

- Network and Sharing
  - Run network setup and specify that computer can be shared
  - Set up MyDocuments as a shared folder and check allow others to update the files

<!-- -->

- Excel.
  - change macro security level to Medium (user is asked whether to enable macros)
  - open macd workbook. view certificate. walk through process to install certificate
  - Add Excel Macros and Templates to Microsoft Folder (copy them from ZumoDrive)
  - Schedule MACD Task.. Control Panel/Schedule Task\... Then COPY the excel job from My Documents\\Stocks. If necessary, you can just create a new scheduled task

<!-- -->

- Purge Old Norton Ghost Backups and Re-Establish MyDocuments Backup
- Add script to map to Linux server to logon process (see Enable Logon Scripts below)
- Firefox - Import Bookmarks (Bookmarks, Organize, Import/Export, Select File)

<!-- -->

- Programs to Add
  - ZumoDrive
  - FoxIt Reader (do custom install so the toolbars and ebay links dont get created)
  - TrueCrypt
  - ActiveState Perl [http://www.activestate.com/ Click](http://www.activestate.com/_Click "http://www.activestate.com/ Click")
  - Disk Defraggler
  - Comodo Internet Suite (free download from their site)
  - CDBurnerXP - Allows you to create ISO images and Burn CD and DVD
  - HP Printer Software (using CD - in tupperware)
  - PitStock
  - Keepass

<!-- -->

- The whole process took about 1.5 hours\.... And is totally worth it\.... PC Is much better.

## Enable Logon Scripts

`  1. Click Start and click Run.`\
`  2. Type gpedit.msc and Click OK.`\
`  3. Expand the following: User Configuration\Windows Settings\Scripts (Logon/Logoff).`\
`  4. In the details pane, double click Logon.`\
`  5. Click Add.`\
`  6. Click Browse to locate the script you want to use and click Open.`\
`  7. Click OK.`\
`  8. Type in any script parameters you want to use and Click OK.`\
`  9. Click OK.`

## MISCELLANEOUS

- Install SpeedFan on PCs - great at telling temp of GPU, VideoCard, CPU, etc.

## SHUTTLE XPC - SN25P SETUP

**Hardware Info**

- NVIDIA nForce 4 Ultra is the chipset that comes on the PC. The drivers can be downloaded from nVidia
- Current Card\.... nVidia GeForce 7900GS 256MB PCI-E x16 Video Card

<!-- -->

- OLD CARD\.....EVGA Graphics Card - Chip is from nVidia - 7800 GT - You can download software and drivers from nVidia

<!-- -->

- CPU is Dual Core - AMD Athlon - AMD 64 X2 to be exact
- 2GB Memory
- Two - Western Digital Caviar SE16 WD2500KS - 250GB each

**Software Installation**

- [[old sw installation version]]
- Use Windows 32bit instead of 64 (see old version notes on why)
- Do Not use RAID (see old version notes on why\.... and how to turn it OFF/ON)
- Insert Windows XP CD in Drive and restart computer
- It'll takes 4-5 minutes for DHCP since its not on the LAN (only occurs if writing to a fresh disk)
- It usually gets to the DHCP and takes 4-5 minutes (this is because the LAN drivers aren't installed and it can't find the network
- Install XP
  - Partition the drive as part of the installation\... 32GB for OS, Use the regular format (not quick)
- Reboot
- Install nVidia Chipsets 6.86 (this fixes the LAN/Network)
- Download and Install AMD Processor drivers - [Click](http://www.amd.com/us-en/Processors/TechnicalResources/0,,30_182_871_9706,00.html) If the link doesn't work, Goto AMD.com, Support, Drivers and Utilities, AMD Athlon 64 X2 (dual core)
  - AMD_Dual-Core_Optimizer_113 - Setup.exe
  - AMD_Power_Monitor_120 - setup.exe
  - AMD_Processor_Driver_1320053 - setup.exe
  - CPUInfoVersion2.1.1 - setup.exe
- Run Windows Update - Custom. This will install the wireless drivers and get that working and it'll also install the Audio drivers
- Install Video Drivers (download from nVidia. GeForce, 7 Series for Windows XP. I used ForceWare Release 169)\... NOTE - I'm not sure if this is necessary\..... and I worry that the quality of the resolution is poor (example - before installing the resolution can go to 2048x1536 and after the install it seems limited to 1240x1080).. The ODD thing is after I did the Windows update the most resolution I could get was 1024x768\... Very Strange.

**VIDEO SETUP**

- To view on the TV - Run the nVidia Control Panel
- Run multiple displays
- Set the PC Display to 800x600 (If it's set to more than this then it won't display on the PC\... what happens is the TV only displays a portion of what's on the computer)\... So the trick is to have the PC resolution set LOWER than the TV Resolution Setting\... This definitely works
- I've tried this and it seems to work even better\...\... Set the PC resolution to the highest possible\... Then set TV to the highest possible.. The TV will put it to something smaller (the most it can support). In my case it was 1024x768 or something close to this\.... THEN go back to the PC and set the resolution to the same thing\... This allows you to get the highest resolution possible.
- When doing the TV/Multiple Setup select CLONE\... If you select DualVision then it treats the PC like and EXTENSION of the PC (which you don't want)

**PROGRAMS TO INSTALLS**

- Office, Visio
- Perl, PHP, Crimson Editor
- Firefox and Plug-Ins (Delicous,), jBidWatcher
- WinAmp, VLC, WinDVD, DVD Shrink, Nero,
- Photoshop,
- Zone-Alarm Firewall and AntiVirus, KeePass, Diskkeeper, Norton Ghost
- Call of Duty, Half Life,
- PerlTidy [Click](http://perltidy.sourceforge.net/tutorial.html)

**VNC SERVER SETUP**

- Download Free Edition (you go into downloads on the site and once you click FREE edition, it'll give you choices\... select the Windows version (VNC Viewer and VNC Server combined) I used version 4.1.2 and install
- Make sure you setup password
- Change firewall to open port 5900 (for 1st user), 5901 for 2nd etc
- Port forward so from Mercer it can go outbound on a standard web port
- Externally 8080 maps to 5902, or 8081 maps to 5901

## Firewall Stuff

- Port Forwarding
  - 8090 maps to Linux 4040 (Subsonic)
  - 8080 maps to 5902, or 8081 maps to 5901 (VNC)

## NAS Mount

- if you get a superblock error\... install pyneighborhood (ubuntu) which will install samba and fixes this

## LINUX SERVER

- Apache note\.... Oct 2011\.... the symbolic links from /var/www to my home directory could not be accessed through the browser\... Had to go into /home/ select pwinter then go to the permissions tab\...make sure OTHER was setup with authority to access\.... this fixed it\...

**HARDY HERON INSTALLATION**

- Before Starting Backup\....
  - home directory
  - usr/lib/cgi-bin
  - export CRON
  - backup all the MySQL databases
  - dpkg --get-selections \--\> list of all packages\... pipe to home directory
  - back up the entire /etc directory
  - var/www \--\> or backup all of VAR but skip the logs
  - copy started tasks (eg - script to start VNC, etc)
  - Backup /etc/rc.local (this is where you can start stuff during logon script)

<!-- -->

- Download Ubuntu and Burn to CD, boot up from the CD
- Click install and follow directions\... IMPORTANT - Driver PARTITIONING\....
  - HDA which I think is sda
    - / 9gb ext3
    - swap 4gb
    - 195gb xfs or ext3
  - HDC which I think is sdb
    - THESE SHOULDNT BE TOUCHED DURING INSTALL
    - 1 - myfiles, 2 - mymusic, 3 - mypictures, 4 - myextraspace
- Fix fstab
  - /dev/sdb1 /hdc_MyFiles ext3 rw
  - /dev/sdb2 /hdc_MyMusic ext3 rw
  - /dev/sdb3 /hdc_MyPictures ext3 rw
  - /dev/sdb4 /hdc_MyExtraSpace ext3 rw
- Upgrade everything using package installer
- Install applications using package installer\... 1st Batch
  - Gparted
  - Apache
  - MySql
  - Perl, Include Mechanize, and TableExtract packages
  - PHP
  - VLC Player
- Install 2nd Batch\... still using package installer
  - Make sure Mysql is running
  - Mythtv
  - MediaWiki
- Install 3rd Batch.. still using package installer
  - MythWeb
  - TightVnc
  - FireFox - Delicious Extension
  - TightVNC [Click Here for Directions](https://help.ubuntu.com/community/VNC?highlight=(vnc)) [Click here to customize config file](https://help.ubuntu.com/community/VNC/Servers)
  - MediaWiki [Click Here for Directions](https://help.ubuntu.com/community/MediaWiki?highlight=%28mediawiki%29)
  - Partition any additional drives - Use Gparted LiveCD from source forge which allows you to boot from CD and resize, move, create delete partitions
- After partitions have been created add them to /etc/fstab so they're mounted on each boot
- Setup Sharing
  - Share folders to allow access from other Linux PCs and Windows - Done by right clicking on folder and specifying share (Ubuntu will install NFS and Samba if they're not there already)
  - sudo smbpasswd -a \<username\> this must be done 1x to set the password to enter in windows when mapping drive
  - Change change workgroup to MSHOME in smb.conf
- Setup mythtv - mythtv-setup\... make sure video card is setup as mpeg2 - pvr-X50
- Setup printer system, admin, printing. Select Network, Select Windows from Drop Down. Specify Host and select Printer
- Web\.....
  - Copy perl programs to /usr/lib/cgi-bin and make sure they're executable chmod 755
  - Copy php programs to /var/www
- Install truecrypt and gdecrypt
- Install MiniShowcase
  - Install php_gd library, php_cli (command line interface), php_gd (for image resizing)
  - Download minishowcase and unzip to /usr/share/minishowcase
  - Change order of galleries in config / settings file
  - run perl script (in pwinter/perlstuff) to create all the symbolic links

<!-- -->

- Setup Scheduled Jobs
  - \# m h dom mon dow command
  - 00 05 \* \* \* bash /home/pwinter/mysql/mysqlbackups
  - 30 20 \* \* 1,2,3,4,5 perl /home/pwinter/perlstuff/Quotes2.pl
  - 30 20 \* \* 0 perl /home/pwinter/perlstuff/Schwab.pl
  - 30 21 \* \* 0 perl /home/pwinter/perlstuff/Yahoo.pl

<!-- -->

- TightVNCServer
  - First, make sure your user has a passwd file (as already discussed)
  - Then I simply put this one line at the end of /etc/rc.local:
  - su user -c \"cd \~user && vncserver :1\"
  - where \"user\" is replaced with your username. All that does is switch user to your user, go to their home directory, and call vncserver :1 like you would if you were logged in. Not very sophisticated, but it worked for me.
  - I used the this in my /etc/rc.local file:
    - su pwinter -c \"cd \~pwinter && vncserver -geometry 1280x1024 :1\"
    - su pwinter -c \"cd \~pwinter && vncserver :2\"
- Other Software
  - Quanta Plus - Programming IDE / Text Editor for PHP and Perl

<!-- -->

- Video ffmpeg that is able to do unrestricted codecs
  - [- Go Here and Click Repository HowTo](http://medibuntu.org/repository.php)

**OLD DO NOT USE - UBUNTU FEISTY FAWN INSTALLATION**

- Basic Instructions about Installing Ubuntu [Click Here for Directions](https://help.ubuntu.com/community/MythTV_Feisty_Backend_Frontend_Desktop)
- Download Ubuntu 7.04 - Feisty Fawn - Desktop x86 [Click Here for Directions](http://releases.ubuntu.com/feisty/)
- Burn image to CD using Alcohol
- Boot from image
- Click install and follow directions
- Reboot
- MythTV [Click Here for Directions](https://help.ubuntu.com/community/MythTV_Feisty)
- FireFox - Delicious Extension
- Apache and PHP5 [Click Here for Directions](http://www.howtogeek.com/howto/ubuntu/installing-php5-and-apache-on-ubuntu/)
- TightVNC [Click Here for Directions](https://help.ubuntu.com/community/VNC?highlight=(vnc)) [Click here to customize config file](https://help.ubuntu.com/community/VNC/Servers)
- MediaWiki [Click Here for Directions](https://help.ubuntu.com/community/MediaWiki?highlight=%28mediawiki%29)
- GSTreamer - Needed to play MP3 - Get it from Synaptic Package Manager. This is the one to get \--\> gstreamer0.10-plugins-ugly
- Perl for Apache (Perl is installed with Ubuntu this allows you to use it with apache [Directions](http://ubuntuforums.org/archive/index.php/t-422412.html)
- this is what I needed to finally get perl working from cgi-bin\...

[click here for forum entry](http://ubuntuforums.org/archive/index.php/t-16578.html)

- - this is the code from the site that works
  - Probably too late, but, I found with Ubuntu Server (Apache2.0.55) to run cgi, perl scripts from any directory I had to set, in
    1.  /etc/apache2/apache2.conf
  - AddHandler cgi-script .cgi
  - \<Files \~ \"\\.pl\$\"\>
  - Options +ExecCGI
  - \</Files\>
  - \<Files \~ \"\\.cgi\$\"\>
  - Options +ExecCGI
  - \</Files\>
- Partition any additional drives - Use Gparted LiveCD from source forge which allows you to boot from CD and resize, move, create delete partitions
- After partitions have been created add them to /etc/fstab so they're mounted on each boot
- Share folders to allow access from other Linux PCs and Windows - Done by right clicking on folder and specifying share (Ubuntu will install NFS and Samba if they're not there already)
- sudo smbpasswd -a \<username\> this must be done 1x to set the password to enter in windows when mapping drive
- Setup printer system, admin, printing. Select Network, Select Windows from Drop Down. Specify Host and select Printer
- PerlTidy [Click](http://perltidy.sourceforge.net/tutorial.html)

## T41

- Attach a LAN/Ethernet Cable BEFORE you start the install.
- After the install I went into MyComputer, Properties, Devices, and Disabled Batteris (2 items)
- Install on C: partition (leave D: untouched)
- I chose NOT to accept the battery software in 2011\... It prompted me 4-6 times telling me it could not install it\...but it seems OK.
- Use this link for the Ethernet Controller Driver [Link](http://www-307.ibm.com/pc/support/site.wss/document.do?lndocid=MIGR-62922)
  - It is the Intel Pro 1000 that works
- Install above driver\... THEN.. run Windows Update\...
- Software Installs
  - FireFox
  - MagicISO
  - Office 2007
  - Norton Ghost (from hdc_MyFiles)
  - Adobe Flash
  - Antivirus / Firewall - ????
  - Peerblock
  - RealVNC - VNC Viewer
  - FolderSize (from hdc_MyFiles)

### TV-out

- To get video - install T40 ATI drivers (even though it says T41 is included in the OS.. you need the T40 drivers)
- Connect S-Video
- Set resolution to 800x600
- go into Advanced, select Displays, Make TV the primary (NOTE - you can NOT have a video going when this is done or the changes wont be applied)
