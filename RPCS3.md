# RPCS3

## Where to put the games?
PS3 games should be put inside the `retrodeck/roms/ps3/` folder.

## How to make the games show up inside the ES-DE interface?
Usually PS3 games comes as a directory (folder) with a bunch of different files. 

To get the games to show up you need to rename the directory to end with a `.ps3` file extension.

_Example:_

You have folder dump of the a game called Hockey World, the directory is called `hockeyworld`. 

To get the it to show up you need to rename and add `.ps3` in the end of the directory name.

The folder `hockeyworld` becomes `hockeyworld.ps3` and the game will show up.


## How to install DLC or patches for directory based games?
**NOTE:** On the Steam Deck this might be easier to do in Desktop Mode.

In case you wish to install some DLC, patch or digital game you can do that trough the emulator itself.
You can do so inside the RPCS3 interface. 

1. Open RPCS3 `RetroDECK Configurator -> Emulator Options -> RPCS3`.
2. In the RPCS3 interface navigate to `File -> Install Packages/Raps/Edats`.
3. In the file browser navigate and select the file you want to install.
4. The file will be installed inside the games folder on the RPCS3 hard drive under 
  `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` where `GAMEID` is unique for each game [PS3GAMEID-List](https://www.gametdb.com/PS3/List).




Select the contents that you want to install trough the file browser.


However this entry will not appear in RetroDECK as it's not inside the PS3 folder and it's not even named `.ps3`.
In order to show your game in RetroDECK follow these steps:
- move the `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` inside `retrodeck/roms/ps3`
- rename the `GAMEID` folder into `Game Name.ps3` as explained before.
- after RetroDECK is restarted the game is there to be scraped or played.

## Installing a digital content for a non-digital (disk) game
You can use the same method to install DLC or Patches for the disk games, in this case the installed file can be safely put inside the game folder and overwrite what's inside.
Let's say that I want to install the Royal DLC for Persona 5 (sorry Royal will never happen on PS3 :P):
- I already have my `retrodeck/roms/ps3/Persona 5.ps3` folder
- then I install `Persona 5 Royal DLC.pkg` and the folder `retrodeck/bios/rpcs3/dev_hdd0/game/BLUS31604` is created
- I can move the contents of `retrodeck/bios/rpcs3/dev_hdd0/game/BLUS31604` inside `retrodeck/roms/ps3/Persona 5.ps3` and overwrite the data safely
- Now I can remove the empty folder `retrodeck/bios/rpcs3/dev_hdd0/game/BLUS31604`
In this way the DLC/Patch is correctly part of the game like it was on alrady inside the original game disk.

We plan to automate this procedure in the future, but for the moment this should be done manually.