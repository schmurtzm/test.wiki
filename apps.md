Here you will find applications and tools included in CrossMix-OS.

<h1 align="center">System Tools</h1>

![banner system tools](https://github.com/user-attachments/assets/a55a1991-9b24-4efe-b7e7-aeb85c93e14f)


System Tools is the core app of CrossMix-OS, enabling you to customize your OS to match your personal preferences.

### Emulators

- **Auto load state**: Resume your game systematically where you left off.
- **Resume at boot**: Quit and power off completely with the POWER button. Resume where you left off on the next boot.
- **Overlays selector**: Configure your default display for all platforms.
- **PSX Analog detector**: Detects PSX games compatible with analog sticks and sets the right controller configuration.

### LEDs Section

- Configure default LED behavior (persistent after reboot).

### Network

- Display current IP.
- FTP and HTTP file server.
- SSH server.
- Telnet server
- Syncthing server

### Themes

- Icon collection selector.
- Background collection selector.
- Sound settings (enable/disable music and clicks).
- Hide the top-left logo.
- Sort Themes alphabetically 

### Tools

- Force CPU to max speed until the next reboot.
- **Cue generator**: Create `.cue` files for PSX `.bin` files.
- Alphabetically sort favorites.
- **M3U**: Playlist creator for PSX games.
- **UDISK format**: Utilize 6GB internal storage (for advanced users only).

### User Interface

- **Best Collection**: Improve look & feel of the best collection, including icons and platform renaming.
- **Start Tab**: Select the default tab at boot (Best, Game, Favorite, etc.).
- Refresh System Tools Menu: to refresh System Tools Menu (will detect new scripts, new wallpaper/icon packs)




<h1 align="center">SSH</h1>


![SSHBanner](https://github.com/OnionUI/Onion/assets/47260768/903ea3ab-00fb-4c01-857a-ca5b5ae24f08)

# Overview
SSH provides a secure command line method to communicate with your TrimUI Smart Pro.

SFTP provides a secure file transfer method

# Features

  > Virtual password auth. 

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

  > Encrypted

# Activating

By default SSH is enabled on CrossMix-OS. 

You can however disable / enable it:

Go in `System Tools` -> `NETWORK` -> `SSH` -> `SSH - enable`


# Logging in
Once you've activated your SSH server in Tweaks you'll now be able to connect using software such as PuTTY, SolarPuTTY, Hyperterm or [Kitty](http://www.9bis.net/kitty/ndex.md) client. You'll also be able to use an SFTP client to transfer files securely (like [WinSCP](https://winscp.net/eng/downloads.php))

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below (`System Tools` -> `NETWORK` -> `Display IP`)



# Authentication help

  > The default username will be `root`

  > The default password will be `tina` 


# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. SSH/SFTP is the most secure of the services Onion offers to communicate with your device but it is not advisable to leave SSH enabled while using public/open WIFI unless you're activley using it. 

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">FTP</h1>

![image](https://github.com/user-attachments/assets/cf7b3697-08a3-49c7-9290-b5f940c70c89)
![banner FTP](https://github.com/user-attachments/assets/c026d6dd-7a3b-4cb0-937a-d362282b7bb7)

# Overview
Much like the HTTP server, FTP provides a method of transferring files between your TrimUI Smart Pro and other devices such as a PC/Phone/Tablet. You'll need an FTP client installed on the second device.

# Features
  > File transfer

  > Debugging and troubleshooting

# Activating

Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

# Logging in
Once you've activated your FTP server in Tweaks you'll now be able to connect using software such as Filezilla, CuteFTP, WinSCP, FireFTP. You'll also be able to use an SFTP client to transfer files securely if SSH is also enabled.

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`


# Authentication help

  > The default username will be `trimui`

  > The default password will be `trimui` 


# Notes
On some FTP clients you may need to alter settings or bin files will become damaged when they're transferred, filezilla for example may need to the below setting changing `(Transfer -> Transfer type -> Binary)`

![FZTT](https://github.com/OnionUI/Onion/assets/47260768/62d13812-883c-466d-954a-5ce00b8306f4)


# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It is not recommended you use FTP on an insecure WIFI network that is open or public as traffic is unencrypted, for this reason we strongly recommend you toggle FTP off when you're on the move!



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">HTTP file server</h1>

![image](https://github.com/user-attachments/assets/a67afb1a-da23-4f8b-a232-575631d3bdfd)
![banner SFTP](https://github.com/user-attachments/assets/db69e9ae-c1c2-4463-b248-40c989e23b92)

# Overview
The built-in HTTP fileserver will allow you to manage your files through a web browser on your phone, a PC or a tablet. Think of it as a website, hosted by your TrimUI Smart Pro.

# Features

<img src="https://github.com/user-attachments/assets/95866233-b6e0-446d-92ea-e4051cb5799e" width="300">

> Download anything, anywhere.

> Upload anything, anywhere.

> Built in text editor.



# Activating
Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

# Logging in
Once you've activated SFTPGo in System Tools you'll now be able to browse to the IP address of your device. The default port is 8080.

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`



Open up your favourite web browser and browse to  http://TSP:8080 !
You can login with the default username of `admin` and password of `admin`

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It may not be advisable to use the fileserver on Public/Open WIFI!


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">SAMBA file server</h1>

![image](https://github.com/user-attachments/assets/4b53ce56-b88e-4f7e-a4dd-10bf060d869f)
![banner SMB](https://github.com/user-attachments/assets/c9bcdd82-c2a0-453c-a652-5879cd11ddb3)

# Overview
The Samba is a file sharing protocol that provides integrated sharing of files and directories between your TrimUI Smart Pro and your PC (Windows/Unix/Linux). It enables easy access, allowing you to share, access, and modify files as if they were stored locally on your PC. 


# Features

> File transfer

> Mounted drive in Windows

> Instant file visibility

> Customisable share folders

# Activating

For easy use we recommend to use SMB without authentification:
Go in `System Tools` -> `NETWORK` -> `SMB` -> `SMB Server - enable`
> It is not recommended you let SMB without password enabled on an insecure WIFI network that is open or public.

If you want a secure access to your network shares:
Go in `System Tools` -> `NETWORK` -> `SMB` -> `SMB Server (secure) - enable`


# Authentication help

When `SMB Server (secure)` is enabled:

  > The default username will be `root`

  > The default password will be `trimui` 


# Usage
Samba will provide you a streamlined method of transferring files across to your Miyoo Mini Plus. The folders you can access will be hosted by the device, and will be accessible through your file browser within Windows/Linux.

Once you've enabled Samba within tweaks, it will instantly activate. 

To browse to your shared folders within windows:

> Hit your start button: 

![image](https://github.com/OnionUI/Onion/assets/47260768/95a869e9-1d00-493a-929e-f46f76f64ab0)

> Now, type in the IP address of your MMP in this format: \\\x.x.x.x, e.g: 

![image](https://github.com/OnionUI/Onion/assets/47260768/9cf02397-09fb-4517-8ede-7b6dc44ee2b4)

> Press Enter. It may take a second but an explorer window will open and you'll be met with some pre-configured locations we thought would get you started! 

![image](https://github.com/OnionUI/Onion/assets/47260768/632782d4-b827-44ca-9806-7102a239200f)

> If you have Network File Sharing enabled on Windows, you'll also be able to pin the location to your `quick access` by finding it in the left pane of your explorer window, and clicking `Pin to Quick access`

![image](https://github.com/OnionUI/Onion/assets/47260768/2d5c7366-40ad-4992-ae9d-86e1c9019fb6)

> The shares will now appear in your quick access pane:

![image](https://github.com/OnionUI/Onion/assets/47260768/5cbcaf2c-f4eb-4921-9fc3-17974f0ddf9e)

> The subfolders can also be mapped as network shares by right clicking on "This PC" or "My Computer" and clicking "Map network drive" - Bare in mind you will have the map to a share directory instead of the root; for example: `\\192.168.1.215\screenshots` - Give it a drive letter and it's ready!


# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It is not recommended you use SMB on an insecure WIFI network that is open or public, for this reason we strongly recommend you toggle SMB off when you're on the move!




![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Telnet</h1>

![TelnetBanner](https://github.com/OnionUI/Onion/assets/47260768/62ee0d6c-1cce-43a4-976a-c8212850bf2f)


# Overview
Telnet provides a simple and unencrypted command line method to communicate with your TrimUI Smart Pro.

# Features

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

# Activating

Go in `System Tools` -> `NETWORK` -> `SMB` -> `TELNET Server - enable`



# Logging in
Once you've activated your telnet server in Tweaks you'll now be able to connect 

On Windows without any client you can run a cmd and type `telnet TSP` however using software such as PuTTY, SolarPuTTY, Hyperterm or [Kitty](http://www.9bis.net/kitty/ndex.md) client will give better results.

If "TSP" doesn't work as target address, you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`


# Authentication help

  > The default username will be `root`

  > The default password will be `tina` 

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It is not recommended you use telnet on an insecure WIFI network that is open or public as traffic is unencrypted and transported in plain text, for this reason we strongly recommend you toggle telnet off when you're on the move!



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


<h1 align="center">Scraper</h1>

![image](https://github.com/user-attachments/assets/74a4ae70-34da-4ca9-8ab3-38b7a745961c)
![banner scraper](https://github.com/user-attachments/assets/2d9a943d-aeac-4125-8acb-bc5e1244b77b)

A missing illustration in your game list? CrossMix Scraper can solve that!

Using WiFi, this app allows you to download game covers without even touching your SD card or a computer.  

## Features

- Automatically download covers from ScreenScraper or TheGameDB
- Media type selection (Boxart, 3D, Screenshot, Title Screen, Marquee, Mix)
- Preferred region selection (will give a priority to the covers from your own region)
- Manage ScreenScraper accounts (less errors and faster when registered/logged in)
- Download all missing covers for the selected platform
- Auto conversion and resize of images for the TrimUI Smart Pro
- Find game match even if your rom is not well named thanks to ScreenScraper CRC search


![](./assets/scraper.png)<br /> *Summary screen at end of the scraping*

## Usage

1. Run Scraper App from Apps section

2. Select a platform by pressing A


### Controls

Press <kbd>B</kbd> to stop the current scraping (it will wait for last scraping end and will display a summary)

Press <kbd>menu</kbd> to for the scraping exit (no summary displayed)

Scraper can be launched from command line too:

`"/mnt/SDCARD/System/usr/trimui/scripts/scraper/scrap_screenscraper.sh" MD`



## Configuration


### Media Preference
Choose the desired kind of media.


| Name        | Preview example                                   | 
| ------------------------- | ----------------------------------- | 
| Box Art                   |![scraper_2dbox-63a70d0266f216e7d9d4138d43e0ee5f](https://github.com/user-attachments/assets/7bb53adc-2448-4f79-958c-9c9a14fc6485)      | 
| Screenshot - Title Screen |![scraper_screentitle-539dace2d56d36dff759df1043576167](https://github.com/user-attachments/assets/ca319477-c849-45e0-9842-ec9bf91005fc)| 
| Screenshot - In Game      |![scraper_screenshot-0a591c243c06262b0eedf382c9f5f6a7](https://github.com/user-attachments/assets/62572d0c-5229-4739-8a51-9eb46485e860) | 
| Box Art - 3D              |![scraper_3dbox-cafef02be1a221d2a17c07186aab478c](https://github.com/user-attachments/assets/0d849a4e-be78-4039-a8e6-9ea1726a9a9c)      | 
| Wheel                     |![Untitled](https://github.com/user-attachments/assets/9b829f49-0215-463f-b531-99ca8814d631)      | 
| Marquee                   |![scraper_marquee-9e1e8685e33df1e9a21ae3b05d61633e](https://github.com/user-attachments/assets/85dd779a-5286-4b51-9886-c5eeb4e6e47b)   | 
| ScreenScraper Mix V1      |![scraper_mix1-1202c08c46a22e305f4b00799af75cb5](https://github.com/user-attachments/assets/cd972e59-adff-40ae-8102-c1df45ddd0c3)      | 
| ScreenScraper Mix V2      |![scraper_mix2-90488752a639964e05646f3d3cb6a3c3](https://github.com/user-attachments/assets/003001fc-f8f5-4cd6-b210-88704e2cf8c8)     | 


### Region selection
Choose your preferred region. If no media is found for your country code, other countries will be searched as fallback.

### Toggle background Scraping

Allows to download covers in background, which means that you can use your TrimUI Smart Pro while it is downloading your covers.

### ScreenScraper: account settings

Having a screenscraper account set allows faster scraping and less errors. You can set it by editing the file sdcard/System/etc/scraper.json then fill the following fields: screenscraper_username & screenscraper_password


For example:
```json
{
  "screenscraper_username": "JohnDoe",
  "screenscraper_password": "mypasswordd",
  "Screenscraper_MediaType": "box-2D",
  "Screenscraper_Region": "us",
  "ScrapeInBackground": "false"
}
```


---------------------------------------------------------------------------------------------------------------------------------------------
TO complete:

### EmuCleaner

- Automatically displays emulators with present ROMs and hides others.
- Run EmuClean after adding a pack of games to update emulator visibility.

### Bootlogo

- Choose and flash your own boot logo with basic verification (file size, format, resolution).
- Add your own logos to `SDCARD/Apps/BootLogo/Images`.  

**Note: this is not compatible with firmwares after 1.0.4 hotfix 6**

### Screen Recorder

- Capture your screen by launching the app. Launch again to stop recording.

### Moonlight

- Stream your PC screen to your TrimUI Smart Pro.

### PortMaster

- Manage and install new ports.

### USB Storage Mount

- Access your SD card without removing it from your TrimUI Smart Pro by connecting it via USB.

### Random Game Picker

- Will choose a random game for you (Press A to launch, X to skip, B to quit)

---------------------------------------------------------------------------------------------------------------------------------------------


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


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
