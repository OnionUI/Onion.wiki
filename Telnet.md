
![TelnetBanner](https://github.com/OnionUI/Onion/assets/47260768/62ee0d6c-1cce-43a4-976a-c8212850bf2f)


# Overview
Telnet provides an unencrypted command line method to communicate with your Miyoo Mini+.

# Features
![telnethello](https://github.com/OnionUI/Onion/assets/47260768/64e1bf60-3670-4e84-b0f8-89f3575cc378)

  > Virtual password auth. 

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

# Activating
You'll find it in Tweaks -> Network -> Telnet and you'll get 2 options:

   > Enable - Activate Telnet access

   > Enable authentication - Activate authentication (username/password)

![image](https://github.com/OnionUI/Onion/assets/47260768/9f1a3cc9-6b78-4fbd-a69d-a80346f55389)

# Logging in
Once you've activated your telnet server in Tweaks you'll now be able to connect using software such as PuTTY, SolarPuTTY, Hyperterm.

You'll need the IP of the device, found below (Tweaks -> Network)

![image](https://github.com/OnionUI/Onion/assets/47260768/94f2ab4f-f776-4bb3-9edf-fa05ef0a88ba)

# Disabling authentication
Although this is not recommended on other peoples WIFI, when you're at home on your own WIFI this is absolutely fine (or any other secure WIFI!)

Head over to Tweaks -> Network -> Telnet and toggle:

![image](https://github.com/OnionUI/Onion/assets/47260768/08d56f59-dacc-406e-bf37-263448d0a8ab)

# Changing the default user or password
![pwd](https://github.com/OnionUI/Onion/assets/47260768/265fab93-ab45-4212-b498-bd8502cce039)

  > The default username will be `onionusr`

  > The default password will be `onionos` 

The file this is stored in is kept in /mnt/SDCARD/.tmp_update/config and is called .auth.txt. There's various ways to edit this:
  > Connect your SD to your PC and edit the file

  > Use FTP/SFTP

  > Use the built in text editor on HTTP fileserver

Once your password is changed, restart telnet for it to take effect.

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It is not recommended you use telnet on an insecure WIFI network that is open or public as traffic is unencrypted and transported in plain text, for this reason we strongly recommend you toggle telnet off when you're on the move!
