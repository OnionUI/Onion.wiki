![Advanced](https://user-images.githubusercontent.com/98862735/178853223-10d53d46-3d80-4d44-95d6-3cd345a730e1.png)
**Shortcuts**   

1) The brightness shortcuts are the Miyoo defaults :   
Select + R2 : Brightness up   
Select + L2 : Brightness down   
    
2) The menu button exit the game by default. To remove this shortcut, add the file .noGameSwitcher into the folder .tmp_update
Adding .noAutoStart : No game autostart at boot.   

***
**Vibration feedback**   

The vibration strength is adjustable :   
    Settings > Input > Haptic Feedback/Vibration > Vibration Strength   
    Recommendations : On weak older models, set it to 100%, on the newer ones between 10 and 20%   

***
**RetroArch boot**   

It is possible to boot directly into the RetroArch user interface.   
Add the file "RADirectLaunch.enable" in the .tmp_update folder and activate the launcher to boot in the retroarch menu. Menu button press to exit to the launcher panel. 

***
**Onion Retroach version**   

Onion uses Eggs (Discord user no 968407509364772924) retroarch port for the Miyoo mini :   
Full standalone RetroArch and sources are available here :  
https://www.dropbox.com/s/nzd6sbxquyb1hfe/RetroArch_Miyoo_testbuild.zip?file_subpath=%2FApp%2FRetroArch_Miyoo

***
**Battery management**   
- Battery <= 4% : Your handheld will automatically save your game progression and turn off.

***
**Play activity database file**     

Your gaming times are stored in /mnt/SDCARD/RetroArch/.retroarch/saves/playActivity.db   
There is a versioning of these files stored in /mnt/SDCARD/RetroArch/.retroarch/saves/PlayActivityBackup   
    
In case of problem (file corruption, etc) check in this folder the file that have a site of 0kb, and grab the one just before it to rename it in /mnt/SDCARD/RetroArch/.retroarch/saves/playActivity.db     

***

**RTC games management (pokemon, etc..)**    

The onion deals with the lack of RTC (real time clock) by adding 4 hours to the miyoo mini time each time you reboot.



