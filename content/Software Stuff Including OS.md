---
title: Software Stuff Including OS
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## MindMaps

- Earlier (2012??) I am pretty sure I used Freemind
- 2024: DrawIO seems like a good solution\... I have that installed on MBP

## GPS - GARMIN - GPSMAP 76S

- To connect with Serial Cable on a PC that does not have serial port
  - find tiny blue CD.. XCS - Driver, USB
  - Insert it into the computer and navigate to E:\\Usb To Rs232\\XCS-232-340
  - Then run 340.exe
  - Plug in GPS to serial cable and blue serial cable adapter to PC.. on T41 it uses the lower USB port
  - Turn on GPS.. and it should recognize it

## Excel Data Connections

- Create in Excel and save (will go to MyDataSources)
- To change them.. you can make the updates via Notepad
- for my dashboard budget document. copy and paste each data file to the new year. open in notepad change year in URL. copy existing workbook and rename it to the new year. go into data connections. open each connection. select definition and repoint file to the new data connection file (that was just updated)

## Firefox

- Extensions to have
  - Firebug
  - Delicious

<!-- -->

- Miscellaneous
  - to edit config of firefox: enter this into address bar \--\> <about:config>

<!-- -->

- Stop FireFox from Asking to Restore Sessions
  - <about:config>
  - browser.sessionstore.enabled set to FALSE

<!-- -->

- firefox -no-remote -P
  - Note that the 'p' is capitalized.

## Oracle

- tnsping rpm_prod to make sure you can use OID to make sure it can resolve the name of connect string
- sqlplus userID/password@connectstring (connectstring example rpm_prod)

## MediaWiki

- Installation [Click Here for Directions](https://help.ubuntu.com/community/MediaWiki?highlight=%28mediawiki%29)

<!-- -->

- Change password - php changePassword.php \--user='username' \--password='foo'

<!-- -->

- /etc/apache2/conf.d/mediawiki1.7.conf \<\-- update this add add Alias for wiki

<!-- -->

- Change Logo
  - Upload your log to a directory, change mod to 755, then add your logo image path to LocalSettings.php file, for example:
  - \$wgLogo = \"/mediawiki/skins/common/images/Dna1.gif\";

<!-- -->

- To link to a sub heading or to an Anchor\... enter #anchor after the link. For example, this will link to Vermont section of the restaurant page [[RestaurantsOld#Vermont]]

<!-- -->

- Syntax [Click](http://en.wikipedia.org/wiki/Wikipedia:How_to_edit_a_page)
- Upgrading - [Click](http://www.mediawiki.org/wiki/Manual:Upgrading)

<!-- -->

- Setup Backups
  - /usr/bin/nice -n 19 /usr/bin/mysqldump -u \$USER \--password=\$PASSWORD \$DATABASE -c \| /usr/bin/nice -n 19 /bin/gzip -9 \> \~/backup/wiki-\$DATABASE-\$(date '+%Y%m%d').sql.gz

<!-- -->

- To Enable Uploads
  - Update LocalSettings.php (it's in the etc/mediawiki directory)
  - set the upload parameter to true
- Freemind Plug In
  - [Link to instructions](https://www.mediawiki.org/wiki/Extension:MMHandler)
  - Add: <https://www.mediawiki.org/wiki/Extension:MMHandler>
    - to the file includes/MagicMime.php
    - Doing the above will eliminate upload errors saying the mime type doesnt match the extension

## MiniShowCase

- Use this as my photo gallery on the Linux box
- Soft link ln -s /usr/share/minishowcase /var/www/photography
- Slide Show Time doesn't work - FIX - The problem is an extra line in libraries/ajax.init.js:
  - //var slideshow_time = \<?=printValue(\$settings\['slideshow_seconds'\]\[0\])?\>;
- update add_header.php file to include site title
- update index.html - set header to true so add_header.php is included
- update /galleries/\_info.txt to remove welcome
- update /styles/includes.css and make header h1 font 32px, color #FFF, background for header #111
- update /config/settings.php - change \# rows and \# of columns for thumbnails

## MythTV

- Setting up Backend for Remote Access
  - Update mysql to allow remote access (see mysql tips)
  - Add the userid/password to mysql
  - Run mythfrontend on the remote machine and enter userid/password that was setup in mysql
  - Changes on the host machine (the one that runs mythbackend)
    - run mythtv-setup - and make sure the IP addresses are set correctly
    - run mythfrontend - and make sure the IP addresses are set correctly

<!-- -->

- If backend IP address changes
  - update mysql.txt to change the IP address of the databse
  - issue
    - grant all on mythconverg.\* to mythtv@\"192.168.1.%\" identified by \"replace with password\";

<!-- -->

- Commands
  - mythtv-setup
  - mythbackend (starts backend)
  - mythfrontend

## Adobe Premier

- SlideShow - Image Size
  - To adjust the pixel aspect ratio of an imported still image:
  - 1\. Select the still imageS in the Project window.
  - 2\. Choose File \> Interpret Footage.
  - 3\. Select an option in the Pixel Aspect Ratio section, and click OK:
    - Use Pixel Aspect Ratio from File uses the original aspect ratio saved with the still image.
    - Conform To lets you choose from a list of standard aspect ratios.

<!-- -->

- Missing Timeline
  - Go in the Project Bin. There should be an item named \"Sequence 0x\". Double-click on it and your timeline will come back
  - If it's missing you can create a new item in project bin and select sequence

## SlideShows - Photo to DVD

- [[SlideShows - Photo to DVD]]

## Visio

- Visio - change square to rhombus trapezoid - draw rectangle or square, select the pencil tool, drag corner to change the shape
