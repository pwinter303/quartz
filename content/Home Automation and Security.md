---
title: Home Automation and Security
tags: []
category: Home/Cars/Boats
subcategory: Home Maintenance & Systems
publish: true
---
## Hub

- Samsung SmartThings
- HomeAssistant - Open Source! Runs on Raspberry Pi. Supports 700+ components. [Link](https://home-assistant.io)
  - Hass.Io - Do this one. Raspberry PI 3.

[[Home Assistant]] HA on this wiki

## My Cameras

- Model: R2
- [Setup R2](https://www.foscam.com/faqs/view.html?id=100). Hard Reset (hold reset button for 20 seconds). Then let it reboot (5 min). Then in Foscam phone app\... press \"+\" to add camera. Scan QR code on the bottom. You can select WIFI (unplug ethernet from Camera). You'll be prompted for Wifi PWD on the Foscam iPhone App, This will transmit to the camera and log camera onto Wifi.
- to find IP devices on the network with port 88 there: nmap -A -T4 192.168.1.0/24 -p 88
  - This will generate a report with all devices on the network and for each item tell if 88 is open/closed. One of them will have an IPCam tied to 88
  - if you dont have nmap (for a mac): brew install nmap
- once you have IP in browser: 192.168.1.12:88 (replace IP with the real IP found via nmap)\... Use the Camera UserName/Password to Login
- You have to click download plug in
- CGI - if getting access denied: [SOlution](http://community.foscam.com/forum.php?mod=viewthread&tid=705)
- Access Denied: Seems like all the CGI have to have '1' (one) appended to the config param

## Camera Research

- Home Assistant List of Cameras: [Link](https://home-assistant.io/components/#camera)
- Amcrest
  - Amcrest IP2M-841 ProHD 1080P - \$79; 4 Stars; Varied Reviews; 9,300 Reviews; Pan and Tilt; microSD; ONVIF; FTP; Two Way Talk; Power Cord; Fairly Large; Can take 64gb card;
  - Camera - IP67 - Outdoor Version. Good Reviews. PowerOverEthernet (POE)
  - [HA Amcrest](https://home-assistant.io/components/amcrest/) Not sure how you enable/disable motion detection (?)
- Arlo
  - VMS3230 - 2 for \$215; Indoor/Outdoor; 12,100+ Reviews; 4.5 Stars; Works with Alexa; Night Vision; WireFree; Motion Activated; eMail or App Alerts; Tilt/Pan??? I dont think so; Two Way Talk??? I dont think so
  - NO LOCAL STORAGE!
  - NOTE!!!! \"This component is not yet able to live stream from your Arlo camera, but it will be able to playback the last video capture.\" (from HA component link)
- Blink
  - \$99 or 5 for \$300; or 3 for \$220; or 3 Indoor/Outdoor for \$320; 810 Reviews, 4 Stars; Motion Detection; Sends alert to smart phone, records video, sends to the cloud; 2 year battery; Tied into Alexa; Live View Mode;
  - [HA Component Link](https://home-assistant.io/components/blink/) Seems to have a lot of connectivity. Arm/Disarm. Arm/Disarm the whole system or specific cameras, Snap Picture
- Foscam
  - A lot of different models. Seems similar to Amcrest; 3.5 to 4.0 stars. Does allow tilt/pan. Has night vision.
  - [HA Component](https://home-assistant.io/cookbook/foscam_away_mode_PTZ/) Has ability to enable/disable camera. CGI Commands, CURL
- Yi
  - Security Concerns raised by a lot of people. PRIVACY NOTICE: we can share pictures/videos the camera has taken
  - HA doesnt list; but it sounds like with a hack they can be used. \$35 2,700 Reviews. 4.0. Probably skip this one.
- VStarcams
  - A lot of recommendations as outdoor cameras

## Motion Sensor

- [Aeotec](https://aeotec.com/z-wave-sensor)
- [Fibaro](https://www.fibaro.com/en/products/motion-sensor/)

## Switches

- SonOff - splice it into existing wire (eg: Lamp) and turns anything into a WiFi device. \$5

## Instructions, Resources

- How to create DIY alarm system with Home Assistant (HA) PI 3 [Full Instructions](https://partofthething.com/thoughts/raspberry-pi-home-assistant-diy-burglar-alarm/)
- Zone Minder - Open Source Software that manages security cameras. Has zmNinja app that gets good reviews. Zone Minder can run on Raspberry PI [Zone Minder](https://zoneminder.com/features/)
- OpenHab - Alternative to Home Assistant. Written in Java

## ESP Easy

- Not 100% sure what this is\.... BUT, it looks like it's a \$6 Wifi card that can be hooked up to a reed switch 25 cents and be used as a window or door monitor.
- [DIY ESP Easy](https://diyprojects.io/esp-easy-firmware-esp8266-create-connected-objects-smarthome-without-programming/#.WbrJ4nUrLeQ)
- [Reddit](https://www.reddit.com/r/homeassistant/comments/6zx6zh/esp8266based_door_sensor/)
- [Door Status](http://randomnerdtutorials.com/door-status-monitor-using-the-esp8266/)

## Rasperry Pi

- Get Version 3
- MicroSD: Get 32GB. Models: Samsung EVO+ or Samsung Pro+ or Sandisk Extreme
  - Many will sell with NOOBS (new out of the box system) preloaded
- Case: MakeFire Raspberry PI B+ Case with Mini Cooling Fan
