*App shortcut, config files, and video files*

## About

AdvanceMENU is an awesome Frontend which has the particularity to displays animated thumbnails of games. The performances of this front end are impressive on low CPU devices like the Miyoo Mini but the animated thumbnails require a particular format : ".mng" files which are a kind of animated png file and a separated mp3 file.

Initially ported by Trngaje and updated by Schmurtz from Onion Team, AdvanceMAME is a standalone emulator which offers better performances than Libretro Mame 2003 Plus on the Miyoo Mini.

AdvanceMENU allows to add any other emulator as generic emulator thanks to the advmenu.rc configuration file.

https://github.com/amadvance/advancemame

Onion 4.1 is the minimum requirement for this app shortcut to work.


## Preconfigured systems

* Arcade (AdvanceMAME)
* Arcade (MAME2003)
* Atari - 2600
* NEC - TurboGrafx CD
* NEC - TurboGrafx-16
* Nintendo - Game Boy
* Nintendo - Game Boy Advance
* Nintendo - Game Boy Color
* Nintendo - NES
* Nintendo - SNES
* SNK - Neo Geo
* Sega - CD
* Sega - Game Gear
* Sega - Genesis
* Sega - Master System
* Sony - Playstation


## Instructions

1. Download AdvanceMENU shortcut app + config files ([SDCARD.zip](https://github.com/OnionUI/Onion/files/11008566/SDCARD.zip));
2. Unzip and copy everything to the SDCARD, confirm to replace.

The shortcut app comes with the above systems preconfigured but hidden (only AdvanceMAME is visible), you will need to activate them from: start button, then Add/Remove Systems, press A on every system that you want to add or remove from the list (takes a couple of seconds on every system) then press A on refresh list.

If you want to add systems that are not on that list you will have to modify the config files and add new lines of code for every system that you need that's not included. There is a section at the end explaining this process (under construction). This is not recommended for beginners.

You are now good to go, you will need to scrape video files for your ROM collection and convert them to mng+mp3 files or download the premade pack for Miyoo Mini Tiny Best Set  (including PS, SegaCD and TurboGrafx CD) and the snap pack for AdvanceMAME.


## Instructions for scraping your ROM collection

1. Download Skraper (https://www.skraper.net/)
2. Scrape your ROM collection every system at a time and on the media tab select only videos;
3. On the OnionUI SDCARD find RApp/advancemame/tools/mp4 to mng folder, copy it's content in the same folder as your ROMS, every system at a time, and run the script to convert to mng+mp3 files;
4. Copy the mng folder content to a snap folder in every systems folder;

This process can take some time and it can be a little bit tricky.


## Premade snap packs
If you don't want to scrape your own ROM collection you can use the premade snap packs below, they are just drag and drop to the SDCARD.

Download Tiny Best Set Snap Pack 12 GB ([GDRIVE link](https://drive.google.com/file/d/1FeRePIPL7yQxyn4f70mC8E_LsyiyMWb9/view?usp=drivesdk)).

Download AdvanceMAME snap Pack (https://www.advancemame.it/download). There are 8 packs with sound, or 1 without sound.


## Other
AdvanceMAME requires MAME 0.106 romset to work, you can find some rompacks on the link with the AdvanceMAME snap pack.

If you download the complete romset I recommend you run BestArcade (https://github.com/Voljega/BestArcade) to remove clones, duplicates and not working roms. This will not guarantee that every ROM will run on the Mini but it's a good start.


## Configured Keymap

### AdvanceMENU

A = validate  
B or menu = back or exit  
X = select sort mode for the game list (by name, emulator,type, year, size, manufacturer, play times...)  
Y = Select current item, useful for type filter menu.  
L/R = Prev/Next page  
L2/R2 = go to prev/next category (if you filter per type of game it goes to the next type)  
Start = display main menu  
Select = Change current display mode (Full, mixed, tile small, tile big, enormous...)  

### AdvanceMAME

A (Space) = button 2  
B (lcontrol) = button 1  
X (lshift) = button 5  
Y (lalt) = button 4  
L1 (e) = button 3  
R1 (t) = button 6  
L2 (tab) =  
R2 (backspace)=  
Start (enter) = Configuration menu  
Select (rcontrol)= hotkey  

Select + Start = Config Menu  
Select + X = Toggle FPS  
Select + Y = "On Screen Display" : little in game menu (volume, gamma, brightness & overclock)  
Select + L2/R2 = increase / decrease frameskip  

Start + UP = Pause  
Start + DOWN = reset game  
Start + B = start recording mng file , Start to stop  

## Advance section - adding systems not on the list

*Under construction.*

