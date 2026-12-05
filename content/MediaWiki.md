---
title: MediaWiki
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Reducing Size/Storage

- in mediawiki folder/directory\.... `php maintenance/deleteOldRevisions.php` this will show all the revisions
- in mediawiki folder/directory\.... `php maintenance/deleteOldRevisions.php --delete` this will DELETE all the revisions

## Upgrading

- 2024-01-16: Upgraded to 1.39 (LTS supported through Nov 2025) using the steps below. (I've updated them to line up with 1.39). NOTE\... After I went through all the steps\... I got internal errors and nothing would load\... so I delete contents of the new folder (mediawiki) and redid the steps BUT skipped\.... the copy of skins and images.. I then got an error because LocalSettings.php was referencing a skin that wasn't there\... once I commented out those lines\... Wiki came up fine\.... then I copied over the images\...
- [Upgrade Steps](https://www.mediawiki.org/wiki/Manual:Upgrading) This has a TON of information\... but the steps below on this page should get the job done.
- Also used the steps below to upgrade to 1.33 years ago

<!-- -->

    sudo mv mediawiki/ mediawiki-old/
    sudo mkdir mediawiki
    sudo chown ec2-user mediawiki
    cd mediawiki
    sudo chown ec2-user mediawiki
    sudo wget https://releases.wikimedia.org/mediawiki/1.39/mediawiki-1.39.0.tar.gz
    sudo tar -xvzf mediawiki-1.39.0.tar.gz 
    sudo rm mediawiki-1.39.0.tar.gz
    cd mediawiki-1.39.0
    sudo mv * ../../mediawiki/
    cd ..
    sudo rm -r mediawiki-1.39.0/
    [ec2-user@ip-10-0-0-93 html]$ cd mediawiki-old/
    [ec2-user@ip-10-0-0-93 mediawiki-old]$ sudo cp -rp LocalSettings.php ../mediawiki/
    cd images
    sudo cp -rp * ../../mediawiki/images
    cd ../skins
    sudo cp -rp * ../../mediawiki/skins
    cd ../../mediawiki/maintenance
    sudo php update.php

## Cant Connect

- new database\... this fixed it\...
  - ALTER USER 'mysqlUsername'@'localhost' IDENTIFIED WITH mysql_native_password BY 'mysqlUsernamePassword';

## Copying to MacBook Pro

- I THINK that it's just a matter of taking the last database backup and restoring it on the MBP
