---
title: Raspberry Pi
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## Info

- to get\.... from command line (either SSH or by attaching monitor to raspberry pi): ifconfig wlan0
- Mac Address: B8:27:EB:57:26:14
- My Model\.... CanaKit Raspberry Pi 3 with 2.5A Micro USB Power Supply (UL Listed)

## SSH

- Putty is set up to access it (on the Linux pc)..

## Setup HomeAssistant

- did this in 2020-06\..... [HomeAssistant](https://www.home-assistant.io/getting-started/) This downloads everything (OS, App, etc). Did the step of specifying wifi via usb stick
  - Above is real easy.. takes 20 minutes\... 19 minutes was waiting for HA to download and install

## Setup Old Version

- download [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
- use etcher to write it to micro SD card
- add ssh file (empty) to the boot partition [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/)
- setup wifi. In terminal go to /media then search for partition (it'll be a long string). get into that then navigate to
  - add the following (after changing ssid and psk) to this file using sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

<!-- -->

    network={
        ssid="testing"
        psk="testingPassword"
    }

- Install MicroSD card in Pi and boot
- pi/rasberry is the default user/pwd
- change password
- hostname -I will give you the IP and you use that to ssh into it
- install pip3: sudo apt-get install python3-pip
- Home Assistant on this wiki: (installation/setup/running, etc): [[Home_Assistant]]
- run systemctl to see all the active services that were loaded
- Setting up AutoLogin (to bypass login prompt during boot): [Instructions](http://www.opentechguides.com/how-to/article/raspberry-pi/134/raspbian-jessie-autologin.html)

## Notes

- python 2 and python 3 are installed. see versions by doing: python -V (for 2) and python3 -V (for 3)
