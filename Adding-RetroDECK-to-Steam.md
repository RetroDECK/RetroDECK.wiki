# Adding RetroDECK to Steam

What follows are two ways to add RetroDECK to Steam and what settings you need to enable after you added it. 

## With BoilR (Recommended) 

If you don't have BoilR you can just install it from Flathub.

1. Open BoilR
2. 

## Steam - Standard installation 

## Steam - Flatpak version extras

### Prerequisites 

To make a flatpak launch other flatpaks it needs a special permission that opens up the sandbox more called `org.freedesktop.Flatpak`.
You can add it from the software Flatseal or directly from the terminal.

**With Flatseal (Recommended):**

If you don't have Flatseal you can just install it from Flathub

1. Open Flatseal
2. Click on Steam
3. Scroll down to the section called `Session Bus`
4. Press the `+` sign
5. Paste in `org.freedesktop.Flatpak`
6. Launch Steam

**From Terminal:**
`flatpak --user override --talk-name=org.freedesktop.Flatpak com.valvesoftware.Steam`

### Adding RetroDECK to Steam Flatpak

In the RetroDECK Entry in Steam Flatpak set it up like this:

**Target:**
`/usr/bin/flatpak-spawn`

**Launch options:**
`--host flatpak run --branch=stable --arch=x86_64 net.retrodeck.retrodeck`