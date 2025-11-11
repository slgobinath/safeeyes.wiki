# Budgie/Cinnamon/KDE/LxQt/XFCE/Sway

Works out of the box. If it does not work, please [create an issue](https://github.com/slgobinath/SafeEyes/issues), and add details about your system.

# GNOME

If you are using GNOME, install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension and activate it, and Safe Eyes should work immediately afterward. This extension is preinstalled in Ubuntu, where the tray icon works out of the box.

In Fedora, you can install (a version compatible with your GNOME version) with
```
sudo dnf install gnome-shell-extension-appindicator
```
In other DEs, install the extension manually.

Don't forget to activate it in GNOME's [Extensions](https://apps.gnome.org/Extensions/) app after installing.

# LXDE/Pixel Desktop/Openbox/i3/other WMs

You will have to install `snixembed`. [Here is how to](https://github.com/slgobinath/SafeEyes/wiki/How-to-install-backend-for-Safe-Eyes-tray-icon#installation-of-snixembed).

Note: In `i3`, some distros add out-of-box support for the tray icon backend we are using. If it does not work, you will have to install snixembed. 

# Pantheon (Elementary OS)

This method was tested in Elementary OS 7.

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

# MATE
While Safe Eyes tray icon works out of the box in Ubuntu MATE (thanks to Ayatana indicators), it may not work outside Ubuntu MATE.

There are two options.
1. Use `snixembed`, which acts as a bridge between the new status notifier and the legacy tray icon system. [Here is how to](https://github.com/slgobinath/SafeEyes/wiki/How-to-install-backend-for-Safe-Eyes-tray-icon#installation-of-snixembed) install snixembed.
2. Alternatively, install the [Ayatana Indicator plugin](https://forums.linuxmint.com/viewtopic.php?t=380509) used in Ubuntu MATE. Reboot.

---

# Installation of snixembed

### Debian/Ubuntu/Mint/Raspberry Pi OS

To install it in debian based systems (e.g. Raspberry Pi OS), run the following command (as a normal user, without `sudo` - it will automatically ask for your password). It will install snixembed, and will automatically add it to startup applications.
```
wget https://gist.githubusercontent.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df/raw/setup-snixembed-debian.sh && sudo bash setup-snixembed-debian.sh
```

Now reboot, and Safe Eyes should work!

In case you are curious to know what the above command does, [here](https://gist.github.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df/) is the installation script it executes.

### Arch/Gentoo/Void

These operating systems already have a packaged version. Please use your package manager.

[![Packaging status](https://repology.org/badge/vertical-allrepos/snixembed.svg)](https://repology.org/project/snixembed/versions)


You will have to add `snixembed --fork` to startup applications (see [this](https://gist.github.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df#file-setup-snixembed-debian-sh-L24) for how to).

Finally, reboot, and Safe Eyes should work.


### Nix with Home Manager

You just have to add the following to your Home Manager configuration file:

```nix
{
  ...
  safeeyes.enable = true;
  snixembed = {
    enable = true;

    beforeUnits = [
      # https://github.com/slgobinath/SafeEyes/wiki/How-to-install-backend-for-Safe-Eyes-tray-icon
      "safeeyes.service"
    ];
  };
}
```

Now reboot, and Safe Eyes should work!

### Other operating systems

Here is how to [compile](https://git.sr.ht/~steef/snixembed#building-and-installing) and install from source. Finally add `snixembed --fork` to startup applications, and reboot.

---
# Still did not work?

Please [create an issue](https://github.com/slgobinath/SafeEyes/issues), and add details about your system, and what you have tried.