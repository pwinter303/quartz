---
title: Home Assistant
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Links

- [Home Assistant](https://www.home-assistant.io/) main page..

## Accessing Pi

- Putty is set up to SSH into server (Putty is on the Linux pc)..

## Configuration

- It'll automatically detect Roku
- Manually add: Unifi Controller. (since unifi runs through MacBook Pro\... tried: <https://192.168.0.24:8443/> ) but it didn't work

## Accessing Via Web

- [<http://homeassistant.local:8123>](http://homeassistant.local:8123)
- NOTE: I think it must be HTTPS
- if debugging\... make sure you can access it locally\... before attempting remote access
- NOTE: local access will give you certificate error\... this is normal
- This is because the certificate is issued based on url of: <https://plw.duckdns.org:8123> since local uses IP it doesnt match the URL and you'll get a cert error

<!-- -->

    https://192.168.1.28:8123

    https://plw.duckdns.org:8123

## Install in Virtual Environment

- See this for home assistant install: [Instructions](https://home-assistant.io/docs/installation/raspberry-pi/)

## Upgrade Certificate

- cd /home/homeassistant/certbot/
- ./certbot-auto certonly \--standalone \--preferred-challenges http-01 \--email pwinter303@yahoo.com -d plw.duckdns.org
- NOTE: it will go through several steps: eg: Installing Python packages.. whole process takes at least 5 minutes\... maybe closer to 10

## Other Steps for Installs

- [AutoStart HomeAssistant](https://home-assistant.io/docs/autostart/systemd/)
- [Remote Access](https://home-assistant.io/docs/ecosystem/certificates/lets_encrypt/)

## HTTP Log

- http activity gets logged to the console. You can add logging config in configuration.yaml to increase the logging of a component
- This will suppress all but critical messages for everything EXCEPT http which will throw out all the debug messages.

<!-- -->

    logger:
      default: critical
      logs:
        homeassistant.components.http: debug

## Starting it

- NOTE! - This MUST be done each time the server is rebooted!
- SSH into box
- change to homeassistant user:
       sudo su -s /bin/bash homeassistant  
- activate the virtual environment:
        source /srv/homeassistant/bin/activate  
- run it:
       hass 
- ALTERNATIVELY: this should work as a single command:
       sudo -u homeassistant -H /srv/homeassistant/bin/hass  

## Stopping / Starting

- best way is in the UI.. select configuration.. then go to the bottom and hit restart
- occasionally if a config is bad the UI wont start\... then do this:
- sudo systemctl stop home-assistant@homeassistant.service
- sudo systemctl start home-assistant@homeassistant.service
