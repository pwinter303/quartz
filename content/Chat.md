---
title: Chat
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Options

- Lets Chat: [Link](http://sdelements.github.io/lets-chat/) Requires: Node, Python 2.7, MongoDB
- RocketChat: [Link](http://rocket.chat/) - Requires: Git, Meteor (got cert error trying to install)

## LetsChat

- Url for RPM VM: <http://usfkl21as286v:5000/#!/> (try shift reload if it doesnt work)
- Lets Chat Installation Instructions: [LetsChat](http://sdelements.github.io/lets-chat/)
- install node.. these instructions came from: [Link](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-a-centos-7-server)
  - cd \~
  - get binaries: wget <http://nodejs.org/dist/v0.12.5/node-v0.12.5-linux-x64.tar.gz>
  - install local: sudo tar \--strip-components 1 -xzvf node-v\* -C /usr/local
  - check install: node \--version
- install mongoDB\.... these instructions came from: [Link](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/)
  - add repository
    - sudo nano /etc/yum.repos.d/mongodb-org-3.0.repo
    - paste into this:

``\
`[mongodb-org-3.0]`\
`name=MongoDB Repository`\
`baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/`\
`gpgcheck=0`\
`enabled=1`\
` `

- install mongoDB (continued)
  - sudo yum install -y mongodb-org
  - verify this exists in /etc/selinux/config: SELINUX=disabled (it was on the rpm vm)
  - start mongoDB: sudo service mongod start
  - if start fails look at log: tail /var/log/mongodb
  - to fix error (not enough space for journal):
  - backup mongodb config: cp mongod.conf mongod.conf-2015-07-02
  - sudo nano mongod.conf
  - add this: smallfiles=true
  - restart: sudo service mongod start
  - for handy mongo commands: [[MongoDB]]
- Python Upgrade to 2.7 from [Here](http://developerblog.redhat.com/2013/02/14/setting-up-django-and-python-2-7-on-red-hat-enterprise-6-the-easy-way/)
  - sudo sh -c 'wget -qO- <http://people.redhat.com/bkabrda/scl_python27.repo> \>\> /etc/yum.repos.d/scl.repo'
  - sudo yum install python27
  - scl -l (should get:python27)
  - scl enable python27 bash
  - python -V (should get: Python 2.7.5 - or similar)
- LetsChat Install:
  - git clone <https://github.com/sdelements/lets-chat.git>
  - cd lets-chat
  - npm install
- what I did
  - git clone <https://github.com/sdelements/lets-chat.git>
  - sudo /usr/local/bin/npm install -g bower
  - sudo mv /home/pwinter/lets-chat/ /usr/local/bin/
  - cd /usr/local/bin/lets-chat
  - sudo /usr/local/bin/npm install
  - ERROR that was displayed:
    - which: no icu-config in
    - gyp: Call to 'which icu-config \> /dev/null \|\| echo n' returned exit status 0. while trying to load
  - above failed\... so did: sudo /usr/local/bin/npm install node-gyp -g
  - sudo yum install libicu.i686 (found that icu was missing did this\... didnt fix it)
  - sudo yum list libicu.\* (identified package below)
  - sudo yum install libicu.x86_64 (found that icu was missing did this\... didnt fix it)

<!-- -->

- BUILDING NODE FROM SCRATCH\.... from: [Link](https://www.digitalocean.com/community/tutorials/how-to-install-and-run-a-node-js-app-on-centos-6-4-64bit)
  - sudo yum -y groupinstall \"Development Tools\"
  - wget <http://nodejs.org/dist/v0.12.5/node-v0.12.5.tar.gz>
  - tar zxf node-v0.12.5.tar.gz
  - cd node-v0.12.5
  - ./configure
  - make
  - make install
- installing ICU was what finally fixed it\... instructions here: [Link](http://www.linuxfromscratch.org/blfs/view/svn/general/icu.html)
- LDAP for lets chat: [lets-chat-ldap](https://github.com/sdelements/lets-chat-ldap)

<!-- -->

- sudo /usr/local/bin/npm install node-gyp -g
- Upstart\... commands info taken from: [BlogEntry](http://antoinealb.net/system/administration/2015/03/03/installing-lets-chat-on-ubuntu-precise.html)
  - command to start: sudo initctl start lets-chat
  - THE CONFIG FILE SHOULD START LETS-CHAT ON REBOOT (SEE BELOW)\... HOW TO START LET-CHAT WITHOUT SUDO!?!?!?!?!
  - before running above\... do this\... sudo nano /etc/init/lets-chat.conf

<!-- -->

    description "Let's chat application server"
    author "Paul Winter"

    # Taken from nginx job definition
    start on (filesystem and net-device-up IFACE=lo)
    stop on runlevel [!2345]

    ####setuid node
    ####setgid node

    chdir /usr/local/bin/lets-chat

    exec npm start

## RocketChat

- install git
  - sudo yum install git
- install meteor
  - curl <https://install.meteor.com/> \| sh
    - Above failed with Cert error

## Kaiwa

- [Kaiwa](https://github.com/digicoop/kaiwa)
- requires separate\...

## OpenFire

- This is a backend XMPP server\.... so it requires a client to use it\... Possible web based clients:
  - Candy
- website: [OpenFire](http://www.tecmint.com/create-your-own-instant-messagingchat-server-using-openfire-in-linux/)
- wget <http://download.igniterealtime.org/openfire/openfire-3.8.2-1.i386.rpm>
- sudo rpm -ivh openfire-3.8.2-1.i386.rpm
- sudo service openfire stop
- sudo service openfire start
- if we run into a problem and need to uninstall:
  - sudo rpm -e openfire
  - and sudo rm -rf opt/openfire
- admin setup is quirky\... requires restart of openfire, reboot of database (?), and also read user is \"admin\" even though you specify eMail address and the pwd you supplied during setup\... default pwd is \"admin\"
