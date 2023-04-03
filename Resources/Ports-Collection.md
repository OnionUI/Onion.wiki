![Ports](https://user-images.githubusercontent.com/98862735/177056415-02a5f05e-7e95-4184-900a-c0e7945d9207.png)

<p>&nbsp;</p>

The Ports Collection in Onion V4.1 has been completely redone and now includes 61 game ports!  
All the necessary files (except licensed game files) are now hosted in its own repository.

[Go to Ports Collection ➜](https://github.com/OnionUI/Ports-Collection)

<p>&nbsp;</p>

<table align=center><tr>
<td align=center><a href="https://user-images.githubusercontent.com/44569252/227540219-bf2734a3-9686-45d9-a32e-6ad20aa56d07.png"><img src="https://user-images.githubusercontent.com/44569252/227540283-5551c998-7bc9-4a89-af96-ac7a3de7db98.png"></a></td>
</tr><tr>
<td align=center valign=top><p><i>Click the image to view it in full size</i></p></td>
</tr></table>

<p>&nbsp;</p>

- 24 free game ports are offered as complete packs
- 37 game ports are available through the collection of game engines, and you are only required to supply the licensed data files from the original game
- Pre-configured config files are included - which gives you the best settings and uniform key mapping for FPS games (*credit: axcelon*)
- Box art is also included

<p>&nbsp;</p>

### Installing a port

The repository contains individual `7z` files for each port, as well as one `7z` file containing all ports.

To install these you just have to extract the contents to the root of your SD card (merging the folders).

For the game engines (ports without licensed game files) you need to supply the game files listed in the `_required_files.txt` file inside each port's folder in `Roms/PORTS/Games/`.

**Note:** Make sure you've enabled Ports Collection in `Apps` › `Package Manager` › `Verified`.

<p>&nbsp;</p>

#### Common file structure

<table><td>

- 📁`Roms/PORTS/`
  - 📁`Games/`
    - 📁`[Game folder]/`
      - 📄`_required_files.txt`
      - 🎁`[Port files]` <sub><sup>(required)</sup></sup>
      - ...
      - ➕`[Add files specified in _required_files.txt here]` <sub><sup>(required)</sup></sup>
  - 📁`Imgs/`
    - 🖼️`[Game name].png` <sub><sup>(optional)</sup></sup>
  - 📁`Manuals/`
    - 📖`[Game name].pdf` <sub><sup>(optional)</sup></sup>
  - 📁`Shortcuts/`
    - 📁`[Category]/`
      - 📄`[Game name].notfound` <sub><sup>(required)</sup></sup>

</td></table>

<p>&nbsp;</p>


### Migrating ports from Onion version anterior to 4.1.0


1. Rename your existing"Roms/PORTS" folder into something like Roms/PORTS_OLD
2. Update Onion to version 4.1.0 or superior (last version recommended) ([upgrading wiki](https://github.com/OnionUI/Onion/wiki/Installation#upgrading-from-stock-or-onion))
3. Enable "Ports Collection" in Package Manager app
4. Get the "the full Ports-Collection" from [the official repository](https://github.com/OnionUI/Ports-Collection) (first link in the description).
5. Decompress the archive on your SD card
6. Then just fill each folder in `Roms/PORTS/Games` with your old assets.
7. We have pre-configured many things, so during your copy past of assets do not override the existing files.
8. Then run the `~import ports` script from the ports games list : it will refresh the list of ports which are present.