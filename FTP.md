![FTPBanner](https://github.com/OnionUI/Onion/assets/47260768/7bfac01d-bfaa-4565-b10b-b2b2a0ea7f9c)

# Overview
Much like the HTTP server, FTP provides a method of transferring files between your Miyoo Mini+ and other devices such as a PC/Phone/Tablet. You'll need an FTP client installed on the second device.

# Features
  > File transfer

  > Debugging and troubleshooting

# Activating
You'll find it in Tweaks -> Network -> FTP and you'll get 2 options:

   > Enable - Activate FTP access

   > Enable authentication - Activate authentication (username/password)

![FTPGradient](https://github.com/OnionUI/Onion/assets/47260768/920b076d-7c0f-4aad-b657-d3b4502a0e16)


# Logging in
Once you've activated your FTP server in Tweaks (and exited tweaks!) you'll now be able to connect using software such as Filezilla, CuteFTP, WinSCP, FireFTP. You'll also be able to use an SFTP client to transfer files securely if SSH is also enabled.

You'll need the IP of the device, found below.

![IP](https://github.com/OnionUI/Onion/assets/47260768/066deb88-14f8-4cb5-99bd-862e09aacc38)

Exit tweaks to apply & start the FTP server

# Disabling authentication
Although this is not recommended on other peoples WIFI, when you're at home on your own WIFI this is absolutely fine.

Head over to Tweaks -> Network -> FTP:

![image](https://github.com/OnionUI/Onion/assets/47260768/1dc8fba5-c931-4d07-a177-32b70056769d)

Now restart the FTP server, there will no longer be a login screen.

# Changing the default password

![FTPPWD](https://github.com/OnionUI/Onion/assets/47260768/d9c8c309-be63-4493-81c2-655cbdedd043)

There's 2 accounts you can use for FTP.
The first will be a user account, it can access /mnt/SDCARD but no directories higher than this and can't see hidden files (often hidden files are system files/config files). This account is perfect for anyone just copying ROMS.

The second will be an admin account that can browse back to `/` and can see/edit hidden files.

  > The default user username will be `onionusr` 

  > The default user password will be `onionos` 
  
  > The default admin username will be `onionadm` 

  > The default admin password will be `!!0n10n05!!` 

The file this is stored in is kept in /mnt/SDCARD/.tmp_update/config and is called .auth.txt. There's various ways to edit this:
  > Connect your SD to your PC and edit the file

  > Use FTP/SFTP

  > Use the built in text editor on HTTP fileserver


Once your password is changed, restart FTP for it to take effect.

# Notes
On some FTP clients you may need to alter settings or bin files will become truncated when they're transferred, filezilla for example may need to the below setting changing `(Transfer -> Transfer type -> Binary)`

![FZTT](https://github.com/OnionUI/Onion/assets/47260768/62d13812-883c-466d-954a-5ce00b8306f4)

If you have authentication turned on, anonymous connections will fail.

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It is not recommended you use FTP on an insecure WIFI network that is open or public as traffic is unencrypted, for this reason we strongly recommend you toggle FTP off when you're on the move!
