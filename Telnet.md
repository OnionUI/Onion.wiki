![TelnetBanner](https://github.com/OnionUI/Onion/assets/47260768/c9bf6d8b-5f51-4976-aa5d-711cdebc2a39)



# Overview
Telnet provides an unencrypted command line method to communicate with your Miyoo Mini+.

# Features
![telnethello](https://github.com/OnionUI/Onion/assets/47260768/64e1bf60-3670-4e84-b0f8-89f3575cc378)

  > Virtual password auth. 

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

# Activating
You'll find it in Tweaks -> Network -> Telnet
- You'll get 2 options here:
   > Enable - Activate Telnet access

   > Enable authentication - Activate authentication (username/password)

![Telnetgradient](https://github.com/OnionUI/Onion/assets/47260768/83c49319-44ea-41ab-b74b-78370a5e500c)


# Logging in
Once you've activated your telnet server in Tweaks (and exited tweaks!) you'll now be able to connect using software such as PuTTY, SolarPuTTY, Hyperterm.

You'll need the IP of the device, found below.

![IP](https://github.com/OnionUI/Onion/assets/47260768/066deb88-14f8-4cb5-99bd-862e09aacc38)

# Disabling authentication
Although this is not recommended on other peoples WIFI, when you're at home on your own WIFI this is absolutely fine (or any other secure WIFI!)

Head over to Tweaks -> Network -> Telnet and enable:

![image](https://github.com/OnionUI/Onion/assets/47260768/1dc8fba5-c931-4d07-a177-32b70056769d)

Now restart the telnet server, there will no longer be a login screen.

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
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It is not recommended you use telnet on an insecure WIFI network that is open or public as traffic is unencrypted and transported in plain text, for this reason we strongly recommend you toggle telnet off when you're out and about!
