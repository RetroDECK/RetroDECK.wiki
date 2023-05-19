# Yuzu

# Where to put the games?
Switch games should be put into the `retrodeck/roms/switch/` directory.<br>
The games can come in many different formats: `XCI` `NSP` `NCA` `NSO` `NRO`. 


# Where do I put the BIOS files?
Yuzu needs the key files `prod.keys`, `title.keys` and the firmware files in the following directories:   
  
**Yuzu keys:** `~/retrodeck/bios/switch/keys`   

**Yuzu firmware:** `~/retrodeck/bios/switch/registered`

The directory tree should look like this example:
```
~/retrodeck/bios/switch
├── keys
│   ├── prod.keys
│   └── title.keys
└── registered
    ├── 02259fd41066eddbc64e0fdd217d9d2f.nca
    ├── 02582a2cd46cc226ce72c8a52504cd97.nca
    ├── 02b1dd519a6df4de1b11871851d328a1.nca
    ├── other 217 files...
    └── fd0d23003ea5602c24ac4e41101c16fd.nca
```

You can find a complete guide in the [Yuzu official wiki](https://yuzu-emu.org/help/quickstart/#downloading-and-installing-yuzu) on how to extract the BIOS from your Switch.

## How do I install DLC and Updates? 

**Requirements:** Patch or DLC files <br>
 
**NOTE:** On the Steam Deck has to be done in Desktop Mode. 

1. Extract any patch or dlc files from compressed `.zip` or any other format to the true files.
2. Open up Yuzu inside `RetroDECK Configurator` by pressing `Open Emulator` - `Yuzu`. 
3. Press `File` - `Install Files to NAND`
4. Find a DLC or Patch file from the file browser and press `Open`
5. This will install the DLC or Patch file into the games NAND folder inside of Yuzu. 
6. Repeat step 2 to 3 for every file you need to install. 
7. Quit Yuzu
8. Start up RetroDECK and select the game you want to play. <br>
**NOTE:** On the Steam Deck go into GameMode first, then launch RetroDECK.

## How do I add mods?

**Requirements:** Mod files <br>

**NOTE:** On the Steam Deck this has to be done in Desktop Mode. 

There are two ways of adding mods into Yuzu

### From Yuzu directly 
1. Extract any mod files from compressed `.zip` or any other format to folders.
2. Open up Yuzu inside `RetroDECK Configurator` by pressing `Open Emulator` - `Yuzu`. 
3. Right click on the game you want to add mods into.
4. Click on `Open Mod Data Destination`.
5. Paste the mod folders inside that directory. 
6. Right clicking on the game and selecting `Properties`. 
7. Enable the mods you want to enable by pressing the checkboxes in the `Add-Ons` tab and press OK.
8. Quit Yuzu
9. Start up RetroDECK and select the game you want to play with mods. <br>
**NOTE:** On the Steam Deck go into GameMode first, then launch RetroDECK.

### From the mods/yuzu folder
**NOTE:** `TITLEID` is different for every game. If you are unsure what folder is the right one it's easier to do the method above instead. 

1. Extract any mod files from compressed `.zip` or any other format into folders.
2. Go into `~/retrodeck/mods/yuzu/` and file the right folder for the game you want to add mods to. The folders are all named by `TITLEID`.
3. Move those folders into `~/retrodeck/mods/yuzu/<TITLEID>`
4. Open up Yuzu inside `RetroDECK Configurator` by pressing `Open Emulator` - `Yuzu`. 
5. Right clicking on the game and selecting `Properties`. 
6. Enable the mods you want to enable by pressing the checkboxes in the `Add-Ons` tab and press OK.
7. Quit Yuzu
8. Start up RetroDECK and select the game you want to play with mods. <br>
**NOTE:** On the Steam Deck go into GameMode first, then launch RetroDECK.
