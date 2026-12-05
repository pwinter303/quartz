---
title: Apache
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Adding a new SubDomain

- Did this in 2025-09 using Amazon Q:
- Created new directory in /var/www/html/stockoptions
- then\... added AAAA record on namecheap pointing at the IPV6 address
- 1\. Create the virtual host file: sudo nano /etc/httpd/conf.d/stockoptions.paulwinter.co.conf
- 2\. Add this configuration:

<code> apache \<VirtualHost \*:80\>

`   ServerName stockoptions.paulwinter.co`\
`   DocumentRoot /var/www/html/stockoptions`\
`   `\
`   <Directory /var/www/html/stockoptions>`\
`       AllowOverride All`\
`       Require all granted`\
`   </Directory>`\
`   `\
`   ErrorLog /var/log/httpd/stockoptions_error.log`\
`   CustomLog /var/log/httpd/stockoptions_access.log combined`

\</VirtualHost\>

\<VirtualHost \*:443\>

`   ServerName stockoptions.paulwinter.co`\
`   DocumentRoot /var/www/html/stockoptions`\
`   `\
`   <Directory /var/www/html/stockoptions>`\
`       AllowOverride All`\
`       Require all granted`\
`   </Directory>`\
`   `\
`   SSLEngine on`\
`   SSLCertificateFile /etc/letsencrypt/live/stockoptions.paulwinter.co/fullchain.pem`\
`   SSLCertificateKeyFile /etc/letsencrypt/live/stockoptions.paulwinter.co/privkey.pem`\
`   `\
`   ErrorLog /var/log/httpd/stockoptions_ssl_error.log`\
`   CustomLog /var/log/httpd/stockoptions_ssl_access.log combined`

\</VirtualHost\> </code>

- 3\. Stop Apache temporarily: sudo systemctl stop httpd
- 4\. Get/create the certificate: sudo certbot certonly \--standalone -d stockoptions.paulwinter.co
- 5\. Start Apache: sudo systemctl start httpd
- 6\. Restart Apache: sudo systemctl restart httpd

## Certificates/Let's Encrypt/CertBot

