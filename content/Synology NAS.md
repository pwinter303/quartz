---
category: Computer
subcategory: Hardware, Setup & Networking
publish: true
---
### Find Synology on Network
- http://find.synology.com/

### My Model and Setup
- Model: Synology 2-Bay DiskStation DS223j (Diskless) - Purchased October 2026
- Seagate - 6TB disks (two) purchased November 2026 - $400 - I sent Seagate an old disk and they gave me 15% off the disk purchase which saved $70
	- Specific Model/Device:  IronWolf NAS Hard Drive-ST6000VN006,  Capacity: 6TB Model ST6000VN006


### Backup NAS to WD Elements
- ssh into NAS:     ssh pwinter@synologynas.local
	- pwd is the one that is setup for pwinter
- cd /volume1/documents/Scripts
- run backup:     ./backupNASToWD.sh

### Installing Nano
- NAS UI/DSM - Package Center, Settings, Add - Name: SynoCommunity,     Location: https://packages.synocommunity.com
- Package Center and select **Community**
- Search for **SynoCli File Tools** 
- Install

### Transmission
- Recommended method: SynoCommunity package (this was from GROK)
- This is the cleanest and most reliable option for the DS223j.
	1. Open **Package Center** → **Settings** → **Package Sources**.
	2. Add this source:
	    - Name: SynoCommunity
	    - Location: https://packages.synocommunity.com/
	3. Go back to Package Center → **Community** tab.
	4. Search for **Transmission** and install it.
	5. During setup it will ask for a download folder. Choose (or create) a shared folder.
	6. Access the web UI at http://your-nas-ip:9091.
- The current SynoCommunity package (Transmission 4.x) supports the aarch64 architecture used by the DS223j (Realtek RTD1619B).

### Accessing Synology NAS from FireTV
- Did this on the FAMILY ROOM TV - it works great.... Wonder if this would also work on Roku
1. Configure your Synology NAS
	On your Synology:
	1. Open DSM.
	2. Go to Control Panel → File Services → SMB.
	3. Enable SMB.
	4. Make sure your Movies shared folder is accessible to your NAS user account (read-only is fine).

2. Install VLC on your Fire TV television
	1. Go to Find/Search on your Fire TV.
	2. Search for VLC.
	3. Install VLC for Fire TV.
	4. Open VLC.

3. Connect to your NAS
	1. Select Local Network in VLC.
	2. Look for your Synology NAS.
	3. Select it.
	4. Enter your NAS username and password.
	5. Navigate to your Movies folder.
