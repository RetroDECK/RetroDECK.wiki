# RPCS3

## Where to put the games?
PS3 games comes either as a Blu-ray rip directory (folder) with a bunch of different files or a digital PSN title that needs to be installed (see guide on this page). 

PS3 games should be put inside the `retrodeck/roms/ps3/` directory.

## How to Blu-ray rip directories show up inside the ES-DE interface?
To get the games to show up you need to rename the directory to end with a `.ps3` file extension.

_Example:_

You have folder dump of the a game Blu-ray PlayStation 3 game called Hockey World, the directory is called `Hockey World`. 

To get the it to show up you need to rename and add `.ps3` in the end of the directory name.

The folder `Hockey World` becomes `Hockey World.ps3` and the game will show up.


## How to install DLC or patches on disc based games?
**NOTE:** On the Steam Deck this might be easier to do in Desktop Mode.

In case you wish to install some DLC or patch you can do that trough the emulator itself.
You can do so inside the RPCS3 interface. 

1. Open RPCS3 `RetroDECK Configurator -> Emulator Options -> RPCS3`.
2. In the RPCS3 interface navigate to `File -> Install Packages/Raps/Edats`.
3. In the file browser navigate and select the file you want to install.
4. The file will be installed inside the a new game folder on the RPCS3 hard drive under 
  `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` where `GAMEID` is unique for each game [PS3GAMEID-List](https://www.gametdb.com/PS3/List).
5. The patches or dlc should now be installed and in the GAMEID folder. 
6. Move the content of the GAMEID folder into the games folder inside the `retrodeck/roms/ps3/GAMENAME.ps3` directory and overwrite & replace the files.

_Example:_

The game `Hockey World.ps3` inside the `retrodeck/roms/ps3/` has some DLC & and a patch you want to install. 

You follow the above guide.

It install several files inside the and a newly created directory called `retrodeck/bios/rpcs3/dev_hdd0/game/BLUHOCKEY1234`.

You open up the folder `retrodeck/bios/rpcs3/dev_hdd0/game/BLUHOCKEY1234` and copy all of it's content and paste it into `retrodeck/roms/ps3/Hockey World.ps3` directory and replace the files.

8. You can now remove the `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` folder as the files have been moved.
9. The game can be launched inside the ES-DE interface with patches and DLC installed.


## How to install digital PSN titles? 
**NOTE:** On the Steam Deck this might be easier to do in Desktop Mode.

In case you wish to install some DLC or patch you can do that trough the emulator itself.
You can do so inside the RPCS3 interface. 

1. Open RPCS3 `RetroDECK Configurator -> Emulator Options -> RPCS3`.
2. In the RPCS3 interface navigate to `File -> Install Packages/Raps/Edats`.
3. In the file browser navigate and select the file you want to install.
4. The file will be installed inside the games folder on the RPCS3 hard drive under 
  `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` where `GAMEID` is unique for each game [PS3GAMEID-List](https://www.gametdb.com/PS3/List).
5. Install any patches or DLC for the game by repeating step .2 and .3 for each file.
6. After the game is ready move the digital games directory from `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` to `retrodeck/roms/ps3`
7. Rename the directory to the name of the game and add the .ps3 file extension to the end of the directory (see guide on top).

_Example:_

Directory with gameID `123456` was moved from `retrodeck/bios/rpcs3/dev_hdd0/game/GAMEID` to `retrodeck/roms/ps3`.
The directory `123456` is renamed to `Hockey World 2 -PSN.ps3`.

8. The game should now show up and be playable inside the ES-DE interface. 