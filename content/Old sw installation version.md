---
title: Old sw installation version
tags: []
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
## Old Directions for Setting Up Shuttle PC

- reasons x64 isn't worth it - no print drivers for our canon printer, and very limited for others. Video driver won't support high resolution - max is 1024x768. Its no faster than 32 but, and may be slower. All the normal software is written for 32 bit so it doesn't even take advantage of 64. Also Wireless won't work with the 64 bit but will work fine with 32 bit
- Decide whether or not to use RAID. I eventually gave up because windows corporate edition couldn't load the RAID drivers when booting). I also had concerns about using tools like gparted. Plus there wasn't a lot of critical information on this PC
  - RAID
    - First create floppy disk with RAID drivers. The raid drivers are in the 6.86 nVidia Chipset download. 6.86\\IDE\\WinXP\\sataraid. Copy the contents of the sataraid folder to the ROOT of the floppy disk (it's important that you just don't copy the folder itself..you only want the content)
    - Go into BIOS and setup RAID - It's under Integrated Peripherals, the first entry. Enable raid, and enabled the 4 entries underneath
    - Restart computer and enter F10 to enter RAID setup
    - Setup RAID as RAID1 (Mirrored)
  - NO RAID
    - Make sure BIOS has RAID disabled (see instructions above for changing)
    - Press F10 during boot, Delete RAID, Finish, Escape
- Insert Corporate Windows XP CD\... Here is the Key \--\> D87H4-WKGGQ-9Y66T-XVFRT-PQDK6
- It usually gets to the DHCP and takes 4-5 minutes (this is because the LAN drivers aren't installed and it can't find the network
- After the DHCP wait time, it's normal to see to PXE errors that basically say the boot file could not be found. After that (1-2 min) the CD should start
- The Windows XP install will start.. You have to push F6 immediately and hold it until the next message appears on the bottom of the screen (I think the next msg references f2)
- Install XP
  - Partition the drive as part of the installation\... 32GB for OS, Use the regular format (not quick)
- Reboot
- Install SP2 for XP and reboot
- Download and Install AMD Processor drivers - [Click](http://www.amd.com/us-en/Processors/TechnicalResources/0,,30_182_871_9706,00.html) If the link doesn't work, Goto AMD.com, Support, Drivers and Utilities, AMD Athlon 64 X2 (dual core)
  - AMD_Dual-Core_Optimizer_113 - Setup.exe
  - AMD_Power_Monitor_120 - setup.exe
  - AMD_Processor_Driver_1320053 - setup.exe
  - CPUInfoVersion2.1.1 - setup.exe
- Install nVidia Chipsets 6.86 (this fixes the LAN/Network)
- Install Video Drivers
  - Download from nVidia. GeForce, 7 Series for Windows XP. I used ForceWare Release 169
  - Install
- Install the Audio driver from the E:\\sn25_winxp64\\64\\Audio\\VIA_1720PT\\setup.exe. After this is done and the PC is rebooted the SPDIF on the back of the PC should glow red. When I did the initial install I did the Envoy audio drivers first and then tried to uninstall them and to the above setup. The above setup is what actually worked, but I'm not sure whether or not Envoy should have been installed. In the future try this install without Envoy.. and if it doesnt work, try it the other way
- PerlTidy [Click](http://perltidy.sourceforge.net/tutorial.html)
