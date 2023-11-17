# How do I install RetroDECK on the Steam Deck?

## Quick start guide

- Put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`
- Install RetroDECK from Discover
- Start RetroDECK first time in Desktop Mode
- Choose where RetroDECK should create the `roms` folders `Internal` or `SDCard`.
- Put the BIOS inside `~/retrodeck/bios/` for more information read: [[Emulators: BIOS and Firmware]]
- Put the ROMS inside `~/retrodeck/roms/` or `<sdcard>/retrodeck/roms/` depending on your choice
- In Steam desktop go to the tab `Games` press `Add non Steam game to My library` and select RetroDECK to add it into your library. If that is not working you can `Right Click` on the RetroDECK desktop icon and press `Add to Steam` in the menu.
- **Optional way:** Get RetroDECK Steam Grid art and add it to your Steam library with BoilR. Or add the art manually from [SteamgridDB](https://www.steamgriddb.com/search/grids?term=RetroDeck) for the Steam Grid.
- Switch over to game mode and go to RetroDECK on the Steam Grid under `Library > Non-Steam`
- Add the Official Layout under `Controller Settings` -> `Controller Layouts` -> `Templates` in the Steam Deck called `RetroDECK: Official Layout` with a version number and apply 
- Launch RetroDECK and enjoy

### Other quick tips:
- Read up on the [[Controllers: Steam Deck]] to ease your navigation.
- Read up on the [[EmulationStation DE: User Guide]]
- Check out our other software recommendations [[Steam Deck: Software recommendations]].
- Check various optional optimizations that can make some emulators run even better [[Steam Deck: Optimizations]].


## Full step by step guide:

### Step 1: Go to Desktop Mode
- Put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`

### Step 2: Install from Discover

- Open the Discover application.
- **NOTE:** Depending on what language you have set in Desktop mode your Discover application can be named differently.
- Inside Discover search for RetroDECK and press the install button.
- After the installation is finished, launch RetroDECK from Discover or in the program menu under `Games > RetroDECK`.
- Follow the first time setup instructions and choose where RetroDECK should create the `roms` folders `Internal` or `SDCard`.
- Open Steam while still in desktop mode.
- Inside Steam go to the tab `Games` press `Add non Steam game to My library` and select RetroDECK to add it into your library.
- After this is done you can now see RetroDECK in Steam Deck's gamemode after you return to it from desktop mode.

