# 0.5.0b (Planned - currently in development)

All information is subject to change and not final

## New save folders structure in 0.5.0b

### Why are you changing the save folder structure? 

### How will it work?

### Where will my saves be moved to? 

### Where can I find saves that could not be moved?

### Why could not all saves be moved automatically? 

### How do I move them manually? 

## Major features

> * New save folders structure see above.  
> * New logo made by Pixelguin
> * Ability to log into your RetroAchievements account under the TOOLS menu.
> * Added several free assets/fonts for RetroArch, PPSSPP, XEMU and BlueMSX
> * Added a new DEFAULT Emulator for the PS2: PCSX2-QT (the former PCSX2 default emulator is now called "PCSX2 (Legacy)").
> * Changed the DEFAULT Emulator for the PSX: Swanstation (Libretro) Core
> * Added a new Standalone Emulator for the PSX: Duckstation.
> * New configuration for XEMU (XBOX). 
> * Two new themes added, made by RetroDECKs [anthonycaccese](https://github.com/anthonycaccese):
>
> * New theme 1: [Alekfull-NX-Light](https://github.com/anthonycaccese/alekfull-nx-retropie/tree/retro-deck-esde-1.x-light) for ES-DE <br> (Based on the original Alekfull-NX for Batrocera made by [Fagnerpc](https://github.com/fagnerpc)).
> ![rd-theme-AlekfullNXLight-GamelistView](https://user-images.githubusercontent.com/1454947/193457762-4d997ca3-d77c-4993-81bb-0c1a78f240a1.jpeg) 
> ![rd-theme-AlekfullNXLight-SystemView](https://user-images.githubusercontent.com/1454947/193457765-e56875cd-a34d-4675-8267-56d04d4d1c32.jpeg)
> * New theme 2: [Retrofix-Revisited](https://github.com/anthonycaccese/retrofix-revisited-retropie) for ES-DE <br> (Based on the original Retrofix theme for Batrocera made by [20GotoTen](https://github.com/20GotoTen)). <br>
> ![rd-theme-RetrofixRevisited-GamelistView](https://user-images.githubusercontent.com/1454947/193457594-b803546b-36eb-4e71-9eca-bfee1d81ba36.jpeg) 
> ![rd-theme-RetrofixRevisited-SystemView](https://user-images.githubusercontent.com/1454947/193457596-05dc4316-9f2a-41ae-aa27-9609c680ec5a.jpeg) 

## Updates & minor additions

> * Implemented first steps towards a universal Emulator Configuration Tool in the TOOLS menu.
> * New variables system: now some variables such as game folder location are saved in /var/config/retrodeck/retrodeck.cfg.
> * Updated ES-DE from 1.2.4 to 1.2.6 <br>(Please note that not all the supported emulators in ES-DE are included in RetroDECK at this moment)<br>
> For the full ES-DE patch notes follow these links:<br>
> [1.2.5 Patch Notes](https://gitlab.com/es-de/emulationstation-de/-/blob/master/CHANGELOG.md#version-125)<br>
> [1.2.6 Patch Notes](https://gitlab.com/es-de/emulationstation-de/-/blob/master/CHANGELOG.md#version-126)
> * Updated RetroArch, updated all cores and added new cores from 1.10.2 to 1.11.1<br>
> [1.10.3 Patch Notes](https://www.libretro.com/index.php/retroarch-1-10-3-release/)<br>
> [1.11.1 Patch Notes](https://www.libretro.com/index.php/retroarch-1-11-0-release/)<br>
> * Updated all the standalone emulators to their latest stable releases
> * All included themes updated to their latest version.


## Bugfixes

> * Removed the unavailable emulators from the ES-DE interface to avoid confusion.
> * Solved an issue where Dolphin (Standalone) was not saving in the intended directories.
> * Various smaller bugfixes for a more detailed list check the [issues list](https://github.com/XargonWan/RetroDECK/issues?q=is%3Aissue+milestone%3A0.5.0b+)

## Other
> * Migrated the development of the RetroDECK project to buildstream