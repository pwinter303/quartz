---
title: Video DVD Ripping Decrypting Convert to PSP etc
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Convert MKV - Handbrake Method

- 2023-06: Super easy\... just used the default setting and it plays fine in the family room LG dvd player
- Open file in Handbrake - Source
- To Play on the TV in the DEN: Output format: MP4, Video Codec: MPEG-2, Select Picture Settings and set Width to 720, The other settings can be left at the default. Takes about 15 minutes to do a 45 min TV Show that was 1280 width resolution
  - This worked! Did ScreamQueens which were 1080 MKV files and they played on the old DVD player in the den

## Convert MKV

- this one doesn't error during the conversion.. havent tested it on the DVD player\...
  - ffmpeg -i Silicon.Valley.S03E03.mkv -c:v libx264 -c:a libvo_aacenc -b:a 128k SV-EEW-S03E03.mp4
- I think this one works (at least it started playing on the TV\... there are errors thrown.. buffer under something\... when the conversion is running)
  - ffmpeg -i Silicon.Valley.S03E04.mkv -bsf:v h264_mp4toannexb -sn -map 0:0 -map 0:1 -vcodec libx264 SV-PLW-S03E04.mpg

## OSX Convert MKV to MP4 in Terminal

- does all the MKV files in the current folder

<!-- -->

     for f in *.mkv;do ffmpeg -i "$f" -c:v copy -c:a aac -b:a 256k -strict -2 "${f%mkv}mp4";done

- Simple

<!-- -->

    ffmpeg -i LostInTranslation.mkv -codec copy LostInTranslation.mp4

## Ubuntu idvid

- idvid samplevideofile.avi \<\-\-- tells tons of info.. codec, format

## Info