### Step 3: Configure the official controller layout
- Go back into gamemode by pressing the return to gamemode icon on the desktop.
- Go to RetroDECK on the Steam Grid under `Library > Non-Steam`
- Press the `Controller Icon`
- Go into `Controller Layouts` and press `Templates`
- Add the layout for RetroDECK  called `RetroDECK: Official Layout` with a version number.
- You can now use RetroDECK and it's ready to populate with ROMS.
- If you are unsure on how to add ROMS and BIOS to RetroDECK follow the [Getting Started Guide ](https://github.com/XargonWan/RetroDECK/wiki/How-to:-Getting-started) from Step 2 and onward on how to add them.


### Step 4 (Optional): Extras
- Get RetroDECK Steam Grid art with BoilR or add it manually from [SteamgridDB](https://www.steamgriddb.com/search/grids?term=RetroDeck) for the Steam Grid.
- Check various optional optimizations that can make some emulators run even better [[Steam Deck: Optimizations]].
- Read up on the [[Controllers: Steam Deck]] to ease your navigation.
- Read up on the [[EmulationStation DE: User Guide]]
- Check out our other software recommendations [[Steam Deck: Software recommendations]].


# How do I update RetroDECK on the Steam Deck?

## Automatic Updates
RetroDECK features Automatic Updates and should download the latest version when you start the application.
This feature can be turned off inside the `RetroDECK Configurator`. 

## Manually from Desktop Mode: 
- Put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`
- Open the Discover application.
- Click on the updates tab.
- If there are any updates available it will be shown here.
- Click on the `Update` or `Update all` buttons.

# How do I move my installation to a new Steam Deck?

**Information:**<br>

RetroDECK contains two folders:

`~/.var/app/net.retrodeck.retrodeck`<br>
This is the location of the core flatpak and emulator files.

`~/retrodeck`<br>
The retrodeck folder that contains all the user content like roms/bios/saves (it is in the location where you installed it). 


### Prerequisites 
Make sure you are running the latest version of RetroDECK on the old device and have started it at least once. 
If you old device is broken but you still have access to the data you can skip this step.

## Ultra Quickguide:
Just copy the `~/retrodeck` folder to the new device. Install RetroDECK on the new device and point to it during initial setup to either `SD Card` / `Internal` / `Custom` to where you moved it. 

## Quickguide:
1. Put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`.
2. Back up existing the RetroDECK `~/retrodeck` folder .
3. On the new Steam Deck install RetroDECK on your [from the Discover store](#step-2-install-from-discover).
4. Do not launch RetroDECK on your new device until you have copied over the backed up folders.
5. Copy over the backup folder to the same location (or new) on the new device.
6. Launch RetroDECK on the new device and point towards the `~/retrodeck` location during installation. So if you have moved the `~/retrodeck` to the SD card of the new Steam Deck choose the SD card option during initial install, if you have moved it to the internal storage choose that option or third chose the custom option.



## Two ways to move RetroDECK: 

What follows is a short comparison on the two ways to move RetroDECK.

**Note:** 

Depending on how comfortable you are using the Steam Deck controller to navigate the desktop environment, this may be easier to do with a connected mouse and keyboard.

### Move just `~/retrodeck` (recommended) 

**Downsides:**
* You will lose all your custom emulator settings inside the emulators (like graphic settings or other tweaks), everything else stays intact.
* You will need to go through the initial setup again and point to the moved retrodeck folder. 

**Upsides:**
* You will get the benefits of a fresh install with all your content intact (saves, games, scraped data etc..).


### Move `~/.var/app/net.retrodeck.retrodeck` and `~/retrodeck`

**Downsides:**
* Need to reinstall things from configurator like controller profiles.
* Need to make sure you are on the same version before you update.
* If there are any version conflicts within `~/.var/app/net.retrodeck.retrodeck` things could break. 

**Upsides:**
* No first install, just move and play.
* All custom emulator settings you have made are moved.


## Recommended way: Full step by step guide

### Step 1: Back up your existing files
You will need to backup the the main `~/retrodeck` folder.

- First put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`.
- Main `~/retrodeck` folder
    - Open the Dolphin File Manager (the folder icon in the taskbar).
    - Navigate to where you installed `~/retrodeck` (this folder should contain sub-folders such as `bios`, `roms`, and `saves`).
    - Copy the whole folder `~/retrodeck` to a device used for transfer such as a thumb drive, microSD Card, NAS, SFTP and get the files to the new Steam Deck. Or use a transfer software like warpinator to send the folder to the new Steam Deck via network.


### Step 2: Install RetroDECK on your new Steam Deck
- Follow steps 1 and 2 of the [standard installation guide](#step-2-install-from-discover).
- Stop after Step 2.
- **Do not open RetroDECK yet!**

### Step 3: Restore your backed up files
- Copy over the `~/retrodeck` to the new device via any of the chosen methods from step 1. 
- Launch RetroDECK on the new device and point towards the `~/retrodeck` location during installation. So if you have moved the `~/retrodeck` to the SD card of the new Steam Deck choose the SD card option during initial install, if you have moved it to the internal storage choose that option or third chose the custom option.

### Step 4: Return to Game Mode and launch RetroDECK
- Launch RetroDECK from Game Mode and continue with steps 3 and 4 of the [standard installation guide](#step-4-optional-extras).

## Other way: Full step by step guide move both `~/.var/app/net.retrodeck.retrodeck` and `~/retrodeck`
