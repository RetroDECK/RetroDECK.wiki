# General information 

[I see SA refereed in documentation about emulators what does it mean?](https://github.com/XargonWan/RetroDECK/wiki/FAQs%3A-Frequently-asked-questions#i-see-sa-refereed-in-documentation-about-emulators-what-does-it-mean)
## Different controller layouts in games

### Xbox layout - Steam Deck 
The Steam Deck uses the Xbox button layout as it's physical buttons.

**Steam Deck/Xbox button layout:**<br>

| Button Placement  | Button |
| :---              | :---:  |
| Top               |  `Y`   |
| Left              |  `X`   |
| Right             |  `B`   |
| Bottom            |  `A`   |

### Nintendo Layout
Nintendo systems uses the Nintendo layout in game where both the Y-X and A-B buttons have switched places with each other from the Steam Decks physical button layout. You can enable a mode that switches the Y-X and A-B buttons for supported Emulators inside the `RetroDECK Configurator`. 

<br>

**Nintendo - button layout:**<br>
| Button Placement  | Button |
| :---              | :---:  |
| Top               |  `X`   |
| Left              |  `Y`   |
| Right             |  `A`   |
| Bottom            |  `B`   |


**Example:**<br>
So if you are emulating a Nintendo game that calls for the button A to be pressed it corresponds to the right button on the Steam Deck so button B.


### Sony PlayStation Layout
The Sony PlayStation uses it's icon glyphs to represent it's buttons.

**Sony PlayStation - button layout:**<br>
| Button Placement  | Button      |
| :---              | :---:       |
| Top               |  `Triangle` |
| Left              |  `Square`   |
| Right             |  `Circle`   |
| Bottom            |  `Cross`    |

**Example:**<br>
So if you are emulating a PlayStation game that calls for the button Triangle to be pressed it corresponds to the top button on the Steam Deck so button Y.

## Steam Deck Controller Guide - A Visual Introduction
If you are looking for a general guide on how to use the Steam Deck controls beyond RetroDECK please check this steam community guide:<br>
[Steam Deck Controller Guide - A Visual Introduction](https://steamcommunity.com/sharedfiles/filedetails/?id=2804823261)

# Hotkey Information
Be sure to have the `RetroDECK: Official Controller Layout` installed.

If you are unsure how to install the controller layout please check Step 3 on the guide at the wiki page. <br>[[Steam Deck: Installation and updates]]

## Everything is customizable
You are free to rebind the keys as you see fit in the RetroDECK: Official Layout profile and make your own to better suit your needs. <br>
But if you rebind the keys inside RetroDECK there can be a risk that an upcoming update will revert your changes if the emulators made changes to the keybindings for the hotkeys. <br>
Also note that if you break your controller profile with your tinkering please revert the RetroDECK's official profile. 

# RetroDECK Hotkeys:

Not all Emulators has full support of all the hotkeys and some are even missing hotkey support. 
Our plan is to map as much as we can into the RetroDECK Hotkey System below. We are also patching in Emulator Hotkeys`RetroDECK Framework` (if possible) to be compatible with the system. 


## Global Hotkeys: Button Combos
The global hotkeys are activated by pressing the hotkey button and holding it while pressing the corresponding other button input.
What follows is a list of hotkeys: 

`Command` Shows what the hotkey does. <br>
`Button / Combination` Shows the input you need to make to trigger the command. <br>
`Keyboard Command` Shows what is being sent to the emulator. <br>

**NOTE:**
The `HK` button on the Steam Deck is either one of `L4` or `R4` depending on what is closest for the button combo you are trying to press, both trigger the same functions.

| Command                 | Button / Combination     | Keyboard Command      |     
| :---                    | :---:                    | :---:                 |     
| Pause / Resume          |   `HK + A`          |   `CTRL + P`          |    
| Take Screenshot         |   `HK + B`          |   `CTRL + X`          |
| Fullscreen Toggle *     |   `HK + X`          |   `CTRL + ENTER`      |
| Fullscreen Off *        |   `HK + Y`          |   `CTRL + O`          |
| Previous State Slot     |  `HK + Left`        |   `CTRL + J`          |         
| Next State Slot         |  `HK + Right`       |   `CTRL + K`          |
| Load State              |  `HK + L1`          |   `CTRL + A`          |
| Save State              |  `HK + R1`          |   `CTRL + S`          |
| Rewind                  |  `HK + L2`          |   `CTRL + -`          |
| Fast forward            |  `HK + R2`          |   `CTRL + +`          |
| Swap Screens **         |  `HK + L3`          |   `CTRL + TAB`        |
| Open Menu               |  `HK + Select`      |   `CTRL + M`          |
| Exit Emulator           |  `HK + Start`       |   `CTRL + ESC`        |
| Escape ***              |  `HK + R3`          |   `ESC`               |


_* Some Emulators have a Fullscreen toggle while others have separate inputs.<br>_

_** Swap Screens in dual screen emulators._

_*** Sends the Keyboard Button Escape (could be useful for emulators that don't support hotkeys)._

### RetroArch: Additional Hotkeys

These hotkeys also work for RetroArch and are built in.

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Open Menu               |  `L3 + R3`               |
| Exit Emulator           |  `START + SELECT`        |


# Steam Deck - Radial Menu System

What follows is a breakdown of the Radial System that you access on the `Left Touchpad`. 

## Main Menu


## Quick - Menu

## State - Menu

## Speed / Frames - Menu

## Display / Graphics - Menu

## General Hotkeys - Menu

## Steam Deck - Menu

## Emulators Specific: Features - Menu

The `Emulators Specific: Features - Menu` opens up several system specific sub-menus. 

### Switch Menu

### MAME Menu

### RetroArch Menu

### Gamecube / Wii Menu

### DS - Menu

### 3DS - Menu

# Legacy - RetroDECK Hotkeys pre 0.7b

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| RetroArch Menu          |  `L3+R3`  or `SELECT+Y`  |
| Quit Game               |  `START + SELECT`        |
| Pause Emulation         |  `Select + B`              |
| Take Screenshot         |  `Select + A`              |
| Select Save State Slot +|  `Select + D-Pad UP`      |
| Select Save State Slot -|  `Select + D-Pad Down`    |
| Load State              |  `Select + L1`            |
| Save State              |  `Select + R1`            |
| Rewind Emulation*       |  `Select + L2`            |
| Fast forward Emulation* |  `Select + R2`            |

`*` Fast forwarding and rewind must be enabled inside RetroDeck firstly inside the Tools menu.

## MelonDS

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Fast forward Emulation* |  `R2 or R4`                    |
| Swap screen layout      |  `L3 or R5`                    |
| Pause/Resume            |  `R3 or L4`                    |


## CITRA (SA)

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Load State              |  `L4`                    |
| Save State              |  `R4`                    |
| Citra Main Menu         |  `R5`                    |
| Swap Screens            |  `L5`                    |

**NOTE:** in order to quit CITRA just exit from the menu.

## YUZU

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Pause/Resume            |  `R4 + A`                |
| Load Amiibo             |  `R4 + X`                |
| Docked/Undocked Mode    |  `R4 + Y`                |
| Yuzu Main Menu          |  `R4 + B`                |
| Exit Yuzu               |  `R4 + Select`           |
| Take Screenshot         |  `R4`                    |
| Home                    |  `L4`                    |


## Ryujinx
Please note!
Unfortunately Ryujinx doesn't support the full hotkey customization yet. These are the default hotkeys as of now:

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Vsync Toggle            |  `F1`                    |
| Sound Mute/Unmute       |  `F2`                    |
| Show UI                 |  `F4`                    |
| Pause/Resume            |  `F5`                    |
| Screenshot              |  `F8`                    |
| Fulscreen Toggle        |  `F11` or `Alt+Enter`    |


## DOLPHIN (SA)

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Take Screenshot         |  `Select + A`            |
| Load State              |  `Select + L2`           |
| Save State              |  `Select + R2`           |
| Fastforward             |  `Select + R4`           |
| Slowdown                |  `Select + L4`           |
| Exit Dolphin            |  `Select + Start`        |


## PPSSPPSDL (SA)

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Fastforward             |  `R2`                    |
| Rewind                  |  `L2`                    |
| Pause/Resume            |  `R4`                    |
| Take Screenshot         |  `L4`                    |
| Load State              |  `L5`                    |
| Save State              |  `R5`                    |


## Duckstation (SA)

| Command                 | Button / Combination     |
| :---                    | :---:                    |
| Fastforward             |  `R4`                    |
| Rewind                  |  `L4`                    |
| Load State              |  `L5`                    |
| Save State              |  `R5`                    |