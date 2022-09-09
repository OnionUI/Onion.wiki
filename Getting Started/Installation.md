![Onions5](https://user-images.githubusercontent.com/98862735/179318051-39abe99e-79eb-43da-9778-aa9b4f6d1b28.png)

<img src="https://user-images.githubusercontent.com/44569252/189366749-d12ef112-d146-4795-9c05-b254788beeda.png" width="40">

**Attention:** Firmware version `20220419****` is needed for Onion v3.10 and above.    
You can check your current version in `Settings` ➜ `Device Info` ➜ `Version`. 

> Most devices sold after July 2022 will already have the newest firmware.  
> If you can't or don't want to update the firmware, there are other alternatives like installing an older version of Onion or MiniUI.  
> We can't take responsibility if your device is bricked in the process of upgrading the firmware version.  
> Take a look at the [*firmware upgrade guide*](https://user-images.githubusercontent.com/16885275/170205258-8add4be7-1a1e-4ae5-a8f2-cb13c6703e06.png).

<p>&nbsp;</p>

## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/179306127-e8a2c99c-a078-46b0-9561-47abf5c16208.png" width="54"></sup>Fresh install

### Step 1: Preparing the SD card (only necessary for first use)
- Format your SD card as `FAT32` (we recommended using a tool like [rufus](https://rufus.ie/)).
- Stick to using SD cards from reputable brands.
- The SD card included with your Miyoo Mini is known to be slow, and will likely ruin your experience and/or data.

### Step 2: Copy the installation files and boot up your device
- Unzip the `Onion-v4.x.x.zip` file to your SD card.
- The installation will begin when you boot up your Miyoo Mini.
- When done you will be asked to "press any button", and the device will turn off.

### Step 3: Copy over your bios and rom files
- Make sure to put your bios files in the `BIOS` folder and roms in their respective folder in `Roms` (see the *[[Emulators]]* page for more information).
- Despite its name, the `.tmp_update` folder must stay on your SD card.

<p>&nbsp;</p>

## <sup><img align="left" src="https://user-images.githubusercontent.com/44569252/179321292-8198613d-380c-4022-8ce6-ea020cc9b347.png" width="54"></sup>Upgrading

### Step 1: Copy the installation files
- Unzip the `Onion-v4.x.x.zip` file to your SD card and click "Yes" when prompted to overwrite.
  - You can skip copying the `BIOS`, `Icons`, and `Themes` folders if you don't need them.

### Step 2: Boot up your device
- The installation will begin when you boot up your Miyoo Mini.
- If you've already got Onion installed, you'll get prompted with 3 choices:
  - **Update:** This will only update Onion system files and RetroArch.
  - **Repair (keep settings):** Same as update, but will additionally let you reinstall all emulators and apps.
  - **Reinstall (reset settings):** Same as repair, but will additionally reset all settings.
- When the installation is done you will be asked to "press any button", and the device will turn off.

### Step 3: Check that your files are in the correct folders
- If they're not already in place, make sure to put your bios files in the `BIOS` folder and roms in their respective folder in `Roms` (see the *[[Emulators]]* page for more information).
- Despite its name, the `.tmp_update` folder must stay on your SD card.
