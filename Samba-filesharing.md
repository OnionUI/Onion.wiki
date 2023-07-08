DRAFT



# Overview
The Samba is a file sharing protocol that provides integrated sharing of files and directories between your Miyoo Mini plus and your PC (Windows/Unix/Linux). It enables easy access, allowing you to share, access, and modify files as if they were stored locally on your PC. 

# Features

> File transfer

> Mounted drive in Windows

> Instant file visibility

> Customisable share folders

# Activating
You'll find it in Tweaks -> Network -> Samba

![image](https://github.com/OnionUI/Onion/assets/47260768/98ec021d-483f-420b-a8b9-fa18d9d21e0e)

Make a note of the IP address at the top here, you'll need it for the next steps!

# Usage
Samba will provide you a streamlined method of transferring files across to your Miyoo Mini Plus. The folders you can access will be hosted by the device, and will be accessible through your file browser within Windows/Linux.

Once you've enabled Samba within tweaks, it will instantly activate. 

To browse to your shared folders within windows:

> Hit your start button: 

![image](https://github.com/OnionUI/Onion/assets/47260768/95a869e9-1d00-493a-929e-f46f76f64ab0)

> Now, type in the IP address of your MMP in this format: \\\x.x.x.x, e.g: 

![image](https://github.com/OnionUI/Onion/assets/47260768/574bd8e3-d7dc-4e9d-9a8f-b008125aa196)

> Press Enter. It may take a second but an explorer window will open and you'll be met with some pre-configured locations we thought would get you started! 

![image](https://github.com/OnionUI/Onion/assets/47260768/eb7d7e04-bc83-4cba-b01a-21a4099dc79f)

> If you have Network File Sharing enabled on Windows, you'll also be able to pin the location to your `quick access` by finding it in the left pane of your explorer window, and clicking `Pin to Quick access`

![image](https://github.com/OnionUI/Onion/assets/47260768/377e0788-a9f4-4326-ac3e-22b0e151d582)

> The shares will now appear in your quick access pane:

![image](https://github.com/OnionUI/Onion/assets/47260768/64bd75ef-3f65-4c38-b97b-379665cff7d5)

> The subfolders can also be mapped as network shares by right clicking on "This PC" or "My Computer" and clicking "Map network drive" - Bare in mind you will have the map to a share directory instead of the root; for example: `\\192.168.1.215\screenshots` - Give it a drive letter and it's ready!

# Adding more shares (or removing them!)
It's your Onion.. So let's get you setup with more (or less!) shares. We'll need to edit a file called smb.conf which is found in `/mnt/SDCARD/.tmp_update/config/smb.conf`. 

As always, there's many ways to access this file. You can use [FTP](https://github.com/OnionUI/Onion/wiki/FTP)/[HTTP](https://github.com/OnionUI/Onion/wiki/HTTP-fileserver) or pull out the SD card and do it the manual way. 

Once you have the file, you'll see the shares structure. Based on this structure, let's imagine we want to disable the screenshots folder. 

All we need to do is add a "#" to the "path", e.g:

```
[screenshots]
# path = /mnt/SDCARD/Screenshots
```
Now, copy the file back over to your SD (or save it if you're using HTTP FS) and restart Samba in tweaks, refresh your explorer window and the folder will disappear.

To add a share folder, just make a copy of and existing entry and modify the path/name, restart Samba in tweaks and you're ready to go!

# Security

> Samba currently doesn't offer an auth, the environment doesn't allow it as we don't have access to /etc/passwd. We're working in the background to add more layers of security but in the meantime make sure to disable Samba (and other services you're not activley using!) while you're on unsecure/public networks. 

> You'll see there's a share in `smb.conf` called "__sdcard"; this should be left disabled unless you're absolutely sure you want to share the whole SD folder structure.






