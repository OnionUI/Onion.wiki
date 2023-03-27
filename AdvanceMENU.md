*App shortcut, config files, and video files*

---

> **DRAFT**  
> This page is still a work in progress.

## About


AdvanceMENU is an awesome Frontend which has the particularity to displays animated thumbnails of games. The performances of this front end are impressive on low CPU devices like the Miyoo Mini but the animated thumbnails require a particular format : ".mng" files which are a kind of animated png file and a separated mp3 file.

Initially ported by Trngaje and updated by Schmurtz from Onion Team, AdvanceMAME is a standalone emulator which offers better performances than Libretro Mame 2003 Plus on the Miyoo Mini.

AdvanceMENU allows to add any other emulator as generic emulator thanks to the advmenu.rc configuration file. Other emulators run with RetroArch cores, so everything that runs on Miyoo Mini with RetroArch will run from AdvanceMENU. 

https://github.com/amadvance/advancemame

Onion 4.1 is the minimum requirement for this app shortcut to work.


## Preconfigured systems

* Arcade (AdvanceMAME) - .zip
* Arcade (MAME2003plus) - .zip
* Atari - 2600 - .zip/.a26/.bin/.7z
* Atari - 5200 - .zip/.a52/.bin/.7z
* Atari - 7800 - .zip/.a78
* NEC - TurboGrafx CD - .chd/.pce/.iso/.img/.ccd
* NEC - TurboGrafx-16 - .zip/.pce/.chd/.7z/.ccd/.iso/.img
* Nintendo - Game Boy - .zip/.gb/.gbc/.dmg/.7z
* Nintendo - Game Boy Advance - .zip/.bin/.gba/.7z
* Nintendo - Game Boy Color - .zip/.gb/.gbc/.dmg/.7z
* Nintendo - NES - .zip/.nes/.7z
* Nintendo - SNES - .zip/.sfc/.sms/.7z
* SNK - Neo Geo - .zip
* Sega - CD - .chd/.iso
* Sega - Game Gear - .zip/.bin/.gg/.7z
* Sega - Genesis - .zip/.68k/.mdx/.md/.sgd/.smd/.gen/.bin/.7z
* Sega - Master System - .zip/.7z/.bin/.sms
* Sony - Playstation - .m3u


## Instructions

