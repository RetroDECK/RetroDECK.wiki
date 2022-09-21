### What is the scope of this project?
> The scope is to bring an easy and fancy emulation environment without the user has to mess up with the emulation settings by separating the emulated games from the rest of your Steam library.

### So can I launch RetroDECK from Steam?
> Yes, you're encouraged to as it relies on Steam Controller configs. However the first boot must be done in Desktop Mode.

### Do I have to uninstall the previous version before installing the newest via terminal?
> Only if you previously not installed from Discover, you can find the instructions [here](https://github.com/XargonWan/RetroDECK/wiki#updating-instructions) and [here](https://github.com/XargonWan/RetroDECK/wiki/Developer-notes#managing-retrodeck-flatpak-file).

### Do you include any games or bioses?
> No, it's illegal in most of the countries.

### Can I contribute to the project?
> Yes, everybody is welcome to contribute in many ways, even if it's not a programmer.
> You can join on the ✨-new-helpers-start-here channel on [Discord](discord.gg/Dz3szYsP8g), and check the [issues](https://github.com/XargonWan/RetroDECK/issues) and [roadmap](https://github.com/XargonWan/RetroDECK/milestones).
> Moreover we even have a [Patreon](https://www.patreon.com/RetroDECK) page.

### Flatpak, what is it?

Retrodeck IS a flatpak so, what is a flatpak?
A flatpak is generated from a manifest, our manifest is this: https://github.com/XargonWan/RetroDECK/blob/main/net.retrodeck.retrodeck.yml
There is a software named flatpak-builder that is reading that manifest and downloads and builds everything that is needed.
This is creating the RetroDECK.flatpak file that can be distributed as a file or be included in the official Flathub repository accessible from Discovery.

**"Whatever happens in a flatpak, stays in a flatpak."**
[Flaptak](https://docs.flatpak.org/en/latest/introduction.html) is like a sandbox, with its own read only filesystem that is different from your computer's filesystem, that's why flatpak is safer than installing something directly in your filesystem, moreover it persists after any SteamOS update.

### Game X is not working / showing black screen
> Some emulators needs bios files, first you can check if you got the [needed ones](https://github.com/XargonWan/RetroDECK/wiki/BIOS).<br/>
Then you can check if your got a bad dump by comparing your hash with the ones of the official lists on the internet, such as [no-intro](https://datomatic.no-intro.org/index.php?page=search&s=64) or even [RetroAchievements](https://retroachievements.org) if your game is supported.<br/>
Moreover please mind that some emulator require very specific roms, please [read here](https://github.com/XargonWan/RetroDECK/wiki/Managing-your-games#special-roms-formats).
If it still not working you are welcome to ask for support on our [Discord Server](discord.gg/Dz3szYsP8g). 

### PS2 games are not working or buggy
> It's a known issue with libretro core but you can use the the standalone pcsx2 emulator to solve this issue.
> Be sure to check that the bios files are in the [correct folder](https://github.com/XargonWan/RetroDECK/wiki/BIOS#pcsx2-standalone-ps2).

### XBOX games are slow
> Unfortunately that's the emulator limit on Steam Deck's hardware.

### The emulation is stuck on 30FPS
> Check your slider on the [...] Steam Deck menu, maybe it's set on 30FPS or you have got some power saving options that are clashing.

### Fastforward is slow
> Same as above: unlimit your FPS

### Will you implement X emulator?
> My goal is to implement and preconfigure a selection of the best emulators for each system up to the switch, if your favorite system is not integrated you can request its integration by opening an [issues](https://github.com/XargonWan/RetroDECK/issues).

### How can I add more themes?
> In the future I wish to include a themes downloader, but for the moment you can put your own themes here: `~/retrodeck/themes`.

### After installing RetroDECK, Discover is not opening or giving me some errors
> This bug is appearing only when installing RetroDECK manually and not from Discover. The discover release is suggested for all the users.
However you can run this to fix it: `flatpak remote-delete retrodeck-origin`

### What is cooker?
> Cooker is a snapshot of the current commits, the action of uploading code to GitHub is called commit.
As you can understand, the code may not be always reviewed and so the cooker it's unstable by its nature, it's just suggested to testers or developer to try bleeding edge function or to contribute.
More info on the pinned post in #💙-i-want-to-help on our [Discord Server](discord.gg/Dz3szYsP8g).
I don't support the cooker user side.

### Why the name cooker?
> That's what is on the pot in this moment. This name was used back in Linux Mandrake and Mandriva for the bleeding edge channel.

### Is there any way to factory reset RetroDECK?
> Yes, open a terminal and run `flatpak run net.retrodeck.retrodeck --help` for all the options.

### What can RetroDECK emulate?
> Basically everything except PS4, PS5, Xbox 360 Xbox One, Xbox S (however first Xbox is supported). I have plan to add even PSVita emulation but it's still experimental.
Some emulators may still not be available yet as I am adding them one by one (like CEMU).

### I configured RetroArch but the configuration was not saved.
> Configuring RetroArch can be dangerous for an unexperienced user, so RetroDECK is set to don't save the RetroArch configuration upon exiting.<br/>
The configuration must be saved willingly by going to: `Main Menu` ->  `Configuration File` -> `Save Current Configuration`.<br/>
If you find some better configurations however, you may contribute by sharing it on the #💙-i-want-to-help channel on our [Discord Server](discord.gg/Dz3szYsP8g) that may be included in the next version.

### Where is my scraped data?
> In `~/retrodeck/downloaded_media`

### Where can I find the logfiles?
> In `~/retrodeck/logs/retrodeck.log`

### Are you related to Emudeck?
> No, the two projects are not releated.

### So what's the difference between RetroDECK and Emudeck?
> RetroDECK is more for the usecase where you got a lot of games and you don't want to flood your Steam library, but instead keep them in a separated yet quickly accessible environment.
>
> Apart of that from the user point of view EmuDeck and RetroDECK may sound similar but technically they're completely different.
Emudeck it's a shell script that it's downloading all the emulators for you from various sources (flathub and appimage mainly) and writing all its data inside your filesystem.
> 
> RetroDECK is a single application that works in a sandbox, that means that is not writing directly in your filesystem except for two folders: `~/retrodeck` and the flatpak default folder `~/.var/net.retrodeck.retrodeck`.
This brings more safety and avoid that other applications will clash together.
In this way you can theoretically install RetroArch or Yuzu from other sources and it will be a completely different application/configuration.
> 
> Moreover RetroDECK is very easy to remove as it not leave unwanted files spread around the filesystem and with a flatpak you're sure that when Valve will update SteamOS3 it will not be ereased as Valve officialy endorse the flatpak distribution.
> 
> In the beginning I was using a similar approach as Emudeck, however I decided to migrate in on the flatpak because I felt it was not safe and unstable.
Moreover it needed root permissions that the user didn't want to give to a random script downloaded from the internet.
However from a flatpak you cannot install another flatpak, so it must be integrated directly in the code and that's why the developement of RetroDECK is slower.
> 
> **TL;DR:** Flatpak is more solid and safe as everything is contained in a sandbox environment so whatever mess you do inside of it is not reflecting into your real system and you are sure that SteamOS3 update will not flush all your configs. Moreover your emulated games are separated from your Steam games.

### Can I install RetroDECK if I have Emudeck already?
> Yes as RetroDECK is completely standalone, however I don´t know how Emudeck manages its roms folder and their structure may be not compatible with RetroDECK.

### Can I add a single game to my Steam Library as I do with Emudeck or Steam Rom Manager?
> Not with RetroDECK, that's not the scope as previosuly mentioned.
However we are open to evaluate any contribution.