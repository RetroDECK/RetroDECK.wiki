<p float="center">
    <img src="https://github.com/XargonWan/RetroDECK/blob/main/res/logo.png?raw=true" alt="RetroDECK logo" width="400"/>
</p>

Welcome to the **RetroDECK wiki**!

Use the side bar to select the desired topic.

This wiki is currently under contruction.

## RetroDECK is currently in active development and not a full release!
- RetroDECK only supports the Steam Deck with SteamOS as of this moment (you can try to run it on your Linux desktop but the experience may not be satifying).
- RetroDECK is missing some features, emulators and configurations that will be added over time towards the goal of a 1.0 stable release.
- The vision and goal is one application to manage your entire roms library that is: easy to install, secure in a sandbox environment, already configured, works inside SteamOS and easy to use.

## Installation instructions for the Steam Deck
- Put the Steam Deck in desktop mode (Steam button - Power - Switch to Desktop)
- Open the Discover application (depending on what language you use Discover can be namned diffrently).
- Search and install RetroDECK from Discover's search bar
- After the installation is finished, launch RetroDECK from Discover or the program menu (under Games - RetroDECK).
- Follow the first time setup instructions and choose where RetroDECK should create the roms folders (Internal or SDCard).
- Open Steam while still in desktop mode.
- In steam go to Games - "Add non Steam game to My library" and select RetroDECK
- Now you can see RetroDECK in Steam Deck's Gamemode.
- [OPTIONAL] Scrape the Steam Grid RetroDECK logo with [BoilR](https://github.com/PhilipK/BoilR)

## Updating RetroDECK
- Open the Discover application
- Click on the updates tab in the lower right corner of the application
- If there are any updates avaiable it will be shown here.
- Click the update button or update all button.

## Flatpak, what is it?

Retrodeck IS a flatpak so, what is a flatpak?
A flatpak is generated from a manifest, our manifest is this: https://github.com/XargonWan/RetroDECK/blob/main/net.retrodeck.retrodeck.yml
There is a software named flatpak-builder that is reading that manifest and downloads and builds everything that is needed.
This is creating the RetroDECK.flatpak file that can be distributed as a file or be included in the official Flathub repository accessible from Discovery.

### "Whatever happens in a flatpak, stays in a flatpak."
[Flaptak](https://docs.flatpak.org/en/latest/introduction.html) is like a sandbox, with its own read only filesystem that is different from your computer's filesystem, that's why flatpak is safer than installing something directly in your filesystem, moreover it presists after any SteamOS update.