- Stop Apache (certbot will give error\... can't bind unless apache is stopped): `sudo systemctl stop httpd`
- Dry run `sudo certbot renew --dry-run`
- Real run `sudo certbot renew`
- Restart `sudo systemctl restart httpd`

## Commands on new Amazon Linux 2 EC2

- `sudo systemctl stop httpd`
- `sudo systemctl status httpd`
- `sudo systemctl start httpd`
- `sudo systemctl restart httpd`
- `sudo systemctl enable httpd` set apache to start on reboot of server
- `httpd -v` version of Apache
- `httpd -V` tons of information! MPM (event, pre-fork, etc) build date, modules
- `sudo httpd -M` list modules that apache is using
- `# curl -sL `[`https://raw.githubusercontent.com/richardforth/apache2buddy/master/apache2buddy.pl`](https://raw.githubusercontent.com/richardforth/apache2buddy/master/apache2buddy.pl)` | perl` Run apachebuddy.pl which tells how to tune apache.. this executes the file right from github\... you must sudo su - before you run this
- `sudo apachectl configtest` \# test apache config\... must be run as sudo or you'll get an error saying the certs dont exist (because non sudo users can't access the certs)
- 
- 
- 

## Logs

- `sudo nano /etc/logrotate.conf` - this is the config file for logging\... how many weeks to hold\... etc
  - 2022-12: changed it to only keep 3 weeks (was 4) on ec2

## Switching MPM

- how to switch from pre-fork to worker or event (newer versions)
- [Try These](https://www.learn-codes.net/php/install-php-fpm-centos-7/#centos-7-apache-24-with-php-fpm) This looks very thorough and includes installing fpm and fcgi\...
- [YouTube](https://youtu.be/zT2iCk7-HLs) good video.. easy to follow.. I did this 2022-10 but got this error: pache is running a threaded MPM, but your PHP Module is not compiled to be threadsafe. You need to recompile PHP\... Which I think is because FPM wasn't installed\...

## Apache in Other Sections of This Wiki

[[AWS-AmazonWebServices#Apache "SEE SECTION IN AWS"|SEE SECTION IN AWS]]

## Setting Up Multiple WebSites

- [Adding WebSite to Apache Using Virtual Hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-18-04)

## Troubleshooting

- `apachectl -S` USE THIS\... Lists all the Virtual Hosts\... Shows which ones is the default\... Shows ServerRoot, DocumentRoot, User & Group that the server runs under
- Found that in chrome\... after setting up virtual host for stocks.paulwinter.co\... that chrome was displaying findmeacollege code\... thought it was an issue with the virtual host setup\... but turned out it was a caching issue in chrome\... fixed\... by right clicking on page and selecting inspect to open development tools\... then right clicking on the page refresh button and selecting empty cache and hard reload
- Connection Refused\... 2022-01-14 on the MAC
- `sudo apachectl configtest` \<\-- Run this to determine if the connection is OK.. In my case it had errors tied to PHP not being found
- `apachectl -V | grep SERVER_CONFIG_FILE` \<\<\< this shows which http.conf file apache is using\..... Mac OSX keeps changing the location so this helped determine which one was being used\....

## Tuning

- 2021-06-21: Apache was running out of memory\.... BUT only when running the \"show stocks\" page in stocktechnicalanalysis\.... wiki was fine\... other pages were fine\....
  - decrease MaxRequestWorkers from 3 to 2\... didn't seem to help
  - increased memory_limit = 356M (was 256M) in /etc/php.ini (ran <http://paulwinter.co/phpinfo.php> to see which php.ini file was being loaded)
  - sudo apachectl restart
  - ran phpinfo again to make sure memory limit had increased
  - seems to have resolved the issue\.... think the MaxRequestWorkers can go back to 3 or 4
- 2021-04-29: Apache was running out of memory\....
  - Ran apachebuddy script (see below) and it recommended reducing MaxRequestWorkers to 3\... which I did
- 2021-03-30: Apache was running out of memory\....
  - `sudo perl ~/Scripts/apache2buddy.pl -O`
  - got apache2buddy.pl program that looks at memory on the server and MaxRequestWorkers setting\... makes recommendation\... my MaxRequestWorkers setting was 256 would would equate to 6GB of memory (I have 1gb)\... program recommended to reduce it to 5\... I did that by doing\....
  - Added this prefork configuration:
  - sudo nano /etc/httpd/conf.d/prefork.conf
  - put this setting in the file\... it's the only thing: MaxRequestWorkers 5
  - sudo apachectl restart
  - Reran apache2buddy.pl and it recognized the new setting
- [Good Info on Setting for MaxClient](http://linuxgazette.net/123/vishnu.html)
- [Apache Documentation on Tuning](http://httpd.apache.org/docs/current/misc/perf-tuning.html)
- [Great Explanation of Each Variable](https://www.linode.com/docs/websites/apache-tips-and-tricks/tuning-your-apache-server)
- [Good Article. Shows which modules can be disabled to improve performance](http://haydenjames.io/strip-apache-improve-performance-memory-efficiency/)

## Setup Mod_Rewrite

- in httpd.conf
- Uncomment this module to allow the rewrites:
  - LoadModule rewrite_module libexec/apache2/mod_rewrite.so

## Fixing SegFault Errors

- in AWS: turned off apc caching in /etc/php.d/apc.ini add this line to disable apc: apc.enabled=0

## Apache Benchmarking

- Runs benchmark on the URL in the case below runs 5000 calls with concurrency of 20
- ab -n 5000 -c 20 <http://www.yourserver.com/>
- `ab -n 300 -c 15 `[`https://stocks.paulwinter.co/stock_detail/F`](https://stocks.paulwinter.co/stock_detail/F)
- `ab -n 300 -c 15 `[`https://wiki.paulwinter.co/index.php/Main_Page`](https://wiki.paulwinter.co/index.php/Main_Page)
