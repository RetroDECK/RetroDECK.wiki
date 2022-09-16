<p float="center">
    <img src="https://github.com/XargonWan/RetroDECK/blob/main/res/logo.png?raw=true" alt="RetroDECK logo" width="400"/>
</p>

Welcome to the **RetroDECK wiki**!

Use the side bar to select the desired topic.

This wiki is currently under contruction.

## Installation instructions
- Open Discover
- Search and install RetroDECK
- Launch it from Desktop Mode and follow the first setup (first time only)
- Add it to Steam
- [OPTIONAL] Scrape the Steam Grid with [BoilR](https://github.com/PhilipK/BoilR)

## Updating RetroDECK
- Open Discover
- Select RetroDECK and click the update button

## Story
But let's take a step back. How RetroDECK was born?

RetroDECK was born on March 4th 2022 in Kyoto, Japan, with the name of [351EDECK](https://imgur.com/a/tGC9ZGO) because I am also one of the founding members of 351ELEC, now [AmberELEC](https://amberelec.org/).<br>
What I wanted to do was to "port" 351ELEC to the Steam Deck, but instead of doing a custom firmware to flash, doing it as an application that could be launched from Steam.<br>
Eventually, after talking to the other team members, we decided that we didn't want to support another platform such as Steam Deck, so I decided to continue the project on my own, renaming it to RetroDECK.<br>

Back then I had many options on how to create 351EDECK, such as a bash script, appimage and flatpak.<br>
In the beginning I opted for a simple shell script, in fact RetroDECK/351EDECK v0.1a existed as a mere shell script.<br>
However I had bad feedbacks from the community because someone was feeling unsafe to give my script the root privileges so evaluating the Steam Deck use case I felt like it was not the right direction to take, the people was not feeling comfortable to give the sudo to a random script downloaded from the internet, so they asked to packetize it in some way.<br>

Valve suggests the flatpak technology to port the applications on Steam Deck so, I decided to follow their guidelines, and I created the RetroDECK that you know today, starting from a Manjaro virtual machine as a development environment because I didn't have a Steam Deck yet.<br>

-Xargon

## Flatpak, what is it?

Retrodeck IS a flatpak so, what is a flatpak?
A flatpak is generated from a manifest, our manifest is this: https://github.com/XargonWan/RetroDECK/blob/main/net.retrodeck.retrodeck.yml
There is a software named flatpak-builder that is reading that manifest and downloads and builds everything that is needed.
This is creating the RetroDECK.flatpak file that can be distributed as a file or be included in the official Flathub repository accessible from Discovery.

### "Whatever happens in a flatpak, stays in a flatpak."
[Flaptak](https://docs.flatpak.org/en/latest/introduction.html) is like a sandbox, with its own read only filesystem that is different from your computer's filesystem, that's why flatpak is safer than installing something directly in your filesystem, moreover it presists after any SteamOS update.