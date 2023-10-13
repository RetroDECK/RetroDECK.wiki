# Adding RetroDECK to Steam

## Steam Flatpak

Session bus add to Steam
org.freedesktop.Flatpak

Or from Terminal:
flatpak --user override --talk-name=org.freedesktop.Flatpak com.valvesoftware.Steam

In the RetroDECK Entry in Steam Flatpak set it up like this:

Target:
/usr/bin/flatpak-spawn

Launch options:
--host flatpak run --branch=stable --arch=x86_64 net.retrodeck.retrodeck