---
title: AWS-AmazonWebServices
tags: []
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
[[backup-changes-recap]]

## Issues

- 2026-01-29: Issue was fixed with the change below (blocking bots). Memory has been 55% or less for the last 5 days.
- 2026-01-24: Even after the MySQL changes and restarting MySQL and HTTPD, mediawiki/webpages would behave for a bit and then get slow. Found that MaxRequestWorkers was getting hit, so I increased it from 8 to 25. Even then it was still hitting MaxRequestWorkers. Then I figured something was clobbering the site. Google AI ran commands and determined facebook bots were crushing the site. Added AWS network firewall to block that traffic\....
  - Step 1: Find your Subnet's Network ACL
    - Since Network ACLs work at the subnet level, you first need to identify which one your EC2 instance is using.
    - Open the AWS EC2 Console.
    - Click on Instances in the left sidebar and select your \"tiny\" instance.
    - In the bottom details panel, click the Networking tab.
    - Find and click the link for your Subnet ID.
    - On the Subnet page, click the Network ACL tab. Click the link for the Network ACL ID (e.g., acl-0a1b2c3d\...).
  - Step 2: Add the Deny Rule
    - In the Network ACL dashboard, select the Inbound rules tab and click Edit inbound rules.
    - Click Add new rule.
    - Rule number: Enter a low number like 10 or 50 (AWS processes rules in order; this must be lower than your \"Allow\" rules, which are typically numbered 100).
    - Type: Choose All traffic (or Custom ICMPv6-All if you want to be specific, but All traffic is safer for blocking).
    - Protocol: Leave as All.
    - Source: Enter the Meta IPv6 range: 2a03:2880::/32.
    - Action: Select Deny.
    - Click Save changes.
- 2026-01-24: Apache seems under control, and I haven't had to reboot the system for 5+ days. Noticed Mediawiki was slow and found memory usage was still high and swap was still being used. Used Google AI to reduce MySQL memory usage see Full details: [[MySQLTuning - from Google AI search]] 
- 2026-01-19: Similar issue. Apache was running 27 processes and ec2 was running at 90% of available memory, things were grinding to a halt. Used google search AI. Seems like the multiple apache configurations were a problem, and there was also an issue with the apache reading certs that was causing later conf files (which held MaxRequestWorkers) to be skipped. Full details: [[google-ai-fixes-to-apache-and-maxrequestworkers]] 
- 2026-01-18: Same issue. I hit the limit on free Q sessions, so gave Claude.AI a whirl. Very impressive. Setup CloudWatch and alarms, fixed connectivity, reduced Apache Workers Full details: [[Claude.ai-ec2-troubleshooting-guide]] 
- 2026-01-16: Same issue. Used Q on my work laptop (since I reached the max Q requests for the month on MacBook). Ended up reducing the MaxRequestWorkers from 256 to 40. Full details: [[apache-maxworkers-fix-readme]]
- 2026-01-15: Same issue as below. Found \"server reached MaxRequestWorkers setting, consider raising the MaxRequestWorkers setting\" in apache error log `sudo tail -f /var/log/httpd/error_log`
  - `cd /etc/httpd/conf.d`
  - `sudo nano performance.conf` changed StartServers from 2 to 4\... then restarted apache: `sudo systemctl reload httpd`
- 2026-01-10: EC2 was unresponsive again, Q found that MaxRequestWorkers were getting depleted, and fixed it. Recap: [[EC2_Root_Cause_Analysis_2026-01-10]]
- 2026-01-09: EC2 was up but very very slow. After pointing Amazon Q to the 2 readme documents it created on the 5th and 7th, it found that the memory monitoring script is likely to blame. Removed that script and rebooted. Summary of analysis/changes: [[EC2_Issue_Resolution_2026-01-09]] 
- 2026-01-07: Issue has happened multiple times. Worked with Amazon Q. Initially Q was convinced it was a memory issue; but after I explained that it had been stable for months it dug deeper and found code deploy was the problem. Here's the summary: [[EC2_Daily_Failure_Analysis_Report]]
- 2026-01-05: EC2 instance seems to be hung. It appears fine in the AWS Console but it is unreachable by ssh and the websites are unresponsive. Amazon Q stopped/started the instance, and made a number of changes. Summary: [[EC2_Optimization_README]]  summarizes all the changes\... what needs to be monitored and rollback steps. I also updated sudo yum update 30+ packages on 1/6/2026\... keep an eye on if these help resolve the problem

## IPV6

- 2025-08: Using Amazon Q enabled ipv6 on the instance. Changed all the namecheap domain addresses to use ipv6 (saved original in email to pwinter303@yahoo.com). Amazon Q was incredible. Ran into challenge where ssh wasn't working Q, figured it out. Ran into situation where https wasn't working, Q figured it out. crazy..

## IPV4

- To temporarily enable IPV4 (I've found IPV4 is needed to download updates for composer/laravel, as well as, wordpress updates):
- these get run from mac book pro\...
- Step 1 - Allocate (returns the allocation-id):
- aws ec2 allocate-address \--domain vpc
  - \# Returns: \"AllocationId\": \"eipalloc-07ff97de913b2aa16\"
  - NOTE\... eipalloc-07ff97de913b2aa16 will be replaced with the actual address that is allocated\.....
- Step 2 - Associate (use the actual allocation-id)\.... this attaches the address to the EC2 instance and returns the association ID\...
- aws ec2 associate-address \--allocation-id eipalloc-07ff97de913b2aa16 \--instance-id i-0142afacc2fc89772
  - NOTE\.... replace eipalloc-07ff97de913b2aa16 with the address that was actually created in the step above\....
  - NOTE\.... instance-id i-0142afacc2fc89772 should be my instance but verify that by this command: `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"`
  - \## Returns: \"AssociationId\": \"eipassoc-0910c1ec14587b120\"
- Step 3 - Remove (use the actual IDs):
- aws ec2 disassociate-address \--association-id eipassoc-0910c1ec14587b120
- aws ec2 release-address \--allocation-id eipalloc-07ff97de913b2aa16
  - NOTE\... replace above with the association-id and allocation-id returned in steps 1 and 2

## Reserved Instances

- Micro.. Purchased 3 year plan. It expires January 23, 2024

## Storage

- 2026-01-09: Was running low on space (8.6gb out of 10gb used). Had Amazon Q free up 1.6GB of space. Summary: [[EC2_Disk_Cleanup_2026-01-09]]]
- [Instructions for increasing storage on Reserved](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html)
- 2023-12-10: Increased storage on Reserved EC2 instance.. in AWS console\... select instance.. then storage\... click volume.. then Action.. Then Modify Volume
  - above increases the size of the volume but then you have to extend using the commands
  - `sudo lsblk` this will show the partitions\... output looks like
    - NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
    - xvda 202:0 0 10G 0 disk
    - └─xvda1 202:1 0 8G 0 part / </code>
  - `sudo growpart /dev/xvda 1`
  - `df -hT` output:
    - Filesystem Type Size Used Avail Use% Mounted on
    - devtmpfs devtmpfs 478M 0 478M 0% /dev
    - tmpfs tmpfs 486M 0 486M 0% /dev/shm
    - tmpfs tmpfs 486M 512K 485M 1% /run
    - tmpfs tmpfs 486M 0 486M 0% /sys/fs/cgroup
    - /dev/xvda1 xfs 8.0G 7.0G 1.1G 87% /
    - 127.0.0.1:/ nfs4 8.0E 283M 8.0E 1% /efs
    - tmpfs tmpfs 98M 0 98M 0% /run/user/1000
  - `sudo xfs_growfs -d /` this grows the filesystem..
  - run this again to confirm the / has been extended\... grown\....`df -hT` output
    - /dev/xvda1 xfs 10G 7.0G 3.1G 70% /

## Docker

- 2023-12-10:
- Install Docker: `sudo yum install docker`
- `wget `[`https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname`](https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname)` -s)-$(uname -m)`
- `sudo mv docker-compose-$(uname -s)-$(uname -m) /usr/local/bin/docker-compose`
- `sudo chmod +x /usr/local/bin/docker-compose`
- `sudo service docker start`
- `sudo usermod -a -G docker ec2-user`
- `sudo chkconfig docker on`
- `sudo reboot`
- `docker-compose version`

## Immich

## New Server 2022

- NOTE!!!! - When you start an instance\.... Make sure it is in EAST-1A\.... had one started in EAST-1C and had issues with the EFS share\....
- started new spot instance `./runStartAWSNewSpotInstance.sh` the scripts uses this config file: nano config-ec2-spot-t2micro.json
- takes around 5 minutes to be \"up\"
- ssh into the new server using the IP address from AWS console
- Install PHP 8.0 [Used this page](https://www.cyberciti.biz/faq/install-php-7-2-7-3-7-4-0r-8-0-on-amazon-linux-2/)
  - `sudo yum install amazon-linux-extras`
  - `amazon-linux-extras list | grep php` should see the different versions of php available
  - `sudo amazon-linux-extras enable php8.0`
  - `sudo yum clean metadata`
  - `sudo yum install php`
  - get list of php modules on \"old\" server `php -m`
  - Set up Elastic IP\... either create a new one.. or reassign the existing one\.... If you don't do this when the EC2 server gets recycled the IP can change and then you have to REDO every single one of the domains on Name Cheap [AWS Instructions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-associating)
  - create phpinfo.php\... `cd /var/www/html/` then `sudo nano phpinfo.php` enter this:`<?php phpinfo(); ?>`
  - verify via browser: [phpinfo.php on AWS](http://ec2-3-87-110-45.compute-1.amazonaws.com/phpinfo.php)
- install MySQL: [Used this article](https://techviewleo.com/how-to-install-mysql-8-on-amazon-linux-2/)
  - `sudo yum install `[`https://dev.mysql.com/get/mysql80-community-release-el7-5.noarch.rpm`](https://dev.mysql.com/get/mysql80-community-release-el7-5.noarch.rpm)
  - `sudo amazon-linux-extras install epel -y`
  - `sudo yum -y install mysql-community-server`
  - start up mysql `sudo systemctl enable --now mysqld`
  - verify mysql is running: `systemctl status mysqld`
  - grab the temp password: `sudo grep 'temporary password' /var/log/mysqld.log`
  - harden mysql: `sudo mysql_secure_installation -p`
  - backup database on old server and restore it on the new server [Use This](https://dba.stackexchange.com/questions/282215/migrate-mysql-5-7-to-8-0-via-mysqldump) create bash script and enter the commands and run it to do the backup
    - run bash script to back up database\....
    - `mysql -u root -p < /efs/backup_mysql_excluding_system_tables-2022-10-23.sql`
  - Migrate user data\....
    - [Use This](http://techies-world.com/how-to-migrate-users-and-privileges-in-mysql/) great script
    - I created script on old server `./mysql_export_users.sh`
    - on new server\... `mysql -u root -p < /efs/users.sql`
    - 
- install Apache:
  - `sudo yum install -y httpd` got message that it was already installed\...
  - start Apache: `sudo systemctl start httpd`
  - confirm website is working in browser [<http://ec2-3-87-110-45.compute-1.amazonaws.com>](http://ec2-3-87-110-45.compute-1.amazonaws.com)
  - have apache start on a reboot `sudo systemctl enable httpd`
  - compared apache config old server (/etc/httpd/conf/httpd.conf) to new server (/etc/apache2/conf/httpd.conf). They were virtually identical\... just had to add the config to pick up virtual hosts\... added it at the very bottom
    - `#PLW Addition: Done to pick up virtual hosts`
    - `IncludeOptional sites-enabled/*.conf`
  - copied sites-available and sites-enabled folders from old to new server
  - installed certbot `sudo yum install -y certbot python2-certbot-apache`
  - changed name cheap so all the domains point at the new server
  - Shut down Apache\... Then generate certificates for each of the websites\... generates certs and stores them `sudo certbot certonly` select option 2\... self\... which spins up a mini webserver verifies that you own the IP/Domain\... and generates the certs\... very fast
  - NOTE!!! TODO!!! - SSL\... Certs\... compare conf.d folders on old and new server\... I think these are the certificates
- other configuration needed: [instructions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Tutorials.WebServerDB.CreateWebServer.html) HAVE NOT DONE ALL OF THESE!
- Assign SWAP (EC2 doesn't have it) - see swap on this page
- Create the /etc/httpd/conf.d/apache2.conf with setting for max servers/workers\....

## Yum

- [[Linux commands#Yum "link to go to Yum in Linux Page"|link to go to Yum in Linux Page]]

## Setting Up IAM Users for Code Commit

- [Code Commit](https://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-gc.html?icmpid=docs_acc_console_connect_np)

## Spot EC2

- 2021-04-07: Changes made to Spot that are NOT in the Spot Image (once this list gets big enough create another spot image)\... OR.. if the spot instance is lost and has to be restarted from the existing Spot AMI image\... just make sure these are redone
  - bunch of changes to scripts\...
  - plwFunction.py and stockChartWithTrend.py were updated to pass in tickerFile
  - May be smart to look at all the commits in Atom / .Git to identify changes\.... AND/OR\... set up deployment script to pull the latest Scripts from the AWS Code Commit!!! BUT!!!! There is a ton of stuff in scripts folder that shouldn't be on AWS\... may need a better approach\...\...
- Seems backwards\.... but start a spot instance\.... install all the libraries\... mount EFS\.... etc\.... once it is perfect\.... then\... create IMAGE
  - NOTE!!!!! - Create the image from the EC2 instance!!!!! Do NOT create it from the volume because I don't think you get the full picture\...
  - I tried to do it from the volume and when I tried to start the instance it just kept crashing\.....
- Also found that it's best to create spot instance using AWS CLI\... see the \"real instance\". config\.... using that\...the spot instance is created using the image from above\..... BUT it is persistent\... so it can be stopped once the processing is done\.... and restarted without losing any of the data\....
- The atom git repository\... and the \~/Scripts folder on the MacBook Pro has the AWS CLI command and the accompanying config file to start EC2 instance
- NOTE!!! critical that the same subnet as the \"real\" ec2 is used or you cannot mount spot/ec2 to the EFS (NAS drive)
- Go into Console / Billing [Link](https://console.aws.amazon.com/billing/home?region=us-east-1#/) to view the daily charges (or Month to Date) charges of spot instances\... Upper right\... Month to Date Billing
- NOTE!!!! - Don't specify availability zone\... I did this before\... and got error \"Cant stop instance in this availability zone\"
- Start/Stop Instance using Bash script\....
  - start
  - stop
  - cron.d entry: NOTE\... You MUST Specify Availability Zone by doing `aws configure` each place that the script will run\... for example if the script is in the Scripts folder you need the run aws configure there\.... I was running without having .aws and getting no output in the logging file (in Scripts)\... I ended up checking mail on the linux machine and found the message that the script wasnt running because the availability zone wasn't set
- This a shell file with the commands to start instance (contents of the file):

<!-- -->

    #!/bin/bash
    aws ec2 request-spot-instances \
        --instance-count 1 \
        --type "persistent" \
        --spot-price "0.02" \
        --launch-specification file://config-ec2-spot-t2medium4.json

- this is the config to start a new spot instance from scratch\... the imageId and snapId were obtained by doing \"request spot instance\" in console and walking through the steps\... and then downloading the json config\.... the imageId and snapshotId basically create a bare bones Linux 2 instance\... from there you configure everything\... do installs\... THEN\... do \"create image\" from the spot instance from the EC2 console

<!-- -->

            {
                "ImageId": "ami-0742b4e673072066f",
                "InstanceType": "t2.medium",
                "KeyName": "paulwinter-key-pair-useast1",
                "BlockDeviceMappings": [
                    {
                        "DeviceName": "/dev/xvda",
                        "Ebs": {
                            "DeleteOnTermination": false,
                            "SnapshotId": "snap-097c45e6d3c6e1d1b",
                            "VolumeSize": 8,
                            "Encrypted": false,
                            "VolumeType": "gp2"
                        }
                    }
                ],
                "NetworkInterfaces": [
                    {
                        "DeviceIndex": 0,
                        "SubnetId": "subnet-3f0dab66",
                        "Groups": [
                            "sg-e3846284"
                        ],
                        "AssociatePublicIpAddress": true
                    }
                ]
        }

- this is the config to start a new spot instance using the AMI Image\... that was created by doing \"Create Image\" from spot EC2 (once everything was perfect)

<!-- -->

            {
                "ImageId": "ami-03b527cc748a42e9e",
                "InstanceType": "t2.medium",
                "KeyName": "paulwinter-key-pair-useast1",
                "BlockDeviceMappings": [
                    {
                        "DeviceName": "/dev/xvda",
                        "Ebs": {
                            "DeleteOnTermination": false,
                            "VolumeSize": 8,
                            "Encrypted": false,
                            "VolumeType": "gp2"
                        }
                    }
                ],
                "NetworkInterfaces": [
                    {
                        "DeviceIndex": 0,
                        "SubnetId": "subnet-3f0dab66",
                        "Groups": [
                            "sg-e3846284"
                        ],
                        "AssociatePublicIpAddress": true
                    }
                ]
        }

## Start Instance, Run Script, Shut Down

- [A couple options](https://stackoverflow.com/questions/49622575/schedule-to-start-an-ec2-instance-and-run-a-python-script-within-it) \@reboot cron, or Lambda
- [other options](https://www.2daygeek.com/execute-run-linux-scripts-command-at-reboot-startup/)

## Errors

- Other options to look into\.... running Python processes on a separate spot instance OR running it AWS fargate OR run it on server in basement and ftp the results up to AWS
- 2021-07-25\... Traced out of memory errors back to an issue with 1 line of code in Laravel (see Laravel page in this wiki)
- 2021-03-30\... changed MaxRequestWorkers to 5 (was 256\... which equates to 6gb of memory)\... see apache page in this wiki for details
- [Apache High Memory](https://bobcares.com/blog/apache-high-memory-usage/) Look into this!!! I have 1GB on the EC2 instance and another 1GB of swap\.... Apache is typically using 600MB\..... be nice to reduce it\..... [More Apache Memory Suggestions](https://www.hostinginside.com/billing/knowledgebase/4/Optimizing-Apache-for-low-memory-usage.html)
- `sudo nano /proc/sys/vm/overcommit_memory` changed this from 0 to 2\... 0 means never over commit more memory than physical\... 2 means you can over commit up to the ratio provided in overcommit_ratio\.... this allows swap to be used\...
- 2021-03-29 & 30: EC2 instance is hanging when trying to run new python scripts for stock_technical_analysis\... basically python3, mysql, httpd/apache all run of memory and hit Out Of Memory and starts killing random processes.. At this point can't log on to box via SSH\... End up having to stop the instance, wait 5 minutes and then restart it.
- no gcc compiler \"no acceptable C compiler found in \$PATH\" `sudo yum groups install "Development Tools"`

## NAS/EFS Elastic File Storage

- 2021-04: Created EFS volume via console
- `sudo yum install -y amazon-efs-utils` install EFS Utils which allows mounting of EFS on AWS Linux 2\... -y flag enters y at the prompt to continue
- go into ec2 instance.. select instance that you want to mount from\.... select security\... edit inbound rules\... add rule\... select NFS (I didn't do this originally and got \"connection reset by peer\"
- `aws configure` this will prompt for iam info and store it in \~/.aws/config and credentials
- `sudo aws configure` this will prompt for iam info and store it in root/.aws/config and credentials\... need this so sudo mount has access to them
- `sudo mount -t efs -o tls,iam fs-4c9484f9:/ efs` to mount the EFS/NAS to the efs directory [AWS Documentation on Mount](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-helper.html#mounting-IAM-option)
- `sudo chown ec2-user:ec2-user efs` to change ownership to ec2-user
- To automatically mount with IAM authorization to an Amazon EC2 instance that has an instance profile, add the following line to the /etc/fstab file on the EC2 instance.
  - `fs-4c9484f9:/ /efs efs _netdev,noresvport,tls,iam 0 0` ACTUAL ENTRY\.....
  - `sudo mount -fav` -f = Fake (just goes through the motions to make sure it's ok), -a = all, -v = verbose\.... DO THIS TO TEST THE SETUP
  - `file-system-id:/ efs-mount-point efs _netdev,noresvport,tls,iam 0 0`
  - `file-system-id:/ efs-mount-point efs _netdev,tls,iam 0 0`
  - [AWS Documentation](https://docs.aws.amazon.com/efs/latest/ug/mount-fs-auto-mount-onreboot.html) This is more thorough than the above

## Console

- 2020-12-19: Added MFA requirement\.... Run Microsoft Authenticator from iPhone\.... and use generated MFA when logging into console

## Good Links

- [Cheat Sheet](http://khaidoan.wikidot.com/amazon-cloud-getting-started)
- [Best Practices AWS Mysql](http://www.iheavy.com/2011/02/21/deploying-mysql-on-amazon-ec2-best-practices/) This has a lot of good information
- [Excellent Article - Setting up EC2 in 5 Minutes - Includes Wordpress, php, etc](http://coenraets.org/blog/2012/01/setting-up-wordpress-on-amazon-ec2-in-5-minutes/)

## Blocking Requests from Specific IP

- [WAF - Web Application Filter](https://console.aws.amazon.com/waf/) Walks you through the process of blocking (or allowing IP addresses)
- [View Filtered](https://console.aws.amazon.com/waf/home#/webacls/requests/abc65bc1-fc77-4f58-8243-6ffabfb5f905)

## Reserve

- 2021-01-23: Running t2.micro\... and have been running it for 5-10 years\.... Signed up for 3 year reserve instance\... should be about \$155 for 3 years or \$4/month (vs \$10)
- 2021-01: I think I originally signed up for 3 year reserve in 2015 and it ended in 2018 and went to month to month pricing\...
- Big savings.. 75% off of ondemand if you pay up front
- Purchase 3 year micro instance
- Then create an instance as normal\... AWS matches up the two and won't charge for your instance since it's covered by the reserve purchase.

## Setting Up New Server

- Do \"EC2 Setup\"
- Do \"Restore from S3\"
- Setup new server in FileZilla, Putty, SSH, etc

## Setting up OwnCloud

- followed these directions: [Owncloud Install](https://doc.owncloud.org/server/8.2/admin_manual/installation/source_installation.html)
- skipped a lot of the steps requiring installation of other apache modules\... will have to see what problems that causes
- once all the command line changes were made.. fired up owncloud in browser. selected mysql for the database. had to create database on ec2 (manually) and create user and grant permissions.
- had to also create data folder and chown to apache.apache so apache could write to it.

## PHP and Apache Upgrade - 2017-10-17

- Ran: sudo yum update BUT.. got an error about dependency conflict between php56 and php54
- To Fix
  - sudo service httpd stop
  - sudo yum remove php54\*
  - sudo yum clean all
  - sudo yum update -y
  - sudo service httpd start
- At this point\... everything was running BUT it was not connecting to MySQL
- To Fix that:
  - sudo yum install php56-mysqlnd
  - sudo service httpd restart
- At this point sites were all working\... Saw an error in error_log file about mbstring not found
  - fixed by: sudo yum install php56-mbstring tried (sudo yum install php-mbstring first but got an error so had to specify version)

## PHP and Apache Upgrade - Older Upgrade

- sudo yum remove httpd\*
- sudo yum list installed \| grep \"php\"
  - remove each of the packages above: JUST A SAMPLE: sudo yum remove php-cli.x86_64 php-common.x86_64 php-mysql.x86_64 php-pdo.x86_64 php-xml.x86_64
- yum install httpd24 php54
- sudo yum install mod24_ssl
- Tried to install php-mbstring. sudo yum install php-mbstring. got errors:
  - Error: php54-common conflicts with php-common-5.3.29-1.8.amzn1.x86_64
  - fix: sudo yum install php54-mbstring \<\<\-\-- specify the version that you're running.
- sudo yum install php54-mysql
- sudo yum install php54-gd
- sudo yum install php54-devel
- sudo yum install -y php54-pecl-apc \<\<\-- Alternative PHP Cache is a free, open source (PHP license) framework that caches the output of the PHP bytecode compiler in shared memory, thus reducing parsing and disk I/O overhead for later requests; and a shared memory cache for user data. For an application consisting of a large source code base such as Drupal, a 3x increase in page generation speed is possible as a result
  - some of the above items taken from: [Link](http://codingsteps.com/install-apache-2-4-php-5-4-php-apc-on-amazon-ec2-with-amazon-linux/)
- add sites-available sites-enabled link
  - sudo mkdir /etc/httpd/sites-available
  - sudo mkdir /etc/httpd/sites-enabled
  - sudo nano /etc/httpd/conf/httpd.conf
  - at the bottom of httpd.conf add this line (to pull in the Virtual Host files): IncludeOptional sites-enabled/\*.conf
  - sudo nano /etc/httpd/sites-available/example.com.conf \<\-\-- replace example.com.conf with the domains of your sites
    - Virtual block should look something like this:

<code> \<VirtualHost \*:80\>

`   ServerName www.example.com`\
`   ServerAlias example.com`\
`   DocumentRoot /var/www/example.com/public_html`\
`   ErrorLog /var/www/example.com/error.log`\
`   CustomLog /var/www/example.com/requests.log combined`

\</VirtualHost\> </code>

- - symbolic link between sites-enabled and sites-available.. httpd.conf (above) was made to point at enabled.. the sym link gets the actual virtual host files. To disable a site.. just remove the sym link
    - sudo ln -s /etc/httpd/sites-available/example.com.conf /etc/httpd/sites-enabled/example.com.conf
  - restart: sudo service httpd restart
  - test: httpd -t \<\-- checks the syntax
  - Test: httpd -S \<\-- lists the virtual hosts that were found
  - NOTE: FROM APACHE DOCUMENTATION.. preferred way to start apache: sudo apachectl start or sudo apachectl restart
- sudo cp /etc/httpd/conf.d/ssl.conf.rpmsave /etc/httpd/conf.d/ssl.conf \<\<\-- copy backed up ssl.conf to become the active, then restart\... I had to comment out the SSLMutext in my conf file because it was throwing an error
- was getting segmentation faults in the apache log and mediawiki was crashing.. disabled apc (see apache page in this wiki)

## EC2 Setup

- READ THIS!! (I didn't read this when I setup the server initially.. but should have): [MySql Setup on EC2](http://dev.mysql.com/doc/refman/5.6/en/ha-vm-aws-setup.html)
- Amazon Linux AMI (2013.09) is to be as compatible as possible with RHEL 6
- New 2014-12-21 - Must create Virtual Private Cloud (VPC) before you create T2 instance [AWS VPC](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#create-a-vpc)
- Create Elastic IP
- Create Amazon AMI Instance.. Use existing key pair.. Point to VPC created above, Point to Existing Security Group (or ensure SSH, HTTP, HTTPS are allowed). IT IS IMPORTANT TO SET TO THE EXISTING SECURITY GROUP THAT ALLOWS HTTP/HTTPS/SSH ACCESS OR YOU WONT BE ABLE TO PROCESS WEB REQUESTS
- Once Instance is Up and Running.. Point the Elastic IP created above to the new Instance\.... 1and1 has domain todogiant and points to elastic IP: 54.165.64.172. So go into elastic IP in AWS select 54.165.64.172 and associate it with the EC2 instance. (Note if you've created a new instance select REASSOCIATE)
- after install: sudo yum update -y NOTE: the -y enters yes to all the questions
- full instructions for lamp here: [click](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html)
- steps for lamp:
  - sudo yum groupinstall -y \"Web Server\" \"MySQL Database\" \"PHP Support\"
  - sudo service mysqld start (to start the database)
  - sudo yum install -y php-mysql
  - sudo service httpd start
  - sudo chkconfig httpd on
  - chkconfig \--list httpd (to verify that its running)
  - sudo groupadd www
  - sudo usermod -a -G www ec2-user
  - logout, login, type groups and make sure www is listed
  - sudo chown -R root:www /var/www
  - sudo chmod 2775 /var/www
  - find /var/www -type d -exec sudo chmod 2775 {} +
  - find /var/www -type f -exec sudo chmod 0664 {} +
  - echo \"\<?php phpinfo(); ?\>\" \> /var/www/html/phpinfo.php
  - access <http://my.public.dns.amazonaws.com/phpinfo.php>
  - setup mysql to automatically start on reboot: sudo chkconfig mysqld on
- install locate:
  - sudo yum install mlocate
  - sudo updatedb
- Cron/Anacron/Crontab:
  - These are all part of the base AMI image but on 7/1 they all disappeared from my install.. how to get them back: (directions are from: [Here](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/ch-Automating_System_Tasks.html))
  - sudo yum install cronie cronie-anacron
  - sudo yum install cronie-anacron
  - start it.. DO THIS: service crond start
  - start it on reboot DO THIS: sudo chkconfig crond on
- sudo yum install mailx
- sudo yum install php-mbstring
- Install S3 [Steps Below Came from Here](http://cloudacademy.com/blog/data-backup-s3cmd/)
  - The Website used apt-get so it was necessary to replace commands with yum (which is reflected below)
  - sudo yum install python-setuptools
  - wget <http://sourceforge.net/projects/s3tools/files/s3cmd/1.5.2/s3cmd-1.5.2.tar.gz> \<\-\-- get latest!
  - cd s3cmd-1.5.2
  - sudo python setup.py install
  - s3cmd \--configure \<\-\-\-- see Backup section for details on configuration
- [[Wordpress#Installation_Instructions_for_AWS_Amazon Click]] set permissions to allow wordpress install of themes,plugins via admin panel
- NOTE: if you find something is missing: eg: bin/mail use this command: yum provides /bin/mail (this will tell which yum package installed it) mailx in this case
- SWAP: by default the linux AMI doesn't have SWAP enabled. Go through steps to enable it. USE THIS ONE: [I neded up using these instructions instead of the AWS writeup because I wanted it on the instance storage](http://stackoverflow.com/questions/17173972/how-do-you-add-swap-to-an-ec2-instance) AWS Instructions (don't like this): [AWS Link on HowTo](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-swap-volumes.html#step_mkswap) Check to see if swap is enabled: `swapon -s`
- Enable CloudWatch to capture memory and disk stats: [AWS HowTo Link](http://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/mon-scripts.html)

## Restoring from S3 Backup

- do \"EC2 Setup Steps\" (above)
- You must install s3cmd and do config (see section below)
- s3cmd get \--recursive s3://storage-plw/14-12-20/ /tmp/
  - this gets all the backups done on Dec 20th 2014 and puts them in tmp
- untar each of the backups (home, httpd, www, mysql) (tar -zxvf yourfile.tar.gz)
- move home files into \~/ mv home/ec2-user/ \~/ \<\-\-- double check.. may need to do: mv home/ec2-user/ec2-user/ \~/
- move www files to /var/www/ this has to be done with rysnc (rsync -a /tmp/var/www/\* /var/www/)
- set root password on mysql: from command prompt (not mysql): mysqladmin -uroot password THEACTUALPSWD
- login to mysql and create the databases.. create database XYZ
- restore the databases from the backup files
  - mysql -uroot -p Target \<schema.sql (Target is the name of the database you created in the previous step)
- create users:
  - backup
  - php - webuser (see config)
  - wordpress
- apply grants (see below for backup), give more access to webuser (eg insert, delete)
- copy Conf/Conf.d & restart apache
  - sudo cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf-2015-06-19-original
  - sudo cp /tmp/etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf
  - cd /etc/httpd/conf.d
  - sudo cp welcome.conf welcome.conf-2015-06-19
  - sudo cp ssl.conf ssl.conf-2015-06-19
  - sudo cp notrace.conf notrace.conf-2015-06-19
  - sudo cp perl.conf perl.conf-2015-06-19
  - sudo cp wsgi.conf wsgi.conf-2015-06-19
  - sudo cp php.conf php.conf-2015-06-19
  - sudo cp /tmp/etc/httpd/conf.d/\* /etc/httpd/conf.d/
  - Restart: sudo service httpd restart
- generate new certificates (see section on this page)
- setup backups on the new server

## S3 & Cron

- [Setting up a New Cron job on AWS](https://avastechnology.com/Blog/Post/creating-a-new-cron-job-on-aws-linux-ami)
- [Cron Explains Flags](https://www.thegeekdiary.com/rhel-7-rhcsa-notes-schedule-tasks-using-at-and-cron/)
- Easier option (if you don't need to run the script at a specific time\... or specific days: Drop the script that you want to run in this folder: /etc/cron.daily (or cron.weekly etc)
  - create file in /etc/cron.daily call it \"backup\" and in it have this: /bin/bash /home/ec2-user/backup-to-s3.sh
  - sudo chmod 755 backup
  - cp /home/ec2-user/.s3cfg /root/.s3cfg this is needed because the cron job will run under root
- If cron is not running s3cmd correctly\.... put path to config in the command\... see \--config /root/.s3cfg below
  - s3cmd put \--config /root/.s3cfg \--recursive \$Today_TmpBackupDir \$S3URI

## Backups

- If creating s3 buckets for the first time..
  - create bucket on S3 through console
  - Create group in IAM via console and grant it admin access to S3 (only give it S3)
  - create user that will be used to access S3\... assign it to the above group.
    - Note credentials will be created\... you MUST record or download the credentials which will include access key and secret keys which will be used when you configure s3cmd (below)
- configure S3cmd\... I think the command is s3cmd \--configure
  - enter access key and secret key associated with the AWS account (its not the access key for backup-doer)\... the info is in keypass
  - enter encryption password (I generated one in KeyPass)
  - enter path to GPG\... which is /usr/bin/gpg
  - Use https (I said Yes\... but there is a note that says it will not work behind proxy)
  - It will run a test and ask if you want to save settings.. say: yes
  - Configuration is saved to: '/home/ec2-user/.s3cfg'
- S3 Commands: [Click](http://s3tools.org/s3cmd-howto)
- create backup user for the database:
  - CREATE USER 'backup_user'@'localhost' IDENTIFIED BY 'SomeSecurePassword!';
  - GRANT SELECT, LOCK TABLES ON \*.\* TO 'backup_user'@'localhost';
- setup this script:
  - [Use This Script](https://gist.github.com/MikeRogers0/6127154)
- set it up to run..
  - create file in /etc/cron.daily call it \"backup\" and in it have this: /bin/bash /home/ec2-user/backup-to-s3.sh
  - sudo chmod 755 backup
  - cp /home/ec2-user/.s3cfg /root/.s3cfg this is needed because the cron job will run under root
- run it add hoc
  - sudo ./backup-to-s3.sh

## sFTP

- FileZilla - sFTP
- [FileZilla Setup](http://stackoverflow.com/questions/16744863/connect-to-amazon-ec2-file-directory-using-filezilla-and-sftp)
- Put documents in this directory: /var/www/html
- Also see AWS notes in Programming
- Quick Note: Filezilla: Edit Preferences/Settings\>sFTP\>Add Key.. Select .pem key.. it'll convert it to ppk.. Then.. SiteManager.. Add Connection\... Host is PublicDNS (from get from AWS Dashboard EC2 Instance).. Login is Normal\... User is ec2-user

## Accessing Server

- From Windows: Use Putty. Instructions: [Click](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)
  - Summary: Take key pair, use PuttyGen to convert it to a pem key. Use key within putty.
- From Mac: Use SSH. Instructions: [Click](http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-deploy-app-connect-linux.html)
  - Summary: copy pem key to mac. run chmod 400 on pem key (on the mac)
  - ssh -i paulwinter-key-pair-useast1.pem ec2-user@54.209.117.173

## eMail - Mail - Sendmail

- I couldnt find any notes regarding the install of sendmail but that's what is running on the server EC2\... But I also see /bin/mail is being used in the backup script to send email
- On the new T2 instance sendmail is not running\... so I installed mailx (see EC2 Setup for Command)

## Apache

- Upgraded to PHP7.0 and Removed and Installed Apache using these 2 links: [Step by Step](https://fizzbuzzer.com/upgrading-php7-amazon-linux-ec2-instance/) [Bash Script](https://gist.github.com/mavieth/b6b3b622dd9f863ca2c7db2da04ab215)\... After upgrade had to add these 2 lines back into the bottom of the /etc/httpd/conf/httpd.conf file:

<!-- -->

    #PLW Addition: Done to pick up virtual hosts
    IncludeOptional sites-enabled/*.conf

- 2016-03-17: Tuned the Apache Setting because the server was running out of memory and shutting down MySql:
  - Each apache process uses 50MB of memory (type: top then do shift+o then select n). so 15 x 50MB is 750MB out of the 1000MB available
  - MaxClient: Was 256 reduced to 15
  - ServerLimit: Was 256 reduced to 15
  - MaxSpareServers: Was ??? reduced to 15
  - [AWS Note on Tuning Apache](https://aws.amazon.com/premiumsupport/knowledge-center/ec2-apache-memory-tuning/)
  - [[Apache#Tuning "Tuning info in the Apache section of this Wiki"|Tuning info in the Apache section of this Wiki]]
- After upgrading PHP & Apache. Accessing the Wiki (and/or updating a page) was causing apache to crash. I was seeing this error in the logs: child pid 26262 exit signal Segmentation fault (11)
  - Fixed by stopping apache and then starting using this command: sudo service httpd start -with-mpm=prefork
- Restart: sudo service httpd restart
- Access logs: sudo su - then navigate to /var/log/httpd/ when done: exit
- Solving 404 on Wordpress with Permalink. See Wordpress section of this blog

## MySQL

- [[Mysql Commands and Tips]]
- You can access the AWS MySQL database using MySQL Workbench\... 1) need to open port 3306 (TCP) in the security group via AWS Console for the EC2 instance that is running. 2) must grant remote access to the user ID being used (root). 3) you log in using Root and Root PWD. did this in 2021-01-01

## debug php

- Note.. by default I think the error reporting is disabled on the production servers\.... [Instructions for Enabling](http://stackoverflow.com/questions/4731364/internal-error-500-apache-but-nothing-in-the-logs)
- Use putty to log on to the server
- sudo su - this will put you into super user mode
- cd /var/log/httpd
- tail error_log this will show the error

3\. Then change directory like so: cd /var/log/httpd/

4\. Now use this syntax at the command prompt: tail -n 300 error_log-20130602 \| more

## Setting Up SSL/HTTPs - Using Certbot

- [[Apache#Certificates/Let's Encrypt/CertBot "CertBot Lets Encrypt on this Wiki"|CertBot Lets Encrypt on this Wiki]]
- Did this in 2021-01\...
- [Steps to install Certbot on Amazon Linux](https://mycuteblog.com/aws-lets-encrypt/). also shows you how to run it. it looks like this adds a temporary file to the web folder\... then verifies it can \"see\" it.. then generates the certs.
- Lessons learned\...
  - /etc/httpd/conf.d/ssl.conf \<\-- Tried to comment out SSLCertificate\* entries in this file but Apache would start and crash
  - Ended up pointing the entries above at the new letsencrypt files for todogiant
  - Had to add entries to the site-available config files (in /etc/httpd/sites-enabled folder)

<!-- -->

     SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/todogiant.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/todogiant.com/privkey.pem

- - Also the virtual host entry needs to be set to 443
  - Finally\... I added (or kept) the 80 entries and then forced them to redirect to https
- Use this to do a dry run of renewal\... it will check to make sure everything is setup correctly

<!-- -->

    /usr/local/bin/certbot-auto renew --dry-run

- [Good Info Website](https://tituschoi.com/install-https-using-lets-encrypt-certificates-multiple-websites/)

## Setting Up SSL/HTTPs - OLD

- NameCheap SSL Notes - Certificates - SSL : USED THIS IN 2015, '16,'17 and '18
- Shortcut Instructions: Do NOT try the shortcut\... In 2018\... I attempted to open files and copy/paste the certs / bundles / keys and apache wouldn't start because the .crt file didn't match the key file. JUST GO THROUGH THE STEPS LISTED BELOW!
- more complete instructions:
  - type: positivessl
  - Server Type: Apache + MOD SSL (selected this from the drop down)
  - Uploaded CSR (created using the steps at the bottom of this section..says digicert)
  - get Certs.. and upload them to EC2
  - Steps Below to: backup old certs, then move domain cert & DigiCertCA cert: NOTE: the copy renames the file and adds comodo so there's not confusion about who issued it.
    - cd certs (change directory to the certs folder which you just uploaded)
    - sudo cp /etc/pki/tls/certs/todogiant_com-comodo.crt /etc/pki/tls/certs/todogiant_com-comodo.crt-OLD2 \<\-\-- Change the 2 to a new number
    - sudo cp /etc/pki/tls/certs/todogiant_com-comodo.ca-bundle /etc/pki/tls/certs/todogiant_com-comodo.ca-bundle-OLD2 \<\-- Change the 2 to a new number
    - sudo cp todogiant_com.crt /etc/pki/tls/certs/todogiant_com-comodo.crt
    - sudo cp todogiant_com.ca-bundle /etc/pki/tls/certs/todogiant_com-comodo.ca-bundle
  - Backup and Then Copy the server key (generated when the CSR was created)\... NOTE: The name of the key is changed to show its associated with Comodo
    - navigate to where the server key was created\... eg: cd \~\\CSR
    - sudo cp /etc/pki/tls/private/server-comodo.key /etc/pki/tls/private/server-comodo.key-OLD2
    - sudo cp server.key /etc/pki/tls/private/server-comodo.key
  - FINALLY: restart apache: sudo service httpd restart

<!-- -->

- [DigiCert Create CSR](http://www.digicert.com/csr-creation-apache.htm)
- [DigiCert Instructions](http://www.digicert.com/ssl-ev-certificate-installation-apache.htm)
- [Good AWS EC2 Writeup](http://splittingelectrons.wordpress.com/2012/02/24/how-to-configure-an-ssl-certificate-for-apache-on-amazon-ec2/)
- See starting a business page on this wiki for some of the steps..
- putty into EC2.. stay in default directory which is /home/ec2-user
- generate csr and key file on the EC2 server:
  - command (avail on DigiCert): openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr
    - NOTE: The field server above may need to be replaced with the name of the server.. I typically just leave it as the default and do NOT replace server
  - Info Entered:
    - Country Name (2 letter code) \[XX\]:US
    - State or Province Name (full name) \[\]:Massachusetts
    - Locality Name (eg, city) \[Default City\]:Duxbury
    - Organization Name (eg, company) \[Default Company Ltd\]:Todo Giant LLC
    - Organizational Unit Name (eg, section) \[\]:
    - Common Name (eg, your name or your server's hostname) \[\]:todogiant.com
    - Email Address \[\]:paul@todogiant.com
- Upload csr to certificate provider (eg: digicert). buy SSL certificate\... get SSL certificates.
  - go to [digicert](https://www.digicert.com) Go to MyAccount, Orders, Re-Key
- Upload certificates received from DigiCert to EC2 home directory.
- putty into EC2.. stay in default directory which is /home/ec2-user
- Move server.key & server.csr generated during the \"generate csr and key\" step:
  - sudo mv server.key /etc/pki/tls/private/server.key
  - sudo mv server.csr /etc/pki/tls/private/server.csr
- move domain cert & DigiCertCA cert:
  - cd certs (change directory to the certs folder which you just uploaded)
  - sudo mv todogiant_com.crt /etc/pki/tls/certs/
  - sudo mv DigiCertCA.crt /etc/pki/tls/certs/
- copy ssl.conf to home directory cp /etc/httpd/conf.d/ssl.conf /home/ec2-user
- pull ssl.conf back to local pc and make changes
  - \######## Old Value: SSLCertificateFile /etc/pki/tls/certs/localhost.crt
  - SSLCertificateFile /etc/pki/tls/certs/www_todogiant_com.crt
  - \######## Old Value: SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
  - SSLCertificateKeyFile /etc/pki/tls/private/server.key
  - \######## Old Value: #SSLCertificateChainFile /etc/pki/tls/certs/server-chain.crt \<\-\-- this was commented out
  - SSLCertificateChainFile /etc/pki/tls/certs/DigiCertCA.crt
- copy it back to ec2
- backup the existing ssl.conf cp /etc/htppd/conf.d/ssl.conf /etc/htppd/conf.d/ssl.conf-original
- move the new ssl.conf from home directory mv ssl.conf /etc/htppd/conf.d/ssl.conf
- test syntax: apachectl configtest
- stop apache: apachectl stop
- start apache: apachectl start
- test https: for the domain through the browser
- test using digicert utility: <http://www.digicert.com/help/>
- redirect http traffic to https
  - [Directions](https://wiki.apache.org/httpd/RewriteHTTPToHTTPS)
  - copy /etc/httpd/conf/httpd.conf to home directory, download to local computer add these lines at the end of the file (after sample virtualhost)

``\
`<VirtualHost *:80>`\
`    RewriteEngine On`\
`    # This will enable the Rewrite capabilities`\
`    RewriteCond %{HTTPS} !=on`\
`    # This checks to make sure the connection is not already HTTPS`\
`    RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]`\
`    # This rule will redirect users from their original location, to the same location but using HTTPS.`\
`    # i.e.  http://www.example.com/foo/ to https://www.example.com/foo/`\
`    # The leading slash is made optional so that this will work either in httpd.conf`\
`    # or .htaccess context`\
`</VirtualHost>`\
` `
