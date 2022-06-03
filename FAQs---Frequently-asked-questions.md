### What is the scope of this project?
> The scope is to bring an easy and fancy emulation environment without the user has to mess up with the emulation settings by separating the emulated games from the rest of your Steam library.

### So can I launch RetroDECK from Steam?
> Yes, you're encouraged to. However the first boot should be done in Desktop Mode.  You can even find the Steam graphics such as logo and banner in `~/.var/app/net.retrodeck.retrodeck/retrodeck/config/steam`

### You said that is user friendly, why I have to install it via terminal and update it manually?
> Because it's still in beta testing, soon RetroDECK will be available on Discover.

### Do I have to uninstall the previous version before installing the newest via terminal?
> Yes, please check [here](https://github.com/XargonWan/RetroDECK/wiki#updating-instructions) and [here](https://github.com/XargonWan/RetroDECK/wiki/Developer-notes#managing-retrodeck-flatpak-file).

### Do you include any games or bioses?
> No, it's illegal in most of the countries.

### Can I contribute to the project?
> Yes, everybody is welcome to contribute in many ways, even if it's not a programmer.

### Game X is not working / showing black screen
> Some emulators needs bios files, first you can check if you got the [needed ones](https://github.com/XargonWan/RetroDECK/wiki/BIOS).<br/>
Then you can check if your got a bad dump by comparing your hash with the ones of the official lists on the internet, suh as [no-intro](https://datomatic.no-intro.org/index.php?page=search&s=64) or even [RetroAchievements](https://retroachievements.org) if your game is supported.<br/>
If it still not working you are welcome to ask for support on our [Discord Server](discord.gg/Dz3szYsP8g). 

### PS2 games are not working or buggy
> It's a known issue with libretro core but you can use the the standalone pcsx2 emulator to solve this issue.

### Some systems like Dolphin, PPSSPP and N64 are showing a small viewport
> That is due to the resolution of the Steam Deck: by default the integer scaling is on, so a system can be scaled by 1x, 2x, 3x and so on, not 1,5x in order to avoid graphics distorsions and weird artifacts.
If the 2x scaling would be off the screen the system automatically lowers it to the previous scale, in this case 1x.
At the moment there is no good solution to this, however is something that is wished to be changed as soon a solution is found.

### The emulation is stuck on 30FPS
> Check your slider , maybe stuck on 30FPS

### Fastforward is slow
> Same as above: unlimit your FPS

### Will you implement X emulator?
> My goal is to implement all the emulators up to the switch, if your favourite system is not integrated you can request its integration

### How can I add more themes?
> In the next builds the folder will be available in a better position, but for the moment you can install new themes by putting them into `~/.var/app/net.retrodeck.retrodeck/config/.emulationstation/themes`.

### After installing RetroDECK, Discover is not opening or giving me some errors
> It's a bug of the Discover version shipped in Steam Deck, I may have found a way to fix it from my side, however it will be availabe in the next version.
Meanwhile you can fun this command to fix it: `flatpak remote-delete retrodeck-origin`

## I cannot select SD Card as roms location in the installer.
> 

### What is cooker?
> Cooker is a snapshot of the current commits, the action of uploading code to GitHub is called commit.
As you can understand, the code may not be always reviewed and so the cooker it's unstable by its nature, it's just suggested to testers or developer to try bleeding edge function or to contribute.
More info on the pinned post in #💙-i-want-to-help on our [Discord Server](discord.gg/Dz3szYsP8g).
I don't support the cooker user side.

### Why the name cooker?
> That's what is on the pot in this moment. This name was used back in Linux Mandrake and Mandriva for the bleeding edge channel.

### Is there any way to factory reset RetroDECK?
> Yes, just delete the lock file with `rm -f ~/retrodeck.lock`

### What can RetroDECK emulate?
> Basically everything except PS4, PS5, Xbox 360 Xbox One, Xbox S (however first Xbox is supported). I have plan to add even PSVita emulation but it's still experimental.
Some emulators may still not be available yet as I am adding them one by one (like CEMU, CITRA and RPCS3).

### My roms on the SD card are not recognized.
> RetroDECK in this moment supports only the default path for the SD Card, that means that the SD Card must be formatted by the Steam Deck and not from other platforms. The sdcard location must be: `/run/media/mmcblk0p1`

### I configured RetroArch but the configuration was not saved.
> Configuring RetroArch can be dangerous for an unexperienced user, so RetroDECK is set to don't save the RetroArch configuration upon exiting.<br/>
The configuration must be saved willingly by going to: `Main Menu` ->  `Configuration File` -> `Save Current Configuration`.<br/>
If you find some better configurations however, you may contribute by sharing it on the #💙-i-want-to-help channel on our [Discord Server](discord.gg/Dz3szYsP8g) that may be included in the next version.

### Where is my scraped data?
> In the next versions will be in `~/retrodeck/.downloaded_media`

### Where can I find the logfiles?
> In the next versions will be in `~/retrodeck/.retrodeck.log`

### Are you related to Emudeck?
> No, the two projects are not releated.

### So what's the difference between RetroDECK and Emudeck?
> From the user point of view EmuDeck and RetroDECK may sound similar but technically they're completely different.
Emudeck it's a shell script that it's downloading all the emulators for you from various sources (flathub and appimage mainly) and writing all its data inside your filesystem.
> 
> RetroDECK it's a single application that works in a sandbox, that means that is not writing directly in your filesystem except for two folders: `~/retrodeck` and the flatpak default folder `~/.var/net.retrodeck.retrodeck`.
This brings more safety and avoid that other applications will clash together.
In this way you can theoretically install RetroArch or Yuzu from other sources and it will be a completely different application/configuration.
> 
> Moreover RetroDECK is very easy to remove as it not leave unwanted files spread around the filesystem and with a flatpak you're sure that when Valve will update SteamOS3 it will not be ereased as Valve officialy endorse the flatpak distribution.
> 
> In the beginning I was using a similar approach as Emudeck, however I decide to migrate in on the flatpak because I felt it was not safe and unstable.
Moreover it needed root permissions that the user didn't want to give to a random script downloaded from the internet.
However from a flatpak you cannot install another flatpak, so it must be integrated directly in the code and that's why the developement of RetroDECK is slower.
> 
> **TL;DR:** Flatpak is more solid and safe as everything is contained in a sandbox environment so whatever mess you do inside of it is not reflecting into your real system and you are sure that SteamOS3 update will not flush all your configs.