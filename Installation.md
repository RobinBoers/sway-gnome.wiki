
## Install on Ubuntu 19.10

For now you have to install dependencies manually: 

    sudo apt install brightnessctl network-manager-gnome pulseaudio-utils playerctl xdg-desktop-portal swayidle swaylock redshift policykit-1-gnome mako kanshi gnome-keyring gnome-session-bin gnome-settings-daemon-common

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

From there you can clone this repo and then copy the contents of `systemd/user` to `$HOME/.config/systemd/user `and adjust them for your personal needs.

    git clone https://github.com/Drakulix/sway-gnome.git
    cd gnome-sway
    sudo make install

## Install on Arch Linux

There is an PKGBUILD available on the pkgbuild branch of [RobinBoers/sway-gnome](https://github.com/RobinBoers/sway-gnome).