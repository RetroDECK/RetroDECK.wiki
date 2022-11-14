For a more detailed list please check the reported issues on github: [RetroDECK issues](https://github.com/XargonWan/RetroDECK/issues)

## Not yet officially implemented in RetroDECK
Some of these features can be configured by the users manually but work is being done to implement across the board over time. 

**Missing features:**

* Easy mod support
* DLC management  
* Per game updates
* Shaders in RetroArch
* Custom borders
* Saving persistent custom configurations (Right now RetroDECK will default the configuration each update)
* Cloud saves
* Netplay
* External controller support *
* External display resolution support
* Some Emulators are missing

( * External controller support "semi works" in some emulators if you have docked the Steam Deck and pair a Bluetooth controller inside the Steam Gamemode GUI. Not all hotkey combinations will work how ever!)

## Emulator issues

### Shaders & Performance issues
Some emulators such as: MelonDS, Citra, Yuzu and RPCS3 cannot generate sharers in certain scenarios. This leads to a shuttering performance on certain games. 
This issue know and it is being worked on.

### PCSX2-QT
* No auto saving on quitting the game and no auto loading on game launch (load/save state works).
* Retro Achievements are not available yet.

### Amstrad PCP (caprice32_libretro)
* Keyboard must be called with SELECT + X and managed by touchscreen only
* Controller support is not mature for this emulator core in Libretro

### RPCS3, Yuzu, XEMU, XENIA are in active development and needs BIOS/Firmware to run
These emulators are not yet classifiable as stable so the performance and features may varies often. They also cannot be pre-configured as they needs various copyrighted files, manual action is required. Please check [[BIOS and Firmware]]