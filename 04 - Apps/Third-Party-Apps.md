![Apps](https://user-images.githubusercontent.com/98862735/178884500-8188e34c-b140-4c8e-83d1-44ec4c3b5112.png)

Here you will find applications and tools included in CrossMix-OS.




<h1 align="center">FTP</h1>

![FTPBanner](https://github.com/OnionUI/Onion/assets/47260768/7bfac01d-bfaa-4565-b10b-b2b2a0ea7f9c)

# Overview
Much like the HTTP server, FTP provides a method of transferring files between your TrimUI Smart Pro and other devices such as a PC/Phone/Tablet. You'll need an FTP client installed on the second device.

# Features
  > File transfer

  > Debugging and troubleshooting

# Activating

Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

# Logging in
Once you've activated your FTP server in Tweaks you'll now be able to connect using software such as Filezilla, CuteFTP, WinSCP, FireFTP. You'll also be able to use an SFTP client to transfer files securely if SSH is also enabled.

You can simply use TSP as target network address otheriwse you'll need the IP of the device, found below (`System Tools` -> `NETWORK` -> `Display IP`)


# Authentication help

  > The default username will be `trimui`

  > The default password will be `trimui` 


# Notes
On some FTP clients you may need to alter settings or bin files will become damaged when they're transferred, filezilla for example may need to the below setting changing `(Transfer -> Transfer type -> Binary)`

![FZTT](https://github.com/OnionUI/Onion/assets/47260768/62d13812-883c-466d-954a-5ce00b8306f4)


# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It is not recommended you use FTP on an insecure WIFI network that is open or public as traffic is unencrypted, for this reason we strongly recommend you toggle FTP off when you're on the move!



-------------------------------------------------------------------------------------------------

<h1 align="center">HTTP file server</h1>


![HTTPBanner2](https://github.com/OnionUI/Onion/assets/47260768/27adb5f7-2665-4b82-a8e0-9311651d89e1)


# Overview
The built-in HTTP fileserver will allow you to manage your files through a web browser on your phone, a PC or a tablet. Think of it as a website, hosted by your TrimUI Smart Pro.

# Features
![httpicons](https://github.com/OnionUI/Onion/assets/47260768/04c1fcd7-94ee-440d-9fdc-ea281de44ee1)

> Download anything, anywhere.

> Upload anything, anywhere.

> Built in text editor.



# Activating
Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

# Logging in
Once you've activated SFTPGo in System Tools you'll now be able to browse to the IP address of your device. The default port is 8080.

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below (`System Tools` -> `NETWORK` -> `Display IP`)



Open up your favourite web browser and browse to  http://TSP:8080 !
You can login with the default username of `admin` and password of `admin`

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It may not be advisable to use the fileserver on Public/Open WIFI!


-------------------------------------------------------------------------------------------------




## Better Wifi Tools for MMP

<sup>by XK9274</sup>

[Link](https://github.com/XK9274/better-wifi-miyoo)

## Cloud Saves for MMP

<sup>by hotcereal</sup>

[Link](https://github.com/hotcereal/cloud-saves-miyoo-mini-plus)

## Easy Logotweak

<sup>by Schmurtz</sup>

*An app for easily updating the Miyoo Mini boot logo.*

<p align="center">
<a href="https://github.com/schmurtzm/Miyoo-Mini-easy-logotweak"><img title="Easy Logotweak By Schmurtz" width="280px" src="https://user-images.githubusercontent.com/98862735/189468731-c8ee3660-92e2-4cf4-aba6-32ff38a264c0.png" /><br/>Get it here</a>
</p>

Many built in logos to choose from and the ability to add your own.  
This utility will modify your firmware, there is a (very low) risk of bricking your device if you do something wrong so please take the time to read and follow the instructions carefully. 

## File Browser for MMP

<sup>by sa3eedDev</sup>

[Link](https://github.com/sa3eedDev/FileBrowserMMP)

## IconThemer

<sup>by Dawning Anchors</sup>

*A little thingamajig for applying icons provided by themes.*

This is a temporary tool for applying icon packs from themes like CyberOnion and TRON. A more permanent solution will get added to Onion soon.

Download: [IconThemer_v1.3.zip](https://github.com/OnionUI/Onion/files/10782818/IconThemer_v1.3.zip) (place the contents of the zip file at the root of your SD card)

## Screen Capture Toolkit for MMP

<sup>by XK9274</sup>

[Link](https://github.com/XK9274/screencap-toolkit-miyoo)

## Speed Test for MMP

<sup>by josegonzalez</sup>

[Link](https://github.com/josegonzalez/miyoo-speedtest)

## Spotify Client for MMP

<sup>by XK9274</sup>

[Link](https://github.com/XK9274/ncspotcli-compile-miyoo)

## syncthing for MMP

<sup>by XK9274</sup>

[Link](https://github.com/XK9274/syncthing-app-miyoo)

## Time Quick Fix for MMP

<sup>by hotcereal</sup>

[Link](https://github.com/hotcereal/time-quick-fix)

## Video Player (ffplay)

<sup>by BoboTraX</sup>

*A fully featured video player for Onion.*

<p align="center">
  <img src="https://user-images.githubusercontent.com/17168896/193084909-ec97ca37-3b0f-4433-a240-2ccc62421671.gif" alt="animated" />
</p>

Improving on the [Steward-fu release](https://steward-fu.github.io/website/handheld/miyoo-mini/parasyte_build_ffplay.htm), the dependency on Parasyte is now removed with necessary libraries included.  
Many formats are supported, after a few tests a little everything below 1080p is supported. The easiest way is to test!

### Installation

- Download the [latest version of ffplay](https://github.com/bobotrax/ffplay_Miyoo/releases) from the release page.
- Extract the contents of the archive to the root of the SD card.
- Place your videos in the `Videos` folder (Media/Videos), you can create Subfolders can be used inside your Videos folders but ONLY one level deep (i.e. Media/Videos/DragonBall).

### Usage

A new `Videos` item is now available in `Games` your videos will be accessible there.<br/>
You can delete a video with the <kbd>SELECT</kbd> key and click on `Delete`.<br/>
If you don't see your videos think to refresh the list with the key <kbd>SELECT</kbd> on the `Videos` item as for the `ROMS`.

<table align="center">
<thead>
<tr>
<th>Button</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td><kbd>UP</kbd></td>
<td>+60 seconds</td>
</tr>
<tr>
<td><kbd>DOWN</kbd></td>
<td>-60 seconds</td>
</tr>
<tr>
<td><kbd>LEFT</kbd></td>
<td>-10 seconds</td>
</tr>
<tr>
<td><kbd>RIGHT</kbd></td>
<td>+10 seconds</td>
</tr>
<tr>
<td><kbd>A</kbd></td>
<td>Pause</td>
</tr>
<tr>
<td><kbd>B</kbd></td>
<td>Next frame <sub>(frame by frame)</sub></td>
</tr>
<tr>
<td><kbd>X</kbd></td>
<td>+10 minutes</td>
</tr>
<tr>
<td><kbd>Y</kbd></td>
<td>-10 minutes</td>
</tr>
<tr>
<td><kbd>L1</kbd></td>
<td>Cycle audio channel</td>
</tr>
<tr>
<td><kbd>L2</kbd></td>
<td>Cycle video channel</td>
</tr>
<tr>
<td><kbd>R1</kbd></td>
<td>Cycle audio, video and subtitle channel</td>
</tr>
<tr>
<td><kbd>R2</kbd></td>
<td>Cycle subtitle channel</td>
</tr>
<tr>
<td><kbd>START</kbd></td>
<td>Full screen / 16:9</td>
</tr>
<tr>
<td><kbd>SELECT</kbd></td>
<td>Display effect</td>
</tr>
<tr>
<td><kbd>MENU</kbd></td>
<td>Save and leave</td>
</tr>
</tbody>
</table>

### How to force 16:9 startup

Rename the file `Emu/ffplay/bin/ffplay` to `Emu/ffplay/bin/ffplay_4_3`<br/>
Then<br/>
Rename the file `Emu/ffplay/bin/ffplay_16_9` to `Emu/ffplay/bin/ffplay`<br/>

## VNC Server for MMP

<sup>by XK9274</sup>

[Link](https://github.com/XK9274/vncserver-miyoo)

## WIFI Password Saver for MMP

<sup>by funkykovalski</sup>

[Link](https://github.com/funkykovalski/WIFI)
