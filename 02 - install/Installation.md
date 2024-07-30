![Onions5](https://user-images.githubusercontent.com/98862735/179318051-39abe99e-79eb-43da-9778-aa9b4f6d1b28.png)

<p>&nbsp;</p>

---
# Installation & Update






Prepare your SD card to receive CrossMix-OS:

## **Formatting an SD card (Windows)**

1. Use [fat32format](https://github.com/anzz1/DotUI-X/files/11605079/fat32format.zip)
2. Set options
    - Drive  
        *The drive letter of your SD card*
    - Allocation unit size 
        | Card capacity | Allocation unit size |
        |---|---|
        | < 128 GB | 512 |
        | < 256 GB | 1024 |
        | < 512 GB | 2048 |
        | < 1 TB | 4096 |
        | < 2 TB | 8192 |
        | < 4 TB | 16384 |
        | < 8 TB | 32768 |
        | <= 16 TB | 65536 |
    - Volume label  
        `MiyooMini`
    - Quick Format:  
        :heavy_check_mark: *Yes* 
3. Press Start and wait for the process to finish.  
It can take a couple of minutes depending on the size and speed of the card and the reader.






## **Formatting an SD card (Mac OS)**

1. Plug in the SD card in the reader, then plug in the reader to your Mac.
2. Choose "Application" > "Utilities" > "Disk Utilities"
3. From the sidebar, click on the USB drive you want to format to FAT32.
4. Choose "Erase" from the toolbar
5. In the "Format" drop-down menu, select the option "MS-DOS (FAT)". 
6. In the "Scheme" drop-down menu (if it exists), select the option "Master Boot Record".
7. Click "Erase" and wait for the process to finish.  
   It can take a couple of minutes depending on the size and speed of the card and the reader.

![image](https://github.com/OnionUI/Onion/assets/13628128/38c1eb17-3cfb-40ce-86a9-9f4a59b8f054)
![image](https://github.com/OnionUI/Onion/assets/13628128/8a82f6b8-ebaa-4cd7-89ca-76e71542a8ca)















# Installation & Update

## **To make a fresh install:**
- Format your SD card in FAT32. (⚠ use a genuine, name-brand SD card and not the stock one sold with your console)*
- Download the [latest release of CrossMix-OS](https://github.com/cizia64/CrossMix-OS/releases/latest) (in the "assets", at the bottom of the release page, look for "CrossMix-OS_v1.x.x.zip")
- Extract the archive to the root of your formatted SD card.
- Copy your BIOS files into the `BIOS` folder (on stock SD card copy it from `RetroArch/.retroarch/system` to `BIOS` folder)
- Copy your own ROMs into the `Roms` folder (or copy the `Roms` folder from stock SD card, rom path changes : PPSSPP -> PSP , OPERA -> PANASONIC , PICO8 -> PICO)
- Insert your SD card into your TrimUI Smart Pro and boot the console.


## **To update from a previous CrossMix Version**
- Run chkdsk/fsck on your SD card first (as there are many bad SD cards, it's always a good idea to check for errors) (use a genuine, name-brand SD card and not the stock one sold with your console)
- Copy the archive "CrossMix-OS_v1.x.x.zip" (not decompressed) on SD card root
- ⚠ Update the file `_FirmwareCheck.sh` located in `System/starts` with the new version from the archive "CrossMix-OS_v1.x.x.zip" or [from here](https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/System/starts/_FirmwareCheck.sh)⚠.
- At reboot the update will be automatically installed

### Notes about the automatic update:

The decompression time is around 4 minutes with a good SD card (it can be longer depending the SD quality).

The following folders are not modified during the update: 
- SDCARD/Data
- SDCARD/BIOS
- SDCARD/Best
- SDCARD/Imgs
- SDCARD/Roms

The automatic update process will move your previous files in "SDCARD/_Updates" folder. You'll also find the migration log in this directory.

The saves/savestates from Retroarch, PPSSPP, Drastic are automatically copied from the backup to the new installation.

After an update, it is recommended to keep this "_Updates" folder for some time. Once you have spent some time on CrossMix and verified that all your saves are functional, you can delete this "_update" directory to free up storage space on your SD card.

## **To migrate from an another OS version (Stock/Tomato)**

You can't just override the files to have a good result. Do not use the stock SD card (otherwise you'll have corruption of filesystem very often and loosing files). 
This procedure is to migrate to CrossMix on a guenuine SD card which is already used for another OS. The process is similar with a separate/dedicated SD card except that you copy the stock files from the other SD card instead of "\_Mybackup" folder.


* make a scandisk on your SD card (important because many SD card filesystem are already partially corrupted before installing)
* create a folder called "\_Mybackup" for example and put all your existing files/folders in it. You now have only one folders on your SD card.
* extract the CrossMix archive on your SD card root.
* copy your BIOS files into the BIOS folder (on stock SD card copy it from `/_Mybackup/RetroArch/.retroarch/system to BIOS folder` to `/BIOS`)
* move Roms folders **but don't import roms folders which are not coming from CrossMix** ! Some name are different: PPSSPP -> PSP , OPERA -> PANASONIC , PICO8 -> PICO (so for example copy the content of `_Mybackup/Roms/PPSSPP/*` in `Roms/PSP`)
* Insert your SD card into your TrimUI Smart Pro and boot the console.
* Refresh roms

**About saves and save states:**

* The save states made with the in game menu are contained in Roms folder, most of them should work directly except if the core is different: in this case the content folder will not have the same name.
* if you really need some save and save states from Retroarch the paths have changed for a more clean organization. It's probably easier to make a save with the in game menu before migrate to CrossMix, otherwise the migration is manual: the base folder is the same (`RetroArch\.retroarch\saves` and `RetroArch\.retroarch\states`) but on CrossMix it is `RetroArch\.retroarch\saves\**RomFolderName**\**Corename**` .

For example : `RetroArch\.retroarch\saves\001 Donkey Kong Land.srm` wil go into : `RetroArch\.retroarch\saves\GB\Gambatte`

## Remarks

**Remark:** CrossMix-OS doesn't require any firmware update before installation: it will guide you to update it if required, just let yourself be guided on the first boot.

**Remark:** CrossMix-OS use the firmware 1.0.4 hotfix 6 by default (no need to update it before your CrossMix installation), hotfix 9 is also supported but boot logo change is disabled.

---



--------------------------------------------------------------------------------




## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/189428439-d70d00ac-3b1b-416f-a8fb-b47c8c6cead2.png" width="54"></sup>Check your firmware

<table align="center"><tr><td>
<img src="https://user-images.githubusercontent.com/44569252/189426364-9984efe1-08f1-4c85-94aa-d48546ca0c45.png" width="40">
</td><td>

We can't take responsibility if your device is bricked in the process of  
upgrading the firmware. Take a look at the [*firmware upgrade guide*](https://user-images.githubusercontent.com/16885275/170205258-8add4be7-1a1e-4ae5-a8f2-cb13c6703e06.png)  
Beware that the guide contains an outdated link to lemiyoo.cn, we provide alternative download links below.

</td></tr></table>

### Start here
  - Check your current firmware version in `Settings` › `Device Info` › `Version`.
___
### **Miyoo Mini**
  - If you have the firmware **`20220419****`**
    - You are good to go and can skip to [Installation](https://github.com/OnionUI/Onion/wiki/Installation#download-the-installation-files)!
  - If it is anything older than **`20220419****`**
    - You need to upgrade to it. [Download it here](https://drive.google.com/drive/folders/1VtfcBCoIcpMIBY2FIyAtjV-Dg02JUvhG)
  - If you have the firmware **`20221216****`** or **`20221224****`**
    - A community firmware patch is available [here](https://www.reddit.com/r/MiyooMini/comments/104qbak/community_firmware_patch_for_new_devices/), which fixes some issues present in 1216 and 1224 firmware.
___
### **Miyoo Mini Plus**
- If your device is on versions **`20230505****`** or **`202306******`**
    - You are good to go and can skip to [Installation](https://github.com/OnionUI/Onion/wiki/Installation#download-the-installation-files)!
- If the firmware is older than that
    - [Download version 0609](https://app.sugarsync.com/iris/wf/D4978471_09235444_029620) and install it.
___


  > ***Info:** The firmware is the backend part of the OS, which lives inside your device. Onion on the other hand is a frontend that will stay fresh on your SD card.*



<p>&nbsp;</p>

## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/179302769-4169e57a-860f-4c0e-8792-007e7557ba48.png" width="54"></sup>Download the installation files

Choose the correct files to download:
___

### **Miyoo Mini**
- You have the choice between [stable version 4.1.4](https://github.com/OnionUI/Onion/releases/tag/v4.1.4)
and [our release candidate for 4.2.0](https://github.com/OnionUI/Onion/releases/tag/latest)
___

### **Miyoo Mini Plus**
- Download the [4.2.0 release candidate](https://github.com/OnionUI/Onion/releases/tag/latest)
___

<p>&nbsp;</p>

## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/179306127-e8a2c99c-a078-46b0-9561-47abf5c16208.png" width="54"></sup>Installing (on an empty SD card)

### Step 1: Preparing the SD card (only necessary for first use)
- Stick to using SD cards from reputable brands (e.g. SanDisk or Samsung).
  > *The SD card included with the Miyoo Mini is known to be slow, and will likely ruin your experience and/or data.*
- Format your SD card as `FAT32`
  > **Note:** This is not the same format as `exFAT`. FAT32 is known as `MS-DOS (FAT)` on Mac.  
  > [Formatting an SD card](fat32format) (Windows)  
  > [Formatting an SD card](macos-disk-utility) (Mac)  

### Step 2: Copy the installation files and boot up your device to begin the installation
- Extract the contents of the [`Onion-v4.x.x.zip`](https://github.com/OnionUI/Onion/releases/latest) file and copy _all_ 6 folders to the root of your SD card.
  > The 6 folders are: `.tmp_update`, `BIOS`, `miyoo`, `Media`, `RetroArch`, and `Themes`. Since V4.2, there's a 7th folder: `miyoo354`, which is included to assist the installation on MMP.
  > Make sure that you've enabled viewing hidden folders on your operating system to correctly copy _all_ of the folders to your SD card (hit <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> on Mac).
- Safely finalize the SD card before pulling it out of the reader to avoid corruption.
  > Windows: Go to "My Computer", right-click on your SD card and choose "Eject"
- The installation will begin when you insert your SD Card and boot up your Miyoo Mini.
- When the installation is done, press the <kbd>A</kbd> button (or wait 10s) and the device will turn off.

### Step 3: Copy over your bios and rom files
- Copy your bios files into the `BIOS` folder (from `RetroArch/.retroarch/system` on the Miyoo SD Card).  
- Copy your roms into their respective folder in `Roms` (see the *[[Emulators]]* page for more information).  
- Do NOT delete the `.tmp_update` folder, despite its name this must stay on your SD card.  
- Insert your SD Card, boot up your Mini and press <kbd>SELECT</kbd> from the `Games` tab in the main menu to refresh roms.  

<p>&nbsp;</p>

## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/179321292-8198613d-380c-4022-8ce6-ea020cc9b347.png" width="54"></sup>Upgrading (from stock or Onion)

<table align="center"><tr><td>
<img src="https://user-images.githubusercontent.com/44569252/189432421-c3dba93b-c8c3-4456-b244-c252563ae829.png" width="40">
</td><td>

**When upgrading, your save states, in-game saves, roms, bios files, and  
configs will carry over to the updated system.**

For some systems, ex. *gpSP*, save states won't always work after upgrading,  
please **make sure to create in-game saves** before upgrading, then you can  
delete any non-working save states after upgrading.

</td></tr></table>

### Step 1: Copy the installation files
- Extract the contents of the [`Onion-v4.x.x.zip`](https://github.com/OnionUI/Onion/releases/latest) file and copy _all_ 6 folders to the root of your SD card.
  > The 6 folders are: `.tmp_update`, `BIOS`, `miyoo`, `Media`, `RetroArch`, and `Themes`. Since V4.2, there's a 7th folder: `miyoo354`, which is included to assist the installation on MMP.  
  > Make sure that you've enabled viewing hidden folders on your operating system to correctly copy _all_ of the folders to your SD card (hit <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> on Mac).
  - Click "Yes" when prompted to overwrite (or "Merge" if you're on Mac).
- Safely finalize the SD card before pulling it out of the reader to avoid corruption.
  > Windows: Go to "My Computer", right-click on your SD card and choose "Eject"
- ***Note:** If you're upgrading from v3.9 or below, we recommend you delete the `.tmp_update` folder first.*

### Step 2: Boot up your device to begin the installation
- The installation will begin when you boot up your Miyoo Mini.
- If you've already got Onion installed, the installer will only update Onion, RetroArch, emulators, and apps - you keep all your settings.
- When the installation is done, press the <kbd>A</kbd> button (or wait 10s) and the device will turn off.

### Step 3: Check that your files are in the correct folders
- If they're not already in place, place your bios files in the `BIOS` folder and roms in their respective subfolder inside the `Roms` folder (see the *[[Emulators]]* page for more information, here you'll find the [Rom Folders](https://github.com/OnionUI/Onion/wiki/Emulators#rom-folders---quick-reference) table).
- Despite its name, the `.tmp_update` folder must stay on your SD card.
- Insert your SD Card, boot up your Mini and press <kbd>SELECT</kbd> from the `Games` tab in the main menu to refresh roms.  

<p>&nbsp;</p>

<table align="center"><tr><td>
<img src="https://user-images.githubusercontent.com/44569252/189427507-27e87caf-2331-485c-a1f4-0f6b250712c8.png" width="40">
</td><td>

If you experience any issues during the install, try copying over the installation  
files again and use another upgrade option (you can skip copying the `BIOS`,  
`Icons`, and `Themes` folders).

If you still have issues after trying the reinstall option, you may have to reformat  
your SD card (remember to backup the `Roms` and `Saves` folders).

</td></tr></table>

<p align="right">&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>Next up: [[Features]]<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;</p>