1. Activate AdvanceMAME core from the expert section of package manager;
2. Download AdvanceMENU shortcut app + config files ([SDCARD.zip](https://github.com/OnionUI/Onion/files/11074907/SDCARD.zip));
3. Unzip and copy everything to the SDCARD, confirm to replace.

The shortcut app comes with the above systems preconfigured but hidden (only AdvanceMAME is visible), you will need to activate them from: start button, then Add/Remove Systems, press A on every system that you want to add or remove from the list (takes a couple of seconds on every system) then press A on refresh list.

If you want to add systems that are not on that list you will have to modify the config files and add new lines of code for every system that you need that's not included. There is a section at the end explaining this process (under construction). This is not recommended for beginners.

You are now good to go, you will need to scrape video files for your ROM collection and convert them to mng+mp3 files or download the premade pack for Miyoo Mini Tiny Best Set  (including PS, SegaCD and TurboGrafx CD) and the snap pack for AdvanceMAME.

You will have to launch the app from the Apps section.


## Instructions for scraping your ROM collection

1. Download Skraper (https://www.skraper.net/)
2. Scrape your ROM collection every system at a time and on the media tab select only videos;
3. On the OnionUI SDCARD find RApp/advancemame/tools/roms management/mp4 to mng folder, copy it's content to your PC and then copy the video
[remove10.zip](https://github.com/OnionUI/Onion/files/11074794/remove10.zip)
 files to the videos folder, every system at a time, and run the script to convert to mng+mp3 files;
4. Skraper video files start with 10 frames that are black, so when viewing inside the app they look like buffering, so I made a script that removes the first 10 frames of every .mng file inside a folder. Download the script, copy it to your mng folder then run it. This step is optional. ([remove10.zip](https://github.com/OnionUI/Onion/files/11074795/remove10.zip));
5. Copy the mng folder content to a snap folder in every systems folder;

This process can take some time and it can be a little bit tricky. Videos scraped with Skraper ar not the best resolution, they are not as sharp as the snap pack for MAME. 


## Premade snap packs
If you don't want to scrape your own ROM collection you can use the premade snap packs below, they are just drag and drop to the SDCARD. The pack uses videos that have the 10 first frames already removed so it's ready to go.

Download Tiny Best Set Snap Pack 12 GB (link will be added later).

Download Tiny Best Set Snap Pack 12 GB 2x speed ([GDRIVE link](https://drive.google.com/file/d/1XsaqWgfnKsVl8CVyS_3Y2mEOCseZvpzX/view?usp=drivesdk)).

Download AdvanceMAME snap Pack (https://www.advancemame.it/download). There are 8 packs with sound, or 1 without sound.


## Other
AdvanceMAME requires MAME 0.106 romset to work, you can find some rompacks on the link with the AdvanceMAME snap pack.

If you download the complete romset I recommend you run BestArcade (https://github.com/Voljega/BestArcade) to remove clones, duplicates and not working roms. This will not guarantee that every ROM will run on the Mini but it's a good start.

After a system update to a new version of Onion you will need to copy again the advmenu.rc file from SDCARD/RApp/advancemame/.advance folder.


## Configured Keymap

### AdvanceMENU

<table align=center>
<thead><th>  Button                             </th><th>  Action  </th></thead>
<tr><td>  <kbd>A</kbd>                          </td><td>  Validate  </td></tr>
<tr><td>  <kbd>B</kbd> or <kbd>MENU</kbd>       </td><td>  Back or exit  </td></tr>
<tr><td>  <kbd>X</kbd>                          </td><td>  Select sort mode for the game list (by name, emulator, type, year, size, manufacturer, play times...)  </td></tr>
<tr><td>  <kbd>Y</kbd>                          </td><td>  Select current item, useful for type filter menu  </td></tr>
<tr><td>  <kbd>L</kbd>/<kbd>R</kbd>             </td><td>  Prev/next page  </td></tr>
<tr><td>  <kbd>L2</kbd>/<kbd>R2</kbd>           </td><td>  Go to prev/next category (if you filter per type of game it goes to the next type)  </td></tr>
<tr><td>  <kbd>START</kbd>                      </td><td>  Display main menu  </td></tr>
<tr><td>  <kbd>SELECT</kbd>                     </td><td>  Change current display mode (Full, mixed, tile small, tile big, enormous...)  </td></tr>
</table>

### AdvanceMAME

<table align=center>
<thead><th>  Button                            </th><th>  Action    </th></thead>
<tr><td>  <kbd>A</kbd> <sub><sup>(Space)</sup></sub>                 </td><td>  Button 2  </td></tr>
<tr><td>  <kbd>B</kbd> <sub><sup>(Left Ctrl)</sup></sub>             </td><td>  Button 1  </td></tr>
<tr><td>  <kbd>X</kbd> <sub><sup>(Left Shift)</sup></sub>            </td><td>  Button 5  </td></tr>
<tr><td>  <kbd>Y</kbd> <sub><sup>(Left Alt)</sup></sub>              </td><td>  Button 4  </td></tr>
<tr><td>  <kbd>L1</kbd> <sub><sup>(E)</sup></sub>                    </td><td>  Button 3  </td></tr>
<tr><td>  <kbd>R1</kbd> <sub><sup>(T)</sup></sub>                    </td><td>  Button 6  </td></tr>
<tr><td>  <kbd>L2</kbd> <sub><sup>(Tab)</sup></sub>                  </td><td>  </td></tr>
<tr><td>  <kbd>R2</kbd> <sub><sup>(Backspace)</sup></sub>            </td><td>  </td></tr>
<tr><td>  <kbd>START</kbd> <sub><sup>(Enter)</sup></sub>             </td><td>  Configuration menu  </td></tr>
<tr><td>  <kbd>SELECT</kbd> <sub><sup>(Right Ctrl)</sup></sub>       </td><td>  Hotkey  </td></tr>
<tr><td colspan=2>&nbsp;</td></tr>
<tr><td>  <kbd>SELECT</kbd> + <kbd>START</kbd>            </td><td>  Config Menu  </td></tr>
<tr><td>  <kbd>SELECT</kbd> + <kbd>X</kbd>                </td><td>  Toggle FPS  </td></tr>
<tr><td>  <kbd>SELECT</kbd> + <kbd>Y</kbd>                </td><td>  <b>On-Screen Display:</b> little in game menu (volume, gamma, brightness, and overclock)  </td></tr>
<tr><td>  <kbd>SELECT</kbd> + <kbd>L2</kbd>/<kbd>R2</kbd> </td><td>  Increase / decrease frameskip  </td></tr>
<tr><td colspan=2>&nbsp;</td></tr>
<tr><td>  <kbd>START</kbd> + <kbd>UP</kbd>                </td><td>  Pause  </td></tr>
<tr><td>  <kbd>START</kbd> + <kbd>DOWN</kbd>              </td><td>  Reset game  </td></tr>
<tr><td>  <kbd>START</kbd> + <kbd>B</kbd>                 </td><td>  Start recording mng file, <kbd>START</kbd> to stop  </td></tr>
</table>

## Advanced section - adding systems not on the list

*Under construction*

