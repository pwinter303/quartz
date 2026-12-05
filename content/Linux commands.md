---
title: Linux commands
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Sudo, Access Logs

- `tail /var/log/httpd/access_log`
- `sudo su -` -- this allows you to navigate to /var/log/httpd/ and ls the files... and tail directly..... exit (after you're done)

## Memory

- `ps -o pid,user,%mem,command ax | sort -b -k3 -r` show memory usage by process... shows what % of total each process is using...
- `free -m` show memory available... used...
- `free -m | awk '$1 ~/[Mm]em/ {print $2}' ; sysctl -a 2>/dev/null | grep vm.over ; grep -i commitlimit /proc/meminfo` shows the amount of memory that can be used above and beyond the physical memory... eg... Swap
- [ps_mem.py](https://raw.githubusercontent.com/pixelb/ps_mem/master/ps_mem.py) this is AWESOME... installed on AWS (Scripts folder). Run as sudo. Summarizes memory usage by application `sudo python3 ~/Scripts/ps_mem.py`

## Hardware and Networking

- `sudo lshw` This reports on EVERYTHING on the computer... CPU, Memory, Network Interfaces, Wifi
- `sudo lshw -class network` similar to above but returns all the details on the network related devices
- `nmcli`. Ubuntu shows the Network Manager Configuration
- `nmcli device show` shows the connections on Ubuntu.... lists the connection, IP address, tells if it's wired/wireless
- `nmcli -o` On Ubuntu shows overview
- [nmcli examples](https://www.geeksforgeeks.org/nmcli-command-in-linux-with-examples/)
- `sudo nmcli general logging level WARN domain SUPPLICANT` Change logging level for Supplicant Messages to Warning or Higher... Did this to stop the INFO status messages that were getting generated to syslog on Ubuntu 2021-02

## Reducing Log Sizes

- `sudo journalctl --vacuum-size=50M` this reduces the size of the journaling log to 50MB... did this on EC2 on 2022-12-03

## Amazon Q Generated Commands to Reduce Space

- did these in 2025-08 and it freed up 2GB of space!

1.  Clean yum cache

sudo yum clean all

1.  Remove old kernels (if any)

sudo package-cleanup --oldkernels --count=1 2>/dev/null || echo "No old kernels to remove"

1.  Clean up temporary files

sudo rm -rf /tmp/* sudo rm -rf /var/tmp/*

1.  Check disk usage to see what's taking up space

df -h du -sh /var/cache/* 2>/dev/null | sort -hr

1.  Clean up log files if they're large

sudo find /var/log -name "*.log" -type f -size +100M -exec truncate -s 0 {} ;

1.  Clean up any old package downloads

sudo rm -rf /var/cache/yum/*

After cleaning up, check available space: bash df -h

If you're still low on space, let's see what's using the most: bash

1.  Find largest directories

sudo du -sh /* 2>/dev/null | sort -hr | head -10

1.  Check if there are large files in common locations

sudo find /var -type f -size +100M 2>/dev/null | head -10

## Reducing Cache Storage

- `sudo yum clean all`
- `sudo du -h /var --max-depth=1`
- [how to clear yum cache](https://www.hivelocity.net/kb/how-to-clear-the-yum-cache/)

## Reducing MySQL

- [[Mysql Commands and Tips#BinLog "BinLog on this wiki"|BinLog on this wiki]]

## Restart UI

- 2021: Display on Ubuntu froze on Shuttle PC... Used this to restart it from an ssh session:`sudo systemctl restart gdm`

## Git

- [[Programming#BASIC Git.2FGithub.2FCodeCommit Commands "Git & CodeCommit on this wiki"|Git & CodeCommit on this wiki]]

## LS Alias

- `nano ~/.bash_profile`
- `alias ls="ls -ahl --color"`
- Do this to reload bash: `source ~/.bash_profile`

## Linux Mint

- from one of the LinuxMint sites: Linux Mint 18.2, which is based on Ubuntu 16.04 aka Xenial,

## Verifying Signatures

- GPG
- First, need to get the public key installed
  - This is the command for TOR: gpg --keyserver pool.sks-keyservers.net --recv-keys 0x4E2C6E8793298290
    - The KEYS needs to be provided by the person that created the signature
- Then download the software package and the key
- Then run gpg --verify signatureFile.asc softwarePackage.tar
  - for TOR: gpg --verify tor.sig tor-browser-linux64-7.0.9_en-US.tar.xz
  - Should see something like:
    - gpg: Signature made Fri 03 Nov 2017 04:54:36 AM EDT using RSA key ID C3C07136
    - gpg: Good signature from "Tor Browser Developers (signing key) <torbrowser@torproject.org>"

## Convert Flac to MP3

- Works in OSX/MAC. Navigate to the folder containing flac files. Then run the command below
- for f in *.flac; do ffmpeg -i "$f" -aq 1 "${f%flac}mp3"; done

## Size - Storage

- `sudo du -h --max-depth=1 /var` Show size of each folder in var directory... but only go down 1 level (folders directly within var)
- Folder size: du -sh file_path

## Shell

- which shell am I using: 
```
ps $$
```

- if bash shell cannot find a program (eg: mysql) add it to the .bash_profile (in user folder under home): export PATH=${PATH}:/usr/local/mysql/bin

## Batch File Rename on Mac

- See Mac page [[Mac]]

## Delete

- rm -r mydir

## Finding & Searching Stuff

- Paramaters for grep...
  - -i (ignore case) -e (parameter) -E (multiple paramaters) -r (recursive). -n (show line number) --include=PATTERN (only search files whose name match the pattern)
- `cat yahoo_stock_data.csv | grep -wE 'full_time_employees|PAA' >yahoo_stock_data1.csv` this looks for records in the file yahoo_stock_data.csv that match EITHER full_time_employees OR PAA and writes the results to yahoo_stock_data1.csv
- `sudo grep -rni "err" /var/log/httpd/error_log` finding errors in the apache error_log file same as below... but by putting the search term first.. you don't have to include the -e argument
- `grep -rni /var/log/httpd/error_log -e "err"` finding errors in the apache error_log file
- find config in python files: `grep --include=*.py -R "/users/paulwinter/Scripts" -e 'config';`
- find mediawiki-old/ -iname "*Ski*" <--- find filenames with the string ski in them in the mediawiki-old directory or any subdirectory
- grep -rn '/path/to/somewhere/' -e "pattern" <--- finds pattern within any files within path (you can use . to search current directory)
- grep -rn . -e "pattern"
- find . -iname '*vacation*' <-- find files with vacation anywhere in the filename in the current directory
- find . -maxdepth 1 -type f -size +120c >@goodSymbols.txt <--- Find files that are larger than 120bytes (c = bytes) and pipe them to file... Useful for getting a good list of symbols
- ls | egrep '. ' <--- list files with spaces in them... You cannot use output from ls to do deletes because the parse is unreliable
- find ./ -name "* *" <-- find files with spaces in the names
- find ./ -name "* *" -exec rm -r "{}" ; <--- delete files with spaces in the names
- find ./ -name "._*" -exec rm -r "{}" ; <---- delete files that have ._ in the start
- find . -path ./Morningstar -prune -o -name '* *' -exec rm -r "{}" ; <-- same as above but skip Morningstar directory (Prune tells you to skip it)
- grep -rnw '/path/to/somewhere/' -e "pattern" <--- find pattern in path
- `find . -type f -newermt '2022-10-29 00:00:00'` find files based on modified date "newer mt=modified date"
- `find . -type f !-newermt '2022-10-29 00:00:00'` ! means NOT... so find files not newer.. (or older than)
- `find . -type f -newermt '2022-10-29 00:00:00' | wc -l` wc -l returns count of files (vs list of files)

## Tail

- Tail will show the last couple lines written to a file...... using the -n argument allows you to tell how many records to display`tail -n 15 error_log.txt`

## Yum

- `yum history info httpd` installation/removal history of a package
- `yum provides /bin/mail` to find which yum package created a specific bin module
- `yum list` shows all available packages in repositories
- `yum list|grep php` filter by php
- `sudo yum list installed` show all installed packages
- `sudo yum list installed|grep php` filter by php
- `sudo yum remove php56*` remove php56 and associated packages..
- `yum repolist` list repositories that yum is using
- `yum repolist all` show ALL repositories
- Repos are in this location: /etc/yum.repos.d/
- `repoquery -l packagename` Display files which a yum package contains

## Tar

- `zip -e archive_name.zip file1.txt file2.jpg` create password protected zip file on mac or linux... it will prompt for password
- tar -zxvf yourfile.tar.gz this will untar the file in the current directory
- tar -xvf ~/Downloads/mysql-stock_technical_analysis.sql.temp.tar.gz -C ~/Downloads/ --- untar file to the ~/Downloads folder...
- tar -cvf StockDataTue.tgz ~/TempData/Stocks/ <--- compress all the files in TempData/Stocks into an archive called StockDataTue.tgz

## Permissions

- u=user/owner, g=group, o=others, a=all
- r=read, w=write, x=execute
- grant execute access to all: chmod a+x filename
- remove write from others: chmod o-w filename
- grant write access to others: chmod o+w filename
- chmod -R 755 directory-name/ -R does it recursively
- User/Owner: RWX, Group: R X, All Others R X = chmod 755 backup.txt
- sudo chown -R apache:apache /var/www/html/in59minutes/

## Backups on Linux or Mac - MyBookLive

- NOTE : WARNING!!!! Be VERY VERY Careful with the --delete OPTION... It DELETES anything in the "TO" target that is not found.. So if the TO target has a mix of movies (eg: Shared Movies) and you sync to the MAC.. any movies not on the MAC will be DELETED!
- Great post on output of rsync [StackOverFlow](https://stackoverflow.com/questions/4493525/rsync-what-means-the-f-on-rsync-logs)
- NOTE: use --size-only to only compare on size! I think this is worthwhile because it REALLY speeds up the process
- Backup Documents on the Mac to MyBookLive: `rsync -a -v --delete --itemize-changes /Users/pwinter303/Documents/ /Volumes/Public/Shared Backups/Mac_Documents/`
- Backup Sites on the Mac to MyBookLive: `rsync -a -v --delete --itemize-changes /Users/pwinter303/Sites/ /Volumes/Public/Shared Backups/Mac_Sites/`
- Backup MyBookLive to External USB: `rsync -a -v --delete --itemize-changes /Volumes/Public/ /Volumes/PLWBACKUP/`
- Backup a specific directory to USB: `rsync -a -v --delete --itemize-changes /Volumes/Public/Shared Pictures/2013-04/ /Volumes/PLWBACKUP/Shared Pictures/2013-04/`

- BEST BEST BEST.. RUN bash script on MacBookPro /Users/paulwinter/Scripts/backupMyBookLiveToWDElements.sh
	- NOTE - Do a dry run before doing the actual backup (since Deletes are used) --dry-run (each section has a line item that will do the dry run)... ALSO!!!! Before you run the script... run the processes to copy stuff on to MyBookLive... eg... the scripts above that backup iMac to the backup folder on MyBookLive... Set these up for other computers too! (Eg: MacBookPro)
	- NOTE: You need to mount the encrypted drive that exists on WD Elements - It holds the /Backups and /ShareDocs from MyBookLive 
	- TrueCrypt select device (/dev/rdisk1s1) - 2026 - Used VeraCrypt - Password is in KeePass under "WD Elements Backup - TrueCrypt"
- Sample
    
```
fromFolder='/Volumes/Public/Shared Music/'
    toFolder="/Volumes/Untitled/SharedMusicBackups/"
    echo "Backing up $fromFolder  to-->  $toFolder"
    caffeinate -i rsync -vitr --progress --no-p --modify-window=1 --delete --exclude-from "$excludeMe" --delete-excluded --numeric-ids "$fromFolder" "$toFolder"

```


## Processes

- ps -ae | grep mythbackend

## SSH - Equivalent of Putty on the MAC

- if the server IP changes on AWS you get an error.. [Do This](https://stackabuse.com/how-to-fix-warning-remote-host-identification-has-changed-on-mac-and-linux/) basically delete the line in .ssh/knownhost file
- ssh username@server.address.com... example ssh root@192.168.1.9 (for mybooklive)

## Determine what is holding a file or mount busy

- fuser -m /dev/sdc1 where /dev/sdc1 is the mount point... example /mnt/NAS
  - this will return the PID and then you can use the following command to determine the functional name
- ps auxw|grep <actual PID>

## eMail

- mutt

## Splitting AVI files on Linux

- avisplit -s 700 -i my_file.avi
  - 700 is the maximum size of each file... my_file.avi is the file you want to split

## Miscellaneous

- CMD+K - Clears the current screen in terminal and all the scrollback
- Restart apache - sudo /etc/init.d/apache2 restart <-- Linux Only... Doesnt Work on Mac
- Search for text in files: grep "help" *.htm (this will search for the word help in htm files). *.* is valid
- Better way to search for text IN files -
  - grep -lir 'text to find' * -r does recursive look, -i ignores case, -l list the file
  - find /Volumes/Public/Shared Docs/ -name "*.pl" | grep -lir 'create_m' *
- truecrypt -u /dev/hda2 /mnt/tc
- Create Container File: /usr/bin/truecrypt --create test.tc
- Make truecrypt runable by users: sudo chmod u+s /usr/bin/truecrypt
- Mount encrypted file into user accessible folder: truecrypt --user-mount test.tc test_mnt_dir
- Unmount the encrypted file: truecrypt --dismount test.tc
- Copy a folder to new folder including subdirectories (should work with MV) cp -R dirtocopy/ newdir/
- history -c command that clears the terminal history
- Mp3 information including bitrate: mplayer -vo null -ao null -frames 0 -identify "./[CENSORED].mp3"

## File System Folders Etc

- Symbolic Link: ln -s /original/file /new/link example - ln -s /hdc_MyPictures/2007-03 /var/www/photography/galleries/2007_03
- SYMBOLIC LINK... ln -s /path/to/original /path/to/link
- Symbolic Link Example: -s /Users/paulwinter/TempData/Stocks/Charts /Users/paulwinter/Projects/stockTechnicalAnalysis/storage/app/public
- The recently opened documents are stored in these files: .recently-used .recently-used.xbel
- cd when there is a space in the name cd Nick Drake to change directory into the directory called Nick Drake
- Delete Files Older than 5 Days: find /path/to/files* -mtime +5 -exec rm {} ;

<!-- -->

- Disk Usage / Utilization - Go to directory and run this command..shows size of each subdirectory sorted smallest to larges. It takes a little while to run.
- sudo du -s -m * | sort -n

## Hardware Stuff - Drives Etc

- List hard drives ==> sudo fdisk -l
- show how drives are mounted to partitions ==> df -h (h switch shows it in Human Readable format)
- show how particular drive is being used ==> sudo fdisk /dev/hda (in this case show how the hda drive is being used)

## Bash Shells

- Command Not Found
  - If you get the error "command not found" when trying to run your bash script, it's because the directory that contains the script you're trying to run is not in your PATH. Use this command (entered at command prompt) to see directories in your PATH:
    - echo $PATH
  - You can run the script by preceding it with ./ for example ./myscript this will force it to look in the current directory
  - For a longer term solution add the directory to the .bashrc file (in your home directory - for example /home/pwinter/.bashrc. Here's an example to add my home directory to the path:
    - # PLW ADDED: add extra paths
    - export PATH=$PATH:/home/pwinter

## Scheduling Scripts and Cron

- [http://www.clickmojo.com/code/cron-tutorial.html http://www.clickmojo.com/code/cron-tutorial.html](http://www.clickmojo.com/code/cron-tutorial.html_http://www.clickmojo.com/code/cron-tutorial.html "http://www.clickmojo.com/code/cron-tutorial.html http://www.clickmojo.com/code/cron-tutorial.html")
- Enter crontab -e (at command prompt)
- sample for running a script every night at 6pm
  - MAILTO=cron@username.plus.com
  - 00 18 * * * /command/to/execute
- [Logging Cron Jobs](https://stackoverflow.com/questions/4811738/how-to-log-cron-jobs) the 2>&1 (at the end) causes stdout AND stderr to be output to the log.... without it... all you get is stdout...
  - `* * * * * myjob.sh >> /var/log/myjob.log 2>&1`
