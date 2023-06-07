
![HTTPBanner2](https://github.com/OnionUI/Onion/assets/47260768/27adb5f7-2665-4b82-a8e0-9311651d89e1)






# Overview
The built-in HTTP fileserver will allow you to manage your files through a web browser on your phone, a PC or a tablet. Think of it as a website, hosted by your Miyoo Mini+. 

# Features
![httpicons](https://github.com/OnionUI/Onion/assets/47260768/04c1fcd7-94ee-440d-9fdc-ea281de44ee1)

> Download anything, anywhere.

> Upload anything, anywhere.

> Built in text editor.

> Built in terminal.

> Authentication (or none!)

> User creation

# Activating
You'll find it in Tweaks -> Network -> HTTP fileserver and you'll have 3 options:
   > Enable - Activate the fileserver

   > Enable authentication - Activate authentication (username/password)

   > Enable new user signup - Create your own account! 

![HTTPFSTweaks](https://github.com/OnionUI/Onion/assets/47260768/5ce53a6c-ff19-43c6-8500-9df74c55dff0)

# Logging in
Once you've activated your fileserver in Tweaks (and exited tweaks!) you'll now be able to browse to the IP address of your device.
If you're not sure what the IP address is, head over to settings, you'll see your IP address on the WIFI line.

![IP](https://github.com/OnionUI/Onion/assets/47260768/066deb88-14f8-4cb5-99bd-862e09aacc38)

Open up your favourite web browser and browse to the IP address!
You'll be met with the below, at which point you can login with the default username of `admin` and password of `onionos`

# Disabling authentication
Although this is not recommended on other peoples WIFI, when you're at home on your own WIFI this is absolutely fine (or any other secure WIFI!)

Head over to Tweaks -> Network -> HTTP fileserver and enable:

![image](https://github.com/OnionUI/Onion/assets/47260768/1dc8fba5-c931-4d07-a177-32b70056769d)

Now restart the fileserver, there will no longer be a login screen

# Creating a user
Provided you have enabled the "Enable user signup" option, you'll be able to create your own accounts.

Head over to Tweaks -> Network -> HTTP fileserver and enable:

![image](https://github.com/OnionUI/Onion/assets/47260768/25c3c5e8-3c6d-4bcb-b181-dddd5d06cb05)

Now restart the fileserver, you'll have the ability to create new users.

When logging in, click the Create an account button and fill the required details.

# Changing the default password

![pwd](https://github.com/OnionUI/Onion/assets/47260768/417a1abf-5ca0-4f92-8fd1-0eca94e6c350)

The default `admin` account no longer uses the password `admin`. By default it will become `onionos`

The file this is stored in is kept in /mnt/SDCARD/.tmp_update/config and is called .auth.txt. There's various ways to edit this:
   > Connect your SD to your PC and edit the file

   > Use FTP/SFTP

   > Use the built in text editor on HTTP fileserver

Once your password is changed, restart the fileserver for it to take effect.

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. It may not be advisable to use the fileserver on Public/Open WIFI!

# How to restart filebrowser
If filebrowser needs restarting for some reason, you'll need to disable the toggle, exit tweaks, then re-enable the toggles.
