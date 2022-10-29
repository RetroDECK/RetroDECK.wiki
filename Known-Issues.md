For a more detailed list please check the reported issues on github: [RetroDECK issues](https://github.com/XargonWan/RetroDECK/issues)

## Not yet officially implemented in RetroDECK
Some of these features can be configured by the users manually but work is being done to implement across the board over time. 

**Missing features:**

* Easy mod support
* DLC management  
* Per game updates
* Shaders in RetroArch
* Custom borders
* Saving custom configurations 
* Cloud saves
* Netplay
* External controller support *
* External display resolution support
* Some Emulators are missing

( * External controller support "semi works" if you have docked the Steam Deck and pair a Bluetooth controller inside the Steam Gamemode GUI)

## Emulator issues

### Shaders & Performance issues
Some emulators such as: MelonDS, Citra, Yuzu and RPCS3 cannot generate sharers in certain scenarios. This leads to a shuttering performance on certain games. 
This issue know and it is being worked on.

### PCSX2-QT
* Not auto saving after quitting, however the normal save and load state feature is working correctly.
* No auto loading on game launch
* Retro Achievements are not available yet.

### Amstrad PCP (caprice32_libretro)
* Keyboard must be called with SELECT + X and managed by touchscreen only
* Controller support is not mature for this emulator core in Libretro

### RPCS3, Yuzu, XEMU, XENIA are in active development and needs BIOS/Firmware to run
These emulators are not yet classifiable as stable so the performance and features may varies often. They also cannot be pre-configured as they needs various copyrighted files, manual action is required. Please check [[BIOS and Firmware]]