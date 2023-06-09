## Install on Arch Linux

There is an PKGBUILD available on [RobinBoers/sway-gnome](https://github.com/RobinBoers/sway-gnome).

    git clone https://github.com/RobinBoers/sway-gnome.git
    cd gnome-sway
    makepkg -is

## Install on Ubuntu 19.10

> Warning:  
> These instructions are outdated, and since I'm not on Ubuntu, I won't be checking or updating them.

### Dependencies

You need to manually install these dependencies first:

-   brightnessctl - support keybindings for screen brightness control
-   network-manager-gnome - Network Manager control applet
-   pulseaudio-utils - support keybindings for volume control
-   playerctl - support binding media keys
-   xdg-desktop-portal - desktop integration for Flatpak and Snap
-   swayidle - for idle management
-   swaylock - for screen lock
-   policykit-1-gnome - privilege management
-   mako - lightweight Wayland notification daemon
-   [kanshi](https://github.com/emersion/kanshi) - Dynamic display configuration for Wayland
-   gnome-keyring - manage SSH keys, PKCS11 and other secrets
-   gnome-session-bin - the gnome session binary itself
-   gnome-settings-daemon-common - provides GNOME settings services.

For now you have to install dependencies manually: 

    sudo apt install brightnessctl network-manager-gnome pulseaudio-utils playerctl xdg-desktop-portal swayidle swaylock policykit-1-gnome mako kanshi gnome-keyring gnome-session-bin gnome-settings-daemon-common

`mako` and `kanshi` are in the process of being packaged for Debian and will make their way to Ubuntu. Until then you can download the source of the Debian mako package repo for it and install it yourself.


    git clone https://salsa.debian.org/swaywm-team/mako.git
    cd mako
    sudo apt install devscripts
    sudo apt-get build-dep .
    debuild -b -uc -us
    sudo dpkg -i ../mako*.deb
    cd ..

Kanshi can be installed on Ubuntu in a similar way, but the packaging details are in a different repo than the source files, so both need to be dwnloaded and combined first:

    git clone https://github.com/emersion/kanshi.git kanshi
    git clone https://salsa.debian.org/bisco-guest/kanshi.git kanshi-debian
    cp -r kanshi-debian/debian kanshi/
    cd kanshi
    debuild -b -uc -us
    sudo dpkg -i ../kanshi*deb
    cd ../

(If you are looking for other sway-related packages that are not yet available for Debian or Ubuntu, you might also check there for other packages there that may be installable the same way: https://salsa.debian.org/swaywm-team )

### Installing

From there you can clone this repo and then install:

    git clone https://github.com/RobinBoers/sway-gnome.git
    cd gnome-sway
    sudo make install
