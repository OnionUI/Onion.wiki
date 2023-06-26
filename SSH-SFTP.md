
![SSHBanner](https://github.com/OnionUI/Onion/assets/47260768/903ea3ab-00fb-4c01-857a-ca5b5ae24f08)

# Overview
SSH provides a secure command line method to communicate with your Miyoo Mini+.

SFTP provides a secure file transfer method

# Features
![SSHhello](https://github.com/OnionUI/Onion/assets/47260768/64e1bf60-3670-4e84-b0f8-89f3575cc378)

  > Virtual password auth. 

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

  > Encrypted

# Activating
You'll find it in Tweaks -> Network -> SSH and you'll get 2 options:

   > Enable - Activate SSH access

   > Enable authentication - Activate authentication (username/password)

![SSHgradient](https://github.com/OnionUI/Onion/assets/47260768/ff946553-7e79-4fda-812b-40a6433026f6)





# Logging in
Once you've activated your SSH server in Tweaks (and exited tweaks!) you'll now be able to connect using software such as PuTTY, SolarPuTTY, Hyperterm. You'll also be able to use an SFTP client to transfer files securely

If you connect using the integrated ssh client in Windows or Linux, you might get this error:

`Unable to negotiate with 10.0.0.32 port 22: no matching key exchange method found.`

To fix this, you need to specify the **key exchange** and **host key algorithm** by adding the correct arguments:

`ssh root@IPADDRESS -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa`

Replace 'IPADDRESS' accordingly.

You'll need the IP of the device, found below.

![IP](https://github.com/OnionUI/Onion/assets/47260768/066deb88-14f8-4cb5-99bd-862e09aacc38)

Exit tweaks to apply & start the SSH server

# Disabling authentication
Although this is not recommended on other peoples WIFI, when you're at home on your own WIFI this is absolutely fine (or any other secure WIFI!)

Head over to Tweaks -> Network -> SSH and enable:

![image](https://github.com/OnionUI/Onion/assets/47260768/1dc8fba5-c931-4d07-a177-32b70056769d)

Now restart the SSH server, there will no longer be a login screen.

# Changing the default password

![pwd](https://github.com/OnionUI/Onion/assets/47260768/417a1abf-5ca0-4f92-8fd1-0eca94e6c350)

  > The default username will be `root` (we cannot change this currently)

  > The default password will be `onionos` 

The file this is stored in is kept in /mnt/SDCARD/.tmp_update/config and is called .auth.txt. There's various ways to edit this:
  > Connect your SD to your PC and edit the file

  > Use FTP/SFTP

  > Use the built in text editor on HTTP fileserver

Once your password is changed, restart SSH for it to take effect.

# Security
Although we've taken every precaution to offer as much security as possible, remember to keep your Onion safe. SSH/SFTP is the most secure of the services Onion offers to communicate with your device but it is not advisable to leave SSH enabled while using public/open WIFI unless you're activley using it. 
