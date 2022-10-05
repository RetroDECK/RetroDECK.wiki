## Supported extensions
In order to check which file extensions are supported check the page [Emulators: Folders & File extensions](https://github.com/XargonWan/RetroDECK/wiki/Emulators:-Folders-&-File-extensions)

## Special ROMs formats
Some emulators are working only with specific rips, here is what I gather.

**XEMU**, you must use iso files called xiso (the extensions are usually `.xiso.iso` or `.iso` only)<br/>
**NDS**, needs a decrypted dump<br/>
**3DS**, needs a decrypted dump<br/>

## RetroAchievements
Until we don't implement a proper menu, the RetroAchievements must be enabled from RetroArch:<br/>
`Tools` -> `Start RetroArch` -> `Settings` -> `Achievements`<br/>
Here you have to insert your username and password that you used to register to [RetroAchievements](https://retroachievements.org), then [save your RetroArch config](https://github.com/XargonWan/RetroDECK/wiki/FAQs---Frequently-asked-questions#i-configured-retroarch-but-the-configuration-was-not-saved).<br/><br/>
**NOTE:** not all the games are supported; your game [hash](https://docs.retroachievements.org/FAQ/#what-is-an-ra-hash) must be checked on [RetroAchievements website](https://retroachievements.org).

## Multidisk/file games: Directories interpreted as files
You can put all the game files inside a sub-folder in order to keep you game list clean, these folder will be seen as the game itself from RetroDECK and not as an actual folder, more info [here](https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#directories-interpreted-as-files) on the official ES-DE Documentation. The folder needs to have the corresponding .m3u file and the folder needs to be renamed to the exact filename of the .m3u 

Example on how a structure could be:
```
─── Final Fantasy VII.m3u
    ├── Final Fantasy VII - Disk1.iso
    ├── Final Fantasy VII - Disk2.iso
    ├── Final Fantasy VII - Disk3.iso
    └── Final Fantasy VII.m3u
```
In this case the folder will be viewed as a single game and it will launch `Final Fantasy VII.m3u` so you can easly swap the disks from RetroArch menu.


## SteamDeck compatibility lists
Here is a collection of games that were tested on SteamDeck, not on RetroDECK specifically.
If you find some inconsistences please report them on our `#support` channel on Discord.<br/><br/>
[RPCS3](https://docs.google.com/spreadsheets/d/1EzTcNoKiBaMS4orZrGEOKwMpFOZEFKVSOZjLRJqzEkA/)

