# Budgie/Cinnamon/KDE/LxQt/XFCE

Works out of the box. If it does not work, please [create an issue](https://github.com/slgobinath/SafeEyes/issues), and add details about your system.

# MATE
While Safe Eyes tray icon works out of the box in Ubuntu MATE (thanks to Ayatana indicators), it may not work outside Ubuntu MATE.

There are two options.
1. Use Ayatana Indicator plugin: Install `ayatana-indicator-application`, which is available in Debian based systems as well as the [AUR](https://aur.archlinux.org/packages/ayatana-indicator-application). Add "Indicator Applet Complete" to the panel, and remove the existing indicator applet from the panel. Reboot.
2. If you don't want to install the Ayatana indicator, use `snixembed`, which acts as a bridge between the new status notifier and the legacy tray icon system. [Here is how to](https://github.com/slgobinath/SafeEyes/wiki/How-to-install-backend-for-Safe-Eyes-tray-icon#installation-of-snixembed) install snixembed.


# GNOME

If you are using GNOME, install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension, and Safe Eyes should work immediately afterward.

# LXDE/Pixel Desktop/Openbox/other WMs

You will have to install [snixembed](https://git.sr.ht/~steef/snixembed). 

## Installation of snixembed

### Debian/Raspberry Pi OS/Ubuntu/Mint

To do that in debian based systems (e.g. Raspberry Pi OS), run the following command (as a normal user, without `sudo` - it will automatically ask for your password). It will install snixembed, and add it to startup applications.
```
wget https://gist.githubusercontent.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df/raw/setup-snixembed-debian.sh && sudo bash setup-snixembed-debian.sh
```

Now reboot, and Safe Eyes should work!

### Arch/Gentoo/Void

These operating systems already have a packaged version. Please use your package manager.

[![Packaging status](https://repology.org/badge/vertical-allrepos/snixembed.svg)](https://repology.org/project/snixembed/versions)


You will have to add `snixembed --fork` to startup applications (see [this](https://gist.github.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df#file-setup-snixembed-debian-sh-L18) for how to).

Finally, reboot, and Safe Eyes should work.

### Other operating systems

Here is how to [compile](https://git.sr.ht/~steef/snixembed#building-and-installing) and install from source. Finally add `snixembed --fork` to startup applications, and reboot.

# Elementary OS/Pantheon

According to [this](https://github.com/orgs/elementary/discussions/413), Pantheon does not currently support a system tray out of the box. You will have to use [Wingpanel Comminity Indicators](https://github.com/MvBonin/wingpanel-community-indicators/)

Enter the following commands one by one to download and install it, and add it to startup applications.
```
wget https://github.com/MvBonin/wingpanel-community-indicators/releases/download/2.0.10/com.github.mvbonin.wingpanel-community-indicators_2.0.10_amd64.deb
sudo apt install ./com.github.mvbonin.wingpanel-community-indicators_2.0.10_amd64.deb
mkdir -p ~/.config/autostart
cp /etc/xdg/autostart/indicator-application.desktop ~/.config/autostart/
sed -i 's/^OnlyShowIn.*/OnlyShowIn=Unity;GNOME;Pantheon;/' ~/.config/autostart/indicator-application.desktop
```

Reboot, and Safe Eyes should work!

----

# Still did not work?

Please [create an issue](https://github.com/slgobinath/SafeEyes/issues), and add details about your system, and what you have tried.