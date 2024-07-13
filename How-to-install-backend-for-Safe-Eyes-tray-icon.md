Budgie/Cinnamon/KDE/Lxqt/MATE/XFCE
---
Works out of the box.

GNOME
---

If you are using GNOME, install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension, and Safe Eyes should work immediately afterward.

LXDE/Pixel Desktop/Openbox/other WMs
---

You will have to install [Snixembed](https://git.sr.ht/~steef/snixembed). 

### Debian/Raspberry Pi OS/Ubuntu

To do that in debian based systems (e.g. Raspberry Pi OS), run the following command (as a normal user, without `sudo` - it will automatically ask for your password). It will install snixembed, and add it to startup applications.
```
curl -O https://gist.githubusercontent.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df/raw/5d5261726ced0c340e2aa466ba2563cf185b993b/setup-snixembed-debian.sh && sudo bash setup-snixembed-debian.sh
```

Now reboot, and Safe Eyes should work!

### Arch/Gentoo/Void

These operating systems already have a packaged version. Please use your package manager.

[![Packaging status](https://repology.org/badge/vertical-allrepos/snixembed.svg)](https://repology.org/project/snixembed/versions)


You will have to add `snixembed --fork` to startup applications (see [this](https://gist.github.com/archisman-panigrahi/cd571ddea1aa2c5e2b4fa7bcbee7d5df#file-setup-snixembed-debian-sh-L18) for how to).

Finally, reboot, and Safe Eyes should work.

### Other operating systems

Here is how to [compile](https://git.sr.ht/~steef/snixembed#building-and-installing) and install from source. Finally add `snixembed --fork` to startup applications, and reboot.

----

# Still did not work?

Please [create an issue](https://github.com/slgobinath/SafeEyes/issues), and add details about your system, and what you have tried.