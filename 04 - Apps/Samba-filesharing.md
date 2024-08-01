DRAFT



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





