---
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
### Fresh Install:
- install via homebrew: 
```
brew install --cask obsidian
```
- Once installed
	- Run obisidian. and create a new vault at:  paulwinter\Documents\PaulsNotesVault
	- Install plugins (see below)
	- Setup Remotely Save Settings (S3) - Note, you can generate a QR Code, and URI from existing setup (go into settings and scroll to the bottom of the page)

### Plugins: 
- Homepage: Sets home page on app startup
- Remotely Save: Saves to S3 (bi-directional)
- Automatic Table of Contents: Creates TOC, supports min/max headers to include
- Tasks: To Do List, Categories, 
- Dataview: Allows querying of data
- Editing Toolbar: Adds automatic text toolbar
- Clean AI Paste: Removes extra lines in paste, cleans up formatting. just installed 2026-07

### Rebuilding Index Page: 
- Instead of manually having to update the index.md page - I used Gemini/Kiro to create a script to build the page based on the categories and subcategories
- run the script via this command in terminal (must have node installed - use MacBookPro 2021): node /Users/paulwinter/Documents/PaulsNotesVault/scripts/build-index.js


### Backups
- [[backup-changes-recap]] - describes the setup of backups on S3/AWS for Obsidian (and the EC2 data)
### Categories/SubCategories
- [[obsidian auto categorization guide]] - Gemini recap of python script that it created and Ollama to categorize pages
### Cloudflare Quartz Option to Host MD Pages
- [[obsidian-quartz-cloudflare]]
### Serving MD Pages on EC2 using SilverBullet
- [[SilverBulletSetup]] - Not necessarily Obsidian - but this is the app running on EC2 that can server up Obsidian pages as web pages; it actually allows updates as well, but the syncing back to S3 doesn't always work
- 