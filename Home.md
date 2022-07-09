<p float="center">
    <img src="https://github.com/XargonWan/RetroDECK/blob/main/res/logo.png?raw=true" alt="RetroDECK logo" width="400"/>
</p>

Welcome to the **RetroDECK wiki**!

Use the side bar to select the desired topic.

This wiki is currently under contruction.

## Installation instructions
- Open Discover
- Search for RetroDECK
- Install RetroDECK
- Launch it from Desktop Mode and follow the first setup (first time only)
- Add it to Steam
- [OPTIONAL] Scrape the Steam Grid with [BoilR](https://github.com/PhilipK/BoilR)

## Manual installation instructions
This method is usually for the beta/cooker testers:
- Download the RetroDECK.flatpak from the [release page](https://github.com/XargonWan/RetroDECK/releases)
- Double open the flatpack file (double click on it)
- Press Install

If this doesn´t work:
- cd into your download location
- `flatpak install RetroDECK.flatpak`
- Run it from the start menu or, alternatively, from the terminal by typing `flatpak run net.retrodeck.retrodeck`
- Then the first setup will guide you in the first steps, **please read all the messages carefully** as the rom directory must not be edited in EmulationStation

## Updating instructions
- uninstall the previous version with `flatpak uninstall net.retrodeck.retrodeck`
- follow installation instructions
- [OPTIONAL] In case of issues it's suggested to remove `~/retrodeck/.lock` and `~/.var/app/net.retrodeck.retrodeck`, but this will reset the application configs, please backup your data.
NOTE: this will not be needed after `0.4.0b` version that will be releasing soon.