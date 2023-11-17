# How do I install RetroDECK on the Linux Desktop?

## Prerequisites

1. You need to have flatpak support installed on your Linux desktop. <br>
Follow the official flatpak guides on how to install it for your distribution:<br>
https://flatpak.org/setup/

2. We recommend that you have the `steam-devices` and/or `game-devices-udev` package installed as it comes with udev rules for many different controllers. You will have to check your distribution on how to install it. 

3. We currently recommend that you add and launch RetroDECK from Steam so you can utilize the Steam Input feature to change various aspects of the external controllers. We will be looking into other alternative solutions later for those that don't want to use Steam. 

# Installation 

## From the Desktop GUI

- Go into your flatpak supported software manager in your desktop environment, this is different depending on what desktop you use. Example: for GNOME is often `GNOME Software` and for KDE it is `KDE Discover`.
- Search for RetroDECK and press install.

## From the terminal

- Run the following command `flatpak install flathub net.retrodeck.retrodeck`


# First Run - Quick Start

- Start RetroDECK for the first time
- Choose where RetroDECK should create the `roms` folders `Internal`, `SDCard` or `Custom`.
- Put the BIOS inside `~/retrodeck/bios/` for more information read: [[Emulators: BIOS and Firmware]]
- Put the ROMS inside `~/retrodeck/roms/` folder.
- Add RetroDECK to Steam with  `Add non Steam game to My library` or with the software BoilR (Recommended).
You can follow a more in depth guide here: [[Linux Desktop: Add RetroDECK to Steam]].
- In Steam go to the `Settings` tab to go into the `Steam Settings`, press `Controller`, enable all Steam Inputs.  You can follow a more in depth guide here: [[Linux Desktop: Enable Controllers in Steam]]
- Connect your controller to your Desktop.
- Launch RetroDECK from Steam and enjoy

### Other quick tips:
- Read up on the [[EmulationStation DE: User Guide]]
- Check out other recommended software [[Linux Desktop: Software recommendations]]

![image](https://github.com/XargonWan/RetroDECK/assets/1096287/358e77a7-78fc-40e0-941e-95b160e2ae88)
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

**Note:** depending on how comfortable you are using the Steam Deck controller to navigate the desktop environment, this may be easier to do with a connected mouse and keyboard.

The general process is as follows:
1. Put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`.
2. Back up existing RetroDECK files.
3. Install RetroDECK on your new Steam Deck [from the Discover store](#step-2-install-from-discover).
4. Before starting RetroDECK, restore files that were backed up in Step 1.
5. Start RetroDECK.

### Step 1: Back up your existing files
You will need to backup two directories: the main `retrodeck` folders and a hidden `net.retrodeck.retrodeck` folder.

- First put the Steam Deck into Desktop Mode `Steam button` > `Power` > `Switch to Desktop`.
- Main `retrodeck` folder
    - Open the Dolphin File Manager (the folder icon in the taskbar).
    - Navigate to `/home/retrodeck/`. This folder should contain sub-folders such as `bios`, `roms`, and `saves`.
    - Copy all contents of this directory to a folder on another device, such as a thumb drive, microSD Card, or NAS
- Hidden `net.retrodeck.retrodeck` folder
    - Return to `home`
    - Find the "hamburger" menu button (three horizontal lines in the top-right). Open the menu and select `Show Hidden Files`. If on a keyboard, you can type `Ctrl+H`.
    - Navigate to `home/.var/app/net.retrodeck.retrodeck/`. Again, copy all contents of this directory to a folder another device, such as a thumb drive, microSD Card, or NAS.
- Ensure that you are keeping your backups of these two directories in two separate folders.

### Step 2: Install RetroDECK on your new Steam Deck
- Follow steps 1 and 2 of the [standard installation guide](#step-2-install-from-discover).
- Stop after Step 2.
- **Do not open RetroDECK yet!**

### Step 3: Restore your backed up files
- Restore your backed up contents of `retrodeck` to `/home/retrodeck/` on the new device.
- Restore your backed up contents of `net.retrodeck.retrodeck` to `home/.var/app/net.retrodeck.retrodeck/` on the new device.
- In both cases, you can safely overwrite all existing files.

### Step 4: Return to Game Mode and launch RetroDECK
- Launch RetroDECK from Game Mode and continue with steps 3 and 4 of the [standard installation guide](#step-4-optional-extras).
- Don't forget to install the official controller profile!

# Updates

Updates to RetroDECK is handled automatically via your software manager when there is a new version released. 

Or if you want to update from the terminal you can type: <br>
`flatpak update`