- [Container, Codecs, Standards, Explained](https://www.videomaker.com/article/c03/18165-how-to-choose-the-right-codec-and-container-for-your-video-workflow)
- [Brief explanation of different containers and codecs\... good description of audio formats/codecs](https://docs.blender.org/manual/en/latest/files/media/video_formats.html)

## BURN

- Great software on iMac\.... takes the raw 1GB AVI files from DVGRAB and converts them to MPG that can be written to DVD
- It converts AVI-\>MPG pretty quick\... 2-3 min per 1GB file\... MiniDV are typically 14 files so around 35 min or so
- Once the files are converted to MPG\... just insert blank DVR-R and press \"Burn\" button\... I did them at 2x speed\... which typically takes 10 minutes.
- ffprobe output on 1 of the converted avi files (wip001.mpg)
- Stream #0:1\[0x1e0\]: Video: mpeg2video (Main), yuv420p(tv), 720x480 \[SAR 8:9 DAR 4:3\], max. 9000 kb/s, 29.97 fps, 29.97 tbr, 90k tbn, 59.94 tbc
- Stream #0:2\[0x1c0\]: Audio: mp2, 48000 Hz, stereo, s16p, 224 kb/s

## MINIDV Conversion Process

- Did this in Jan 2021
- On Shuttle XPC (newer model that has Linux/Ubuntu).. installed dvgrab, ffmpeg
- Connect Canon Optura to Shuttle PC using Firewire
- Create folder in the Videos directory for the specific tape (eg: WFV-2010-01-TO-2010-11\... It can be named whatever you like)\... cd into it
- Rewind tape to the beginning using Camcorder (you can also use dvgrab -rewind)
- Capture video `sudo dvgrab -f avi ch`
  - -f avi = means extract in avi format\... ch is the name of the output files\.... it'll automatically name them ch001.avi, ch002.avi, etc
  - you have to use sudo\... not sure why but it doesn't work without it
  - 1/2 the time it doesn't work\... and it stalls on \"waiting for dv\"\.... you want it to say \"capture started\"\.... if it doesn't work\... ctl/c to stop it\... rewind the tape\... try again\... sometimes I turned the camera off/on before retrying\.... it also seems to matter whether the video is showing on the flip/door
- it'll take 1 hour to play the tape and extract the video\... there will be 10-15 video files - each will be 1GB
- Creating the DVD (see Burn section)\... basically\... open \"burn\" app on iMac\... point it to the shared folder on Shuttle/Ubuntu that holds the raw ch001.avi files (all of them)\... and convert and burn them.
- Creating the MKV files\....
- Shuttle does it @ 11 fps\.... MacBook Pro can do it at 50-65 FPS (even when Shuttle is capturing video from camcorder and MBP is pulling the avi files directly from the Shuttle drive)
- Set up Shuttle folder that contains the captured videos to be shareable on the network\... connect to that shared drive from the MBP
- bash script to run the conversion\... this is for MBP\... to run it on the Shuttle just change \"theFolder\" to the Shuttle directory

<!-- -->

    #!/bin/bash
    theFolder='/Volumes/Videos/WFV-2013-03-TO-2013-08'
    cd $theFolder
    ## Create MKV Files for use on LG BlueRay
    for i in *.avi; do ffmpeg -y -i "$i" -c:v libx264 -crf 21 -profile:v main -level:v 4.0 -pix_fmt yuv420p -c:a aac -b:a 128k "final_${i%.*}.mkv"; done

- Concatenate\.... run this on the Shuttle since all the files are local\.... Runs at 4k FPS\.... MBP can do it at 1k FPS because it's pulling back the data and writing back to Shuttle

<!-- -->

    #!/bin/bash
    ###theFolder='/home/pwinter/Videos/WFV-2011-05-TO-2012-01'
    theFolder='/Volumes/Videos/WFV-2011-05-TO-2012-01'
    ### change directories
    cd $theFolder

    ### delete prior version of concatlist.txt
    rm concatlist-mkv.txt

    ### generate a file (concatlist.txt) that contains all the files to concatenate
    for f in final_C*.mkv ; do echo file '$f' >> concatlist-mkv.txt; done

    ### use ffmpeg to concatenate all the files
    ffmpeg -f concat -safe 0 -i concatlist-mkv.txt -c copy  WFV-2011-05-TO-2012-01.mkv

## DVGRAB

- [Great Recap of all DVGRAB options](https://help.ubuntu.com/community/FireWire/dvgrab) Examples
- Great command\.... on Shuttle XPC (newer one)\... Allows grabbing video from camcorder via firewire\.... great because it's command line so you can loop through all the files in a directory.
- dvgrab \--autosplit \--timestamp \--size 0 \--rewind Florida-
  - NOTE!!! - These parameters do NOT line up with the documentation\.... might be a different version\... or windows\...
  - These parameters make sure the input is split automatically into separate files (starting with "Florida-") if a discontinuity in the timecode is detected, the tool includes the timestamps from the timecode in the filenames, it creates files of unlimited size (otherwise it would split output in 1 GB chunks), and it will rewind the tape prior to capturing it

## FFMPEG

- [Good WebPage](https://www.ryananddebi.com/2020/10/31/linux-batch-convert-avi-files-to-mp4-mkv/) Got some of the commands below here\...
- [H264 Info](https://trac.ffmpeg.org/wiki/Encode/H.264) great info on the different settings for H264\... eg: profile\... CRF\... etc

## FFMPEG 2021

- Great command to identify streams in a video file (wip001.avi): `ffprobe wip001.avi 2>&1 | grep -i stream`
- Convert AVI to MKV straight copy of Audio/Video `ffmpeg -fflags +genpts -i wip001.avi -c:v copy -c:a copy wip001.mkv`.
  - Super fast since nothing is changing\... 1GB input is done in 10 seconds\... output is the same size - 1GB
  - RESULTS: - file is 1GB
  - Stream #0:0: Video: dvvideo (dvsd / 0x64737664), yuv411p, 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 29.97 tbc (default)
  - Stream #0:1: Audio: pcm_s16le, 32000 Hz, 2 channels, s16, 1024 kb/s (default)
- Convert AVI to MKV `ffmpeg -fflags +genpts -i wip001.avi wip001b.mkv` - Similar to above but remove the copy parameters\....
  - RESULTS: - Took 5 minutes to convert it\...
  - Stream #0:0: Video: h264 (High 4:2:2), yuv422p(progressive), 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 59.94 tbc (default)
  - Stream #0:1: Audio: vorbis, 32000 Hz, stereo, fltp (default)
  - NOTE\.... I don't think this will play on the LG BlueRay. Ran same command and concatenated all MKV files on Shuttle\... and got \"Audio Format Not Supported\"
  - LG DVD: \"Audio Not Supported\"
- Convert AVI to MKV with Video & Audio Conversion `ffmpeg -i wip002.avi -c:v libx265 -crf 26 -preset fast -c:a aac -b:a 128k wip002c.mkv`
  - ran this on macbook pro pointing at MyBookLive\\SharedVideos\\@Winter\\wip002.avi\.... output: wip002c.mkv
  - Also ran on Shuttle XPC: took quite awhile to run\.... 45 min (?) fps is 3!! typically 10x faster for others - file is: wip001c.mkv
  - RESULTS: - Took 5 minutes to convert it\...
  - Stream #0:0: Video: hevc (Rext), yuv422p(tv), 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 29.97 tbc (default)
  - Stream #0:1: Audio: aac (LC), 32000 Hz, stereo, fltp (default)
  - Not sure about the video format?????
  - LG DVD: \"Video Not Supported\"
- Convert AVI to MKV with Video & Audio Conversion `ffmpeg -i wip002.avi -c:v libx264 -crf 26 -preset fast -c:a aac -b:a 128k wip002d.mkv`
  - ran this on macbook pro pointing at MyBookLive\\SharedVideos\\@Winter\\wip002.avi\.... output: wip002d.mkv
  - Also ran on Shuttle XPC: took quite awhile to run\.... 10 min fps is 25 - file is: wip001d.mkv
  - RESULTS: - Took 4 minutes to convert it\...
  - Stream #0:0: Video: h264 (High 4:2:2), yuv422p(progressive), 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 59.94 tbc (default)
  - Stream #0:1: Audio: aac (LC), 32000 Hz, stereo, fltp (default)
  - LG DVD: You can hear audio\... but video doesn't play\... player just shows spinner (waiting)
- AVI-\>MKV with V/A Conversion `ffmpeg -i wip001.avi -c:v libx264 -profile:v main -level:v 4.0 -pix_fmt yuv420p -c:a aac -b:a 128k wip001e.mkv`
  - profile controls the profile\... baseline is lowest\.... main\... then high\... baseline/main are used for older technologies\... I found that the mkv movies we download have the profile set to main
  - pix_fmt controls the output\... without this ffmpeg throws an error \"main profile doesn't support 4.2.2
  - Results: fps: 16
  - Stream #0:0: Video: h264 (Main), yuv420p(progressive), 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 59.94 tbc (default)
  - Stream #0:1: Audio: aac (LC), 32000 Hz, stereo, fltp (default)
  - LG DVD: IT WORKS!!!!!
- AVI-\>MKV with V/A Conversion `ffmpeg -i wip001.avi -c:v libx264 -crf 17 -profile:v main -level:v 4.0 -pix_fmt yuv420p -c:a aac -b:a 128k wip001f.mkv`
  - Results: fps: 11\.... filesize: 162MB
  - Stream #0:0: Video: h264 (Main), yuv420p(progressive), 720x480 \[SAR 8:9 DAR 4:3\], 29.97 fps, 29.97 tbr, 1k tbn, 59.94 tbc (default)
  - Stream #0:1: Audio: aac (LC), 32000 Hz, stereo, fltp (default)
  - LG DVD: It Worked!!!!
- `ffmpeg -i wip001.avi -c:v libx264 -crf 19 -profile:v main -level:v 4.0 -pix_fmt yuv420p -c:a aac -b:a 128k wip001g.mkv`
  - On Ubuntu: fps: 12\....

## FFMPEG Commands

- ffmpeg -i video.avi - VIDEO INFO
- ffmpeg -i video_origine.avi video_finale.mpg - CONVERT AVI TO MPEG \.... This converted 1GB AVI file to 60MB
- ffmpeg -i video_origine.avi -target ntsc-svcd video_finale.mpg - Compress avi to SVCD mpeg2\.... This converted 1GB AVI file to 80MB
- ffmpeg -i video_origine.avi -target ntsc-vcd video_finale.mpg - Compress avi to VCD mpeg2
- ffmpeg -i video_origine.avi -target video_finale.mp4 - Compress avi to mpg4\...\... This converted 1GB to 130MB
- ffmpeg -i video_origine.avi -target video_finale.mkv - Compress avi to mkv\...\... This converted 1GB to 50mb

## Ubuntu VLC Commands - Convert AVI file to MPEG

- vlc Ent.avi \--sout='#transcode{vcodec=mp1v, acodec=mpga}:std{access=file, mux=mpeg1,url=output.mpg}'
  - Ent.avi is the source\.... output.mpg is the output
  - It will prompt you if the file is no good

## Ubuntu mencoder Commands - Convert AVI file to MPEG

- mencoder original.avi -of mpeg -mpegopts format=mpeg1:tsaf:muxrate=2000 -o final.mpg -oac lavc -lavcopts acodec=mp2:abitrate=224 -ovc lavc -lavcopts vcodec=mpeg1video:vbitrate=1152:keyint=15:mbd=2:aspect=4/3
  - Change \"original.avi\" and \"final.mpg\" to the correct file names

## Splitting AVI files on Linux

- avisplit -s 700 -i my_file.avi
  - 700 is the maximum size of each file\... my_file.avi is the file you want to split

## Burning Slideshow and Video Clips to DVD

- Wondershare DVD Slideshow Builder\... AWESOME!!! Installed on laptop
  - Easy to use
  - Project file can be editted in WordPad
  - Purchased on Jan 26, 2011\... Your order was successful. Order Number: #U1858746301\... pwinter303@yahoo.com\.... stored in yahoo mail\... sender - SWReg \<support@swreg.org\>
    - INFO:
    - Product name: Wondershare DVD Slideshow Builder Deluxe
    - Version: 6.1.0.0
    - Licensed e-mail: pwinter303@yahoo.com
    - Registration code: E78CA218A2588A09CEBD60135AF99E00
    - License type: Single-User Personal License
    - License number: 1
    - Download URL: <http://download.wondershare.com/dsb_deluxe_full18.exe>

<!-- -->

- ArcSoft DVD - have it installed on laptop - But needs activation (?)

<!-- -->

- DVD Photo Slideshow - Used for Big Sky\... Works GREAT\... Don't think it does Video Clips. Made by AnvSoft

<!-- -->

- DVD Flick -

<!-- -->

- VSO PhotoDVD - Open Source, Looks like it'd work great for photots (doubtful for video clips). [AfterDawn Guide](http://www.afterdawn.com/guides/archive/vso_photodvd_guide.cfm)

<!-- -->

- Wondershare - \$59, Looks promising, lots of p2p

## Connecting Canon Optura to XP

- It connects with IEEE Firewire\... The port is tough to find but it's labeled DV and is a circle\... Lower corner on the side
- Turn on camera, turn the switch to PLAY (not network)
- Use the power cable that plugs into the front of the camera
- Attach firewire to computer, Then attach to computer
- Should hear the peripheral attached sound (ka plunk)
- Should get a pop-up asking if Ulead or Movie Maker should be used for Capture
- I've used Windows Movie Maker in the past but had problems with it in April 2010 (sound was jittery).
- Used Ulead with success April 2010. Start main Ulead application. Select Capture.
- NOTE - in May 2011\... Kept getting messages about file being corrupt in ULead. I think it was because we had stopped the tape when we recording and then played it back and that seemed to mess up the spacing on the tape. To get around the message.. Go into ULead studio and select the 1st option and capture. When you get the message. Go into File Manager and locate all the files. Copy them to to Temp folder and THEN go back to ulead and press the OK button (pressing the OK button 1st will delete the files).

## Converting MiniDV to DVD

- Captured 1 hour of video is 12GB\... When you write it to the DVD it compresses it to 4GB
- Ulead VideoStudio is an EXCELLENT solution\.... it imports the data, allows you to add menus etc, generates the DVD files and burns it\... all that in about 3 clicks
- This works great on the older Shuttle - but it takes awhile - 6 to 7 hours to capture video, convert it and burn it

## Burning to DVD on XP

- If you have a video image (the files are in the video_TS folder) then use: CDBurnerXP - Awesome

## Converting AVI File to DVD Video on MAC

- Use: Burn (open the AVI file, select DVD-Video, specify output folder)
- Found that it is pretty fast to capture video on Windows/Shuttle and the convert and burn on Mac using BURN

## DIVx to DVD

- Use this [AfterDawn Avi2DVD](http://www.afterdawn.com/guides/archive/avi_to_dvd_avi2dvd.cfm)
- Another option.. VERY easy but \$40 [AfterDawn](http://www.afterdawn.com/guides/archive/vso_convertxtodvd_guide_page_2.cfm)

## DivX to PSP

- Use PSP Video 9 software to convert DivX to MP4
- Copy to PSP. The files go in the MP_Root\\100MNV01 folder. MPEG-4 AAC movies should be placed in the MP_ROOT100MNV01 folder and must be named with a M4V prefix followed by a random number, like this; M4V00001, M4V00002, M4V00003, etc., with an .MP4 extension

## DivX to Zune

- Convert AVI (DivX) to MP4 using PSP Video 9
- Zune will recognize MP4 format (make sure it's selected in File Types menu) and convert it to WMV as it synchs to the player
- The Zune natively plays only WMV format files up to a resolution of 320x240. If you try and sync a larger resolution WMV file, the Zune interface converts it down to 320x240. Zune also supports MPEG4 video (m4v, .mp4, or .mov) and H.264 video (.m4v, .mp4, or .mov) as sync formats and will convert to them WMV.
- Handbrake (Mac/XP) will convert DIVX movie to MP4 and it is pretty fast

## DivX to iTouch

- Convert AVI (DivX) to MP4 using VideOra [Click](http://www.videora.com/en-us/Converter/iPod-touch/download.php)

## DivX to Blackberry

- I did this on Nov 2012 - and it plays on BB with converting it during the synch - use this
- Format: MP4
- Codec: MPEG-4Video/AAC Audio
- Frame rate: 15fps
- Encoder: FFMpeg - MPEG-4
- Frame rate: 15fps
- Quality: Avg Bitrate 1500 kpbs Unchecked chapter markers
- Output: 320 x 128 (kept aspect ratio for widescreen version) BB screen size is 320x240 so if you keep aspect ratio just set the first \# to 320 and the second will default

## DVD+R vs DVD-R

- The DVD+RW Alliance is supported by Sony, Yamaha, Philips, Dell, and JP,
- The DVD-R and -RW media formats is supported by Mitsubishi, Sony, Hitachi, and Time Warner
- This was a random post so I'm not sure if its legitimate:
  - DvD-R: Write once, better for Video as widely accepted by home DvD players.
  - DvD+R: Write once BUT data can be added later (not RW, but still accessible). Better for data as most Computer DvD players can read it and you can fill half the disk, then add a quarter, and the complete it a year later (as an example).
- Once recorded, a DVD-R can be played on most home DVD players. (Advertised as compatible with 90%+ of home DVD players.
- The newest "plus type" format is DVD+R. It's write-once disc is aimed at becoming more compatible with home DVD players. However, the fact is that so far it is only about as compatible as DVD-R discs are
- Biggest difference between -R and +R nowadays is that +R has much better error correction. Which also makes them better suited for data backup than -R. Errors/bad burns in toc of -R can make it impossible to retrieve data from the whole disc.
- 'Once recorded, a DVD-R can be played on most home DVD players.' (Advertised as compatible with 90%+ of home DVD players.)
  - In my experience this statement is an opinion rather than a fact. Unless the DVD-R is finalized, it will not play on any player other than the original. I learnt this the hard way, having to bin 100 discs when my first recorder needed replacing. Ouch!
- from CDR Info\... \"Extensive tests 1000 different combinations\...
  - The content created on a DVD-R/RW writer using a write once DVD-R disc played back in virtually all (96.1 percent) of the DVD players and DVD-ROM drives used in the research. DVD+R discs played back in 87.6 percent of the devices tested.
  - Since the market for recording to DVD has developed, and different formats have emerged, consumers have been concerned about the compatibility of their DVD recording devices with DVD players and DVD-ROM drives. The findings suggest that for customers who wish to create content on a DVD writer and interchange this with other PC drives and consumer DVD players, DVD-R is the clear format of choice.
