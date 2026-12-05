---
title: Mysql Commands and Tips
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Upgrading

- 2022-10-18: AWS was running 5.5.62 which is really old\... current version is 8.0\... MacBook Pro is running 8.0\...
- [Article\...not that helpful apt-get](https://www.justinmerrill.com/2016/07/06/step-step-upgrading-mysql-5-5-5-6-linux-ubuntu-14/)
- STEPS\... Used these on 2022-10-18 to upgrade from 5.6 to 5.7
- `sudo yum remove mysql56-server mysql56-libs mysql56-devel mysql56-bench mysql56`
- `sudo yum install mysql57 mysql57-devel mysql57-server mysql57-libs`
- `sudo service mysqld start`
- `/usr/libexec/mysql57/mysqladmin -u root password '-----------enter real password ---------'`
- `mysql -u root -p --force < data-for-upgrade.sql`
- `sudo mysql_upgrade -u root -p --force`

## Restart MySQL on AWS Linux 2

- `sudo systemctl restart mysqld`

## Macbook

- Restarting: `brew services restart mysql`
- Installing: `brew install mysql`

## Free Space - BinLog

- DO THIS!!!!
  - `flush logs;`
  - Then do: `PURGE BINARY LOGS BEFORE now();`
- 2025-01-11: added to /etc/my.cnf
- 2024-02-17: Even after changing the settings below\.... I still found the logs taking up 2GB of space after a month or so\... tried this (entered within mysql)

`SET PERSIST binlog_expire_logs_seconds = (60*60*24*3);` basically only keep 3 days

- 2023-07-02: binlog continues to be a problem.. added plw.cnf in my.cnf.d directory.. I read that you can put your custom configurations in that directory and they'll take affect. Restarted mysql\... The cnf file limits the binlog to 1 day and 100MB\...
- 2023-01: Found binlogs were taking up 2.4GB of space\.....
- get into mysql on ec2..
- `SHOW BINARY LOGS;`
- `PURGE BINARY LOGS TO 'binlog.000142';`
- `PURGE BINARY LOGS BEFORE '2022-12-03';`
- from command line\..... (no need to get into mysql) `sudo ls -alrht /var/lib/mysql|grep binlog` this will show size of the binlog files
- Change the default time for binlogs from 30 days to 3 days\... must be done from within mysql\..... The below value is in seconds, i.e. 3 days in seconds = (60 seconds x 60 minutes x 24 hours x 3 days) = 259200
  - `SET GLOBAL binlog_expire_logs_seconds = 259200;`
  - `SET PERSIST binlog_expire_logs_seconds = 259200;`
  - `SET GLOBAL max_binlog_size = 250000;`

## Show Table Sizes

- this will show the top 5 tables based on storage size

SELECT table_schema as \`Database\`,table_name AS \`Table\`,round(((data_length + index_length) / 1024 / 1024), 2) \`Size in MB\` FROM information_schema.TABLES ORDER BY (data_length + index_length) DESC LIMIT 5;

## Optimize to Free Up Space (After Deletes were done)

## Mac

- to allow mysql to be recognized at the command line\... if you only want to do it temporarily the 1st one works\.... to do it permanent.. must do the 2nd two steps\....

<!-- -->

    export PATH=$PATH:/usr/local/mysql/bin
    sudo nano /etc/paths
    /usr/local/mysql/bi

- Cant load file\... from mysql (in terminal) enter this command\... it will probably show the value as null\... which means you cant load data

<!-- -->

    SHOW VARIABLES LIKE "%secure_file_priv%";
    show variables like '%max_binlog_size%';

- do this to fix it\... first command in terminal to edit the file\... then locate the secure-file-priv field.. or paste the 2 lines if it doesnt exist\... NOTE! It must be a folder that mysql user has access to\... so /Downloads won't work\... /Tmp works

<!-- -->

    sudo nano /etc/my.cnf
    [mysqld]
    secure-file-priv='/Tmp'

## Configuration and Errors

- \"Call to undefined function mysqli_connect()\" - MySQL extension wasnt installed. Fire up phpinfo.php in browser. Locate the php.ini to see which one is being loaded. Edit it and uncomment this line: extension=php_mysqli.dll then restart apache: on LinuxMint: sudo service apache2 restart
- Once in MySQL\... to see configuration items

<!-- -->

    SHOW VARIABLES;
    show variables like '%max_binlog_size%';

- /etc/my.cnf
- To see where the configuration file is\... and the order that they are used:
  - mysql \--help \| grep \"Default options\" -A 1

## Import/Export - Easy Way

- See [[#Backup.2FRestore Database "Back and restore section on this page"|Back and restore section on this page]]
- Use MySql Workbench (must be version 7 or later)\...
- Select table\...right click\... options for Import or Export
- Used this for ToDoGiant data in 2021-01-08\.... Exported Account_Period table to MacBook Pro\... formatted the 1 row to be added that shows I have an PAID account type until 2030\... and then Imported the single row back to the AWS database. EASY. NOTE! You must open port 3306 in the Security Group for the EC2 instance\... I closed it after I was done. NOTE! You must also grant access to root (user) based on IP address at the time I did it, the address was: 'root'@'c-75-67-88-212.hsd1.ma.comcast.net' NOTE the whole IP address is needed\... not just the typical xx-xx-xxx (see section in this wiki for granting remote access)

## loading/importing data from files

- Use THIS:

<!-- -->

    load data  infile '/Tmp/NYSE.txt' into table stocks 
    fields terminated by '\t' lines terminated by '\n' 
    IGNORE 1 LINES
    (ticker,name)
    SET created_at = now(), updated_at = now();

- This didn't work in 2020\... I think \"local\" only works if mysql is started with \--local (?) parameter which isn't recommended\..... load data local infile 'c:/tmp/hd2014.csv' into table institutions fields terminated by ',' enclosed by '\"' lines terminated by '\\n' IGNORE 1 LINES;
- load data infile 'c:/tmp/junk.txt' into table plwTable Fields TERMINATED BY '\|' LINES TERMINATED BY '\\r\\n';
  - this will load a windows file that is pipe delimited and created on windows (carriage returns \\r\\n) into plwTable
- load data infile 'c:/tmp/junk-PLW.txt' into table gggggg Fields TERMINATED BY '\|' LINES TERMINATED BY x'0A';
  - x'0a' is hex
- ALTER TABLE plwTable ADD PRIMARY KEY(col1, col2, col3);
- CREATE INDEX nameOfIndex ON plwTable (col1)
- load data infile 'c:/tmp/junk.txt' into table plwTable Fields TERMINATED BY '\|' LINES TERMINATED BY '\\r\\n' (@dummy,colName2,colName3);
- Restoring from a backup\...\... replace username and password with actual\... this imports db.20160726.sql into database wrdp1 (database must exist)
- mysql -u mkyong -p wrdp1 \< db.20160726.sql

## Errors I've Run Into

- MySQL was getting shutdown periodically on AWS. After searching /var/log/messages found that box was out of memory and the OS was shutting down MySQL. Reduced MySQL memory requirements (see below). Reduced Apache memory requirements (see apache section in AWS). and added SWAP (see EC2 setup in AWS)
  - Memory change: Added this to /etc/my.cnf: innodb_buffer_pool_size = 20M
- Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'
  - typically because mysql is not running\... to start: service mysqld start on MAC: sudo /usr/local/mysql/support-files/mysql.server start (can substitute stop and restart for start)
- ERROR: The server requested authentication method unknown to the client'
  - do this\... ALTER USER 'stock_account'@'localhost' IDENTIFIED WITH mysql_native_password BY 'theActualPassword';

## Database Patching - Using SchemaSync

- use schemasync (on linux).. see Computer Setup T430 for how to install.
- get schema of the target (if it doesn't exist on the local machine)
  - mysqldump -u root -p \--no-data db508430361 \> schema.sql
- create target on the local MySQL instance
  - first log into mysql and: create database Target (Target is an example you can name it whatever you like)
  - mysql -uroot -p Target \<schema.sql (Target is the name of the database you created in the previous step) schema.sql is the schema
- schemasync mysql://root:ReplaceWithActualPassword@localhost:3306/SourceDB mysql://root:ReplaceWithActualPassword@localhost:3306/TargetDB
  - NOTE: Replace SourceDB and TargetDB with the actual names.
  - The above command will generate a patch and a rollback patch
- Run the generated patch on the target database: mysql -uroot -p Target \<patchGeneratedFromSchemaSync.sql

## Database Patching - Using MySQL Workbench

- Get to a point where you have an ER model.. Either by creating it from scratch, reverse engineering from an existing database, etc
- Then (from within the model) select Database, Synchronize with any source.. You can synch to an existing database or to a .sql file
- This will generate the sql to update the database. Save this and then apply it to a database, or another database using the command in the section above.

## Cant Have Two Default Timestamps

- Believe this only happens on the linux versions of MySQL
  - workaround\... have one field just be nullable.. then create a trigger that sets the field to current timestamp on an insert

## Amarok Database

- userid / pwd = same as computer

## Setting Up Remote Access

- edit my.cnf
- 
- GRANT ALL ON type_db_here.\* TO type_remote_userid_here@'type_remote_IP_here' IDENTIFIED BY 'Type_Remote_User_ID_PASSWORD_Here';

## Adding a new user

- 2022-10: if you use special characters in the password (eg: #) for a Laravel account\... you have to put the password in double quotes in the .env file
- 2022-10: Note you can't include LOAD in GRANT
- 2020-01: CHANGED\... now must create the user before granting\....
  - CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'user_password';
  - GRANT SELECT, LOAD, INSERT, CREATE, DROP, ALTER, DELETE,UPDATE, REFERENCES ON stockquotetracker.\* TO stock_account@'localhost';
  - GRANT SELECT, LOAD, INSERT, CREATE, DROP, ALTER, DELETE,UPDATE, REFERENCES ON stock_technical_analysis.\* TO stock_account@'localhost';
    - Need all of the above to run migrations within Laravel
  - SHOW GRANTS FOR 'stock_account'@'localhost';
- you can replace localhost with the actual IP that you want to have access. You can also replace localhost with % to grant it to all remote connections
- lots of access
  - grant select, insert, update, create, drop, reload, shutdown, alter, super, lock tables, replication client on \*.\* to 'backup-user'@'localhost' identified by 'pass123';
- the basics on a specific database:
  - grant select, insert, update, delete on db508430361.\* to 'dbo508430361'@'localhost' identified by 'pass123'
  - NOTE: if the database has a hyphen in it you have to quote the database name with backtick
  - grant select, insert, update, delete on \`db508430361-test\`.\* to 'dbo508430361'@'localhost' identified by 'pass123'
- MEDIAWIKI: The database user only needs to have SELECT, INSERT, UPDATE and DELETE permissions for the database.

## Recreate Database from Raw Files

- [Post One](http://www.thewebfreak.com/2014/11/best-domain-registrars-2015.html)
- [Post Two](http://stackoverflow.com/questions/879176/how-to-recover-mysql-db-from-myd-myi-frm-files)

## Backup/Restore Database

- Backup data only\.... use this option: \--no-create-info
- if you get access denied for user using 'lock'\.... use this option: \--single-transaction
- `mysqldump -uUserID -pPassWord --no-create-info DataBaseToBackUp > FileToHoldBackup.sql`
- `mysqldump -uUserID -pPassWord DataBaseToBackUp > FileToHoldBackup.sql`
- The UserId and Password are entered immediately after the -u and -p (do NOT put spaces between them)
- Restore: Do this using the root account
- `mysql -u [user] -p[pass] mydb < FileToHoldBackup.sql`
- DO THIS\.... download backup from aws\... unzip it (double click)\... go into MySql Workbench\... From home\... go into database using root\... select data import from the left hand nav\... locate downloaded file backup from AWS\... select schema\... click import\... Takes about 30 seconds to do this\....
- `` sed -n -e '/DROP TABLE.*`stocks`/,/UNLOCK TABLES/p' ~/Downloads/tmp/s3backups/PERM21-12-01/mysql-stock_technical_analysis.sql > stock-table-backup.sql `` this extracts the \"stocks\" table statements and data\.....

## Commands

- to run the sql that is in a file\... at mysql\> source createTable.sql

<!-- -->

- AWS
  - Use Putty to access the server
  - To Start Mysql on AWS: sudo service mysqld start
- login: mysql -uroot -pXXXXXXXXXXX where XXXXX is replaced with the actual password

<!-- -->

- Stop \-\--\> /etc/init.d/mysql stop
- Start \-\--\> /etc/init.d/mysql start
- Restart \-\--\> /etc/init.d/mysql restart
- Logon as root \-\--\> mysql -u root -p (you'll be prompted for password)

<!-- -->

- If you have never set a root password for MySQL, the server does not require a password at all for connecting as root. To setup root password for first time, use mysqladmin command at shell prompt as follows:
  - \$ mysqladmin -u root password NEWPASSWORD

<!-- -->

- However if you want to change (or update) a root password, then you need to use following command:
  - \$ mysqladmin -u root -p oldpassword newpass

<!-- -->

- Login from remote server\... From remote system type command:
  - \$ mysql -u webadmin --h 65.55.55.2 --p
    - Where,
      - -u webadmin: webadmin is MySQL username
      - -h IP or hostname: 65.55.55.2 is MySQL server IP address or hostname (FQDN)
      - -p : Prompt for password

<!-- -->

- Correcting the \"Client does not support authentication protocol\" error message (reset password using function)
  - mysql\> SET PASSWORD FOR
  - -\> 'some_user'@'some_host' = OLD_PASSWORD('newpwd');

<!-- -->

- To corrupt correct tables\.....
  - mysqlcheck \--all-databases \--auto-repair -uUSERID -pPASSWORD
